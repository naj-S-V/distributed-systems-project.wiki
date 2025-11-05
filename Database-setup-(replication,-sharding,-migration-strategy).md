# 🗄️ Database Setup — Replication, Sharding & Migration Strategy

This page describes the database architecture, sharding configuration, and the schema migration process implemented in our project.  
Our setup aims to demonstrate **scalable data management**, **availability through replication**, and **smooth schema evolution** with zero downtime.

---

## 1. Overview

The project uses **MongoDB** as its main data store.  
Each environment (Development, Test, Production) has its own sharded cluster deployed inside its respective Kubernetes namespace:

| Environment | Namespace | Cluster Address | Database Name |
|--------------|------------|------------------|----------------|
| Development | `dev` | `mongodb://mongos.dev.svc.cluster.local:27017` | `shortener_dev` |
| Test | `test` | `mongodb://mongos.test.svc.cluster.local:27017` | `shortener_test` |
| Production | `prod` | `mongodb://mongos.prod.svc.cluster.local:27017` | `shortener_prod` |

Each cluster contains:
- **1 Config Server** (manages metadata)
- **2 Shards**, each a replica set of 2 nodes
- **1 Mongos Router** (entry point for applications)

All data writes and reads go through the `mongos` router, ensuring transparent sharding and automatic load distribution.

---

## 2. Replication & Sharding Architecture

### 🧩 Replica Sets
Each shard is configured as a **replica set** with:
- 1 Primary node (handles writes)
- 1 Secondary node (read replica / failover)

This configuration provides:
- **High availability**: automatic election if the primary fails
- **Read scalability**: optional read preference towards secondaries
- **Data durability**: all writes are replicated across nodes

### ⚙️ Sharding
MongoDB is configured for **horizontal sharding** to scale data distribution.

| Component | Role |
|------------|------|
| `rs-config` | Config server replica set (metadata) |
| `rs-shard1` | Shard 1 (primary + secondary) |
| `rs-shard2` | Shard 2 (primary + secondary) |
| `mongos` | Query router |

The sharded database is named `shortener_<namespace>`, and the main collection (`short_links`) is sharded using a **hashed index** on `_id`:

```js
sh.enableSharding("shortener_test")
sh.shardCollection("shortener_test.short_links", { _id: "hashed" })
```

This ensures even data distribution and efficient parallelism across shards.

---

## 3. Database Initialization

When a new namespace is deployed (e.g., `test`), MongoDB is initialized using:
```bash
kubectl apply -f k8s/db/mongodb-sharded.yaml -n test
kubectl apply -f k8s/db/init-mongo-job.yaml -n test
```

The job performs:
- Replica set initiation (`rs.initiate`)
- Shard registration (`sh.addShard`)
- Router configuration (`mongos`)
- Database and index creation

You can verify the cluster status using:
```bash
kubectl exec -it deploy/mongos -n test -- mongosh --eval "sh.status()"
```

---

## 4. Migration Strategy

While production systems often use tools like **MongoDB Migrate** or **Liquibase**, our project includes a **simplified in-app migration mechanism** to demonstrate the concept without requiring external pipelines.

### 🔧 Principle

The migration logic is built directly into the **Flask web application**, under the `/run_migration` endpoint.

This provides a simple but functional way to apply schema updates safely across the environment.

**Example migration:**
```python
@app.route("/run_migration", methods=["POST"])
def run_migration():
    # Adds a 'category' field to existing documents (if missing)
    result = db.ShortLink.update_many(
        {"category": {"$exists": False}},
        {"$set": {"category": "general"}}
    )
    return jsonify({
        "success": True,
        "message": f"Migration applied: {result.modified_count} documents updated."
    })
```

The migration is **idempotent** (safe to rerun) and can include any database modification:
- Adding or renaming fields
- Creating new indexes
- Backfilling or normalizing existing data

---

## 5. How to Run a Migration

### From the Web App
1. Open the app in your browser (e.g. [http://localhost:5000](http://localhost:5000))
2. Click **“Run Migration”** on the main page  
3. The app executes the operation and displays a success message

### From CLI (alternative)
```bash
kubectl exec -it deploy/scalable-app -n test -- curl -X POST http://localhost:5000/run_migration
```

To check migration status:
```bash
kubectl exec -it deploy/scalable-app -n test -- curl http://localhost:5000/api/migration_status
```

---

## 6. Schema Compatibility

The application templates (`links.html`, `stats.html`) are built to remain compatible before and after migrations:
- Missing fields (e.g. `category`) are displayed as `"N/A"`
- Queries ignore new fields if not present
- No downtime: older documents still function normally

This ensures smooth schema evolution across environments.

---

## 7. Refreshing the Test Database from Production

To simulate a real-world scenario, a job can refresh the test environment from production data:

```bash
kubectl apply -f k8s/db/refresh-test-from-prod.yaml
```

It performs:
1. Dump from production (`mongodump`)
2. Optional anonymization of sensitive data (e.g. IPs, emails)
3. Restore into the `test` namespace

This guarantees test data consistency while respecting privacy constraints.

---

## 8. Summary

| Feature | Description | Demonstration |
|----------|--------------|----------------|
| **Replication** | Each shard is a replica set with failover | `rs.status()` |
| **Sharding** | Data distributed via `_id` hashed key | `sh.status()` |
| **Namespace Isolation** | Independent DBs per environment | `shortener_dev/test/prod` |
| **Schema Migration** | Executed via `/run_migration` Flask route | Web UI |
| **Data Refresh** | Test refreshed from Prod (optional anonymization) | `refresh-test-from-prod.yaml` |

---

## 9. Future Improvements

For a production-ready workflow:
- Integrate migrations into the **CI/CD pipeline** (automatic trigger after rollout)
- Add migration versioning (e.g., `001_add_field.py`, `002_create_index.py`)
- Include rollback support
- Add Prometheus metrics for replication lag and sharding health
