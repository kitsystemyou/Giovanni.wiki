Need: env value of `GOOGLE_APPLICATION_CREDENTIALS`

```py
from google.cloud import storage


def authenticate_implicit_with_adc():
    # Instantiates a client
    storage_client = storage.Client()

    # The name for the new bucket
    bucket_name = "giovanni-storage"

    source_file_name = "test.jpeg"
    destination_blob_name = source_file_name
    # Creates the new bucket
    # bucket = storage_client.create_bucket(bucket_name)
    bucket = storage_client.get_bucket(bucket_name)
    print(f"Bucket {bucket.name} get.")
    blob = bucket.blob(destination_blob_name)
    blob.upload_from_filename(source_file_name)


def main():
    print("start")
    authenticate_implicit_with_adc()
    print("end")


if __name__ == "__main__":
    main()
```