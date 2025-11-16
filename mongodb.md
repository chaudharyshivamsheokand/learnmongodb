    # ⭐ **MongoDB Learning Roadmap (We will cover all)**

### **LEVEL 1 – Basics**

1. What is MongoDB?
2. MongoDB Database → Collection → Document
3. Basic CRUD
4. Query filters
5. Projections
6. Sorting, limit, skip

### **LEVEL 2 – Intermediate**

7. Update operators ($set, $inc, $push, $pull...)
8. Indexes
9. Relations (Embedding vs Referencing)
10. Aggregation Framework

### **LEVEL 3 – Advanced**

11. Schema design rules
12. Transactions
13. MongoDB Atlas (Cloud DB)
14. MongoDB with Node.js (Mongoose & native driver)

---

Before we start:
👉 **Open mongosh**

```bash
mongosh
```

---

# 📘 **LEVEL 1 – BASICS**

---

# **1. What is MongoDB?**

MongoDB is:

* NoSQL database
* Stores data as **documents (JSON objects)**
* Flexible schema
* Very fast for large apps
* Perfect for apps like Amazon, Flipkart, Facebook, etc.

---

# **2. Structure of MongoDB**

### ✔ **Database**

Container (like MySQL database)

### ✔ **Collection**

Like a table, but without fixed columns.

### ✔ **Document**

A JSON object.

Example document:

```json
{
  "name": "Shivam",
  "age": 22,
  "skills": ["React", "Node", "MongoDB"]
}
```

---

# **3. Create database**

```js
use mydb
```

---

# **4. Create collection & Insert**

```js
db.users.insertOne({
  name: "Shivam",
  age: 22,
  city: "Hisar"
})
```

---

# **5. Insert multiple**

```js
db.users.insertMany([
  { name: "Aman", age: 25 },
  { name: "Pooja", age: 27 }
])
```

---

# **6. Find documents**

Find all:

```js
db.users.find()
```

Find one:

```js
db.users.findOne({ name: "Shivam" })
```

---

# **7. Filters**

```js
db.users.find({ age: { $gt: 23 } })     // > 23
db.users.find({ age: { $lte: 25 } })    // <= 25
db.users.find({ city: "Hisar" })
```

---

# **8. Projection (select fields)**

```js
db.users.find({}, { name: 1, age: 1, _id: 0 })
```

---

# **9. Sorting**

```js
db.users.find().sort({ age: 1 })   // ascending
db.users.find().sort({ age: -1 })  // descending
```

---

# **10. Limit, Skip**

```js
db.users.find().limit(5)
db.users.find().skip(5)
```

---
Great! Let's start **LEVEL 2 (Intermediate MongoDB)**.
This is where you learn the power of MongoDB—updates, arrays, indexes, relations, aggregation.

---

# ⭐ LEVEL 2 — INTERMEDIATE MONGODB

---

# 🔥 **1. Update Documents**

### **1️⃣ `$set` → update specific fields**

```js
db.users.updateOne(
  { name: "Shivam" },
  { $set: { age: 23, city: "Delhi" } }
)
```

---

### **2️⃣ `$inc` → increase/decrease number**

```js
db.users.updateOne(
  { name: "Aman" },
  { $inc: { age: 1 } }   // age +1
)
```

---

### **3️⃣ `$unset` → remove field**

```js
db.users.updateOne(
  { name: "Pooja" },
  { $unset: { city: "" } }
)
```

---

---

# 🗑 **2. Delete documents**

### Delete one

```js
db.users.deleteOne({ name: "Aman" })
```

### Delete many

```js
db.users.deleteMany({ age: { $lt: 20 } })
```

---

# 📚 **3. Working with Arrays**

MongoDB arrays are extremely powerful.

---

### **1️⃣ `$push` → add item to array**

```js
db.users.updateOne(
  { name: "Shivam" },
  { $push: { skills: "Node.js" } }
)
```

---

### **2️⃣ `$addToSet` → add only if not exists**

```js
db.users.updateOne(
  { name: "Shivam" },
  { $addToSet: { skills: "React" } }
)
```

