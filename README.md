# TrustMark Devolved Retrofit Checker Integration

First Published July 26

## Prerequisites

You must request access to the API directly with TrustMark to obtain an API Key.

## API Endpoints

All API endpoints require an x-api-key and tm-api-key which will be issued by TrustMark.

### POST /Bulk

Create a bulk request provided with a Local Authority Project Phase and Key. The response will contain a BulkRequestId which can be used to check the status of the request and retrieve the results once processing is complete.

Request:
```json
{
  "localAuthorityProjectPhase": "West Midlands Combined Authority",
  "localAuthorityProjectKey": "Birmingham"
}
```

Response:
```json
{
  "bulkRequestId": "c0c9dcd9-ceec-45cb-b808-e3341cc483b7",
  "request": {
    "localAuthorityProjectPhase": "West Midlands Combined Authority",
    "localAuthorityProjectKey": "Birmingham"
  }
}
```

### GET /Bulk/{bulkRequestId}/status

Request:
```
https://api.devolved-retrofit-checker.data-hub.org.uk/Bulk/c0c9dcd9-ceec-45cb-b808-e3341cc483b7/filelink
```

Response:
```json
{
  "bulkRequestId": "c0c9dcd9-ceec-45cb-b808-e3341cc483b7",
  "status": "Complete"
}
```

### GET /Bulk/{bulkRequestId}/filelink

Retrieve the file links for a completed bulk request using the BulkRequestId. The file links will provide pre-signed URLs to download the results files, which will be available for a limited time. The data provided will be in JSON format as detailed in the LookupUPRNs endpoint. Large bulk requests are split into multiple files with a maximum of 3000 entries per file.

Request:
```
https://api.devolved-retrofit-checker.data-hub.org.uk/Bulk/c0c9dcd9-ceec-45cb-b808-e3341cc483b7/filelink
```

Response:
```json
{
  "bulkRequestId": "c0c9dcd9-ceec-45cb-b808-e3341cc483b7",
  "files": [
    {
      "fileLink": "https://bucket.s3.eu-west-1.amazonaws.com/eeic/bulk/c0c9dcd9-ceec-45cb-b808-e3341cc483b7.json?X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCWV1LXdlc3QtMSJHMEUCIA1DITNhXXhU7w7obpi8p9K1PgwaXTJDjrNLfBP03xtHAiEAoIdaH%2BgAOKKJeyv4LcgfYCt9kVthd00zls3lPAeLZrQqjQQIdxAFGgwxMTE1OTEwMDAyMjgiDOMzm3kPQEdk23W9oirqA0PnAlNhYpwCv1DcwNiq%2FYfnsPAnpqmJibAYalGNg0s8XCUhDpUkqlEKlqLJxSt3NobkmSkKv6eUKnIb5gWT1NFAJGAzGKk3WwZpuRgZ0VTMxTRCyOfHo4xqAMUiITpv%2B7C36HzGx5Sb21AGWDGJoyX%2FUS%2B1Zxq%2BgfoR7iV01wiezol2HnspmUQtUcaAk%2FxvLk8epnn%2FpX%2FCsUjugAX7eBR%2Fo7toT2rx%2ByEj6IoIfj0KVN1%2FbxNWVHf85xYVdEZBF0LUJuqN80w%2BcLUFSYwEVBrBq4pRTBznj1URuq0d48ADVeo8vch2k2MQO%2FQfw1aR2knzK5jBvDwq%2FPC5531hfEAoZirP%2FdwTJfXjDj9dr8beok8vWWNOuFZojDDek8i6M0F6HXnXppSW2VWqSVL5YNnaD5u2oXOI%2BlwubWQmbtDEwbK%2F3d9D0RIlcy%2BIEvlmjEWXOupw7WA5B7Jx3cytc8dy8SQqrnAE82DH7M9%2Fcea4SQxHad6LsfmNhPbs1oWVQ0hSXqX%2F1AzViwInP%2BuA9Hv%2Feb7nZIPysCLZpeRgxLeMmshyhaKMfS%2FYJMBT3otbrBCeb1xamr8JKRiLVglMytqAZR3lRYBjmOk5u3E3Tq1DZEuY1JPQyZe3Gvq6LhvaSLR3ItXBDf%2B9cZUwvd210gY6ogFte%2BsLBqUDhjVtlClb%2BhTUK6ft8j7mPgvMFOcA6JLg6W%2Bvm%2BbiGiiqVjsnGzp4vcX22rT5mSPv8URsd9GCK%2BkLS1IICA0PWc99p2GpIx3Ka3QugCcuMGhasaP6hN7oWwPvk5RoxUJiWrtxSoXLQD%2BWeWr%2F3YbqP4Adb%2Fdphfnux2918QL%2BtfUBdT2ePWNjtrj42H%2FjICPhmZKMpHeHWsFXaSA%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIART62XRCSNQJPQRH4%2F20260707%2Feu-west-1%2Fs3%2Faws4_request&X-Amz-Date=20260707T212644Z&X-Amz-SignedHeaders=host&X-Amz-Signature=7ad043c1b312dfa8062caf10b70aa6eeb027e00703f1da79e2b8c964f0846831",
      "fileSize": 1884,
      "fileNumber": 1,
      "entryCount": 1
    }
  ]
}
```

## Environments

The API is available in the following environments:

| Environment | URL |
| ----------- | --- |
| UAT | https://api.uat.devolved-retrofit-checker.data-hub.org.uk |
| Production | https://api.devolved-retrofit-checker.data-hub.org.uk |

## Swagger

The Swagger documentation for the API is available at the following URLs:

| Environment | URL |
| ----------- | --- |
| UAT | https://api.uat.devolved-retrofit-checker.data-hub.org.uk/swagger/index.html |
| Production | https://api.devolved-retrofit-checker.data-hub.org.uk/swagger/index.html |

## Metadata

The data returned will contain metadata relating to the data provided and how it may be used.
