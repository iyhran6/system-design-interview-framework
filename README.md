# System Design Interview Questions: A 6-Step Framework With Timings, Beginner-to-Senior Question Tiers, and the 5 Designs Asked Most (Plus Where AlgoMonster Fits in Your Prep)

System design interview questions rarely have a single right answer. What interviewers actually grade is how you ask questions, identify constraints, make tradeoffs, and explain decisions out loud. One interviewer summed it up plainly: "You're designing a solution. I want to watch you understand a problem." On the question side, five designs cover a huge share of real prompts: URL shortener, rate limiter, news feed, chat app, and autocomplete. This guide gives you a timed answering framework, a tiered question list from basic concepts to senior-level designs, and an honest note on where a prep tool like AlgoMonster helps (its strength is the coding rounds, not a full system design curriculum).

> **Quick take:** The framework and question list below are free, so don't buy anything just for system design. AlgoMonster is a pattern-based coding interview platform built by ex-Google engineers (per third-party reviews), with a Low-Level Design course for OOP-style rounds but no full high-level design curriculum. Its lifetime plan has been reported at **$99–150 one-time**; subscription pricing shows at checkout. If your real bottleneck is the coding rounds that come before system design, that's where it pays off. 👉 [See AlgoMonster's current plans and pricing](https://algo.monster/subscribe?fpr=li69)

## A 6-step framework you can run in any interview slot

Walk in with this sequence rehearsed so your mental energy goes to the problem, and the structure. The minute marks come from a recently updated prep guide and add up to a realistic 35–40 minute session:

1. **Clarify (5 min).** Who uses it, what must it do, what's out of scope, and what "good" looks like.
2. **Put numbers on it (2 min).** Users, requests per second, read/write mix, storage growth per year. One guide's phrasing is worth memorizing: "Rough is fine, silent is not."
3. **Sketch the high level (10 min).** Clients, API layer, storage, cache, queue. Five or six boxes, no more.
4. **Show the data model (5 min).** Tables or collections, keys, and the access patterns they serve.
5. **Deep dive on one piece (10 min).** Let the interviewer pick, or offer the part you find most interesting.
6. **Failure modes and tradeoffs (rest).** What breaks, what you'd monitor, and what you'd build first if this were real.

That last step is where senior candidates separate themselves. Numbers, failure modes, and an opinion on build order are the expectation at senior level; a clean diagram alone puts you in junior territory.

## Tier 1: concept questions worth an afternoon

These come up as warm-ups, and fumbling one costs credibility you'll want later. Know each well enough to answer in two sentences:

- **Horizontal vs. vertical scaling.** Adding machines vs. adding resources to one machine. Most real systems mix them: vertical for databases up to a point, horizontal for application servers. Vertical hits a machine-size ceiling and creates a single point of failure.
- **CAP theorem.** You can only guarantee two of consistency, availability, and partition tolerance. CP systems (HBase, Zookeeper, traditional RDBMS) refuse requests during a partition and suit financial or inventory data. AP systems (Cassandra, DynamoDB) return possibly stale data and suit feeds and catalogs. A good bonus point: partitions are rare in practice, so the everyday choice is usually consistency vs. latency, which PACELC captures better.
- **Caching.** Storing frequently accessed data in fast storage to cut latency and backend load. Know LRU, LFU, and TTL eviction, plus Redis's policies (allkeys-lru, volatile-lru, allkeys-lfu, and noeviction for session stores where data can't be lost). Cache invalidation has no perfect answer, only consistency-vs-performance tradeoffs.
- **Sharding.** Horizontally partitioning data across servers, needed when a single machine can't hold the data or when you need availability and scale.
- **Load balancing.** Round-robin, weighted, and dynamic approaches.
- **Consistency models.** Strong, eventual, and causal, plus when eventual consistency is acceptable.
- **Fault tolerance.** Redundancy, replication, error handling, and failure detection working together.

## Tier 2 and 3: the five designs worth writing out in full

Reading summaries won't get you through these. Sketch each one on paper at least once, with your own numbers.

### URL shortener

