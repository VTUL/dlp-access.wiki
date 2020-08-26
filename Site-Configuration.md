## Metadata Schema
| Field | Type | Required | RExample | 
| ------------- | ------------- | :----------:| ------|
| analyticsID | String | | UA-4094890-21	 | 
| assetBasePath  | String| | https://img.cloud.lib.vt.edu/sites/html/iawa 
| browseCollections  |  Map  |X||
| contact  |  List  |X|
| displayedAttributes  |  Map  |
| homePage  |  Map  |X|
| searchPage  |  Map  |X|
| siteColor  |  String  || #c52a1d|
| **`siteId`**  |  String |X| iawa   |
| siteName  | String  |X|International Archive of Women in Architecture|
| sitePages  | Map|  | Contains `about` and `terms`. see [sitepages](#sitepages)  |
| siteTitle  |  String |X|  IAWA |

### sitePages
1. `about`

| Field | Type |Required |  Example | 
| ------------- | ------------- |  :----------:|------------- | 
| component | String || AboutPage	 | 
| data_url | String || about.html	 | 
| local_url | String || 	/about	 | 
| text | String |	 |About| 


2. `terms` (Optional)

| Field | Type | Required | Example | 
| ------------- | ------------- |  :----------:|------------- | 
| component | String || PermissionsPage	 | 
| data_url | String || terms.html	 | 
| local_url | String || 	/permissions	 | 
| text | String | |Permissions	 | 
| assets | Map || See [assets](#assets)	 | 

#### assets
| Field | Type | Required | Example | 
| ------------- | ------------- |  :----------:|------------- | 
| download | String |X| https://digitalsc.lib.vt.edu/files/thumbnails/spec_forms/PubPermission.doc	 | 

## Examples
* [Default DynamoDB JSON](default-ddb-json)
* [IAWA DynamoDB JSON](iawa-ddb-json)
* [SWVA DynamoDB JSON](swva-ddb-json)