---

### **3️⃣ `$pull` → remove from array**

```js
db.users.updateOne(
  { name: "Shivam" },
  { $pull: { skills: "React" } }
)
```

---

### **4️⃣ `$push` with multiple + sort (Advanced)**

```js
db.users.updateOne(
  { name: "Shivam" },
  {
    $push: {
      projects: {
        $each: [
          { title: "Ecom App", year: 2024 },
          { title: "Social App", year: 2025 }
        ],
        $sort: { year: -1 }
      }
    }
  }
)
```

---

# ⚡ **4. Indexes (Boost Performance)**

Indexes make queries very fast.

### Create index

```js
db.users.createIndex({ name: 1 })
```

### Unique index

```js
db.users.createIndex({ email: 1 }, { unique: true })
```

### Check all indexes

```js
db.users.getIndexes()
```

---

# 🧩 **5. Relations (Embedding vs Referencing)**

MongoDB has two ways to create relationships:

---

## **1️⃣ Embedding (best for related data)**

Store nested objects.

Example:

```js
{
  name: "Shivam",
  address: {
    city: "Hisar",
    pin: 125001
  }
}
```

Good for: user profile, comments inside post, product specs.

---

## **2️⃣ Referencing (foreign key style)**

Store ID of another collection.

Example:

**users**

```js
{
  _id: ObjectId("123"),
  name: "Shivam"
}
```

**orders**

```js
{
  user_id: ObjectId("123"),
  product: "Mobile"
}
```

Use referencing when:

✔ data is large
✔ data reused in many places
✔ frequent updates

---

# 🔥 **6. Aggregation Framework (Most important part)**

Aggregation = advanced data processing (like SQL GROUP BY + JOIN + FILTER)

---

### **1️⃣ `$match` → filter**

```js
db.users.aggregate([
  { $match: { age: { $gt: 20 } } }
])
```

Chalo in sabko **super easy**, **real examples**, **0 confusion** ke saath samajhte hain 👇👇

---

# 🧩 Sample Data (imagine this is your users collection)

```js
[
  { name: "Sam", age: 25, city: "Delhi" },
  { name: "Aman", age: 30, city: "Delhi" },
  { name: "Karan", age: 35, city: "Hisar" },
  { name: "Ravi", age: 28, city: "Hisar" }
]
```

---

# ✅ **1) `$avg` → Average nikalna**

City wise **average age** chahiye?

```js
db.users.aggregate([
  {
    $group: {
      _id: "$city",
      avgAge: { $avg: "$age" }
    }
  }
])
```

### ✔ Output:

```
Delhi → (25 + 30) / 2 = 27.5  
Hisar → (35 + 28) / 2 = 31.5
```

---

# ✅ **2) `$max` → Maximum value**

City wise **oldest user age**:

```js
db.users.aggregate([
  {
    $group: {
      _id: "$city",
      maxAge: { $max: "$age" }
    }
  }
])
```

✔ Output:

```
Delhi → 30  
Hisar → 35
```

---

# ✅ **3) `$min` → Minimum value**

City wise **youngest user age**:

```js
db.users.aggregate([
  {
    $group: {
      _id: "$city",
      minAge: { $min: "$age" }
    }
  }
])
```

✔ Output:

```
Delhi → 25  
Hisar → 28
```

---

# ✅ **4) `$push` → Values ko list me jama karna**

City wise **saare names list** me chahiye?

```js
db.users.aggregate([
  {
    $group: {
      _id: "$city",
      users: { $push: "$name" }
    }
  }
])
```

✔ Output:

```
Delhi → ["Sam", "Aman"]
Hisar → ["Karan", "Ravi"]
```

📌 **$push = list banane ka kaam karta hai**

---

# ✅ **5) `$lookup` → JOIN (SQL join jaisa)**

Chalo socho dono collections hai:

### users

```
{ _id: 1, name: "Shivam" }
```

### orders

```
{ user_id: 1, product: "Mobile" }
{ user_id: 1, product: "Laptop" }
```

### Ab join karna hai:

