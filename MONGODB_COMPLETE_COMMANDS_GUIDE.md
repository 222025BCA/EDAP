# 🍃 MongoDB Master Handbook: From Basic to Pro

A clean, step-by-step reference guide for MongoDB and `mongosh`. This guide starts right from **creating your first database**, walks through everyday CRUD and indexing, and levels up to aggregation pipelines, ACID transactions, and cluster administration.

---

## 📑 Quick Navigation

1. [Database Operations (Create, View, Drop)](#1-database-operations)
2. [Collection Management](#2-collection-management)
3. [Insert Documents (Create)](#3-insert-documents-create)
4. [Query Documents (Read & Filter)](#4-query-documents-read--filter)
5. [Projections (Select Specific Fields)](#5-projections-select-specific-fields)
6. [Sorting, Counting & Pagination](#6-sorting-counting--pagination)
7. [Update Documents (Modify Fields & Arrays)](#7-update-documents-modify-fields--arrays)
8. [Delete Documents (Remove)](#8-delete-documents-remove)
9. [Bulk Operations (`bulkWrite`)](#9-bulk-operations-bulkwrite)
10. [Indexes & Performance Optimization](#10-indexes--performance-optimization)
11. [Query Profiling & `explain()`](#11-query-profiling--explain)
12. [Aggregation Framework (Data Analysis)](#12-aggregation-framework-data-analysis)
13. [Window Functions (`$setWindowFields`)](#13-window-functions-setwindowfields)
14. [Schema Validation (`$jsonSchema`)](#14-schema-validation-jsonschema)
15. [ACID Multi-Document Transactions](#15-acid-multi-document-transactions)
16. [User Security & Access Control (RBAC)](#16-user-security--access-control-rbac)
17. [Replica Sets & High Availability](#17-replica-sets--high-availability)
18. [Sharding (Horizontal Scaling)](#18-sharding-horizontal-scaling)
19. [Server Diagnostics & Ops](#19-server-diagnostics--ops)
20. [Terminal CLI Tools (Backup, Restore, Export)](#20-terminal-cli-tools)
21. [Quick Operator Cheatsheet](#21-quick-operator-cheatsheet)

---

## 1. Database Operations

In MongoDB, databases are created automatically the first time you save data into them.

### Create or Switch Database
```javascript
// Switch to a database (creates it in memory if it doesn't exist yet)
use shop

// Check which database you are currently using
db
// Output: shop
```

### View Databases
```javascript
// List all databases on the server (only displays DBs containing at least 1 document)
show dbs
// or: show databases
```

### Database Stats & Health
```javascript
// View database statistics (data size, collections, index sizes)
db.stats()

// Check if the database server is responsive
db.runCommand({ ping: 1 })
// Output: { ok: 1 }
```

### Drop Database
```javascript
// Permanently delete the currently active database and all its collections
db.dropDatabase()
```

---

## 2. Collection Management

Collections are equivalent to tables in relational databases.

### Create Collection
```javascript
// 1. Implicit creation: created automatically upon inserting a document
db.products.insertOne({ name: "Laptop" })

// 2. Explicit creation: useful when specifying options (validation, size limits)
db.createCollection("customers")

// List all collections in current database
show collections
// or:
db.getCollectionNames()
```

### Specialized Collections

#### A. Capped Collection (Fixed-size circular FIFO log buffer)
```javascript
// Keeps latest logs; automatically overwrites oldest records when 5MB is exceeded
db.createCollection("audit_logs", {
  capped: true,
  size: 5242880, // Size in bytes (5 MB)
  max: 5000      // Optional max document count
})

// Check if capped
db.audit_logs.isCapped() // returns true
```

#### B. Time Series Collection (Optimized for IoT & Metrics)
```javascript
db.createCollection("weather_metrics", {
  timeseries: {
    timeField: "timestamp",
    metaField: "sensorId",
    granularity: "minutes" // "seconds" | "minutes" | "hours"
  },
  expireAfterSeconds: 2592000 // Automatically delete records older than 30 days
})
```

### Rename & Drop Collection
```javascript
// Rename collection
db.customers.renameCollection("users")

// Drop collection
db.users.drop()
```

---

## 3. Insert Documents (Create)

### Insert One Document (`insertOne`)
```javascript
db.products.insertOne({
  sku: "KB-01",
  name: "Wireless Mechanical Keyboard",
  price: 89.99,
  category: "Electronics",
  stock: 45,
  tags: ["mechanical", "bluetooth", "office"],
  specs: {
    layout: "TKL",
    backlight: "RGB"
  },
  createdAt: new Date()
})
```

### Insert Multiple Documents (`insertMany`)
```javascript
db.products.insertMany([
  {
    sku: "MS-02",
    name: "Ergonomic Vertical Mouse",
    price: 49.99,
    category: "Electronics",
    stock: 80,
    tags: ["ergonomic", "wireless"]
  },
  {
    sku: "MN-03",
    name: "27-inch 4K Monitor",
    price: 329.00,
    category: "Electronics",
    stock: 12,
    tags: ["4k", "ips", "display"]
  },
  {
    sku: "DK-04",
    name: "Standing Desk Mat",
    price: 29.50,
    category: "Office",
    stock: 120,
    tags: ["ergonomic", "accessory"]
  }
], {
  ordered: false // If true, stops on first error; if false, inserts all valid documents
})
```

---

## 4. Query Documents (Read & Filter)

### Basic Find
```javascript
// Fetch all documents in collection
db.products.find()

// Fetch first matching document
db.products.findOne({ sku: "KB-01" })
```

### Comparison Filters
```javascript
// $eq: Equals
db.products.find({ category: { $eq: "Electronics" } })
// Shorthand equivalent:
db.products.find({ category: "Electronics" })

// $ne: Not equals
db.products.find({ category: { $ne: "Office" } })

// $gt, $gte: Greater than / Greater than or equal
db.products.find({ price: { $gte: 50.00 } })

// $lt, $lte: Less than / Less than or equal
db.products.find({ stock: { $lte: 20 } })

// Range query (Between 40 and 100)
db.products.find({
  price: { $gte: 40.00, $lte: 100.00 }
})

// $in, $nin: In array / Not in array
db.products.find({ category: { $in: ["Electronics", "Computers"] } })
db.products.find({ sku: { $nin: ["KB-01", "MS-02"] } })
```

### Logical Operators
```javascript
// $or: Matches if ANY condition is true
db.products.find({
  $or: [
    { price: { $lt: 30 } },
    { stock: { $gt: 100 } }
  ]
})

// $and: Explicit AND (used when applying multiple clauses to the same field)
db.products.find({
  $and: [
    { price: { $gt: 20 } },
    { price: { $lt: 90 } }
  ]
})

// $nor: Matches documents that fail ALL conditions
db.products.find({
  $nor: [
    { category: "Electronics" },
    { stock: 0 }
  ]
})

// $not: Inverts condition
db.products.find({
  price: { $not: { $gt: 50 } }
})
```

### Nested Fields & Arrays
```javascript
// Dot-notation for nested objects
db.products.find({ "specs.layout": "TKL" })

// Array contains value
db.products.find({ tags: "wireless" })

// $all: Array contains ALL specified values
db.products.find({ tags: { $all: ["ergonomic", "wireless"] } })

// $size: Array has exact length
db.products.find({ tags: { $size: 3 } })

// $elemMatch: Matches when an array object satisfies multiple conditions simultaneously
db.orders.find({
  items: {
    $elemMatch: {
      sku: "KB-01",
      quantity: { $gte: 2 }
    }
  }
})
```

### Evaluation & Field Operators
```javascript
// $exists: Check if field is present
db.products.find({ "discount": { $exists: true } })

// $type: Filter by BSON type ("string", "number", "bool", "date", "objectId")
db.products.find({ price: { $type: "number" } })

// $regex: Case-insensitive search
db.products.find({ name: { $regex: /keyboard/i } })

// $expr: Compare two fields within the SAME document
db.inventory.find({
  $expr: { $gt: ["$reservedStock", "$availableStock"] }
})
```

---

## 5. Projections (Select Specific Fields)

Projections restrict fields returned across the network.

```javascript
// 1 = Include, 0 = Exclude

// Return only name and price (plus default _id)
db.products.find({}, { name: 1, price: 1 })

// Return name and price without _id
db.products.find({}, { name: 1, price: 1, _id: 0 })

// Exclude sensitive fields (return everything else)
db.users.find({}, { passwordHash: 0, internalNotes: 0 })

// $slice: Limit array elements returned
db.posts.find({}, {
  title: 1,
  comments: { $slice: 3 } // Only return first 3 comments
})

// Positional $: Return only the FIRST array element matching the query filter
db.students.find(
  { "scores.subject": "Math", "scores.grade": { $gte: 90 } },
  { name: 1, "scores.$": 1 }
)
```

---

## 6. Sorting, Counting & Pagination

```javascript
// Sort: 1 (Ascending / A-Z), -1 (Descending / Z-A)
db.products.find().sort({ price: 1 })

// Multiple sort fields
db.products.find().sort({ category: 1, price: -1 })

// Pagination with skip() and limit()
// Page 1: (Items 1 - 10)
db.products.find().sort({ price: 1 }).limit(10)

// Page 2: (Items 11 - 20)
db.products.find().sort({ price: 1 }).skip(10).limit(10)

// Count documents matching filter
db.products.countDocuments({ category: "Electronics" })

// Fast estimated count for entire collection (O(1) metadata lookup)
db.products.estimatedDocumentCount()

// Get distinct values
db.products.distinct("category")
```

> [!TIP]
> **Pro Tip (Keyset Pagination)**: On large collections (100k+ rows), `.skip()` becomes slow. Use indexed range queries instead:
> ```javascript
> // Next page:
> db.products.find({ _id: { $gt: lastSeenId } }).sort({ _id: 1 }).limit(10)
> ```

---

## 7. Update Documents (Modify Fields & Arrays)

### Update Methods
- `updateOne(filter, update, options)`
- `updateMany(filter, update, options)`
- `replaceOne(filter, replacementDoc)`
- `findOneAndUpdate(filter, update, options)`

### Field Modifiers
```javascript
// $set: Update or create fields
// $currentDate: Set current timestamp
db.products.updateOne(
  { sku: "KB-01" },
  {
    $set: { price: 79.99, onSale: true },
    $currentDate: { updatedAt: true }
  }
)

// $unset: Remove field completely
db.products.updateOne(
  { sku: "KB-01" },
  { $unset: { onSale: "" } }
)

// $inc: Increment or decrement numbers
db.products.updateOne(
  { sku: "KB-01" },
  { $inc: { stock: -1, salesCount: 1 } }
)

// $mul: Multiply numeric field
db.products.updateOne(
  { sku: "KB-01" },
  { $mul: { price: 0.90 } } // 10% discount
)

// $min / $max: Update only if new value is smaller/larger than existing
db.players.updateOne(
  { username: "alex" },
  {
    $max: { highScore: 1250 },
    $min: { bestTime: 45.2 }
  }
)

// Upsert: If document exists -> update it. If not -> insert it!
db.page_views.updateOne(
  { page: "/home", date: "2026-10-07" },
  { $inc: { views: 1 } },
  { upsert: true }
)
```

### Array Update Modifiers
```javascript
// $push: Append item to array
db.products.updateOne(
  { sku: "KB-01" },
  { $push: { tags: "bestseller" } }
)

// $push with $each, $sort, and $slice (keep latest 5 log entries)
db.users.updateOne(
  { _id: 1 },
  {
    $push: {
      recentLogins: {
        $each: [{ ip: "10.0.0.1", at: new Date() }],
        $sort: { at: -1 },
        $slice: 5
      }
    }
  }
)

// $addToSet: Append item ONLY if it does not already exist
db.products.updateOne(
  { sku: "KB-01" },
  { $addToSet: { tags: "wireless" } }
)

// $pop: Remove first (-1) or last (1) item
db.queues.updateOne({ _id: 1 }, { $pop: { items: -1 } })

// $pull: Remove items matching a condition
db.products.updateOne(
  { sku: "KB-01" },
  { $pull: { tags: "office" } }
)
```

### Updating Array Elements (`arrayFilters` & Positional `$` / `$[]`)
```javascript
// 1. Positional $: Update first matched array element
db.students.updateOne(
  { _id: 101, "courses.code": "CS101" },
  { $set: { "courses.$.grade": "A" } }
)

// 2. All positional $[]: Update every element in the array
db.products.updateMany(
  {},
  { $mul: { "variants.$[].price": 1.05 } } // Increase all variant prices by 5%
)

// 3. Filtered positional $[<elem>] with arrayFilters:
// Update status to 'EXPENSIVE' ONLY for items priced >= 100
db.orders.updateOne(
  { _id: 501 },
  { $set: { "items.$[item].tier": "PREMIUM" } },
  {
    arrayFilters: [{ "item.price": { $gte: 100 } }]
  }
)
```

---

## 8. Delete Documents (Remove)

```javascript
// Delete single document matching filter
db.products.deleteOne({ sku: "DK-04" })

// Delete multiple documents matching filter
db.products.deleteMany({ stock: 0 })

// Delete all documents in a collection (keeps collection & indexes)
db.logs.deleteMany({})

// Find, return, and delete atomically
const deletedOrder = db.queue.findOneAndDelete(
  { status: "PENDING" },
  { sort: { priority: -1 } }
)
```

---

## 9. Bulk Operations (`bulkWrite`)

Run multiple diverse insert, update, and delete actions in a single network round-trip.

```javascript
db.inventory.bulkWrite([
  {
    insertOne: {
      document: { sku: "ITEM-A", qty: 50 }
    }
  },
  {
    updateOne: {
      filter: { sku: "ITEM-B" },
      update: { $inc: { qty: 10 } },
      upsert: true
    }
  },
  {
    updateMany: {
      filter: { qty: { $lt: 5 } },
      update: { $set: { reorder: true } }
    }
  },
  {
    deleteOne: {
      filter: { sku: "ITEM-DISCONTINUED" }
    }
  }
], {
  ordered: false // Non-blocking: continue running even if one operation fails
})
```

---

## 10. Indexes & Performance Optimization

Indexes speed up queries from full scans (`COLLSCAN`) to lightning-fast index scans (`IXSCAN`).

```javascript
// 1. Single Field Index
db.users.createIndex({ email: 1 }, { unique: true, name: "idx_unique_email" })

// 2. Compound Index (Equality -> Sort -> Range rule)
db.orders.createIndex({ customerId: 1, orderDate: -1, total: 1 })

// 3. Partial Index (Save RAM: index only documents meeting a condition)
db.users.createIndex(
  { email: 1 },
  { partialFilterExpression: { status: "ACTIVE" } }
)

// 4. TTL Index (Auto-delete documents after 3600 seconds)
db.sessions.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 3600 }
)

// 5. Full-Text Search Index
db.articles.createIndex({ title: "text", content: "text" })
// Search using text index:
db.articles.find({ $text: { $search: "database scaling" } })

// 6. Geospatial 2dsphere Index
db.locations.createIndex({ coordinates: "2dsphere" })
// Find places within 2km (2000 meters) of Berlin
db.locations.find({
  coordinates: {
    $nearSphere: {
      $geometry: { type: "Point", coordinates: [13.4050, 52.5200] },
      $maxDistance: 2000
    }
  }
})

// 7. Wildcard Index (For dynamic key/value properties)
db.products.createIndex({ "specs.$**": 1 })
```

### Manage Indexes
```javascript
// List all indexes on collection
db.orders.getIndexes()

// Drop index by name
db.orders.dropIndex("idx_unique_email")

// Drop index by key definition
db.orders.dropIndex({ customerId: 1, orderDate: -1 })

// Check total memory size consumed by indexes
db.orders.totalIndexSize()
```

---

## 11. Query Profiling & `explain()`

### Explain Modes
- `"queryPlanner"` (default)
- `"executionStats"` (actual runtime statistics)
- `"allPlansExecution"`

```javascript
db.products.find({ category: "Electronics", price: { $gt: 50 } })
  .sort({ price: 1 })
  .explain("executionStats")
```

#### What to look for in `explain()` output:
| Field | Ideal Value | Red Flag |
| :--- | :--- | :--- |
| `stage` | `IXSCAN` (Index Scan) | `COLLSCAN` (Full table scan) |
| `totalDocsExamined` | Equal to `nReturned` | Hundreds/thousands more than returned |
| `executionTimeMillis` | Low (0–10ms) | Spike / high latency |

```javascript
// Force query to use a specific index
db.products.find({ category: "Electronics" }).hint("category_1_price_1")

// Enable Slow Query Profiler (>100ms)
db.setProfilingLevel(1, { slowms: 100 })

// Inspect logged slow queries
db.system.profile.find().sort({ ts: -1 }).limit(5)
```

---

## 12. Aggregation Framework (Data Analysis)

The aggregation pipeline passes documents through stages like an assembly line.

```mermaid
flowchart LR
    A["Raw Collection"] --> B["$match"]
    B --> C["$unwind"]
    C --> D["$group"]
    D --> E["$lookup"]
    E --> F["$sort & $limit"]
```

### Complete End-to-End Aggregation Example
```javascript
db.orders.aggregate([
  // Stage 1: Filter completed orders from 2026
  {
    $match: {
      status: "COMPLETED",
      orderDate: { $gte: ISODate("2026-01-01T00:00:00Z") }
    }
  },

  // Stage 2: Deconstruct items array into individual documents
  {
    $unwind: "$items"
  },

  // Stage 3: Group by customer and compute analytics
  {
    $group: {
      _id: "$customerId",
      totalSpent: { $sum: { $multiply: ["$items.qty", "$items.price"] } },
      itemsPurchased: { $sum: "$items.qty" },
      uniqueSkus: { $addToSet: "$items.sku" }
    }
  },

  // Stage 4: Join customer profile details from 'users' collection (1:1 Left Join)
  {
    $lookup: {
      from: "users",
      localField: "_id",
      foreignField: "_id",
      as: "customer"
    }
  },
  { $unwind: "$customer" },

  // Stage 5: Shape output
  {
    $project: {
      _id: 1,
      name: "$customer.name",
      email: "$customer.email",
      totalSpent: 1,
      itemsPurchased: 1
    }
  },

  // Stage 6: Sort top spenders and limit to top 5
  { $sort: { totalSpent: -1 } },
  { $limit: 5 }
])
```

### Multi-faceted Parallel Analytics (`$facet`)
```javascript
// Computes category breakdown and price ranges in a single scan
db.products.aggregate([
  {
    $facet: {
      "categories": [
        { $group: { _id: "$category", count: { $sum: 1 } } }
      ],
      "priceBuckets": [
        {
          $bucket: {
            groupBy: "$price",
            boundaries: [0, 50, 100, 200, 500],
            default: "Over 500",
            output: { count: { $sum: 1 } }
          }
        }
      ]
    }
  }
])
```

### Export Aggregation Results (`$out` / `$merge`)
```javascript
// Writes results directly into a summary collection
db.orders.aggregate([
  { $group: { _id: "$customerId", lifetimeValue: { $sum: "$total" } } },
  {
    $merge: {
      into: "customer_analytics",
      on: "_id",
      whenMatched: "replace",
      whenNotMatched: "insert"
    }
  }
])
```

---

## 13. Window Functions (`$setWindowFields`)

Enables SQL-style analytic window partitions, running totals, and ranking.

```javascript
db.monthly_sales.aggregate([
  {
    $setWindowFields: {
      partitionBy: "$department",
      sortBy: { month: 1 },
      output: {
        // Cumulative Running Total
        runningTotal: {
          $sum: "$revenue",
          window: { documents: ["unbounded", "current"] }
        },
        // 3-Month Moving Average
        movingAvg3Month: {
          $avg: "$revenue",
          window: { documents: [-2, 0] }
        },
        // Department Rank by Revenue
        rank: {
          $denseRank: {}
        }
      }
    }
  }
])
```

---

## 14. Schema Validation (`$jsonSchema`)

Enforce strict document structures and data types at the database engine level.

```javascript
db.createCollection("members", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email", "age"],
      properties: {
        name: {
          bsonType: "string",
          description: "Must be a string"
        },
        email: {
          bsonType: "string",
          pattern: "^.+@.+$",
          description: "Must be valid email"
        },
        age: {
          bsonType: "int",
          minimum: 18,
          description: "Must be 18 or older"
        }
      }
    }
  },
  validationAction: "error", // "error" (reject) or "warn" (log warning)
  validationLevel: "strict"
})
```

---

## 15. ACID Multi-Document Transactions

Safely transfer funds or update multiple collections with rollbacks on failure.

```javascript
const session = db.getMongo().startSession();

try {
  session.startTransaction({
    readConcern: { level: "snapshot" },
    writeConcern: { w: "majority" }
  });

  const accounts = session.getDatabase("bank").getCollection("accounts");

  // Step 1: Debit Account A
  const debitRes = accounts.updateOne(
    { accountId: "A", balance: { $gte: 200 } },
    { $inc: { balance: -200 } }
  );

  if (debitRes.modifiedCount === 0) {
    throw new Error("Insufficient balance in Account A");
  }

  // Step 2: Credit Account B
  accounts.updateOne(
    { accountId: "B" },
    { $inc: { balance: 200 } }
  );

  // Commit transaction
  session.commitTransaction();
  console.log("Transaction committed successfully!");
} catch (err) {
  console.error("Transaction aborted:", err.message);
  session.abortTransaction();
} finally {
  session.endSession();
}
```

---

## 16. User Security & Access Control (RBAC)

```javascript
// Switch to admin database
use admin

// 1. Create Superuser (Full cluster administrator)
db.createUser({
  user: "clusterAdmin",
  pwd: "StrongMasterPassword99!",
  roles: [
    { role: "userAdminAnyDatabase", db: "admin" },
    { role: "readWriteAnyDatabase", db: "admin" },
    { role: "clusterAdmin", db: "admin" }
  ]
})

// 2. Create Application-scoped user
use shop
db.createUser({
  user: "shopService",
  pwd: "AppSpecificPassword123!",
  roles: [
    { role: "readWrite", db: "shop" }
  ]
})

// Manage Users
db.changeUserPassword("shopService", "BrandNewPassword2026!")
db.getUser("shopService")
db.dropUser("shopService")
```

---

## 17. Replica Sets & High Availability

```javascript
// Initialize replica set on primary node
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo-node1:27017", priority: 2 },
    { _id: 1, host: "mongo-node2:27017", priority: 1 },
    { _id: 2, host: "mongo-node3:27017", priority: 1 }
  ]
})

// Check replica set status & node roles (PRIMARY/SECONDARY)
rs.status()
rs.conf()

// Replication lag info
rs.printReplicationInfo()
rs.printSecondaryReplicationInfo()

// Add new member
rs.add("mongo-node4:27017")

// Add Arbiter node (participates in elections, holds no data)
rs.addArb("arbiter-node:27017")

// Remove member
rs.remove("mongo-node4:27017")

// Force Primary to step down for election
rs.stepDown(60)
```

---

## 18. Sharding (Horizontal Scaling)

```javascript
// Check sharding topography & balancer state
sh.status()

// Add shard
sh.addShard("shard1RS/shard1-node1:27017,shard1-node2:27017")

// Enable sharding for database
sh.enableSharding("shop")

// Shard collection with Hashed Key (uniform distribution)
sh.shardCollection("shop.users", { _id: "hashed" })

// Shard collection with Ranged Compound Key
sh.shardCollection("shop.orders", { customerId: 1, orderDate: 1 })

// Manage chunk balancer
sh.getBalancerState()
sh.startBalancer()
sh.stopBalancer()
```

---

## 19. Server Diagnostics & Ops

```javascript
// Connection pool & memory stats
db.serverStatus().connections
db.serverStatus().mem

// Active operations running > 2 seconds
db.currentOp({ secs_running: { $gte: 2 } })

// Terminate / Kill a hanging query by operation ID
db.killOp(987654)

// Compact collection to reclaim fragmented disk space
db.runCommand({ compact: "products" })

// Rotate server log files
db.adminCommand({ logRotate: 1 })
```

---

## 20. Terminal CLI Tools

Run these from your system terminal (Bash/Zsh), not inside `mongosh`.

### Backups (`mongodump` & `mongorestore`)
```bash
# Full backup compressed
mongodump --uri="mongodb://localhost:27017" --gzip --out=/backups/$(date +%F)

# Backup single database to an archive file
mongodump --uri="mongodb://localhost:27017" --db=shop --archive=shop.archive --gzip

# Restore database and drop old collections first
mongorestore --uri="mongodb://localhost:27017" --drop --gzip --archive=shop.archive
```

### Import / Export (`mongoexport` & `mongoimport`)
```bash
# Export collection to JSON
mongoexport --uri="mongodb://localhost:27017/shop" -c products --out=products.json --jsonArray

# Export collection to CSV
mongoexport --uri="mongodb://localhost:27017/shop" -c users --type=csv --fields=name,email --out=users.csv

# Import JSON into MongoDB
mongoimport --uri="mongodb://localhost:27017/shop" -c products --file=products.json --jsonArray
```

### Real-Time Live Monitoring
```bash
# Display QPS, lock %, and connection rate every 1 second
mongostat 1

# Display read/write time spent per collection every 1 second
mongotop 1
```

---

## 21. Quick Operator Cheatsheet

| Purpose | Query Operators | Update Modifiers |
| :--- | :--- | :--- |
| **Comparison** | `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin` | — |
| **Logic** | `$and`, `$or`, `$not`, `$nor` | — |
| **Fields** | `$exists`, `$type`, `$expr`, `$regex` | `$set`, `$unset`, `$rename`, `$currentDate` |
| **Math** | `$mod` | `$inc`, `$mul`, `$min`, `$max` |
| **Arrays** | `$all`, `$size`, `$elemMatch` | `$push`, `$addToSet`, `$pop`, `$pull`, `$pullAll` |
| **Positionals**| `$`, `$slice` | `$`, `$[]`, `$[<elem>]` (with `arrayFilters`) |
| **Pipeline** | `$match`, `$project`, `$group`, `$unwind`, `$lookup`, `$facet`, `$setWindowFields`, `$out`, `$merge` | (Pipeline updates supported in `updateOne/updateMany`) |
