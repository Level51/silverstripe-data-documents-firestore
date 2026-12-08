# Firestore Adapter for Data Documents

See main repository [Data Documents](https://github.com/Level51/silverstripe-data-documents) for instructions.

## Installation

```
composer require level51/silverstripe-data-documents-firestore
```

Version 0.2 requires Data Documents 0.3 and supports Silverstripe Framework 4, 5 and 6.
When upgrading an application that requires both packages directly, update both Composer constraints together.
`read()` returns `null` for a missing Firestore document and an array for an existing document.

## Configuration

| Environment Variable           | Description                                                          | Required |
|--------------------------------|----------------------------------------------------------------------|----------|
| FIREBASE_PROJECT               | Firebase Project ID                                                  | Yes      |
| GOOGLE_APPLICATION_CREDENTIALS | Credentials for Firebase Project (JSON object or absolute file path) | Yes      |
| FIRESTORE_EMULATOR_HOST        | URL (and Port) of local Firestore Emulator                           | No       |