Set the scale yourself: 100 million new links per month, with reads at roughly 100x writes. The data model is a single table keyed on `short_code`, holding `long_url`, `created_at`, `expires_at`, and `user_id`, with hot codes cached in Redis.

Three short-code generation options, with tradeoffs an interviewer will probe:

- **Random hash:** simple, but collisions need handling.
- **Base62 encoding of a database auto-increment ID:** no collisions, but IDs become guessable. Base62(100000) = "q0U", for example.
- **Snowflake-style distributed IDs:** collision-free and unguessable, at the cost of more infrastructure.

One detail that impresses: return **302 redirects rather than 301**, because browsers cache 301s and you'd lose click analytics on repeat visits.

### Rate limiter

Know all three baseline algorithms: a fixed window is simple but allows double the limit at boundaries; a sliding window log is exact but memory-hungry; a token bucket refills steadily and permits small bursts, which is why many gateways use it. The production answer most teams land on is a sliding window counter: current window count plus the previous window count weighted by overlap percentage. It's memory-efficient and approximately accurate, and Cloudflare is a known user of this approach.

### News feed

State the numbers first: 10 million daily active users opening the app five times a day works out to about 600 reads per second on average, far more at peak. The central decision is when to assemble the feed. Fan-out on write pushes each new post into every follower's precomputed feed, giving fast reads at the cost of expensive writes. Fan-out on read assembles at request time and flips that tradeoff. Real systems mix them: write-time fan-out for normal users, read-time aggregation for accounts with millions of followers.

### Chat app

Each device holds a WebSocket connection. Messages are partitioned by conversation ID and stored with an increasing sequence number; devices remember the last sequence they've seen and pull updates on reconnect, which is how multi-device sync works. The delivery flow: sender → WebSocket → chat server → message queue → persistence, then push over WebSocket if the recipient is online, or queue offline and fire a push notification through FCM/APNs. Group chats of 500 people fan out server-side, and ordering guarantees get harder there.

### Autocomplete

Requirements first: top-5 suggestions within roughly 100ms per keystroke, and clarify whether results are global or personalized, because personalization changes the entire design. The answer is precompute: an offline pipeline aggregates query logs, counts frequencies, and builds a trie (or a prefix-to-top-k table) where every node already stores its best completions, all in memory across replicas. A production-style variant runs an hourly job over the last 7 days of searches and stores the top-10 per prefix in Redis.

## Ten more prompts, one line each

- **Video platform (YouTube):** two systems, upload-side transcoding into multi-resolution chunks and playback-side CDN delivery with HLS/DASH adaptive bitrate. The SLO that matters is playback start time.
- **Ride-hailing:** 200,000 drivers updating every 4 seconds is 50,000 writes per second; keep current locations in memory indexed by geohash or H3 cells.
- **Payments:** idempotency keys so retries return the same result, and an append-only double-entry ledger with serializable isolation. This is one place where eventual consistency is the wrong answer.
- **Distributed logging:** agents tail logs into Kafka, indexers write to a search cluster, old data drops to compressed object storage. Hot for 30 days, cold for a year.
- **Real-time analytics:** stream processor maintains windowed aggregates, writes to ClickHouse or Druid; dashboards never touch the raw stream.
- **Message queue:** at-least-once delivery with idempotent consumers, retry topics with backoff, dead-letter queues for poison messages, and consumer lag as the metric worth an SLO.
- **Authentication:** OAuth 2.0 with OpenID Connect, short-lived access tokens, server-side revocable refresh tokens, and never log the tokens themselves.
- **Key-value store:** for a beginner version, a single node with an in-memory hash map, a write-ahead log for durability, and periodic snapshots.
- **Web crawler:** distributed crawler nodes, a URL frontier, parallel fetching.
- **Notification system:** clarify channels, volume (1M vs. 1B per day changes everything), and priority levels, since OTPs must be immediate while marketing can be batched.

## Which tier should you actually practice?

