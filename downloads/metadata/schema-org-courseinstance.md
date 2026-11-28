---
title: "schema.org Type: CourseInstance"
source_url: https://schema.org/CourseInstance
fetched: 2026-11-28
fetched_with: curl
publisher: schema.org
license_terms: "CC BY-SA 3.0 (schema.org Terms of Service)"
---

# CourseInstance

A Schema.org Type

Usage: [ 10K - 100K Domains Based on monthly aggregations from Google's web index. ](/docs/usage_stats.html) (Google - August 2026)

[Thing](/Thing "Thing") \>

[Event](/Event "Event") \>

[CourseInstance](/CourseInstance "CourseInstance")\

**\[more...\]**

- Canonical URL: https://schema.org/CourseInstance
- [Check for open issues.](https://github.com/schemaorg/schemaorg/issues?q=is%3Aissue+is%3Aopen+CourseInstance)

An instance of a [Course](/Course) which is distinct from other instances because it is offered at a different time or location or through different media or modes of study or to a specific section of students.

| Property | Expected Type | Description |
|----|----|----|
| Properties from [CourseInstance](/CourseInstance "CourseInstance") |  |  |
| ` `[`courseMode`](/courseMode "courseMode") | [Text](/Text "Text")  or [URL](/URL "URL") | The medium or means of delivery of the course instance or the mode of study, either as a text label (e.g. "online", "onsite" or "blended"; "synchronous" or "asynchronous"; "full-time" or "part-time") or as a URL reference to a term from a controlled vocabulary (e.g. https://ceds.ed.gov/element/001311#Asynchronous). |
| ` `[`courseSchedule`](/courseSchedule "courseSchedule") | [Schedule](/Schedule "Schedule") | Represents the length and pace of a course, expressed as a [Schedule](/Schedule). |
| ` `[`courseWorkload`](/courseWorkload "courseWorkload") | [Text](/Text "Text") | The amount of work expected of students taking the course, often provided as a figure per week or per month, and may be broken down by type. For example, "2 hours of lectures, 1 hour of lab work and 3 hours of independent study per week". |
| ` `[`instructor`](/instructor "instructor") | [Person](/Person "Person") | A person assigned to instruct or provide instructional assistance for the [CourseInstance](/CourseInstance). |
| Properties from [Event](/Event "Event") |  |  |
| ` `[`about`](/about "about") | [Thing](/Thing "Thing") | The subject matter of an object. Inverse property: [subjectOf](/subjectOf "subjectOf") |
| ` `[`actor`](/actor "actor") | [PerformingGroup](/PerformingGroup "PerformingGroup")  or [Person](/Person "Person") | An actor (individual or a group), e.g. in TV, radio, movie, video games etc., or in an event. Actors can be associated with individual items or with a series, episode, clip. Supersedes [actors](/actors "actors"). |
| ` `[`aggregateRating`](/aggregateRating "aggregateRating") | [AggregateRating](/AggregateRating "AggregateRating") | The overall rating, based on a collection of reviews or ratings, of the item. |
| ` `[`attendee`](/attendee "attendee") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | A person or organization attending the event. Supersedes [attendees](/attendees "attendees"). |
| ` `[`audience`](/audience "audience") | [Audience](/Audience "Audience") | An intended audience, i.e. a group for whom something was created. Supersedes [serviceAudience](/serviceAudience "serviceAudience"). |
| ` `[`composer`](/composer "composer") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | The person or organization who wrote a composition, or who is the composer of a work performed at some event. |
| ` `[`contributor`](/contributor "contributor") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | A secondary contributor to the CreativeWork or Event. |
| ` `[`director`](/director "director") | [Person](/Person "Person") | A director of e.g. TV, radio, movie, video gaming etc. content, or of an event. Directors can be associated with individual items or with a series, episode, clip. Supersedes [directors](/directors "directors"). |
| ` `[`doorTime`](/doorTime "doorTime") | [DateTime](/DateTime "DateTime")  or [Time](/Time "Time") | The time admission will commence. |
| ` `[`duration`](/duration "duration") | [Duration](/Duration "Duration")  or [QuantitativeValue](/QuantitativeValue "QuantitativeValue") | The duration of the item (movie, audio recording, event, etc.) in [ISO 8601 duration format](http://en.wikipedia.org/wiki/ISO_8601). |
| ` `[`endDate`](/endDate "endDate") | [Date](/Date "Date")  or [DateTime](/DateTime "DateTime") | The end date and time of the item (in [ISO 8601 date format](http://en.wikipedia.org/wiki/ISO_8601)). |
| ` `[`eventAttendanceMode`](/eventAttendanceMode "eventAttendanceMode") | [EventAttendanceModeEnumeration](/EventAttendanceModeEnumeration "EventAttendanceModeEnumeration") | The eventAttendanceMode of an event indicates whether it occurs online, offline, or a mix. |
| ` `[`eventSchedule`](/eventSchedule "eventSchedule") | [Schedule](/Schedule "Schedule") | Associates an [Event](/Event) with a [Schedule](/Schedule). There are circumstances where it is preferable to share a schedule for a series of repeating events rather than data on the individual events themselves. For example, a website or application might prefer to publish a schedule for a weekly gym class rather than provide data on every event. A schedule could be processed by applications to add forthcoming events to a calendar. An [Event](/Event) that is associated with a [Schedule](/Schedule) using this property should not have [startDate](/startDate) or [endDate](/endDate) properties. These are instead defined within the associated [Schedule](/Schedule), this avoids any ambiguity for clients using the data. The property might have repeated values to specify different schedules, e.g. for different months or seasons. |
| ` `[`eventStatus`](/eventStatus "eventStatus") | [EventStatusType](/EventStatusType "EventStatusType") | An eventStatus of an event represents its status; particularly useful when an event is cancelled or rescheduled. |
| ` `[`funder`](/funder "funder") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | A person or organization that supports (sponsors) something through some kind of financial contribution. |
| ` `[`funding`](/funding "funding") | [Grant](/Grant "Grant") | A [Grant](/Grant) that directly or indirectly provide funding or sponsorship for this item. See also [ownershipFundingInfo](/ownershipFundingInfo). Inverse property: [fundedItem](/fundedItem "fundedItem") |
| ` `[`hasParticipationOffer`](/hasParticipationOffer "hasParticipationOffer") | [Offer](/Offer "Offer") | An offer to participate in the event, for example, Call for Proposals, Call for Speakers, or Call for Performers. |
| ` `[`hasSponsorshipOffer`](/hasSponsorshipOffer "hasSponsorshipOffer") | [Offer](/Offer "Offer") | An offer to sponsor the event, for example, Sponsorship Prospectus, Sponsorship Opportunities, or Sponsor Packages. |
| ` `[`inLanguage`](/inLanguage "inLanguage") | [Language](/Language "Language")  or [Text](/Text "Text") | The language of the content or performance or used in an action. Please use one of the language codes from the [IETF BCP 47 standard](http://tools.ietf.org/html/bcp47). See also [availableLanguage](/availableLanguage). Supersedes [language](/language "language"). |
| ` `[`isAccessibleForFree`](/isAccessibleForFree "isAccessibleForFree") | [Boolean](/Boolean "Boolean") | A flag to signal that the item, event, or place is accessible for free. Supersedes [free](/free "free"). |
| ` `[`keywords`](/keywords "keywords") | [DefinedTerm](/DefinedTerm "DefinedTerm")  or [Text](/Text "Text")  or [URL](/URL "URL") | Keywords or tags used to describe some item. Multiple textual entries in a keywords list are typically delimited by commas, or by repeating the property. |
| ` `[`location`](/location "location") | [Place](/Place "Place")  or [PostalAddress](/PostalAddress "PostalAddress")  or [Text](/Text "Text")  or [VirtualLocation](/VirtualLocation "VirtualLocation") | The location of, for example, where an event is happening, where an organization is located, or where an action takes place. |
| ` `[`maximumAttendeeCapacity`](/maximumAttendeeCapacity "maximumAttendeeCapacity") | [Integer](/Integer "Integer") | The total number of individuals that may attend an event or venue. |
| ` `[`maximumPhysicalAttendeeCapacity`](/maximumPhysicalAttendeeCapacity "maximumPhysicalAttendeeCapacity") | [Integer](/Integer "Integer") | The maximum physical attendee capacity of an [Event](/Event) whose [eventAttendanceMode](/eventAttendanceMode) is [OfflineEventAttendanceMode](/OfflineEventAttendanceMode) (or the offline aspects, in the case of a [MixedEventAttendanceMode](/MixedEventAttendanceMode)). |
| ` `[`maximumVirtualAttendeeCapacity`](/maximumVirtualAttendeeCapacity "maximumVirtualAttendeeCapacity") | [Integer](/Integer "Integer") | The maximum virtual attendee capacity of an [Event](/Event) whose [eventAttendanceMode](/eventAttendanceMode) is [OnlineEventAttendanceMode](/OnlineEventAttendanceMode) (or the online aspects, in the case of a [MixedEventAttendanceMode](/MixedEventAttendanceMode)). |
| ` `[`offers`](/offers "offers") | [Demand](/Demand "Demand")  or [Offer](/Offer "Offer") | An offer to provide this item—for example, an offer to sell a product, rent the DVD of a movie, perform a service, or give away tickets to an event. Use [businessFunction](/businessFunction) to indicate the kind of transaction offered, i.e. sell, lease, etc. This property can also be used to describe a [Demand](/Demand). While this property is listed as expected on a number of common types, it can be used in others. In that case, using a second type, such as Product or a subtype of Product, can clarify the nature of the offer. Inverse property: [itemOffered](/itemOffered "itemOffered") |
| ` `[`organizer`](/organizer "organizer") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | An organizer of an Event. |
| ` `[`performer`](/performer "performer") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | A performer at the event—for example, a presenter, musician, musical group or actor. Supersedes [performers](/performers "performers"). |
| ` `[`previousStartDate`](/previousStartDate "previousStartDate") | [Date](/Date "Date")  or [DateTime](/DateTime "DateTime") | Used in conjunction with eventStatus for rescheduled or cancelled events. This property contains the previously scheduled start date. For rescheduled events, the startDate property should be used for the newly scheduled start date. In the (rare) case of an event that has been postponed and rescheduled multiple times, this field may be repeated. |
| ` `[`recordedIn`](/recordedIn "recordedIn") | [CreativeWork](/CreativeWork "CreativeWork") | The CreativeWork that captured all or part of this Event. Inverse property: [recordedAt](/recordedAt "recordedAt") |
| ` `[`remainingAttendeeCapacity`](/remainingAttendeeCapacity "remainingAttendeeCapacity") | [Integer](/Integer "Integer") | The number of attendee places for an event that remain unallocated. |
| ` `[`review`](/review "review") | [Review](/Review "Review") | A review of the item. Supersedes [reviews](/reviews "reviews"). |
| ` `[`sponsor`](/sponsor "sponsor") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | A person or organization that supports a thing through a pledge, promise, or financial contribution. E.g. a sponsor of a Medical Study or a corporate sponsor of an event. |
| ` `[`startDate`](/startDate "startDate") | [Date](/Date "Date")  or [DateTime](/DateTime "DateTime") | The start date and time of the item (in [ISO 8601 date format](http://en.wikipedia.org/wiki/ISO_8601)). |
| ` `[`subEvent`](/subEvent "subEvent") | [Event](/Event "Event") | An Event that is part of this event. For example, a conference event includes many presentations, each of which is a subEvent of the conference. Supersedes [subEvents](/subEvents "subEvents"). Inverse property: [superEvent](/superEvent "superEvent") |
| ` `[`superEvent`](/superEvent "superEvent") | [Event](/Event "Event") | An event that this event is a part of. For example, a collection of individual music performances might each have a music festival as their superEvent. Inverse property: [subEvent](/subEvent "subEvent") |
| ` `[`translator`](/translator "translator") | [Organization](/Organization "Organization")  or [Person](/Person "Person") | Organization or person who adapts a creative work to different languages, regional differences and technical requirements of a target market, or that translates during some event. |
| ` `[`typicalAgeRange`](/typicalAgeRange "typicalAgeRange") | [Text](/Text "Text") | The typical expected age range, e.g. '7-9', '11-'. |
| ` `[`workFeatured`](/workFeatured "workFeatured") | [CreativeWork](/CreativeWork "CreativeWork") | A work featured in some event, e.g. exhibited in an ExhibitionEvent. Specific subproperties are available for workPerformed (e.g. a play), or a workPresented (a Movie at a ScreeningEvent). |
| ` `[`workPerformed`](/workPerformed "workPerformed") | [CreativeWork](/CreativeWork "CreativeWork") | A work performed in some event, for example a play performed in a TheaterEvent. |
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

Instances of [CourseInstance](/CourseInstance "CourseInstance") may appear as a value for the following properties

| Property | On Types | Description |
|----|----|----|
| [hasCourseInstance](/hasCourseInstance "hasCourseInstance") | [Course](/Course "Course") | An offering of the course at a specific time and place or through specific media or mode of study or to a specific section of students. |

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
