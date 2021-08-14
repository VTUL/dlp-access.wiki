## Setting Redirect URL
(in progress)


## Configuring Required Fields
The metadata fields that are required can be customized for the two data types (Archive and Collection) for each individual repository. NOTE: A GUI to customize these fields is currently in development but, for now, administrators must manually edit their "requiredAttributes" records in DynamoDB.

In the `SiteOptions` section of your DynamoDB `Site` record a `requiredAttributes` json object must be added, specifying which fields will be required for "archives" and for "collections." These fields should be specified as an array of Strings. The available metadata fields can be found [here](VTDLP-Metadata-Elements).


### Example
This example shows a `siteOptions` configuration that makes the `identifier`, `thumbnail_path` and `title` fields required for the "archive" data type and the `identifier` and `title` fields required for the "collection" data type.
```
  "siteOptions": {
    "requiredAttributes": {
      "archive": [
        "identifier",
        "thumbnail_path",
        "title"
      ],
      "collection": [
        "identifier",
        "title"
      ]
    }
  },
```