Expectations shift sharply by level. A junior candidate who asks good clarifying questions and sketches a clean diagram is doing well. A senior candidate doing only that is in trouble. So map your prep to your target level: juniors should nail Tier 1 plus two or three Tier 2 designs; mid-level and senior candidates should be able to run the full framework with real numbers and named failure modes on any of the five core designs.

For time allocation, a practical split: research the specific company (their products suggest their favorite prompts), collect a question list, practice answers out loud against a timer, and schedule at least one mock interview before the real thing.

## Where AlgoMonster fits, and where it doesn't

Here's the boundary, stated up front: **AlgoMonster does not sell a full high-level system design curriculum.** Third-party reviews list its system design coverage as limited. What it does include is a Low-Level Design course covering object-oriented and system design for non-algorithm rounds, which matters because many companies split LLD and HLD into separate interviews. Its core product is coding interview prep: decision flowcharts that map any problem to a pattern, roughly 48 reusable code templates, a curated set of 300 problems, Speedrun recall drills, an AI teaching assistant, and a Discord community. The official site displays learner stories, including a senior SDE at Amazon crediting it for his offer, and one learner quoted there describes going from struggling on easy problems to over 50% on mediums within a couple of weeks.

| Plan / option | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| AlgoMonster Pro (subscription) | Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation, LLM Fundamentals, Agentic Workflows, plus free updates | Shown at checkout | Monthly or annual | [ View Pro subscription options](https://algo.monster/subscribe?fpr=li69) |
| AlgoMonster Pro Lifetime | Same Pro content as a one-time purchase: Foundation course, Flowchart, ~48 templates, 300 curated problems, Speedrun, AI toolkit, Discord | Reported $99–150 one-time in third-party reviews | One-time | [ Check the lifetime offer page](https://algo.monster/special-offer?fpr=li69) |
| Partner courses (e.g., Quant SWE Interview Prep) | Specialized tracks built with external partners | Sold separately | One-time | [ Browse what Pro includes first](https://algo.monster/subscribe?fpr=li69) |

Who it's not for: anyone needing a dedicated HLD course (practice designs aloud with the framework above instead), learners who strongly prefer video instruction (the format is text and illustrations), and engineers already passing coding screens consistently.

For context on alternatives, coding-focused platforms don't solve the system design gap either. Third-party comparisons put LeetCode Premium around $35/month as a practice-first problem bank and NeetCode Pro around $99/year as a curated video roadmap, with system design coverage limited on both. Verify current prices on their sites before deciding; there's no link here because neither is the recommendation of this article.

If you're weighing the purchase, the subscription makes sense for a single focused prep window, while the one-time lifetime option has been the reported value pick for people who expect to job-hop more than once. 👉 [Check the lifetime offer page](https://algo.monster/special-offer?fpr=li69)

## FAQ

**How many system design interview questions do I need to memorize?**
None. Interviewers grade your process, and a small set of fully worked designs transfers to most prompts. Master the framework, Tier 1 concepts, and five deep-dive designs, then practice adapting them out loud.

**What's the difference between LLD and HLD?**
LLD works at the code level: classes, interfaces, design patterns, UML. HLD works at the system level: scaling, component choices, data flow, tradeoffs. Larger companies often run them as separate rounds, which is why a course covering only one of them can still be worth buying.

**Does AlgoMonster teach system design?**
Partially. It has a Low-Level Design course for OOP and code-level rounds, but no full high-level design curriculum, and specialized partner courses are sold separately. For HLD, use free resources and timed practice.

**How should I split my prep time?**
Divide available hours into company research, question collection, out-loud practice, and a mock interview. If you're also grinding coding problems, budget those hours separately; the two rounds reward different skills.

## The short version

If coding rounds are your bottleneck, get AlgoMonster Pro and treat system design as the free part of your prep: framework above, five designs on paper, one mock out loud. If your coding is already solid, spend nothing and put your hours into timed design practice instead. One check before checkout: confirm whether you want the subscription or the one-time lifetime access based on how many job searches you expect ahead. 👉 [Open AlgoMonster's plans and pick what matches your timeline](https://algo.monster/subscribe?fpr=li69)
