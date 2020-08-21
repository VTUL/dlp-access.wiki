The metadata drives many functions and display in the GeoBlacklight application. The following table indicates which elements will cause errors if missing in the metadata and how each interacts with a default installation of GeoBlacklight:

|Element name         |Application errors if missing value                                                 |Application interaction                                                           |
|---------------------|------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
|dc_identifier      |                                                                                    |                                                                               |
|dc_rights          |record will not display                                                             |displays padlock icon, controls layer access, and `Access` facet                                |
|dc_title           |if missing, slug will display as title                                              |Title field on show page                                                       |
|dct_provenance     |            |displays institutional icon, `Institution` facet, and "Held by" field on show page|
|dc_creator        |                                                                                    |`Author` facet and field on show page                                            |
|dc_description     |                                                                                    |Description field on show page                                                 |
|dc_format          | 	|                      |
|dc_language       |                                                                                    |                                                                               |
|dc_publisher      |                                                                                    |`Publisher` facet and field on show page                                         |
|dc_source         |                                                                                    |enables data relations widget                                                  |
|dc_subject        |                                                                                    |`Subject` facet and field on show page                                           |
|dc_type            |                                                                                    |                                                                               |
|dct_isPartOf      |                                                                                    |`Collection` facet                                                               |
|dct_issued         |                                                                                    |                                                                               |
|dct_references     |                                                                                    |Used for all external links and associated display                             |