User + uske orders.

```js
db.users.aggregate([
  {
    $lookup: {
      from: "orders",          // kis collection se join karna hai
      localField: "_id",       // users ka kaunsa field match karna hai
      foreignField: "user_id", // orders ka kaunsa field match karna hai
      as: "ordersList"         // output array ka naam kya hoga
    }
  }
])

```

✔ Output:

```
{
  name: "Shivam",
  userOrders: [
    { user_id: 1, product: "Mobile" },
    { user_id: 1, product: "Laptop" }
  ]
}
```

📌 **$lookup = JOIN**
Users + Orders → combined data



Chalo **MongoDB `$lookup`** ko bilkul easy language me example ke sath samajhte hain — aur tumhare hi data par.

---

# ✅ `$lookup` kya hota hai?

MongoDB me `$lookup` ek **JOIN** jaisa hota hai (SQL join ka MongoDB version).

* Ek collection ke documents ko **dusre collection** ke documents ke sath **match** karta hai.
* Result me combined data deta hai.

---

# 🧠 Tumhara Document (users collection)

```json
{
  _id: ObjectId('6919e0ebdc021c187cf2ffc1'),
  name: 'Shivam',
  age: 23,
  city: 'Hisar',
  email: 'shivamsheokand@gmail.com',
  ordersList: []
}
```

Now imagine:

* `users` collection me user store hai
* `orders` collection me user ke orders store honge

Example (orders collection):

```json
{
  _id: ObjectId("order121"),
  userId: ObjectId("6919e0ebdc021c187cf2ffc1"),
  product: "iPhone 15",
  price: 80000
}
```

---

# 🔥 Ab `$lookup` ka simple example

## ✔ Goal:

User ke saare orders uske data ke andar show karna.

### 📌 Query:

```js
db.users.aggregate([
  {
    $lookup: {
      from: "orders",            // kis collection se join karna
      localField: "_id",         // users ka field
      foreignField: "userId",    // orders collection ka field
      as: "ordersList"           // output ka naam
    }
  }
]);
```

---

# 🎯 Output (samajhne layak format)

```json
{
  _id: "6919e0ebdc021c187cf2ffc1",
  name: "Shivam",
  age: 23,
  city: "Hisar",
  email: "shivamsheokand@gmail.com",
  ordersList: [
    {
      _id: "order121",
      userId: "6919e0ebdc021c187cf2ffc1",
      product: "iPhone 15",
      price: 80000
    }
  ]
}
```

---

# 🧠 Easy Explanation (Hinglish):

* `localField: "_id"` → user ka id uthao
* `foreignField: "userId"` → orders me jaha userId match karta hai wo uthao
* Jaha match ho usko `ordersList` me daal do
* Result ek combined document ban jata hai

**Bilkul SQL join jaisa.**

---

# 🎉 SUPER EASY SUMMARY TABLE

| Operator  | Kaam              | Example              |
| --------- | ----------------- | -------------------- |
| `$avg`    | Average nikalna   | Average age          |
| `$max`    | Sabse badi value  | Max age              |
| `$min`    | Sabse choti value | Min age              |
| `$push`   | List banana       | City wise names list |
| `$lookup` | Join              | Users + Orders       |


---

### **2️⃣ `$group` → group + count**

```js
db.users.aggregate([
  { $group: { _id: "$city", total: { $sum: 1 } } }
])
```

---

### **3️⃣ `$project` → select fields**

```js
db.users.aggregate([
  { $project: { name: 1, skills: 1, _id: 0 } }
])
```

---

### **4️⃣ `$sort`**

```js
db.users.aggregate([
  { $sort: { age: -1 } }
])
```

---

### **5️⃣ Combine everything**

Find top 3 oldest users in Delhi:

```js
db.users.aggregate([
  { $match: { city: "Delhi" } },
  { $sort: { age: -1 } },
  { $limit: 3 }
])
```

---


Great! Now we enter **LEVEL 3 — Advanced MongoDB**, where you learn real-world backend skills used in production apps (Amazon-style).

---

