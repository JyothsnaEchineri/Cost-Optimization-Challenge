
## Overview

This solution implements a cost-efficient, high-performance billing record system by leveraging tiered storage:

- **Primary Storage:** Stores recent billing records (e.g., last 6 months) in a high-performance SQL/NoSQL database (such as Azure Cosmos DB).
- **Secondary Storage:** Archives older records to low-cost object storage (e.g., Azure Blob Storage).
- **Transparent Access Layer:** A middleware service acts as a single API, routing requests to the correct storage tier and providing transparent access to both recent and archived data.

---

## Data Flow

1. **Client/API Layer** sends requests for billing records to the **Middleware Layer**.
2. **Middleware** first queries the **Primary Database** for the requested data.
3. If a record has been archived, the **Metadata Index Table** (in the primary DB) helps locate the record’s location in blob storage.
4. A scheduled **Archival Job** moves old records from the database to object storage and updates the metadata index accordingly.

---

## Archival Script

Python example using Azure SDKs:

```python
from azure.storage.blob import BlobServiceClient
from azure.cosmos import CosmosClient
from datetime import datetime, timedelta
import json

cosmos_client = CosmosClient(url, key)
container = cosmos_client.get_database_client("BillingDB").get_container_client("Records")
blob_service = BlobServiceClient.from_connection_string(blob_conn_str)
blob_container = blob_service.get_container_client("billing-archive")

def archive_old_records():
    threshold = datetime.utcnow() - timedelta(days=90)
    query = f"SELECT * FROM Records r WHERE r.createdAt < '{threshold.isoformat()}'"
    old_records = list(container.query_items(query, enable_cross_partition_query=True))

    for record in old_records:
        blob_name = f"{record['id']}.json"
        blob_container.upload_blob(blob_name, json.dumps(record), overwrite=True)

        # Update metadata index
        container.upsert_item({
            "id": record["id"],
            "blobPath": blob_name,
            "archived": True
        })

        # Optionally delete original record
        container.delete_item(record["id"], partition_key=record["partitionKey"])
```

---

## Retrieval Logic

Transparent API fetches data from the right storage tier based on metadata:

```python
def get_billing_record(record_id):
    record = container.read_item(record_id, partition_key=record_id)
    if not record.get("archived"):
        return record
    else:
        blob_name = record["blobPath"]
        blob_data = blob_container.get_blob_client(blob_name).download_blob().readall()
        return json.loads(blob_data)
```

---

## Key Benefits

- **Cost Optimization:** Recent data is fast and easily accessible; old data is cheap to store.
- **Transparent Access:** API users don’t need to know where data resides.
- **Scalability:** Object storage can handle virtually unlimited archived records.
