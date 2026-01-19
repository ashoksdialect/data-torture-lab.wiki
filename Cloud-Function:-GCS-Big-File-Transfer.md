# Cloud Function: GCS Big File Transfer

**Function Name:** `cfn-gcs-big-file-transfer`  
**Trigger Name:** `gcs-big-file-transfer-cfn-trigger`  
**Source Bucket:** `inbound-src-file-receiver/src`  
**Destination Bucket:** `big-file-archival-bucket/bigfiles`  

---

## Overview

This project implements a **Google Cloud Function** that automatically monitors a **source Google Cloud Storage (GCS) bucket** for newly uploaded files and transfers files larger than **2 MB** to a **destination bucket**. Files smaller than 2 MB are left untouched.  

The function is triggered via **Eventarc** whenever a new object is finalized in the source bucket, and it preserves the folder structure when moving files to the destination bucket.

---

## Architecture

inbound-src-file-receiver/src/
        |
        ▼
[Eventarc Trigger: gcs-big-file-transfer-cfn-trigger]
        |
        ▼
[cfn-gcs-big-file-transfer Cloud Function]
        |
        ├── Checks file size (> 2MB)
        |
        ├── Copies large files to:
        |     big-file-archival-bucket/bigfiles/
        |
        └── Logs actions in Cloud Logging
---

## Features

- **Automatic file transfer** for files larger than 2 MB  
- **Preserves folder structure** inside the destination bucket  
- **Cloud Logging** for monitoring each file processed  
- **Environment variable-based configuration** for easy maintenance

---

## Code

The full Cloud Function code is available in the repository:  

[View `cfn-gcs-big-file-transfer` code on GitHub](https://github.com/ashok-rajendran/data-torture-lab/tree/main/cloudfunction/cfn-gcs-big-file-transfer)

---

## Deployment Steps

1. **Create the Cloud Function**  
   - Name: `cfn-gcs-big-file-transfer`  
   - Runtime: Python 3.11+  
   - Entry point: `process_gcs_file`  
   - Environment Variable:  
     ```
     DESTINATION_BUCKET = big-file-archival-bucket
     ```

2. **Create Eventarc Trigger**  
   - Name: `gcs-big-file-transfer-cfn-trigger`  
   - Event provider: Cloud Storage  
   - Event type: `google.cloud.storage.object.v1.finalized`  
   - Source bucket: `inbound-src-file-receiver`  
   - Prefix: `src/`  
   - Destination: Cloud Function `cfn-gcs-big-file-transfer`

3. **Set Permissions**  
   - Cloud Function service account (e.g., `<PROJECT_NUMBER>@developer.gserviceaccount.com`) must have:
     - `Storage Object Creator` role on `big-file-archival-bucket`  

---

## Testing the Function

1. Upload a file to `inbound-src-file-receiver/src/`:

   - File > 2 MB → should be copied to `big-file-archival-bucket/bigfiles/`  
   - File ≤ 2 MB → should remain in source bucket

2. Check **Cloud Logging** for your function:

### Example log for a file > 2MB
```
Copied src/file1.txt to big-file-archival-bucket/bigfiles/file1.txt
```

### Example log for a file ≤ 2MB
```
File Size <= 2MB, no action required
```

3. Verify the **destination bucket** contains the copied file with correct path.

### File size >= 2MB:
```
File with path - big-file-archival-bucket/bigfiles/file1.txt
```
---

## Notes

- The function only processes files under `src/` in the source bucket.  
- The **folder structure** from the source bucket is preserved under `bigfiles/` in the destination bucket.  
- Using **environment variables** allows changing the destination bucket without modifying code.

---

## Repository File Structure

```
cloudfunction/
└── cfn-gcs-big-file-transfer/
    ├── main.py            # Cloud Function code
    ├── requirements.txt   # Dependencies
```
