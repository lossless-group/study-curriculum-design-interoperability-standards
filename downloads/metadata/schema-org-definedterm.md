---
title: "schema.org Type: DefinedTerm"
source_url: https://schema.org/DefinedTerm
fetched: 2026-11-28
fetched_with: curl
publisher: schema.org
license_terms: "CC BY-SA 3.0 (schema.org Terms of Service)"
---

# DefinedTerm

A Schema.org Type

Usage: [ 10K - 100K Domains Based on monthly aggregations from Google's web index. ](/docs/usage_stats.html) (Google - August 2026)

[Thing](/Thing "Thing") \>

[Intangible](/Intangible "Intangible") \>

[DefinedTerm](/DefinedTerm "DefinedTerm")\

**\[more...\]**

- Canonical URL: https://schema.org/DefinedTerm
- [Check for open issues.](https://github.com/schemaorg/schemaorg/issues?q=is%3Aissue+is%3Aopen+DefinedTerm)

A word, name, acronym, phrase, etc. with a formal definition. Often used in the context of category or subject classification, glossaries or dictionaries, product or creative work types, etc. Use the name property for the term being defined, use termCode if the term has an alpha-numeric code allocated, use description to provide the definition of the term. Use the about property to specify what the term is about.

| Property | Expected Type | Description |
|----|----|----|
| Properties from [DefinedTerm](/DefinedTerm "DefinedTerm") |  |  |
| ` `[`about`](/about "about") | [Thing](/Thing "Thing") | The subject matter of an object. Inverse property: [subjectOf](/subjectOf "subjectOf") |
| ` `[`inDefinedTermSet`](/inDefinedTermSet "inDefinedTermSet") | [DefinedTermSet](/DefinedTermSet "DefinedTermSet")  or [URL](/URL "URL") | A [DefinedTermSet](/DefinedTermSet) that contains this term. |
| ` `[`termCode`](/termCode "termCode") | [Text](/Text "Text") | A code that identifies this [DefinedTerm](/DefinedTerm) within a [DefinedTermSet](/DefinedTermSet). |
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

Instances of [DefinedTerm](/DefinedTerm "DefinedTerm") may appear as a value for the following properties

| Property | On Types | Description |
|----|----|----|
| [assesses](/assesses "assesses") | [CreativeWork](/CreativeWork "CreativeWork")  or [EducationEvent](/EducationEvent "EducationEvent")  or [LearningResource](/LearningResource "LearningResource") | The item being described is intended to assess the competency or learning outcome defined by the referenced term. |
| [biologicalRole](/biologicalRole "biologicalRole") | [BioChemEntity](/BioChemEntity "BioChemEntity") | A role played by the BioChemEntity within a biological context. |
| [certificationIdentification](/certificationIdentification "certificationIdentification") | [Certification](/Certification "Certification") | Identifier of a certification instance (as registered with an independent certification body). Typically this identifier can be used to consult and verify the certification instance. See also [gs1:certificationIdentification](https://www.gs1.org/voc/certificationIdentification). |
| [chemicalRole](/chemicalRole "chemicalRole") | [ChemicalSubstance](/ChemicalSubstance "ChemicalSubstance")  or [MolecularEntity](/MolecularEntity "MolecularEntity") | A role played by the BioChemEntity within a chemical context. |
| [competencyRequired](/competencyRequired "competencyRequired") | [EducationalOccupationalCredential](/EducationalOccupationalCredential "EducationalOccupationalCredential")  or [LearningResource](/LearningResource "LearningResource") | Knowledge, skill, ability or personal attribute that must be demonstrated by a person or other entity in order to do something such as earn an Educational Occupational Credential or understand a LearningResource. |
| [creativeWorkStatus](/creativeWorkStatus "creativeWorkStatus") | [CreativeWork](/CreativeWork "CreativeWork") | The status of a creative work in terms of its stage in a lifecycle. Example terms include Incomplete, Draft, Published, Obsolete. Some organizations define a set of terms for the stages of their publication lifecycle. |
| [credentialCategory](/credentialCategory "credentialCategory") | [Credential](/Credential "Credential") | The category or type of credential being described, for example "degree”, “certificate”, “badge”, or more specific term. |
| [educationalLevel](/educationalLevel "educationalLevel") | [CreativeWork](/CreativeWork "CreativeWork")  or [EducationEvent](/EducationEvent "EducationEvent")  or [EducationalOccupationalCredential](/EducationalOccupationalCredential "EducationalOccupationalCredential")  or [LearningResource](/LearningResource "LearningResource") | The level in terms of progression through an educational or training context. Examples of educational levels include 'beginner', 'intermediate' or 'advanced', and formal sets of level indicators. |
| [educationalUse](/educationalUse "educationalUse") | [CreativeWork](/CreativeWork "CreativeWork")  or [LearningResource](/LearningResource "LearningResource") | The purpose of a work in the context of education; for example, 'assignment', 'group work'. |
| [errorCode](/errorCode "errorCode") | [Error](/Error "Error") | Application or platform dependant error code. |
| [expressedIn](/expressedIn "expressedIn") | [Gene](/Gene "Gene") | Tissue, organ, biological sample, etc in which activity of this gene has been observed experimentally. For example brain, digestive system. |
| [financialAidEligible](/financialAidEligible "financialAidEligible") | [Course](/Course "Course")  or [EducationalOccupationalProgram](/EducationalOccupationalProgram "EducationalOccupationalProgram") | A financial aid type or program which students may use to pay for tuition or fees associated with the program. |
| [genre](/genre "genre") | [BroadcastChannel](/BroadcastChannel "BroadcastChannel")  or [CreativeWork](/CreativeWork "CreativeWork")  or [MusicGroup](/MusicGroup "MusicGroup") | Genre of the creative work, broadcast channel or group. |
| [hasDefinedTerm](/hasDefinedTerm "hasDefinedTerm") | [DefinedTermSet](/DefinedTermSet "DefinedTermSet")  or [Taxon](/Taxon "Taxon") | A Defined Term contained in this term set. |
| [hasMolecularFunction](/hasMolecularFunction "hasMolecularFunction") | [BioChemEntity](/BioChemEntity "BioChemEntity") | Molecular function performed by this BioChemEntity; please use PropertyValue if you want to include any evidence. |
| [incentivizedItem](/incentivizedItem "incentivizedItem") | [FinancialIncentive](/FinancialIncentive "FinancialIncentive") | The type or specific product(s) and/or service(s) being incentivized. DefinedTermSets are used for product and service categories such as the United Nations Standard Products and Services Code: `{ "@type": "DefinedTerm", "inDefinedTermSet": "https://www.unspsc.org/", "termCode": "261315XX", "name": "Photovoltaic module" } ` For a specific product or service, use the Product type: `{ "@type": "Product", "name": "Kenmore White 17" Microwave", } ` For multiple different incentivized items, use multiple [DefinedTerm](/DefinedTerm) or [Product](/Product). |
| [industry](/industry "industry") | [JobPosting](/JobPosting "JobPosting") | The industry associated with the job position. |
| [isInvolvedInBiologicalProcess](/isInvolvedInBiologicalProcess "isInvolvedInBiologicalProcess") | [BioChemEntity](/BioChemEntity "BioChemEntity") | Biological process this BioChemEntity is involved in; please use PropertyValue if you want to include any evidence. |
| [isLocatedInSubcellularLocation](/isLocatedInSubcellularLocation "isLocatedInSubcellularLocation") | [BioChemEntity](/BioChemEntity "BioChemEntity") | Subcellular location where this BioChemEntity is located; please use PropertyValue if you want to include any evidence. |
| [jobTitle](/jobTitle "jobTitle") | [Person](/Person "Person") | The job title of the person (for example, Financial Manager). |
| [keywords](/keywords "keywords") | [CreativeWork](/CreativeWork "CreativeWork")  or [Event](/Event "Event")  or [Organization](/Organization "Organization")  or [Place](/Place "Place")  or [Product](/Product "Product") | Keywords or tags used to describe some item. Multiple textual entries in a keywords list are typically delimited by commas, or by repeating the property. |
| [learningResourceType](/learningResourceType "learningResourceType") | [CreativeWork](/CreativeWork "CreativeWork")  or [LearningResource](/LearningResource "LearningResource") | The predominant type or kind characterizing the learning resource. For example, 'presentation', 'handout'. |
| [measurementMethod](/measurementMethod "measurementMethod") | [DataCatalog](/DataCatalog "DataCatalog")  or [DataDownload](/DataDownload "DataDownload")  or [Dataset](/Dataset "Dataset")  or [Observation](/Observation "Observation")  or [PropertyValue](/PropertyValue "PropertyValue")  or [StatisticalVariable](/StatisticalVariable "StatisticalVariable") | A subproperty of [measurementTechnique](/measurementTechnique) that can be used for specifying specific methods, in particular via [MeasurementMethodEnum](/MeasurementMethodEnum). |
| [measurementTechnique](/measurementTechnique "measurementTechnique") | [DataCatalog](/DataCatalog "DataCatalog")  or [DataDownload](/DataDownload "DataDownload")  or [Dataset](/Dataset "Dataset")  or [Observation](/Observation "Observation")  or [PropertyValue](/PropertyValue "PropertyValue")  or [StatisticalVariable](/StatisticalVariable "StatisticalVariable") | A technique, method or technology used in an [Observation](/Observation), [StatisticalVariable](/StatisticalVariable) or [Dataset](/Dataset) (or [DataDownload](/DataDownload), [DataCatalog](/DataCatalog)), corresponding to the method used for measuring the corresponding variable(s) (for datasets, described using [variableMeasured](/variableMeasured); for [Observation](/Observation), a [StatisticalVariable](/StatisticalVariable)). Often but not necessarily each [variableMeasured](/variableMeasured) will have an explicit representation as (or mapping to) an property such as those defined in Schema.org, or other RDF vocabularies and "knowledge graphs". In that case the subproperty of [variableMeasured](/variableMeasured) called [measuredProperty](/measuredProperty) is applicable. The [measurementTechnique](/measurementTechnique) property helps when extra clarification is needed about how a [measuredProperty](/measuredProperty) was measured. This is oriented towards scientific and scholarly dataset publication but may have broader applicability; it is not intended as a full representation of measurement, but can often serve as a high level summary for dataset discovery. For example, if [variableMeasured](/variableMeasured) is: molecule concentration, [measurementTechnique](/measurementTechnique) could be: "mass spectrometry" or "nmr spectroscopy" or "colorimetry" or "immunofluorescence". If the [variableMeasured](/variableMeasured) is "depression rating", the [measurementTechnique](/measurementTechnique) could be "Zung Scale" or "HAM-D" or "Beck Depression Inventory". If there are several [variableMeasured](/variableMeasured) properties recorded for some given data object, use a [PropertyValue](/PropertyValue) for each [variableMeasured](/variableMeasured) and attach the corresponding [measurementTechnique](/measurementTechnique). The value can also be from an enumeration, organized as a [MeasurementMethodEnum](/MeasurementMethodEnum). |
| [pattern](/pattern "pattern") | [CreativeWork](/CreativeWork "CreativeWork")  or [Product](/Product "Product") | A pattern that something has, for example 'polka dot', 'striped', 'Canadian flag'. Values are typically expressed as text, although links to controlled value schemes are also supported. |
| [physicalRequirement](/physicalRequirement "physicalRequirement") | [JobPosting](/JobPosting "JobPosting") | A description of the types of physical activity associated with the job. Defined terms such as those in O\*net may be used, but note that there is no way to specify the level of ability as well as its nature when using a defined term. |
| [potentialUse](/potentialUse "potentialUse") | [ChemicalSubstance](/ChemicalSubstance "ChemicalSubstance")  or [MolecularEntity](/MolecularEntity "MolecularEntity") | Intended use of the BioChemEntity by humans. |
| [programType](/programType "programType") | [EducationalOccupationalProgram](/EducationalOccupationalProgram "EducationalOccupationalProgram") | The type of educational or occupational program. For example, classroom, internship, alternance, etc. |
| [pronouns](/pronouns "pronouns") | [Person](/Person "Person") | A short string listing or describing pronouns for a person. Typically the person concerned is the best authority as pronouns are a critical part of personal identity and expression. Publishers and consumers of this information are reminded to treat this data responsibly, take country-specific laws related to gender expression into account, and be wary of out-of-date data and drawing unwarranted inferences about the person being described. In English, formulations such as "they/them", "she/her", and "he/him" are commonly used online and can also be used here. We do not intend to enumerate all possible micro-syntaxes in all languages. More structured and well-defined external values for pronouns can be referenced using the [StructuredValue](/StructuredValue) or [DefinedTerm](/DefinedTerm) values. |
| [sensoryRequirement](/sensoryRequirement "sensoryRequirement") | [JobPosting](/JobPosting "JobPosting") | A description of any sensory requirements and levels necessary to function on the job, including hearing and vision. Defined terms such as those in O\*net may be used, but note that there is no way to specify the level of ability as well as its nature when using a defined term. |
| [size](/size "size") | [CreativeWork](/CreativeWork "CreativeWork")  or [Product](/Product "Product") | A standardized size of a product or creative work, specified either through a simple textual string (for example 'XL', '32Wx34L'), a QuantitativeValue with a unitCode, or a comprehensive and structured [SizeSpecification](/SizeSpecification); in other cases, the [width](/width), [height](/height), [depth](/depth) and [weight](/weight) properties may be more applicable. |
| [skills](/skills "skills") | [JobPosting](/JobPosting "JobPosting")  or [Occupation](/Occupation "Occupation")  or [Organization](/Organization "Organization")  or [Person](/Person "Person") | A statement of knowledge, skill, ability, task or any other assertion expressing a competency that is either claimed by a person, an organization or desired or required to fulfill a role or to work in an occupation. |
| [substanceOfConcern](/substanceOfConcern "substanceOfConcern") | [Product](/Product "Product") | A substance of concern (SoC) contained within the product, typically based on regulatory lists like REACH or RoHS. |
| [taxonomicRange](/taxonomicRange "taxonomicRange") | [BioChemEntity](/BioChemEntity "BioChemEntity") | The taxonomic grouping of the organism that expresses, encodes, or in some way related to the BioChemEntity. |
| [teaches](/teaches "teaches") | [CreativeWork](/CreativeWork "CreativeWork")  or [EducationEvent](/EducationEvent "EducationEvent")  or [LearningResource](/LearningResource "LearningResource") | The item being described is intended to help a person learn the competency or learning outcome defined by the referenced term. |
| [valueReference](/valueReference "valueReference") | [PropertyValue](/PropertyValue "PropertyValue")  or [QualitativeValue](/QualitativeValue "QualitativeValue")  or [QuantitativeValue](/QuantitativeValue "QuantitativeValue") | A secondary value that provides additional information on the original value, e.g. a reference temperature or a type of measurement. |
| [variesBy](/variesBy "variesBy") | [ProductGroup](/ProductGroup "ProductGroup") | Indicates the property or properties by which the variants in a [ProductGroup](/ProductGroup) vary, e.g. their size, color etc. Schema.org properties can be referenced by their short name e.g. "color"; terms defined elsewhere can be referenced with their URIs. Variant properties can be provided using [PropertyValue](/PropertyValue) instead of plain [Text](/Text), to allow specification of the values available for a variant property. |

\

#### More specific Types

- [CategoryCode](/CategoryCode "CategoryCode")

#### Source

<https://github.com/schemaorg/schemaorg/issues/894>

\

### Examples

![Copy to clipboard](/docs/clipboard/clippy.svg)

[Example 1](#eg-0287 "Link: #eg-0287")

Copied

No Markup JSON-LD Structure

Example notes or example HTML without markup.

\
Systems Research Engineer at a Software Publishers (NAICS code 511210)\

Example encoded as [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) in a HTML script tag.

\
\<script type="application/ld+json"\>\
{\
  "@context": "https://schema.org/",\
  "@type": "JobPosting",\
  "title": "Systems Research Engineer",\
  "industry": {\
    "@type": "DefinedTerm",\
    "termCode": "511210",\
    "name": "Software Publishers",\
    "url": "https://www.naics.com/naics-code-description/?code=511210",\
    "inDefinedTermSet": "NAICS (North American Industry Classification System)"\
  }\
}\
\</script\>\

Structured representation of the JSON-LD example.

{ "@context": "https://schema.org/", "@type": "JobPosting", "title": "Systems Research Engineer", "industry": { "@type": "DefinedTerm", "termCode": "511210", "name": "Software Publishers", "url": "https://www.naics.com/naics-code-description/?code=511210", "inDefinedTermSet": "NAICS (North American Industry Classification System)" } }

![Copy to clipboard](/docs/clipboard/clippy.svg)

[Example 2](#eg-0314 "Link: #eg-0314")

Copied

No Markup Microdata RDFa JSON-LD Structure

Example notes or example HTML without markup.

\
\<div\>\
   \<h1\>Library of Congress Resource Type: \<b\>Manuscript\</b\>\</h1\>\
   Code: \<b\>Man\</b\>\
\</div\>\

Example encoded as [Microdata](https://en.wikipedia.org/wiki/Microdata_(HTML)) embedded in HTML.

\
\<div itemscope itemtype="https://schema.org/DefinedTerm"\>\
   \<h1\>Library of Congress Resource Type: \<b\>\<span itemprop="name"\>Manuscript\</span\>\</b\>\</h1\>\
   Code: \<b\>\<span itemprop="termCode"\>Man\</span\>\</b\>\
   \<link itemprop="inDefinedTermSet" href="http://id.loc.gov/vocabulary/resourceTypes"/\>\
\</div\>\

Example encoded as [RDFa](https://en.wikipedia.org/wiki/RDFa) embedded in HTML.

\
\<div vocab="https://schema.org/" typeof="DefinedTerm"\>\
   \<h1\>Library of Congress Resource Type: \<b\>\<span property="name"\>Manuscript\</span\>\</b\>\</h1\>\
   Code: \<b\>\<span property="termCode"\>Man\</span\>\</b\>\
   \<link property="inDefinedTermSet" href="http://id.loc.gov/vocabulary/resourceTypes"/\>\
\</div\>\

Example encoded as [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) in a HTML script tag.

\
{\
 "@context": "https://schema.org/",\
 "@type": "DefinedTerm",\
 "termCode": "Man",\
 "inDefinedTermSet": "http://id.loc.gov/vocabulary/resourceTypes"\
}\

Structured representation of the JSON-LD example.

{ "@context": "https://schema.org/", "@type": "DefinedTerm", "termCode": "Man", "inDefinedTermSet": "http://id.loc.gov/vocabulary/resourceTypes" }

![Copy to clipboard](/docs/clipboard/clippy.svg)

[Example 3](#eg-0315 "Link: #eg-0315")

Copied

No Markup Microdata RDFa JSON-LD Structure

Example notes or example HTML without markup.

\
\<div\>\
    \<div\>\
     \<h1\>\<a href="http://openjurist.org/dictionary/Ballentine"\>Ballentine\&apos;s Law Dictionary\</a\>\</h1\>\
    \</div\>\
    \<div\>\
        \<h2\>Dictionary term\</h2\>\
        Name: calendar year\<br/\>\
        Description: The period from January 1st to December 31st, inclusive, of any year.\<br/\>\
        In Dictionary: Ballentine\&apos;s Law Dictionary\
    \</div\>\
    \<div\>\
        \<h2\>Dictionary term\</h2\>\
        Name: schema\<br/\>\
        Description: A representation of a plan or theory in the form of an outline or model.\<br/\>\
        In Dictionary: Ballentine\&apos;s Law Dictionary\
    \</div\>\
\</div\>\

Example encoded as [Microdata](https://en.wikipedia.org/wiki/Microdata_(HTML)) embedded in HTML.

\
\<div\>\
    \<div itemscope itemtype="https://schema.org/DefinedTermSet"\>\
    \<link itemprop="additionalType" href="https://schema.org/Book"\>\
     \<h1\>\<a itemprop="url" href="http://openjurist.org/dictionary/Ballentine"\>\<span itemprop="name"\>Ballentine\&apos;s Law Dictionary\</span\>\</a\>\</h1\>\
    \</div\>\
    \<div itemscope itemtype="https://schema.org/DefinedTerm"\>\
        \<h2\>Dictionary term\</h2\>\
        \<link itemprop="url" href="http://openjurist.org/dictionary/Ballentine/term/calendar-year"/\>\
        Name: \<span itemprop="name"\>calendar year\</span\>\<br/\>\
        Description: \<span itemprop="description"\>The period from January 1st to December 31st, inclusive, of any year.\</span\>\<br/\>\
        In Dictionary: Ballentine\&apos;s Law Dictionary\
        \<link itemprop="inDefinedTermSet" href="http://openjurist.org/dictionary/Ballentine"\>\
    \</div\>\
    \<div itemscope itemtype="https://schema.org/DefinedTerm"\>\
        \<h2\>Dictionary term\</h2\>\
        \<link itemprop="url" href="http://openjurist.org/dictionary/Ballentine/term/schema"/\>\
        Name: \<span itemprop="name"\>schema\</span\>\<br/\>\
        Description: \<span itemprop="description"\>A representation of a plan or theory in the form of an outline or model.\</span\>\<br/\>\
        In Dictionary: Ballentine\&apos;s Law Dictionary\
        \<link itemprop="inDefinedTermSet" href="http://openjurist.org/dictionary/Ballentine"\>\
    \</div\>\
\</div\>\

Example encoded as [RDFa](https://en.wikipedia.org/wiki/RDFa) embedded in HTML.

\
\<div  vocab="https://schema.org/"\>\
    \<div typeof="DefinedTermSet Book"\>\
     \<h1\>\<a property="url" href="http://openjurist.org/dictionary/Ballentine"\>\<span property="name"\>Ballentine\&apos;s Law Dictionary\</span\>\</a\>\</h1\>\
    \</div\>\
    \<div typeof="DefinedTerm"\>\
        \<h2\>Dictionary term\</h2\>\
        \<link property="url" href="http://openjurist.org/dictionary/Ballentine/term/calendar-year"/\>\
        Name: \<span property="name"\>calendar year\</span\>\<br/\>\
        Description: \<span property="description"\>The period from January 1st to December 31st, inclusive, of any year.\</span\>\<br/\>\
        In Dictionary: Ballentine\&apos;s Law Dictionary\
        \<link property="inDefinedTermSet" href="http://openjurist.org/dictionary/Ballentine"\>\
    \</div\>\
    \<div typeof="DefinedTerm"\>\
        \<h2\>Dictionary term\</h2\>\
        \<link property="url" href="http://openjurist.org/dictionary/Ballentine/term/schema"/\>\
        Name: \<span property="name"\>schema\</span\>\<br/\>\
        Description: \<span property="description"\>A representation of a plan or theory in the form of an outline or model.\</span\>\<br/\>\
        In Dictionary: Ballentine\&apos;s Law Dictionary\
        \<link property="inDefinedTermSet" href="http://openjurist.org/dictionary/Ballentine"\>\
    \</div\>\
\</div\>\

Example encoded as [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) in a HTML script tag.

\
\[\
    {\
        "@context": "https://schema.org/"\
    },\
    {\
        "@type": \["DefinedTermSet","Book"\],\
        "@id": "http://openjurist.org/dictionary/Ballentine",\
        "name": "Ballentine's Law Dictionary"\
    },\
    {\
        "@type": "DefinedTerm",\
        "@id": "http://openjurist.org/dictionary/Ballentine/term/calendar-year",\
        "name": "calendar year",\
        "description": "The period from January 1st to December 31st, inclusive, of any year.",\
        "inDefinedTermSet": "http://openjurist.org/dictionary/Ballentine"\
    },\
    {\
        "@type": "DefinedTerm",\
        "@id": "http://openjurist.org/dictionary/Ballentine/term/schema",\
        "name": "schema",\
        "description": "A representation of a plan or theory in the form of an outline or model.",\
        "inDefinedTermSet": "http://openjurist.org/dictionary/Ballentine"\
    }\
\]\

Structured representation of the JSON-LD example.

\[ { "@context": "https://schema.org/" }, { "@type": \["DefinedTermSet","Book"\], "@id": "http://openjurist.org/dictionary/Ballentine", "name": "Ballentine's Law Dictionary" }, { "@type": "DefinedTerm", "@id": "http://openjurist.org/dictionary/Ballentine/term/calendar-year", "name": "calendar year", "description": "The period from January 1st to December 31st, inclusive, of any year.", "inDefinedTermSet": "http://openjurist.org/dictionary/Ballentine" }, { "@type": "DefinedTerm", "@id": "http://openjurist.org/dictionary/Ballentine/term/schema", "name": "schema", "description": "A representation of a plan or theory in the form of an outline or model.", "inDefinedTermSet": "http://openjurist.org/dictionary/Ballentine" } \]

![Copy to clipboard](/docs/clipboard/clippy.svg)

[Example 4](#eg-0316 "Link: #eg-0316")

Copied

No Markup Microdata RDFa JSON-LD Structure

Example notes or example HTML without markup.

\
\<div\>\
    \<h1\>Occupation Term defined by \<a href="http://onetonline.org"\>O\*Net Online\</a\>\</h1\>\
    \<h2\>51-6042.00 - Shoe Machine Operators and Tenders\</h2\>\
    Operate or tend a variety of machines to join, decorate, reinforce, or finish shoes and shoe parts.\
\</div\>\

Example encoded as [Microdata](https://en.wikipedia.org/wiki/Microdata_(HTML)) embedded in HTML.

\
\<div itemscope itemtype="https://schema.org/DefinedTerm"\>\
    \<h1\>Occupation Term defined by \<a itemprop="inDefinedTermSet" href="http://onetonline.org"\>O\*Net Online\</a\>\</h1\>\
    \<h2\>\<span itemprop="termCode"\>51-6042.00\</span\> - \<span itemprop="name"\>Shoe Machine Operators and Tenders\</span\>\</h2\>\
    \<span itemprop="description"\>Operate or tend a variety of machines to join, decorate, reinforce, or finish shoes and shoe parts.\</span\>\
\</div\>\

Example encoded as [RDFa](https://en.wikipedia.org/wiki/RDFa) embedded in HTML.

\
\<div vocab="https://schema.org/" typeof="DefinedTerm"\>\
    \<h1\>Occupation Term defined by \<a property="inDefinedTermSet" href="http://onetonline.org"\>O\*Net Online\</a\>\</h1\>\
    \<h2\>\<span property="termCode"\>51-6042.00\</span\> - \<span property="name"\>Shoe Machine Operators and Tenders\</span\>\</h2\>\
    \<span property="description"\>Operate or tend a variety of machines to join, decorate, reinforce, or finish shoes and shoe parts.\</span\>\
\</div\>\

Example encoded as [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) in a HTML script tag.

\
{\
 "@context": "https://schema.org/",\
 "@type": "DefinedTerm",\
 "name": "Shoe Machine Operators and Tenders",\
 "termCode": "51-6042.00",\
 "description": "Operate or tend a variety of machines to join, decorate, reinforce, or finish shoes and shoe parts.",\
 "inDefinedTermSet": "http://onetonline.org"\
}\

Structured representation of the JSON-LD example.

{ "@context": "https://schema.org/", "@type": "DefinedTerm", "name": "Shoe Machine Operators and Tenders", "termCode": "51-6042.00", "description": "Operate or tend a variety of machines to join, decorate, reinforce, or finish shoes and shoe parts.", "inDefinedTermSet": "http://onetonline.org" }
