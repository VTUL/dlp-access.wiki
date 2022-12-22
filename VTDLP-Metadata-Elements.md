This is an overview of the VTDLP Metadata Elements, Version 1.0.
## Items: Descriptive Metadata

| Metadata Header   | dcterm Header      | Value      | Multi-valued| Required| Commentary|
|-------------------|-----------------------|:----------:|:------:|:------:|:------:|
| `alternative`|dcterms.alternative|String|X|
| `basis_of_record`||String|X|
| `belongs_to`|dcterms.isPartOf|String|X|
| `bibliographic_citation`| dcterms.bibliographicCitation|String|
| `circa`| |String|||Enter "yes" to prepend "Circa" to the display_date and start_date values when displayed on the public site|
| `conforms_to`|dcterms.conformsTo|String|X|
| `contributor`| dcterms.contributor|String|X|
| `coverage`|dcterms.coverage|String|X|
| `created`|dcterms.created|String|X|
| `creator`|dcterms.creator|String|X|
| `date`|dcterms.date|String|X|
| `description`| dcterms.description|String|X|
| `display_date`||String||
| `end_date`||String||
| `explicit`||Boolean||
| `extent`|dcterms.extent|String||
| `format`|dcterms.format|String|X|
| `has_format`|dcterms.hasFormat|String|X|
| `has_part`|dcterms.hasPart|String|X|
| `has_version`|dcterms.hasVersion|String|X|
| `identifier`|dcterms.identifier|String||X|
| `is_format_of`|dcterms.isFormatOf|String|X|
| `is_version_of`|dcterms.isVersionOf|String|X|
| `language`| dcterms.language|String|X|
| `license`|dcterms.license|String|X|
| `location`||String|X|
| `medium`| dcterms.medium|String|X|
| `other_identifier`||String|X|
| `provenance`| dcterms.provenance|String|X|
| `publisher`|dcterms.publisher|String|X|
| `reference`| dcterms.references|String|X|
| `related_url`| dcterms.relation|String|X|
| `repository`||String|X|
| `repository_type`||String|X|
| `resource_type`| dcterms.type	|String|X|
| `rights_holder`| dcterms.rightsHolder|String||
| `rights_statement`| dcterms.rights|String||
| `source`| dcterms.source|String|X|
| `start_date`||String||
| `subject`| dcterms.subject|String|X|
| `tags`||String|X|
| `temporal`|dcterms.temporal|String|X|
| `title`| dcterms.title|String||X|
| `visibility`||Boolean|||Not displayed|

<!-- ## Items: System Metadata
| Metadata Header   |Publicly visible|Commentary|
|-------------------|:----------:|:------:|
| `custom_key`|X|Suggested label is "Permanent Link"|
-->

## Collections: Descriptive Metadata
| Metadata Header   | dcterm Header 		| Value| Multi-valued| Required|Commentary|
|-------------------|-----------------------|:----------:|:------:|:------:|:------:|
| `belongs_to`|dcterms.isPartOf|String|X|
| `bibliographic_citation`| dcterms.bibliographicCitation|String|
| `circa`| |String|
| `creator`| dcterms.creator|String|X|
| `description`| dcterms.description|String|X|
| `display_date`| |String||
| `end_date`| dcterms.date|String||
| `explicit_content`| |Boolean||
| `identifier`| dcterms.identifier|String||X|
| `language`| dcterms.language|String|X|
| `location`| dcterms.coverage|String|X|
| `provenance`| dcterms.provenance|String|X|
| `related_url`| dcterms.relation|String|X|
| `rights_holder`| dcterms.rightsHolder|String||
| `rights_statement`| dcterms.rights|String||
| `source`| dcterms.source|String|X|
| `start_date`| dcterms.created|String||
| `subject`| dcterms.subject|String|X|
| `tags`| |String|X|
| `title`| dcterms.title|String||X|
| `visibility` ||Boolean|||Not displayed|

<!-- ## Collections: System Metadata
| Metadata Header   |Publicly visible|Commentary|
|-------------------|:----------:|:------:|
| `collection_category`||Value is set automatically during ingest|
| `custom_key`|X|Suggested label is "Permanent Link"|
|(not in schema)|X|Collection size is auto-generated|
-->