# ⭐ LEVEL 3 — ADVANCED MONGODB

---

# 🔶 **1. Schema Design (VERY IMPORTANT)**

MongoDB does **not** enforce schema, but **good schema design = high performance**.

There are only **two ways** to structure data:

---

## **📌 A. Embedding (Nested Objects)**

### When to use it:

✔ Data is **small**
✔ Data is **not reused**
✔ Data loaded **together**
✔ Example: User → Addresses, Comments, Specs, Reviews

Example:

```json
{
  "name": "Shivam",
  "addresses": [
    { "city": "Hisar", "pin": 125001 },
    { "city": "Delhi", "pin": 110001 }
  ]
}
```

**Fastest method**
No joins needed.

---

## **📌 B. Referencing (Separate Collections)**

Use when data is:

✔ Large
✔ Shared in many places
✔ Frequently updated
✔ Needs JOIN-like queries

Example:

**User**

```json
{ "_id": 1, "name": "Shivam" }
```

**Orders**

```json
{ "user_id": 1, "total": 4500 }
```

You later join them using aggregation `$lookup`.

---

# 🔶 **2. Transactions (like SQL transactions)**

MongoDB supports **ACID transactions** (multi-document).

Use in:

* Payment
* Order placement
* Wallet balance update

Example (pseudo):

```js
session = db.getMongo().startSession()
session.startTransaction()

try {
  session.getDatabase("shop").users.updateOne(
    { _id: 1 },
    { $inc: { wallet: -500 } },
    { session }
  )

  session.getDatabase("shop").orders.insertOne(
    { user: 1, amount: 500 },
    { session }
  )

  session.commitTransaction()
} catch (e) {
  session.abortTransaction()
}
```

---

# 🔶 **3. `$lookup` (JOIN in MongoDB)**

JOIN users + orders:

```js
db.users.aggregate([
  {
    $lookup: {
      from: "orders",
      localField: "_id",
      foreignField: "user_id",
      as: "orders"
    }
  }
])
```

Result:

```json
{
  "name": "Shivam",
  "orders": [
    { "user_id": 1, "amount": 4500 },
    { "user_id": 1, "amount": 12000 }
  ]
}
```

---

# 🔶 **4. User Roles, Authentication & Security**

Create admin user:

```js
use admin
db.createUser({
  user: "root",
  pwd: "StrongPassword123",
  roles: ["root"]
})
```

Connect with user:

```bash
mongosh --username root --authenticationDatabase admin
```

---

# 🔶 **5. MongoDB Atlas (Cloud Database)**

Atlas gives free cloud MongoDB (perfect for React Native/Node.js apps).

Steps:

1. Go to cloud.mongodb.com
2. Create free cluster
3. Whitelist `0.0.0.0/0`
4. Create user
5. Get connection string like:

```
mongodb+srv://user:pass@cluster0.abcd.mongodb.net/mydb
```

Use directly in Node.js backend.

---

# 🔶 **6. MongoDB + Node.js (Native Driver)**

Install driver:

```bash
npm install mongodb
```

Connect:

```js
const { MongoClient } = require("mongodb");
const client = new MongoClient("mongodb://localhost:27017");

async function run() {
  await client.connect();
  const db = client.db("test");
  const users = db.collection("users");

  const data = await users.find().toArray();
  console.log(data);
}

run();
```

---

# 🔶 **7. MongoDB + Node.js using Mongoose (Most Popular)**

Install:

```bash
npm install mongoose
```

Connect:

```js
const mongoose = require("mongoose");

mongoose.connect("mongodb://localhost:27017/mydb");
```

Create schema:

```js
const User = mongoose.model("User", {
  name: String,
  age: Number,
  skills: [String]
});
```

Insert:

```js
await User.create({ name: "Shivam", age: 22 });
```

Find:

```js
const data = await User.find({ age: { $gt: 20 } });
```

---

# 🔶 **8. Real E-commerce MongoDB Schema (PRO Level)**

### Users

```js
{
  name: "Shivam",
  email: "shivam@gmail.com",
  addresses: [...],
  orders: [...],
}
```

