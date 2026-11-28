---
title: "schema.org Type: Course"
source_url: https://schema.org/Course
fetched: 2026-11-28
fetched_with: curl
publisher: schema.org
license_terms: "CC BY-SA 3.0 (schema.org Terms of Service)"
---

# Course

A Schema.org Type

Usage: [ 100K - 1M Domains Based on monthly aggregations from Google's web index. ](/docs/usage_stats.html) (Google - August 2026)

[Thing](/Thing "Thing") \>

[CreativeWork](/CreativeWork "CreativeWork") \>

[Course](/Course "Course")\

[Thing](/Thing "Thing") \>

[CreativeWork](/CreativeWork "CreativeWork") \>

[LearningResource](/LearningResource "LearningResource") \>

[Course](/Course "Course")\

**\[more...\]**

- Canonical URL: https://schema.org/Course
- [Check for open issues.](https://github.com/schemaorg/schemaorg/issues?q=is%3Aissue+is%3Aopen+Course)

A description of an educational course which may be offered as distinct instances which take place at different times or take place at different locations, or be offered through different media or modes of study. An educational course is a sequence of one or more educational events and/or creative works which aims to build knowledge, competence or ability of learners.

| Property | Expected Type | Description |
|----|----|----|
| Properties from [Course](/Course "Course") |  |  |
| ` `[`availableLanguage`](/availableLanguage "availableLanguage") | [Language](/Language "Language")  or [Text](/Text "Text") | A language someone may use with or at the item, service or place. Please use one of the language codes from the [IETF BCP 47 standard](http://tools.ietf.org/html/bcp47). See also [inLanguage](/inLanguage). |
| ` `[`courseCode`](/courseCode "courseCode") | [Text](/Text "Text") | The identifier for the [Course](/Course) used by the course [provider](/provider) (e.g. CS101 or 6.001). |
| ` `[`coursePrerequisites`](/coursePrerequisites "coursePrerequisites") | [AlignmentObject](/AlignmentObject "AlignmentObject")  or [Course](/Course "Course")  or [Text](/Text "Text") | Requirements for taking the Course. May be completion of another [Course](/Course) or a textual description like "permission of instructor". Requirements may be a pre-requisite competency, referenced using [AlignmentObject](/AlignmentObject). |
| ` `[`educationalCredentialAwarded`](/educationalCredentialAwarded "educationalCredentialAwarded") | [EducationalOccupationalCredential](/EducationalOccupationalCredential "EducationalOccupationalCredential")  or [Text](/Text "Text")  or [URL](/URL "URL") | A description of the qualification, award, certificate, diploma or other educational credential awarded as a consequence of successful completion of this course or program. |
| ` `[`financialAidEligible`](/financialAidEligible "financialAidEligible") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | A financial aid type or program which students may use to pay for tuition or fees associated with the program. |
| ` `[`hasCourseInstance`](/hasCourseInstance "hasCourseInstance") | [CourseInstance](/CourseInstance "CourseInstance") | An offering of the course at a specific time and place or through specific media or mode of study or to a specific section of students. |
| ` `[`numberOfCredits`](/numberOfCredits "numberOfCredits") | [Integer](/Integer "Integer")  or [StructuredValue](/StructuredValue "StructuredValue") | The number of credits or units awarded by a Course or required to complete an EducationalOccupationalProgram. |
| ` `[`occupationalCredentialAwarded`](/occupationalCredentialAwarded "occupationalCredentialAwarded") | [EducationalOccupationalCredential](/EducationalOccupationalCredential "EducationalOccupationalCredential")  or [Text](/Text "Text")  or [URL](/URL "URL") | A description of the qualification, award, certificate, diploma or other occupational credential awarded as a consequence of successful completion of this course or program. |
| ` `[`syllabusSections`](/syllabusSections "syllabusSections") | [Syllabus](/Syllabus "Syllabus") | Indicates (typically several) Syllabus entities that lay out what each section of the overall course will cover. |
| ` `[`totalHistoricalEnrollment`](/totalHistoricalEnrollment "totalHistoricalEnrollment") | [Integer](/Integer "Integer") | The total number of students that have enrolled in the history of the course. |
| Properties from [LearningResource](/LearningResource "LearningResource") |  |  |
| ` `[`assesses`](/assesses "assesses") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | The item being described is intended to assess the competency or learning outcome defined by the referenced term. |
| ` `[`competencyRequired`](/competencyRequired "competencyRequired") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text")  or [URL](/URL "URL") | Knowledge, skill, ability or personal attribute that must be demonstrated by a person or other entity in order to do something such as earn an Educational Occupational Credential or understand a LearningResource. |
| ` `[`educationalAlignment`](/educationalAlignment "educationalAlignment") | [AlignmentObject](/AlignmentObject "AlignmentObject") | An alignment to an established educational framework. This property should not be used where the nature of the alignment can be described using a simple property, for example to express that a resource [teaches](/teaches) or [assesses](/assesses) a competency. |
| ` `[`educationalLevel`](/educationalLevel "educationalLevel") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text")  or [URL](/URL "URL") | The level in terms of progression through an educational or training context. Examples of educational levels include 'beginner', 'intermediate' or 'advanced', and formal sets of level indicators. |
| ` `[`educationalUse`](/educationalUse "educationalUse") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | The purpose of a work in the context of education; for example, 'assignment', 'group work'. |
| ` `[`learningResourceType`](/learningResourceType "learningResourceType") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | The predominant type or kind characterizing the learning resource. For example, 'presentation', 'handout'. |
| ` `[`teaches`](/teaches "teaches") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | The item being described is intended to help a person learn the competency or learning outcome defined by the referenced term. |
| Properties from [CreativeWork](/CreativeWork "CreativeWork") |  |  |
| ` `[`about`](/about "about") | [Thing](/Thing "Thing") | The subject matter of an object. Inverse property: [subjectOf](/subjectOf "subjectOf") |
| ` `[`abstract`](/abstract "abstract") | [Text](/Text "Text") | An abstract is a short description that summarizes a [CreativeWork](/CreativeWork). |
| ` `[`accessMode`](/accessMode "accessMode") | [Text](/Text "Text") | The human sensory perceptual system or cognitive faculty through which a person may process or perceive the intellectual content of a resource, not including any adaptations of the content (e.g., text alternatives for images). Values should be drawn from the [approved vocabulary](https://www.w3.org/2021/a11y-discov-vocab/latest/#accessMode-vocabulary). |
| ` `[`accessModeSufficient`](/accessModeSufficient "accessModeSufficient") | [ItemList](/ItemList "ItemList") | A list of single or combined access modes that are sufficient to understand all the intellectual content of a resource, including any adaptations. Values should be drawn from the [approved vocabulary](https://www.w3.org/2021/a11y-discov-vocab/latest/#accessModeSufficient-vocabulary). |
| ` `[`accessibilityAPI`](/accessibilityAPI "accessibilityAPI") | [Text](/Text "Text") | Indicates that the resource is compatible with the referenced accessibility API. Values should be drawn from the [approved vocabulary](https://www.w3.org/2021/a11y-discov-vocab/latest/#accessibilityAPI-vocabulary). |
| ` `[`accessibilityControl`](/accessibilityControl "accessibilityControl") | [Text](/Text "Text") | Identifies input methods that are sufficient to fully control the described resource. Values should be drawn from the [approved vocabulary](https://www.w3.org/2021/a11y-discov-vocab/latest/#accessibilityControl-vocabulary). |
| ` `[`accessibilityFeature`](/accessibilityFeature "accessibilityFeature") | [Text](/Text "Text") | Content features of the resource, such as accessible media, alternatives and supported enhancements for accessibility. Values should be drawn from the [approved vocabulary](https://www.w3.org/2021/a11y-discov-vocab/latest/#accessibilityFeature-vocabulary). |
| ` `[`accessibilityHazard`](/accessibilityHazard "accessibilityHazard") | [Text](/Text "Text") | A characteristic of the described resource that is physiologically dangerous to some users. Related to WCAG 2.0 guideline 2.3. Values should be drawn from the [approved vocabulary](https://www.w3.org/2021/a11y-discov-vocab/latest/#accessibilityHazard-vocabulary). |
| ` `[`accessibilitySummary`](/accessibilitySummary "accessibilitySummary") | [Text](/Text "Text") | A human-readable summary of specific accessibility features or deficiencies, consistent with the other accessibility metadata but expressing subtleties such as "short descriptions are present but long descriptions will be needed for non-visual users" or "short descriptions are present and no long descriptions are needed". |
| ` `[`accountablePerson`](/accountablePerson "accountablePerson") | [Person](/Person "Person") | Specifies the Person that is legally accountable for the CreativeWork. |
| ` `[`acquireLicensePage`](/acquireLicensePage "acquireLicensePage") | [CreativeWork](/CreativeWork "CreativeWork")  or [URL](/URL "URL") | Indicates a page documenting how licenses can be purchased or otherwise acquired, for the current item. |
| ` `[`aggregateRating`](/aggregateRating "aggregateRating") | [AggregateRating](/AggregateRating "AggregateRating") | The overall rating, based on a collection of reviews or ratings, of the item. |
| ` `[`alternativeHeadline`](/alternativeHeadline "alternativeHeadline") | [Text](/Text "Text") | A secondary title of the CreativeWork. |
| ` `[`archivedAt`](/archivedAt "archivedAt") | [URL](/URL "URL")  or [WebPage](/WebPage "WebPage") | Indicates a page or other link involved in archival of a [CreativeWork](/CreativeWork). In the case of [MediaReview](/MediaReview), the items in a [MediaReviewItem](/MediaReviewItem) may often become inaccessible, but be archived by archival, journalistic, activist, or law enforcement organizations. In such cases, the referenced page may not directly publish the content. |
| ` `[`assesses`](/assesses "assesses") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | The item being described is intended to assess the competency or learning outcome defined by the referenced term. |
| ` `[`associatedMedia`](/associatedMedia "associatedMedia") | [MediaObject](/MediaObject "MediaObject") | A media object that encodes this CreativeWork. This property is a synonym for encoding. |
| ` `[`audience`](/audience "audience") | [Audience](/Audience "Audience") | An intended audience, i.e. a group for whom something was created. Supersedes [serviceAudience](/serviceAudience "serviceAudience"). |
| ` `[`audio`](/audio "audio") | [AudioObject](/AudioObject "AudioObject")  or [Clip](/Clip "Clip")  or [MusicRecording](/MusicRecording "MusicRecording") | An embedded audio object. |
| ` `[`author`](/author "author") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | The author of this content or rating. Please note that author is special in that HTML 5 provides a special mechanism for indicating authorship via the rel tag. That is equivalent to this and may be used interchangeably. |
| ` `[`award`](/award "award") | [Text](/Text "Text") | An award won by or for this item. Supersedes [awards](/awards "awards"). |
| ` `[`character`](/character "character") | [Person](/Person "Person") | Fictional person connected with a creative work. |
| ` `[`citation`](/citation "citation") | [CreativeWork](/CreativeWork "CreativeWork")  or [Text](/Text "Text") | A citation or reference to another creative work, such as another publication, web page, scholarly article, etc. |
| ` `[`comment`](/comment "comment") | [Comment](/Comment "Comment") | Comments, typically from users. |
| ` `[`commentCount`](/commentCount "commentCount") | [Integer](/Integer "Integer") | The number of comments this CreativeWork (e.g. Article, Question or Answer) has received. This is most applicable to works published in Web sites with commenting system; additional comments may exist elsewhere. |
| ` `[`conditionsOfAccess`](/conditionsOfAccess "conditionsOfAccess") | [Text](/Text "Text") | Conditions that affect the availability of, or method(s) of access to, an item. Typically used for real world items such as an [ArchiveComponent](/ArchiveComponent) held by an [ArchiveOrganization](/ArchiveOrganization). This property is not suitable for use as a general Web access control mechanism. It is expressed only in natural language. For example "Available by appointment from the Reading Room" or "Accessible only from logged-in accounts ". |
| ` `[`contentLocation`](/contentLocation "contentLocation") | [Place](/Place "Place") | The location depicted or described in the content. For example, the location in a photograph or painting. |
| ` `[`contentRating`](/contentRating "contentRating") | [Rating](/Rating "Rating")  or [Text](/Text "Text") | Official rating of a piece of content—for example, 'MPAA PG-13'. |
| ` `[`contentReferenceTime`](/contentReferenceTime "contentReferenceTime") | [DateTime](/DateTime "DateTime") | The specific time described by a creative work, for works (e.g. articles, video objects etc.) that emphasise a particular moment within an Event. |
| ` `[`contributor`](/contributor "contributor") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | A secondary contributor to the CreativeWork or Event. |
| ` `[`copyrightHolder`](/copyrightHolder "copyrightHolder") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | The party holding the legal copyright to the CreativeWork. |
| ` `[`copyrightNotice`](/copyrightNotice "copyrightNotice") | [Text](/Text "Text") | Text of a notice appropriate for describing the copyright aspects of this Creative Work, ideally indicating the owner of the copyright for the Work. |
| ` `[`copyrightYear`](/copyrightYear "copyrightYear") | [Number](/Number "Number") | The year during which the claimed copyright for the CreativeWork was first asserted. |
| ` `[`correction`](/correction "correction") | [CorrectionComment](/CorrectionComment "CorrectionComment")  or [Text](/Text "Text")  or [URL](/URL "URL") | Indicates a correction to a [CreativeWork](/CreativeWork), either via a [CorrectionComment](/CorrectionComment), textually or in another document. |
| ` `[`countryOfOrigin`](/countryOfOrigin "countryOfOrigin") | [Country](/Country "Country") | The country of origin of something, including products as well as creative works such as movie and TV content. In the case of TV and movie, this would be the country of the principle offices of the production company or individual responsible for the movie. For other kinds of [CreativeWork](/CreativeWork) it is difficult to provide fully general guidance, and properties such as [contentLocation](/contentLocation) and [locationCreated](/locationCreated) may be more applicable. In the case of products, the country of origin of the product. The exact interpretation of this may vary by context and product type, and cannot be fully enumerated here. |
| ` `[`creativeWorkStatus`](/creativeWorkStatus "creativeWorkStatus") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | The status of a creative work in terms of its stage in a lifecycle. Example terms include Incomplete, Draft, Published, Obsolete. Some organizations define a set of terms for the stages of their publication lifecycle. |
| ` `[`creator`](/creator "creator") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | The creator/author of this CreativeWork. This is the same as the Author property for CreativeWork. |
| ` `[`creditText`](/creditText "creditText") | [Text](/Text "Text") | Text that can be used to credit person(s) and/or organization(s) associated with a published Creative Work. |
| ` `[`dateCreated`](/dateCreated "dateCreated") | [Date](/Date "Date")  or [DateTime](/DateTime "DateTime") | The date on which the CreativeWork was created or the item was added to a DataFeed. |
| ` `[`dateModified`](/dateModified "dateModified") | [Date](/Date "Date")  or [DateTime](/DateTime "DateTime") | The date on which the CreativeWork was most recently modified or when the item's entry was modified within a DataFeed. |
| ` `[`datePublished`](/datePublished "datePublished") | [Date](/Date "Date")  or [DateTime](/DateTime "DateTime") | Date of first publication or broadcast. For example the date a [CreativeWork](/CreativeWork) was broadcast or a [Certification](/Certification) was issued. |
| ` `[`digitalSourceType`](/digitalSourceType "digitalSourceType") | [IPTCDigitalSourceEnumeration](/IPTCDigitalSourceEnumeration "IPTCDigitalSourceEnumeration") | Indicates an IPTCDigitalSourceEnumeration code indicating the nature of the digital source(s) for some [CreativeWork](/CreativeWork). |
| ` `[`discussionUrl`](/discussionUrl "discussionUrl") | [URL](/URL "URL") | A link to the page containing the comments of the CreativeWork. |
| ` `[`displayLocation`](/displayLocation "displayLocation") | [Place](/Place "Place") | The location at which an item can be viewed or experienced in-person. |
| ` `[`editEIDR`](/editEIDR "editEIDR") | [Text](/Text "Text")  or [URL](/URL "URL") | An [EIDR](https://eidr.org/) (Entertainment Identifier Registry) [identifier](/identifier) representing a specific edit / edition for a work of film or television. For example, the motion picture known as "Ghostbusters" whose [titleEIDR](/titleEIDR) is "10.5240/7EC7-228A-510A-053E-CBB8-J" has several edits, e.g. "10.5240/1F2A-E1C5-680A-14C6-E76B-I" and "10.5240/8A35-3BEE-6497-5D12-9E4F-3". Since schema.org types like [Movie](/Movie) and [TVEpisode](/TVEpisode) can be used for both works and their multiple expressions, it is possible to use [titleEIDR](/titleEIDR) alone (for a general description), or alongside [editEIDR](/editEIDR) for a more edit-specific description. |
| ` `[`editor`](/editor "editor") | [Person](/Person "Person") | Specifies the Person who edited the CreativeWork. |
| ` `[`educationalAlignment`](/educationalAlignment "educationalAlignment") | [AlignmentObject](/AlignmentObject "AlignmentObject") | An alignment to an established educational framework. This property should not be used where the nature of the alignment can be described using a simple property, for example to express that a resource [teaches](/teaches) or [assesses](/assesses) a competency. |
| ` `[`educationalLevel`](/educationalLevel "educationalLevel") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text")  or [URL](/URL "URL") | The level in terms of progression through an educational or training context. Examples of educational levels include 'beginner', 'intermediate' or 'advanced', and formal sets of level indicators. |
| ` `[`educationalUse`](/educationalUse "educationalUse") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | The purpose of a work in the context of education; for example, 'assignment', 'group work'. |
| ` `[`encoding`](/encoding "encoding") | [MediaObject](/MediaObject "MediaObject") | A media object that encodes this CreativeWork. This property is a synonym for associatedMedia. Supersedes [encodings](/encodings "encodings"). Inverse property: [encodesCreativeWork](/encodesCreativeWork "encodesCreativeWork") |
| ` `[`encodingFormat`](/encodingFormat "encodingFormat") | [Text](/Text "Text")  or [URL](/URL "URL") | Media type typically expressed using a MIME format (see [IANA site](http://www.iana.org/assignments/media-types/media-types.xhtml) and [MDN reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types)), e.g. application/zip for a SoftwareApplication binary, audio/mpeg for .mp3 etc. In cases where a [CreativeWork](/CreativeWork) has several media type representations, [encoding](/encoding) can be used to indicate each [MediaObject](/MediaObject) alongside particular [encodingFormat](/encodingFormat) information. Unregistered or niche encoding and file formats can be indicated instead via the most appropriate URL, e.g. defining Web page or a Wikipedia/Wikidata entry. Supersedes [fileFormat](/fileFormat "fileFormat"). |
| ` `[`exampleOfWork`](/exampleOfWork "exampleOfWork") | [CreativeWork](/CreativeWork "CreativeWork") | A creative work that this work is an example/instance/realization/derivation of. Inverse property: [workExample](/workExample "workExample") |
| ` `[`expires`](/expires "expires") | [Date](/Date "Date")  or [DateTime](/DateTime "DateTime") | Date the content expires and is no longer useful or available. For example a [VideoObject](/VideoObject) or [NewsArticle](/NewsArticle) whose availability or relevance is time-limited, a [ClaimReview](/ClaimReview) fact check whose publisher wants to indicate that it may no longer be relevant (or helpful to highlight) after some date, or a [Certification](/Certification) the validity has expired. |
| ` `[`funder`](/funder "funder") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | A person or organization that supports (sponsors) something through some kind of financial contribution. |
| ` `[`funding`](/funding "funding") | [Grant](/Grant "Grant") | A [Grant](/Grant) that directly or indirectly provide funding or sponsorship for this item. See also [ownershipFundingInfo](/ownershipFundingInfo). Inverse property: [fundedItem](/fundedItem "fundedItem") |
| ` `[`genre`](/genre "genre") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text")  or [URL](/URL "URL") | Genre of the creative work, broadcast channel or group. |
| ` `[`hasPart`](/hasPart "hasPart") | [CreativeWork](/CreativeWork "CreativeWork") | Indicates an item or CreativeWork that is part of this item, or CreativeWork (in some sense). Inverse property: [isPartOf](/isPartOf "isPartOf") |
| ` `[`headline`](/headline "headline") | [Text](/Text "Text") | Headline of the article. |
| ` `[`inLanguage`](/inLanguage "inLanguage") | [Language](/Language "Language")  or [Text](/Text "Text") | The language of the content or performance or used in an action. Please use one of the language codes from the [IETF BCP 47 standard](http://tools.ietf.org/html/bcp47). See also [availableLanguage](/availableLanguage). Supersedes [language](/language "language"). |
| ` `[`interactionStatistic`](/interactionStatistic "interactionStatistic") | [InteractionCounter](/InteractionCounter "InteractionCounter") | The number of interactions for the CreativeWork using the WebSite or SoftwareApplication. The most specific child type of InteractionCounter should be used. Supersedes [interactionCount](/interactionCount "interactionCount"). |
| ` `[`interactivityType`](/interactivityType "interactivityType") | [Text](/Text "Text") | The predominant mode of learning supported by the learning resource. Acceptable values are 'active', 'expositive', or 'mixed'. |
| ` `[`interpretedAsClaim`](/interpretedAsClaim "interpretedAsClaim") | [Claim](/Claim "Claim") | Used to indicate a specific claim contained, implied, translated or refined from the content of a [MediaObject](/MediaObject) or other [CreativeWork](/CreativeWork). The interpreting party can be indicated using [claimInterpreter](/claimInterpreter). |
| ` `[`isAccessibleForFree`](/isAccessibleForFree "isAccessibleForFree") | [Boolean](/Boolean "Boolean") | A flag to signal that the item, event, or place is accessible for free. Supersedes [free](/free "free"). |
| ` `[`isBasedOn`](/isBasedOn "isBasedOn") | [CreativeWork](/CreativeWork "CreativeWork")  or [Product](/Product "Product")  or [URL](/URL "URL") | A resource from which this work is derived or from which it is a modification or adaptation. Supersedes [isBasedOnUrl](/isBasedOnUrl "isBasedOnUrl"). |
| ` `[`isFamilyFriendly`](/isFamilyFriendly "isFamilyFriendly") | [Boolean](/Boolean "Boolean") | Indicates whether this content is family friendly. |
| ` `[`isPartOf`](/isPartOf "isPartOf") | [CreativeWork](/CreativeWork "CreativeWork")  or [URL](/URL "URL") | Indicates an item or CreativeWork that this item, or CreativeWork (in some sense), is part of. Inverse property: [hasPart](/hasPart "hasPart") |
| ` `[`keywords`](/keywords "keywords") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text")  or [URL](/URL "URL") | Keywords or tags used to describe some item. Multiple textual entries in a keywords list are typically delimited by commas, or by repeating the property. |
| ` `[`learningResourceType`](/learningResourceType "learningResourceType") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | The predominant type or kind characterizing the learning resource. For example, 'presentation', 'handout'. |
| ` `[`license`](/license "license") | [CreativeWork](/CreativeWork "CreativeWork")  or [URL](/URL "URL") | A license document that applies to this content, typically indicated by URL. |
| ` `[`locationCreated`](/locationCreated "locationCreated") | [Place](/Place "Place") | The location where the CreativeWork was created, which may not be the same as the location depicted in the CreativeWork. |
| ` `[`mainEntity`](/mainEntity "mainEntity") | [Thing](/Thing "Thing") | Indicates the primary entity described in some page or other CreativeWork. Inverse property: [mainEntityOfPage](/mainEntityOfPage "mainEntityOfPage") |
| ` `[`maintainer`](/maintainer "maintainer") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | A maintainer of a [Dataset](/Dataset), software package ([SoftwareApplication](/SoftwareApplication)), or other [Project](/Project). A maintainer is a [Person](/Person) or [Organization](/Organization) that manages contributions to, and/or publication of, some (typically complex) artifact. It is common for distributions of software and data to be based on "upstream" sources. When [maintainer](/maintainer) is applied to a specific version of something e.g. a particular version or packaging of a [Dataset](/Dataset), it is always possible that the upstream source has a different maintainer. The [isBasedOn](/isBasedOn) property can be used to indicate such relationships between datasets to make the different maintenance roles clear. Similarly in the case of software, a package may have dedicated maintainers working on integration into software distributions such as Ubuntu, as well as upstream maintainers of the underlying work. |
| ` `[`material`](/material "material") | [Product](/Product "Product")  or [Text](/Text "Text")  or [URL](/URL "URL") | A material that something is made from, e.g. leather, wool, cotton, paper. |
| ` `[`materialExtent`](/materialExtent "materialExtent") | [QuantitativeValue](/QuantitativeValue "QuantitativeValue")  or [Text](/Text "Text") | The quantity of the materials being described or an expression of the physical space they occupy. |
| ` `[`mentions`](/mentions "mentions") | [Thing](/Thing "Thing") | Indicates that the CreativeWork contains a reference to, but is not necessarily about a concept. |
| ` `[`offers`](/offers "offers") | [Demand](/Demand "Demand")  or [Offer](/Offer "Offer") | An offer to provide this item—for example, an offer to sell a product, rent the DVD of a movie, perform a service, or give away tickets to an event. Use [businessFunction](/businessFunction) to indicate the kind of transaction offered, i.e. sell, lease, etc. This property can also be used to describe a [Demand](/Demand). While this property is listed as expected on a number of common types, it can be used in others. In that case, using a second type, such as Product or a subtype of Product, can clarify the nature of the offer. Inverse property: [itemOffered](/itemOffered "itemOffered") |
| ` `[`pattern`](/pattern "pattern") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | A pattern that something has, for example 'polka dot', 'striped', 'Canadian flag'. Values are typically expressed as text, although links to controlled value schemes are also supported. |
| ` `[`position`](/position "position") | [Integer](/Integer "Integer")  or [Text](/Text "Text") | The position of an item in a series or sequence of items. |
| ` `[`producer`](/producer "producer") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | The person or organization who produced the work (e.g. music album, movie, TV/radio series etc.). |
| ` `[`provider`](/provider "provider") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | The service provider, service operator, or service performer; the goods producer. Another party (a seller) may offer those services or goods on behalf of the provider. A provider may also serve as the seller. Supersedes [carrier](/carrier "carrier"). |
| ` `[`publication`](/publication "publication") | [PublicationEvent](/PublicationEvent "PublicationEvent") | A publication event associated with the item. |
| ` `[`publisher`](/publisher "publisher") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | The publisher of the article in question. |
| ` `[`publisherImprint`](/publisherImprint "publisherImprint") | [Organization](/Organization "Organization") | The publishing division which published the comic. |
| ` `[`publishingPrinciples`](/publishingPrinciples "publishingPrinciples") | [CreativeWork](/CreativeWork "CreativeWork")  or [URL](/URL "URL") | The publishingPrinciples property indicates (typically via [URL](/URL)) a document describing the editorial principles of an [Organization](/Organization) (or individual, e.g. a [Person](/Person) writing a blog) that relate to their activities as a publisher, e.g. ethics or diversity policies. When applied to a [CreativeWork](/CreativeWork) (e.g. [NewsArticle](/NewsArticle)) the principles are those of the party primarily responsible for the creation of the [CreativeWork](/CreativeWork). While such policies are most typically expressed in natural language, sometimes related information (e.g. indicating a [funder](/funder)) can be expressed using schema.org terminology. |
| ` `[`recordedAt`](/recordedAt "recordedAt") | [Event](/Event "Event") | The Event where the CreativeWork was recorded. The CreativeWork may capture all or part of the event. Inverse property: [recordedIn](/recordedIn "recordedIn") |
| ` `[`releasedEvent`](/releasedEvent "releasedEvent") | [PublicationEvent](/PublicationEvent "PublicationEvent") | The place and time the release was issued, expressed as a PublicationEvent. |
| ` `[`review`](/review "review") | [Review](/Review "Review") | A review of the item. Supersedes [reviews](/reviews "reviews"). |
| ` `[`schemaVersion`](/schemaVersion "schemaVersion") | [Text](/Text "Text")  or [URL](/URL "URL") | Indicates (by URL or string) a particular version of a schema used in some CreativeWork. This property was created primarily to indicate the use of a specific schema.org release, e.g. `10.0` as a simple string, or more explicitly via URL, `https://schema.org/docs/releases.html#v10.0`. There may be situations in which other schemas might usefully be referenced this way, e.g. `http://dublincore.org/specifications/dublin-core/dces/1999-07-02/` but this has not been carefully explored in the community. |
| ` `[`sdDatePublished`](/sdDatePublished "sdDatePublished") | [Date](/Date "Date") | Indicates the date on which the current structured data was generated / published. Typically used alongside [sdPublisher](/sdPublisher). |
| ` `[`sdLicense`](/sdLicense "sdLicense") | [CreativeWork](/CreativeWork "CreativeWork")  or [URL](/URL "URL") | A license document that applies to this structured data, typically indicated by URL. |
| ` `[`sdPublisher`](/sdPublisher "sdPublisher") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | Indicates the party responsible for generating and publishing the current structured data markup, typically in cases where the structured data is derived automatically from existing published content but published on a different site. For example, student projects and open data initiatives often re-publish existing content with more explicitly structured metadata. The [sdPublisher](/sdPublisher) property helps make such practices more explicit. |
| ` `[`size`](/size "size") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [QuantitativeValue](/QuantitativeValue "QuantitativeValue")  or [SizeSpecification](/SizeSpecification "SizeSpecification")  or [Text](/Text "Text") | A standardized size of a product or creative work, specified either through a simple textual string (for example 'XL', '32Wx34L'), a QuantitativeValue with a unitCode, or a comprehensive and structured [SizeSpecification](/SizeSpecification); in other cases, the [width](/width), [height](/height), [depth](/depth) and [weight](/weight) properties may be more applicable. |
| ` `[`sourceOrganization`](/sourceOrganization "sourceOrganization") | [Organization](/Organization "Organization") | The Organization on whose behalf the creator was working. |
| ` `[`spatial`](/spatial "spatial") | [Place](/Place "Place") | The "spatial" property can be used in cases when more specific properties (e.g. [locationCreated](/locationCreated), [spatialCoverage](/spatialCoverage), [contentLocation](/contentLocation)) are not known to be appropriate. |
| ` `[`spatialCoverage`](/spatialCoverage "spatialCoverage") | [Place](/Place "Place") | The spatialCoverage of a CreativeWork indicates the place(s) which are the focus of the content. It is a subproperty of contentLocation intended primarily for more technical and detailed materials. For example with a Dataset, it indicates areas that the dataset describes: a dataset of New York weather would have spatialCoverage which was the place: the state of New York. |
| ` `[`sponsor`](/sponsor "sponsor") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | A person or organization that supports a thing through a pledge, promise, or financial contribution. E.g. a sponsor of a Medical Study or a corporate sponsor of an event. |
| ` `[`teaches`](/teaches "teaches") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text") | The item being described is intended to help a person learn the competency or learning outcome defined by the referenced term. |
| ` `[`temporal`](/temporal "temporal") | [DateTime](/DateTime "DateTime")  or [Text](/Text "Text") | The "temporal" property can be used in cases where more specific properties (e.g. [temporalCoverage](/temporalCoverage), [dateCreated](/dateCreated), [dateModified](/dateModified), [datePublished](/datePublished)) are not known to be appropriate. |
| ` `[`temporalCoverage`](/temporalCoverage "temporalCoverage") | [DateTime](/DateTime "DateTime")  or [Text](/Text "Text")  or [URL](/URL "URL") | The temporalCoverage of a CreativeWork indicates the period that the content applies to, i.e. that it describes, either as a DateTime or as a textual string indicating a time period in [ISO 8601 time interval format](https://en.wikipedia.org/wiki/ISO_8601#Time_intervals). In the case of a Dataset it will typically indicate the relevant time period in a precise notation (e.g. for a 2011 census dataset, the year 2011 would be written "2011/2012"). Other forms of content, e.g. ScholarlyArticle, Book, TVSeries or TVEpisode, may indicate their temporalCoverage in broader terms - textually or via well-known URL. Written works such as books may sometimes have precise temporal coverage too, e.g. a work set in 1939 - 1945 can be indicated in ISO 8601 interval format format via "1939/1945". Open-ended date ranges can be written with ".." in place of the end date. For example, "2015-11/.." indicates a range beginning in November 2015 and with no specified final date. This is tentative and might be updated in future when ISO 8601 is officially updated. Supersedes [datasetTimeInterval](/datasetTimeInterval "datasetTimeInterval"). |
| ` `[`text`](/text "text") | [Text](/Text "Text") | The textual content of this CreativeWork. |
| ` `[`thumbnail`](/thumbnail "thumbnail") | [ImageObject](/ImageObject "ImageObject") | Thumbnail image for an image or video. |
| ` `[`thumbnailUrl`](/thumbnailUrl "thumbnailUrl") | [URL](/URL "URL") | A thumbnail image relevant to the Thing. |
| ` `[`timeRequired`](/timeRequired "timeRequired") | [Duration](/Duration "Duration") | Approximate or typical time it usually takes to work with or through the content of this work for the typical or target audience. |
| ` `[`translationOfWork`](/translationOfWork "translationOfWork") | [CreativeWork](/CreativeWork "CreativeWork") | The work that this work has been translated from. E.g. 物种起源 is a translationOf “On the Origin of Species”. Inverse property: [workTranslation](/workTranslation "workTranslation") |
| ` `[`translator`](/translator "translator") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | Organization or person who adapts a creative work to different languages, regional differences and technical requirements of a target market, or that translates during some event. |
| ` `[`typicalAgeRange`](/typicalAgeRange "typicalAgeRange") | [Text](/Text "Text") | The typical expected age range, e.g. '7-9', '11-'. |
| ` `[`usageInfo`](/usageInfo "usageInfo") | [CreativeWork](/CreativeWork "CreativeWork")  or [URL](/URL "URL") | The schema.org [usageInfo](/usageInfo) property indicates further information about a [CreativeWork](/CreativeWork). This property is applicable both to works that are freely available and to those that require payment or other transactions. It can reference additional information, e.g. community expectations on preferred linking and citation conventions, as well as purchasing details. For something that can be commercially licensed, usageInfo can provide detailed, resource-specific information about licensing options. This property can be used alongside the license property which indicates license(s) applicable to some piece of content. The usageInfo property can provide information about other licensing options, e.g. acquiring commercial usage rights for an image that is also available under non-commercial creative commons licenses. |
| ` `[`version`](/version "version") | [Number](/Number "Number")  or [Text](/Text "Text") | The version of the CreativeWork embodied by a specified resource. |
| ` `[`video`](/video "video") | [Clip](/Clip "Clip")  or [VideoObject](/VideoObject "VideoObject") | An embedded video object. |
| ` `[`wordCount`](/wordCount "wordCount") | [Integer](/Integer "Integer") | The number of words in the text of the CreativeWork such as an Article, Book, etc. |
| ` `[`workExample`](/workExample "workExample") | [CreativeWork](/CreativeWork "CreativeWork") | Example/instance/realization/derivation of the concept of this creative work. E.g. the paperback edition, first edition, or e-book. Inverse property: [exampleOfWork](/exampleOfWork "exampleOfWork") |
| ` `[`workTranslation`](/workTranslation "workTranslation") | [CreativeWork](/CreativeWork "CreativeWork") | A work that is a translation of the content of this work. E.g. 西遊記 has an English workTranslation “Journey to the West”, a German workTranslation “Monkeys Pilgerfahrt” and a Vietnamese translation Tây du ký bình khảo. Inverse property: [translationOfWork](/translationOfWork "translationOfWork") |
| Properties from [Thing](/Thing "Thing") |  |  |
| ` `[`additionalType`](/additionalType "additionalType") | [Text](/Text "Text")  or [URL](/URL "URL") | An additional type for the item, typically used for adding more specific types from external vocabularies in microdata syntax. This is a relationship between something and a class that the thing is in. Typically the value is a URI-identified RDF class, and in this case corresponds to the use of rdf:type in RDF. Text values can be used sparingly, for cases where useful information can be added without their being an appropriate schema to reference. In the case of text values, the class label should follow the schema.org [style guide](https://schema.org/docs/styleguide.html). |
| ` `[`alternateName`](/alternateName "alternateName") | [Text](/Text "Text") | An alias for the item. |
| ` `[`description`](/description "description") | [Text](/Text "Text")  or [TextObject](/TextObject "TextObject") | A description of the item. |
| ` `[`disambiguatingDescription`](/disambiguatingDescription "disambiguatingDescription") | [Text](/Text "Text") | A sub property of description. A short description of the item used to disambiguate from other, similar items. Information from other properties (in particular, name) may be necessary for the description to be useful for disambiguation. |
| ` `[`identifier`](/identifier "identifier") | [PropertyValue](/PropertyValue "PropertyValue")  or [Text](/Text "Text")  or [URL](/URL "URL") | The identifier property represents any kind of identifier for any kind of [Thing](/Thing), such as ISBNs, GTIN codes, UUIDs etc. Schema.org provides dedicated properties for representing many of these, either as textual strings or as URL (URI) links. See [background notes](/docs/datamodel.html#identifierBg) for more details. |
| ` `[`image`](/image "image") | [ImageObject](/ImageObject "ImageObject")  or [URL](/URL "URL") | An image of the item. This can be a [URL](/URL) or a fully described [ImageObject](/ImageObject). |
| ` `[`mainEntityOfPage`](/mainEntityOfPage "mainEntityOfPage") | [CreativeWork](/CreativeWork "CreativeWork")  or [URL](/URL "URL") | Indicates a page (or other CreativeWork) for which this thing is the main entity being described. See [background notes](/docs/datamodel.html#mainEntityBackground) for details. Inverse property: [mainEntity](/mainEntity "mainEntity") |
| ` `[`name`](/name "name") | [Text](/Text "Text") | The name of the item. |
| ` `[`owner`](/owner "owner") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | A person or organization who owns this Thing. Inverse property: [owns](/owns "owns") |
| ` `[`potentialAction`](/potentialAction "potentialAction") | [Action](/Action "Action") | Indicates a potential Action, which describes an idealized action in which this thing would play an 'object' role. |
| ` `[`sameAs`](/sameAs "sameAs") | [URL](/URL "URL") | URL of a reference Web page that unambiguously indicates the item's identity. E.g. the URL of the item's Wikipedia page, Wikidata entry, or official website. |
| ` `[`subjectOf`](/subjectOf "subjectOf") | [CreativeWork](/CreativeWork "CreativeWork")  or [Event](/Event "Event") | A CreativeWork or Event about this Thing. Inverse property: [about](/about "about") |
| ` `[`url`](/url "url") | [URL](/URL "URL") | URL of the item. |

\

Instances of [Course](/Course "Course") may appear as a value for the following properties

| Property | On Types | Description |
|----|----|----|
| [coursePrerequisites](/coursePrerequisites "coursePrerequisites") | [Course](/Course "Course") | Requirements for taking the Course. May be completion of another [Course](/Course) or a textual description like "permission of instructor". Requirements may be a pre-requisite competency, referenced using [AlignmentObject](/AlignmentObject). |
| [hasCourse](/hasCourse "hasCourse") | [EducationalOccupationalProgram](/EducationalOccupationalProgram "EducationalOccupationalProgram") | A course or class that is one of the learning opportunities that constitute an educational / occupational program. No information is implied about whether the course is mandatory or optional; no guarantee is implied about whether the course will be available to everyone on the program. |
| [programPrerequisites](/programPrerequisites "programPrerequisites") | [EducationalOccupationalProgram](/EducationalOccupationalProgram "EducationalOccupationalProgram") | Prerequisites for enrolling in the program. |

### Examples

![Copy to clipboard](/docs/clipboard/clippy.svg)

[Example 1](#eg-0332 "Link: #eg-0332")

Copied

No Markup RDFa JSON-LD Structure

Example notes or example HTML without markup.

\
\<body vocab="https://schema.org/"\>\
\<!-- A MOOC / free online course. As a simple one-off course --\>\
\<!-- Based on https://www.coursera.org/course/datascitoolbox --\>\
\
\<main\>\
  \<h1\>The Data Scientist's Toolbox\</h1\>\
  \<h2\>About this Course\</h2\>\
  \<p\>In this course you will get an introduction to the main tools and ideas in the\
       data scientist's toolbox...\</p\>\
  \<div\>\
    \<h2\>Session dates\</h2\>\
    \<span\>February 15\</span\> -\
    \<span\>March 21\</span\>\
  \</div\>\
\</main\>\
\</body\>\

Example encoded as [RDFa](https://en.wikipedia.org/wiki/RDFa) embedded in HTML.

\
\<body vocab="https://schema.org/"\>\
\<!-- A MOOC / free online course. As a simple one-off course --\>\
\<!-- Based on https://www.coursera.org/course/datascitoolbox --\>\
\
\<main typeof="Course"\>\
  \<h1 property="name"\>The Data Scientist's Toolbox\</h1\>\
  \<h2\>About this Course\</h2\>\
  \<p property="description"\>\
       In this course you will get an introduction to the main tools and ideas in the\
       data scientist's toolbox...\</p\>\
  \<div rel="hasCourseInstance" typeof="CourseInstance"\>\
    \<meta property="courseMode" content="MOOC" /\>\
    \<meta property="courseMode" content="online" /\>\
    \<h2\>Session dates\</h2\>\
    \<span property="startDate" content="2019-02-15"\>February 15\</span\> -\
    \<span property="endDate" content="2019-03-21"\>March 21\</span\>\
  \</div\>\
\</main\>\
\</body\>\

Example encoded as [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) in a HTML script tag.

\
\<script type="application/ld+json"\>\
{\
  "@context": "https://schema.org/",\
  "@type": "Course",\
  "description": "In this course you will get an introduction to the main tools and ideas in the data scientist's toolbox...",\
  "hasCourseInstance": {\
    "@type": "CourseInstance",\
    "courseMode": \["MOOC","online"\],\
    "endDate": "2019-03-21",\
    "startDate": "2019-02-15"\
  }\
}\
\</script\>\

Structured representation of the JSON-LD example.

{ "@context": "https://schema.org/", "@type": "Course", "description": "In this course you will get an introduction to the main tools and ideas in the data scientist's toolbox...", "hasCourseInstance": { "@type": "CourseInstance", "courseMode": \["MOOC","online"\], "endDate": "2019-03-21", "startDate": "2019-02-15" } }

![Copy to clipboard](/docs/clipboard/clippy.svg)

[Example 2](#eg-0333 "Link: #eg-0333")

Copied

No Markup RDFa JSON-LD Structure

Example notes or example HTML without markup.

\
\<body vocab="https://schema.org/" typeof="Course"\>\
\<!-- A college course offered at several locations --\>\
\<!-- based on http://www.fife.ac.uk/student/courses/course/HCACC --\>\
  \<h1\>Course Details\</h1\>\
  \<h2\>HNC Accounting\</h2\>\
    \<p\>This course is designed for those wishing to take up\
       a career in Accounting and Financial Administration within a range of\
       organisations....\</p\>\
  \<h2\>This course is currently offered on the date(s) and venue(s) listed below.\</h2\>\
    \<table \>\
      \<tbody\>\
        \<tr \>\
          \<th scope="col" \>Method of Study\</th\>\
          \<th scope="col" \>Starts\</th\>\
          \<th scope="col" \>Ends\</th\>\
          \<th scope="col" \>Based at\</th\>\
        \</tr\>\
        \<tr\>\
          \<td\>Full-time\</td\>\
          \<td\>29 Aug 2016\</td\>\
          \<td\>23 Jun 2017\</td\>\
          \<td\>St Brycedale Campus Kirkcaldy\</td\>\
        \</tr\>\
        \<tr\>\
          \<td\>Full-time\</td\>\
          \<td\>29 Aug 2016\</td\>\
          \<td\>23 Jun 2017\</td\>\
          \<td\>Halbeath Campus Dunfermline\</td\>\
        \</tr\>\
        \<tr\>\
          \<td\>Evenings only and weekends\</td\>\
          \<td\>31 Aug 2016\</td\>\
          \<td\>21 Jun 2017\</td\>\
          \<td\>St Brycedale Campus Kirkcaldy\</td\>\
        \</tr\>\
      \</tbody\>\
    \</table\>\
\</body\>\

Example encoded as [RDFa](https://en.wikipedia.org/wiki/RDFa) embedded in HTML.

\
\<body vocab="https://schema.org/" typeof="Course"\>\
\<!-- A college course offered at several locations --\>\
\<!-- based on http://www.fife.ac.uk/student/courses/course/HCACC --\>\
  \<h1\>Course Details\</h1\>\
  \<h2 property="name"\>HNC Accounting\</h2\>\
    \<p property="description"\>This course is designed for those wishing to take up\
       a career in Accounting and Financial Administration within a range of\
       organisations....\</p\>\
  \<h2\>This course is currently offered on the date(s) and venue(s) listed below.\</h2\>\
    \<table \>\
      \<tbody\>\
        \<tr \>\
          \<th scope="col" \>Method of Study\</th\>\
          \<th scope="col" \>Starts\</th\>\
          \<th scope="col" \>Ends\</th\>\
          \<th scope="col" \>Based at\</th\>\
        \</tr\>\
        \<tr rel="hasCourseInstance" typeof="CourseInstance"\>\
          \<td property="courseMode"\>full-time\</td\>\
          \<td property="startDate" content="2016-08-29" datatype="schema:date"\>29 Aug 2016\</td\>\
          \<td property="endDate" content="2017-06-23" datatype="schema:date"\>23 Jun 2017\</td\>\
          \<td property="location"\>St Brycedale Campus Kirkcaldy\</td\>\
        \</tr\>\
        \<tr rel="hasCourseInstance" typeof="CourseInstance"\>\
          \<td property="courseMode"\>full-time\</td\>\
          \<td property="startDate" content="2016-08-29" datatype="schema:date"\>29 Aug 2016\</td\>\
          \<td property="endDate" content="2017-06-23" datatype="schema:date"\>23 Jun 2017\</td\>\
          \<td  property="location"\>Halbeath Campus Dunfermline\</td\>\
        \</tr\>\
        \<tr rel="hasCourseInstance" typeof="CourseInstance"\>\
          \<td\>\<meta property="courseMode" content="part-time"\>\
              Evenings only and weekends\</td\>\
          \<td property="startDate" content="2016-08-31" datatype="schema:date"\>31 Aug 2016\</td\>\
          \<td property="endDate" content="2017-06-21" datatype="schema:date"\>21 Jun 2017\</td\>\
          \<td  property="location"\>St Brycedale Campus Kirkcaldy\</td\>\
        \</tr\>\
      \</tbody\>\
    \</table\>\
\</body\>\

Example encoded as [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) in a HTML script tag.

\
\<script type="application/ld+json"\>\
{\
  "@context": "https://schema.org/",\
  "@id": "./",\
  "@type": "Course",\
  "name": "HNC Accounting",\
  "description": "This course is designed for those wishing to take up \r\n       a career in Accounting and Financial Administration within a range of \r\n       organisations....",\
  "hasCourseInstance": \[\
    {\
      "@type": "CourseInstance",\
      "courseMode": "part-time",\
      "endDate": "2017-06-21",\
      "location": "St Brycedale Campus Kirkcaldy",\
      "startDate": "2016-08-31"\
    },\
    {\
      "@type": "CourseInstance",\
      "courseMode": "full-time",\
      "endDate": "2017-06-23",\
      "location": "Halbeath Campus Dunfermline",\
      "startDate": "2016-08-29"\
    },\
    {\
      "courseMode": "full-time",\
      "endDate": "2017-06-23",\
      "location": "St Brycedale Campus Kirkcaldy",\
      "startDate": "2016-08-29"\
    }\
  \]\
}\
\</script\>\

Structured representation of the JSON-LD example.

{ "@context": "https://schema.org/", "@id": "./", "@type": "Course", "name": "HNC Accounting", "description": "This course is designed for those wishing to take up \r\n a career in Accounting and Financial Administration within a range of \r\n organisations....", "hasCourseInstance": \[ { "@type": "CourseInstance", "courseMode": "part-time", "endDate": "2017-06-21", "location": "St Brycedale Campus Kirkcaldy", "startDate": "2016-08-31" }, { "@type": "CourseInstance", "courseMode": "full-time", "endDate": "2017-06-23", "location": "Halbeath Campus Dunfermline", "startDate": "2016-08-29" }, { "courseMode": "full-time", "endDate": "2017-06-23", "location": "St Brycedale Campus Kirkcaldy", "startDate": "2016-08-29" } \] }

![Copy to clipboard](/docs/clipboard/clippy.svg)

[Example 3](#eg-0334 "Link: #eg-0334")

Copied

No Markup RDFa JSON-LD Structure

Example notes or example HTML without markup.

\
\<body\>\
\<!--A self-paced distance learning course (no events)--\>\
\<!--Based on http://www.train4publishing.co.uk/courses/distance-learning/basic-proofreading --\>\
\<div\>\
  \<h1\>Basic Proofreading\</h1\>\
  \<p\>The distance learning training course that takes you\
        from complete beginner to PQB qualified proofreader in one step.\</p\>\
  \<div\>\
    Online, cost: £395\
  \</div\>\
  \<div\>\
    Posted, cost:£440\
  \</div\>\
\</div\>\
\</body\>\

Example encoded as [RDFa](https://en.wikipedia.org/wiki/RDFa) embedded in HTML.

\
\<body vocab="https://schema.org/"\>\
\<!--A self-paced distance learning course (no events)--\>\
\<!--Based on http://www.train4publishing.co.uk/courses/distance-learning/basic-proofreading --\>\
\<div typeof="Course"\>\
  \<h1 property="name"\>Basic Proofreading\</h1\>\
  \<p property="description"\>The distance learning training course that takes you\
        from complete beginner to PQB qualified proofreader in one step.\</p\>\
  \<div rel="hasCourseInstance" typeof="CourseInstance"\>\
    \<meta property="courseMode" content="distance learning" /\>\
    \<span property="courseMode"\>Online\</span\>,\
    \<div rel="offers" typeof="Offer"\>\
      cost:\<meta property="priceCurrency" content="GBP" /\>\
           £\<span property="price"\>395\</span\>\
    \</div\>\
  \</div\>\
  \<div rel="hasCourseInstance" typeof="CourseInstance"\>\
    \<meta property="courseMode" content="distance learning" /\>\
    \<span property="courseMode"\>Posted\</span\>,\
    \<div rel="offers" typeof="Offer"\>\
      cost:\<meta property="priceCurrency" content="GBP" /\>\
           £\<span property="price"\>440\</span\>\
    \</div\>\
  \</div\>\
\</div\>\
\</body\>\

Example encoded as [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) in a HTML script tag.

\
\<script type="application/ld+json"\>\
{\
  "@context": "https://schema.org/",\
  "@type": "Course",\
  "name": "Basic Proofreading",\
  "description": "The distance learning training course that takes you \r\n        from complete beginner to PQB qualified proofreader in one step.",\
  "hasCourseInstance": \[\
    {\
      "@type": "CourseInstance",\
      "courseMode": \[\
        "distance learning",\
        "Online"\
      \],\
      "offers": {\
        "@type": "Offer",\
        "price": "395",\
        "priceCurrency": "GBP"\
      }\
    },\
    {\
      "@type": "CourseInstance",\
      "courseMode": \[\
        "Posted",\
        "distance learning"\
      \],\
      "offers": {\
        "@type": "Offer",\
        "price": "440",\
        "priceCurrency": "GBP"\
      }\
    }\
  \]\
}\
\</script\>\

Structured representation of the JSON-LD example.

{ "@context": "https://schema.org/", "@type": "Course", "name": "Basic Proofreading", "description": "The distance learning training course that takes you \r\n from complete beginner to PQB qualified proofreader in one step.", "hasCourseInstance": \[ { "@type": "CourseInstance", "courseMode": \[ "distance learning", "Online" \], "offers": { "@type": "Offer", "price": "395", "priceCurrency": "GBP" } }, { "@type": "CourseInstance", "courseMode": \[ "Posted", "distance learning" \], "offers": { "@type": "Offer", "price": "440", "priceCurrency": "GBP" } } \] }

![Copy to clipboard](/docs/clipboard/clippy.svg)

[Example 4](#eg-0338 "Link: #eg-0338")

Copied

No Markup RDFa JSON-LD Structure

Example notes or example HTML without markup.

\
\<body\>\
\<!--A Bachellor's programme provided by a University, referencing the course code--\>\
\<!--based on http://search.ucas.com/course/summary/463149/physics --\>\
    \<div\>\
        \<h2\>Physics\</h2\>\
        \<div\>\
            \<a href="/provider/324/university-of-bristol"\>\
                \<span\>University of Bristol\</span\>\
            \</a\>\
        \</div\>\
        \<div\>\
            Course code: F300\
        \</div\>\
    \</div\>\
\</body\>\

Example encoded as [RDFa](https://en.wikipedia.org/wiki/RDFa) embedded in HTML.

\
\<body vocab="https://schema.org/"\>\
\<!--A Bachellor's programme provided by a University, referencing the course code--\>\
\<!--based on http://search.ucas.com/course/summary/463149/physics --\>\
    \<div typeof="Course"\>\
        \<h2 property="name"\>Physics\</h2\>\
        \<div property="provider" typeOf="CollegeOrUniversity"\>\
            \<a property="url" href="/provider/324/university-of-bristol"\>\
                \<span property="name"\>University of Bristol\</span\>\
            \</a\>\
        \</div\>\
        \<div\>\
            Course code \<span property="courseCode"\>F300\</span\>\
        \</div\>\
    \</div\>\
\</body\>\

Example encoded as [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) in a HTML script tag.

\
\<script type="application/ld+json"\>\
{\
  "@context": "https://schema.org/",\
  "@type": "Course",\
  "courseCode": "F300",\
  "name": "Physics",\
  "provider": {\
    "@type": "CollegeOrUniversity",\
    "name": "University of Bristol",\
    "url": {"@id": "/provider/324/university-of-bristol"}\
  }\
}\
\</script\>\

Structured representation of the JSON-LD example.

{ "@context": "https://schema.org/", "@type": "Course", "courseCode": "F300", "name": "Physics", "provider": { "@type": "CollegeOrUniversity", "name": "University of Bristol", "url": {"@id": "/provider/324/university-of-bristol"} } }
