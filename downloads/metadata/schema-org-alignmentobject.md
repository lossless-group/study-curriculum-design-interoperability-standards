---
title: "schema.org Type: AlignmentObject"
source_url: https://schema.org/AlignmentObject
fetched: 2026-11-28
fetched_with: curl
publisher: schema.org
license_terms: "CC BY-SA 3.0 (schema.org Terms of Service)"
---

# AlignmentObject

A Schema.org Type

Usage: [ 1K - 10K Domains Based on monthly aggregations from Google's web index. ](/docs/usage_stats.html) (Google - August 2026)

[Thing](/Thing "Thing") \>

[Intangible](/Intangible "Intangible") \>

[AlignmentObject](/AlignmentObject "AlignmentObject")\

**\[more...\]**

- Canonical URL: https://schema.org/AlignmentObject
- [Check for open issues.](https://github.com/schemaorg/schemaorg/issues?q=is%3Aissue+is%3Aopen+AlignmentObject)

An intangible item that describes an alignment between a learning resource and a node in an educational framework. Should not be used where the nature of the alignment can be described using a simple property, for example to express that a resource [teaches](/teaches) or [assesses](/assesses) a competency.

| Property | Expected Type | Description |
|----|----|----|
| Properties from [AlignmentObject](/AlignmentObject "AlignmentObject") |  |  |
| ` `[`alignmentType`](/alignmentType "alignmentType") | [Text](/Text "Text") | A category of alignment between the learning resource and the framework node. Recommended values include: 'requires', 'textComplexity', 'readingLevel', and 'educationalSubject'. |
| ` `[`educationalFramework`](/educationalFramework "educationalFramework") | [Text](/Text "Text") | The framework to which the resource being described is aligned. |
| ` `[`targetDescription`](/targetDescription "targetDescription") | [Text](/Text "Text") | The description of a node in an established educational framework. |
| ` `[`targetName`](/targetName "targetName") | [Text](/Text "Text") | The name of a node in an established educational framework. |
| ` `[`targetUrl`](/targetUrl "targetUrl") | [URL](/URL "URL") | The URL of a node in an established educational framework. |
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

Instances of [AlignmentObject](/AlignmentObject "AlignmentObject") may appear as a value for the following properties

| Property | On Types | Description |
|----|----|----|
| [coursePrerequisites](/coursePrerequisites "coursePrerequisites") | [Course](/Course "Course") | Requirements for taking the Course. May be completion of another [Course](/Course) or a textual description like "permission of instructor". Requirements may be a pre-requisite competency, referenced using [AlignmentObject](/AlignmentObject). |
| [educationalAlignment](/educationalAlignment "educationalAlignment") | [CreativeWork](/CreativeWork "CreativeWork")  or [LearningResource](/LearningResource "LearningResource") | An alignment to an established educational framework. This property should not be used where the nature of the alignment can be described using a simple property, for example to express that a resource [teaches](/teaches) or [assesses](/assesses) a competency. |
| [programPrerequisites](/programPrerequisites "programPrerequisites") | [EducationalOccupationalProgram](/EducationalOccupationalProgram "EducationalOccupationalProgram") | Prerequisites for enrolling in the program. |

### Acknowledgements

LRMI project

This class is based on the work of the LRMI project, see [lrmi.net](http://lrmi.net) for details.

### Examples

![Copy to clipboard](/docs/clipboard/clippy.svg)

[Example 1](#eg-0380 "Link: #eg-0380")

Copied

No Markup Microdata RDFa JSON-LD Structure

Example notes or example HTML without markup.

\
\<div\>\
    \<h1\>The Declaration of Arbroath\</h1\>\
    \<p\>A lesson plan for teachers with associated video.\
       Typical length of lesson, 1 hour.\
       Recommended for children aged 10-12 years old.\
    \</p\>\
    \<p\>Subject: Wars of Scottish independence\</p\>\
    \<p\>Alignment to curriculum:\</p\>\
    \<ul\>\
        \<li\>England\
            National Curriculum: KS 3 History: The middle ages (12th to 15th century)\
        \</li\>\
        \<li\>Scotland\
            SCQF: Level 2\
            Curriculum for Excellence: Social studies: people past events and societies\
        \</li\>\
    \</ul\>\
    \<p\>Link to lesson plan: \<a href="http://example.org/lessonplan"\>http://example.org/lessonplan\</a\>\</p\>\
    \<video\>\
        \<source src="http://example.org/movie.mp4" type="video/mp4" /\>\
        Duration 03:12\
    \</video\>\
    \<p\>This example is based on \<a href="http://www.bbc.co.uk/education/clips/z3sjtfr"\>Declaration of Arbroath\</a\> from BBC Bitesize\</p\>\
\
\</div\>\

Example encoded as [Microdata](https://en.wikipedia.org/wiki/Microdata_(HTML)) embedded in HTML.

\
\<div itemscope itemtype="https://schema.org/WebPage"\>\
    \<h1 itemprop="name"\>The Declaration of Arbroath\</h1\>\
    \<p\>A \<span itemprop="learningResourceType"\>lesson plan\</span\>\
       for \<span itemprop="audience"\
                 itemscope itemtype="https://schema.org/EducationalAudience"\>\
           \<span itemprop="educationalRole"\>teacher\</span\>\</span\>s with associated video.\
       Typical length of lesson, \<span itemprop="timeRequired" content="PT1H"\>1 hour\</span\>.\
       Recommended for children aged \<span itemprop="typicalAgeRange"\>10-12\</span\> years old.\
    \</p\>\
    \<p\>Subject: \<span itemprop="about"\>Wars of Scottish independence\</span\>\</p\>\
    \<p\>Alignment to curriculum:\</p\>\
    \<ul\>\
        \<li\>England\
            \<span itemprop="educationalLevel"\
                  itemscope itemtype="https://schema.org/DefinedTerm"\>\
                \<span itemprop="inDefinedTermSet"\
                      itemscope\
                      itemtype="https://schema.org/DefinedTermSet"\>\
                  \<span itemprop="name"\>The National Curriculum for England\</span\>:\
                  \<link itemprop="url" href="https://www.gov.uk/government/collections/national-curriculum" /\>\
\
                \</span\>\
                \<span itemprop="name"\>Key Stage 3\</span\>\
            \</span\>\
            \<span itemprop="educationalAlignment"\
                  itemscope itemtype="https://schema.org/AlignmentObject"\>\
                \<meta itemprop="alignmentType" content="educationalSubject" /\>\
                \<meta itemprop="educationalFramework" content="The National Curriculum for England" /\>\
                \<span itemprop="targetName"\>History: The middle ages (12th to 15th century)\</span\>\
                \<link itemprop="targetUrl" href="http://example.org/ENC/subjects/3102"\>\
            \</span\>\
        \</li\>\
        \<li\>Scotland\
            \<span itemprop="educationalLevel"\
                  itemscope itemtype="https://schema.org/DefinedTerm"\>\
                \<span itemprop="inDefinedTermSet"\
                      itemscope\
                      itemtype="https://schema.org/DefinedTermSet"\>\
                  \<span itemprop="name"\>SCQF\</span\>\
                  \<link itemprop="url" href="https://scqf.org.uk/"\>\
                \</span\>:\
                \<span itemprop="name"\>Level 2\</span\>\
            \</span\>\
            \<span itemprop="educationalAlignment"\
                  itemscope itemtype="https://schema.org/AlignmentObject"\>\
                \<meta itemprop="alignmentType" content="educationalSubject" /\>\
                \<span itemprop="educationalFramework"\> Curriculum for Excellence\</span\>:\
                \<span itemprop="targetName"\>Social studies: people past events and societies\</span\>\
                \<link itemprop="targetUrl" href="http://example.org/CFE/subjects/3362"\>\
            \</span\>\
        \</li\>\
    \</ul\>\
    \<p\>Link to lesson plan: \<a itemprop="url" href="http://example.org/lessonplan"\>http://example.org/lessonplan\</a\>\</p\>\
    \<video itemprop="video" itemscope itemtype="https://schema.org/VideoObject"\>\
        \<source itemprop="url" src="http://example.org/movie.mp4" type="video/mp4"\>\
        \<span itemprop="name"\>Video Title\</span\>\
        \<span itemprop="description"\>Video description\</span\>\
        \<span itemprop="uploadDate"\>2000-01-01\</span\>\
        \<img itemprop="thumbnailUrl" src="http://example.org/thubnail.mp4" alt="thumbnail" \>\
        Duration: \<span itemprop="duration" content="PT3M12S"\>03:12\</span\>\
    \</video\>\
    \<p\>This example is based on \<a itemprop="isBasedOn" href="http://www.bbc.co.uk/education/clips/z3sjtfr"\>Declaration of Arbroath\</a\> from BBC Bitesize\</p\>\
\</div\>\

Example encoded as [RDFa](https://en.wikipedia.org/wiki/RDFa) embedded in HTML.

\
\<div vocab="https://schema.org/" typeof="WebPage"\>\
    \<h1 property="name"\>The Declaration of Arbroath\</h1\>\
    \<p\>A \<span property="learningResourceType"\>lesson plan\</span\>\
       for \<span rel="audience"\
                 typeof="EducationalAudience"\>\
           \<span property="educationalRole"\>teacher\</span\>\</span\>s with associated video.\
       Typical length of lesson, \<span property="timeRequired" content="PT1H"\>1 hour\</span\>.\
       Recommended for children aged \<span property="typicalAgeRange"\>10-12\</span\> years old.\
    \</p\>\
    \<p\>Subject: \<span property="about"\>Wars of Scottish independence\</span\>\</p\>\
    \<p\>Alignment to curriculum:\</p\>\
    \<ul\>\
        \<li\>England\
            \<span rel="educationalLevel"\
                  typeof="https://schema.org/DefinedTerm"\>\
                \<span property="inDefinedTermSet"\
                   typeof="https://schema.org/DefinedTermSet"\>\
                  \<span property="name"\>The National Curriculum for England\</span\>:\
                  \<link property="url" href="https://www.gov.uk/government/collections/national-curriculum"/\>\
                \</span\>:\
                \<span property="name"\>KS 3\</span\>\
            \</span\>\
            \<span rel="educationalAlignment"\
                  typeof="https://schema.org/AlignmentObject"\>\
                \<meta property="alignmentType" content="educationalSubject" /\>\
                \<meta property="educationalFramework" content="The National Curriculum for England" /\>\
                \<span property="targetName"\>History: The middle ages (12th to 15th century)\</span\>\
                \<link property="targetUrl" href="http://example.org/ENC/subjects/3102" /\>\
            \</span\>\
        \</li\>\
        \<li\>Scotland\
            \<span rel="educationalLevel"\
                typeof="https://schema.org/DefinedTerm"\>\
              \<span property="inDefinedTermSet"\
                typeof="https://schema.org/DefinedTermSet" \>\
                \<span property="name"\>SCQF\</span\>\
                \<link property="url" href="https://scqf.org.uk/"\>\
              \</span\>:\
              \<span property="name"\>Level 2\</span\>\
            \</span\>\
            \<span rel="educationalAlignment"\
                  typeof="https://schema.org/AlignmentObject"\>\
                \<meta property="alignmentType" content="educationalSubject" /\>\
                \<span property="educationalFramework"\> Curriculum for Excellence\</span\>:\
                \<span property="targetName"\>Social studies: people past events and societies\</span\>\
                \<link property="targetUrl" href="http://example.org/CFE/subjects/3362" /\>\
            \</span\>\
        \</li\>\
    \</ul\>\
    \<p\>Link to lesson plan: \<a property="url" href="http://example.org/lessonplan"\>http://example.org/lessonplan\</a\>\</p\>\
    \<video rel="video" typeof="https://schema.org/VideoObject"\>\
        \<source property="url" src="http://example.org/movie.mp4" type="video/mp4" /\>\
        \<span property="name"\>Video Title\</span\>\
        \<span property="description"\>Video description\</span\>\
        \<span property="uploadDate"\>2000-01-01\</span\>\
        \<img property="thumbnailUrl" src="http://example.org/thubnail.mp4" alt="thumbnail" /\>\
        Duration: \<span property="duration" content="PT3M12S"\>03:12\</span\>\
    \</video\>\
    \<p\>This example is based on \<a property="isBasedOn" href="http://www.bbc.co.uk/education/clips/z3sjtfr"\>Declaration of Arbroath\</a\> from BBC Bitesize\</p\>\
\</div\>\

Example encoded as [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) in a HTML script tag.

\
\<script type="application/ld+json"\>\
\
{\
  "@context":  "https://schema.org/",\
  "@type": "WebPage",\
  "name": "The Declaration of Arbroath",\
  "about": "Wars of Scottish independence",\
  "learningResourceType": "lesson plan",\
  "timeRequired": "PT1H",\
  "typicalAgeRange": "10-12",\
  "audience": {\
      "@type": "EducationalAudience",\
      "educationalRole": "teacher"\
  },\
  "educationalAlignment": \[\
    {\
      "@type": "AlignmentObject",\
      "alignmentType": "educationalSubject",\
      "educationalFramework": " Curriculum for Excellence",\
      "targetName": "Social studies: people past events and societies",\
      "targetUrl": "http://example.org/CFE/subjects/3362"\
    },\
    {\
      "@type": "AlignmentObject",\
      "alignmentType": "educationalSubject",\
      "educationalFramework": "The National Curriculum for England",\
      "targetName": "History: The middle ages (12th to 15th century)",\
      "targetUrl" : "http://example.org/ENC/subjects/3102"\
    }\
  \],\
  "educationalLevel": \[\
    {\
      "@type": "DefinedTerm",\
      "name": "Level 2",\
      "inDefinedTermSet": {\
        "@type": "DefinedTermSet",\
        "name": "SCQF",\
        "url": "https://scqf.org.uk/"\
      }\
    },\
    {\
      "@type": "DefinedTerm",\
      "name": "KS 3",\
      "inDefinedTermSet": {\
        "@type": "DefinedTermSet",\
        "name": "The National Curriculum for England",\
        "url": "https://www.gov.uk/government/collections/national-curriculum"\
      }\
    }\
  \],\
  "url" : "http://example.org/lessonplan",\
\
  "video": {\
    "@type": "VideoObject",\
    "description": "Video description",\
    "duration": "PT3M12S",\
    "name": "Video Title",\
    "thumbnailUrl": "http://example.org/thubnail.mp4",\
    "uploadDate": "2000-01-01",\
    "url" : "http://example.org/movie.mp4"\
  },\
  "isBasedOn": "http://www.bbc.co.uk/education/clips/z3sjtfr"\
}\
\</script\>\

Structured representation of the JSON-LD example.

{ "@context": "https://schema.org/", "@type": "WebPage", "name": "The Declaration of Arbroath", "about": "Wars of Scottish independence", "learningResourceType": "lesson plan", "timeRequired": "PT1H", "typicalAgeRange": "10-12", "audience": { "@type": "EducationalAudience", "educationalRole": "teacher" }, "educationalAlignment": \[ { "@type": "AlignmentObject", "alignmentType": "educationalSubject", "educationalFramework": " Curriculum for Excellence", "targetName": "Social studies: people past events and societies", "targetUrl": "http://example.org/CFE/subjects/3362" }, { "@type": "AlignmentObject", "alignmentType": "educationalSubject", "educationalFramework": "The National Curriculum for England", "targetName": "History: The middle ages (12th to 15th century)", "targetUrl" : "http://example.org/ENC/subjects/3102" } \], "educationalLevel": \[ { "@type": "DefinedTerm", "name": "Level 2", "inDefinedTermSet": { "@type": "DefinedTermSet", "name": "SCQF", "url": "https://scqf.org.uk/" } }, { "@type": "DefinedTerm", "name": "KS 3", "inDefinedTermSet": { "@type": "DefinedTermSet", "name": "The National Curriculum for England", "url": "https://www.gov.uk/government/collections/national-curriculum" } } \], "url" : "http://example.org/lessonplan", "video": { "@type": "VideoObject", "description": "Video description", "duration": "PT3M12S", "name": "Video Title", "thumbnailUrl": "http://example.org/thubnail.mp4", "uploadDate": "2000-01-01", "url" : "http://example.org/movie.mp4" }, "isBasedOn": "http://www.bbc.co.uk/education/clips/z3sjtfr" }