### Products

```js
{
  title: "iPhone 15",
  price: 79999,
  stock: 50,
  category: "Mobiles",
  specs: { ram: "8GB", storage: "128GB" }
}
```

### Orders

```js
{
  user_id: ObjectId("..."),
  items: [
    { product_id: "...", qty: 2 }
  ],
  payment_status: "PAID"
}
```

This design can handle millions of users/products.

---

# 🎉 LEVEL 3 Complete!

You now know:
✔ Schema design
✔ Transactions
✔ Joins
✔ Security
✔ Atlas
✔ Node.js integration
✔ Real-world app structures

---

🔥 **Welcome to LEVEL 4 — Expert MongoDB**
This level teaches you **production-grade database engineering** — the knowledge used at Amazon, Netflix, Uber, Zomato scale apps.

After this, you’ll think like a **DB Architect**, not just a developer.

---

# ⭐ LEVEL 4 — EXPERT MONGODB

---

# 🔥 **1. Replication (High Availability)**

Replication = **same database copied on 3+ servers**.

### Why use it?

✔ No downtime
✔ Automatic failover
✔ Read scaling
✔ Data protection

A replica set usually has:

1. **Primary** → accepts writes
2. **Secondary** → read-only copies
3. **Arbiter** → helps with elections

---

### Replica Set Architecture

```
          writes
Client  -----> PRIMARY
                 |
          sync   |
                 v
        SECONDARY ----- SECONDARY
```

---

### Start a replica set (local development)

```
mongod --replSet rs0 --port 27017 --dbpath ./data1
mongod --replSet rs0 --port 27018 --dbpath ./data2
mongod --replSet rs0 --port 27019 --dbpath ./data3
```

Initialize:

```js
rs.initiate()
```

View status:

```js
rs.status()
```

---

# 🔥 **2. Sharding (Horizontal Scaling)**

Sharding = splitting data across **multiple servers**.

Used by large companies to manage:

✔ Very large data (TB / PB)
✔ Heavy read/write traffic
✔ Complex queries

---

### Example

Products split across shards:

* Shard 1 → A–M
* Shard 2 → N–Z

MongoDB router (mongos) redirects queries to correct shard.

---

### When to use sharding?

✔ 10+ million users
✔ Very large collections
✔ Heavy write load
✔ Multi-region apps

Not needed for small/medium apps.

---

# 🔥 **3. Performance Optimization**

This is where most engineers fail. You’ll learn how to make MongoDB **10x faster**.

---

## **A. Create Proper Indexes**

### Single field

```js
db.users.createIndex({ email: 1 })
```

### Compound index (important)

```js
db.users.createIndex({ age: 1, city: 1 })
```

### Text index

```js
db.products.createIndex({ title: "text", description: "text" })
```

---

## **B. Use Projection (select only required fields)**

Bad:

```js
db.users.find({ city: "Delhi" })
```

Good:

```js
db.users.find({ city: "Delhi" }, { name: 1, email: 1 })
```

---

## **C. Avoid `$regex` without index**

Bad (slow):

```js
db.users.find({ name: /shiv/ })
```

Good (fast):

```js
db.users.find({ name: /^shiv/i })
```

---

## **D. Always index fields used in `$lookup`**

```js
db.orders.createIndex({ user_id: 1 })
```

---

# 🔥 **4. Change Streams (Real-Time MongoDB)**

This is used for:

✔ Real-time notifications
✔ Live dashboards
✔ Chat apps
✔ Order status updates (Swiggy/Zomato)

Example: Listen to database changes in Node.js:

```js
const changeStream = db.collection("orders").watch();

changeStream.on("change", (data) => {
  console.log("New Change:", data);
});
```

Now your backend reacts instantly when data changes.

---

# 🔥 **5. TTL Index (Auto delete documents)**

Used for:
✔ Logs
✔ OTP
✔ Sessions
✔ Temporary data

Example: Delete document after 10 minutes:

```js
db.otp.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 600 }
);
```

Document must contain:

```js
{ createdAt: new Date() }
```

---

