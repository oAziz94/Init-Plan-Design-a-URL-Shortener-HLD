# Part 1: Requirements

## Functional Requirements

1. Signed-in users and guests can submit valid long URLs and receive short URLs.
2. The system should validate submitted URLs and should reject invalid ones.
3. Signed-in users can attach campaign information to their short links.
4. The system redirects visitors who open short links to their original destinations.
5. Signed-in users can view visit counts grouped by campaign for their short links.
6. The System should assign an expiry data to each short link.

Non-Functional Requirements

1. Redirect requests must have a p99 latency of < 100 ms.
2. The system must maintain 99.9% availability each month.
3. The system must support creating 100 million new URLs per month.
4. All stored URLs and campaign information must be encrypted at rest and in transit.
5. The system must correctly redirect at least 99.9% of valid short-link requests.

I'll leave link expiration out of v1 because it depends on the business model. If the app is free or subscription-based, we need to decide how long to keep links and their visit data. Keeping all this data forever may increase storage costs.

# Part 2: Capacity Estimation

Assumptions: 100M new URLs/ month and 100:1 read-to-write ratio:

Write requests = 100000000 / 30\*24\*60\*60 = 38.58 writes/second

Read requests = 38.58 \* 100 = 3858 reads/second

Storage needed: 100000000 \* 12 \* 5 = 6000000000 records

6000000000 \* 500 bytes = 3000000000000 bytes

Total BW = read + writes = 3858 + 38.58 = 3896.58 requests/second

3896.58 \* 500 = 1948290 bytes/second = 1.95 MB/s

## Part 3: High Level Design

1. **Users** can submit a long URL to create a short link, or open a short link to be redirected to its original destination.
2. **Load Balancer / API Gateway** distributes incoming requests across the application servers, helping the system handle more traffic.
3. **Application server** processes requests from users. For a create-link request, it validates the long URL, generates a short link, and stores the mapping and campaign information in the database. For a redirect request, it checks the cache first. If a hit, it returns a redirect response. If it's a miss, it reads the mapping from the database, saves it in the cache for the next visit, and returns the redirect response. It also sends campaign visit events to the message queue.
4. **Cache** Stores recently accessed short-code mappings so the application server can look them up quickly during redirects.
5. **Database** stores the mapping between each short code and its original URL, along with the campaign information and visit counts. The application server writes the mapping when creating a link and reads it after a cache miss.
6. **Message Queue** receives campaign visit events from the application server and holds them for the background worker to process.
7. **worker** processes the event, increments the visit count for its campaign, and saves the updated count in the database.

## Part 4: Key Decisions

- Hashing creates a code from the long URL, so the same URL gets the same code. But two different URLs can get the same shortened hash, so we have to check for this when creating the link; if we miss a collision, an old short link could send someone to the wrong page. A counter gives each new link a unique number, and Base62 changes that number into a short code using only letters and numbers. I prefer Base62 for our short links because it fits easily into a URL path. Standard Base64 uses characters such as /, +, and =, although a URL-safe version is available. Pre-generated keys are ready to use, but the system has to make sure each key is used once and add more before the pool runs out. For our design, we will use a counter stored in the database and update it atomically, then convert the number to Base62. We can give each application server its own range of numbers to reduce requests for new numbers. This avoids hash collision retries and the work of maintaining a separate pool of keys.
- I will use a NoSQL database instead of SQL because most requests look up a URL by its short code, and we want to scale the system across multiple app servers. Each link can be stored as one record with its short code, original URL, campaign information, and visit count. SQL could also store this data, but our design does not need complex relationships between the records, so I think NoSQL fits our lookup pattern better. To keep the short codes unique, we will use a counter and give each app server its own range of numbers. This reduces requests to the shared counter, but we must make sure the ranges do not overlap.
- Caching fits in the redirect flow. The application server checks the cache first. If the mapping is there, it uses it for the redirect. If not, it reads the mapping from the database and adds it to the cache. When creating a link, we still save the mapping in the database first.
- The main single point of failure is the load balancer because all requests pass through it. We can reduce this risk by using redundant load balancers with failover, so another load balancer can handle the requests if one fails.
