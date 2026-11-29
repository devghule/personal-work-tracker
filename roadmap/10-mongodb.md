[← SQL, PostgreSQL & Prisma](09-sql-postgresql-prisma.md) · [← Roadmap index](README.md) · [HTML, CSS & Browser Basics →](11-html-css-browser-basics.md)

# 10. MongoDB

*Phase 2 · Backend Core · Topic 10 of 23  ·  **Priority:** High*

> **About:** Your production APIs at OneKampas ran on MongoDB. Know schema design, indexes and the aggregation pipeline.  
> **Focus:** Documents and collections · Embed vs reference · Indexes · Aggregation pipeline · Transactions, Mongoose

### 10.1 What is MongoDB?

A document database that stores data as BSON documents, similar to JSON, in collections. Documents in a collection can have different fields. It scales horizontally with sharding and is good for flexible, nested data.

### 10.2 Embedding vs referencing: how do you decide?

Embed when data is read together and has a bounded size, like a student's address or skills. Reference when data is shared, large or grows without limit, like applications for a job. Rule of thumb: model around how the app queries data.

### 10.3 What is the aggregation pipeline?

A sequence of stages that transform documents: $match to filter, $group to aggregate, $project to shape fields, $sort, $limit, $lookup for joins, and $unwind to flatten arrays. Put $match early so later stages process fewer documents.

### 10.4 Give an aggregation example from a placement platform.

Count applications per company for one institution: $match on institutionId, $group by companyId with count: { $sum: 1 }, $sort by count descending, then $lookup to get the company name. Similar pipelines can feed dashboards like an employability index.

### 10.5 How do indexes work in MongoDB?

Like SQL, mostly B-tree indexes on fields. You can have single, compound, unique, text, TTL and partial indexes. Compound index order follows the ESR rule: Equality fields first, then Sort, then Range. Use explain() to check the query uses an index.

### 10.6 What is a TTL index?

An index that automatically deletes documents after a set time. Good for OTPs, sessions, temporary tokens or logs.

### 10.7 Does MongoDB support transactions?

Yes, multi-document ACID transactions on replica sets since version 4.0. But if you model data well, single-document updates are already atomic and usually enough. Transactions add overhead, so use them only when needed.

### 10.8 What is Mongoose?

An ODM for Node.js that adds schemas, validation, middleware hooks and model methods on top of the MongoDB driver. In NestJS we used @nestjs/mongoose to define schemas with decorators and inject models into services.

### 10.9 What is a replica set?

A group of MongoDB servers with one primary that accepts writes and secondaries that copy its data. If the primary fails, a new one is elected automatically. It gives high availability and optional read scaling.

### 10.10 What is sharding?

Splitting a collection across multiple servers by a shard key, so data and load are spread out. The shard key choice is critical: it should spread writes evenly and match common queries.

### 10.11 How do you paginate efficiently in MongoDB?

skip and limit is simple but slow on deep pages, because skipped documents are still scanned. Range-based pagination is faster: sort by _id or createdAt and query for items after the last seen value.

### 10.12 How would you update a field in many documents?

Use updateMany with a filter and an update operator like $set or $inc. For different updates per document, bulkWrite sends them in one round trip.

### 10.13 What are update operators you use often?

$set, $unset, $inc, $push and $addToSet for arrays (addToSet avoids duplicates), $pull to remove from arrays, and upsert: true to insert if no match.

### 10.14 What does _id contain?

By default an ObjectId: 12 bytes including a timestamp, so _ids roughly sort by creation time. You can also set your own _id value.

### 10.15 How do you prevent duplicate records in MongoDB?

Create a unique index, for example on { studentId, jobId } so a student can't apply twice. Catch the duplicate key error (code 11000) and return a 409 Conflict.

### 10.16 What is a write concern and read preference?

Write concern says how many nodes must confirm a write, like w: 'majority' for safety. Read preference says where reads go: primary for latest data, or secondaries to spread load if slightly stale data is fine.

### 10.17 How do you handle schema changes in MongoDB?

Even though it's schemaless, the app expects a shape. Add new fields with defaults in code, write migration scripts for backfills, and sometimes keep a schemaVersion field. Mongoose schemas help enforce the shape.

### 10.18 What is $lookup and its downside?

$lookup joins documents from another collection, like a left join. It's useful but slower than SQL joins at scale, so if you use it constantly on hot paths, consider embedding or denormalizing some fields.

### 10.19 What's a text index vs a vector search?

A text index does keyword matching with stemming, good for exact terms. Vector search compares embeddings to find meaning-based matches. My RAG assistant combined both ideas: lexical for exact terms like course codes, and semantic for meaning.

### 10.20 What are the risks of unbounded arrays in a document?

MongoDB documents have a 16 MB limit, and large arrays make updates and reads slower. If an array can grow forever, like every notification for a user, store those as separate documents with a reference instead.

---

[← SQL, PostgreSQL & Prisma](09-sql-postgresql-prisma.md) · [← Roadmap index](README.md) · [HTML, CSS & Browser Basics →](11-html-css-browser-basics.md)