# 🔥 **6. Bulk Operations (Super Fast Writes)**

Insert/update/delete thousands of documents in one command.

Example:

```js
db.products.bulkWrite([
  {
    updateOne: {
      filter: { category: "Mobiles" },
      update: { $inc: { stock: -1 } }
    }
  },
  {
    insertOne: {
      document: { title: "New Product", price: 1999 }
    }
  }
])
```

---

# 🔥 **7. Capped Collections (Fixed-size collections)**

Used for:
✔ Log files
✔ Streaming apps
✔ Message queues

Create:

```js
db.createCollection("logs", { capped: true, size: 100000 });
```

---

# 🔥 **8. Server-Side Filters & Aggregation Pipelines in Queries**

MongoDB can process pipelines directly inside find:

```js
db.orders.find({
  $expr: {
    $gt: ["$total", 5000]
  }
})
```

---

# 🔥 **9. Query Planner & Profiling (Find slow queries)**

### Show which index MongoDB uses:

```js
db.users.find({ age: 25 }).explain("executionStats")
```

### Enable profiling:

```js
db.setProfilingLevel(2)
```

View slow queries:

```js
db.system.profile.find()
```

---

# 🔥 **10. Multi-Region Deployment (For big apps)**

Deploy one replica set in India, one in Europe.

MongoDB handles:

* Geo-distributed writes
* Automatic routing
* User nearest-region read

Used by global apps like Uber/Netflix.

---

# 🎉 LEVEL 4 COMPLETED

You now understand MongoDB at **enterprise level**.

You can design and build:

✔ E-commerce databases
✔ Wallet/transaction systems
✔ Real-time apps
✔ Distributed systems
✔ Highly optimized backends

---


🔥 **Welcome to LEVEL 5 — MongoDB MASTER LEVEL**
This is the FINAL and HIGHEST level.
After this, you will think like a **Senior Backend Engineer / Architect**.

Let’s go! 🚀

---

# ⭐ LEVEL 5 — MONGODB MASTER LEVEL

(Enterprise / System Design / Real-World Architecture)

---

# 🔥 **1. Event Sourcing (Store events, not state)**

Normal Database:

```
wallet = 1000
```

Event Sourcing:
Store every change:

```
+100 added
-50 order
-200 recharge
```

To compute balance:

```
sum(events)
```

Used in:

✔ Payments
✔ Wallet systems (Paytm, Razorpay)
✔ Logs
✔ Auditable systems

Example events collection:

```json
{
  "user": "123",
  "type": "CREDIT",
  "amount": 100,
  "timestamp": ISODate()
}
```

Get wallet:

```js
db.walletEvents.aggregate([
  { $match: { user: "123" }},
  { $group: { _id: "$user", balance: { $sum: "$amount" }}}
])
```

---

# 🔥 **2. CQRS (Command Query Responsibility Segregation)**

Split your database layer:

* **Write Model** → Inserts/Updates
* **Read Model** → Optimized for fast reading

Used in large-scale apps.

Example:

### Write DB (normalized)

```json
orders: [{ userId, items, total }]
```

### Read DB (denormalized)

```json
userOrders: [{ userId, latestOrders: [..] }]
```

MongoDB makes this extremely easy because of flexible schema.

---

# 🔥 **3. Redis + MongoDB Hybrid Architecture (Best for Real Apps)**

MongoDB = Permanent storage
Redis = Fast cache

Flow:

```
Client → Redis (cache hit?) → Yes → return  
      → No → MongoDB → set Redis → return
```

Perfect for:

✔ Product listings
✔ User profiles
✔ Home feed
✔ Search suggestions

---

### Example: Cache product

Pseudo Node.js:

```js
const product = await redis.get("product:123");

if(product) return JSON.parse(product);

const prod = await products.findOne({ _id: 123 });

redis.set("product:123", JSON.stringify(prod), "EX", 3600);
return prod;
```

---

# 🔥 **4. Queue System (MongoDB + Kafka / RabbitMQ)**

For large apps, you must avoid heavy operations during API request.

Use queues to process:

