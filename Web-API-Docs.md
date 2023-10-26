# Create bucket

- **Endpoint:** `/api/v1/buckets`
- **Method:** `POST`
- **Headers:** `'Content-Type: application/json'`
- **Request Body:**
  - name: string, required
  - parent_id: uuid, nullable, sometimes
- **Response:**
  - id: uuid, the id of the bucket
  - name: string, the name of the bucket
  - parent_id: uuid, nullable, the bucket parent id of the bucket
- **Example Request:**

```
curl --location 'localhost:80/api/v1/buckets' \
--header 'Content-Type: application/json' \
--data '{
    "name": "my bucket"
}'
```