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

***

# Create object

- **Endpoint:** `/api/v1/buckets/{bucketID}/objects`
- **Method:** `POST`
- **Headers:** `'Content-Type: multipart/form-data'`
- **Request Body:**
  - file: required
- **Response:**
  - id: uuid, the id of the object
  - name: string, the name of the file
  - extension: string, the extension of the file
  - bucket_id: uuid, the bucket parent id of the object
- **Example Request:**

```
curl --location 'localhost:80/buckets/c749ddc9-1378-4e42-9193-75d8ee83f736/objects' \
--form 'file=@"/C:/Users/Temp/Pictures/example.jpeg"'
```