* Sending emails
* Order processing
* Notifications
* Data backup
* Analytics

MongoDB stores events, Kafka processes them asynchronously.

---

# 🔥 **5. Multi-Document Distributed Patterns**

Sometimes data is too large for single schema.
Use patterns like:

### ▸ **Bucket Pattern**

Group many small documents into buckets.

Example: Sensor data

```
bucket1 → 01:00 – 02:00
bucket2 → 02:00 – 03:00
```

### ▸ **Subset Pattern**

Store recent few items in same document.

Example:

```json
{
  "user": "shivam",
  "recentOrders": [...last 3 orders...]
}
```

Rest of orders stored separately.

---

### ▸ **Extended Reference Pattern**

Store frequently accessed data inside referencing doc.

Example:

**Product**

```json
{ _id: 1, title: "iPhone 15" }
```

**Order**

```json
{
  product_id: 1,
  product_title: "iPhone 15"   // cached
}
```

This avoids JOIN ($lookup) for common fields.

---

# 🔥 **6. High-Performance Aggregation Patterns**

### **Faceted search** (used by Amazon sidebar filters)

```js
db.products.aggregate([
  { $match: { category: "Mobiles" }},
  {
    $facet: {
      brands: [{ $group: { _id: "$brand", count: { $sum: 1 }}}],
      priceRange: [{ $bucketAuto: { groupBy: "$price", buckets: 5 }}],
      ramOptions: [{ $group: { _id: "$ram" }}]
    }
  }
])
```

This single query powers an entire filter UI.

---

# 🔥 **7. Real-Time Analytics Dashboard**

Use Change Streams + Aggregation.

Example: Live order count

```js
db.orders.watch().on("change", (data) => {
  console.log("New order received:", data);
});
```

This is how Zomato real-time order dashboards work.

---

# 🔥 **8. Designing a Full E-Commerce Database (Amazon-Level)**

Here is the finalized design:

---

## **📌 USERS**

```json
{
  _id,
  name,
  email,
  password,
  addresses: [...],
  wishlist: [...],
  createdAt
}
```

---

## **📌 PRODUCTS**

```json
{
  _id,
  title,
  description,
  brand,
  price,
  stock,
  category,
  images: [...],
  specs: {},
  ratings: { avg: 4.5, count: 124 },
  createdAt
}
```

---

## **📌 CART**

```json
{
  user_id,
  items: [
    { product_id, qty }
  ]
}
```

---

## **📌 ORDERS**

```json
{
  user_id,
  items: [{ product_id, qty, price }],
  total,
  payment_status,
  order_status,
  createdAt
}
```

---

## **📌 REVIEWS**

```json
{
  product_id,
  user_id,
  rating,
  comment,
  createdAt
}
```

---

# 🔥 **9. MongoDB Interview Questions (Senior Level)**

Top questions asked at:

* Amazon
* Microsoft
* Paytm
* Flipkart
* Razorpay
* Swiggy
* Zomato

Examples:

1. Difference between embedding & referencing?
2. When do you use sharding?
3. How does the aggregation pipeline work?
4. What is a replica set?
5. How do you optimize slow queries?
6. What is the bucket pattern?
7. What is write concern & read concern?
8. What are change streams?

If you want, I can give **full answers + examples**.

---

# 🎉 LEVEL 5 COMPLETED — YOU ARE NOW A MONGODB MASTER 🚀

You have learned:

✔ Beginner → Expert → Master
✔ CRUD, Queries, Aggregations
✔ Indexing & optimization
✔ Replication, Sharding
✔ High-scale architecture
✔ Real-world e-commerce schema
✔ Redis + MongoDB
✔ Queue systems
✔ Event sourcing & CQRS
✔ Node.js integration
✔ System design patterns

You now understand MongoDB **better than 95% of developers**.

---

# 🔥 BONUS

If you want, I can provide:

### ✅ MongoDB cheat sheet

### ✅ MongoDB interview preparation

### ✅ MongoDB + Node.js full backend starter code

### ✅ MongoDB Atlas production guide

Just tell me **what you want next**.
