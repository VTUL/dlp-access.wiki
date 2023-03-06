This is an overview of the VTDLP Metadata Elements, Version 1.0.
## Items: Descriptive Metadata

| Metadata Header   | dcterm Header      | Value      | Multi-valued| Required| Comments & Suggested Usage|
|-------------------|-----------------------|:----------:|:------:|:------:|:------:|
| [`alternative`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/alternative)|dcterms.alternative|String|X||An alternative name for the resource.|
| [`basis_of_record`](https://dwc.tdwg.org/terms/#dwc:basisOfRecord)||String|X||The specific nature of the data record.|
| [`belongs_to`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/isPartOf)|dcterms.isPartOf|String|X||A related resource in which the described resource is physically or logically included.|
| [`bibliographic_citation`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/bibliographicCitation)| dcterms.bibliographicCitation|String|||A bibliographic reference for the resource.|
| `circa`| |String|||Enter "yes" to prepend "Circa" to the display_date on the site|
| [`conforms_to`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/conformsTo)|dcterms.conformsTo|String|X||An established standard to which the described resource conforms.|
| [`contributor`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/contributor)| dcterms.contributor|String|X||An entity responsible for making contributions to the resource.|
| [`coverage`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/coverage)|dcterms.coverage|String|X||The spatial or temporal topic of the resource, spatial applicability of the resource, or jurisdiction under which the resource is relevant.|
| [`created`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/created)|dcterms.created|String|X||Date of creation of the resource.|
| [`creator`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/creator)|dcterms.creator|String|X||An entity responsible for making the resource.|
| [`date`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/date)|dcterms.date|String|X||A point or period of time associated with an event in the lifecycle of the resource.|
| [`description`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/description)| dcterms.description|String|X||A free-text account of the resource.<br> This element will accept rich text formatted with HTML tags.|
| `display_date`||String|||A date to display in the site. Can be in any format.|
| `end_date`||String|||If the item has a date range, then also include an end date for the range in this field. Format it the same way as start_date using yyyy/mm/dd|
| `explicit`||Boolean|||Indicates whether this item contains explicit content|
| [`extent`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/extent)|dcterms.extent|String|||The size or duration of the resource. Recommended practice is to specify the file size in megabytes and duration in ISO 8601 format.|
| [`format`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/format)|dcterms.format|String|X||The file format, physical medium, or dimensions of the resource.
| [`has_format`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/hasFormat)|dcterms.hasFormat|String|X||A related resource that is substantially the same as the pre-existing described resource, but in another format.
| [`has_part`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/hasPart)|dcterms.hasPart|String|X||A related resource that is included either physically or logically in the described resource.
| [`has_version`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/hasVersion)|dcterms.hasVersion|String|X||A related resource that is a version, edition, or adaptation of the described resource.
| [`identifier`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/identifier)|dcterms.identifier|String||X|An unambiguous reference to the resource within a given context. This field is not system generated, but is instead supplied as part of the metadata.|
| [`is_format_of`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/isFormatOf)|dcterms.isFormatOf|String|X||A pre-existing related resource that is substantially the same as the described resource, but in another format.|
| [`is_version_of`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/isVersionOf)|dcterms.isVersionOf|String|X||A related resource of which the described resource is a version, edition, or adaptation.|
| [`language`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/language)| dcterms.language|String|X||A language of the resource.|
| [`license`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/license)|dcterms.license|String|X||A legal document giving official permission to do something with the resource.|
| [`location`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/spatial)|dcterms.spatial|String|X||Spatial characteristics of the resource.|
| [`medium`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/medium)| dcterms.medium|String|X||The material or physical carrier of the resource.|
| `other_identifier`||String|X||Other identifiers associated with the item.|
| [`provenance`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/provenance)| dcterms.provenance|String|X||A statement of any changes in ownership and custody of the resource since its creation that are significant for its authenticity, integrity, and interpretation.|
| [`publisher`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/publisher)|dcterms.publisher|String|X||An entity responsible for making the resource available.|
| [`reference`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/references)| dcterms.references|String|X||A related resource that is referenced, cited, or otherwise pointed to by the described resource.|
| [`related_url`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/relation)| dcterms.relation|String|X||A related resource.<br> This element will accept rich text formatted with HTML tags.|
| [`repository`](https://www.loc.gov/standards/vracore/)||String|X||An administrative body or a building that houses or displays a cultural work. May not necessarily be the same as the location of the owner of the work or collection.|
| [`resource_type`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/type)| dcterms.type	|String|X||The nature or genre of the resource.|
| [`rights_holder`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/rightsHolder)| dcterms.rightsHolder|String|||A person or organization owning or managing rights over the resource.|
| [`rights_statement`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/rights)| dcterms.rights|String|||Information about rights held in and over the resource.<br> This element will accept rich text formatted with HTML tags.|
| [`source`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/source)| dcterms.source|String|X||A related resource from which the described resource is derived.<br> This element will accept rich text formatted with HTML tags.|
| `start_date`||String|||This date must be formatted as yyyy/mm/dd. This date is not displayed in the site but is used for sorting and filtering.|
| [`subject`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/subject)| dcterms.subject|String|X||A topic of the resource.|
| `tags`||String|X||Linked keywords|
| [`temporal`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/temporal)|dcterms.temporal|String|X||Temporal characteristics of the resource.|
| [`title`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/title)| dcterms.title|String||X|A name given to the resource.|
| `visibility`||Boolean|||Indicates whether the item will be visible or hidden from display in the site.|

<!-- ## Items: System Metadata
| Metadata Header   |Publicly visible|Commentary|
|-------------------|:----------:|:------:|
| `custom_key`|X|Suggested label is "Permanent Link"|
-->

## Collections: Descriptive Metadata
| Metadata Header   | dcterm Header 		| Value| Multi-valued| Required|Commentary|
|-------------------|-----------------------|:----------:|:------:|:------:|:------:|
| [`belongs_to`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/isPartOf)|dcterms.isPartOf|String|X||A related resource in which the described resource is physically or logically included.|
| [`bibliographic_citation`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/bibliographicCitation)| dcterms.bibliographicCitation|String|||A bibliographic reference for the resource.|
| `circa`| |String|||Enter "yes" to prepend "Circa" to the display_date on the public site|
| [`creator`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/creator)|dcterms.creator|String|X||An entity responsible for making the resource.|
| [`description`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/description)| dcterms.description|String|X||A free-text account of the resource.<br> This element will accept rich text formatted with HTML tags.|
| `display_date`||String|||A date to display in the site. Can be in any format.|
| `end_date`||String|||If the collection has a date range, then also include an end date for the range in this field. Format it the same way as start_date using yyyy/mm/dd|
| `explicit_content`||Boolean|||Indicates whether the collection contains items with explicit content|
| [`identifier`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/identifier)|dcterms.identifier|String||X|An unambiguous reference to the resource within a given context. This field is not system generated, but is instead supplied as part of the metadata.|
| [`language`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/language)| dcterms.language|String|X||A language of the resource.|
| [`location`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/spatial)|dcterms.spatial|String|X||Spatial characteristics of the resource.|
| [`provenance`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/provenance)| dcterms.provenance|String|X||A statement of any changes in ownership and custody of the resource since its creation that are significant for its authenticity, integrity, and interpretation.|
| [`related_url`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/relation)| dcterms.relation|String|X||A related resource.<br> This element will accept rich text formatted with HTML tags.|
| [`rights_holder`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/rightsHolder)| dcterms.rightsHolder|String|||A person or organization owning or managing rights over the resource.|
| [`rights_statement`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/rights)| dcterms.rights|String|||Information about rights held in and over the resource.<br>This element will accept rich text formatted with HTML tags.|
| [`source`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/source)| dcterms.source|String|X||A related resource from which the described resource is derived.<br>This element will accept rich text formatted with HTML tags.|
| `start_date`||String|||This date must be formatted as yyyy/mm/dd. This date is not displayed in the site but is used for sorting and filtering.|
| [`subject`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/subject)| dcterms.subject|String|X||A topic of the resource.|
| [`title`](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/terms/title)| dcterms.title|String||X|A name given to the resource.|
| `visibility`||Boolean|||Indicates whether the collection will be visible or hidden from display in the site.|

<!-- ## Collections: System Metadata
| Metadata Header   |Publicly visible|Commentary|
|-------------------|:----------:|:------:|
| `collection_category`||Value is set automatically during ingest|
| `custom_key`|X|Suggested label is "Permanent Link"|
|(not in schema)|X|Collection size is auto-generated|
-->