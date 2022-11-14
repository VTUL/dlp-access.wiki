This is an overview of the VTDLP Metadata Elements, Version 1.0.
## Brief

| Default Label 		| Metadata Header| Value| Multi-valued| Required|
|-------------------		|-----------------------|:----------:|:------:|:------:|
| Citation	                | `bibliographic_citation`|String|
| Circa	                        | `circa`|String|
| Contributor           	| `contributor`|String|X|
| [Creator](#creator)	                | `creator`|String|X|
| [Description](#description)	| `description`|String|X|
|  	| `display_date`|String||
|  	| `end_date`|String||
|  	| `explicit`|Boolean||
|  	| `extent`|String||
| [Format](#format) 	| `format`|String|X|
| [Identifier](#identifier)	| `identifier`|String||X|
| [Language](#language)		| `language`|String|X|
| Location		| `location`|String|X|
| Medium                | `medium`|String|X|
| [Provenance](#provenance)	| `provenance`|String|X|
| [Reference](#references)	| `reference`|String|X|
| Related URL	| `related_url`|String|X|
| Repository	| `repository`|String|X|
| Repository Type	| `repository_type`|String|X|
| Rights Holder	| `rights_holder`|String||
| Rights Statement	| `rights_statement`|String||
| [Source](#source)		| `source`|String|X|
| Start Date		| `start_date`|String||
| [Subject](#subject)		| `subject`|String|X|
| Tags		| `tags`|String|X|
| [Title](#title)		| `title`|String||X|
| [Type](#type)			| `dc_type`|||
| Visibility	| `visibility`|Boolean||


## Details

### Identifier
| Label							| Identifier|
|:------------------------------|:-----------|
| uri							| `dc_identifier`|
| Required						| yes|
| Type							| string|
| Description					| Unique identifier for layer as a URI. It should be globally unique across all institutions, assumed not to be end-user visible|
| Entry Guidelines				| This is usually in the form of http://institution/id.|
| Controlled Vocabulary			| no|
| Element Set					| Dublin Core Metadata Element Set|
| Example						| "http://purl.stanford.edu/vr593vj7147"|
| Commentary |This field is required, but it is not displayed in the interface.|

### Title
| Label							| Title|
|:------------------------------|:-----------|
| uri							| `dc_title`|
| Required						| yes|
| Type							| string|
| Description					| The name of the resource|
| Entry Guidelines				| Titles should include place names and dates when available.|
| Controlled Vocabulary			| no|
| Element Set					| Dublin Core Metadata Element Set|
| Example						| |

### Provenance
| Label							| Provenance|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dct_provenance`|
| Required						| yes|
| Type							| string|
| Description					| The name of the institution that holds the resource or acts as the custodian for the metadata record|
| Entry Guidelines				| The value for this field should be one of the agreed upon shortened names for each institution. This will embed the correct icon into the search results and item pages.|
| Controlled Vocabulary			| |
| Element Set					| DCMI Metadata Terms|
| Example						| |
| Commentary |This field indicates the institution that contributed the resource. |


### Creator
| Label							| Creator|
|:------------------------------|:---------------------------------------------------------|
| uri 							| `dc_creator`|
| Required						| no|
| Type							| array|
| Description					| The person(s) or organization that created the resource|
| Entry Guidelines				| This may be an individual or an organization. If available, it should match with the Library of Congress Name Authority File.|
| Controlled Vocabulary			| The suggested controlled vocabulary is the [Library of Congress Name Authority File](http://id.loc.gov/authorities/names.html).|
| Element Set					| Dublin Core Metadata Element Set|
| Example						| "George Washington", "Thomas Jefferson"|
| Commentary |The `dc_creator` field is best reserved for instances in which an individual person has collected, produced, or generated analyses of data (as opposed to an agency releasing a data product or resource). See also the comments on `dc_publisher`.|

### Description
| Label| Description|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dc_description`|
| Required						| no|
| Type							| string|
| Description					| At minimum, this is a reiteration of the title in sentence format. Other relevant information, such as data creation methods, data sources, and special licenses, may also be included.|
| Entry Guidelines				| This is a plain text field.|
| Controlled Vocabulary			| no|
| Element Set					| Dublin Core Metadata Element Set|
| Example						| "This polygon shapefile represents boundaries of election districts in New York City. It was harvested from the NYC Open Data Portal."|
| Commentary ||

### Format
| Label							| Format|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dc_format`|
| Required						| yes|
| Type							| string|
| Description					| This indicates the file format of the data.|
| Entry Guidelines				| Choose from set values (see Format list)|
| Controlled Vocabulary			| [Format Controlled Vocabulary](Format-values)|
| Element Set					| Dublin Core Metadata Element Set|
| Example						| ""|
| Commentary | |

### Language
| Label							| Language|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dc_language`|
| Required						| no|
| Type							| array|
| Description					| Indicates the language of the data or map|
| Entry Guidelines				| Spell out language (in English) instead of using the ISO 639-1 code (e.g.,“French” instead of “fra”).|
| Controlled Vocabulary			| no|
| Element Set					| Dublin Core Metadata Element Set|
| Example						| "English"|
| Commentary | This field is intended to indicate the language of the dataset, map, and/or supporting documentation. The most common practice in this community is to spell the name language out in English (e.g., "French").|

### Publisher
| Label							| Publisher|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dc_publisher`|
| Required						| no|
| Type							| array|
| Description					| The organization that made the original resource available|
| Entry Guidelines				| This should always be an organization.|
| Controlled Vocabulary			| The suggested controlled vocabulary is the [Library of Congress Name Authority File](http://id.loc.gov/authorities/names.html).|
| Element Set					| Dublin Core Metadata Element Set|
| Example						| ""|
| |

### Source
| Label							| Source|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dc_source`|
| Required						| no|
| Type							| array|
| Description					| This is used to indicate parent/child relationships between data layers and activates the Data Relations widget in GeoBlacklight|
| Entry Guidelines				| |
| Controlled Vocabulary			| no|
| Element Set					| Dublin Core Metadata Element Set|
| Example						| ""|
| Commentary | |


### Subject
| Label							| Subject|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dc_subject`|
| Required						| no|
| Type							| array|
| Description					| These are theme or topic keywords|
| Entry Guidelines				| These should be consistent and chosen from a controlled vocabulary. Use sentence style capitalization, where only the first word of a phrase is capitalized. [This list](Subjects) shows commonly used terms in GeoBlacklight records.|
| Controlled Vocabulary			| Recommended thesauri are [ISO Topic Categories](https://www2.usgs.gov/science/about/thesaurus-full.php?thcode=15) and Library of Congress Subject Headings.|
| Element Set					| Dublin Core Metadata Element Set|
| Example						| "Census", "Human settlements"|
| Commentary | |

### Type
| Label							| Type|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dc_type`|
| Required						| no|
| Type							| string|
| Description					| This is a general element to indicate the larger genre of the resource|
| Entry Guidelines				| Choose from Dublin Core Type values|
| Controlled Vocabulary			| [Type Controlled Vocabulary](Type-values)|
| Element Set					| Dublin Core Metadata Element Set|
| Example						| "Dataset"|
| Commentary | |


### Is Part Of
| Label							| Is Part Of|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dct_isPartOf`|
| Required						| no|
| Type							| array|
| Description					| Holding entity for the layer, such as the title of a collection|
| Entry Guidelines				| Plain text that is indexed in the Collections facet|
| Controlled Vocabulary			| no|
| Element Set					| [DCMI Metadata Terms](http://dublincore.org/documents/dcmi-terms/)|
| Example						| ""|
| Commentary | |

### Date Issued
| Label							| Date Issued|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dct_issued`|
| Required						| no|
| Type							| string|
| Description					| This is the publication date for the resource|
| Entry Guidelines				| Use any date format, such as the XML Schema dateTime format (YYYY-MM-DDThh:mm:ssZ)|
| Controlled Vocabulary			| no|
| Element Set					| [DCMI Metadata Terms](http://dublincore.org/documents/dcmi-terms/)|
| Example						| "2015-01-01"|
| Commentary | |

### References
| Label							| References|
|:------------------------------|:---------------------------------------------------------|
| uri							| `dct_references`|
| Required						| no|
| Type							| string|
| Description					| This element is a hash of key/value pairs for different types of external links. It integrates external services and references using the CatInterOp approach|
| Entry Guidelines				| See [External References](External-references)|
| Controlled Vocabulary			| [References URIs](External-references)|
| Element Set					| DCMI Metadata Terms|
| Example						||
| Commentary | |
