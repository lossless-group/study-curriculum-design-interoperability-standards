---
title: "Caliper Analytics Specification 1.2"
source_url: https://www.imsglobal.org/spec/caliper/v1p2
fetched: 2026-11-28
fetched_with: curl
publisher: 1EdTech Consortium
license_terms: "© 2020 1EdTech Consortium, Inc.; Use subject to 1EdTech specification license at http://www.imsglobal.org/speclicense.html; IPR policy: imsipr_policyFinal.pdf"
---

# Caliper Analytics® Specification

1EdTech Final Release\
Version 1.2

1EdTech Final Release

|  |  |
|----|----|
| Date Issued: | 27 March 2020 |
| Status: | This document is made available for adoption by the public community at large. |
| This version: | <https://www.imsglobal.org/spec/caliper/v1p2/> |
| Latest version: | <https://www.imsglobal.org/spec/caliper/latest/> |

## IPR and Distribution Notice

Recipients of this document are requested to submit, with their comments, notification of any relevant patent claims or other intellectual property rights of which they may be aware that might be infringed by any implementation of the specification set forth in this document, and to provide supporting documentation.

1EdTech takes no position regarding the validity or scope of any intellectual property or other rights that might be claimed to pertain to the implementation or use of the technology described in this document or the extent to which any license under such rights might or might not be available; neither does it represent that it has made any effort to identify any such rights. Information on 1EdTech's procedures with respect to rights in 1EdTech specifications can be found at the 1EdTech Intellectual Property Rights web page: <http://www.imsglobal.org/ipr/imsipr_policyFinal.pdf>.

The following participating organizations have made explicit license commitments to this specification:

| Org name | Date election made | Necessary claims | Type |
|----|----|----|----|
| D2L Corporation | March 28, 2020 | No | RF RAND (Required Elements) |
| i-Scream EDU | March 29, 2020 | No | RF RAND (Required Elements) |

Use of this specification to develop products or services is governed by the license with 1EdTech found on the 1EdTech website: <http://www.imsglobal.org/speclicense.html>.

Permission is granted to all parties to use excerpts from this document as needed in producing requests for proposals.

The limited permissions granted above are perpetual and will not be revoked by 1EdTech or its successors or assigns.

THIS SPECIFICATION IS BEING OFFERED WITHOUT ANY WARRANTY WHATSOEVER, AND IN PARTICULAR, ANY WARRANTY OF NONINFRINGEMENT IS EXPRESSLY DISCLAIMED. ANY USE OF THIS SPECIFICATION SHALL BE MADE ENTIRELY AT THE IMPLEMENTER'S OWN RISK, AND NEITHER THE CONSORTIUM, NOR ANY OF ITS MEMBERS OR SUBMITTERS, SHALL HAVE ANY LIABILITY WHATSOEVER TO ANY IMPLEMENTER OR THIRD PARTY FOR ANY DAMAGES OF ANY NATURE WHATSOEVER, DIRECTLY OR INDIRECTLY, ARISING FROM THE USE OF THIS SPECIFICATION.

Public contributions, comments and questions can be posted here: <http://www.imsglobal.org/forums/ims-glc-public-forums-and-resources>.

© 2020 1EdTech Consortium, Inc. All Rights Reserved.

Trademark information: <http://www.imsglobal.org/copyright.html>

## Abstract

1EdTech Caliper Analytics® is a technical specification that describes a structured set of vocabulary that assists institutions in collecting learning and usage data from digital resources and learning tools. This data can be used to present information to students, instructors, advisers, and administrators in order to drive effective decision making and promote learner success.

## Table of Contents

1.  [1. Overview](#overview)
    1.  [1.1 Design Goals and Rationale](#design-goals-and-rationale)
    2.  [1.2 Terminology](#terminology-0)
    3.  [1.3 Conformance Statements](#conformance-statements)
    4.  [1.4 Document Set](#document-set)
        1.  [1.4.1 Normative Documents](#normative-documents)
        2.  [1.4.2 Informative Documents](#informative-documents)
2.  [2. The Information Model](#the-information-model)
    1.  [2.1 Event](#event)
    2.  [2.2 Entity](#entity)
3.  [3. Profiles](#profiles-0)
    1.  [3.1 Annotation Profile](#annotation-profile)
    2.  [3.2 Assessment Profile](#assessment-profile)
    3.  [3.3 Assignable Profile](#assignable-profile)
    4.  [3.4 Feedback Profile](#feedback-profile)
    5.  [3.5 Forum Profile](#forum-profile)
    6.  [3.6 Grading Profile](#grading-profile)
    7.  [3.7 Media Profile](#media-profile)
    8.  [3.8 Reading Profile](#reading-profile)
    9.  [3.9 Resource Management Profile](#resource-management-profile)
    10. [3.10 Search Profile](#search-profile)
    11. [3.11 Session Profile](#session-profile)
    12. [3.12 Survey Profile](#survey-profile)
    13. [3.13 Tool Launch Profile](#tool-launch-profile)
    14. [3.14 Tool Use Profile](#tool-use-profile)
    15. [3.15 General Profile](#general-profile)
4.  [4. Serialization](#serialization-0)
    1.  [4.1 JSON-LD Context](#json-ld-context)
    2.  [4.2 Identifiers](#identifiers)
    3.  [4.3 Types and Type Coercion](#types-and-type-coercion)
    4.  [4.4 Anonymous Entities](#anonymous-entities)
5.  [5. The Sensor API™](#the-sensor-api)
    1.  [5.1 Behavior](#behavior)
    2.  [5.2 Envelope](#envelope-0)
    3.  [5.3 JSON-LD Payload](#json-ld-payload)
    4.  [5.4 HTTP Requests](#http-requests)
6.  [6. Endpoint](#endpoint-0)
    1.  [6.1 HTTP Responses](#http-responses)
    2.  [6.2 Configuration Information](#configuration-information)
    3.  [6.3 String Lengths and Storage](#string-lengths-and-storage)
7.  [A. Events](#events-0)
    1.  [A.1 AnnotationEvent](#annotationevent)
    2.  [A.2 AssessmentEvent](#assessmentevent)
    3.  [A.3 AssessmentItemEvent](#assessmentitemevent)
    4.  [A.4 AssignableEvent](#assignableevent)
    5.  [A.5 FeedbackEvent](#feedbackevent)
    6.  [A.6 ForumEvent](#forumevent)
    7.  [A.7 GradeEvent](#gradeevent)
    8.  [A.8 MediaEvent](#mediaevent)
    9.  [A.9 MessageEvent](#messageevent)
    10. [A.10 NavigationEvent](#navigationevent)
    11. [A.11 QuestionnaireEvent](#questionnaireevent)
    12. [A.12 QuestionnaireItemEvent](#questionnaireitemevent)
    13. [A.13 ResourceManagementEvent](#resourcemanagementevent)
    14. [A.14 SearchEvent](#searchevent)
    15. [A.15 SessionEvent](#sessionevent)
    16. [A.16 SurveyEvent](#surveyevent)
    17. [A.17 SurveyInvitationEvent](#surveyinvitationevent)
    18. [A.18 ThreadEvent](#threadevent)
    19. [A.19 ToolLaunchEvent](#toollaunchevent)
    20. [A.20 ToolUseEvent](#tooluseevent)
    21. [A.21 ViewEvent](#viewevent)
8.  [B. Entities](#entities-0)
    1.  [B.1 Agent](#agent)
    2.  [B.2 AggregateMeasure](#aggregatemeasure)
    3.  [B.3 AggregateMeasureCollection](#aggregatemeasurecollection)
    4.  [B.4 Annotation](#annotation)
    5.  [B.5 Assessment](#assessment)
    6.  [B.6 AssessmentItem](#assessmentitem)
    7.  [B.7 AssignableDigitalResource](#assignabledigitalresource)
    8.  [B.8 Attempt](#attempt)
    9.  [B.9 AudioObject](#audioobject)
    10. [B.10 BookmarkAnnotation](#bookmarkannotation)
    11. [B.11 Chapter](#chapter)
    12. [B.12 Collection](#collection)
    13. [B.13 Comment](#comment)
    14. [B.14 CourseOffering](#courseoffering)
    15. [B.15 CourseSection](#coursesection)
    16. [B.16 DateTimeQuestion](#datetimequestion)
    17. [B.17 DateTimeResponse](#datetimeresponse)
    18. [B.18 DigitalResource](#digitalresource)
    19. [B.19 DigitalResourceCollection](#digitalresourcecollection)
    20. [B.20 Document](#document)
    21. [B.21 FillinBlankResponse](#fillinblankresponse)
    22. [B.22 Forum](#forum)
    23. [B.23 Frame](#frame)
    24. [B.24 Group](#group)
    25. [B.25 HighlightAnnotation](#highlightannotation)
    26. [B.26 ImageObject](#imageobject)
    27. [B.27 LearningObjective](#learningobjective)
    28. [B.28 LikertScale](#likertscale)
    29. [B.29 Link](#link)
    30. [B.30 LtiLink](#ltilink)
    31. [B.31 LtiSession](#ltisession)
    32. [B.32 MediaLocation](#medialocation)
    33. [B.33 MediaObject](#mediaobject)
    34. [B.34 Membership](#membership)
    35. [B.35 Message](#message)
    36. [B.36 MultipleChoiceResponse](#multiplechoiceresponse)
    37. [B.37 MultipleResponseResponse](#multipleresponseresponse)
    38. [B.38 MultiselectQuestion](#multiselectquestion)
    39. [B.39 MultiselectResponse](#multiselectresponse)
    40. [B.40 MultiselectScale](#multiselectscale)
    41. [B.41 NumericScale](#numericscale)
    42. [B.42 OpenEndedQuestion](#openendedquestion)
    43. [B.43 OpenEndedResponse](#openendedresponse)
    44. [B.44 Organization](#organization)
    45. [B.45 Page](#page)
    46. [B.46 Person](#person)
    47. [B.47 Query](#query)
    48. [B.48 Question](#question)
    49. [B.49 Questionnaire](#questionnaire)
    50. [B.50 QuestionnaireItem](#questionnaireitem)
    51. [B.51 Rating](#rating)
    52. [B.52 RatingScaleQuestion](#ratingscalequestion)
    53. [B.53 RatingScaleResponse](#ratingscaleresponse)
    54. [B.54 Response](#response)
    55. [B.55 Result](#result)
    56. [B.56 Scale](#scale)
    57. [B.57 Score](#score)
    58. [B.58 SearchResponse](#searchresponse)
    59. [B.59 SelectTextResponse](#selecttextresponse)
    60. [B.60 Session](#session)
    61. [B.61 SharedAnnotation](#sharedannotation)
    62. [B.62 SoftwareApplication](#softwareapplication)
    63. [B.63 Survey](#survey)
    64. [B.64 SurveyInvitation](#surveyinvitation)
    65. [B.65 TagAnnotation](#tagannotation)
    66. [B.66 Thread](#thread)
    67. [B.67 TrueFalseResponse](#truefalseresponse)
    68. [B.68 VideoObject](#videoobject)
    69. [B.69 WebPage](#webpage)
9.  [C. Entities with no id properties](#entities-with-no-id-properties)
    1.  [C.1 TextPositionSelector](#textpositionselector)
    2.  [C.2 System Identifier](#system-identifier)
10. [D. Actions](#actions-0)
    1.  [D.1 Abandoned](#abandoned)
    2.  [D.2 Accepted](#accepted)
    3.  [D.3 Activated](#activated)
    4.  [D.4 Added](#added)
    5.  [D.5 Archived](#archived)
    6.  [D.6 Attached](#attached)
    7.  [D.7 Bookmarked](#bookmarked)
    8.  [D.8 ChangedResolution](#changedresolution)
    9.  [D.9 ChangedSize](#changedsize)
    10. [D.10 ChangedSpeed](#changedspeed)
    11. [D.11 ChangedVolume](#changedvolume)
    12. [D.12 Classified](#classified)
    13. [D.13 ClosedPopout](#closedpopout)
    14. [D.14 Commented](#commented)
    15. [D.15 Completed](#completed)
    16. [D.16 Copied](#copied)
    17. [D.17 Created](#created)
    18. [D.18 Deactivated](#deactivated)
    19. [D.19 Declined](#declined)
    20. [D.20 Deleted](#deleted)
    21. [D.21 Described](#described)
    22. [D.22 DisabledClosedCaptioning](#disabledclosedcaptioning)
    23. [D.23 Disliked](#disliked)
    24. [D.24 Downloaded](#downloaded)
    25. [D.25 EnabledClosedCaptioning](#enabledclosedcaptioning)
    26. [D.26 Ended](#ended)
    27. [D.27 EnteredFullScreen](#enteredfullscreen)
    28. [D.28 ExitedFullScreen](#exitedfullscreen)
    29. [D.29 ForwardedTo](#forwardedto)
    30. [D.30 Graded](#graded)
    31. [D.31 Hid](#hid)
    32. [D.32 Highlighted](#highlighted)
    33. [D.33 Identified](#identified)
    34. [D.34 JumpedTo](#jumpedto)
    35. [D.35 Launched](#launched)
    36. [D.36 Liked](#liked)
    37. [D.37 Linked](#linked)
    38. [D.38 LoggedIn](#loggedin)
    39. [D.39 LoggedOut](#loggedout)
    40. [D.40 MarkedAsRead](#markedasread)
    41. [D.41 MarkedAsUnread](#markedasunread)
    42. [D.42 Modified](#modified)
    43. [D.43 Muted](#muted)
    44. [D.44 NavigatedTo](#navigatedto)
    45. [D.45 OpenedPopout](#openedpopout)
    46. [D.46 OptedIn](#optedin)
    47. [D.47 OptedOut](#optedout)
    48. [D.48 Paused](#paused)
    49. [D.49 Posted](#posted)
    50. [D.50 Printed](#printed)
    51. [D.51 Published](#published)
    52. [D.52 Questioned](#questioned)
    53. [D.53 Ranked](#ranked)
    54. [D.54 Recommended](#recommended)
    55. [D.55 Removed](#removed)
    56. [D.56 Reset](#reset)
    57. [D.57 Restarted](#restarted)
    58. [D.58 Restored](#restored)
    59. [D.59 Resumed](#resumed)
    60. [D.60 Retrieved](#retrieved)
    61. [D.61 Returned](#returned)
    62. [D.62 Reviewed](#reviewed)
    63. [D.63 Rewound](#rewound)
    64. [D.64 Saved](#saved)
    65. [D.65 Searched](#searched)
    66. [D.66 Sent](#sent)
    67. [D.67 Shared](#shared)
    68. [D.68 Showed](#showed)
    69. [D.69 Skipped](#skipped)
    70. [D.70 Started](#started)
    71. [D.71 Submitted](#submitted)
    72. [D.72 Subscribed](#subscribed)
    73. [D.73 Tagged](#tagged)
    74. [D.74 TimedOut](#timedout)
    75. [D.75 Unmuted](#unmuted)
    76. [D.76 Unpublished](#unpublished)
    77. [D.77 Unsubscribed](#unsubscribed)
    78. [D.78 Uploaded](#uploaded)
    79. [D.79 Used](#used)
    80. [D.80 Viewed](#viewed)
11. [E. Profile Terms](#profile-terms-0)
    1.  [E.1 GeneralProfile](#generalprofile)
    2.  [E.2 AnnotationProfile](#annotationprofile)
    3.  [E.3 AssessmentProfile](#assessmentprofile)
    4.  [E.4 AssignableProfile](#assignableprofile)
    5.  [E.5 FeedbackProfile](#feedbackprofile)
    6.  [E.6 ForumProfile](#forumprofile)
    7.  [E.7 GradingProfile](#gradingprofile)
    8.  [E.8 MediaProfile](#mediaprofile)
    9.  [E.9 ReadingProfile](#readingprofile)
    10. [E.10 ResourceManagementProfile](#resourcemanagementprofile)
    11. [E.11 SearchProfile](#searchprofile)
    12. [E.12 SessionProfile](#sessionprofile)
    13. [E.13 ToolLaunchProfile](#toollaunchprofile)
    14. [E.14 ToolUseProfile](#tooluseprofile)
12. [F. LIS Roles](#lis-roles-0)
    1.  [F.1 Administrator](#administrator)
    2.  [F.2 ContentDeveloper](#contentdeveloper)
    3.  [F.3 Instructor](#instructor)
    4.  [F.4 Learner](#learner)
    5.  [F.5 Manager](#manager)
    6.  [F.6 Member](#member)
    7.  [F.7 Mentor](#mentor)
    8.  [F.8 Officer](#officer)
13. [G. LIS Statuses](#lis-statuses-0)
    1.  [G.1 Active](#active)
    2.  [G.2 Inactive](#inactive)
14. [H. LTI Message Types](#lti-message-types)
    1.  [H.1 LtiDeepLinkingRequest](#ltideeplinkingrequest)
    2.  [H.2 LtiResourceLinkRequest](#ltiresourcelinkrequest)
15. [I. System Identifier Types](#system-identifier-types)
    1.  [I.1 AccountUserName](#accountusername)
    2.  [I.2 EmailAddress](#emailaddress)
    3.  [I.3 LisSourcedId](#lissourcedid)
    4.  [I.4 LtiContextId](#lticontextid)
    5.  [I.5 LtiDeploymentId](#ltideploymentid)
    6.  [I.6 LtiPlatformId](#ltiplatformid)
    7.  [I.7 LtiToolId](#ltitoolid)
    8.  [I.8 LtiUserId](#ltiuserid)
    9.  [I.9 OneRosterSourcedId](#onerostersourcedid)
    10. [I.10 Other](#other)
    11. [I.11 SisSourcedId](#sissourcedid)
    12. [I.12 SystemId](#systemid)
16. [J. Use Metrics](#use-metrics)
    1.  [J.1 AssessmentsPassed](#assessmentspassed)
    2.  [J.2 AssessmentsSubmitted](#assessmentssubmitted)
    3.  [J.3 MinutesOnTask](#minutesontask)
    4.  [J.4 SkillsMastered](#skillsmastered)
    5.  [J.5 StandardsMastered](#standardsmastered)
    6.  [J.6 UnitsCompleted](#unitscompleted)
    7.  [J.7 UnitsPassed](#unitspassed)
    8.  [J.8 WordsRead](#wordsread)
17. [K. Revision History](#revision-history)
    1.  [K.1 Version History](#version-history)
18. [L. References](#references)
    1.  [L.1 Normative references](#normative-references)
    2.  [L.2 Informative references](#informative-references)
19. [M. List of Contributors](#contributors)

## 1. Overview

### 1.1 Design Goals and Rationale

*This section is non-normative.*

Delivering teaching and learning at scale is encouraging adoption of “big data” practices. Cloud computing and machine learning are changing both the learning technology landscape and the business of education. The definition of what constitutes learning is also evolving beyond the formal classroom experience to include informal, social and experiential modes of acquiring knowledge and skills. Opportunities exist to leverage new tools, tap new data sources, ask new questions and pursue new insights.

Consider the enterprising instructor seeking to augment if not transform the classroom environment for her students. She utilizes a video platform to create and post video assignments. Class discussions and Q&A sessions are conducted online using another service. She administers her course using a learning management system. Three services, three vendors, three potential sources of learning data.

Analyzing the viewing behavior of her students in relation to the questions they pose about her course content is vital to understanding student comprehension and performance. Yet exploring such relationships is all too often a challenging exercise. Likely there are significant barriers to overcome. Is the data required for analysis actually collected? If it exists, who owns it? If ownership is not an issue what about privacy concerns? If privacy protocols are in place is the data easy to retrieve? If retrievable how difficult is it to combine with data sourced from other platforms?

The Caliper Analytics® specification seeks to address a number of the issues outlined above by providing a structured approach to describing, collecting and exchanging learning activity data. Establishing a common vocabulary for describing learning interactions is a central objective. Promoting data interoperability, data sharing and data-informed decision making are also important goals.

Caliper also defines an application programming interface (the Sensor API™) for marshalling and transmitting event data from instrumented applications to target endpoints for storage, analysis and use. Industry-wide adoption of Caliper offers the tantalizing prospect of a more unified learning data environment in which to build new and innovative services designed to measure, infer, predict, report and visualize.

### 1.2 Terminology

**Actor**: An `actor` is an [Agent](#agent) capable of initiating or performing an `action` on a thing or as part of a process. A Caliper [Event](#event) includes an `actor` attribute for representing the [Agent](#agent).

**Anonymous, Anonymization**: Applying a process to transform the properties of an [Entity](#Entity) to obscure its identity such that the process cannot be reversed nor can the [Entity](#Entity) be afterwards distinguished from other such-treated entities.

**Blank Node Identifier**: a string that begins with "\_:" that is used to identify an [Entity](#entity) for which an [IRI](#iriDef) is not provided. An [Entity](#entity) provisioned with a blank node identifier is neither dereferenceable nor has meaning outside the scope of the [JSON-LD](#jsonldDef) document within which it resides.

**Action**: something performed or done to accomplish a purpose. Caliper [Event](#event) subtypes define a controlled vocabulary of one or more [actions](#actions) relevant to the activity domain. A Caliper [Event](#event) includes an `action` attribute for expressing the associated `action`.

**Context**: a special [JSON-LD](#jsonldDef) keyword that maps the terms employed in a JSON document to [IRIs](#iriDef) that link to one or more published vocabularies. Inclusion of a [JSON-LD](#jsonldDef) context provides an economical way of communicating document semantics to services interested in consuming Caliper event data.

**Depersonalize, Depersonalized**: applying a process to transform the properties of an [Entity](#entity) in order to obscure its identity such that the process might be reversed thus preserving the ability to afterwards distinguish from other such-treated entities.

**Describe**: a Caliper message containing an [Entity](#entity) that is not directly associated with an [Event](#event). Entities can be sent asynchronously using *Describe* messages in order to reduce verbosity (e.g. sending a [Person](#person) entity as a *Describe* avoids having to repeat the [Person](#person) object in each [Event](#event) that includes it).

**Endpoint**: a receiver or consumer of Caliper data that is bound to a specific network protocol.

**Entity**: an object or a thing that participates in learning-related activity. Caliper [Entity](#entity) types provide coarsed-grained representations of applications, people, groups and resources that constitute the "stuff" of a Caliper [Event](#event). Each [Entity](#entity) corresponds to a node in a directed graph.

**Envelope**: a data structure that serves as a transport container of Caliper [Event](#event) and [Entity](#entity) data. The envelope also includes metadata about the emitting [Sensor](#the-sensor-api) and the data payload.

**Event**: describes a relationship established between an [Agent](#agent) (the `actor`) and an [Entity](#entity) (the `object`) formed as a result of a purposeful `action` undertaken by the `actor` in connection to the `object` at a particular moment in time.

**JSON-LD**: a specification providing a JSON-based data serialization and messaging format, processing algorithms and API for working with [Linked Data](#linkedDataDef). The messages described in this specification are intended to be used in programming environments that support \[[JSON-LD](#bib-json-ld "JSON-LD 1.0")\]

**IRI**: The Internationalized Resource Identifier (IRI) extends the Uniform Resource Identifier ([URI](#uriDef)) scheme by using characters drawn from the Universal character set rather than US-ASCII per \[[RFC3987](#bib-rfc3987 "Internationalized Resource Identifiers (IRIs)")\]. [Linked Data](#linkedDataDef) rely on IRIs to refer to most nodes and properties.

**ISO 8601**: Caliper data and time values are formatted per ISO 8601 with the addition of millisecond precision. The format is yyyy-MM-ddTHH:mm:ss.SSSZ where 'T' separates the date from the time while 'Z' indicates that the time is set to UTC.

**Linked Data**: A set of design principles first articulated by Tim Berners-Lee for discovering, connecting, and sharing structured data over the Web. The principles can be summarized as follows: use [IRIs](#iriDef) /[URIs](#uriDef) as names for things; use HTTP [IRIs](#iriDef) /[URIs](#uriDef) so that information about things (e.g., people, objects, concepts) can be retrieved using a standard format; link out to other relevant things by way of their [IRIs](#iriDef)/[URIs](#uriDef) in order to promote discovery of new relationships between things.

**LIS**: Learning Information Services® (LIS®) \[[LIS-20](#bib-lis-20 "1EdTech Learning Information Services v2.0")\] is an 1EdTech standard that defines how systems manage the exchange of information that describes people, groups, memberships, courses and outcomes.

**LTI**: Learning Tools Interoperability® (LTI®) \[[LTI-13](#bib-lti-13 "1EdTech Learning Tools Interoperability® Core Specification v1.3")\] is an 1EdTech standard for integration of rich learning applications within educational environments.

**Profile**: models a learning activity or a supporting activity that helps facilitate learning. Each profile provides a domain-specific set of terms and concepts that application designers and developers can draw upon to describe common user interactions in a consistent manner using a shared vocabulary.

**Object**: an [Entity](#entity) that an [Agent](#agent) interacts with that becomes the focus, target or object of an interaction. A Caliper [Event](#event) includes an `object` attribute for representing the resource.

**Profile**: a segment of the information model that describes a learning activity or a supporting activity that helps facilitate learning. A Caliper profile comprises related Caliper events, entities and actions that together describe the activity. A Caliper profile also serves as a unit of certification.

**Sensor**: Software assets deployed within a learning application that implement the [Sensor API™](#the-sensor-api) for marshalling and transmitting Caliper data to a target endpoint.

**Sensor API™**: The standard set of methods and supported parameters that a [Sensor](#the-sensor-api) implements according to this specification in order to transmit Caliper data in an interoperable way.

**Term**: a word or short expression that expands to an [IRI](#iriDef) when mapped to a JSON-LD [context](#contextDef) document. Terms are employed by Caliper as `type` property string values in order to distinguish between various JSON representations of entities and events defined by the Caliper information model.

**Type Coercion**: the process of coercing values to a particular data type.

**URI**: the Uniform Resource Identifier ([URI](#uriDef)) utilizes the US-ASCII character set to identify a resource. Per \[[RFC2396](#bib-rfc2396 "Uniform Resource Identifiers (URI): Generic Syntax")\] a [URI](#uriDef) "can be further classified as a locator, a name or both." Both the Uniform Resource Locator ([URL](#urlDef)) and the Uniform Resource Name ([URN](#urnDef)) are considered subspaces of the more general [URI](#uriDef) space.

**URL**: A Uniform Resource Locator ([URL](#urlDef)) is a type of [URI](#uriDef) that provides a reference to resource that specifies both its location and a means of retrieving a representation of it. An HTTP [URI](#uriDef) is a [URL](#urlDef) and using HTTP [IRIs](#iriDef) /[URIs](#uriDef) to identify things is fundamental to [Linked Data](#linkedDataDef).

**URN**: A Uniform Resource Name ([URN](#urnDef)) is a type of [URI](#uriDef) that provides a persistent identifier for a resource that is bound to a defined namespace. Unlike a [URL](#urlDef) a [URN](#urnDef) is location-independent and provides no means of accessing a representation of the named resource.

**UUID**: a 128-bit identifier that does not require a registration authority to assure uniqueness. However, absolute uniqueness is not guaranteed although the collision probability is considered extremely low. Caliper recommends use of randomly or pseudo-randomly generated version 4 UUIDs. Each Caliper [Event](#event) *MUST* be assigned a UUID that is expressed as a [URN](#urnDef) using the form "urn:uuid:\<UUID\>" as described in \[[RFC4122](#bib-rfc4122 "A Universally Unique IDentifier (UUID) URN Namespace")\].

### 1.3 Conformance Statements

As well as sections marked as non-normative, all authoring guidelines, diagrams, examples, and notes in this specification are non-normative. Everything else in this specification is normative.

The key words "*MAY*", "*MUST*", "*MUST NOT*", "*OPTIONAL*", "*RECOMMENDED*", "*REQUIRED*", "*SHALL*", "*SHALL NOT*", "*SHOULD*", and "*SHOULD NOT*" in this document are to be interpreted as described in \[[RFC2119](#bib-rfc2119 "Key words for use in RFCs to Indicate Requirement Levels")\].

An implementation of this specification that fails to implement a MUST/REQUIRED/SHALL requirement or fails to abide by a MUST NOT/SHALL NOT prohibition is considered nonconformant. SHOULD/SHOULD NOT/RECOMMENDED statements constitute a best practice. Ignoring a best practice does not violate conformance but a decision to disregard such guidance should be carefully considered. MAY/OPTIONAL statements indicate that implementers are entirely free to choose whether or not to implement the option.

The [Conformance and Certification Guide](#document-set) for this specification may introduce greater normative constraints than those defined here for specific service or implementation categories.

### 1.4 Document Set

#### 1.4.1 Normative Documents

JSON-LD Context  
The JSON-LD Context document for this specification defines all relevant term-IRI mappings \[[CALIPER-12-CONTEXT](#bib-caliper-12-context "Caliper Analytics® JSON-LD Context 1.2")\].

Errata  
The errata \[[CALIPER-12-ERRATA](#bib-caliper-12-errata "Caliper Analytics® Specification 1.2 Errata")\] details any errata registered for this version of this specification since its publication.

Conformance and Certification guide  
The conformance and certification guide that accompanies the Caliper 1.2 specification defines the conformance requirements for Caliper Sensors \[[CALIPER-12-CERT](#bib-caliper-12-cert "Caliper Analytics® Sensor Certification Guide 1.2")\].

#### 1.4.2 Informative Documents

*This section is non-normative.*

Caliper 1.2 Implementation Guide  
The implementation guide that accompanies the Caliper 1.2 specification provides advice and guidance for implementors \[[CALIPER-12-IMPL](#bib-caliper-12-impl "Caliper Analytics® Sensor Implementation Guide 1.2")\].

## 2. The Information Model

The Caliper information model defines a set of concepts, rules, and relationships for describing learning activities. Each activity domain modeled is described in a Caliper [Profile](#profileDef). Each profile is composed of one or more [Event](#Event) types. Each [Event](#Event) defines a controlled vocabulary of [actions](#actions) undertaken by learners, instructors, and others, that are scoped to the event. Various [Entity](#Entity) types representing people, groups, and resources are provided in order to better describe both the relationships established between participating entities and the contextual elements relevant to the interaction.

### 2.1 Event

![Caliper Event](/sites/default/files/specs/images/caliper/1p2/caliper-event_model_no_title-v1p2.png)

For a complete list of Events, see [Appendix A](#events)

A Caliper [Event](#Event) is a generic type that describes the relationship established between an `actor` and an `object`, formed as a result of a purposeful [action](#actions) undertaken by the `actor` at a particular moment in time and within a given learning context. The [Event](#Event) properties `actor`, `action` and `object` form a compact data structure that resembles an [RDF Triple](https://www.w3.org/TR/rdf-concepts/#section-triples) linking a subject to an object via a predicate. A learner starting an assessment, annotating a reading, pausing a video, or posting a message to a forum, are examples of learning activities that Caliper models as events.

Caliper defines a number of [Event](#Event) subtypes, each scoped to a particular activity domain and distinguishable by a `type` attribute. The `type` value is a string that *MUST* match the [Term](#termDef) specified for the [Event](#Event) by the Caliper information model (e.g. "MessageEvent"). Each [Event](#Event) instance is assigned a 128-bit long universally unique identifier (UUID) formatted as a [URN](#urnDef) per \[[RFC4122](#bib-rfc4122 "A Universally Unique IDentifier (UUID) URN Namespace")\], which describes a [URN](#urnDef) namespace for [UUIDs](#uuidDef).

The information model also seeks to describe the learning environment or context in which a learning activity is situated. Group affiliation, membership roles and status, recent navigation history, supporting technology and session information can all be optionally represented. An [Entity](#Entity) generated as a result of the interaction between an `action` and an `object` can also be described; annotating a piece of digital content and producing an [Annotation](#Annotation) is one such example. An `extensions` property is also provided so that implementers can add custom attributes not described by the model.

IRI  
<https://purl.imsglobal.org/caliper/Event>

Term  
Event

Subtypes  
[AnnotationEvent](#AnnotationEvent), [AssignableEvent](#AssignableEvent), [AssessmentEvent](#assessmentevent), [AssessmentItemEvent](#assessmentitemevent), [FeedbackEvent](#FeedbackEvent), [ForumEvent](#forumevent), [GradeEvent](#GradeEvent), [MediaEvent](#mediaevent), [MessageEvent](#messageevent), [NavigationEvent](#navigationevent), [QuestionnaireEvent](#QuestionnaireEvent), [QuestionnaireItemEvent](#QuestionnaireItemEvent), [ResourceManagementEvent](#ResourceManagementEvent), [SearchEvent](#SearchEvent), [SessionEvent](#SessionEvent), [SurveyEvent](#SurveyEvent), [SurveyInvitationEvent](#SurveyInvitationEvent), [ThreadEvent](#ThreadEvent), [ToolLaunchEvent](#ToolLaunchEvent), [ToolUseEvent](#ToolUseEvent), [ViewEvent](#viewevent)

Properties  
The base set of [Event](#Event) properties or attributes is listed below. Considered as a data structure an [Event](#Event) constitutes an unordered set of key:value pairs that is semi-structured by design. Optional attributes can be ignored when describing an [Event](#Event). An [Entity](#Entity) participating in an [Event](#Event) can be represented as an object or as a string that corresponds to the [IRI](#iriDef) defined for the [Entity](#Entity). Each property *MUST* be referenced only once. The `id`, `type`, `action`, `action`, `object` and `eventTime` properties are required; all other properties are optional. Custom attributes not described by the model *MAY* be included but *MUST* be added to the `extensions` property as a map of key:value pairs. Properties with a value of *null* or empty *SHOULD* be excluded prior to serialization.

Although each [Event's](#Event) `profile` property is considered optional (in order to ensure backwards compatibility) [Sensors](#the-sensor-api) *SHOULD* specify for each [Event](#Event) created the relevant `profile` string value in order to inform consumers which profile governs the construction and interpretation of the [Event](#Event). The profile terms are listed in the [Profile Terms](#profile-terms) section.

| Property | Type | Description | Disposition |
|----|----|----|----|
| id | [UUID](#uuidDef) | The emitting application *MUST* provision the [Event](#event) with a [UUID](#uuidDef). A version 4 [UUID](#uuidDef) *SHOULD* be generated. The UUID *MUST* be expressed as a [URN](#urnDef) using the form "urn:uuid:\<UUID\>" per \[[RFC4122](#bib-rfc4122 "A Universally Unique IDentifier (UUID) URN Namespace")\]. | Required |
| type | [Term](#termDef) | A string value corresponding to the [Term](#termDef) defined for the [Event](#Event) in the external 1EdTech Caliper JSON-LD [context](http://purl.imsglobal.org/ctx/caliper/v1p2) document. For a generic [Event](#Event) set the `type` to the string value *Event*. If a subtype of [Entity](#Entity) is created, set the `type` to the [Term](#termDef) corresponding to the subtype utilized, e.g., *NavigationEvent*. | Required |
| profile | [Profile Term](#profile-terms) | A string value corresponding to the [Profile Term](#profile-terms) value defined for the [Profile](#profileDef) that governs the rules of interpretation for this [Event](#Event). The range of [Profile](#profileDef) values is limited to the set of profiles described in this specification and any profile extension specifications extending this specification. Only one [Profile Term](#profile-terms) value may be specified per [Event](#Event). For a generic [Event](#Event) set the `profile` property value to the string term *GeneralProfile*. | Optional |
| actor | [Agent](#Agent) \| [IRI](#iriDef) | The [Agent](#Agent) who initiated the [Event](#Event), typically though not always a [Person](#Person). The `action` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the actor or subject to the object. The `action` range is limited to the set of [actions](#actions) described in this specification or associated profiles and may be further constrained by the chosen [Event](#Event) type. Only one `action` [Term](#termDef) may be specified per [Event](#Event). | Required |
| object | [Entity](#Entity) \| [IRI](#iriDef) | The [Entity](#Entity) that comprises the object of the interaction. The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |
| eventTime | DateTime | An ISO 8601 date and time value expressed with millisecond precision that indicates when the [Event](#Event) occurred. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Required |
| edApp | [SoftwareApplication](#softwareapplication) \| [IRI](#iriDef) | A [SoftwareApplication](#softwareapplication) that constitutes the application context. The `edApp` value *MUST* be expressed either as an object or as a string corresponding to the edApp's [IRI](#iriDef). | Optional |
| generated | [Entity](#Entity) \| [IRI](#iriDef) | An [Entity](#Entity) created or generated as a result of the interaction. The `generated` value *MUST* be expressed either as an object or as a string corresponding to the generated entity's [IRI](#iriDef). | Optional |
| target | [Entity](#Entity) \| [IRI](#iriDef) | An [Entity](#Entity) that represents a particular segment or location within the `object`. The `target` value *MUST* be expressed either as an object or as a string corresponding to the target entity's [IRI](#iriDef). | Optional |
| referrer | [Entity](#Entity) \| [IRI](#iriDef) | An [Entity](#Entity) that represents the referring context. A [SoftwareApplication](#softwareapplication) or [DigitalResource](#digitalresource) will typically constitute the referring context. The `referrer` value *MUST* be expressed either as an object or as a string corresponding to the referrer's [IRI](#iriDef). | Optional |
| group | [Organization](#Organization) \| [IRI](#iriDef) | An [Organization](#Organization) that represents the group context. The `group` value *MUST* be expressed either as an object or as a string corresponding to the group's [IRI](#iriDef). | Optional |
| membership | [Membership](#Membership) \| [IRI](#iriDef) | The relationship between the `action` and the `group` in terms of roles assigned and current status. The `membership` value *MUST* be expressed either as an object or as a string corresponding to the membership entity's [IRI](#iriDef). | Optional |
| session | [Session](#Session) \| [IRI](#iriDef) | The current user [Session](#Session). The `session` value *MUST* be expressed either as an object or as a string corresponding to the session's [IRI](#iriDef). | Optional |
| federatedSession | [LtiSession](#LtiSession) \| [IRI](#iriDef) | If the [Event](#Event) occurs within the context of an [LTI](#ltiDef) platform launch, the tool's [LtiSession](#LtiSession) *MAY* be referenced. The `federatedSession` value *MUST* be expressed either as an object or as a string corresponding to the federated session's [IRI](#iriDef). | Optional |
| extensions | Object | A map of additional attributes not defined by the model *MAY* be specified for a more concise representation of the [Event](#Event). | Optional |

### 2.2 Entity

![Caliper Entity](/sites/default/files/specs/images/caliper/1p2/caliper-entities-v2.png) For a complete list of Events, see [Appendix B](#entities)

A Caliper [Entity](#Entity) is a generic type that represents objects that participate in learning-related activities. A variety of [Entity](#Entity) subtypes have been defined in order to better describe people, groups, organizations, digital content, courses, software applications, and other objects that constitute the "stuff" of a Caliper [Event](#Event). Each [Entity](#Entity) is provisioned with a modest set of properties or attributes that support description and discovery.

Caliper permits [Entity](#Entity) values to be expressed either as an object or as a string corresponding to the resource's [IRI](#iriDef). If the [Entity](#Entity) is expressed as an object, both the `id` and `type` properties *MUST* be specified. The `type` value is a string that *MUST* match the term specified for the [Entity](#Entity) by the Caliper information model (e.g. "Person"). The `id` value is a string that *MUST* be expressed as an [IRI](#iriDef). The [IRI](#iriDef) *MUST* be valid and unique. The [IRI](#iriDef) *SHOULD* also be dereferenceable, i.e., capable of returning a representation of the resource assuming authorization to access the resource is granted. A [URI](#uriDef) employing the [URN](#urnDef) scheme *MAY* be provided although care should be taken when employing a location-independent identifier since it precludes the possibility of utilizing it to retrieve machine-readable data over HTTP.

Other [Entity](#Entity) properties are descriptive in nature, or link the [Entity](#Entity) to other related entities. Certain [Entity](#Entity) subtypes like [Annotation](#Annotation), [DigitalResource](#digitalresource), [Message](#Message) or [Organization](#Organization) are provisioned with additional properties that allow for a more complete representation of the object. An `extensions` property is also defined so that implementers can add custom attributes not described by the model. Optional properties can be ignored when describing an [Entity](#Entity).

IRI  
<https://purl.imsglobal.org/caliper/Entity>

Term  
Entity

Subtypes  
[Agent](#Agent), [AggregateMeasure](#AggregateMeasure), [AggregateMeasureCollection](#AggregateMeasureCollection), [Annotation](#Annotation), [Assessment](#Assessment), [AssessmentItem](#assessmentitem), [AssignableDigitalResource](#assignabledigitalresource), [Attempt](#Attempt), [AudioObject](#audioobject), [BookmarkAnnotation](#BookmarkAnnotation), [Chapter](#Chapter), [Collection](#Collection), [Comment](#Comment), [CourseOffering](#CourseOffering), [CourseSection](#CourseSection), [DateTimeQuestion](#DateTimeQuestion), [DateTimeResponse](#DateTimeResponse), [DigitalResource](#digitalresource), [DigitalResourceCollection](#DigitalResourceCollection), [Document](#Document), [FillinBlankResponse](#FillinBlankResponse), [Forum](#Forum), [Frame](#Frame), [Group](#Group), [HighlightAnnotation](#HighlightAnnotation), [ImageObject](#ImageObject), [LearningObjective](#LearningObjective), [LikertScale](#LikertScale), [Link](#Link), [LtiLink](#LtiLink), [LtiSession](#LtiSession), [MediaLocation](#medialocation), [MediaObject](#mediaobject), [Membership](#Membership), [Message](#Message), [MultipleChoiceResponse](#MultipleChoiceResponse), [MultipleResponseResponse](#MultipleResponseResponse), [MultiselectQuestion](#MultiselectQuestion), [MultiSelectResponse](#MultiselectResponse), [MultiselectScale](#MultiselectScale), [NumericScale](#NumericScale), [OpenEndedQuestion](#OpenEndedQuestion), [OpenEndedResponse](#OpenEndedResponse), [Organization](#Organization), [Page](#Page), [Person](#Person), [Query](#Query), [Question](#Question), [Questionnaire](#Questionnaire), [QuestionnaireItem](#QuestionnaireItem), [Rating](#Rating), [RatingScaleQuestion](#RatingScaleQuestion), [RatingScaleResponse](#RatingScaleResponse), [Response](#Response), [Result](#Result), [Scale](#Scale), [Score](#Score), [SearchResponse](#SearchResponse), [SelectTextResponse](#SelectTextResponse), [Session](#Session), [SharedAnnotation](#SharedAnnotation), [SoftwareApplication](#softwareapplication) [Survey](#Survey), [SurveyInvitation](#SurveyInvitation), [TagAnnotation](#TagAnnotation), [Thread](#Thread), [TrueFalseResponse](#TrueFalseResponse), [VideoObject](#videoobject), [WebPage](#WebPage)

Properties  
Like an [Event](#Event), an [Entity](#Entity) is considered semi-structured data consisting of an unordered set of key:value pairs. The base set of [Entity](#Entity) properties is listed below. Each property *MUST* be referenced only once. When representing an [Entity](#Entity) as an object the `id` and `type` properties are required; all other properties are optional and need not be referenced when describing an [Entity](#Entity). Custom attributes not described by the model *MAY* be included but *MUST* be added to the `extensions` property as a map of key:value pairs. Properties with a value of \*null\* or empty *SHOULD* be excluded prior to serialization.

| Property | Type | Description | Disposition |
|----|----|----|----|
| id | [IRI](#iriDef) | A valid [IRI](#iriDef) *MUST* be specified. The [IRI](#iriDef) *MUST* be unique and persistent. The [IRI](#iriDef) *SHOULD* also be dereferenceable, i.e., capable of returning a representation of the resource. A [URI](#uriDef) employing the [URN](#urnDef) scheme *MAY* be provided in cases where a [Linked Data](#linkedDataDef) friendly HTTP URI is either unavailable or inappropriate. | Required |
| type | [Term](#termDef) | A string value corresponding to the [Term](#termDef) defined for the [Entity](#Entity) in the external 1EdTech Caliper JSON-LD [context](http://purl.imsglobal.org/ctx/caliper/v1p2) document. For a generic [Entity](#Entity) set the `type` value to the term *Entity*. If a subtype of [Entity](#Entity) is created, set the type to the [Term](#termDef) corresponding to the subtype utilized, e.g., [Person](#Person). | Required |
| name | string | A string value comprising a word or phrase by which the [Entity](#Entity) is known. | Optional |
| description | string | A string value comprising a brief, written representation of the [Entity](#Entity). | Optional |
| dateCreated | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the [Entity](#Entity) was created. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| dateModified | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the [Entity](#Entity) was last changed or updated. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| otherIdentifiers | Array | An ordered collection of [SystemIdentifier](#SystemIdentifier) entities that represent other identifiers for this [Entity](#Entity) that are known to the [Sensor](#the-sensor-api). Each array item *MUST* be expressed either as an object or as a string corresponding to the item's [IRI](#iriDef). | Optional |
| extensions | Object | A map of additional attributes not defined by the model *MAY* be specified for a more concise representation of the [Entity](#Entity). | Optional |

## 3. Profiles

![Caliper Profiles](/sites/default/files/specs/images/caliper/1p2/caliper-profiles-v3.png)

The Caliper information model defines a number of profiles, each of which models a learning activity or a supporting activity that helps facilitate learning. A profile's *raison d'etre* is to encourage vocabulary standardization and re-use among application providers delivering complementary, albeit competing capabilities that collect learning activity data. Each profile provides a domain-specific set of terms and concepts that application designers and developers can draw upon to describe common user interactions in a consistent manner using a shared vocabulary. Annotating a reading, playing a video, taking a test, or grading an assignment submission represent a few examples of the many activities or events that Caliper's profiles attempt to describe.

Think of each profile as a stand-alone, logical container, or collection of one or more Caliper events that together help describe a set of inter-related activities. Each [Event](#Event) type included in a profile place constraints on the various entities and actions that can be utilized to describe a learning activity. Vocabulary restrictions are outlined in each profile description under the following headings:

- supported events
- supported actors
- supported actions
- supported objects
- supported target entities
- supported generated entities
- other requirements

For example, the [Forum Profile](#profile-forum) models a set of activities associated with online discussions involving instructors and learners. The profile currently includes a [ForumEvent](#forumevent), [MessageEvent](#messageevent), [NavigationEvent](#navigationevent), [ThreadEvent](#ThreadEvent) and [ViewEvent](#viewevent). An action sequence mediated by the [Forum Profile](#profile-forum) might involve a learner navigating to a forum, subscribing to it, viewing a thread, posting a message in reply to an earlier post and then marking the message as read.

Extending Caliper's information model involves designing a new profile or enhancing an existing one. Implementers are free to implement only those Caliper profiles as are necessary to model a learning domain. A video platform provider may decide that only the [Assignable Profile](#profile-assignable), [Media Profile](#profile-media) and [Session Profile](#profile-session) are relevant to its needs, while developers instrumenting an assessment engine would most likely implement the [Assessment Profile](#profile-assessment), [Grading Profile](#profile-grading) and [Session Profile](#profile-session).

Caliper 1.2 includes the following profiles which are summarized individually below:

### 3.1 Annotation Profile

![Annotation Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_annotation.png)

IRI  
<http://purl.imsglobal.org/caliper/AnnotationProfile>

Term  
AnnotationProfile

The Caliper Annotation Profile models activities related to the annotation of a [DigitalResource](#digitalresource). Creating a bookmark, highlighting selected text, sharing a resource, tagging a document, and viewing an annotation are modeled. The generated [Annotation](#Annotation) is also described and is subtyped for greater type specificity.

The Annotation Profile supports the following user stories:

- As an instructor,
  - I would like to know which students are generating annotations.
  - I would like to know what content is most often annotated.
  - I would like to know what types of annotations are being created.
  - I would like to know which segments of text are being highlighted.
  - I would like to know what tags or notes are being used.
- As a student,
  - I would like to know which of my content is most often annotated.
  - I would like to know what content my peers have annotated or highlighted.
  - I would like to see what tags, notes or highlights I have added.
- As a researcher,
  - I would like to determine if there is a correlation between student annotation behavior and learning objective completion.

[Example 1](#example-1-note-taking-analysis): Note taking analysis

Instructors can use data generated by implementation of the Annotation Profile to analyze the locations in a text where where students are making notes in order to determine whether they have the right idea about which material should be highlighted. In addition, if there are students who are asking questions or making notes indicating confusion about a particular piece of content, this can also inform the instructor about the suitability or quality of the material which they have chosen to assign.

The Annotation Profile defines an [AnnotationEvent](#AnnotationEvent) for describing the annotation of resources. Four actions are described:

| Event | actor | action | object | generated |
|----|----|----|----|----|
| [AnnotationEvent](#AnnotationEvent) | [Person](#Person) | [Bookmarked](#action-bookmarked) | [DigitalResource](#digitalresource) | [BookmarkAnnotation](#BookmarkAnnotation) |
| [AnnotationEvent](#AnnotationEvent) | [Person](#Person) | [Highlighted](#action-highlighted) | [DigitalResource](#digitalresource) | [HighlightAnnotation](#HighlightAnnotation) |
| [AnnotationEvent](#AnnotationEvent) | [Person](#Person) | [Shared](#action-shared) | [DigitalResource](#digitalresource) | [SharedAnnotation](#SharedAnnotation) |
| [AnnotationEvent](#AnnotationEvent) | [Person](#Person) | [Tagged](#action-tagged) | [DigitalResource](#digitalresource) | [TagAnnotation](#TagAnnotation) |

When constructing an [AnnotationEvent](#AnnotationEvent) governed by the Annotation Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- In particular, a `generated` [Annotation](#Annotation) *SHOULD* be expressed. Pair the `action` with the appropriate [Annotation](#Annotation) subtype (e.g., [Bookmarked](#action-bookmarked) with [BookmarkAnnotation](#BookmarkAnnotation)). If the `generated` [Annotation](#Annotation) is expressed as an object both the `annotator` and `annotated` entities *SHOULD* be referenced.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.2 Assessment Profile

![Assessment Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_assessment.png)

IRI  
<http://purl.imsglobal.org/caliper/AssessmentProfile>

Term  
AssessmentProfile

The Caliper Assessment Profile models assessment-related activities including interactions with individual assessment items. Caliper provides [Assessment](#Assessment) and [AssessmentItem](#assessmentitem) entities for describing the `object` of these activities, as well as a learner's [Attempt](#Attempt) for recording a count of the number of times an assigned resource has been attempted. Five [Response](#Response) types are also provided for capturing individual item responses.

The Assessment Profile supports the following user stories:

- As an instructor,
  - I want to know how much time is required to complete and submit an assessment.
  - I want to know how much time is spent answering individual assessment items.
  - I want to know which assessment items are completed or skipped.
  - I want to know when learners start their assessments, if test-taking times are flexible.
- As a student,
  - I would like to know how much time I spent completing and submitting an assessment.
  - I would like to know how much time I spent answering individual assessment items.
  - I would like to know which assessment items I skipped.
  - I would like to know the average time it has been taking for other students to complete this assessment.
- As a researcher,
  - I would like to relate assessment timing and results (correct or incorrect, attempts) with student characteristics such as demographics, navigation or score on a pre-test.

The Assessment Profile defines an [AssessmentEvent](#assessmentevent), [AssessmentItemEvent](#assessmentitemevent), [NavigationEvent](#navigationevent), and [ViewEvent](#viewevent) for describing learner interactions with tests and questions. Ten actions are described:

| Event | actor | action | object | generated |
|----|----|----|----|----|
| [AssessmentEvent](#assessmentevent) | [Person](#Person) | [Started](#action-started) | [Assessment](#Assessment) | [Attempt](#Attempt) |
| [AssessmentEvent](#assessmentevent) | [Person](#Person) | [Paused](#action-paused) | [Assessment](#Assessment) | [Attempt](#Attempt) |
| [AssessmentEvent](#assessmentevent) | [Person](#Person) | [Resumed](#action-resumed) | [Assessment](#Assessment) | [Attempt](#Attempt) |
| [AssessmentEvent](#assessmentevent) | [Person](#Person) | [Restarted](#action-restarted) | [Assessment](#Assessment) | [Attempt](#Attempt) |
| [AssessmentEvent](#assessmentevent) | [Person](#Person) | [Submitted](#action-submitted) | [Assessment](#Assessment) | [Attempt](#Attempt) |
| [AssessmentItemEvent](#assessmentitemevent) | [Person](#Person) | [Started](#action-started) | [AssessmentItem](#assessmentitem) | [Attempt](#Attempt) |
| [AssessmentItemEvent](#assessmentitemevent) | [Person](#Person) | [Skipped](#action-skipped) | [AssessmentItem](#assessmentitem) | [Attempt](#Attempt) |
| [AssessmentItemEvent](#assessmentitemevent) | [Person](#Person) | [Completed](#action-completed) | [AssessmentItem](#assessmentitem) | [Response](#Response) |
| [NavigationEvent](#navigationevent) | [Person](#Person) | [NavigatedTo](#action-navigatedTo) | [Assessment](#Assessment) \| [AssessmentItem](#assessmentitem) |   |
| [ViewEvent](#viewevent) | [Person](#Person) | [Viewed](#action-viewed) | [Assessment](#Assessment) \| [AssessmentItem](#assessmentitem) |   |

When constructing an [AssessmentEvent](#assessmentevent), [AssessmentItemEvent](#assessmentitemevent), [NavigationEvent](#navigationevent), and [ViewEvent](#viewevent) governed by the Assessment Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- For [AssessmentEvent](#assessmentevent) actions, the `generated` [Attempt](#attempt) *SHOULD* be specified. If an [Attempt](#Attempt) is expressed as an object the [Attempt](#Attempt) *SHOULD* define, at a minimum, the `assignee`, the `assignable`, and the `count`. Set the [Attempt](#Attempt) `count` values as follows (per action):
  - [Started](#action-started): set the `count` value to 1 for a first attempt and increment by 1 for each subsequent attempt.
  - [Paused](#action-paused), [Resumed](#resumed), [Reset](#reset): do not change the current `count` value.
  - [Restarted](#action-restarted): increment the `count` value by 1.
- For each [AssessmentItemEvent](#assessmentitemevent) described, referencing a `generated` [Attempt](#Attempt) or [Response](#Response) depends on the `action` value specified. Set the [Attempt](#Attempt) `count` values as follows (per action):
  - [Started](#action-started): set the `count` value to 1 for a first attempt and increment by 1 for each subsequent attempt.
  - [Skipped](#action-skipped): do not increment the [Attempt](#Attempt) `count` by 1. The current `count` value *MUST* remain unchanged.
  - [Completed](#action-completed): if desired, specify the learner's [Response](#Response) and reference the associated [Attempt](#Attempt) via the `attempt` property. The current `count` value *MUST* remain unchanged.
- Parent-child relationships that exist between [AssessmentItem](#assessmentitem) and [Assessment](#Assessment) attempts *MAY* be represented by use of the [Attempt](#Attempt) `isPartOf` property.
- As a learner navigates from one [AssessmentItem](#assessmentitem) to another [AssessmentItem](#assessmentitem), the previous [AssessmentItem](#assessmentitem) *MAY* be specified as the `referrer`.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.3 Assignable Profile

![Assignable Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_assignable.png)

IRI  
<http://purl.imsglobal.org/caliper/AssignableProfile>

Term  
AssignableProfile

The Assignable Profile models activities associated with the assignment of digital content to a learner for completion according to specific criteria. Caliper provides a generic [AssignableDigitalResource](#assignabledigitalresource) for describing the `object` of these activities as well as a learner's [Attempt](#attempt) for recording a count of the number of times an assigned resource has been attempted.

The Assignable Profile supports the following user stories:

- As an instructor,
  - I want to know who is assigned what material.
  - I want to know how long it takes for students to complete something that has been assigned.
  - I want to know what piece of assigned material presents the biggest challenge (i.e., involves the most retake attempts).
- As a student,
  - I would like to know what assignments are due over the course of this semester.
- As a researcher,
  - I would like to group courses with a similar number and timing of assignments, to understand whether there is correlation between the rhythm of assignments and student outcomes.

The Assignable Profile defines an [AssignableEvent](#AssignableEvent), [NavigationEvent](#navigationevent), and [ViewEvent](#viewevent) for describing learner interactions with assignments. Eight actions are described:

| Event | actor | action | object | generated |
|----|----|----|----|----|
| [AssignableEvent](#AssignableEvent) | [Person](#Person) | [Activated](#action-activated) | [AssignableDigitalResource](#assignabledigitalresource) |   |
| [AssignableEvent](#AssignableEvent) | [Person](#Person) | [Deactivated](#action-deactivated) | [AssignableDigitalResource](#assignabledigitalresource) |   |
| [AssignableEvent](#AssignableEvent) | [Person](#Person) | [Started](#action-started) | [AssignableDigitalResource](#assignabledigitalresource) | [Attempt](#Attempt) |
| [AssignableEvent](#AssignableEvent) | [Person](#Person) | [Completed](#action-completed) | [AssignableDigitalResource](#assignabledigitalresource) | [Attempt](#Attempt) |
| [AssignableEvent](#AssignableEvent) | [Person](#Person) | [Submitted](#action-submitted) | [AssignableDigitalResource](#assignabledigitalresource) | [Attempt](#Attempt) |
| [AssignableEvent](#AssignableEvent) | [Person](#Person) | [Reviewed](#action-reviewed) | [AssignableDigitalResource](#assignabledigitalresource) | [Attempt](#Attempt) |
| [NavigationEvent](#navigationevent) | [Person](#Person) | [NavigatedTo](#action-navigatedTo) | [AssignableDigitalResource](#assignabledigitalresource) |   |
| [ViewEvent](#viewevent) | [Person](#Person) | [Viewed](#action-viewed) | [AssignableDigitalResource](#assignabledigitalresource) |   |

When constructing an [AssignableEvent](#AssignableEvent), [NavigationEvent](#navigationevent), and [ViewEvent](#viewevent) the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- For each [AssignableEvent](#AssignableEvent) described, the `generated` [Attempt](#Attempt) *SHOULD* be specified for the following [AssignableEvent](#AssignableEvent) actions:
  - [Started](#action-started)
  - [Completed](#action-completed)
  - [Submitted](#action-submitted)
  - [Reviewed](#action-reviewed)
- If the [Attempt](#Attempt) is expressed as an object the [Attempt](#Attempt) *SHOULD* reference, at a minimum, the `assignee`, the `assignable`, and the `count`. Set the `count` value to 1 for a first attempt and increment by 1 for each subsequent attempt.
- Parent-child relationships that exist between [AssignableDigitalResource](#assignabledigitalresource) attempts *MAY* be represented by use of the [Attempt](#Attempt) `isPartOf` property.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.4 Feedback Profile

![Feedback Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_feedback.png)

IRI  
<http://purl.imsglobal.org/caliper/FeedbackProfile>

Term  
FeedbackProfile

The Caliper Feedback Profile models a [Person](#Person) providing informal feedback on a [Entity](#Entity), typically a piece of student work. The profile provides a [FeedbackEvent](#FeedbackEvent) along with [Commented](#action-commented) and [Ranked](#action-ranked) actions for describing feedback activities. The [Rating](#Rating) entity is used to capture quantitative feedback while the [Comment](#Comment) entity is used to capture qualitative feedback.

The Feedback Profile supports the following user stories:

- As an instructor,
  - I would like an overview of the peer feedback my students have given to each other.
  - I would like to see the rating my course material has received from my students.
- As a student,
  - I would like to see all the feedback my work has received.
  - I would like to track the perceived quality of my group work by my peers over time.
- As a researcher,
  - I would like to compare the level of engagement different feedback question generate on similar content.
  - I would like to determine if there is a correlation between the quality of peer feedback on course work and learning outcomes.

The Feedback Profile defines a [FeedbackEvent](#FeedbackEvent) for ranking resources and recording comments. Two actions are described:

| Event | actor | action | object | generated |
|----|----|----|----|----|
| [FeedbackEvent](#FeedbackEvent) | [Person](#Person) | [Commented](#action-commented) | [Entity](#Entity) | [Comment](#Comment) |
| [FeedbackEvent](#FeedbackEvent) | [Person](#Person) | [Ranked](#action-ranked) | [Entity](#Entity) | [Rating](#Rating) |

When constructing a [FeedbackEvent](#FeedbackEvent) governed by the Feedback Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- For a [Commented](#action-commented) action a `generated` [Comment](#Comment) *SHOULD* be provided.
- For a [Ranked](#action-ranked) action a `generated` [Rating](#Rating) *SHOULD* be provided.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.5 Forum Profile

![Forum Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_forum.png)

IRI  
<http://purl.imsglobal.org/caliper/ForumProfile>

Term  
ForumProfile

The Caliper Forum Profile models learners and others participating in online discussion forums. Forums typically encompass one or more threads or topics to which members can subscribe, post messages and reply to other messages if a threaded discussion is permitted. Caliper provides [Forum](#forum), [Thread](#thread), and [Message](#message) entities for representing the `object` of these activities.

Using the Forum Profile to track discussion behaviors allows instructors to better understand how students are engaged within discussion forums.

The Forum Profile supports the following user stories:

- As an instructor,
  - I want to know who is posting most often.
  - I want to know which posts in my course generate the most replies.
  - I want to compare graded vs. non-graded discussions.
- As a student,
  - I want to know which of my posts generated the most replies.
  - I want to know which of my replies generated most threads/replies.
- As a researcher,
  - I want to correlate forum participation with overall course outcome or grades.

The Forum Profile defines a [ForumEvent](#forumevent), [MessageEvent](#messageevent), [NavigationEvent](#navigationevent), [ThreadEvent](#ThreadEvent), and [ViewEvent](#viewevent) for describing [Forum](#Forum), [Thread](#Thread), and [Message](#Message) interactions. Nine actions are described:

| Event | actor | action | object |
|----|----|----|----|
| [ForumEvent](#forumevent) | [Person](#Person) | [Subscribed](#action-subscribed) | [Forum](#Forum) |
| [ForumEvent](#forumevent) | [Person](#Person) | [Unsubscribed](#action-unsubscribed) | [Forum](#Forum) |
| [ThreadEvent](#ThreadEvent) | [Person](#Person) | [MarkedAsRead](#action-markedAsRead) | [Thread](#Thread) |
| [ThreadEvent](#ThreadEvent) | [Person](#Person) | [MarkedAsUnRead](#markedasunread) | [Thread](#Thread) |
| [MessageEvent](#messageevent) | [Person](#Person) | [MarkedAsRead](#action-markedAsRead) | [Message](#Message) |
| [MessageEvent](#messageevent) | [Person](#Person) | [MarkedAsUnRead](#markedasunread) | [Message](#Message) |
| [MessageEvent](#messageevent) | [Person](#Person) | [Posted](#action-posted) | [Message](#Message) |
| [NavigationEvent](#navigationevent) | [Person](#Person) | [NavigatedTo](#action-navigatedTo) | [Forum](#Forum) \| [Message](#Message) \| [Thread](#Thread) |
| [ViewEvent](#viewevent) | [Person](#Person) | [Viewed](#action-viewed) | [Forum](#Forum) \| [Message](#Message) \| [Thread](#Thread) |

When constructing a [ForumEvent](#forumevent), [MessageEvent](#messageevent), [NavigationEvent](#navigationevent), [ThreadEvent](#ThreadEvent), or [ViewEvent](#viewevent) governed by the Forum Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- If a [Message](#message) is expressed as an object and is in the form of a reply, the previous [Message](#message) that prompted the reply *SHOULD* be referenced via the [Message](#message) `replyTo` property.
- Parent-child relationships that exist between a [Message](#message), [Thread](#thread) and a [Forum](#forum) *MAY* be represented by use of the `isPartOf` property.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.6 Grading Profile

![Grading Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_grading.png)

IRI  
<http://purl.imsglobal.org/caliper/GradingProfile>

Term  
GradingProfile

The Caliper Grading Profile models grading activities performed by an [Agent](#Agent), typically a [Person](#Person) or a [SoftwareApplication](#softwareapplication). Grading a learner's [Attempt](#Attempt) of an [AssignableDigitalResource](#assignabledigitalresource) and generating a [Score](#Score) is modeled as is viewing a [Result](#Result).

The grading profile allows information to be captured about grade changes for a given assessment or submission. This may be useful to understand the way in which students and teachers may be interacting throughout the course.

The Grading Profile supports the following user stories:

- As an instructor,
  - I want to know what was distribution of scores for the most recent assignment.
  - I want to know how often grades are changed for a given assessment.
  - I want to know the number of attempts each student in my course took to submit an assignment.
- As a student,
  - I would like to know the distribution of scores for the most recent assignment.
  - I would like to know my grade compared with the average for the class.
- As a researcher,
  - I would like to measure the effectiveness of instructor feedback on overall student performance.

The Grading Profile defines a [GradeEvent](#GradeEvent) for describing the scoring of assignments and a [ViewEvent](#viewevent) for viewing results. Two actions are described:

[TABLE]

When constructing a [GradeEvent](#GradeEvent) or [ViewEvent](#viewevent) governed by the Grading Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- For auto-graded scenarios the [SoftwareApplication](#softwareapplication) *MUST* be specified as the `actor`.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- When describing a [Graded](#action-graded) action, the `generated` [Score](#Score) *SHOULD* be specified. If the `generated` [Score](#Score) is expressed as an object the `attempt`, `maxScore`, and `scoreGiven` property values *SHOULD* be provided.
- If a [Result](#Result) is expressed as an object the `attempt`, `maxResultScore`, and `resultScore` property values *SHOULD* be provided.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.7 Media Profile

![Media Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_media.png)

IRI  
<http://purl.imsglobal.org/caliper/MediaProfile>

Term  
MediaProfile

The Caliper Media Profile models interactions between learners and rich content such as audio, images and video. Implementers can leverage a number of media-related entities including [AudioObject](#audioobject), [ImageObject](#imageobject), and [VideoObject](#videoobject), each subtyped from a generic [MediaObject](#mediaobject). A [MediaLocation](#medialocation) entity is also provided in order to represent the current location in an audio or video stream.

The Media Profile supports the following user stories:

- As an instructor,
  - I want to which students are using the video platform.
  - I want to know which videos are being played the most.
  - I want to know how long my students are spending on each video.
  - I want to know when students pause a video.
  - I want to know if there are instances of students replaying sections of the video.

[Example 2](#example-2-collecting-video-interaction-data): Collecting video interaction data

Consider the following scenario: an instructor has decided to incorporate a caliper-enabled video player into their course. As video player emits activity data, the instructor will be able to collect useful information about student viewing behavior. In addition, she will be able to compare this data along with other relevant information in the LMS, such as assignment and quiz results.

The Media Profile defines a [MediaEvent](#mediaevent), [NavigationEvent](#navigationevent), and [ViewEvent](#viewevent) for describing interactions with media such as an [AudioObject](#audioobject), [ImageObject](#ImageObject), or [VideoObject](#videoobject). Twenty-one actions are described:

| Event | actor | action | object | target |
|----|----|----|----|----|
| [MediaEvent](#mediaevent) | [Person](#Person) | [Started](#action-started) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [Ended](#action-ended) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [Paused](#action-paused) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [Resumed](#action-resumed) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [Restarted](#action-restarted) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [ForwardedTo](#action-forwardedTo) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [JumpedTo](#action-jumpedTo) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [ChangedResolution](#action-changedResolution) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [ChangedSize](#action-changedSize) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [ChangedSpeed](#action-changedSpeed) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [ChangedVolume](#action-changedVolume) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [EnabledClosedCaptioning](#action-enabledClosedCaptioning) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [DisabledClosedCaptioning](#action-disabledClosedCaptioning) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [EnteredFullScreen](#action-enteredFullScreen) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [ExitedFullScreen](#action-exitedFullScreen) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [Muted](#action-muted) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [Unmuted](#action-unmuted) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [OpenedPopout](#action-openedPopout) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [MediaEvent](#mediaevent) | [Person](#Person) | [ClosedPopout](#action-closedPopout) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [NavigationEvent](#navigationevent) | [Person](#Person) | [NavigatedTo](#action-navigatedTo) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |
| [ViewEvent](#viewevent) | [Person](#Person) | [Viewed](#action-viewed) | [MediaObject](#mediaobject) | [MediaLocation](#medialocation) |

When constructing a [MediaEvent](#mediaevent), [NavigationEvent](#navigationevent), or [ViewEvent](#viewevent) governed by the Media Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- A [MediaLocation](#medialocation) *MAY* be specified as the `target` in order to indicate the current playback position in an audio or video stream.
- If the [MediaLocation](#medialocation) is expressed as an object, set the `currentTime` value per `action` as follows:
  - [Started](#started), [Restarted](#restarted): set the `currentTime` value to the beginning or initial starting location in the audio or video stream.
  - [Paused](#paused): set the `currentTime` value to the location in the audio or video stream where the pause occurred.
  - [Resumed](#resumed): set the `currentTime` value to the location in the audio or video stream where the previous pause occurred.
  - [Ended](#ended): set the `currentTime` value to the ending or closing location in the audio or video stream.
  - For other [MediaEvent](#mediaevent) supported actions the [MediaLocation](#medialocation) `currentTime` value *MUST* be set to the location in the audio or video stream where the action occurred.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.8 Reading Profile

![Reading Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_reading.png)

IRI  
<http://purl.imsglobal.org/caliper/ReadingProfile>

Term  
ReadingProfile

The Caliper Reading Profile models activities associated with navigating to and viewing digital textual content. Caliper provides a number of entities representing digital content including a generic [DigitalResource](#digitalresource) and [DigitalResourceCollection](#DigitalResourceCollection) along with [Document](#Document), [Chapter](#Chapter), [Page](#Page), [WebPage](#WebPage), [Message](#Message) and [Frame](#Frame).

The Reading Profile supports the following user stories:

- As an instructor,
  - I want to know when assigned course content is first accessed by my students.
  - I want to know what materials are being accessed.
  - I want to know how often is the content viewed.
  - I want to know what paths are taken to reach the content.
- As a student,
  - I would like to know how much time I am spending on reading by section.
  - I would like to know how much time I have spent reading today/this week/this month.
  - I would like to know what content I have read most frequently.
  - I would like to know what content is the most frequently read by my peers.
- As a researcher,
  - I would like to understand the most commonly accessed paths through the content.

When used in conjunction with the [Assessment Profile](#profile-assessment) viewing patterns can be correlated to performance measures.

The Reading Profile defines a [NavigationEvent](#navigationevent) for traversing resources and a [ViewEvent](#viewevent) for viewing content. Two actions are described:

| Event | actor | action | object | target |
|----|----|----|----|----|
| [NavigationEvent](#navigationevent) | [Person](#Person) | [NavigatedTo](#action-navigatedTo) | [DigitalResource](#digitalresource) | [DigitalResource](#digitalresource) |
| [ViewEvent](#viewevent) | [Person](#Person) | [Viewed](#action-viewed) | [DigitalResource](#digitalresource) | [DigitalResource](#digitalresource) |

When constructing a [NavigationEvent](#navigationevent) or [ViewEvent](#viewevent) governed by the Reading Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- A [Frame](#Frame) *MAY* be specified as the `target` in order to indicate an indexed segment or location.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.9 Resource Management Profile

![Resource Management Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_resource_management.png)

IRI  
<http://purl.imsglobal.org/caliper/ResourceManagementProfile>

Term  
ResourceManagementProfile

The Caliper Resource Management Profile models a [Person](#Person) managing a [DigitalResource](#digitalresource).

The Resource Management Profile supports the following user stories:

- As an instructor,
  - I would like to measure engagement between different revisions of learning resources over time in order to help determine what content is most effective.
- As a student,
  - I would like to learn about the newly published course resources.
  - I would like to know how much time I have spent reading today/this week/this month.
  - I would like to know what content I have read most frequently.
  - I would like to know what content is the most frequently read by my peers.
- As a content developer,
  - I would like to measure the interval between resource availability and learner engagement with learning resources in order to gain insights into both the administrative impact on the learning process and the timing decisions of learners who are expected to ingest the materials.
- As an administrator,
  - I would like to measure the usage of a course which is designated as a template course.
  - I would like to measure the instructor engagement in building courses which utilize one or more course components.

The Resource Management Profile defines a [ResourceManagementEvent](#ResourceManagementEvent) for describing the creation, management, and disposition of [DigitalResource](#digitalresource) entities. Fourteen actions are described:

| Event | actor | action | object | generated |
|----|----|----|----|----|
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Created](#action-created) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Copied](#action-copied) | [DigitalResource](#digitalresource) | [DigitalResource](#digitalresource) |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Modified](#action-modified) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Deleted](#action-deleted) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Described](#action-described) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Downloaded](#action-downloaded) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Uploaded](#action-uploaded) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Retrieved](#action-retrieved) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Printed](#action-printed) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Published](#action-published) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Unpublished](#action-unpublished) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Archived](#action-archived) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Restored](#action-restored) | [DigitalResource](#digitalresource) |   |
| [ResourceManagementEvent](#ResourceManagementEvent) | [Person](#Person) | [Saved](#action-saved) | [DigitalResource](#digitalresource) |   |

When constructing a [ResourceManagementEvent](#ResourceManagementEvent) governed by the Resource Management Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- For a [Copied](#action-copied) action the `generated` copy of the [DigitalResource](#digitalresource) *SHOULD* be referenced.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.10 Search Profile

![Search Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_search.png)

IRI  
<http://purl.imsglobal.org/caliper/SearchProfile>

Term  
SearchProfile

The Caliper Search Profile models an `actor`, typically a learner, querying a resource for information. The profile provides a [SearchEvent](#SearchEvent) and a [Searched](#action-searched) action for describing information retrieval activities. An optional [SearchResponse](#SearchResponse) entity can be employed to describe the [Query](#Query) submitted by a user as well as any `searchResults` returned as a result of the search.

The Search Profile supports the following user stories:

- As a librarian,
  - I would like to know the frequency of searches conducted and the resources queried.
- As an instructor,
  - I would like to know how students designed and used structured queries.
- As a student,
  - I would like to have a record of the topics I searched and the query terms I employed.

When the Search Profile is used in conjunction with the [Reading Profile](#profile-reading), a learner's navigation, search, and viewing behavior can be combined to provide a richer picture of learner interactions with digital resources.

The Search Profile defines a [SearchEvent](#SearchEvent) for querying resources. A single action is described:

| Event | actor | action | object | generated |
|----|----|----|----|----|
| [SearchEvent](#SearchEvent) | [Person](#Person) | [Searched](#action-searched) | [DigitalResource](#digitalresource) \| [SoftwareApplication](#softwareapplication) | [SearchResponse](#SearchResponse) |

When constructing a [SearchEvent](#SearchEvent) governed by the Search Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- In particular, a `generated` [SearchResponse](#searchresponse) *SHOULD* be expressed. The [SearchResponse](#searchresponse) can be employed to describe the [Query](#query) submitted by a user as well as any `searchResults` returned as a result of the search.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.11 Session Profile

![Session Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_session.png)

IRI  
<http://purl.imsglobal.org/caliper/SessionProfile>

Term  
SessionProfile

The Caliper Session Profile models the creation and subsequent termination of a user session established by a [Person](#person) interacting with a [SoftwareApplication](#softwareapplication). A [Session](#Session) entity is described for representing the user session.

The Session Profile can facilitate the capture of data about who is logging into the learning environment, and more importantly, which students are not logging in.

The Session Profile supports the following user stories:

- As an instructor,
  - I want to know which students have not logged in for more than a week.
  - I want to know who logs in and logs out most and least frequently.
- As a student,
  - I would like to know what time of day I typically login.
  - I would like to know how much time I spend in the learning application each day/week/month.
  - I would like to know how my session durations compare to my peers.
  - I would like to be notified if I have not logged in for more than a week (when other students are also logging in).
- As a researcher,
  - I would like to understand patterns or trends in student login activity.
- As an administrator,
  - I would like to learn about host server IP and user agent of the users accessing my application on a given moment.

The Session Profile defines a [SessionEvent](#SessionEvent) for recording application log in, log out, and time out activity.

| Event | actor | action | object | target |
|----|----|----|----|----|
| [SessionEvent](#SessionEvent) | [Person](#Person) | [LoggedIn](#action-loggedIn) | [SoftwareApplication](#softwareapplication) | [DigitalResource](#digitalresource) |
| [SessionEvent](#SessionEvent) | [Person](#Person) | [LoggedOut](#action-loggedOut) | [SoftwareApplication](#softwareapplication) |   |
| [SessionEvent](#SessionEvent) | [SoftwareApplication](#softwareapplication) | [TimedOut](#timedout) | [Session](#Session) |   |

When constructing a [SessionEvent](#SessionEvent) the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- For [LoggedIn](#action-loggedIn) and [LoggedOut](#action-loggedOut) actions, a [Person](#Person) *MUST* be specified as the `actor`. For a [TimedOut](#timedout) action, a [SoftwareApplication](#softwareapplication) *MUST* be specified as the `actor`.
- For a [TimedOut](#timedout) action, the [SoftwareApplication](#softwareapplication) *MUST* be specified as the `actor` and the [Session](#Session) *MUST* be specified as the `object`. If a [Session](#Session) is expressed as an object, the `user`, `startedAtTime`, `endedAtTime`, and `duration` property values *SHOULD* be provided.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- For a [LoggedIn](#loggedin) action, if the `actor` is attempting to access a particular [DigitalResource](#digitalresource), the resource *MAY* be designated as the `target` of the interaction.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.12 Survey Profile

![Survey Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_survey.png)

IRI  
<http://purl.imsglobal.org/caliper/SurveyProfile>

Term  
SurveyProfile

The Caliper Survey Profile provides a vocabulary for describing events associated with a respondent's participation in online surveys. A key use case involves instrumenting platforms that provide online surveys that explore the student learning experience, student engagement, learning activities, learning progress, and learning performance. The profile models a [Person](#Person), typically a respondent or a rater, participating in a survey in order to provide feedback on their learning and academic experiences.

Everyone learns differently with a mix of their own learning styles. It is also known that a student’s time spent on online learning activities does not necessarily indicate that the student finds the materials easy or hard, interesting or boring, useful or not to their learning. Student feedback is a key source of data that can help glean insights into students’ learning styles and interests, as well as areas to improve. In that sense, student feedback data adds an additional dimension of students’ behavioral data for learning analytics, such as learning about student perceptions of how effectively activities helped student learning and what specific areas in teaching and learning can be improved to enhance students’ learning experience and performance. The Caliper Survey Profile expands the pool of Caliper-instrumented learning data profiles to enhance the learning analytics across the analytics continuum — descriptive, diagnostic, predictive, and prescriptive — by allowing student voices to be incorporated in order to make learning analytics more robust.

The Survey Profile supports the following user stories:

- As an instructor,
  - I would like to analyze survey response rates and responses to gauge the engagement level of my students.
  - I would like to analyze survey response rates and responses to identify specific actions that I need to take to improve my teaching (course design, delivery, etc) for student learning experience and outcomes.
  - I would like to analyze survey response rates and responses to measure progress on my teaching improvement efforts and inform my decisions on what actions to take to further improve my teaching - acting on the feedback.
  - I would like to use student feedback to determine the efficacy of personalized or adaptive learning interventions and to help design new learning plans and strategies with these methods.
  - I would like to analyze student feedback to find ways to measure the effectiveness of my teaching, assess student progress, and identify areas for corrective intervention.
- As a student,
  - I would like to know what are my strengths and weaknesses in comparison to other students, and identify areas that I can work on to improve my learning performance.
- As a researcher,
  - I would like to monitor and analyze survey response rates and patterns to ensure the reliability and validity of the data collected, as well as to inform future collection methods.
  - I would like to assess whether student feedback on learning experiences can help create predictive models — in combination with behavioral data, demographics, and performance — for student retention and success.
- As an administrator,
  - I would like to analyze survey response rates to track effectiveness of strategies used to get the sufficient amount of data that can give statistical confidence to interpret appropriately (as opposed to over interpreting or misusing what data says).
  - I would like to analyze feedback survey responses to identify factors that impact the quality of the program and identify areas to improve - what aspects of the program to change and where to invest resources to ensure the program success with desired student learning outcomes and faculty professional development.
  - I would like to use responses to survey questions concerning workload in combination with other behavioral data to determine whether workloads are set to optimize learning.

The Survey Profile defines a [SurveyEvent](#SurveyEvent), [SurveyInvitationEvent](#SurveyInvitationEvent), [QuestionnaireEvent](#QuestionnaireEvent), [QuestionnaireItemEvent](#QuestionnaireItemEvent), [NavigationEvent](#navigationevent), and [ViewEvent](#viewevent) for describing survey-related activities. Twelve actions are described:

| Event | actor | action | object | generated |
|----|----|----|----|----|
| [SurveyInvitationEvent](#SurveyInvitationEvent) | [Person](#Person) | [Sent](#action-sent) | [SurveyInvitation](#SurveyInvitation) |   |
| [SurveyInvitationEvent](#SurveyInvitationEvent) | [Person](#Person) | [Accepted](#action-accepted) | [SurveyInvitation](#SurveyInvitation) |   |
| [SurveyInvitationEvent](#SurveyInvitationEvent) | [Person](#Person) | [Declined](#action-declined) | [SurveyInvitation](#SurveyInvitation) |   |
| [SurveyEvent](#SurveyEvent) | [Person](#Person) | [OptedIn](#action-optedIn) | [Survey](#Survey) |   |
| [SurveyEvent](#SurveyEvent) | [Person](#Person) | [OptedOut](#action-optedOut) | [Survey](#Survey) |   |
| [QuestionnaireEvent](#QuestionnaireEvent) | [Person](#Person) | [Started](#action-started) | [Questionnaire](#Questionnaire) | [Attempt](#Attempt) |
| [QuestionnaireEvent](#QuestionnaireEvent) | [Person](#Person) | [Submitted](#action-submitted) | [Questionnaire](#Questionnaire) | [Attempt](#Attempt) |
| [QuestionnaireItemEvent](#QuestionnaireItemEvent) | [Person](#Person) | [Started](#action-started) | [QuestionnaireItem](#QuestionnaireItem) | [Attempt](#Attempt) |
| [QuestionnaireItemEvent](#QuestionnaireItemEvent) | [Person](#Person) | [Skipped](#action-skipped) | [QuestionnaireItem](#QuestionnaireItem) | [Attempt](#Attempt) |
| [QuestionnaireItemEvent](#QuestionnaireItemEvent) | [Person](#Person) | [Completed](#action-completed) | [QuestionnaireItem](#QuestionnaireItem) | [Response](#Response) |
| [NavigationEvent](#navigationevent) | [Person](#Person) | [NavigatedTo](#action-navigatedTo) | [Questionnaire](#Questionnaire) \| [QuestionnaireItem](#QuestionnaireItem) |   |
| [ViewEvent](#viewevent) | [Person](#Person) | [Viewed](#action-viewed) | [Questionnaire](#Questionnaire) \| [QuestionnaireItem](#QuestionnaireItem) |   |

When constructing a [SurveyEvent](#SurveyEvent), [SurveyInvitationEvent](#SurveyInvitationEvent), [QuestionnaireEvent](#QuestionnaireEvent), [QuestionnaireItemEvent](#QuestionnaireItemEvent), [NavigationEvent](#navigationevent), or [ViewEvent](#viewevent) governed by the Survey Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- For [QuestionnaireEvent](#QuestionnaireEvent) actions, the `generated` [Attempt](#attempt) *SHOULD* be specified. If an [Attempt](#Attempt) is expressed as an object the [Attempt](#attempt) *SHOULD* define, at a minimum, the `assignee`, the `assignable`, and the `count`. For [Started](#action-started) actions set the `count` value to 1 for a first attempt and increment by 1 for each subsequent attempt.
- For each [QuestionnaireItemEvent](#QuestionnaireItemEvent) described, referencing a `generated` [Attempt](#Attempt) or [Response](#Response) depends on the `action` value specified. Set the [Attempt](#Attempt) `count` values as follows (per action):
  - [Started](#action-started): set the `count` value to 1 for a first attempt and increment by 1 for each subsequent attempt.
  - [Skipped](#action-skipped): do not increment the [Attempt](#Attempt) `count` by 1. The current `count` value *MUST* remain unchanged.
  - [Completed](#action-completed): if desired, specify the respondent's [Response](#Response) and reference the associated [Attempt](#Attempt) via the `attempt` property. The current `count` value *MUST* remain unchanged.
- Parent-child relationships that exist between [QuestionnaireItem](#QuestionnaireItem) and [Questionnaire](#Questionnaire) attempts *MAY* be represented by use of the [Attempt](#Attempt) `isPartOf` property.
- As a respondent navigates from one [QuestionnaireItem](#QuestionnaireItem) to another [QuestionnaireItem](#QuestionnaireItem), the previous [QuestionnaireItem](#QuestionnaireItem) *MAY* be specified as the `referrer`.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.13 Tool Launch Profile

![Tool Launch Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_tool_launch.png)

IRI  
<http://purl.imsglobal.org/caliper/ToolLaunchProfile>

Term  
ToolLaunchProfile

The Caliper Tool Launch Profile is intended to capture the utilization of learning tools from a centralized location, such as an LTI Tool Platform (often an LMS). As such, it is distinct from the Caliper [Tool Use Profile](#profile-tooluse), also defined in this specification, which captures tool usage as reported by the individual tools themselves (i.e. decentralized capture).

The Tool Launch and Tool Use Profiles have their own unique set of advantages; the primary advantage of the Tool Launch Profile is that it only requires a single sensor to be deployed (typically in an LMS), whereas the Tool Use Profile requires all tools being measured to implement the Caliper sensor API.

The Tool Launch Profile supports the following user stories:

- As an administrator,
  - I would like to know what student data is being passed to LTI tools.
  - I would like to know which tools are launched the most and the least.
  - I would like to know which courses utilize certain tools the most and the least.
- As a researcher,
  - I would like to know if Caliper event data combined with demographic data reveals demographic variances in the utilization of the available tools.
  - I would like to know if there are temporal variances in the utilization of the available tools.

[Example 3](#example-3-tool-launch-data): Tool Launch data

Data captured using the Tool Launch Profile can be used to determine which tools were launched within a given time frame, by whom and in what context. However, it can not, as opposed to the [Tool Use Profile](#profile-tooluse), provide a measure of whether the user actually interacted with the tool in a manner that the application determines to be its “intended use for learning”.

In certain deployment contexts, using both the Tool Launch Profile and the [Tool Use Profile](#profile-tooluse) may be advantageous, as, for example, it allows the tracking of the number of tool launches that do *not* lead to interactions corresponding to the "intended use for learning".

The Tool Launch Profile defines a [ToolLaunchEvent](#ToolLaunchEvent) for describing a [Person](#Person) launching a tool from a platform or returning to a platform after completing a tool session. Two actions are described:

| Event | actor | action | object | generated | target |
|----|----|----|----|----|----|
| [ToolLaunchEvent](#ToolLaunchEvent) | [Person](#Person) | [Launched](#action-launched) | [SoftwareApplication](#softwareapplication) | [DigitalResource](#digitalresource) | [Link](#Link) \| [LtiLink](#LtiLink) |
| [ToolLaunchEvent](#ToolLaunchEvent) | [Person](#Person) | [Returned](#action-returned) | [SoftwareApplication](#softwareapplication) | [DigitalResource](#digitalresource) | [Link](#Link) \| [LtiLink](#LtiLink) |

When constructing a [TooLaunchEvent](#ToolLaunchEvent) governed by the Tool Launch Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- A `generated` [DigitalResource](#digitalresource) or, more likely, one of its specific subtypes *MAY* be expressed if the workflow includes a resource intended for the receiver of the workflow message associated with this event (for example, a file, or image, or LTI resource link for the receiver to embed within its system).
- For a [Launched](#launched) action a `target` *MAY* be specified to record the fully qualified entry-point [URL](#urlDef) on the external tool to which the platform launches.
- For a [Returned](#action-returned) action a `target` *MAY* be specified to record the fully qualified entry-point [URL](#urlDef) on the platform to which the tool is redirecting the workflow after user activity from the original launch finishes (this could be the `launch_presentation_return_url` in the case of a simple LTI Resource Link request; it could also be the `deep_link_return_url` in the case of a Deep Linking Response message).
- For a [Launched](#launched) action, the `federatedSession` *MUST* be referenced. Workflows that include a specific "return message" component (e.g. LTI Deep Linking response messages) *SHOULD* provide the `federatedSession` and *SHOULD* populate its `messageParameters` property with the message parameters in the response message.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.14 Tool Use Profile

![Tool Use Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_tool_use.png)

IRI  
<http://purl.imsglobal.org/caliper/ToolUseProfile>

Term  
ToolUseProfile

The Caliper Tool Use Profile models an intended interaction between a user and a tool. In other words, when a `Person` utilizes a `SoftwareApplication` in a manner that the application determines to be its intended use for learning, an application that implements the Tool Use Profile can emit a `ToolUseEvent` indicating such usage.

The Tool Use Profile enables the gathering of basic usage information. It provides an easy way to get started with a base level of instrumentation by allowing the learning tool to make the determination of its own use. Any learning app can be instrumented using this profile to detect when a learner accesses the tool and uses it in the way it was intended.

The Tool Use Profile supports the following user stories:

- As an instructor,
  - I want to know what tools are being used, and how often.
  - I want to know who are the most active and least active users of tools.
  - I want to know whether or not tool usage helps or hinders student performance.
  - I want to know which tools have the greatest impact on student performance.
  - I want to know how much time learners are spending using a tool.
  - I want to know how much curricular progress learners have made in a tool.
  - I want to be able to view my students' "time on task" across multiple learning tools using a dashboard powered by a Caliper event store.
- As a student,
  - I want to confirm that the progress and time metrics I see in a learning tool matches the metrics I see in an aggregated dashboard.
- As a researcher,
  - I want to be able to study the impact of a student's curricular progress in a learning tool on his or her academic achievement.

The Tool Use Profile defines a [ToolUseEvent](#ToolUseEvent) for describing a [Person](#Person) using a learning tool in a way that the tool's creators have determined is an indication of a learning interaction. A single action is described.

[Example 4](#example-4-expressing-learner-progress-using-aggregate-measures): Expressing learner progress using aggregate measures

A [ToolUseEvent](#ToolUseEvent) *MAY* also be used to communicate learner progress by referencing a collection of one or more [AggregateMeasure](#AggregateMeasure) entities. A [Sensor](#the-sensor-api) that needs to report such information should assign an [AggregateMeasureCollection](#aggregatemeasurecollection) as the `generated` value for any reported aggregate measures.

| Event | actor | action | object | generated |
|----|----|----|----|----|
| [ToolUseEvent](#ToolUseEvent) | [Person](#Person) | [Used](#action-used) | [SoftwareApplication](#softwareapplication) | [Entity](#Entity) ([AggregateMeasureCollection](#AggregateMeasureCollection)) |

When constructing a [ToolUseEvent](#ToolUseEvent) governed by the Tool Use Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- A `generated` [AggregateMeasureCollection](#AggregateMeasureCollection) containing one or more [AggregateMeasure](#aggregatemeasure) entities providing information on a learner's "progress" using the tool *MAY* be expressed. The following metrics *MAY* be recorded:
  - [AssessmentPassed](#metric-assessmentpassed)
  - [AssessmentSubmitted](#metric-assessmentsubmitted)
  - [MinutesOnTask](#metric-minutesontask)
  - [SkillsMastered](#metric-skillsmastered)
  - [StandardsMastered](#metric-standardsmastered)
  - [UnitsCompleted](#metric-unitscompleted)
  - [UnitsPassed](#metric-unitspassed)
  - [WordsRead](#metric-wordsread)
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

### 3.15 General Profile

Use of the General Profile is strictly limited to describing interactions not modeled by the current set of Caliper Profiles. Only the generic [Event](#Event) may be utilized to describe such activities.

![General Profile](/sites/default/files/specs/images/caliper/1p2/caliper-profile_general.png)

IRI  
<http://purl.imsglobal.org/caliper/GeneralProfile>

Term  
GeneralProfile

The Caliper General Profile provides a generic [Event](#Event) for describing learning or supporting activities that have yet to be modeled by Caliper. Any of the Caliper [actions](#actions) described in this specification can be used to describe the interaction between the `actor` and the `object.`

| Event | actor | action | object |
|----|----|----|----|
| [Event](#Event) | [Agent](#Agent) | any Caliper [action](#actions) | [Entity](#Entity) |

When constructing a generic [Event](#Event) governed by the General Profile the following rules and recommendations apply:

- The properties `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required and *MUST* be referenced.
- Although optional, the governing `profile` *SHOULD* also be specified.
- Likewise, if activity context data is available and relevant the optional properties `generated`, `edApp`, `group`, `membership`, `target`, `referrer`, and `session` *SHOULD* be referenced.
- If an [LTI](#ltiDef) Tool mints the event, the `federatedSession` *SHOULD* be referenced.
- A map of additional `extensions` *MAY* be included but beware the inherent interoperability limitations of transmitting data not described by the model.

## 4. Serialization

Over the last decade the advent of cloud-based, networked applications have led to changes in the way data is structured and represented. Data once considered strictly hierarchical, like a curriculum, a course roster, or a transcript can now frequently link out to other kinds of data. Modeling bundles of data pointing to other bundles of data now requires thinking in terms of graphs and [Linked Data](#linkedDataDef). Caliper [Event](#event) data presents us with similar structures. A Caliper [Event](#event) can link to user data, digital content, courses and rosters, grades and credentials, institutional and organizational data, application and session data, and so on, the sources of which are likely diverse and the opportunities for discovering new relationships between the entities represented therein both numerous as well as enlightening.

Exchanging data linked to other data distributed across a wide network requires both a simple, well-understood data-interchange format as well as means of defining unambiguously the underlying semantics or meaning intended for the data structures transmitted from one machine to another. For Caliper, [JSON-LD](#jsonldDef) provides the necessary representational horsepower to both describe these kinds of data linkages and specify how data is to be understood when published and shared across a network.

[JSON-LD](#jsonldDef) defines an economical syntax for representing learning activity data as [Linked Data](#linkedDataDef) using JSON as the underlying data-interchange format. [JSON-LD](#jsonldDef) also provides an API and set of processing algorithms for working with [JSON-LD](#jsonldDef) documents that are based on different contexts. Algorithms have also been developed to serialize [RDF](https://www.w3.org/TR/rdf-concepts/#) as [JSON-LD](#jsonldDef) and deserialize a [JSON-LD](#jsonldDef) document to an [RDF](https://www.w3.org/TR/rdf-concepts/#) data set.

### 4.1 JSON-LD Context

[JSON-LD](#jsonldDef) documents require inclusion of a *context*, denoted by the `@context` keyword, a property employed to map document [Terms](#termDef) to [IRIs](#iriDef). [JSON-LD](#jsonldDef) contexts can be embedded inline or referenced externally in a document. Inclusion of a [JSON-LD](#jsonldDef) context provides an economical way for Caliper to communicate document semantics to services interested in consuming Caliper event data.

1EdTech provides a Caliper [JSON-LD](#jsonldDef) context document (<http://purl.imsglobal.org/ctx/caliper/v1p2/>) for remote mapping of Caliper [Terms](#termDef) to [IRIs](#iriDef). Implementers are encouraged to familiarize themselves with the term definitions described therein.

#### Requirements

- Each Caliper [Event](#event) and [Entity](#entity) *[describe](#describeDef)* document generated by a [Sensor](#the-sensor-api) *MUST* be provisioned with a [JSON-LD](#jsonldDef) `@context` defined as a property of the top-level object.
- The top-level `@context` property type *MUST* be defined as a string or an array.
- If the top-level `@context` value is defined as a string it *MUST* be set to the Caliper remote context URL "http://purl.imsglobal.org/ctx/caliper/v1p2".
- If the top-level `@context` value is defined as an array of multiple contexts, the remote Caliper [JSON-LD](#jsonldDef) context *MUST* be listed last in order to ensure that Caliper terms retain their primacy given that [JSON-LD](#jsonldDef) parsers rely on a "most-recently-defined-wins" approach when evaluating duplicate terms.
- Referencing the remote Caliper [JSON-LD](#jsonldDef) context document in the top-level `@context` is mandatory. The terms it defines *MUST NOT* be defined inline as an object.
- Additional remote or inline *local* contexts may be referenced any time a JSON object is defined in order to ascribe meaning to terms not described by the model. These contexts are additive in nature and can be defined as a string, object or array. Duplicate context references *SHOULD* be omitted when serializing the object. Nested *local* contexts that are added to the *active* context at processing time *MUST NOT* override Caliper terms defined by the top-level context.

In the following example, `@context` is a top-level [Event](#event) property with a value that references the remote Caliper [JSON-LD](#jsonldDef) context document. All of the [Event](#event) key:value pairings are mapped to \[IRIs\] in the referenced context.

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:fcd495d0-3740-4298-9bec-1154571dc211",
  "type": "SessionEvent",
  "profile": "SessionProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "LoggedIn",
  "object": {
    "id": "https://example.edu",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": "https://example.edu",
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "user": "https://example.edu/users/554433",
    "dateCreated": "2016-11-15T10:00:00.000Z",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 1  - Referencing the Caliper JSON-LD context

As noted above, a [JSON-LD](#jsonldDef) document can reference more than one context. Subject to the requirements listed above additional contexts *MAY* be defined for a Caliper [Event](#event) or [Entity](#entity) *[describe](#describeDef)* in order to map non-Caliper vocabulary terms to their respective [IRIs](#iriDef). The Caliper JSON-LD context *MUST* be listed last if an array of contexts is referenced.

``` json
{
  "@context": ["https://schema.org/docs/jsonldcontext.json", "http://purl.imsglobal.org/ctx/caliper/v1p2"]
  . . .
}
```

Figure 2 Referencing multiple JSON-LD contexts

Contexts embedded inline can be combined with externally referenced contexts. Again, order matters.

``` css
{
TODO: DEFINE NEW EXAMPLE. v1p1 example superseded by new SearchEvent.
}
```

Figure 3 Combining inline and referenced JSON-LD contexts

### 4.2 Identifiers

[Linked Data](#linkedDataDef) relies on [IRIs](#iriDef)/[URIs](#uriDef) for the identification and retrieval of resources. Likewise, [JSON-LD](#jsonldDef) specifies the use of [IRIs](#iriDef)/[URIs](#uriDef) for identifying most nodes (i.e., JSON objects) and their attributes. Caliper too specifies the use of [IRIs](#iriDef) for identifying nodes (i.e., the things or entities being described) and their attributes.

[IRI](#iriDef) values *MUST* be absolute containing a scheme, path and optional query and fragment segments. A [URI](#uriDef) employing the [URN](#urnDef) scheme *MAY* be used as an identifier although care should be taken when employing a location-independent identifier since it precludes the possibility of utilizing it in future to retrieve machine-readable data over HTTP. If an [IRI](#iriDef) is deemed inappropriate for the resource a [blank node](#blankNodeDef) identifier may be assigned.

[JSON-LD](#jsonldDef) provides a special `@id` keyword for assigning identifiers to nodes. For Caliper, the [JSON-LD](#jsonldDef) `@id` keyword is aliased as `id` in the external 1EdTech Caliper JSON-LD [context](http://purl.imsglobal.org/ctx/caliper/v1p2). This is done in order to avoid the temptation of employing [JSON-LD](#jsonldDef) keywords as property names and is aligned with [JSON-LD](#jsonldDef) community practice. Thus, each Caliper [Event](#event) and [Entity](#entity) described by the model is provisioned with an `id` rather than `@id` property for identifying the resource.

Every [Entity](#entity) *MUST* be assigned an identifier in the form of a valid [IRI](#iriDef) or a blank node identifier. The [IRI](#iriDef) *MUST* be unique and persistent. The [IRI](#iriDef) *SHOULD* be dereferenceable; i.e., capable of returning a representation of the [Entity](#entity). A [URI](#uriDef) employing the [URN](#urnDef) scheme *MAY* also be utilized.

Unlike Entities, each [Event](#event) *MUST* be assigned a 128-bit long universally unique identifier ([UUID](#uuidDef)) formatted as a [URN](#urnDef) per \[[RFC4122](#bib-rfc4122 "A Universally Unique IDentifier (UUID) URN Namespace")\], which describes a [URN](#urnDef) namespace for [UUIDs](#uuidDef).

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:ff9ec22a-fc59-4ae1-ae8d-2c9463ee2f8f",
  "type": "NavigationEvent",
  "profile": "ReadingProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "NavigatedTo",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/pages/2",
    "type": "WebPage",
    "name": "Learning Analytics Specifications",
    "description": "Overview of Learning Analytics Specifications with particular emphasis on 1EdTech Caliper.",
    "dateCreated": "2016-08-01T09:00:00.000Z"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "referrer": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/pages/1",
    "type": "WebPage"
  },
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 4  - Event and Entity identifiers

### 4.3 Types and Type Coercion

[JSON-LD](#jsonldDef) employs the `@type` keyword in two ways. Individual *nodes* (i.e., the thing being described) can be assigned a type. Values can also be associated with or *coerced* to a particular type. Both node types and typed values are specified in the Caliper JSON-LD [context](http://purl.imsglobal.org/ctx/caliper/v1p2). As with the aliasing of `@id` as `id`, the `@type` keyword is aliased as `type` in the external 1EdTech Caliper JSON-LD [context](http://purl.imsglobal.org/ctx/caliper/v1p2) in keeping with [JSON-LD](#jsonldDef) community practice.

Caliper permits [Entity](#entity) values to be expressed either as a JSON object or as a string corresponding to its [IRI](#iriDef). [JSON-LD](#jsonldDef) also supports the *coercion* of data values to specified types based on value type mappings defined in a [JSON-LD](#jsonldDef) context. For a given `@type` the keywords `@id` or `@vocab` may be assigned as a value in order to signal to a [JSON-LD](#jsonldDef) parser that if a term's instance value is set to a string it is to be interpreted as an [IRI](#iriDef). Type coercion of this sort provides representational flexibility that implementers are encouraged to leverage.

The following [MessageEvent](#messageevent) example utilizes an inline context to illustrate how [JSON-LD](#jsonldDef) types can be specified in a context. The [MessageEvent](#messageevent), [Person](#person) and [Message](#message) terms are all considered node types. Other terms illustrate the coercion of values to specified data types. In the example below, the values of the `actor`, `object` and `edApp` terms are coerced to the `@id` keyword. Use of this convention informs [JSON-LD](#jsonldDef) parsers that string values are to be interpreted as [IRIs](#iriDef) (as in the case of `edApp`). In a like manner, the `action` value is coerced to the `@vocab` keyword indicating that the value is to be interpreted as a [Term](#termDef) defined in the active context or as an [IRI](#iriDef); in this case *Posted*. Terms such as `name`, `description`, `dateCreated`, `dateModified` and `duration` are coerced to a particular value type such as a string, integer, boolean or date.

``` json
{
  "@context": {
    "id": "@id",
    "type": "@type",
    "caliper": "http://purl.imsglobal.org/caliper/",
    "verb": "http://purl.imsglobal.org/caliper/actions/",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "ForumProfile": "caliper:profiles/ForumProfile",
    "MessageEvent": "caliper:MessageEvent",
    "Message": "caliper:Message",
    "Person": "caliper:Person",
    "actor": {"@id": "caliper:actor", "@type": "@id"},
    "action": {"@id": "caliper:action", "@type": "@vocab"},
    "edApp": {"@id": "caliper:edApp", "@type": "@id"},
    "object": {"@id": "caliper:object", "@type": "@id"},
    "profile": {"@id": "caliper:profile", "@type": "@vocab"},
    "body": {"@id": "caliper:body", "@type": "xsd:string"},
    "dateCreated": {"@id": "caliper:dateCreated", "@type": "xsd:dateTime"},
    "eventTime": {"@id": "caliper:eventTime", "@type": "xsd:dateTime"},
    "Posted": "verb:Posted"},
  "id": "urn:uuid:0d015a85-abf5-49ee-abb1-46dbd57fe64e",
  "type": "MessageEvent",
  "profile": "ForumProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Posted",
  "object": {
    "id": "https://example.edu/sections/1/forums/2/topics/1/messages/2",
    "type": "Message",
    "body": "What does Caliper Event JSON-LD look like?",
    "dateCreated": "2018-12-15T10:15:00.000Z"
  },
  "eventTime": "2018-12-15T10:15:00.000Z",
  "edApp": "https://example.edu"
}
```

Figure 5  - JSON-LD node and value types

As the abbreviated [ForumEvent](#forumevent) example below demonstrates, in cases where an [Event](#event) references the same [Entity](#entity) more than once (e.g., `actor`, `member`, `user`; `group`, `organization`), or a property is associated with a specific type (e.g., `edApp`) or an [Entity](#entity) possesses an [IRI](#iriDef) that is dereferenceable, consider expressing the value as a string corresponding to the entity's [IRI](#iriDef).

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:a2f41f9c-d57d-4400-b3fe-716b9026334e",
  "type": "ForumEvent",
  "profile": "ForumProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Subscribed",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1",
    "type": "Forum",
    "name": "Caliper Forum",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1",
      "type": "CourseSection"
    },
    "dateCreated": "2016-09-14T11:00:00.000Z"
  },
  "eventTime": "2016-11-15T10:16:00.000Z",
  "edApp": {
    "id": "https://example.edu/forums",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 6  - Referencing the Caliper JSON-LD context

Indeed, the example [ForumEvent](#forumevent) could be thinned still further if each referenced [Entity](#entity) is provisioned with a dereferenceable [IRI](#iriDef) that permits consumers to retrieve a more robust representation of the object if required.

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:a2f41f9c-d57d-4400-b3fe-716b9026334e",
  "type": "ForumEvent",
  "profile": "ForumProfile",
  "actor": "https://example.edu/users/554433",
  "action": "Subscribed",
  "object": "https://example.edu/terms/201801/courses/7/sections/1/forums/1",
  "eventTime": "2018-11-15T10:16:00.000Z",
  "edApp": "https://example.edu/forums",
  "group": "https://example.edu/terms/201801/courses/7/sections/1",
  "membership": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
  "session": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259"
}
```

Figure 7  - Thinned ForumEvent comprised of (dereferenceable) IRI values

### 4.4 Anonymous Entities

Caliper has a formal convention for serializing [anonymous](#anonymousDef) entities. When a [Sensor](#the-sensor-api) application wants to explicitly indicate that an [Entity](#Entity) it is sending in an [Event](#Event) is [anonymous](#anonymousDef), it should transmit an [anonymous](#anonymousDef) form of that [Entity](#Entity) in its normal place within the [Event](#Event). Caliper indicates an [anonymous](#anonymousDef) [Entity](#Entity) by using the full Caliper vocabulary `type` [IRI](#iriDef) value for that [Entity](#Entity) as its `id` value.

Note that because a Caliper [Endpoint](#endpoint) might choose to store received Caliper entities as individual nodes in a data graph, it may not be appropriate for a [Sensor](#the-sensor-api) to send more properties in an [anonymous](#anonymousDef) [Entity](#Entity) than its `id` and `type`, as these properties may not get recorded or may get overwritten by subsequent uses of the same type of [anonymous](#anonymousDef) [Entity](#Entity). By best practice, a [Sensor](#the-sensor-api) should always send [anonymous](#anonymousDef) entities fully composed in-line within an [Event](#Event) and not separately described. Also by best practice, a Caliper [Endpoint](#endpoint) should treat this [anonymous](#anonymousDef) use in a distinct way to preserve any additional properties that might also be carried with the [anonymous](#anonymousDef) [Entity](#Entity) within the [Event](#Event).

[Sensor](#the-sensor-api) applications *SHOULD NOT* use this method to convey [depersonalized](#depersonalizedDef) entities. The methods by which [Sensor](#the-sensor-api) applications might [depersonalize](#depersonalizedDef) entities to obscure or safeguard their identity are not within the scope of this document.

The following example illustrates how an [anonymous](#anonymousDef) [Person](#Person) might be transmitted by a [Sensor](#the-sensor-api):

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "http://purl.imsglobal.org/caliper/Person",
  "type": "Person"
}
```

Figure 8  - Anonymous Person Entity - JSON-LD

A Caliper [Event](#Event) can include multiple [anonymous](#anonymousDef) entities, as in the case of the following [ToolUseEvent](#ToolUseEvent) where the `edApp` has been configured to report only the times and context of its use, but not to identify the `actor` or the `group` using the [SoftwareApplication](#softwareapplication).

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:7c0fc54b-cf2a-426f-9203-b2c97fb77bfd",
  "type": "ToolUseEvent",
  "profile": "ToolUseProfile",
  "actor": {
    "id": "http://purl.imsglobal.org/caliper/Person",
    "type": "Person"
  },
  "action": "Used",
  "object": {
    "id": "https://example.edu",
    "type": "SoftwareApplication"
  },
  "eventTime": "2018-11-15T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "http://purl.imsglobal.org/caliper/CourseSection",
    "type": "CourseSection"
  },
  "membership": {
    "id": "http://purl.imsglobal.org/caliper/Membership",
    "type": "Membership",
    "member": {
      "id": "http://purl.imsglobal.org/caliper/Person",
      "type": "Person"
    },
    "organization": {
      "id": "http://purl.imsglobal.org/caliper/CourseSection",
      "type": "CourseSection"
    },
    "roles": [ "Learner" ],
    "status": "Active"
  }
}
```

Figure 9  - ToolUseEvent with anonymous actor and group - JSON-LD

## 5. The Sensor API™

![Caliper Sensor](/sites/default/files/specs/images/caliper/1p2/caliper-sensor-v2.png)

Caliper defines an application programming interface (the Sensor API™) for marshalling and transmitting data to a target endpoints. Adopting one or more [profiles](#profiles) ensures adherence to the information model; implementing the `Sensor` provides instrumented platforms, applications and services with a transport interface for communicating with data consumers.

### 5.1 Behavior

A `Sensor` *MUST* implement the following behaviors:

- create JSON object representations of Caliper [Event](#event) and [Entity](#entity) types as described in the [Serialization](#serialization-0) Section. The particular [Event](#event) and [Entity](#entity) types that a `Sensor` must be capable of expressing are determined by the [profiles](#profiles) implemented as described in Section [3.0](#profiles).
- express [Entity](#entity) values as either an object or a string corresponding to the resource's [IRI](#iriDef) as described in Section [2.2](#entity).
- serialize Caliper [Envelope](#envelope) objects as JSON as described in Section [5.2](#envelope). [Event](#event) and [Entity](#entity) *[describe](#describeDef)* data serialized as JSON-LD *MUST* be transmitted inside an [Envelope](#envelope) as described in Sections [5.2](#envelope) and [5.3](#jsonldPayload).
- transmit serialized Caliper [Envelopes](#envelope) containing [Event](#event) and/or [Entity](#entity) *[describe](#describeDef)* data to a target [Endpoint](#endpoint) over HTTP as described in Section [5.4](#httpRequest).

A `Sensor` *MAY* be assigned other responsibilities such as validating Caliper [Event](#event) and [Entity](#entity) data but such capabilities need not be exposed to learning data providers.

### 5.2 Envelope

Caliper [Event](#event) and [Entity](#entity) data *MUST* be transmitted inside a Caliper [Envelope](#envelope), a purpose-built JSON data structure that includes metadata about the emitting [Sensor](#the-sensor-api) and the data payload.

#### Properties

Caliper [Envelope](#envelope) properties are listed below. The `sensor`, `sendTime`, `dataVersion` and `data` properties are required. Each property *MUST* be referenced only once. No custom properties are permitted.

| Property | Type | Description | Disposition |
|----|----|----|----|
| sensor | string | A unique identifier assigned either to the [Sensor](#the-sensor-api) or to the instrumented platform, application or service utilizing the [Sensor](#the-sensor-api). The identifier *SHOULD* be in the form of an [IRI](#iriDef). | Required |
| sendTime | DateTime | A date and time string value expressed with millisecond precision that indicates the time at which the [Sensor](#the-sensor-api) issued the message. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Required |
| dataVersion | string | A string value indicating which version of the 1EdTech Caliper Analytics® specification governs the form of the Caliper entities and events contained in the `data` payload. The value *MUST* be set to the 1EdTech Caliper [Context](http://purl.imsglobal.org/ctx/caliper/v1p2) [IRI](#iriDef) used to resolve the meanings of the `data` payload's terms and values. | Required |
| data | Array | An ordered collection of one or more Caliper [Event](#event) and/or [Entity](#entity) *[describe](#describeDef)* objects. The Sensor *MAY* mix [Event](#event) and [Entity](#entity) *[describe](#describeDef)* data in the same [Envelope](#envelope). | Required |

### 5.3 JSON-LD Payload

Each [Event](#event) and [Entity](#entity) *[describe](#describeDef)* transmitted inside an [Envelope](#envelope) *MUST* be serialized as a [JSON-LD](#jsonldDef) document.

``` json
{
  "sensor": "https://example.edu/sensors/1",
  "sendTime": "2016-11-15T11:05:01.000Z",
  "dataVersion":  "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "data": [
    {
      "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
      "id": "urn:uuid:c51570e4-f8ed-4c18-bb3a-dfe51b2cc594",
      "type": "AssessmentEvent",
      "profile": "AssessmentProfile",
      "actor": {
        "id": "https://example.edu/users/554433",
        "type": "Person"
      },
      "action": "Started",
      "object": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
        "type": "Assessment",
        "name": "Quiz One",
        "dateToStartOn": "2016-11-14T05:00:00.000Z",
        "dateToSubmit": "2016-11-18T11:59:59.000Z",
        "maxAttempts": 2,
        "maxSubmits": 2,
        "maxScore": 25.0,
        "version": "1.0"
      },
      "generated": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
        "type": "Attempt",
        "assignee": "https://example.edu/users/554433",
        "assignable": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
        "count": 1,
        "dateCreated": "2016-11-15T10:15:00.000Z",
        "startedAtTime": "2016-11-15T10:15:00.000Z"
      },
      "eventTime": "2016-11-15T10:15:00.000Z",
      "edApp": {
        "id": "https://example.edu",
        "type": "SoftwareApplication",
        "version": "v2"
      },
      "group": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1",
        "type": "CourseSection",
        "courseNumber": "CPS 435-01",
        "academicSession": "Fall 2016"
      },
      "membership": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
        "type": "Membership",
        "member": "https://example.edu/users/554433",
        "organization": "https://example.edu/terms/201601/courses/7/sections/1",
        "roles": [ "Learner" ],
        "status": "Active",
        "dateCreated": "2016-08-01T06:00:00.000Z"
      },
      "session": {
        "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
        "type": "Session",
        "startedAtTime": "2016-11-15T10:00:00.000Z"
      }
    }
  ]
}
```

Figure 10  - Envelope: single event payload

``` json
{
  "sensor": "https://example.edu/sensors/1",
  "sendTime": "2016-11-15T11:05:01.000Z",
  "dataVersion": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "data": [
    {
      "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
      "id": "https://example.edu/users/554433",
      "type": "Person",
      "otherIdentifiers": [
        {
          "type": "SystemIdentifier",
          "identifier": "example.edu:71ee7e42-f6d2-414a-80db-b69ac2defd4",
          "identifierType": "LisSourcedId"
        },
        {
          "type": "SystemIdentifier",
          "identifier": "https://example.edu/users/554433",
          "identifierType": "LtiUserId",
          "source":  {
            "id": "https://example.edu",
            "type": "SoftwareApplication"
          }
        },
        {
          "type": "SystemIdentifier",
          "identifier": "jane@example.edu",
          "identifierType": "EmailAddress",
          "source": "https://example.edu"
        },
        {
          "type": "SystemIdentifier",
          "identifier": "4567",
          "identifierType": "SystemId",
          "extensions": {
            "com.examplePlatformVendor.identifier_type": "UserIdentifier"
          }
        }
      ],
      "dateCreated": "2016-08-01T06:00:00.000Z",
      "dateModified": "2016-09-02T11:30:00.000Z"
    },
    {
      "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1?ver=v1p0",
      "type": "Assessment",
      "name": "Quiz One",
      "items": [
        {
          "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/1",
          "type": "AssessmentItem"
        },
        {
          "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/2",
          "type": "AssessmentItem"
        },
        {
          "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3",
          "type": "AssessmentItem"
        }
      ],
      "dateCreated": "2016-08-01T06:00:00.000Z",
      "dateModified": "2016-09-02T11:30:00.000Z",
      "datePublished": "2016-08-15T09:30:00.000Z",
      "dateToActivate": "2016-08-16T05:00:00.000Z",
      "dateToShow": "2016-08-16T05:00:00.000Z",
      "dateToStartOn": "2016-08-16T05:00:00.000Z",
      "dateToSubmit": "2016-09-28T11:59:59.000Z",
      "maxAttempts": 2,
      "maxScore": 15.0,
      "maxSubmits": 2,
      "version": "1.0"
    },
    {
      "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
      "id": "https://example.edu",
      "type": "SoftwareApplication",
      "version": "v2"
    },
    {
      "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
      "id": "https://example.edu/terms/201601/courses/7/sections/1",
      "type": "CourseSection",
      "academicSession": "Fall 2016",
      "courseNumber": "CPS 435-01",
      "name": "CPS 435 Learning Analytics, Section 01",
      "otherIdentifiers": [
        {
          "type": "SystemIdentifier",
          "identifier": "example.edu:SI182-001-F16",
          "identifierType": "LisSourcedId"
        }
      ],
      "category": "seminar",
      "subOrganizationOf": {
        "id": "https://example.edu/terms/201601/courses/7",
        "type": "CourseOffering",
        "courseNumber": "CPS 435"
      },
      "dateCreated": "2016-08-01T06:00:00.000Z"
    },
    {
      "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
      "id": "urn:uuid:c51570e4-f8ed-4c18-bb3a-dfe51b2cc594",
      "type": "AssessmentEvent",
      "profile": "AssessmentProfile",
      "actor": "https://example.edu/users/554433",
      "action": "Started",
      "object": "https://example.edu/terms/201601/courses/7/sections/1/assess/1?ver=v1p0",
      "generated": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
        "type": "Attempt",
        "assignee": "https://example.edu/users/554433",
        "assignable": "https://example.edu/terms/201601/courses/7/sections/1/assess/1?ver=v1p0",
        "count": 1,
        "dateCreated": "2016-11-15T10:15:00.000Z",
        "startedAtTime": "2016-11-15T10:15:00.000Z"
      },
      "eventTime": "2016-11-15T10:15:00.000Z",
      "edApp": "https://example.edu",
      "group": "https://example.edu/terms/201601/courses/7/sections/1",
      "membership": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
        "type": "Membership",
        "member": "https://example.edu/users/554433",
        "organization": "https://example.edu/terms/201601/courses/7/sections/1",
        "roles": [ "Learner" ],
        "status": "Active",
        "dateCreated": "2016-08-01T06:00:00.000Z"
      },
      "session": {
        "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
        "type": "Session",
        "startedAtTime": "2016-11-15T10:00:00.000Z"
      }
    },
    {
      "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
      "id": "urn:uuid:dad88464-0c20-4a19-a1ba-ddf2f9c3ff33",
      "type": "AssessmentEvent",
      "profile": "AssessmentProfile",
      "actor": "https://example.edu/users/554433",
      "action": "Submitted",
      "object": "https://example.edu/terms/201601/courses/7/sections/1/assess/1?ver=v1p0",
      "generated": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
        "type": "Attempt",
        "assignee": "https://example.edu/users/554433",
        "assignable": "https://example.edu/terms/201601/courses/7/sections/1/assess/1?ver=v1p0",
        "count": 1,
        "dateCreated": "2016-11-15T10:15:00.000Z",
        "startedAtTime": "2016-11-15T10:15:00.000Z",
        "endedAtTime": "2016-11-15T10:55:12.000Z",
        "duration": "PT40M12S"
      },
      "eventTime": "2016-11-15T10:25:30.000Z",
      "edApp": "https://example.edu",
      "group": "https://example.edu/terms/201601/courses/7/sections/1",
      "membership": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
        "type": "Membership",
        "member": "https://example.edu/users/554433",
        "organization": "https://example.edu/terms/201601/courses/7/sections/1",
        "roles": ["Learner"],
        "status": "Active",
        "dateCreated": "2016-08-01T06:00:00.000Z"
      },
      "session": {
        "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
        "type": "Session",
        "startedAtTime": "2016-11-15T10:00:00.000Z"
      }
    },
    {
      "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
      "id": "urn:uuid:a50ca17f-5971-47bb-8fca-4e6e6879001d",
      "type": "GradeEvent",
      "profile": "GradingProfile",
      "actor": {
        "id": "https://example.edu/autograder",
        "type": "SoftwareApplication",
        "version": "v2"
      },
      "action": "Graded",
      "object": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
        "type": "Attempt",
        "assignee": "https://example.edu/users/554433",
        "assignable": "https://example.edu/terms/201601/courses/7/sections/1/assess/1?ver=v1p0",
        "count": 1,
        "dateCreated": "2016-11-15T10:15:00.000Z",
        "startedAtTime": "2016-11-15T10:15:00.000Z",
        "endedAtTime": "2016-11-15T10:55:12.000Z",
        "duration": "PT40M12S"
      },
      "eventTime": "2016-11-15T10:57:06.000Z",
      "edApp": "https://example.edu",
      "generated": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1/scores/1",
        "type": "Score",
        "attempt": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
        "maxScore": 15.0,
        "scoreGiven": 10.0,
        "scoredBy": "https://example.edu/autograder",
        "comment": "auto-graded exam",
        "dateCreated": "2016-11-15T10:56:00.000Z"
      },
      "group": "https://example.edu/terms/201601/courses/7/sections/1"
    }
  ]
}
```

Figure 11  - Envelope: mixed payload

### 5.4 HTTP Requests

A Caliper [Sensor](#the-sensor-api) *MUST* be capable of transmitting Caliper data successfully to a Caliper [Endpoint](#endpoint). Communication with an [Endpoint](#endpoint) is limited to message exchanges using the Hypertext Transport Protocol (HTTP) with the connection encrypted with Transport Layer Security (TLS). See the [1EdTech Security Framework](https://www.imsglobal.org/spec/security/v1p0/#transport-security) for more information on complete security practices.

Each message request *MUST* consist of a single JSON representation of a Caliper [Envelope](#envelope). Messages *MUST* be sent using the POST request method. The HTTP `Host` and `Content-Type` request header fields *MUST* be set.

The Caliper endpoint also provides configuration information if a GET request is sent. This is explained in the [Configuration Information](#configuration-information) section.

A [Sensor](#the-sensor-api) *SHOULD* also set the `Authorization` request header field using the "Bearer" authentication scheme described in \[[RFC6750](#bib-rfc6750 "The OAuth 2.0 Authorization Framework: Bearer Token Usage")\], [Section 2.1](https://tools.ietf.org/html/rfc6750#section-2). The `b64token` authorization credential sent by a [Sensor](#the-sensor-api) *MUST* be one the [Endpoint](#endpoint) can validate although the credential *MAY* be opaque to the emitting [Sensor](#the-sensor-api) itself.

| Request Header | Description | Disposition |
|----|----|----|
| Authorization | Set the string value to a bearer token using the "Bearer" authentication scheme described in \[[RFC6750](#bib-rfc6750 "The OAuth 2.0 Authorization Framework: Bearer Token Usage")\], [Section 2.1](https://tools.ietf.org/html/rfc6750#section-2) (e.g., Authorization: Bearer \<token value\>). | Recommended |
| Content-Type | Set the string value to the IANA media type "application/json". | Required |
| Host | Set the string value to the Internet host and port number of the resource being requested. | Required |

## 6. Endpoint

A Caliper [Endpoint](#endpoint) *MUST* be capable of receiving Caliper data sent over HTTP by a Caliper [Sensor](#the-sensor-api) using the standard POST request method. The connection *MUST* be secured with Transport Layer Security (TLS) and a valid TLS certificate provided. The [Endpoint](#endpoint) *MUST* be capable of accessing standard HTTP request headers and support message authentication that utilizes the HTTP `Authorization` request header "Bearer" authentication scheme as described in \[[RFC6750](#bib-rfc6750 "The OAuth 2.0 Authorization Framework: Bearer Token Usage")\], [Section 2.1](https://tools.ietf.org/html/rfc6750#section-2).

### 6.1 HTTP Responses

Following receipt of a [Sensor](#the-sensor-api) HTTP request message, the [Endpoint](#endpoint) *MUST* reply with an HTTP response message. The response will include a three-digit status code indicating whether or not the [Endpoint](#endpoint) was able to understand and satisfy the request, as defined by \[[RFC7231](#bib-rfc7231 "Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content")\].

When signalling to a [Sensor](#the-sensor-api) that the endpoint has successfully received the request message, the [Endpoint](#endpoint) *MUST* reply with a `2xx` class status code. By best practice, the [Endpoint](#endpoint) *SHOULD* use the `200 OK` response but might instead choose to send a `201 Created` (to indicate successful receipt of the message and creation of a new resource) or a `202 Accepted` (to indicate successful receipt of the message and queueing for further processing). By best practice, the [Endpoint](#endpoint) *SHOULD* send back successful responses with an empty body.

An [Endpoint](#endpoint) *MAY* send back responses other than those with `2xx` class indicating success; if so, it *MUST* adhere to these response status codes for these specific cases (for other cases, the [Endpoint](#endpoint) may offer other responses):

- If the request message has no enclosing Caliper [Envelope](#envelope), reply with a `400 Bad Request` status code.
- If the request message's Caliper [Envelope](#envelope) is malformed (for example, missing fields required by the Envelop's version), reply with a `400 Bad Request` status code.
- If the [Sensor](#the-sensor-api) sends an unauthorized request, or the [Endpoint](#endpoint) is unable to validate the authorization, or the [Endpoint](#endpoint) cannot determine that the [Sensor](#the-sensor-api) has sufficient privilege to send such a message, reply with a `401 Unauthorized`.
- If the request message has a content-type other than `application/json`, reply with a `415 Unsupported Media Type`.
- If the [Endpoint](#endpoint) cannot support the version of Caliper data indicated by the Caliper [Envelope](#envelope)'s `dataVersion` field, reply with a `422 Unprocessable Entity` status code.

The [Endpoint](#endpoint) *MAY* respond to [Sensor](#the-sensor-api) messages with other standard HTTP status codes to indicate result dispositions that vary from the cases described above. The [Endpoint](#endpoint) *MAY* also communicate more detailed information about problem states, using the standard method for reporting problem details described in \[[RFC7807](#bib-rfc7807 "Problem Details for HTTP APIs")\].

Caliper [Endpoint](#endpoint) implementers should bear in mind that some Caliper [Sensor](#the-sensor-api) implementations may lack sophisticated error handling.

### 6.2 Configuration Information

Before sending Caliper data, a [Sensor](#the-sensor-api) *MAY* choose to check the current status of an [Endpoint](#endpoint) using the standard GET request method, with the same restrictions on transport security and authorization as enforced when sending Caliper data.

- If an [Endpoint](#endpoint) receives this request alongside appropriate authorization, it *MUST* respond with a `200 OK` status code. The body of a successful response *MUST* contain its configuration parameters in a JSON data structure.
- If the [Sensor](#the-sensor-api) sends a message without an `Authorization` request header of the *RECOMMENDED* form or sends a token credential that the [Endpoint](#endpoint) is unable to either validate or determine has sufficient privileges to submit Caliper data, the [Endpoint](#endpoint) *SHOULD* reply with a `401 Unauthorized` response.

A [Sensor](#the-sensor-api) sending a ping request *SHOULD* interpret any status code besides `200 OK` or `401 Unauthorized` as the [Endpoint](#endpoint) indicating that its service is currently unavailable.

The properties of an Endpoint configuration are listed below. Each property *MUST* be included no more than once. No custom properties are permitted.

| Property | Type | Description | Disposition |
|----|----|----|----|
| caliperMaximumPayloadSize | integer | Size (in kilobytes) of the maximum payload the [Endpoint](#endpoint) can accept in a single POST request. | Optional |
| caliperSupportedVersions | array | List of IRIs identifying the Caliper version(s) the [Endpoint](#endpoint) supports. A [Sensor](#the-sensor-api) *MUST* ensure that the Caliper data they send to the [Endpoint](#endpoint) is based on one of the Caliper [JSON-LD](#jsonldDef) context document versions found in this list. By best practice, tools should (if able) choose to use the most modern supported version in this list. | Required |
| caliperSupportedExtensions | Object | Key-value map of additional information that the [Endpoint](#endpoint) chooses to provide. | Optional |

``` json
{
  "caliperMaximumPayloadSize": 512,
  "caliperSupportedVersions": [
    "http://purl.imsglobal.org/ctx/caliper/v1p1",
    "http://purl.imsglobal.org/ctx/caliper/v1p2"
  ],
  "caliperSupportedExtensions": {
    "endpointName": "Example Endpoint",
    "endpointVersion": "1.3.0"
  }
}
```

Figure 12 Endpoint configuration example

### 6.3 String Lengths and Storage

Certain Caliper data properties are expressed as strings of variable length. [JSON-LD](#jsonldDef) also defines a set of processing algorithms for transforming [JSON-LD](#jsonldDef) documents in ways that can change the length of keys and values that are expressed as [IRIs](#iriDef), compact [IRIs](#iriDef) or [Terms](#termDef). Many implementers will choose to store each incoming [Event](#event) and [Entity](#entity) *[describe](#describeDef)* received as a [JSON-LD](#jsonldDef) document or as a graph data structure consisting of nodes, edges and properties. Others may opt to normalize or "flatten" some or all of the nested JSON objects that comprise a Caliper [Event](#event) or [Entity](#entity). If the chosen persistence strategy involves normalizing Caliper semi-structured data, care should be taken to ensure that strings of character data can be stored without truncation.

## A. Events

See the [Event section](#Event) for more details.

### A.1 AnnotationEvent

![AnnotationEvent Highlighted image](/sites/default/files/specs/images/caliper/1p2/caliper-annotation_event_highlighted-v2.png)

A Caliper `AnnotationEvent` models the annotating of digital content. The resulting [Annotation](#Annotation) is also described and is subtyped for greater type specificity.

IRI  
<http://purl.imsglobal.org/caliper/AnnotationEvent>

Term  
AnnotationEvent

Supertype  
[Event](#Event)

Properties  
The `AnnotationEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *AnnotationEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the `action`. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [Bookmarked](#action-bookmarked), [Highlighted](#action-highlighted), [Shared](#action-shared), and [Tagged](#action-tagged) actions only. | Required |
| object | [DigitalResource](#digitalresource) \| [IRI](#iriDef) | The annotated [DigitalResource](#digitalresource) that constitutes the `object` of the interaction. The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |
| target | [Frame](#Frame) \| [IRI](#iriDef) | A [Frame](#Frame) that represents a particular segment or location within the `object`. The `target` value *MUST* be expressed either as an object or as a string corresponding to the target entity's [IRI](#iriDef). | Optional |
| generated | [Annotation](#Annotation) \| [IRI](#iriDef) | The `generated` [Annotation](#Annotation) or a subtype. The `generated` value *MUST* be expressed either as an object or as a string corresponding to the generated entity's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:d4618c23-d612-4709-8d9a-478d87808067",
  "type": "AnnotationEvent",
  "profile": "AnnotationProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Bookmarked",
  "object": {
    "id": "https://example.com/#/texts/imscaliperimplguide/cfi/6/10!/4/2/2/2@0:0",
    "type": "Page",
    "name": "1EdTech Caliper Implementation Guide, pg 5",
    "version": "1.1"
  },
  "generated": {
    "id": "https://example.com/users/554433/texts/imscaliperimplguide/bookmarks/1",
    "type": "BookmarkAnnotation",
    "annotator": "https://example.edu/users/554433",
    "annotated": "https://example.com/#/texts/imscaliperimplguide/cfi/6/10!/4/2/2/2@0:0",
    "bookmarkNotes": "Caliper profiles model discrete learning activities or supporting activities that facilitate learning.",
    "dateCreated": "2016-11-15T10:15:00.000Z"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": {
    "id": "https://example.com/reader",
    "type": "SoftwareApplication",
    "name": "ePub Reader",
    "version": "1.2.3"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.com/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 13  - AnnotationEvent (Bookmarked) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:0067a052-9bb4-4b49-9d1a-87cd43da488a",
  "type": "AnnotationEvent",
  "profile": "AnnotationProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Highlighted",
  "object": {
    "id": "https://example.com/#/texts/imscaliperimplguide",
    "type": "Document",
    "name": "1EdTech Caliper Implementation Guide",
    "dateCreated": "2016-10-01T06:00:00.000Z",
    "version": "1.1"
  },
  "generated": {
    "id": "https://example.com/users/554433/texts/imscaliperimplguide/highlights?start=2300&end=2370",
    "type": "HighlightAnnotation",
    "annotator": "https://example.edu/users/554433",
    "annotated": "https://example.com/#/texts/imscaliperimplguide",
    "selection": {
      "type": "TextPositionSelector",
      "start": 2300,
      "end": 2370
    },
    "selectionText": "ISO 8601 formatted date and time expressed with millisecond precision.",
    "dateCreated": "2016-11-15T10:15:00.000Z"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": {
    "id": "https://example.com/reader",
    "type": "SoftwareApplication",
    "name": "ePub Reader",
    "version": "1.2.3"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.com/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 14  - AnnotationEvent (Highlighted) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:3bdab9e6-11cd-4a0f-9d09-8e363994176b",
  "type": "AnnotationEvent",
  "profile": "AnnotationProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Shared",
  "object": {
    "id": "https://example.com/#/texts/imscaliperimplguide",
    "type": "Document",
    "name": "1EdTech Caliper Implementation Guide",
    "version": "1.1"
  },
  "generated": {
    "id": "https://example.com/users/554433/texts/imscaliperimplguide/shares/1",
    "type": "SharedAnnotation",
    "annotator": "https://example.edu/users/554433",
    "annotated": "https://example.com/#/texts/imscaliperimplguide",
    "withAgents": [
      {
        "id": "https://example.edu/users/657585",
        "type": "Person"
      },
      {
        "id": "https://example.edu/users/667788",
        "type": "Person"
      }
    ],
    "dateCreated": "2016-11-15T10:15:00.000Z"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": {
    "id": "https://example.com/reader",
    "type": "SoftwareApplication",
    "name": "ePub Reader",
    "version": "1.2.3"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.com/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 15  - AnnotationEvent (Shared) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:b2009c63-2659-4cd2-b71e-6e03c498f02b",
  "type": "AnnotationEvent",
  "profile": "AnnotationProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Tagged",
  "object": {
    "id": "https://example.com/#/texts/imscaliperimplguide/cfi/6/10!/4/2/2/2@0:0",
    "type": "Page",
    "name": "1EdTech Caliper Implementation Guide, pg 5",
    "version": "1.1"
  },
  "generated": {
    "id": "https://example.com/users/554433/texts/imscaliperimplguide/tags/3",
    "type": "TagAnnotation",
    "annotator": "https://example.edu/users/554433",
    "annotated": "https://example.com/#/texts/imscaliperimplguide/cfi/6/10!/4/2/2/2@0:0",
    "tags": [ "profile", "event", "entity" ],
    "dateCreated": "2016-11-15T10:15:00.000Z"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": {
    "id": "https://example.com/reader",
    "type": "SoftwareApplication",
    "name": "ePub Reader",
    "version": "1.2.3"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.com/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 16  - AnnotationEvent (Tagged) JSON-LD

### A.2 AssessmentEvent

![AssessmentEvent Started image](/sites/default/files/specs/images/caliper/1p2/caliper-assessment_event_started-v2.png)

A Caliper [AssessmentEvent](#assessmentevent) models learner interactions with assessments instruments such as online tests or quizzes.

IRI  
<http://purl.imsglobal.org/caliper/AssessmentEvent>

Term  
AssessmentEvent

Supertype  
[Event](#Event)

Properties  
The `AssessmentEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *AssessmentEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the `action`. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [Started](#action-started), [Paused](#action-paused), [Resumed](#action-resumed), [Restarted](#action-restarted), [Reset](#action-reset), and [Submitted](#action-submitted) actions only. | Required |
| object | [Assessment](#Assessment) \| [IRI](#iriDef) | The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |
| generated | [Attempt](#Attempt) \| [IRI](#iriDef) | The `generated` value *MUST* be expressed either as an object or as a string corresponding to the generated entity's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:27734504-068d-4596-861c-2315be33a2a2",
  "type": "AssessmentEvent",
  "profile": "AssessmentProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Started",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
    "type": "Assessment",
    "name": "Quiz One",
    "dateToStartOn": "2016-11-14T05:00:00.000Z",
    "dateToSubmit": "2016-11-18T11:59:59.000Z",
    "maxAttempts": 2,
    "maxSubmits": 2,
    "maxScore": 25.0,
    "version": "1.0"
  },
  "generated": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": "https://example.edu/users/554433",
    "assignable": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
    "count": 1,
    "dateCreated": "2016-11-15T10:15:00.000Z",
    "startedAtTime": "2016-11-15T10:15:00.000Z"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": {
    "id": "https://example.edu",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 17  - AssessmentEvent (Started) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:dad88464-0c20-4a19-a1ba-ddf2f9c3ff33",
  "type": "AssessmentEvent",
  "profile": "AssessmentProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Submitted",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
    "type": "Assessment",
    "name": "Quiz One",
    "dateToStartOn": "2016-11-14T05:00:00.000Z",
    "dateToSubmit": "2016-11-18T11:59:59.000Z",
    "maxAttempts": 2,
    "maxSubmits": 2,
    "maxScore": 25.0,
    "version": "1.0"
  },
  "generated": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": "https://example.edu/users/554433",
    "assignable": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
    "count": 1,
    "dateCreated": "2016-11-15T10:15:00.000Z",
    "startedAtTime": "2016-11-15T10:15:00.000Z",
    "endedAtTime": "2016-11-15T10:25:30.000Z",
    "duration": "PT10M30S"
  },
  "eventTime": "2016-11-15T10:25:30.000Z",
  "edApp": {
    "id": "https://example.edu",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 18  - AssessmentEvent (Submitted) JSON-LD

### A.3 AssessmentItemEvent

![AssessmentItemEvent Started image](/sites/default/files/specs/images/caliper/1p2/caliper-assessmentitem_event_started-v2.png)

A Caliper `AssessmentItemEvent` models a learner's interaction with an individual [AssessmentItem](#assessmentitem).

IRI  
<http://purl.imsglobal.org/caliper/AssessmentItemEvent>

Term  
AssessmentItemEvent

Supertype  
[Event](#Event)

Properties  
The `AssessmentItemEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *AssessmentItemEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the `action`. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [Started](#action-started), [Skipped](#action-skipped), and [Completed](#action-completed) actions only. | Required |
| object | [AssessmentItem](#assessmentitem) \| [IRI](#iriDef) | The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |
| generated | [Response](#Response) \| [IRI](#iriDef) | For a [completed](#action-completed) action a `generated` [Response](#Response) or a subtype. The `generated` value *MUST* be expressed either as an object or as a string corresponding to the generated entity's [IRI](#iriDef). | Optional |
| referrer | [AssessmentItem](#assessmentitem) \| [IRI](#iriDef) | The previous [AssessmentItem](#assessmentitem) attempted *MAY* be specified as the `referrer`. The `referrer` value *MUST* be expressed either as an object or as a string corresponding to the referrer's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:e5891791-3d27-4df1-a272-091806a43dfb",
  "type": "AssessmentItemEvent",
  "profile": "AssessmentProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Completed",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3",
    "type": "AssessmentItem",
    "name": "Assessment Item 3",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
      "type": "Assessment"
    },
    "dateToStartOn": "2016-11-14T05:00:00.000Z",
    "dateToSubmit": "2016-11-18T11:59:59.000Z",
    "maxAttempts": 2,
    "maxSubmits": 2,
    "maxScore": 1.0,
    "isTimeDependent": false,
    "version": "1.0"
  },
  "generated": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3/users/554433/responses/1",
    "type": "FillinBlankResponse",
    "attempt": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3/users/554433/attempts/1",
      "type": "Attempt",
      "assignee": "https://example.edu/users/554433",
      "assignable": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3",
        "type": "AssessmentItem",
        "name": "Assessment Item 3",
        "isPartOf": {
          "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
          "type": "Assessment"
        }
      },
      "isPartOf": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
      "count": 1,
      "dateCreated": "2016-11-15T10:15:02.000Z",
      "startedAtTime": "2016-11-15T10:15:02.000Z",
      "endedAtTime": "2016-11-15T10:15:12.000Z"
    },
    "dateCreated": "2016-11-15T10:15:12.000Z",
    "startedAtTime": "2016-11-15T10:15:02.000Z",
    "endedAtTime": "2016-11-15T10:15:12.000Z",
    "values": ["subject", "object", "predicate"]
  },
  "eventTime": "2016-11-15T10:15:12.000Z",
  "edApp": {
    "id": "https://example.edu",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [
      "Learner"
    ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 19  - AssessmentItemEvent (Completed) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:04e27704-73bf-4d3c-912c-1b2da40aef8f",
  "type": "AssessmentItemEvent",
  "profile": "AssessmentProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Skipped",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/2",
    "type": "AssessmentItem",
    "name": "Assessment Item 2",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
      "type": "Assessment"
    },
    "dateToStartOn": "2016-11-14T05:00:00.000Z",
    "dateToSubmit": "2016-11-18T11:59:59.000Z",
    "maxAttempts": 2,
    "maxSubmits": 2,
    "maxScore": 1.0,
    "isTimeDependent": false,
    "version": "1.0"
  },
  "eventTime": "2016-11-15T10:14:30.000Z",
  "edApp": {
    "id": "https://example.edu",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 20  - AssessmentItemEvent (Skipped) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:1b557176-ba67-4624-b060-6bee670a3d8e",
  "type": "AssessmentItemEvent",
  "profile": "AssessmentProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Started",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3",
    "type": "AssessmentItem",
    "name": "Assessment Item 3",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
      "type": "Assessment"
    },
    "dateToStartOn": "2016-11-14T05:00:00.000Z",
    "dateToSubmit": "2016-11-18T11:59:59.000Z",
    "maxAttempts": 2,
    "maxSubmits": 2,
    "maxScore": 1.0,
    "isTimeDependent": false,
    "version": "1.0"
  },
  "generated": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": "https://example.edu/users/554433",
    "assignable": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
      "type": "Attempt"
    },
    "count": 1,
    "dateCreated": "2016-11-15T10:15:00.000Z",
    "startedAtTime": "2016-11-15T10:15:00.000Z"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": {
    "id": "https://example.edu",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 21  - AssessmentItemEvent (Started) JSON-LD

### A.4 AssignableEvent

![AssignableEvent Activated image](/sites/default/files/specs/images/caliper/1p2/caliper-assignable_event_activated-v2.png)

A Caliper `AssignableEvent` models activities associated with the assignment of digital content assigned to a learner for completion.

IRI  
<http://purl.imsglobal.org/caliper/AssignableEvent>

Term  
AssignableEvent

Supertype  
[Event](#Event)

Properties  
The `AssignableEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *AssignableEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the `action`. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [Activated](#action-activated), [Deactivated](#action-deactivated), [Started](#action-started), [Completed](#action-completed), [Submitted](#action-submitted), and [Reviewed](#action-reviewed) actions only. | Required |
| object | [AssignableDigitalResource](#assignabledigitalresource) \| [IRI](#iriDef) | The [AssignableDigitalResource](#assignabledigitalresource) that constitutes the `object` of the interaction. The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |
| target | [Frame](#Frame) \| [IRI](#iriDef) | A [Frame](#Frame) that represents a particular segment or location within the `object`. The `target` value *MUST* be expressed either as an object or as a string corresponding to the target entity's [IRI](#iriDef). | Optional |
| generated | [Attempt](#Attempt) \| [IRI](#iriDef) | For [Started](#action-started), [Completed](#action-completed) and [Reviewed](#action-reviewed) actions, the actor's [Attempt](#Attempt) *SHOULD* be specified. The `generated` value *MUST* be expressed either as an object or as a string corresponding to the generated entity's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:2635b9dd-0061-4059-ac61-2718ab366f75",
  "type": "AssignableEvent",
  "profile": "AssignableProfile",
  "actor": {
    "id": "https://example.edu/users/112233",
    "type": "Person"
  },
  "action": "Activated",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
    "type": "Assessment",
    "name": "Quiz One",
    "dateCreated": "2016-08-01T06:00:00.000Z",
    "dateModified": "2016-09-02T11:30:00.000Z",
    "datePublished": "2016-11-12T10:10:00.000Z",
    "dateToActivate": "2016-11-12T10:15:00.000Z",
    "dateToStartOn": "2016-11-14T05:00:00.000Z",
    "dateToSubmit": "2016-11-18T11:59:59.000Z",
    "maxAttempts": 2,
    "maxSubmits": 2,
    "maxScore": 25.0,
    "version": "1.0"
  },
  "eventTime": "2016-11-12T10:15:00.000Z",
  "edApp": {
    "id": "https://example.edu",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/112233",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Instructor" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/f095bbd391ea4a5dd639724a40b606e98a631823",
    "type": "Session",
    "startedAtTime": "2016-11-12T10:00:00.000Z"
  }
}
```

Figure 22  - AssignableEvent (Activated) JSON-LD

### A.5 FeedbackEvent

![Feedback Event Ranked](/sites/default/files/specs/images/caliper/1p2/caliper-feedback_event_ranked-v1p2.png) ![Feedback Event Commented](/sites/default/files/specs/images/caliper/1p2/caliper-feedback_event_commented-v1p2.png)

A Caliper `FeedbackEvent` models a `Person` providing informal feedback on an [Entity](#Entity), typically a `DigitalResource` or another `Person`.

IRI  
<https://purl.imsglobal.org/caliper/FeedbackEvent>

Term  
FeedbackEvent

Supertype  
[Event](#Event)

Properties  
The `FeedbackEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *FeedbackEvent*. | Required |
| actor | [Person](#person) \| [IRI](#iriDef) | The `Person` who initiated the action. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's IRI. | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [Commented](#action-commented) and [Ranked](#action-ranked) actions only. | Required |
| object | [Entity](#entity) \| [IRI](#iriDef) | The [Entity](#Entity) that is the target of the feedback. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Required |
| target | [Frame](#Frame) \| [IRI](#iriDef) | If the `object` of the feedback is a particular segment of a `DigitalResource` use a `Frame` to mark its location. The `target` value *MUST* be expressed either as an object or as a string corresponding to the target entity’s IRI. | Optional |
| generated | [Rating](#Rating) \| [Comment](#Comment) \| [IRI](#iriDef) | The [Rating](#Rating) or [Comment](#Comment) entity that describes the feedback provided. If the action is [Ranked](#action-ranked) then the `generated` value *MUST* be expressed as a [Rating](#Rating). If the action is [Commented](#action-commented) then the `generated` value *MUST* be expressed as a [Comment](#Comment). The `generated` value *MUST* be expressed either as an object or as a string corresponding to the entity's IRI. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:0c81f804-62ee-4953-81c5-62d9579c4369",
  "type": "FeedbackEvent",
  "profile": "FeedbackProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Commented",
  "object": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
    "type": "DigitalResource",
    "name": "Course Syllabus",
    "mediaType": "application/pdf",
    "isPartOf": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
      "type": "DigitalResourceCollection",
      "name": "Course Assets",
      "isPartOf": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1",
        "type": "CourseSection"
      }
    },
    "dateCreated": "2018-08-02T11:32:00.000Z"
  },
  "generated": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/assess/1/items/6/users/665544/responses/1/comment/1",
    "type": "Comment",
    "commenter": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "commentedOn": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
      "type": "DigitalResource",
      "name": "Course Syllabus",
      "mediaType": "application/pdf",
      "isPartOf": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
        "type": "DigitalResourceCollection",
        "name": "Course Assets",
        "isPartOf": {
          "id": "https://example.edu/terms/201801/courses/7/sections/1",
          "type": "CourseSection"
        }
      },
      "dateCreated": "2018-08-02T11:32:00.000Z"
    },
    "value": "I like what you did here but you need to improve on...",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "eventTime": "2018-11-15T10:05:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2018-11-15T10:00:00.000Z"
  }
}
```

Figure 23  - FeedbackEvent (Commented) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:a502e4fc-24c1-11e9-ab14-d663bd873d93",
  "type": "FeedbackEvent",
  "profile": "FeedbackProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Ranked",
  "object": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
    "type": "DigitalResource",
    "name": "Course Syllabus",
    "mediaType": "application/pdf",
    "isPartOf": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
      "type": "DigitalResourceCollection",
      "name": "Course Assets",
      "isPartOf": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1",
        "type": "CourseSection"
      }
    },
    "dateCreated": "2018-08-02T11:32:00.000Z"
  },
  "generated": {
    "id": "https://example.edu/users/554433/rating/1",
    "type": "Rating",
    "rater": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "rated": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
      "type": "DigitalResource",
      "name": "Course Syllabus",
      "mediaType": "application/pdf",
      "isPartOf": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
        "type": "DigitalResourceCollection",
        "name": "Course Assets",
        "isPartOf": {
          "id": "https://example.edu/terms/201801/courses/7/sections/1",
          "type": "CourseSection"
        }
      },
      "dateCreated": "2018-08-02T11:32:00.000Z"
    },
    "question": {
      "id": "https://example.edu/question/2",
      "type": "RatingScaleQuestion",
      "questionPosed": "Do you agree with the opinion presented?",
      "scale": {
        "id": "https://example.edu/scale/2",
        "type": "LikertScale",
        "scalePoints": 4,
        "itemLabels": ["Strongly Disagree", "Disagree", "Agree", "Strongly Agree"],
        "itemValues": ["-2", "-1", "1", "2"]
      }
    },
    "selections": ["1"],
    "ratingComment": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/assess/1/items/6/users/665544/responses/1/comment/1",
      "type": "Comment",
      "commenter": {
        "id": "https://example.edu/users/554433",
        "type": "Person"
      },
      "commentedOn": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
        "type": "DigitalResource",
        "name": "Course Syllabus",
        "mediaType": "application/pdf",
        "isPartOf": {
          "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
          "type": "DigitalResourceCollection",
          "name": "Course Assets",
          "isPartOf": {
            "id": "https://example.edu/terms/201801/courses/7/sections/1",
            "type": "CourseSection"
          }
        },
        "dateCreated": "2018-08-02T11:32:00.000Z"
      },
      "value": "I like what you did here but you need to improve on...",
      "dateCreated": "2018-08-01T06:00:00.000Z"
    },
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "eventTime": "2018-11-15T10:05:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2018-11-15T10:00:00.000Z"
  }
}
```

Figure 24  - FeedbackEvent (Ranked) with Rating with LikertScale JSON-LD

### A.6 ForumEvent

![ForumEvent Subscribed image](/sites/default/files/specs/images/caliper/1p2/caliper-forum_event_subscribed-v2.png)

A Caliper `ForumEvent` models learners and others participating in online forum communities. Forums typically encompass one or more threads or topics to which members can subscribe, post messages, and reply to other messages if a threaded discussion is permitted.

IRI  
<http://purl.imsglobal.org/caliper/ForumEvent>

Term  
ForumEvent

Supertype  
[Event](#Event)

Properties  
The `ForumEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *ForumEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the `action`. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [Subscribed](#action-subscribed) and [Unsubscribed](#action-unsubscribed) actions only. | Required |
| object | [Forum](#Forum) \| [IRI](#iriDef) | The [Forum](#Forum) that comprises the `object` of this interaction. The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:a2f41f9c-d57d-4400-b3fe-716b9026334e",
  "type": "ForumEvent",
  "profile": "ForumProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Subscribed",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1",
    "type": "Forum",
    "name": "Caliper Forum",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1",
      "type": "CourseSection"
    },
    "dateCreated": "2016-09-14T11:00:00.000Z"
  },
  "eventTime": "2016-11-15T10:16:00.000Z",
  "edApp": {
    "id": "https://example.edu/forums",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 25  - ForumEvent (Subscribed Forum) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:a2f41f9c-d57d-4400-b3fe-716b9026334e",
  "type": "ForumEvent",
  "profile": "ForumProfile",
  "actor": "https://example.edu/users/554433",
  "action": "Subscribed",
  "object": "https://example.edu/terms/201801/courses/7/sections/1/forums/1",
  "eventTime": "2018-11-15T10:16:00.000Z",
  "edApp": "https://example.edu/forums",
  "group": "https://example.edu/terms/201801/courses/7/sections/1",
  "membership": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
  "session": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259"
}
```

Figure 26  - ForumEvent (Subscribed) Thinned JSON-LD

### A.7 GradeEvent

![GradeEvent Graded image](/sites/default/files/specs/images/caliper/1p2/caliper-grade_event_graded-v2.png)

A Caliper `GradeEvent` models scoring or grading activities performed by an [Agent](#Agent), typically a [Person](#Person) or a [SoftwareApplication](#softwareapplication).

IRI  
<http://purl.imsglobal.org/caliper/GradeEvent>

Term  
GradeEvent

Supertype  
[Event](#Event)

Properties  
The `GradeEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *GradeEvent*. | Required |
| actor | [Agent](#Agent) \| [IRI](#iriDef) | An [Agent](#Agent), typically [Person](#Person) or [SoftwareApplication](#softwareapplication), *MUST* be specified as the `actor`. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [Graded](#action-graded) action only. | Required |
| object | [Attempt](#Attempt) \| [IRI](#iriDef) | The completed [Attempt](#Attempt). The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |
| generated | [Score](#Score) \| [IRI](#iriDef) | The generated [Score](#Score) *SHOULD* be provided. The `generated` value *MUST* be expressed either as an object or as a string corresponding to the generated entity's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:a50ca17f-5971-47bb-8fca-4e6e6879001d",
  "type": "GradeEvent",
  "profile": "GradingProfile",
  "actor": {
    "id": "https://example.edu/autograder",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "action": "Graded",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "assignable": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
      "type": "Assessment"
    },
    "count": 1,
    "dateCreated": "2016-11-15T10:05:00.000Z",
    "startedAtTime": "2016-11-15T10:05:00.000Z",
    "endedAtTime": "2016-11-15T10:55:12.000Z",
    "duration": "PT50M12S"
  },
  "eventTime": "2016-11-15T10:57:06.000Z",
  "edApp": "https://example.edu",
  "generated": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1/scores/1",
    "type": "Score",
    "attempt": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
    "maxScore": 15.0,
    "scoreGiven": 10.0,
    "scoredBy": "https://example.edu/autograder",
    "comment": "auto-graded exam",
    "dateCreated": "2016-11-15T10:56:00.000Z"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  }
}
```

Figure 27  - GradeEvent (Graded Assessment) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:12c05c4e-253f-4073-9f29-5786f3ff3f36",
  "type": "GradeEvent",
  "profile": "GradingProfile",
  "actor": {
    "id": "https://example.edu/autograder",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "action": "Graded",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "assignable": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3",
      "type": "AssessmentItem",
      "name": "Assessment Item 3",
      "isPartOf": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
        "type": "Assessment"
      }
    },
    "isPartOf": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
    "count": 1,
    "dateCreated": "2016-11-15T10:15:02.000Z",
    "startedAtTime": "2016-11-15T10:15:02.000Z",
    "endedAtTime": "2016-11-15T10:15:12.000Z"
  },
  "eventTime": "2016-11-15T10:57:06.000Z",
  "edApp": "https://example.edu",
  "generated": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3/users/554433/attempts/1/scores/1",
    "type": "Score",
    "attempt": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
    "maxScore": 5.0,
    "scoreGiven": 5.0,
    "scoredBy": "https://example.edu/autograder",
    "comment": "auto-graded exam",
    "dateCreated": "2016-11-15T10:55:05.000Z"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  }
}
```

Figure 28  - GradeEvent (Graded AssessmentItem) JSON-LD

### A.8 MediaEvent

![MediaEvent Paused image](/sites/default/files/specs/images/caliper/1p2/caliper-media_event_paused-v2.png)

A Caliper `MediaEvent` models interactions between learners and rich content such as audio, images, and video.

IRI  
<http://purl.imsglobal.org/caliper/MediaEvent>

Term  
MediaEvent

Supertype  
[Event](#Event)

Properties  
The `MediaEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *MediaEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the `action`. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [Started](#action-started), [Ended](#action-ended), [Paused](#action-paused), [Resumed](#action-resumed), [Restarted](#action-restarted), [ForwardedTo](#action-forwardedTo), [JumpedTo](#action-jumpedTo), [ChangedResolution](#action-changedResolution), [ChangedSize](#action-changedSize), [ChangedSpeed](#action-changedSpeed), [ChangedVolume](#action-changedVolume), [EnabledClosedCaptioning](#action-enabledClosedCaptioning), [DisabledClosedCaptioning](#action-disabledClosedCaptioning), [EnteredFullScreen](#action-enteredFullScreen), [ExitedFullScreen](#action-exitedFullScreen), [Muted](#action-muted), [Unmuted](#action-unmuted), [OpenedPopout](#action-openedPopout), and [ClosedPopout](#action-closedPopout) actions only. | Required |
| object | [MediaObject](#mediaobject) \| [IRI](#iriDef) | The [MediaObject](#mediaobject) or a subtype that constitutes the `object` of the interaction. The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |
| target | [MediaLocation](#medialocation) \| [IRI](#iriDef) | If the `MediaEvent` `object` is an [AudioObject](#audioobject) or [VideoObject](#videoobject), a [MediaLocation](#medialocation) *SHOULD* be specified in order to provide the `currentTime` in the audio or video stream that marks the action. If the `currentTime` is specified, the value *MUST* be an ISO 8601 formatted duration, e.g., "PT30M54S". The `target` value *MUST* be expressed either as an object or as a string corresponding to the target entity's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:956b4a02-8de0-4991-b8c5-b6eebb6b4cab",
  "type": "MediaEvent",
  "profile": "MediaProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Paused",
  "object": {
    "id": "https://example.edu/UQVK-dsU7-Y",
    "type": "VideoObject",
    "name": "Information and Welcome",
    "mediaType": "video/ogg",
    "duration": "PT20M20S"
  },
  "target": {
    "id": "https://example.edu/UQVK-dsU7-Y?t=321",
    "type": "MediaLocation",
    "currentTime": "PT05M21S"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": "https://example.edu/player",
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 29  - MediaEvent (Paused) JSON-LD

### A.9 MessageEvent

![MessageEvent Posted image](/sites/default/files/specs/images/caliper/1p2/caliper-message_event_posted-v2.png)

A Caliper `MessageEvent` describes a [Person](#Person) posting a [Message](#Message) or marking a post as either read or unread.

IRI  
<http://purl.imsglobal.org/caliper/MessageEvent>

Term  
MessageEvent

Supertype  
[Event](#Event)

Properties  
The `MessageEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *MessageEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the `action`. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [MarkedAsRead](#action-markedAsRead), [MarkedAsUnRead](#markedasunread), and [Posted](#action-posted) actions only. | Required |
| object | [Message](#Message) \| [IRI](#iriDef) | The [Message](#Message) that constitutes the `object` of the interaction. If the `object` represents a [Message](#Message) posted in reply to a previous post, the prior post prompting the [Message](#Message) *SHOULD* be referenced using the [Message](#Message) `replyTo` property. The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:0d015a85-abf5-49ee-abb1-46dbd57fe64e",
  "type": "MessageEvent",
  "profile": "ForumProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Posted",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2/topics/1/messages/2",
    "type": "Message",
    "creators": [
      {
        "id": "https://example.edu/users/554433",
        "type": "Person"
      }
    ],
    "body": "Are the Caliper Sensor reference implementations production-ready?",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2/topics/1",
      "type": "Thread",
      "name": "Caliper Adoption",
      "isPartOf": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2",
        "type": "Forum",
        "name": "Caliper Forum"
      }
    },
    "dateCreated": "2016-11-15T10:15:00.000Z"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": {
    "id": "https://example.edu/forums",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 30  - MessageEvent (Posted Message) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:aed54386-a3fb-45ff-90f9-a35d3daaf031",
  "type": "MessageEvent",
  "profile": "ForumProfile",
  "actor": {
    "id": "https://example.edu/users/778899",
    "type": "Person"
  },
  "action": "Posted",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2/topics/1/messages/3",
    "type": "Message",
    "creators": [
      {
        "id": "https://example.edu/users/778899",
        "type": "Person"
      }
    ],
    "replyTo": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2/topics/1/messages/2",
      "type": "Message"
    },
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2/topics/1",
      "type": "Thread",
      "isPartOf": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2",
        "type": "Forum"
      }
    },
    "dateCreated": "2016-11-15T10:15:30.000Z"
  },
  "eventTime": "2016-11-15T10:15:30.000Z",
  "edApp": {
    "id": "https://example.edu/forums",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/778899",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1d6fa9adf16f4892650e4305f6cf16610905cd50",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:12:00.000Z"
  }
}
```

Figure 31  - MessageEvent (Posted Message with ReplyTo) JSON-LD

### A.10 NavigationEvent

![NavigationEvent](/sites/default/files/specs/images/caliper/1p2/caliper-navigation_event_navigatedto-v2.png)

A Caliper `NavigationEvent` models an `actor` traversing a network of digital resources.

IRI  
<https://purl.imsglobal.org/caliper/NavigationEvent>

Term  
NavigationEvent

Supertype  
[Event](#event)

Properties  
`NavigationEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to *NavigationEvent*. | Required |
| actor | [Person](#person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the action. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's IRI. | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the actions: [NavigatedTo](#action-navigatedTo). | Required |
| object | [DigitalResource](#digitalresource) \| [SoftwareApplication](#softwareapplication) \| [IRI](#iriDef) | The [DigitalResource](#digitalresource) or [SoftwareApplication](#softwareapplication) to which the `actor` navigated. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Required |
| target | [DigitalResource](#digitalresource) \| [IRI](#iriDef) | The `DigitalResource` that represents the particular part or location of the `object` being navigated to. The `target` value *MUST* be expressed either as an object or as a string corresponding to the referrer's IRI. | Optional |
| referrer | [DigitalResource](#digitalresource) \| [SoftwareApplication](#softwareapplication) \| [IRI](#iriDef) | The `DigitalResource` or `SoftwareApplication` that constitutes the referring context. The `referrer` value *MUST* be expressed either as an object or as a string corresponding to the referrer's IRI. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:ff9ec22a-fc59-4ae1-ae8d-2c9463ee2f8f",
  "type": "NavigationEvent",
  "profile": "MediaProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "NavigatedTo",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/resources/2",
    "type": "DigitalResourceCollection",
    "name": "Video Collection",
    "keywords": ["collection", "videos"],
    "dateCreated": "2016-08-01T06:00:00.000Z",
    "dateModified": "2016-09-02T11:30:00.000Z"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "referrer": {
    "id": "https://example.edu/videos/1225",
    "type": "VideoObject",
    "mediaType": "video/ogg",
    "name": "Introduction to 1EdTech Caliper",
    "storageName": "caliper-intro.ogg",
    "dateCreated": "2016-08-01T06:00:00.000Z",
    "duration": "PT1H12M27S",
    "version": "1.1"
  },
  "target": {
    "id": "https://example.edu/videos/5629",
    "type": "VideoObject",
    "mediaType": "video/ogg",
    "name": "1EdTech Caliper Activity Profiles",
    "storageName": "caliper-activity-profiles.ogg",
    "dateCreated": "2016-08-01T06:00:00.000Z",
    "duration": "PT55M13S",
    "version": "1.1.1"
  },
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 32  - NavigationEvent (NavigatedTo DigitalResourceCollection) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:a9ea1cb9-3445-4f5a-b5e5-44630cc054a9",
  "type": "NavigationEvent",
  "profile": "SurveyProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "NavigatedTo",
  "object": {
    "id": "https://example.edu/surveys/100/questionnaires/30/items/2",
    "type": "QuestionnaireItem",
    "question": {
      "id": "https://example.edu/surveys/100/questionnaires/30/items/2/question",
      "type": "OpenEndedQuestion",
      "questionPosed": "What would you change about your course?"
    },
    "categories": ["teaching effectiveness", "Course structure"],
    "weight": 1.0
  },
  "eventTime": "2018-11-12T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/f095bbd391ea4a5dd639724a40b606e98a631823",
    "type": "Session",
    "startedAtTime": "2018-11-12T10:00:00.000Z"
  }
}
```

Figure 33  - NavigationEvent (NavigatedTo QuestionnaireItem) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:ff9ec22a-fc59-4ae1-ae8d-2c9463ee2f8f",
  "type": "NavigationEvent",
  "profile": "ReadingProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "NavigatedTo",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/pages/2",
    "type": "WebPage",
    "name": "Learning Analytics Specifications",
    "description": "Overview of Learning Analytics Specifications with particular emphasis on 1EdTech Caliper.",
    "dateCreated": "2016-08-01T09:00:00.000Z"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "referrer": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/pages/1",
    "type": "WebPage"
  },
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 34  - NavigationEvent (NavigatedTo WebPage) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:71657137-8e6e-44f8-8499-e1c3df6810d2",
  "type": "NavigationEvent",
  "profile": "ReadingProfile",
  "actor": "https://example.edu/users/554433",
  "action": "NavigatedTo",
  "object": "https://example.edu/terms/201601/courses/7/sections/1/pages/2",
  "eventTime": "2016-11-15T10:15:00.000Z",
  "referrer": "https://example.edu/terms/201601/courses/7/sections/1/pages/1",
  "edApp": "https://example.edu",
  "group": "https://example.edu/terms/201601/courses/7/sections/1",
  "membership": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
  "session": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259"
}
```

Figure 35  - NavigationEvent (NavigatedTo) Thinned JSON-LD

### A.11 QuestionnaireEvent

![QuestionnaireEvent](/sites/default/files/specs/images/caliper/1p2/caliper-questionnaire_event_started-v1p1-extension.png)

A Caliper `QuestionnaireEvent` models activities associated with respondents or raters starting and submitting a [Questionnaire](#Questionnaire).

IRI  
<https://purl.imsglobal.org/caliper/QuestionnaireEvent>

Term  
QuestionnaireEvent

Supertype  
[Event](#Event)

Properties  
`QuestionnaireEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to *QuestionnaireEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The `Person` who initiated the action. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's IRI. | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the actions: [Started](#action-started), or [Submitted](#action-submitted). | Required |
| object | [Questionnaire](#Questionnaire) \| [IRI](#iriDef) | The [Questionnaire](#Questionnaire) that the `actor` is taking. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:23995ed4-3c6b-11e9-b210-d663bd873d93",
  "type": "QuestionnaireEvent",
  "profile": "SurveyProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Started",
  "object": {
    "id": "https://example.edu/surveys/100/questionnaires/30",
    "type": "Questionnaire",
    "items": [
      {
        "id": "https://example.edu/surveys/100/questionnaires/30/items/1",
        "type": "QuestionnaireItem"
      },
      {
        "id": "https://example.edu/surveys/100/questionnaires/30/items/2",
        "type": "QuestionnaireItem"
      }
    ],
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "eventTime": "2018-11-12T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/f095bbd391ea4a5dd639724a40b606e98a631823",
    "type": "Session",
    "startedAtTime": "2018-11-12T10:00:00.000Z"
  }
}
```

Figure 36  - QuestionnaireEvent (Started) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:79f18ac2-3c6b-11e9-b210-d663bd873d93",
  "type": "QuestionnaireEvent",
  "profile": "SurveyProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Submitted",
  "object": {
    "id": "https://example.edu/surveys/100/questionnaires/30",
    "type": "Questionnaire",
    "items": [
      {
        "id": "https://example.edu/surveys/100/questionnaires/30/items/1",
        "type": "QuestionnaireItem"
      },
      {
        "id": "https://example.edu/surveys/100/questionnaires/30/items/2",
        "type": "QuestionnaireItem"
      }
    ],
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "eventTime": "2018-11-12T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/f095bbd391ea4a5dd639724a40b606e98a631823",
    "type": "Session",
    "startedAtTime": "2018-11-12T10:00:00.000Z"
  }
}
```

Figure 37  - QuestionnaireEvent (Submitted) JSON-LD

### A.12 QuestionnaireItemEvent

![QuestionnaireItemEvent](/sites/default/files/specs/images/caliper/1p2/caliper-questionnaireitem_event_submitted-v1p1-extension.png)

A Caliper `QuestionnaireItemEvent` models activities associated with respondents or raters starting, completing, or skipping a [QuestionnaireItem](#QuestionnaireItem).

IRI  
<https://purl.imsglobal.org/caliper/QuestionnaireItemEvent>

Term  
QuestionnaireItemEvent

Supertype  
[Event](#Event)

Properties  
`QuestionnaireItemEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to *QuestionnaireItemEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the action. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's IRI. | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the actions: [Started](#action-started), [Skipped](#action-skipped), or [Completed](#action-completed). | Required |
| object | [QuestionnaireItem](#QuestionnaireItem) \| [IRI](#iriDef) | The [QuestionnaireItem](#QuestionnaireItem) started, attempted, or skipped by the `actor`. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Required |
| generated | [Response](#Response) \| [IRI](#iriDef) | For a [Completed](#action-completed) action a generated [Response](#Response) *MAY* be referenced. The `generated` value *MUST* be expressed either as an object or as a string corresponding to the [Response](#Response) resource's IRI. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:590f1ff2-3c6d-11e9-b210-d663bd873d93",
  "type": "QuestionnaireItemEvent",
  "profile": "SurveyProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Completed",
  "object": {
    "id": "https://example.edu/surveys/100/questionnaires/30/items/2",
    "type": "QuestionnaireItem",
    "question": {
      "id": "https://example.edu/surveys/100/questionnaires/30/items/2/question",
      "type": "OpenEndedQuestion",
      "questionPosed": "What would you change about your course?"
    },
    "categories": ["teaching effectiveness", "Course structure"],
    "weight": 1.0
  },
  "generated": {
    "id": "https://example.edu/surveys/100/questionnaires/30/items/2/users/554433/responses/2",
    "type": "OpenEndedResponse",
    "value": "I feel that ...",
    "startedAtTime": "2018-08-01T05:55:48.000Z",
    "endedAtTime": "2018-08-01T06:00:00.000Z",
    "duration": "PT4M12S",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "eventTime": "2018-11-12T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/f095bbd391ea4a5dd639724a40b606e98a631823",
    "type": "Session",
    "startedAtTime": "2018-11-12T10:00:00.000Z"
  }
}
```

Figure 38  - QuestionnaireItemEvent (Completed OpenEndedQuestion) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:590f1ff2-3c6d-11e9-b210-d663bd873d93",
  "type": "QuestionnaireItemEvent",
  "profile": "SurveyProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Completed",
  "object": {
    "id": "https://example.edu/surveys/100/questionnaires/30/items/1",
    "type": "QuestionnaireItem",
    "question": {
      "id": "https://example.edu/surveys/100/questionnaires/30/items/1/question",
      "type": "RatingScaleQuestion",
      "questionPosed": "How satisfied are you with our services?",
      "scale": {
        "id": "https://example.edu/scale/2",
        "type": "LikertScale",
        "scalePoints": 4,
        "itemLabels": ["Strongly Disagree", "Disagree", "Agree", "Strongly Agree"],
        "itemValues": ["-2", "-1", "1", "2"]
      }
    },
    "categories": ["teaching effectiveness", "Course structure"],
    "weight": 1.0
  },
  "generated": {
    "id": "https://example.edu/surveys/100/questionnaires/30/items/1/users/554433/responses/1",
    "type": "RatingScaleResponse",
    "selections": ["Satisfied"],
    "startedAtTime": "2018-08-01T05:55:48.000Z",
    "endedAtTime": "2018-08-01T06:00:00.000Z",
    "duration": "PT4M12S",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "eventTime": "2018-11-12T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/f095bbd391ea4a5dd639724a40b606e98a631823",
    "type": "Session",
    "startedAtTime": "2018-11-12T10:00:00.000Z"
  }
}
```

Figure 39  - QuestionnaireItemEvent (Completed RatingScaleQuestion) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:23995ed4-3c6b-11e9-b210-d663bd873d93",
  "type": "QuestionnaireItemEvent",
  "profile": "SurveyProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Started",
  "object": {
    "id": "https://example.edu/surveys/100/questionnaires/30/items/1",
    "type": "QuestionnaireItem",
    "question": {
      "id": "https://example.edu/surveys/100/questionnaires/30/items/1/question",
      "type": "RatingScaleQuestion",
      "questionPosed": "How satisfied are you with our services?",
      "scale": {
        "id": "https://example.edu/scale/2",
        "type": "LikertScale",
        "scalePoints": 4,
        "itemLabels": ["Strongly Disagree", "Disagree", "Agree", "Strongly Agree"],
        "itemValues": ["-2", "-1", "1", "2"]
      }
    },
    "categories": ["teaching effectiveness", "Course structure"],
    "weight": 1.0
  },
  "eventTime": "2018-11-12T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/f095bbd391ea4a5dd639724a40b606e98a631823",
    "type": "Session",
    "startedAtTime": "2018-11-12T10:00:00.000Z"
  }
}
```

Figure 40  - QuestionnaireItemEvent (Started) JSON-LD

### A.13 ResourceManagementEvent

![ResourceManagementEvent](/sites/default/files/specs/images/caliper/1p2/caliper-resource_management_event_created-v1p2.png)

A Caliper `ResourceManagementEvent` models a `Person` managing an [Entity](#Entity).

IRI  
<https://purl.imsglobal.org/caliper/ResourceManagementEvent>

Term  
ResourceManagementEvent

Supertype  
[Event](#Event)

Properties  
The `ResourceManagementEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to *ResourceManagementEvent*. | Required |
| actor | [Person](#person) \| [IRI](#iriDef) | The `Person` who initiated the action. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's IRI. | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [Archived](#action-archived), [Copied](#action-copied), [Created](#action-created), [Deleted](#action-deleted), [Described](#action-described), [Downloaded](#action-downloaded), [Modified](#action-modified), [Printed](#action-printed), [Published](#action-published), [Restored](#action-restored), [Retrieved](#action-retrieved), [Saved](#action-saved), [Unpublished](#action-unpublished), and [Uploaded](#action-uploaded) actions only. | Required |
| object | [DigitalResource](#digitalresource) \| [IRI](#iriDef) | The `DigitalResource` that is being managed. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Required |
| generated | [DigitalResource](#digitalresource) \| [IRI](#iriDef) | The `DigitalResource` that was generated by the [Copied](#action-copied) action. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Required ([Copied](#action-copied) action only) |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:d3543a73-e307-4190-a755-5ce7b3187bc5",
  "type": "ResourceManagementEvent",
  "profile": "ResourceManagementProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Copied",
  "object": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
    "type": "DigitalResource",
    "name": "Course Syllabus",
    "mediaType": "application/pdf",
    "creators": [
      {
        "id": "https://example.edu/users/554433",
        "type": "Person"
      }
    ],
    "isPartOf": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
      "type": "DigitalResourceCollection",
      "name": "Course Assets",
      "isPartOf": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1",
        "type": "CourseSection"
      }
    },
    "dateCreated": "2018-08-02T11:32:00.000Z"
  },
  "generated": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus_copy.pdf",
    "type": "DigitalResource",
    "name": "Course Syllabus (copy)",
    "mediaType": "application/pdf",
    "creators": [
      {
        "id": "https://example.edu/users/554433",
        "type": "Person"
      }
    ],
    "isPartOf": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
      "type": "DigitalResourceCollection",
      "name": "Course Assets",
      "isPartOf": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1",
        "type": "CourseSection"
      }
    },
    "dateCreated": "2018-11-15T10:05:00.000Z"
  },
  "eventTime": "2018-11-15T10:05:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Instructor" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2018-11-15T10:00:00.000Z"
  }
}
```

Figure 41  - ResourceManagementEvent (Copied) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:0c81f804-62ee-4953-81c5-62d9579c4369",
  "type": "ResourceManagementEvent",
  "profile": "ResourceManagementProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Created",
  "object": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
    "type": "DigitalResource",
    "name": "Course Syllabus",
    "mediaType": "application/pdf",
    "creators": [
      {
        "id": "https://example.edu/users/554433",
        "type": "Person"
      }
    ],
    "isPartOf": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
      "type": "DigitalResourceCollection",
      "name": "Course Assets",
      "isPartOf": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1",
        "type": "CourseSection"
      }
    },
    "dateCreated": "2018-08-02T11:32:00.000Z"
  },
  "eventTime": "2018-11-15T10:05:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Instructor" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2018-11-15T10:00:00.000Z"
  }
}
```

Figure 42  - ResourceManagementEvent (Created) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:d3543a73-e307-4190-a755-5ce7b3187bc5",
  "type": "ResourceManagementEvent",
  "profile": "ResourceManagementProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Printed",
  "object": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
    "type": "DigitalResource",
    "name": "Course Syllabus",
    "mediaType": "application/pdf",
    "creators": [
      {
        "id": "https://example.edu/users/554433",
        "type": "Person"
      }
    ],
    "isPartOf": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
      "type": "DigitalResourceCollection",
      "name": "Course Assets",
      "isPartOf": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1",
        "type": "CourseSection"
      }
    },
    "dateCreated": "2018-08-02T11:32:00.000Z"
  },
  "eventTime": "2018-11-15T10:05:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Instructor" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2018-11-15T10:00:00.000Z"
  }
}
```

Figure 43  - ResourceManagementEvent (Printed) JSON-LD

### A.14 SearchEvent

![Search Event](/sites/default/files/specs/images/caliper/1p2/caliper-search_event_searched-query_generated-v1p1.png)

A Caliper `SearchEvent` models a `Person` querying a resource for information, typically a `DigitalResource` or `SoftwareApplication`. A [SearchResponse](#SearchResponse) may be referenced using the `generated` property.

IRI  
<https://purl.imsglobal.org/caliper/SearchEvent>

Term  
SearchEvent

Supertype  
[Event](#Event)

Properties  
The `SearchEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the term *SearchEvent*. | Required |
| actor | [Person](#person) \| [IRI](#iriDef) | The `Person` who initiated the action. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's IRI. | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [Searched](#actions) action only. | Required |
| object | [Entity](#Entity) \| [IRI](#iriDef) | The [Entity](#Entity), typically a [DigitalResource](#digitalresource) or [SoftwareApplication](#softwareapplication), that is the target of the search. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resources's IRI. | Required |
| generated | [SearchResponse](#SearchResponse) \| [IRI](#iriDef) | The `SearchResponse` generated by the search provider that describes the search criteria, count of search results returned (if any), and references to the search result items (if any) returned by the search. The `SearchResponse` value *MUST* be expressed either as an object or as a string corresponding to the query’s `IRI`. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:cb3878ed-8240-4c6d-9fee-77221810f5e4",
  "type": "SearchEvent",
  "profile": "SearchProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Searched",
  "object": {
    "id": "https://example.edu/catalog",
    "type": "SoftwareApplication"
  },
  "eventTime": "2018-11-15T10:05:00.000Z",
  "generated": {
    "id": "https://example.edu/users/554433/response?query=1EdTech%20AND%20%28Caliper%20OR%20Analytics%29",
    "type": "SearchResponse",
    "searchProvider": "https://example.edu",
    "searchTarget": "https://example.edu/catalog",
    "query": {
      "id": "https://example.edu/users/554433/search?query=1EdTech%20AND%20%28Caliper%20OR%20Analytics%29",
      "type": "Query",
      "creator": "https://example.edu/users/554433",
      "searchTarget": "https://example.edu/catalog",
      "searchTerms": "1EdTech AND (Caliper OR Analytics)",
      "dateCreated": "2018-11-15T10:05:00.000Z"
    },
    "searchResultsItemCount": 3
  },
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": ["Learner"],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2018-11-15T10:00:00.000Z"
  }
}
```

Figure 44  - SearchEvent (Searched) JSON-LD

### A.15 SessionEvent

![SessionEvent LoggedIn image](/sites/default/files/specs/images/caliper/1p2/caliper-session_event_loggedin-v2.png) ![SessionEvent LoggedOut image](/sites/default/files/specs/images/caliper/1p2/caliper-session_event_loggedout-v2.png) ![SessionEvent TimedOut image](/sites/default/files/specs/images/caliper/1p2/caliper-session_event_timedout-v2.png)

A Caliper `SessionEvent` models the creation and subsequent termination of a user session established by a [Person](#Person) interacting with a [SoftwareApplication](#softwareapplication).

IRI  
<http://purl.imsglobal.org/caliper/SessionEvent>

Term  
SessionEvent

Supertype  
[Event](#Event)

Properties  
The `SessionEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *SessionEvent*. | Required |
| actor | [Person](#Person) \| [SoftwareApplication](#softwareapplication) \| [IRI](#iriDef) | The [Agent](#Agent) who initiated the `action`. For [LoggedIn](#action-loggedIn) and [LoggedOut](#action-loggedOut) actions a [Person](#Person) *MUST* be specified as the `actor`. For a [TimedOut](#timedout) action a [SoftwareApplication](#softwareapplication) *MUST* be specified as the `actor`. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [LoggedIn](#action-loggedIn), [LoggedOut](#action-loggedOut), and [TimedOut](#timedout) actions only. | Required |
| object | [Session](#Session) \| [SoftwareApplication](#softwareapplication) \| [IRI](#iriDef) | For [LoggedIn](#action-loggedIn) and [LoggedOut](#action-loggedOut) actions a [SoftwareApplication](#softwareapplication) *MUST* be specified as the `object`. For a [TimedOut](#timedout) action the [Session](#Session) *MUST* be specified as the object. The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |
| target | [DigitalResource](#digitalresource) \| [IRI](#iriDef) | When logging in to a [SoftwareApplication](#softwareapplication), if the actor is attempting to access a particular [DigitalResource](#digitalresource) it *MAY* be designated as the `target` of the interaction. The `target` value *MUST* be expressed either as an object or as a string corresponding to the target entity's [IRI](#iriDef). | Optional |
| referrer | [DigitalResource](#digitalresource) \| [SoftwareApplication](#softwareapplication) \| [IRI](#iriDef) | The [DigitalResource](#digitalresource) or [SoftwareApplication](#softwareapplication) that constitutes the referring context *MAY* be specified as the `referrer`. The `referrer` value *MUST* be expressed either as an object or as a string corresponding to the referrer's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:fcd495d0-3740-4298-9bec-1154571dc211",
  "type": "SessionEvent",
  "profile": "SessionProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "LoggedIn",
  "object": {
    "id": "https://example.edu",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": "https://example.edu",
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "user": "https://example.edu/users/554433",
    "dateCreated": "2016-11-15T10:00:00.000Z",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 45  - SessionEvent (LoggedIn SoftwareApplication) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:4ec2c31e-3ec0-4fe1-a017-b81561b075d7",
  "type": "SessionEvent",
  "profile": "SessionProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "LoggedIn",
  "object": {
    "id": "https://example.edu",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "eventTime": "2016-11-15T20:11:15.000Z",
  "edApp": "https://example.edu",
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "user": "https://example.edu/users/554433",
    "client": {
        "id": "urn:uuid:d71016dc-ed2f-46f9-ac2c-b93f15f38fdc",
        "type": "SoftwareApplication",
        "host": "https://example.edu",
        "userAgent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/53.0.2785.143 Safari/537.36",
        "ipAddress": "2001:0db8:85a3:0000:0000:8a2e:0370:7334"
    },
    "dateCreated": "2016-11-15T20:11:15.000Z",
    "startedAtTime": "2016-11-15T20:11:15.000Z"
  }
}
```

Figure 46  - SessionEvent (LoggedIn SoftwareApplication) with Session with Client JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:a438f8ac-1da3-4d48-8c86-94a1b387e0f6",
  "type": "SessionEvent",
  "profile": "SessionProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "LoggedOut",
  "object": {
    "id": "https://example.edu",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "eventTime": "2016-11-15T11:05:00.000Z",
  "edApp": "https://example.edu",
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "user": "https://example.edu/users/554433",
    "dateCreated": "2016-11-15T10:00:00.000Z",
    "startedAtTime": "2016-11-15T10:00:00.000Z",
    "endedAtTime": "2016-11-15T11:05:00.000Z",
    "duration": "PT3000S"
  }
}
```

Figure 47  - SessionEvent (LoggedOut) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:4e61cf6c-ffbe-45bc-893f-afe7ad4079dc",
  "type": "SessionEvent",
  "profile": "SessionProfile",
  "actor": {
    "id": "https://example.edu",
    "type": "SoftwareApplication"
  },
  "action": "TimedOut",
  "object": {
    "id": "https://example.edu/sessions/7d6b88adf746f0692e2e873308b78c60fb13a864",
    "type": "Session",
    "user": {
      "id": "https://example.edu/users/112233",
      "type": "Person"
    },
    "dateCreated": "2016-11-15T10:15:00.000Z",
    "startedAtTime": "2016-11-15T10:15:00.000Z",
    "endedAtTime": "2016-11-15T11:15:00.000Z",
    "duration": "PT3600S"
  },
  "eventTime": "2016-11-15T11:15:00.000Z",
  "edApp": "https://example.edu"
}
```

Figure 48  - SessionEvent (TimedOut) JSON-LD

### A.16 SurveyEvent

![SurveyEvent](/sites/default/files/specs/images/caliper/1p2/caliper-survey_event_optedin-v1p1-extension.png)

A Caliper `SurveyEvent` models activities associated with calls to participate in a [Survey](#Survey).

IRI  
<https://purl.imsglobal.org/caliper/SurveyEvent>

Term  
SurveyEvent

Supertype  
[Event](#Event)

Properties  
`SurveyEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to *SurveyEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the action. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's IRI. | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the actions: [OptedIn](#action-optedIn) or [OptedOut](#action-optedOut). . | Required |
| object | [Survey](#Survey) \| [IRI](#iriDef) | The `Survey` to which the `actor` is opting into or out of. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:4bfb7726-3564-11e9-b210-d663bd873d93",
  "type": "SurveyEvent",
  "profile": "SurveyProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "OptedIn",
  "object": {
    "id": "https://example.edu/survey/1",
    "type": "Survey"
  },
  "eventTime": "2018-11-15T10:05:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2018-11-15T10:00:00.000Z"
  }
}
```

Figure 49  - SurveyEvent (OptedIn) JSON-LD

### A.17 SurveyInvitationEvent

![SurveyInvitationEvent](/sites/default/files/specs/images/caliper/1p2/caliper-survey_invitation_event_sent-v1p1-extension.png)

A Caliper `SurveyInvitationEvent` models activities associated with calls to participate in a [Survey](#Survey).

IRI  
<https://purl.imsglobal.org/caliper/SurveyInvitationEvent>

Term  
SurveyInvitationEvent

Supertype  
[Event](#Event)

Properties  
`SurveyInvitationEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to *SurveyInvitationEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the action. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's IRI. | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the actions: [Accepted](#action-accepted), [Declined](#action-declined), or [Sent](#action-sent). | Required |
| object | [SurveyInvitation](#SurveyInvitation) \| [IRI](#iriDef) | The [SurveyInvitation](#SurveyInvitation) to which the `actor` is sending out or responding to. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:534afa10-3564-11e9-b210-d663bd873d93",
  "type": "SurveyInvitationEvent",
  "profile": "SurveyProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Accepted",
  "object": {
    "id": "https://example.edu/surveys/100/invitations/users/112233",
    "type": "SurveyInvitation",
    "sentCount": 1,
    "dateSent": "2018-11-15T10:05:00.000Z",
    "rater": {
      "id": "https://example.edu/users/112233",
      "type": "Person"
    },
    "survey": {
      "id": "https://example.edu/survey/1",
      "type": "Survey"
    },
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "eventTime": "2018-11-15T10:05:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2018-11-15T10:00:00.000Z"
  }
}
```

Figure 50  - SurveyInvitationEvent (Accepted) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:5801f73e-3564-11e9-b210-d663bd873d93",
  "type": "SurveyInvitationEvent",
  "profile": "SurveyProfile",
  "actor": {
    "id": "https://example.edu/users/112233",
    "type": "Person"
  },
  "action": "Sent",
  "object": {
    "id": "https://example.edu/surveys/100/invitations/users/554433",
    "type": "SurveyInvitation",
    "sentCount": 1,
    "dateSent": "2018-11-15T10:05:00.000Z",
    "rater": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "survey": {
      "id": "https://example.edu/survey/1",
      "type": "Survey"
    },
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "eventTime": "2018-11-12T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/112233",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Instructor" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/f095bbd391ea4a5dd639724a40b606e98a631823",
    "type": "Session",
    "startedAtTime": "2018-11-12T10:00:00.000Z"
  }
}
```

Figure 51  - SurveyInvitationEvent (Sent) JSON-LD

### A.18 ThreadEvent

![ThreadEvent MarkedAsRead image](/sites/default/files/specs/images/caliper/1p2/caliper-thread_event_markedasread-v2.png)

A Caliper `ThreadEvent` models an actor interacting with a [Forum](#Forum) thread or topic.

IRI  
<http://purl.imsglobal.org/caliper/ThreadEvent>

Term  
ThreadEvent

Supertype  
[Event](#Event)

Properties  
The `ThreadEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the term *ThreadEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the `action`. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's [IRI](#iriDef). | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the [MarkedAsRead](#action-markedAsRead) and [MarkedAsUnRead](#markedasunread) actions only. | Required |
| object | [Thread](#Thread) \| [IRI](#iriDef) | The [Thread](#Thread) that constitutes the `object` of the interaction. The `object` value *MUST* be expressed either as an object or as a string corresponding to the object's [IRI](#iriDef). | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:6b20c5ba-301c-4e56-85a0-2f3d9a94c249",
  "type": "ThreadEvent",
  "profile": "ForumProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "MarkedAsRead",
  "object": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1/topics/1",
    "type": "Thread",
    "name": "Caliper Information Model",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1",
      "type": "Forum",
      "name": "Caliper Forum",
      "dateCreated": "2016-11-15T10:15:00.000Z"
    },
    "dateCreated": "2016-11-15T10:16:00.000Z"
  },
  "eventTime": "2016-11-15T10:16:00.000Z",
  "edApp": {
    "id": "https://example.edu/forums",
    "type": "SoftwareApplication",
    "version": "v2"
  },
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 52  - ThreadEvent (MarkedAsRead) JSON-LD

### A.19 ToolLaunchEvent

![ToolLaunchEvent](/sites/default/files/specs/images/caliper/1p2/caliper-tool_launch_event_launched-v1p2.png)

The Tool Launch Profile is provisioned with a single `ToolLaunchEvent` for describing tool launches, typically occuring in the context of an LMS.

The `ToolLaunchEvent` models an interaction between a Person and external Tool (SoftwareApplication), at a given time and in a given context. It also provides the ability to model a "return response", which in the context of LTI \[[LTI-13](#bib-lti-13 "1EdTech Learning Tools Interoperability® Core Specification v1.3")\] typically consists of a [redirect URL](https://www.imsglobal.org/spec/lti/v1p3/#lis-message-variables) or a specific response message, as defined in for example LTI Deep Linking \[[LTI-DL-20](#bib-lti-dl-20 "1EdTech Learning Tools Interoperability® Deep Linking 2.0")\].

IRI  
<https://purl.imsglobal.org/caliper/ToolLaunchEvent>

Term  
ToolLaunchEvent

Supertype  
[Event](#Event)

Properties  
The `ToolLaunchEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Profile-specific type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to *ToolLaunchEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the action. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's IRI. | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to either the [Launched](#action-launched) or [Returned](#action-returned) actions. | Required |
| object | [SoftwareApplication](#softwareapplication) \| [IRI](#iriDef) | The [SoftwareApplication](#softwareapplication) that is the target of the `actor`'s launch activity. The `object` value *MUST* be expressed either as an object or as a string corresponding to the software application's IRI. | Required |
| generated | [DigitalResource](#digitalresource) | In the case that the workflow comes with a resource intended for the receiver of the workflow message associated with this event (for example, a file, or image, or LTI resource link for the receiver to embed within its system), this property can carry its representation as a Caliper [DigitalResource](#digitalresource) or, more likely, one of its specific subtypes. | Optional |
| target | [Link](#Link) \| [LtiLink](#LtiLink) | The fully qualified URL to which the workflow was redirected. In the case of the [Launched](#launched) action, this would be the fully qualified entry-point on the external tool to which the platform launches. In the case of the [Returned](#action-returned) action, this would be the fully qualified entry-point on the platform to which the tool is redirecting the workflow after user activity from the original launch finishes (this could be the `launch_presentation_return_url` in the case of a simple LTI Resource Link request; it could also be the `deep_link_return_url` in the case of a Deep Linking Response message). | Optional |
| federatedSession | [LtiSession](#LtiSession) \| [IRI](#iriDef) | The Platform's session, constituting part of the tool launch context. The `federatedSession` value *MUST* be expressed either as an object or as a string corresponding to the federatedSession’s IRI. | Required when the `action` value is [Launched](#actions), otherwise optional. Workflows that include a specific "return message" component (e.g. LTI Deep Linking response messages) *SHOULD* provide the `federatedSession` property and *SHOULD* populate its `messageParameters` property with the message parameters in the response message. |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:a2e8b214-4d4a-4456-bb4c-099945749117",
  "type": "ToolLaunchEvent",
  "profile": "ToolLaunchProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Launched",
  "object": {
    "id": "https://example.com/lti/tool",
    "type": "SoftwareApplication"
  },
  "eventTime": "2018-11-15T10:15:00.000Z",
  "edApp": {
    "id": "https://example.edu",
    "type": "SoftwareApplication"
  },
  "referrer": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/pages/1",
    "type": "WebPage"
  },
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2018-11-15T10:00:00.000Z"
  },
  "federatedSession": {
    "id": "https://example.edu/lti/sessions/b533eb02823f31024e6b7f53436c42fb99b31241",
    "type": "LtiSession",
    "user": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "dateCreated": "2018-11-15T10:15:00.000Z",
    "startedAtTime": "2018-11-15T10:15:00.000Z",
    "messageParameters": {
       "iss": "https://example.edu",
       "sub": "https://example.edu/users/554433",
       "aud": ["https://example.com/lti/tool"],
       "exp": 1510185728,
       "iat": 1510185228,
       "azp": "962fa4d8-bcbf-49a0-94b2-2de05ad274af",
       "nonce": "fc5fdc6d-5dd6-47f4-b2c9-5d1216e9b771",
       "name": "Ms Jane Marie Doe",
       "given_name": "Jane",
       "family_name": "Doe",
       "middle_name": "Marie",
       "picture": "https://example.edu/jane.jpg",
       "email": "jane@example.edu",
       "locale": "en-US",
       "https://purl.imsglobal.org/spec/lti/claim/deployment_id": "07940580-b309-415e-a37c-914d387c1150",
       "https://purl.imsglobal.org/spec/lti/claim/message_type": "LtiResourceLinkRequest",
       "https://purl.imsglobal.org/spec/lti/claim/version": "1.3.0",
       "https://purl.imsglobal.org/spec/lti/claim/roles": [
          "http://purl.imsglobal.org/vocab/lis/v2/institution/person#Student",
          "http://purl.imsglobal.org/vocab/lis/v2/membership#Learner",
          "http://purl.imsglobal.org/vocab/lis/v2/membership#Mentor"
       ],
       "https://purl.imsglobal.org/spec/lti/claim/role_scope_mentor": [
          "http://purl.imsglobal.org/vocab/lis/v2/institution/person#Administrator"
       ],
       "https://purl.imsglobal.org/spec/lti/claim/context": {
          "id": "https://example.edu/terms/201801/courses/7/sections/1",
          "label": "CPS 435-01",
          "title": "CPS 435 Learning Analytics, Section 01",
          "type": ["http://purl.imsglobal.org/vocab/lis/v2/course#CourseSection"]
       },
       "https://purl.imsglobal.org/spec/lti/claim/resource_link": {
          "id": "200d101f-2c14-434a-a0f3-57c2a42369fd",
          "description": "Assignment to introduce who you are",
          "title": "Introduction Assignment"
       },
       "https://purl.imsglobal.org/spec/lti/claim/tool_platform": {
          "guid": "https://example.edu",
          "contact_email": "support@example.edu",
          "description": "An Example Tool Platform",
          "name": "Example Tool Platform",
          "url": "https://example.edu",
          "product_family_code": "ExamplePlatformVendor-Product",
          "version": "1.0"
       },
       "https://purl.imsglobal.org/spec/lti/claim/launch_presentation": {
          "document_target": "iframe",
          "height": 320,
          "width": 240,
          "return_url": "https://example.edu/terms/201801/courses/7/sections/1/pages/1"
       },
       "https://purl.imsglobal.org/spec/lti/claim/custom": {
          "xstart": "2017-04-21T01:00:00Z",
          "request_url": "https://tool.com/link/123"
       },
       "https://purl.imsglobal.org/spec/lti/claim/lis": {
          "person_sourcedid": "example.edu:71ee7e42-f6d2-414a-80db-b69ac2defd4",
          "course_offering_sourcedid": "example.edu:SI182-F16",
          "course_section_sourcedid": "example.edu:SI182-001-F16"
       },
       "http://www.ExamplePlatformVendor.com/session": {
          "id": "89023sj890dju080"
       }
    }
  }
}
```

Figure 53  - ToolLaunchEvent (Launched) with FederatedSession JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:a2e8b214-4d4a-4456-bb4c-099945749117",
  "type": "ToolLaunchEvent",
  "profile": "ToolLaunchProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Returned",
  "object": {
    "id": "https://example.com/lti/tool",
    "type": "SoftwareApplication"
  },
  "eventTime": "2018-11-15T10:15:00.000Z",
  "edApp": {
    "id": "https://example.edu",
    "type": "SoftwareApplication"
  },
  "referrer": {
    "id": "https://tool.com/lti/123",
    "type": "LtiLink"
  },
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2018-11-15T10:00:00.000Z"
  },
  "target": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/pages/1",
    "type": "Link"
  },
  "federatedSession": {
    "id": "https://example.edu/lti/sessions/b533eb02823f31024e6b7f53436c42fb99b31241",
    "type": "LtiSession",
    "user": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "dateCreated": "2018-11-15T10:15:00.000Z",
    "startedAtTime": "2018-11-15T10:15:00.000Z"
  }
}
```

Figure 54  - ToolLaunchEvent (Returned) with FederatedSession JSON-LD

### A.20 ToolUseEvent

![ToolUseEvent](/sites/default/files/specs/images/caliper/1p2/caliper-tool_use_event_used_progress-v1p2.png)

A Caliper [ToolUseEvent](#ToolUseEvent) models a [Person](#Person) using a learning tool in a way that the tool's creators have determined is an indication of a learning interaction. A [ToolUseEvent](#ToolUseEvent) may include information on the aggregate time or progress the [Person](#Person) has made in the learning tool.

IRI  
<https://purl.imsglobal.org/caliper/ToolUseEvent>

Term  
ToolUseEvent

Supertype  
[Event](#Event)

Properties  
The `ToolUseEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Profile-specific type restrictions are described below:

[TABLE]

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:7e10e4f3-a0d8-4430-95bd-783ffae4d916",
  "type": "ToolUseEvent",
  "profile": "ToolUseProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Used",
  "object": {
    "id": "https://example.edu",
    "type": "SoftwareApplication"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 55  - ToolUseEvent (Used SoftwareApplication) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:7c0fc54b-cf2a-426f-9203-b2c97fb77bfd",
  "type": "ToolUseEvent",
  "profile": "ToolUseProfile",
  "actor": {
    "id": "http://purl.imsglobal.org/caliper/Person",
    "type": "Person"
  },
  "action": "Used",
  "object": {
    "id": "https://example.edu",
    "type": "SoftwareApplication"
  },
  "eventTime": "2018-11-15T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "http://purl.imsglobal.org/caliper/CourseSection",
    "type": "CourseSection"
  },
  "membership": {
    "id": "http://purl.imsglobal.org/caliper/Membership",
    "type": "Membership",
    "member": {
      "id": "http://purl.imsglobal.org/caliper/Person",
      "type": "Person"
    },
    "organization": {
      "id": "http://purl.imsglobal.org/caliper/CourseSection",
      "type": "CourseSection"
    },
    "roles": [ "Learner" ],
    "status": "Active"
  }
}
```

Figure 56  - ToolUseEvent (Used SoftwareApplication) with Person Anonymous, CourseSection Anonymous and Membership Anonymous JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:7e10e4f3-a0d8-4430-95bd-783ffae4d916",
  "type": "ToolUseEvent",
  "profile": "ToolUseProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Used",
  "object": {
    "id": "https://example.edu",
    "type": "SoftwareApplication"
  },
  "eventTime": "2019-11-15T10:15:00.000Z",
  "edApp": "https://example.edu",
  "generated": {
    "id": "urn:uuid:7e10e4f3-a0d8-4430-95bd-783ffae4d912",
    "type": "AggregateMeasureCollection",
    "items": [
        {
            "id": "urn:uuid:21c3f9f2-a9ef-4f65-bf9a-0699ed85e2c7",
            "type": "AggregateMeasure",
            "metric": "MinutesOnTask",
            "name": "Minutes On Task",
            "metricValue": 873.0,
            "startedAtTime": "2019-08-15T10:15:00.000Z",
            "endedAtTime": "2019-11-15T10:15:00.000Z"
        },
        {
            "id": "urn:uuid:c3ba4c01-1f17-46e0-85dd-1e366e6ebb81",
            "type": "AggregateMeasure",
            "metric": "UnitsCompleted",
            "name": "Units Completed",
            "metricValue": 12.0,
            "maxMetricValue": 25.0,
            "startedAtTime": "2019-08-15T10:15:00.000Z",
            "endedAtTime": "2019-11-15T10:15:00.000Z"
        }
    ]
  },
  "group": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1",
      "type": "CourseSection",
      "academicSession": "Fall 2016",
      "courseNumber": "CPS 435-01",
      "name": "CPS 435 Learning Analytics, Section 01",
      "category": "seminar",
      "subOrganizationOf": {
          "id": "https://example.edu/terms/201601/courses/7",
          "type": "CourseOffering",
          "courseNumber": "CPS 435"
      },
      "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "membership": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1/members/554433",
      "type": "Membership",
      "member": {
          "id": "https://example.edu/users/554433",
          "type": "Person"
      },
      "organization": {
          "id": "https://example.edu/terms/201601/courses/7/sections/1",
          "type": "CourseSection",
          "subOrganizationOf": {
              "id": "https://example.edu/terms/201601/courses/7",
              "type": "CourseOffering"
          }
      },
      "roles": [ "Learner" ],
      "status": "Active",
      "dateCreated": "2016-11-01T06:00:00.000Z"
  },
  "session": {
      "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
      "type": "Session",
      "user": {
          "id": "https://example.edu/users/554433",
          "type": "Person"
      },
      "startedAtTime": "2016-09-15T10:00:00.000Z"
  }
}
```

Figure 57  - ToolUseEvent (Used SoftwareApplication with Progress) JSON-LD

### A.21 ViewEvent

![ViewEvent](/sites/default/files/specs/images/caliper/1p2/caliper-view_event_viewed-v2.png)

A Caliper `ViewEvent` models an actor's examination of digital content whenever the activity emphasizes thoughtful observation or study as opposed to the mere retrieval of a resource.

IRI  
<https://purl.imsglobal.org/caliper/ViewEvent>

Term  
ViewEvent

Supertype  
[Event](#Event)

Properties  
`ViewEvent` inherits all properties defined by its supertype [Event](#Event), of which `id`, `type`, `actor`, `action`, `object`, and `eventTime` are required. Additional profile-specific type and value restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to *ViewEvent*. | Required |
| actor | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the action. The `actor` value *MUST* be expressed either as an object or as a string corresponding to the actor's IRI. | Required |
| action | [Term](#termDef) | The action or predicate that binds the `actor` or subject to the `object`. The value range is limited to the actions: [Viewed](#action-viewed). | Required |
| object | [DigitalResource](#digitalresource) \| [IRI](#iriDef) | The [DigitalResource](#digitalresource) that the `actor` viewed. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:cd088ca7-c044-405c-bb41-0b2a8506f907",
  "type": "ViewEvent",
  "profile": "ReadingProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Viewed",
  "object": {
    "id": "https://example.edu/etexts/201.epub",
    "type": "Document",
    "name": "1EdTech Caliper Implementation Guide",
    "dateCreated": "2016-08-01T06:00:00.000Z",
    "datePublished": "2016-10-01T06:00:00.000Z",
    "version": "1.1"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  }
}
```

Figure 58  - ViewEvent (Viewed Document) JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:3a9bd869-addc-48b1-80f6-a14b2ff591ed",
  "type": "ViewEvent",
  "profile": "ReadingProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Viewed",
  "object": {
    "id": "https://example.edu/etexts/200.epub",
    "type": "Document",
    "name": "1EdTech Caliper Specification",
    "version": "1.1"
  },
  "eventTime": "2016-11-15T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  },
  "membership": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201601/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2016-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
    "type": "Session",
    "startedAtTime": "2016-11-15T10:00:00.000Z"
  },
  "extensions": {
    "job": {
      "id": "08c1233d-9ba3-40ac-952f-004c47a50ff7",
      "jobTag": "caliper_batch_job",
      "jobDate": "2016-11-16T01:01:00.000Z"
    }
  }
}
```

Figure 59  - ViewEvent (Viewed Document) Extended JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:4be6d29d-5728-44cd-8a8f-3d3f07e46b61",
  "type": "ViewEvent",
  "profile": "ReadingProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Viewed",
  "object": {
    "id": "https://example.com/lti/reader/202.epub",
    "type": "Document",
    "name": "Caliper Case Studies",
    "mediaType": "application/epub+zip",
    "dateCreated": "2018-08-01T09:00:00.000Z"
  },
  "eventTime": "2018-11-15T10:20:00.000Z",
  "edApp": "https://example.com",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "extensions": {
        "edu_example_course_section_instructor": "https://example.edu/faculty/1234"
    }
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "federatedSession": {
    "id": "https://example.edu/lti/sessions/b533eb02823f31024e6b7f53436c42fb99b31241",
    "type": "LtiSession",
    "user": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "dateCreated": "2018-11-15T10:15:00.000Z",
    "startedAtTime": "2018-11-15T10:15:00.000Z",
    "messageParameters": {
      "iss": "https://example.edu",
      "sub": "https://example.edu/users/554433",
      "aud": ["https://example.com/lti/tool"],
      "exp": 1510185728,
      "iat": 1510185228,
      "azp": "962fa4d8-bcbf-49a0-94b2-2de05ad274af",
      "nonce": "fc5fdc6d-5dd6-47f4-b2c9-5d1216e9b771",
      "name": "Ms Jane Marie Doe",
      "given_name": "Jane",
      "family_name": "Doe",
      "middle_name": "Marie",
      "picture": "https://example.edu/jane.jpg",
      "email": "jane@example.edu",
      "locale": "en-US",
      "https://purl.imsglobal.org/spec/lti/claim/deployment_id": "07940580-b309-415e-a37c-914d387c1150",
      "https://purl.imsglobal.org/spec/lti/claim/message_type": "LtiResourceLinkRequest",
      "https://purl.imsglobal.org/spec/lti/claim/version": "1.3.0",
      "https://purl.imsglobal.org/spec/lti/claim/roles": [
        "http://purl.imsglobal.org/vocab/lis/v2/institution/person#Student",
        "http://purl.imsglobal.org/vocab/lis/v2/membership#Learner",
        "http://purl.imsglobal.org/vocab/lis/v2/membership#Mentor"
      ],
      "https://purl.imsglobal.org/spec/lti/claim/role_scope_mentor": [
        "http://purl.imsglobal.org/vocab/lis/v2/institution/person#Administrator"
      ],
      "https://purl.imsglobal.org/spec/lti/claim/context": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1",
        "label": "CPS 435-01",
        "title": "CPS 435 Learning Analytics, Section 01",
        "type": ["http://purl.imsglobal.org/vocab/lis/v2/course#CourseSection"]
      },
      "https://purl.imsglobal.org/spec/lti/claim/resource_link": {
        "id": "200d101f-2c14-434a-a0f3-57c2a42369fd",
        "description": "Assignment to introduce who you are",
        "title": "Introduction Assignment"
      },
      "https://purl.imsglobal.org/spec/lti/claim/tool_platform": {
        "guid": "https://example.edu",
        "contact_email": "support@example.edu",
        "description": "An Example Tool Platform",
        "name": "Example Tool Platform",
        "url": "https://example.edu",
        "product_family_code": "ExamplePlatformVendor-Product",
        "version": "1.0"
      },
      "https://purl.imsglobal.org/spec/lti/claim/launch_presentation": {
        "document_target": "iframe",
        "height": 320,
        "width": 240,
        "return_url": "https://example.edu/terms/201801/courses/7/sections/1/pages/1"
      },
      "https://purl.imsglobal.org/spec/lti/claim/custom": {
        "xstart": "2017-04-21T01:00:00Z",
        "request_url": "https://tool.com/link/123"
      },
      "https://purl.imsglobal.org/spec/lti/claim/lis": {
        "person_sourcedid": "example.edu:71ee7e42-f6d2-414a-80db-b69ac2defd4",
        "course_offering_sourcedid": "example.edu:SI182-F18",
        "course_section_sourcedid": "example.edu:SI182-001-F18"
      },
      "http://www.ExamplePlatformVendor.com/session": {
        "id": "89023sj890dju080"
      }
    }
  },
  "session": {
    "id": "https://example.com/sessions/c25fd3da-87fa-45f5-8875-b682113fa5ee",
    "type": "Session",
    "dateCreated": "2018-11-15T10:20:00.000Z",
    "startedAtTime": "2018-11-15T10:20:00.000Z"
  }
}
```

Figure 60  - ViewEvent (Viewed Document) with FederatedSession and CourseSection Extended JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "urn:uuid:bc780773-ee1e-49f6-ab2b-fe16eb391dd8",
  "type": "ViewEvent",
  "profile": "SurveyProfile",
  "actor": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "action": "Viewed",
  "object": {
    "id": "https://example.edu/surveys/100/questionnaires/30/items/2",
    "type": "QuestionnaireItem",
    "question": {
      "id": "https://example.edu/surveys/100/questionnaires/30/items/2/question",
      "type": "OpenEndedQuestion",
      "questionPosed": "What would you change about your course?"
    },
    "categories": ["teaching effectiveness", "Course structure"],
    "weight": 1.0
  },
  "eventTime": "2018-11-12T10:15:00.000Z",
  "edApp": "https://example.edu",
  "group": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2018"
  },
  "membership": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/rosters/1",
    "type": "Membership",
    "member": "https://example.edu/users/554433",
    "organization": "https://example.edu/terms/201801/courses/7/sections/1",
    "roles": [ "Learner" ],
    "status": "Active",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "session": {
    "id": "https://example.edu/sessions/f095bbd391ea4a5dd639724a40b606e98a631823",
    "type": "Session",
    "startedAtTime": "2018-11-12T10:00:00.000Z"
  }
}
```

Figure 61  - ViewEvent (Viewed QuestionnaireItem) JSON-LD

## B. Entities

See the [Entity section](#Entity) for more details.

### B.1 Agent

A Caliper `Agent` is a generic type that represents an [Entity](#Entity) that can initiate or perform an `action`. Utilize [Agent](#agent) only if no suitable subtype exists to represent the `actor` being described.

IRI  
<http://purl.imsglobal.org/caliper/Agent>

Term  
Agent

Supertype  
[Entity](#Entity)

Subtypes  
[Organization](#Organization), [Person](#Person), [SoftwareApplication](#softwareapplication)

Properties  
`Agent` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Agent*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/agents/99999",
  "type": "Agent",
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "dateModified": "2016-09-02T11:30:00.000Z"
}
```

Figure 62  - Agent JSON-LD

### B.2 AggregateMeasure

A Caliper `AggregateMeasure` represents an aggregated measure of a learner's use of a learning tool. For example, an `AggregateMeasure` may represent the total time on task a learner has spent on a learning tool over a period of time.

IRI  
<http://purl.imsglobal.org/caliper/AggregateMeasure>

Term  
AggregateMeasure

Supertype  
[Entity](#Entity)

Properties  
`AggregateMeasure` inherits all the properties and requirements defined for its supertype [Entity](#Entity), of which `id` and `type` are required. `AggregateMeasure` is also provisioned with five additional properties: `value`, `valueMax`, `metric`, `startedAtTime`, and `endedAtTime`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *AggregateMeasure*. | Required |
| metricValue | decimal | A decimal value representing the total curricular progress the actor has made in the context of the application. | Required |
| maxMetricValue | decimal | A decimal value representing the total possible curricular progress the actor can make in the context of the application. | Optional |
| metric | Enumeration | The standard of measurement associated with the progress value. Acceptable values are listed in the [Metrics](#metrics) Appendix. | Required |
| startedAtTime | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the metric aggregation was commenced. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| endedAtTime | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the metric aggregation was completed. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |

``` json
{
    "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
    "id": "urn:uuid:c3ba4c01-1f17-46e0-85dd-1e366e6ebb81",
    "type": "AggregateMeasure",
    "metric": "UnitsCompleted",
    "name": "Units Completed",
    "metricValue": 12.0,
    "maxMetricValue": 25.0,
    "startedAtTime": "2019-08-15T10:15:00.000Z",
    "endedAtTime": "2019-11-15T10:15:00.000Z"
}
```

Figure 63  - AggregateMeasure JSON-LD

### B.3 AggregateMeasureCollection

A Caliper `AggregateMeasureCollection` represents an unordered collection of [AggregateMeasure](#aggregatemeasure) entities.

IRI  
<http://purl.imsglobal.org/caliper/AggregateMeasureCollection>

Term  
AggregateMeasureCollection

Supertype  
[Collection](#Collection)

Properties  
`AggregateMeasureCollection` inherits all the properties and requirements defined for its supertype [Collection](#Collection), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *AggregateMeasureCollection*. | Required |
| items | Array | An ordered collection of [AggregateMeasure](#aggregatemeasure) entities. Each array item *MUST* be expressed either as an object or as a string corresponding to the item’s [IRI](#iriDef). | Optional |

``` json
{
    "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
    "id": "urn:uuid:60b4db01-f1e5-4a7f-add9-6a8f761625b1",
    "type": "AggregateMeasureCollection",
    "items": [
        {
            "id": "urn:uuid:21c3f9f2-a9ef-4f65-bf9a-0699ed85e2c7",
            "type": "AggregateMeasure",
            "metric": "MinutesOnTask",
            "name": "Minutes On Task",
            "metricValue": 873.0,
            "startedAtTime": "2019-08-15T10:15:00.000Z",
            "endedAtTime": "2019-11-15T10:15:00.000Z"
        },
        {
            "id": "urn:uuid:c3ba4c01-1f17-46e0-85dd-1e366e6ebb81",
            "type": "AggregateMeasure",
            "metric": "UnitsCompleted",
            "name": "Units Completed",
            "metricValue": 12.0,
            "maxMetricValue": 25.0,
            "startedAtTime": "2019-08-15T10:15:00.000Z",
            "endedAtTime": "2019-11-15T10:15:00.000Z"
        }
    ]
}
```

Figure 64  - AggregateMeasureCollection JSON-LD

### B.4 Annotation

A Caliper `Annotation` is a generic type that represents a comment, explanation, highlight, mark, note, question or tag linked to a [DigitalResource](#digitalresource). The act of sharing a [DigitalResource](#digitalresource) with others is also considered a form of annotation. Utilize `Annotation` only if no suitable subtype exists to represent the annotation being described.

IRI  
<http://purl.imsglobal.org/caliper/Annotation>

Term  
Annotation

Supertype  
[Entity](#Entity)

Subtypes  
[BookmarkAnnotation](#BookmarkAnnotation), [HighlightAnnotation](#HighlightAnnotation), [SharedAnnotation](#SharedAnnotation), [TagAnnotation](#TagAnnotation)

Properties  
`Annotation` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `Annotation` is also provisioned with two additional properties: `annotator` and `annotated`. Profile-specific type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Annotation*. | Required |
| annotator | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who created the `Annotation`. The `annotator` value *MUST* be expressed either as an object or as a string corresponding to the annotator's [IRI](#iriDef). | Optional |
| annotated | [DigitalResource](#digitalresource) \| [IRI](#iriDef) | The [DigitalResource](#digitalresource) that was annotated by the `annotator`. The `annotated` value *MUST* be expressed either as an object or as a string corresponding to the annotated resource's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.com/users/554433/texts/imscaliperimplguide/annotations/1",
  "type": "Annotation",
  "annotator": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "annotated": {
    "id": "https://example.com/#/texts/imscaliperimplguide/cfi/6/10!/4/2/2/2@0:0",
    "type": "Page"
  },
  "dateCreated": "2016-08-01T06:00:00.000Z"
}
```

Figure 65  - Annotation JSON-LD

### B.5 Assessment

A Caliper `Assessment` represents an assessment instrument such as a test or quiz.

IRI  
<https://purl.imsglobal.org/caliper/Collection>

Term  
Assessment

Supertypes  
[AssignableDigitalResource](#assignabledigitalresource), [DigitalResourceCollection](#DigitalResourceCollection)

Properties  
`Assessment` inherits all properties defined by its supertypes [AssignableDigitalResource](#assignabledigitalresource) and [DigitalResourceCollection](#DigitalResourceCollection), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Assessment*. | Required |
| items | Array | An ordered collection of [AssessmentItem](#assessmentitem) entities. Each array item *MUST* be expressed either as an object or as a string corresponding to the item's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
  "type": "Assessment",
  "name": "Quiz One",
  "items": [
    {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/1",
      "type": "AssessmentItem"
    },
    {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/2",
      "type": "AssessmentItem"
    },
    {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3",
      "type": "AssessmentItem"
    }
  ],
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "dateModified": "2016-09-02T11:30:00.000Z",
  "datePublished": "2016-08-15T09:30:00.000Z",
  "dateToActivate": "2016-08-16T05:00:00.000Z",
  "dateToShow": "2016-08-16T05:00:00.000Z",
  "dateToStartOn": "2016-08-16T05:00:00.000Z",
  "dateToSubmit": "2016-09-28T11:59:59.000Z",
  "maxAttempts": 2,
  "maxScore": 15.0,
  "maxSubmits": 2,
  "version": "1.0"
}
```

Figure 66  - Assessment JSON-LD

### B.6 AssessmentItem

A Caliper `AssessmentItem` represents a single test question.

IRI  
<http://purl.imsglobal.org/caliper/AssessmentItem>

Term  
AssessmentItem

Supertype  
[AssignableDigitalResource](#assignabledigitalresource)

Properties  
`AssessmentItem` inherits all the properties and requirements defined for its supertype [AssignableDigitalResource](#assignabledigitalresource), of which `id`, and `type` are required. `AssessmentItem` is also provisioned with the additional property `isTimeDependent`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *AssessmentItem*. | Required |
| isTimeDependent | Boolean | A boolean value indicating whether or not interacting with the item is time dependent. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3",
  "type": "AssessmentItem",
  "isPartOf": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
    "type": "Assessment"
  },
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "datePublished": "2016-08-15T09:30:00.000Z",
  "isTimeDependent": false,
  "maxScore": 1.0,
  "maxSubmits": 2,
  "extensions": {
    "questionType": "Dichotomous",
    "questionText": "Is a Caliper SoftwareApplication a subtype of Caliper Agent?",
    "correctResponse": "yes"
  }
}
```

Figure 67  - AssessmentItem Extended JSON-LD

### B.7 AssignableDigitalResource

A Caliper [AssignableDigitalResource](#assignabledigitalresource) is a generic type that represents digital content associated with a graded or ungraded assignment. Utilize [AssignableDigitalResource](#assignabledigitalresource) only if no suitable subtype exists to represent the resource being described.

IRI  
<http://purl.imsglobal.org/caliper/AssignableDigitalResource>

Term  
AssignableDigitalResource

Supertype  
[DigitalResource](#digitalresource)

Subtypes  
[Assessment](#Assessment), [AssessmentItem](#assessmentitem)

Properties  
`AssignableDigitalResource` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. `AssignableDigitalResource` is also provisioned with seven additional optional properties: `dateToActivate`, `dateToShow`, `dateToStartOn`, `dateToSubmit`, `maxAttempts`, `maxSubmits`, and `maxScore`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *AssignableDigitalResource*. | Required |
| dateToActivate | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the resource was activated. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| dateToShow | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the resource should be shown or made available to learners. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| dateToStartOn | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the resource can be started. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| dateToSubmit | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the resource is to be submitted for evaluation. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| maxAttempts | integer | A non-negative integer that designates the number of permitted attempts. | Optional |
| maxSubmits | integer | A non-negative integer that designates the number of permitted submissions. | Optional |
| maxScore | decimal | A number with a fractional part denoted by a decimal separator that designates the maximum score permitted. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assign/2",
  "type": "AssignableDigitalResource",
  "name": "Week 9 Reflection",
  "storageName": "assignment-2.pdf",
  "description": "3-5 page reflection on this week's assigned readings.",
  "dateCreated": "2016-11-01T06:00:00.000Z",
  "dateToActivate": "2016-11-10T11:59:59.000Z",
  "dateToShow": "2016-11-10T11:59:59.000Z",
  "dateToStartOn": "2016-11-10T11:59:59.000Z",
  "dateToSubmit": "2016-11-14T11:59:59.000Z",
  "maxAttempts": 2,
  "maxSubmits": 2,
  "maxScore": 50.0
}
```

Figure 68  - AssignableDigitalResource JSON-LD

### B.8 Attempt

A Caliper `Attempt` provides a count of the number of times an actor has interacted with a [DigitalResource](#digitalresource) along with start time, end time and duration information. An `Attempt` is generated as the result of an action such as starting an [Assessment](#Assessment) or [Questionnaire](#Questionnaire).

IRI  
<http://purl.imsglobal.org/caliper/Attempt>

Term  
Attempt

Supertype  
[Entity](#Entity)

Properties  
`Attempt` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `Attempt` is also provisioned with six additional optional properties: `assignee`, `assignable`, `count`, `startedAtTime`, `endedAtTime`, and `duration`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Attempt*. | Required |
| assignee | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) who initiated the `Attempt`. The `assignee` value *MUST* be expressed either as an object or as a string corresponding to the assignee's [IRI](#iriDef). | Optional |
| assignable | [DigitalResource](#digitalresource) \| [IRI](#iriDef) | The [DigitalResource](#digitalresource) that constitutes the object of the assignment. The `assignable` value *MUST* be expressed either as an object or as a string corresponding to the assigned resource's [IRI](#iriDef). | Optional |
| count | integer | The total number of attempts inclusive of the current attempt that have been registered against the assigned [DigitalResource](#digitalresource). | Optional |
| startedAtTime | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the `Attempt` was commenced. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| endedAtTime | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the `Attempt` was completed or terminated. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| duration | Duration | A time interval that represents the time taken to complete the `Attempt`. If a duration is specified the value *MUST* conform to the ISO 8601 duration format. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
  "type": "Attempt",
  "assignable": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
    "type": "Assessment"
  },
  "assignee": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "count": 1,
  "dateCreated": "2016-11-15T10:05:00.000Z",
  "startedAtTime": "2016-11-15T10:05:00.000Z",
  "endedAtTime": "2016-11-15T10:55:30.000Z",
  "duration": "PT50M30S"
}
```

Figure 69  - Attempt JSON-LD

### B.9 AudioObject

A Caliper `AudioObject` represents an audio or sound file.

IRI  
<http://purl.imsglobal.org/caliper/AudioObject>

Term  
AudioObject

Supertype  
[MediaObject](#mediaobject)

Properties  
`AudioObject` inherits all properties defined by its supertype [MediaObject](#mediaobject), of which `id` and `type` are required. `AudioObject` is also provisioned with four additional optional properties: `volumeLevel`, `volumeMin`, `volumeMax`, and `muted`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *AudioObject*. | Required |
| volumeLevel | string | A string value indicating the current volume level. | Optional |
| volumeMin | string | A string value indicating the minimum volume level permitted. | Optional |
| volumeMax | string | A string value indicating the maximum volume level permitted. | Optional |
| muted | Boolean | An optional boolean value indicating whether or not the AudioObject has been muted. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/audio/765",
  "type": "AudioObject",
  "name": "Audio Recording: 1EdTech Caliper Sensor API Q&A.",
  "mediaType": "audio/ogg",
  "datePublished": "2016-12-01T06:00:00.000Z",
  "duration": "PT55M13S"
}
```

Figure 70  - AudioObject JSON-LD

### B.10 BookmarkAnnotation

A Caliper `BookmarkAnnotation` represents the act of marking a [DigitalResource](#digitalresource) at a particular location.

IRI  
<http://purl.imsglobal.org/caliper/BookmarkAnnotation>

Term  
BookmarkAnnotation

Supertype  
[Annotation](#Annotation)

Properties  
`BookmarkAnnotation` inherits all the properties and requirements defined for its supertype [Annotation](#Annotation), of which `id` and `type` are required. `BookmarkAnnotation` is also provisioned with the optional property `bookmarkNotes`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *BookmarkAnnotation*. | Required |
| bookmarkNotes | string | A string value comprising a plain text rendering of the note that accompanies the bookmark. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.com/users/554433/texts/imscaliperimplguide/bookmarks/1",
  "type": "BookmarkAnnotation",
  "annotator": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "annotated": {
    "id": "https://example.com/#/texts/imscaliperimplguide/cfi/6/10!/4/2/2/2@0:0",
    "type": "Page"
  },
  "bookmarkNotes": "Caliper profiles model discrete learning activities or supporting activities that facilitate learning.",
  "dateCreated": "2016-08-01T06:00:00.000Z"
}
```

Figure 71  - BookmarkAnnotation JSON-LD

### B.11 Chapter

A Caliper `Chapter` represents a major sub-division of a piece of digital content.

IRI  
<http://purl.imsglobal.org/caliper/Chapter>

Term  
Chapter

Supertype  
[DigitalResource](#digitalresource)

Properties  
`Chapter` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Chapter*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.com/#/texts/imscaliperimplguide/cfi/6/10",
  "type": "Chapter",
  "name": "The Caliper Information Model",
  "isPartOf": {
    "id": "https://example.com/#/texts/imscaliperimplguide",
    "type": "Document",
    "dateCreated": "2016-10-01T06:00:00.000Z",
    "name": "1EdTech Caliper Implementation Guide",
    "version": "1.1"
  }
}
```

Figure 72  - Chapter JSON-LD

### B.12 Collection

A Caliper `Collection` is a generic type that represents an unordered collection of entities. Utilize `Collection` only if no suitable subtype exists to represent the collection being described.

IRI  
<https://purl.imsglobal.org/caliper/Collection>

Term  
Collection

Supertype  
[Entity](#Entity)

Subtypes  
[AggregateMeasureCollection](#AggregateMeasureCollection), [DigitalResourceCollection](#DigitalResourceCollection), [Survey](#Survey)

Properties  
`Collection` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `Collection` is also provisioned with the optional property `items`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *Collection*. | Required |
| items | array | An ordered collection of entities. Each array item *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/resources/2",
  "type": "Collection",
  "items": [
    {
      "id": "https://example.edu/videos/1225",
      "type": "VideoObject",
      "mediaType": "video/ogg",
      "name": "Introduction to 1EdTech Caliper",
      "storageName": "caliper-intro.ogg",
      "dateCreated": "2019-08-01T06:00:00.000Z",
      "duration": "PT1H12M27S",
      "version": "1.1"
    },
    {
      "id": "https://example.edu/videos/5629",
      "type": "VideoObject",
      "mediaType": "video/ogg",
      "name": "1EdTech Caliper Activity Profiles",
      "storageName": "caliper-activity-profiles.ogg",
      "dateCreated": "2019-08-01T06:00:00.000Z",
      "duration": "PT55M13S",
      "version": "1.1.1"
    }
  ],
  "dateCreated": "2019-08-01T06:00:00.000Z",
  "dateModified": "2019-09-02T11:30:00.000Z"
}
```

Figure 73  - Collection JSON-LD

### B.13 Comment

A Caliper `Comment` models a person's qualitative reactions to a [Entity](#Entity).

IRI  
<https://purl.imsglobal.org/caliper/Comment>

Term  
Comment

Supertype  
[Entity](#Entity)

Properties  
`Comment` inherits all properties defined by its supertype [Entity](#Entity), of which `id`, and `type` are required. `Comment` is also provisioned with additional properties, `commenter`, `commentedOn`, and `value`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *Comment*. | Required |
| commenter | [Person](#person) \| [IRI](#iriDef) | The `Person` who provided the comment. The `commenter` value *MUST* be expressed either as an object or as a string corresponding to the commenter’s IRI. | Optional |
| commentedOn | [Entity](#entity) \| [IRI](#iriDef) | The [Entity](#Entity) which received the comment. The `commentedOn` value *MUST* be expressed either as an object or as a string corresponding to the IRI of the resource that was commented on. | Optional |
| value | string | A string value representing the comment's textual value. | Optional |

``` json
{
    "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
    "id": "https://example.edu/terms/201801/courses/7/sections/1/assess/1/items/6/users/665544/responses/1/comment/1",
    "type": "Comment",
    "commenter": {
        "id": "https://example.edu/users/554433",
        "type": "Person"
    },
    "commentedOn": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
        "type": "DigitalResource",
        "name": "Course Syllabus",
        "mediaType": "application/pdf",
        "isPartOf": {
            "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
            "type": "DigitalResourceCollection",
            "name": "Course Assets",
            "isPartOf": {
                "id": "https://example.edu/terms/201801/courses/7/sections/1",
                "type": "CourseSection"
            }
        },
        "dateCreated": "2018-08-02T11:32:00.000Z"
    },
    "value": "I like what you did here but you need to improve on...",
    "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 74  - Comment JSON-LD

### B.14 CourseOffering

A Caliper `CourseOffering` represents the occurrence of a course during a specified time period.

IRI  
<http://purl.imsglobal.org/caliper/CourseOffering>

Term  
CourseOffering

Supertype  
[Organization](#Organization)

Properties  
`CourseOffering` inherits all properties defined by its supertype [Organization](#Organization), of which `id` and `type` are required. `CourseOffering` is also provisioned with two additional optional properties: `courseNumber` and `academicSession`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *CourseOffering*. | Required |
| courseNumber | string | A string value that constitutes a human-readable identifier for the `CourseOffering`. | Optional |
| academicSession | string | A string value that constitutes a human-readable identifier of the designated period in which this `CourseOffering` occurs. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7",
  "type": "CourseOffering",
  "courseNumber": "CPS 435",
  "academicSession": "Fall 2016",
  "name": "CPS 435 Learning Analytics",
  "otherIdentifiers": [
    {
      "type": "SystemIdentifier",
      "identifier": "example.edu:SI182-F16",
      "identifierType": "LisSourcedId"
    }
  ],
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "dateModified": "2016-09-02T11:30:00.000Z"
}
```

Figure 75  - CourseOffering JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "http://purl.imsglobal.org/caliper/CourseOffering",
  "type": "CourseOffering"
}
```

Figure 76  - CourseOffering Anonymous JSON-LD

### B.15 CourseSection

A Caliper `CourseSection` represents a specific instance of a [CourseOffering](#CourseOffering) occurring during a specific semester, term or period.

IRI  
<http://purl.imsglobal.org/caliper/CourseSection>

Term  
CourseSection

Supertype  
[CourseOffering](#CourseOffering)

Properties  
`CourseSection` inherits all properties defined by its supertype [CourseOffering](#CourseOffering), of which `id` and `type` are required. `CourseSection` is also provisioned with the optional property `category`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *CourseSection*. | Required |
| category | string | A string value that characterizes the purpose of the section such as lecture, lab or seminar. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1",
  "type": "CourseSection",
  "academicSession": "Fall 2016",
  "courseNumber": "CPS 435-01",
  "name": "CPS 435 Learning Analytics, Section 01",
  "otherIdentifiers": [
    {
      "type": "SystemIdentifier",
      "identifier": "example.edu:SI182-001-F16",
      "identifierType": "LisSourcedId"
    }
  ],
  "category": "seminar",
  "subOrganizationOf": {
    "id": "https://example.edu/terms/201601/courses/7",
    "type": "CourseOffering",
    "courseNumber": "CPS 435"
  },
  "dateCreated": "2016-08-01T06:00:00.000Z"
}
```

Figure 77  - CourseSection JSON-LD

### B.16 DateTimeQuestion

A Caliper `DateTimeQuestion` represents a closed-end question type with the response provided in a date and time format.

IRI  
<https://purl.imsglobal.org/caliper/DateTimeQuestion>

Term  
DateTimeQuestion

Supertype  
[Question](#Question)

Properties  
`DateTimeQuestion` inherits all properties defined by its supertype [Question](#Question), of which `id` and `type` are required. `DateTimeQuestion` is also provisioned with four additional optional properties: `minDateTime`, `minLabel`, `maxDateTime`, and `maxLabel`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *DateTimeQuestion*. | Required |
| minDateTime | DateTime | A DateTime value used to determine the minimum value allowed. | Optional |
| minLabel | string | The label for the minimum DateTime. | Optional |
| maxDateTime | DateTime | A DateTime value used to determine the maximum value allowed. | Optional |
| maxLabel | string | The label for the maximum value. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/surveys/100/questionnaires/30/items/3/question",
  "type": "DateTimeQuestion",
  "questionPosed": "When would you be available for an exam next term?",
  "minDateTime": "2018-09-01T06:00:00.000Z",
  "minLabel": "Start of Term",
  "maxDateTime": "2018-12-30T06:00:00.000Z",
  "maxLabel": "End of Term"
}
```

Figure 78  - DateTimeQuestion JSON-LD

### B.17 DateTimeResponse

A Caliper `DateTimeResponse` represents a respondent's response to a `DateTimeQuestion`.

IRI  
<https://purl.imsglobal.org/caliper/DateTimeResponse>

Term  
DateTimeResponse

Supertype  
[Response](#Response)

Properties  
`DateTimeResponse` inherits all properties defined by its supertype [Response](#Response), of which `id` and `type` are required. `DateTimeResponse` is also provisioned with the optional property `dateTimeSelected`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *DateTimeResponse*. | Required |
| dateTimeSelected | DateTime | The DateTime selected in response to the question. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/surveys/100/questionnaires/30/items/4/users/554433/responses/4",
  "type": "DateTimeResponse",
  "dateTimeSelected": "2018-12-15T06:00:00.000Z",
  "startedAtTime": "2018-08-01T05:55:48.000Z",
  "endedAtTime": "2018-08-01T06:00:00.000Z",
  "duration": "PT4M12S",
  "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 79  - DateTimeResponse JSON-LD

### B.18 DigitalResource

A Caliper `DigitalResource` is a generic type that represents digital content. Utilize `DigitalResource` only if no suitable subtype exists to represent the resource being described.

IRI  
<https://purl.imsglobal.org/caliper/DigitalResource>

Term  
DigitalResource

Supertype  
[Entity](#Entity)

Subtypes  
[AssignableDigitalResource](#assignabledigitalresource), [Chapter](#Chapter), [DigitalResourceCollection](#DigitalResourceCollection), [Document](#Document), [Frame](#Frame), [LtiLink](#LtiLink), [MediaLocation](#medialocation), [MediaObject](#mediaobject), [Message](#Message), [Page](#Page), [QuestionnaireItem](#QuestionnaireItem), [SurveyInvitation](#SurveyInvitation), [WebPage](#WebPage)

Properties  
`DigitalResource` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `DigitalResource` is also provisioned with the additional properties `creators`, `mediaType`, `keywords`, `learningObjectives`, `isPartOf`, `datePublished`, and `version`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *DigitalResource*. | Required |
| storageName | string | The name of resource when stored in a file system. | Optional |
| creators | Array | An ordered collection of [Agent](#Agent) entities, typically of type [Person](#Person), that are responsible for bringing resource into being. Each array item *MUST* be expressed either as an object or as a string corresponding to the item's IRI. | Optional |
| mediaType | string | A string value drawn from the list of [IANA](https://www.iana.org/assignments/media-types/media-types.xhtml) approved media types and subtypes that identifies the file format of the resource. | Optional |
| keywords | Array | An ordered collection of one or more string values that represent tags or labels used to identify the resource. | Optional |
| learningObjectives | Array | An ordered collection of one or more [LearningObjective](#LearningObjective) entities that describe what a learner is expected to comprehend or accomplish after engaging with the resource. Each array item *MUST* be expressed either as an object or as a string corresponding to the item's IRI. | Optional |
| isPartOf | [Entity](#Entity) \| [IRI](#iriDef) | A related [Entity](#Entity) that includes or incorporates the resource as a part of its whole. The `isPartOf` value *MUST* be expressed either as an object or as a string corresponding to the associated entity's IRI. | Optional |
| datePublished | DateTime | An ISO 8601 date and time value expressed with millisecond precision that provides the publication date of the resource. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| version | string | A string value that designates the current form or version of the resource. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/resources/1/syllabus.pdf",
  "type": "DigitalResource",
  "name": "Course Syllabus",
  "storageName": "fall-2016-syllabus.pdf",
  "mediaType": "application/pdf",
  "creators": [
    {
      "id": "https://example.edu/users/223344",
      "type": "Person"
    }
  ],
  "isPartOf": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/resources/1",
    "type": "DigitalResourceCollection",
    "name": "Course Assets",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1",
      "type": "CourseSection"
    }
  },
  "dateCreated": "2016-08-02T11:32:00.000Z"
}
```

Figure 80  - DigitalResource JSON-LD

### B.19 DigitalResourceCollection

A Caliper `DigitalResourceCollection` represents an ordered collection of [DigitalResource](#digitalresource) entities.

IRI  
<https://purl.imsglobal.org/caliper/DigitalResourceCollection>

Term  
DigitalResourceCollection

Supertypes  
[Collection](#Collection), [DigitalResource](#digitalresource)

Subtypes  
[Assessment](#Assessment), [Forum](#Forum), [Questionnaire](#Questionnaire), [Thread](#Thread)

Properties  
`DigitalResourceCollection` inherits all properties defined by its supertypes [Collection](#Collection) and [DigitalResource](#digitalresource), of which `id`, and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *DigitaResourceCollection*. | Required |
| items | Array | An ordered collection of [DigitalResource](#digitalresource) entities. Each array item *MUST* be expressed either as an object or as a string corresponding to the item's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/resources/2",
  "type": "DigitalResourceCollection",
  "name": "Video Collection",
  "keywords": ["collection", "videos"],
  "items": [
    {
      "id": "https://example.edu/videos/1225",
      "type": "VideoObject",
      "mediaType": "video/ogg",
      "name": "Introduction to 1EdTech Caliper",
      "storageName": "caliper-intro.ogg",
      "dateCreated": "2016-08-01T06:00:00.000Z",
      "duration": "PT1H12M27S",
      "version": "1.1"
    },
    {
      "id": "https://example.edu/videos/5629",
      "type": "VideoObject",
      "mediaType": "video/ogg",
      "name": "1EdTech Caliper Activity Profiles",
      "storageName": "caliper-activity-profiles.ogg",
      "dateCreated": "2016-08-01T06:00:00.000Z",
      "duration": "PT55M13S",
      "version": "1.1.1"
    }
  ],
  "isPartOf": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "subOrganizationOf": {
      "id": "https://example.edu/terms/201601/courses/7",
      "type": "CourseOffering"
    }
  },
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "dateModified": "2016-09-02T11:30:00.000Z"
}
```

Figure 81  - DigitalResourceCollection JSON-LD

### B.20 Document

A Caliper `Document` represents textual content.

IRI  
<http://purl.imsglobal.org/caliper/Document>

Term  
Document

Supertype  
[DigitalResource](#digitalresource)

Properties  
`Document` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Document*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/etexts/201.epub",
  "type": "Document",
  "name": "1EdTech Caliper Implementation Guide",
  "mediaType": "application/epub+zip",
  "creators": [
    {
      "id": "https://example.edu/people/12345",
      "type": "Person"
    },
    {
      "id": "https://example.com/staff/56789",
      "type": "Person"
    }
  ],
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "datePublished": "2016-10-01T06:00:00.000Z",
  "version": "1.1"
}
```

Figure 82  - Document JSON-LD

### B.21 FillinBlankResponse

A Caliper `FillinBlankResponse` represents a response to an [AssessmentItem](#assessmentitem) in which a respondent is asked to provide one or more words, expressions or short phrases that correctly completes a statement.

IRI  
<http://purl.imsglobal.org/caliper/FillinBlankResponse>

Term  
FillinBlankResponse

Supertype  
[Response](#Response)

Properties  
`FillinBlankResponse` inherits all properties defined by its supertype [Response](#Response), of which `id` and `type` are required. `FillinBlankResponse` is also provisioned with the optional property `values`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *FillinBlankResponse*. | Required |
| values | Array | An ordered collection of one or more string values representing words, expressions or short phrases that constitute the "fill in the blank" response. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/1/users/554433/responses/1",
  "type": "FillinBlankResponse",
  "attempt": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/1/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "assignable": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/1",
      "type": "AssessmentItem",
      "isPartOf": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
        "type": "Assessment"
      }
    },
    "count": 1,
    "startedAtTime": "2016-11-15T10:15:02.000Z",
    "endedAtTime": "2016-11-15T10:15:12.000Z"
  },
  "dateCreated": "2016-11-15T10:15:12.000Z",
  "startedAtTime": "2016-11-15T10:15:02.000Z",
  "endedAtTime": "2016-11-15T10:15:12.000Z",
  "values": [ "data interoperability", "semantic interoperability" ]
}
```

Figure 83  - FillinBlankResponse JSON-LD

### B.22 Forum

A Caliper `Forum` represents a channel or virtual space in which group discussions take place. A `Forum` typically comprises one or more threaded conversations to which members can subscribe, post messages and reply to other messages.

IRI  
<https://purl.imsglobal.org/caliper/Forum>

Term  
Forum

Supertype  
[DigitalResourceCollection](#DigitalResourceCollection)

Properties  
`Forum` inherits all properties defined by its supertype [DigitalResourceCollection](#DigitalResourceCollection), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Forum*. | Required |
| items | Array | An ordered collection of [Thread](#Thread) entities. Each array item *MUST* be expressed either as an object or as a string corresponding to the item's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1",
  "type": "Forum",
  "name": "Caliper Forum",
  "items": [
    {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1/topics/1",
      "type": "Thread",
      "name": "Caliper Information Model",
      "dateCreated": "2016-11-01T09:30:00.000Z"
    },
    {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1/topics/2",
      "type": "Thread",
      "name": "Caliper Sensor API",
      "dateCreated": "2016-11-01T09:30:00.000Z"
    },
    {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1/topics/3",
      "type": "Thread",
      "name": "Caliper Certification",
      "dateCreated": "2016-11-01T09:30:00.000Z"
    }
  ],
  "isPartOf": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "subOrganizationOf": {
      "id": "https://example.edu/terms/201601/courses/7",
      "type": "CourseOffering"
    }
  },
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "dateModified": "2016-09-02T11:30:00.000Z"
}
```

Figure 84  - Forum JSON-LD

### B.23 Frame

A Caliper `Frame` represents a part, portion or segment of a [DigitalResource](#digitalresource).

IRI  
<https://purl.imsglobal.org/caliper/Frame>

Term  
Frame

Supertypes  
[DigitalResource](#digitalresource)

Properties  
`Frame` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id`, and `type` are required. `Frame` is also provisioned with the optional property `index`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Frame*. | Required |
| index | integer | A non-negative integer that represents the position of the `Frame`. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/etexts/201?index=2502",
  "type": "Frame",
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "index": 2502,
  "isPartOf": {
    "id": "https://example.edu/etexts/201",
    "type": "Document",
    "name": "1EdTech Caliper Implementation Guide",
    "version": "1.1"
  }
} 
```

Figure 85  - Frame JSON-LD

### B.24 Group

A Caliper `Group` represents an ad-hoc, informal or short-lived collection of people organized for some common educational or social purpose. A `Group` can act as an [Agent](#Agent). It can be linked both to a parent [Organization](#Organization) and to its `members`.

IRI  
<http://purl.imsglobal.org/caliper/Group>

Term  
Group

Supertype  
[Organization](#Organization)

Properties  
`Group` inherits all properties defined by its supertype [Organization](#Organization), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Group*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/groups/2",
  "type": "Group",
  "name": "Discussion Group 2",
  "subOrganizationOf": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "subOrganizationOf": {
      "id": "https://example.edu/terms/201601/courses/7",
      "type": "CourseOffering"
    }
  },
  "members": [
    {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    {
      "id": "https://example.edu/users/778899",
      "type": "Person"
    },
    {
      "id": "https://example.edu/users/445566",
      "type": "Person"
    },
    {
      "id": "https://example.edu/users/667788",
      "type": "Person"
    },
    {
      "id": "https://example.edu/users/889900",
      "type": "Person"
    }
  ],
  "dateCreated": "2016-11-01T06:00:00.000Z"
}
```

Figure 86  - Group JSON-LD

### B.25 HighlightAnnotation

A Caliper `HighlightAnnotation` represents the act of marking a particular segment of a [DigitalResource](#digitalresource) between two known coordinates.

IRI  
<http://purl.imsglobal.org/caliper/HighlightAnnotation>

Term  
HighlightAnnotation

Supertype  
[Annotation](#Annotation)

Properties  
`HighlightAnnotation` inherits all the properties and requirements defined for its supertype [Annotation](#Annotation), of which `id` and `type` are required. `HighlightAnnotation` is also provisioned with the optional property `selectionText`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *HighlightAnnotation*. | Required |
| selectionText | string | A string value representing a plain-text rendering of the highlighted segment of the annotated [DigitalResource](#digitalresource). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/users/554433/etexts/201/highlights/20",
  "type": "HighlightAnnotation",
  "annotator": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "annotated": {
    "id": "https://example.edu/etexts/201",
    "type": "Document"
  },
  "selection": {
    "type": "TextPositionSelector",
    "start": 2300,
    "end": 2370
  },
  "selectionText": "ISO 8601 formatted date and time expressed with millisecond precision.",
  "dateCreated": "2016-08-01T06:00:00.000Z"
}
```

Figure 87  - HighlightAnnotation JSON-LD

### B.26 ImageObject

A Caliper `ImageObject` represents an image file.

IRI  
<http://purl.imsglobal.org/caliper/ImageObject>

Term  
ImageObject

Supertype  
[MediaObject](#mediaobject)

Properties  
`ImageObject` inherits all properties defined by its supertype [MediaObject](#mediaobject), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *ImageObject*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/images/caliper_lti.jpg",
  "type": "ImageObject",
  "name": "1EdTech Caliper/LTI Integration Work Flow",
  "mediaType": "image/jpeg",
  "dateCreated": "2016-09-01T06:00:00.000Z"
}
```

Figure 88  - ImageObject JSON-LD

### B.27 LearningObjective

A Caliper `LearningObjective` represents a brief statement of what a learner should know or be able to perform after completing a unit of instruction or a period of learning.

IRI  
[http://purl.imsglobal.org/caliper/LearningObjective](http://purl.imsglobal.org/caliper/LearningObjective%3C)

Term  
LearningObjective

Supertype  
[Entity](#Entity)

Properties  
`LearningObjective` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. Profile-specific type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *LearningObjective*. | Required |

### B.28 LikertScale

A Caliper `LikertScale` models a Likert scale employed in order to capture some likert rating.

IRI  
<https://purl.imsglobal.org/caliper/LikertScale>

Term  
LikertScale

Supertype  
[Scale](#Scale)

Properties  
`LikertScale` inherits all properties defined by its supertype [Scale](#Scale), of which `id` and `type` are required. `LikertScale` is also provisioned with the additional properties `scalePoints`, `itemLabels`, and `itemValues`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *LikertScale*. | Required |
| scalePoints | integer | A integer value used to determine the amount of points on the `LikertScale`. | Optional |
| itemLabels | Array | The ordered list of labels for each point on the scale. The values *MUST* be cast as strings. | Optional |
| itemValues | Array | The ordered list of values for each point on the scale. The values *MUST* be cast as strings. | Optional |

``` json
{
    "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
    "id": "https://example.edu/scale/2",
    "type": "LikertScale",
    "scalePoints": 4,
    "itemLabels": ["Strongly Disagree", "Disagree", "Agree", "Strongly Agree"],
    "itemValues": ["-2", "-1", "1", "2"]
}
```

Figure 89  - LikertScale JSON-LD

### B.29 Link

The `Link` entity represents a URL that might be a UI workflow or service endpoint (transient or otherwise), and not necessarily a proper [DigitalResource](#digitalresource) (such as a [WebPage](#WebPage) or [LtiLink](#LtiLink)).

IRI  
<https://purl.imsglobal.org/caliper/Link>

Term  
Link

Supertype  
[Entity](#Entity)

Properties  
`Link` inherits all properties defined by its supertype [Entity](#Entity), of which `id`, and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](%0A%20%20%20%20%20%20%20%20%20%20%20%20#termDef) | The string value *MUST* be set to *Link*. | Required |

``` json
{
    "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
    "id": "https://example.edu/terms/201801/courses/7/sections/1/pages/1",
    "type": "Link"
}
```

Figure 90  - Link JSON-LD

### B.30 LtiLink

The `LtiLink` entity represents a [DigitalResource](#digitalresource) that must be retrieved from an external tool application via an LTI request message. It is, effectively, a [DigitalResource](#digitalresource) that requires use of LTI for access.

IRI  
https://purl.imsglobal.org/caliper/LtiLink

Term  
LtiLink

Supertype  
[DigitalResource](#digitalresource)

Properties  
`LtiLink` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. `LtiLink` is also provisioned with a `messageType` property. Profile-specific type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](%0A%20%20%20%20%20%20%20%20%20%20%20%20#termDef) | The string value *MUST* be set to *LtiLink*. | Required |
| messageType | [Term](#termDef) | If present, the string value *MUST* be set to the term name of the LTI message type used to gain access to this LTI resource link (including but not limited to, *LtiResourceLinkRequest* or *LtiDeepLinkingRequest*, *LtiDeepLinkingResponse*). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://tool.com/link/123",
  "type": "LtiLink",
  "messageType": "LtiResourceLinkRequest"
}
```

Figure 91  - LtiLink JSON-LD

### B.31 LtiSession

A Caliper `LtiSession` represents an [LTI](#ltiDef) platform user session.

IRI  
<https://purl.imsglobal.org/caliper/LtiSession>

Term  
LtiSession

Supertype  
[Session](#Session)

Properties  
`LtiSession` inherits all properties defined by its supertype [Session](#Session), of which `id` and `type` are required. `LtiSession` is also provisioned with the optional property `messageParameters`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *LtiSession*. | Required |
| messageParameters | Object | A map of [LTI](#ltiDef)-specified message parameters that provide platform-related contextual information. [LTI](#ltiDef) message parameters of whatever type (i.e., required, recommended, optional, custom and extension) *MAY* be referenced. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/lti/sessions/b533eb02823f31024e6b7f53436c42fb99b31241",
  "type": "LtiSession",
    "user": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
  },
  "dateCreated": "2018-11-15T10:15:00.000Z",
  "startedAtTime": "2018-11-15T10:15:00.000Z",
  "messageParameters": {
     "iss": "https://example.edu",
     "sub": "https://example.edu/users/554433",
     "aud": ["https://example.com/lti/tool"],
     "exp": 1510185728,
     "iat": 1510185228,
     "azp": "962fa4d8-bcbf-49a0-94b2-2de05ad274af",
     "nonce": "fc5fdc6d-5dd6-47f4-b2c9-5d1216e9b771",
     "name": "Ms Jane Marie Doe",
     "given_name": "Jane",
     "family_name": "Doe",
     "middle_name": "Marie",
     "picture": "https://example.edu/jane.jpg",
     "email": "jane@example.edu",
     "locale": "en-US",
     "https://purl.imsglobal.org/spec/lti/claim/deployment_id": "07940580-b309-415e-a37c-914d387c1150",
     "https://purl.imsglobal.org/spec/lti/claim/message_type": "LtiResourceLinkRequest",
     "https://purl.imsglobal.org/spec/lti/claim/version": "1.3.0",
     "https://purl.imsglobal.org/spec/lti/claim/roles": [
        "http://purl.imsglobal.org/vocab/lis/v2/institution/person#Student",
        "http://purl.imsglobal.org/vocab/lis/v2/membership#Learner",
        "http://purl.imsglobal.org/vocab/lis/v2/membership#Mentor"
     ],
     "https://purl.imsglobal.org/spec/lti/claim/role_scope_mentor": [
        "http://purl.imsglobal.org/vocab/lis/v2/institution/person#Administrator"
     ],
     "https://purl.imsglobal.org/spec/lti/claim/context": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1",
        "label": "CPS 435-01",
        "title": "CPS 435 Learning Analytics, Section 01",
        "type": ["http://purl.imsglobal.org/vocab/lis/v2/course#CourseSection"]
     },
     "https://purl.imsglobal.org/spec/lti/claim/resource_link": {
        "id": "200d101f-2c14-434a-a0f3-57c2a42369fd",
        "description": "Assignment to introduce who you are",
        "title": "Introduction Assignment"
     },
     "https://purl.imsglobal.org/spec/lti/claim/tool_platform": {
        "guid": "https://example.edu",
        "contact_email": "support@example.edu",
        "description": "An Example Tool Platform",
        "name": "Example Tool Platform",
        "url": "https://example.edu",
        "product_family_code": "ExamplePlatformVendor-Product",
        "version": "1.0"
     },
     "https://purl.imsglobal.org/spec/lti/claim/launch_presentation": {
        "document_target": "iframe",
        "height": 320,
        "width": 240,
        "return_url": "https://example.edu/terms/201801/courses/7/sections/1/pages/1"
     },
     "https://purl.imsglobal.org/spec/lti/claim/custom": {
        "xstart": "2017-04-21T01:00:00Z",
        "request_url": "https://tool.com/link/123"
     },
     "https://purl.imsglobal.org/spec/lti/claim/lis": {
        "person_sourcedid": "example.edu:71ee7e42-f6d2-414a-80db-b69ac2defd4",
        "course_offering_sourcedid": "example.edu:SI182-F18",
        "course_section_sourcedid": "example.edu:SI182-001-F18"
     },
     "http://www.ExamplePlatformVendor.com/session": {
        "id": "89023sj890dju080"
     }
  }
}
```

Figure 92  - LtiSession JSON-LD

### B.32 MediaLocation

A Caliper `MediaLocation` provides the current playback position in a [MediaObject](#mediaobject) such as an [AudioObject](#audioobject) or [VideoObject](#videoobject).

IRI  
<http://purl.imsglobal.org/caliper/MediaLocation>

Term  
MediaLocation

Supertype  
[DigitalResource](#digitalresource)

Properties  
`MediaLocation` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. `MediaLocation` is also provisioned with the optional property `currentTime`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *MediaLocation*. | Required |
| currentTime | Duration | A time interval or duration that represents the current playback position measured from the beginning of an [AudioObject](#audioobject) or [VideoObject](#videoobject). If a `currentTime` is specified the value *MUST* conform to the ISO 8601 duration format. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/videos/1225",
  "type": "MediaLocation",
  "currentTime": "PT30M54S",
  "dateCreated": "2016-08-01T06:00:00.000Z"
}
```

Figure 93  - MediaLocation JSON-LD

### B.33 MediaObject

A Caliper `MediaObject` represents a generic piece of media content. Utilize `MediaObject` only if no suitable subtype exists to represent the resource being described.

IRI  
<https://purl.imsglobal.org/caliper/MediaObject>

Term  
MediaObject

Supertype  
[DigitalResource](#digitalresource)

Subtypes  
[AudioObject](#audioobject), [ImageObject](#ImageObject), [VideoObject](#videoobject)

Properties  
`MediaObject` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. `MediaObject` is also provisioned with the optional property `duration`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *MediaObject*. | Required |
| duration | Duration | An optional time interval that represents the total time required to view and/or listen to the `MediaObject` at normal speed. If a duration is specified the value *MUST* conform to the ISO 8601 duration format. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/media/54321",
  "type": "MediaObject",
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "dateModified": "2016-09-02T11:30:00.000Z",
  "duration": "PT1H17M50S"
}
```

Figure 94  - MediaObject JSON-LD

### B.34 Membership

A Caliper `Membership` describes the relationship between an [Organization](#Organization) and an [Agent](#Agent), typically a [Person](#Person) (i.e., a `member`) in terms of the roles assigned and current status.

IRI  
<http://purl.imsglobal.org/caliper/Membership>

Term  
Membership

Supertype  
[Entity](#Entity)

Properties  
`Membership` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `Membership` is also provisioned with four additional optional properties: `organization`, `member`, `roles`, and `status`. Profile-specific type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Membership*. | Required |
| organization | [Organization](#Organization) \| [IRI](#iriDef) | The [Organization](#Organization) associated with the `Membership`. The `Organization` value *MUST* be expressed either as an object or as a string corresponding to the organization's [IRI](#iriDef). | Optional |
| member | [Person](#Person) \| [IRI](#iriDef) | The [Person](#Person) associated with this `Membership`. The `member` value *MUST* be expressed either as an object or as a string corresponding to the member's [IRI](#iriDef). | Optional |
| roles | Array | An ordered collection of organizational roles assigned to the `member`. Role values are limited to the list of Caliper defined [role](#lis-roles) terms. Whenever a subrole is specified, the core context role *SHOULD* also be included; for example, a role of *Instructor#TeachingAssistant* should always be accompanied by the *Instructor* role. | Optional |
| status | [Term](#termDef) | A string value that indicates the current standing of the `member`. If a status is specified, the value be chosen from the list of Caliper defined [statuses](#lis-statuses). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/rosters/1/members/554433",
  "type": "Membership",
  "member": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "organization": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "subOrganizationOf": {
      "id": "https://example.edu/terms/201601/courses/7",
      "type": "CourseOffering"
    }
  },
  "roles": [ "Learner" ],
  "status": "Active",
  "dateCreated": "2016-11-01T06:00:00.000Z"
}
```

Figure 95  - Membership JSON-LD

### B.35 Message

A Caliper `Message` is a digital form of written communication sent to a recipient. A series of messages may constitute a [Thread](#Thread) if they share a common subject and are connected by a reply or by date relationships.

IRI  
<http://purl.imsglobal.org/caliper/Message>

Term  
Message

Supertype  
[DigitalResource](#digitalresource)

Properties  
`Message` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. `Message` is also provisioned with three additional optional properties: `replyTo`, `body`, and `attachments`. Profile-specific type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Message*. | Required |
| replyTo | [Message](#message) \| [IRI](#iriDef) | A `Message` that represents the post to which this `Message` is directed in reply. The `replyTo` value *MUST* be expressed either as an object or as a string corresponding to the associated message's [IRI](#iriDef). | Optional |
| body | string | A string value comprising a plain-text rendering of the `body` content of the `Message`. | Optional |
| attachments | Array | An ordered collection of one or more [DigitalResource](#digitalresource) entities attached to this `Message`. Each array item *MUST* be expressed either as an object or as a string corresponding to the item's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2/topics/1/messages/3",
  "type": "Message",
  "creators": [
    {
      "id": "https://example.edu/users/778899",
      "type": "Person"
    }
  ],
  "body": "The Caliper working group provides a set of Caliper Sensor reference implementations for the purposes of education and experimentation.  They have not been tested for use in a production environment.  See the Caliper Implementation Guide for more details.",
  "replyTo": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2/topics/1/messages/2",
    "type": "Message"
  },
  "isPartOf": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2/topics/1",
    "type": "Thread",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/2",
      "type": "Forum"
    }
  },
  "attachments": [
    {
      "id": "https://example.edu/etexts/201.epub",
      "type": "Document",
      "name": "1EdTech Caliper Implementation Guide",
      "dateCreated": "2016-10-01T06:00:00.000Z",
      "version": "1.1"
    }
  ],
  "dateCreated": "2016-11-15T10:15:30.000Z"
}
```

Figure 96  - Message with ReplyTo JSON-LD

### B.36 MultipleChoiceResponse

A Caliper `MultipleChoiceResponse` represents a response to an [AssessmentItem](#assessmentitem) in which a respondent is asked to provide the best possible answer from a list of choices.

IRI  
<http://purl.imsglobal.org/caliper/MultipleChoiceResponse>

Term  
MultipleChoiceResponse

Supertype  
[Response](#Response)

Properties  
`MultipleChoiceResponse` inherits all properties defined by its supertype [Response](#Response), of which `id` and `type` are required. `MultipleChoiceResponse` is also provisioned with the optional property `value`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *MultipleChoiceResponse*. | Required |
| value | string | A string value that represents the selected option. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/2/users/554433/responses/1",
  "type": "MultipleChoiceResponse",
  "attempt": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/2/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "assignable": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/2",
      "type": "AssessmentItem",
      "isPartOf": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
        "type": "Assessment"
      }
    },
    "count": 1,
    "startedAtTime": "2016-11-15T10:15:14.000Z",
    "endedAtTime": "2016-11-15T10:15:20.000Z"
  },
  "dateCreated": "2016-11-15T10:15:20.000Z",
  "startedAtTime": "2016-11-15T10:15:14.000Z",
  "endedAtTime": "2016-11-15T10:15:20.000Z",
  "value": "C"
}
```

Figure 97  - MultipleChoiceResponse JSON-LD

### B.37 MultipleResponseResponse

A Caliper `MultipleResponseResponse` represents a response to an [AssessmentItem](#assessmentitem) in which a respondent is asked to select more than one correct answer from a list of choices.

IRI  
<http://purl.imsglobal.org/caliper/MultipleResponseResponse>

Term  
MultipleResponseResponse

Supertype  
[Response](#Response)

Properties  
`MultipleResponseResponse` inherits all properties defined by its supertype [Response](#Response), of which `id` and `type` are required. `MultipleResponseResponse` is also provisioned with the optional property `values`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *MultipleResponseResponse*. | Required |
| values | Array | An ordered collection of one or more selected options *MAY* be specified | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3/users/554433/responses/1",
  "type": "MultipleResponseResponse",
  "attempt": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "assignable": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/3",
      "type": "AssessmentItem",
      "isPartOf": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
        "type": "Assessment"
      }
    },
    "count": 1,
    "startedAtTime": "2016-11-15T10:15:22.000Z",
    "endedAtTime": "2016-11-15T10:15:30.000Z"
  },
  "dateCreated": "2016-11-15T10:15:22.000Z",
  "startedAtTime": "2016-11-15T10:15:22.000Z",
  "endedAtTime": "2016-11-15T10:15:30.000Z",
  "values": [ "A", "D", "E" ]
}
```

Figure 98  - MultipleResponseResponse JSON-LD

### B.38 MultiselectQuestion

A Caliper `MultiselectQuestion` represents a form of a closed-end question type with a pre-defined set of responses where a respondent can choose multiple items in the set.

IRI  
<https://purl.imsglobal.org/caliper/MultiselectQuestion>

Term  
MultiselectQuestion

Supertype  
[Question](#Question)

Properties  
`MultiselectQuestion` inherits all properties defined by its supertype [Question](#Question), of which `id` and `type` are required. `MultiselectQuestion` is also provisioned with the optional properties `points`, `itemLabels`, and `itemValues`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *MultiselectQuestion*. | Required |
| points | integer | A integer value used to determine the amount of points on the `MultiselectQuestion`. | Optional |
| itemLabels | Array | The list of labels that describe the set of selectable question options. Each label *MUST* be cast as a string. | Optional |
| itemValues | Array | The list of values associated with the set of selectable question options. Each value *MUST* be cast as a string. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/surveys/100/questionnaires/30/items/4/question",
  "type": "MultiselectQuestion",
  "questionPosed": "What do you want to study today?",
  "points": 4,
  "itemLabels": ["Calculus", "Number theory", "Combinatorics", "Algebra"],
  "itemValues": [
    "https://example.edu/terms/201801/courses/7/sections/1/objectives/1",
    "https://example.edu/terms/201801/courses/7/sections/1/objectives/2",
    "https://example.edu/terms/201801/courses/7/sections/1/objectives/3",
    "https://example.edu/terms/201801/courses/7/sections/1/objectives/4"
  ]
}
```

Figure 99  - MultiselectQuestion JSON-LD

### B.39 MultiselectResponse

A Caliper `MultiselectResponse` represents a response to a [MultiselectQuestion](#MultiselectQuestion) in which the respondent is permitted to choose one or more options from a pre-defined set of responses.

IRI  
<https://purl.imsglobal.org/caliper/MultiselectResponse>

Term  
MultiselectResponse

Supertype  
[Response](#Response)

Properties  
`MultiselectResponse` inherits all properties defined by its supertype [Response](#Response), of which `id` and `type` are required. `MultiselectResponse` is also provisioned with the optional property `selections`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *MultiselectResponse*. | Required |
| selections | Array | An array of the values representing the rater's selected responses. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/surveys/100/questionnaires/30/items/5/users/554433/responses/5",
  "type": "MultiselectResponse",
  "selections": [
    "https://example.edu/terms/201801/courses/7/sections/1/objectives/1",
    "https://example.edu/terms/201801/courses/7/sections/1/objectives/2"
  ],
  "startedAtTime": "2018-08-01T05:55:48.000Z",
  "endedAtTime": "2018-08-01T06:00:00.000Z",
  "duration": "PT4M12S",
  "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 100  - MultiselectResponse JSON-LD

### B.40 MultiselectScale

A Caliper `MultiselectScale` models a scale used to capture one or more rating options.

IRI  
<https://purl.imsglobal.org/caliper/MultiselectScale>

Term  
MultiselectScale

Supertype  
[Scale](#Scale)

Properties  
`MultiselectScale` inherits all properties defined by its supertype [Scale](#Scale), of which`id`, and `type` are required. `MultiselectScale` is also provisioned with six additional properties `scalePoints`, `itemLabels`, `itemValues`, `isOrderedSelection`, `minSelections`, and `maxSelections`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *MultiselectScale*. | Required |
| scalePoints | integer | A integer value used to determine the amount of points on the `MultiselectScale`. | Optional |
| itemLabels | Array | The ordered list of labels for each point on the scale. The values *MUST* be cast as strings. | Optional |
| itemValues | Array | The ordered list of values for each point on the scale. The values *MUST* be cast as strings. | Optional |
| isOrderedSelection | boolean | Indicates whether the order of the selected items is important. | Optional |
| minSelections | integer | Indicates the minimum number of selections that can be chosen. | Optional |
| maxSelections | integer | Indicates the maximum number of selections that can be chosen. | Optional |

``` json
{
    "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
    "id": "https://example.edu/scale/3",
    "type": "MultiselectScale",
    "scalePoints": 5,
    "itemLabels": ["😁", "😃", "😐", "😕", "😟"],
    "itemValues": ["superhappy", "happy", "indifferent", "unhappy", "disappointed"],
    "isOrderedSelection": false,
    "minSelections": 1,
    "maxSelections": 5,
    "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 101  - MultiselectScale JSON-LD

### B.41 NumericScale

A Caliper `NumericScale` models a numeric scale used to capture some rating.

IRI  
<https://purl.imsglobal.org/caliper/NumericScale>

Term  
NumericScale

Supertype  
[Scale](#Scale)

Properties  
`NumericScale` inherits all properties defined by its supertype [Scale](#Scale), of which `id` and `type` are required. `NumericScale` is also provisioned with the additional properties `minValue`, `minLabel`, `maxValue`, `maxLabel`, and `valueStep`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *NumericScale*. | Required |
| minValue | decimal | A decimal value used to determine the minimum value of the `NumericScale`. | Optional |
| minLabel | string | The label for the minimum value. | Optional |
| maxValue | decimal | A decimal value used to determine the maximum value of the `NumericScale`. | Optional |
| maxLabel | string | The label for the maximum value. | Optional |
| step | decimal | Indicates the decimal step used for determining the options between the minimum and maximum values. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/scale/4",
  "type": "NumericScale",
  "minValue": 0.0,
  "minLabel": "Disliked",
  "maxValue": 10.0,
  "maxLabel": "Liked",
  "step": 0.5,
  "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 102  - NumericScale JSON-LD

### B.42 OpenEndedQuestion

A Caliper `OpenEndedQuestion` represents a question with no pre-defined response. Respondents can record their response in the form of qualitative feedback with no length limit imposed.

IRI  
<https://purl.imsglobal.org/caliper/OpenEndedQuestion>

Term  
OpenEndedQuestion

Supertype  
[Question](#Question)

Properties  
`OpenEndedQuestion` inherits all properties defined by its supertype [Question](#Question), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *OpenEndedQuestion*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/surveys/100/questionnaires/30/items/2/question",
  "type": "OpenEndedQuestion",
  "questionPosed": "What would you change about your course?"
}
```

Figure 103  - OpenEndedQuestion JSON-LD

### B.43 OpenEndedResponse

A Caliper `OpenEndedResponse` represents a respondent's response to a `OpenEndedQuestion`.

IRI  
<https://purl.imsglobal.org/caliper/OpenEndedResponse>

Term  
OpenEndedResponse

Supertype  
[Response](#Response)

Properties  
`OpenEndedResponse` inherits all properties defined by its supertype [Response](#Response), of which `id` and `type` are required. `QuestionnaireItem` is also provisioned with the optional property `value`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *OpenEndedResponse*. | Required |
| value | string | the textual value of the response. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/surveys/100/questionnaires/30/items/2/users/554433/responses/2",
  "type": "OpenEndedResponse",
  "value": "I feel that ...",
  "startedAtTime": "2018-08-01T05:55:48.000Z",
  "endedAtTime": "2018-08-01T06:00:00.000Z",
  "duration": "PT4M12S",
  "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 104  - OpenEndedResponse JSON-LD

### B.44 Organization

A Caliper `Organization` represents a formal collection of people organized for some common educational, social or administrative purpose. An `Organization` can act as an [Agent](#Agent). It can be linked both to a parent `Organization` and to its `members`.

IRI  
<http://purl.imsglobal.org/caliper/Organization>

Term  
Organization

Supertype  
[Agent](#Agent)

Subtypes  
[CourseOffering](#CourseOffering), [CourseSection](#CourseSection), [Group](#Group)

Properties  
`Organization` inherits all properties defined by its supertype [Agent](#Agent), of which `id` and `type` are required. `Organization` is also provisioned with two additional properties: `subOrganizationOf` and `members`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Organization*. | Required |
| subOrganizationOf | [Organization](#Organization) \| [IRI](#iriDef) | The parent `Organization` of this `Organization`. The `subOrganizationOf` value *MUST* be expressed either as an object or as a string corresponding to the parent organization's [IRI](#iriDef). | Optional |
| members | Array | An ordered collection of [Agent](#Agent) entities. Each array item *MUST* be expressed either as an object or as a string corresponding to the item's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/colleges/1/depts/1",
  "type": "Organization",
  "name": "Computer Science Department",
  "subOrganizationOf": {
    "id": "https://example.edu/colleges/1",
    "type": "Organization",
    "name": "College of Engineering"
  }
}
```

Figure 105  - Organization JSON-LD

### B.45 Page

A Caliper `Page` represents an item of paginated content.

IRI  
<http://purl.imsglobal.org/caliper/Page>

Term  
Page

Supertype  
[DigitalResource](#digitalresource)

Properties  
`Page` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Page*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.com/#/texts/imscaliperimplguide/cfi/6/10!/4/2/2/2@0:0",
  "type": "Page",
  "name": "Page 5",
  "isPartOf": {
    "id": "https://example.com/#/texts/imscaliperimplguide/cfi/6/10",
    "type": "Chapter",
    "name": "Chapter 1",
    "isPartOf": {
      "id": "https://example.com/#/texts/imscaliperimplguide",
      "type": "Document",
      "name": "1EdTech Caliper Implementation Guide",
      "dateCreated": "2016-10-01T06:00:00.000Z",
      "version": "1.1"
    }
  }
}
```

Figure 106  - Page JSON-LD

### B.46 Person

A Caliper `Person` represents a human being, alive or deceased, real or imaginary.

IRI  
<http://purl.imsglobal.org/caliper/Person>

Term  
Person

Supertype  
[Agent](#Agent)

Properties  
`Person` inherits all properties defined by its supertype [Agent](#Agent), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Person*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/users/554433",
  "type": "Person",
  "otherIdentifiers": [
    {
      "type": "SystemIdentifier",
      "identifier": "example.edu:71ee7e42-f6d2-414a-80db-b69ac2defd4",
      "identifierType": "LisSourcedId"
    },
    {
      "type": "SystemIdentifier",
      "identifier": "https://example.edu/users/554433",
      "identifierType": "LtiUserId",
      "source":  {
        "id": "https://example.edu",
        "type": "SoftwareApplication"
      }
    },
    {
      "type": "SystemIdentifier",
      "identifier": "jane@example.edu",
      "identifierType": "EmailAddress",
      "source": "https://example.edu"
    },
    {
      "type": "SystemIdentifier",
      "identifier": "4567",
      "identifierType": "SystemId",
      "extensions": {
        "com.examplePlatformVendor.identifier_type": "UserIdentifier"
      }
    }
  ],
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "dateModified": "2016-09-02T11:30:00.000Z"
}
```

Figure 107  - Person JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "http://purl.imsglobal.org/caliper/Person",
  "type": "Person"
}
```

Figure 108  - Person Anonymous JSON-LD

### B.47 Query

A Caliper `Query` models search criteria created by an `actor` that targets a searchable resource.

IRI  
<https://purl.imsglobal.org/caliper/Query>

Term  
Query

Supertype  
[Entity](#Entity)

Properties  
`Query` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `Query` is also provisioned with three additional properties: `creator`, `searchTarget`, and `searchTerms`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the term *Query*. | Required |
| creator | [Person](#person) \| [IRI](#iriDef) | The `Person` who devised the search terms comprising this `Query`. The `creator` value *MUST* be expressed either as an object or as a string corresponding to the creator's IRI. | Optional |
| searchTarget | [Entity](#entity) \| [IRI](#iriDef) | The [Entity](#Entity), typically a `DigitalResource` or `SoftwareApplication`, that is the target of the `Query`. The `resourceSearched` value *MUST* be expressed either as an object or as a string corresponding to the resources's IRI. | Optional |
| searchTerms | string | The search terms employed by the `creator` of this `Query`. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/users/554433/search?query=1EdTech%20AND%20%28Caliper%20OR%20Analytics%29",
  "type": "Query",
  "creator": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "searchTarget": {
    "id": "https://example.edu/catalog",
    "type": "SoftwareApplication"
  },
  "searchTerms": "1EdTech AND (Caliper OR Analytics)",
  "dateCreated": "2018-11-15T10:05:00.000Z"
}
```

Figure 109  - Query JSON-LD

### B.48 Question

A Caliper `Question` is a generic type that represents an interrogative expression designed to elicit information from a respondent, featuring either a closed-end format with a set of predefined responses or an open-ended format. Utilize `Question` only if no suitable subtype exists to represent the question being described.

IRI  
<https://purl.imsglobal.org/caliper/Question>

Term  
Question

Supertype  
[DigitalResource](#digitalresource)

Subtypes  
[DateTimeQuestion](#DateTimeQuestion), [MultiselectQuestion](#MultiselectQuestion), [OpenEndedQuestion](#OpenEndedQuestion), [RatingScaleQuestion](#RatingScaleQuestion)

Properties  
`Question` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. `Question` is also provisioned with the optional property `questionPosed`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *Question*. | Required |
| questionPosed | string | A string value comprising the question posed. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/question/1",
  "type": "Question",
  "questionPosed": "How would you rate this?"
}
```

Figure 110  - Question JSON-LD

### B.49 Questionnaire

A Caliper `Questionnaire` represents a collection of [QuestionnaireItem](#QuestionnaireItem) entities that is designed to elicit information from one or more respondents.

IRI  
<https://purl.imsglobal.org/caliper/Questionnaire>

Term  
Questionnaire

Supertype  
[DigitalResourceCollection](#DigitalResourceCollection)

Properties  
`Questionnaire` inherits all properties defined by its supertype [DigitalResourceCollection](#DigitalResourceCollection), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *Questionnaire*. | Required |
| items | Array | An array of one or more [QuestionnaireItem](#QuestionnaireItem) entities that together comprise the `Questionnaire`. The `object` value *MUST* be expressed either as an object or as a string corresponding to the resource's IRI. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/surveys/100/questionnaires/30",
  "type": "Questionnaire",
  "items": [
    {
      "id": "https://example.edu/surveys/100/questionnaires/30/items/1",
      "type": "QuestionnaireItem"
    },
    {
      "id": "https://example.edu/surveys/100/questionnaires/30/items/2",
      "type": "QuestionnaireItem"
    }
  ],
  "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 111  - Questionnaire JSON-LD

### B.50 QuestionnaireItem

A Caliper `QuestionnaireItem` represents a [Question](#Question) that is associated with a [Questionnaire](#Questionnaire).

IRI  
<https://purl.imsglobal.org/caliper/QuestionnaireItem>

Term  
QuestionnaireItem

Supertype  
[DigitalResource](#digitalresource)

Properties  
`QuestionnaireItem` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. `QuestionnaireItem` is also provisioned with the additional properties `question`, `categories`, and `weight`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *QuestionnaireItem*. | Required |
| question | [Question](#Question) \| [IRI](#iriDef) | The `Question` entity posed by the `QuestionnaireItem`. The `Question` value *MUST* be expressed either as an object or as a string corresponding to the question's IRI. | Optional |
| categories | Array | An array of category items comprising the categories the `QuestionnaireItem` encompasses. Each category item *MUST* be cast as a string. | Optional |
| weight | decimal | A decimal value used to determine the weight of the `QuestionnaireItem`. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/surveys/100/questionnaires/30/items/1",
  "type": "QuestionnaireItem",
  "question": {
    "id": "https://example.edu/surveys/100/questionnaires/30/items/1/question",
    "type": "RatingScaleQuestion",
    "questionPosed": "How satisfied are you with our services?",
    "scale": {
      "id": "https://example.edu/scale/2",
      "type": "LikertScale",
      "scalePoints": 4,
      "itemLabels": ["Strongly Disagree", "Disagree", "Agree", "Strongly Agree"],
      "itemValues": ["-2", "-1", "1", "2"]
    }
  },
  "categories": ["teaching effectiveness", "Course structure"],
  "weight": 1.0
}
```

Figure 112  - QuestionnaireItem JSON-LD

### B.51 Rating

A Caliper `Rating` models quantitative reactions to an [Entity](#Entity).

IRI  
<https://purl.imsglobal.org/caliper/Rating>

Term  
Rating

Supertype  
[Entity](#Entity)

Properties  
`Rating` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `Rating` is also provisioned with additional properties, `rater`, `rated`, `question`, `selections`, and `comment`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *Rating*. | Required |
| rater | [Person](#person) \| [IRI](#iriDef) | The `Person` who provided the `Rating`. The `rater` value *MUST* be expressed either as an object or as a string corresponding to the rater’s IRI. | Optional |
| rated | [Entity](#entity) \| [IRI](#iriDef) | The [Entity](#Entity) which received the rating. The `rated` value *MUST* be expressed either as an object or as a string corresponding to the rated object's IRI. | Optional |
| question | [Question](#question) \| [IRI](#iriDef) | The `Question` used for the `Rating`. The `question` value *MUST* be expressed either as an object or as a string corresponding to the question's IRI. | Optional |
| selections | Array | An array of the values representing the rater's selected response. | Optional |
| ratingComment | [Comment](#comment) \| [IRI](#iriDef) | The `Comment` left with the `Rating`. The `ratingComment` value *MUST* be expressed either as an object or as a string corresponding to the comment’s IRI. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/users/554433/rating/1",
  "type": "Rating",
  "rater": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "rated": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
    "type": "DigitalResource",
    "name": "Course Syllabus",
    "mediaType": "application/pdf",
    "isPartOf": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
      "type": "DigitalResourceCollection",
      "name": "Course Assets",
      "isPartOf": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1",
        "type": "CourseSection"
      }
    },
    "dateCreated": "2018-08-02T11:32:00.000Z"
  },
  "question": {
    "id": "https://example.edu/question/2",
    "type": "RatingScaleQuestion",
    "questionPosed": "Do you agree with the opinion presented?",
    "scale": {
      "id": "https://example.edu/scale/2",
      "type": "LikertScale",
      "scalePoints": 4,
      "itemLabels": ["Strongly Disagree", "Disagree", "Agree", "Strongly Agree"],
      "itemValues": ["-2", "-1", "1", "2"]
    }
  },
  "selections": ["1"],
  "ratingComment": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/assess/1/items/6/users/665544/responses/1/comment/1",
    "type": "Comment",
    "commenter": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "commentedOn": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1/syllabus.pdf",
      "type": "DigitalResource",
      "name": "Course Syllabus",
      "mediaType": "application/pdf",
      "isPartOf": {
        "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
        "type": "DigitalResourceCollection",
        "name": "Course Assets",
        "isPartOf": {
          "id": "https://example.edu/terms/201801/courses/7/sections/1",
          "type": "CourseSection"
        }
      },
      "dateCreated": "2018-08-02T11:32:00.000Z"
    },
    "value": "I like what you did here but you need to improve on...",
    "dateCreated": "2018-08-01T06:00:00.000Z"
  },
  "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 113  - Rating with LikertScale JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/users/554433/rating/2",
  "type": "Rating",
  "rater": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "rated": {
    "id": "https://example.edu/terms/201801/courses/7/sections/1/resources/1",
    "type": "DigitalResourceCollection",
    "name": "Course Assets",
    "isPartOf": {
      "id": "https://example.edu/terms/201801/courses/7/sections/1",
      "type": "CourseSection"
    }
  },
  "question": {
    "id": "https://example.edu/question/3",
    "type": "RatingScaleQuestion",
    "questionPosed": "How do you feel about this content? (select one or more)",
    "scale": {
      "id": "https://example.edu/scale/3",
      "type": "MultiselectScale",
      "scalePoints": 5,
      "itemLabels": ["😁", "😃", "😐", "😕", "😟"],
      "itemValues": ["superhappy", "happy", "indifferent", "unhappy", "disappointed"],
      "isOrderedSelection": false,
      "minSelections": 1,
      "maxSelections": 5
    }
  },
  "selections": ["superhappy", "disappointed"],
  "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 114  - Rating with MultiselectScale JSON-LD

### B.52 RatingScaleQuestion

A Caliper `RatingScaleQuestion` represents a question that employs a [Scale](#Scale).

IRI  
<https://purl.imsglobal.org/caliper/RatingScaleQuestion>

Term  
RatingScaleQuestion

Supertype  
[Question](#Question)

Properties  
`RatingScaleQuestion` inherits all properties defined by its supertype [Question](#Question), of which `id` and `type` are required. `RatingScaleQuestion` is also provisioned with the optional property `scale`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *RatingScaleQuestion*. | Required |
| scale | [Scale](#scale) \| [IRI](#iriDef) | The `Scale` used in the question. The `scale` value *MUST* be expressed either as an object or as a string corresponding to the scale's IRI. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/question/2",
  "type": "RatingScaleQuestion",
  "questionPosed": "Do you agree with the opinion presented?",
  "scale": {
    "id": "https://example.edu/scale/2",
    "type": "LikertScale",
    "scalePoints": 4,
    "itemLabels": ["Strongly Disagree", "Disagree", "Agree", "Strongly Agree"],
    "itemValues": ["-2", "-1", "1", "2"],
    "dateCreated": "2018-08-01T06:00:00.000Z"
  }
}
```

Figure 115  - RatingScaleQuestion JSON-LD

### B.53 RatingScaleResponse

A Caliper `RatingScaleResponse` represents a respondent's response to a `RatingScaleQuestion`.

IRI  
<https://purl.imsglobal.org/caliper/RatingScaleResponse>

Term  
RatingScaleResponse

Supertype  
[Response](#Response)

Properties  
`RatingScaleResponse` inherits all properties defined by its supertype [Response](#Response), of which `id` and `type` are required. `RatingScaleResponse` is also provisioned with the optional property `selections`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *RatingScaleResponse*. | Required |
| selections | Array | An array of the values representing the rater's selected responses. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/surveys/100/questionnaires/30/items/1/users/554433/responses/1",
  "type": "RatingScaleResponse",
  "selections": ["Satisfied"],
  "startedAtTime": "2018-08-01T05:55:48.000Z",
  "endedAtTime": "2018-08-01T06:00:00.000Z",
  "duration": "PT4M12S",
  "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 116  - RatingScaleResponse JSON-LD

### B.54 Response

A Caliper `Response` is a generic type that represents the selected option generated by a [Person](#person) interacting with a [DigitalResource](#digitalresource) such as an [AssessmentItem](#assessmentitem) or [QuestionnaireItem](#QuestionnaireItem). Utilize `Response` only if no suitable subtype exists to represent the response being described.

IRI  
<https://purl.imsglobal.org/caliper/Response>

Term  
Response

Supertype  
[Entity](#Entity)

Subtypes  
[DateTimeResponse](#DateTimeResponse), [FillinBlankResponse](#FillinBlankResponse), [MultipleChoiceResponse](#MultipleChoiceResponse), [MultipleResponseResponse](#MultipleResponseResponse), [MultiselectResponse](#MultiselectResponse), [OpenEndedResponse](#OpenEndedResponse), [RatingScaleResponse](#RatingScaleResponse), [SelectTextResponse](#SelectTextResponse), [TrueFalseResponse](#TrueFalseResponse)

Properties  
`Response` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `Response` is also provisioned with four additional properties: `attempt`, `startedAtTime`, `endedAtTime`, and `duration`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *Response*. | Required |
| attempt | [Attempt](#Attempt) \| [IRI](#iriDef) | The associated [Attempt](#Attempt). The attempt value *MUST* be expressed either as an object or as a string corresponding to the attempt's IRI. If an object representation is provided, the [Attempt](#Attempt) *SHOULD* reference both the [Person](#Person) who initiated the `Response` and the relevant [DigitalResource](#digitalresource) such as an [AssessmentItem](#assessmentitem) or [QuestionnaireItem](#QuestionnaireItem). | Optional |
| startedAtTime | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the `Response` was commenced. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| endedAtTime | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the `Response` was completed or terminated. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| duration | Duration | A time interval that represents the time taken to complete the `Response`. If a duration is specified the value *MUST* conform to the ISO 8601 duration format. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/6/users/554433/responses/1",
  "type": "Response",
  "attempt": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/6/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": "https://example.edu/users/554433",
    "assignable": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/6",
      "type": "AssessmentItem",
      "isPartOf": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
        "type": "Assessment"
      },
      "dateCreated": "2016-08-01T06:00:00.000Z",
      "datePublished": "2016-08-15T09:30:00.000Z",
      "isTimeDependent": false,
      "maxAttempts": 2,
      "maxScore": 5.0,
      "maxSubmits": 2,
      "extensions": {
        "questionType": "Short Answer",
        "questionText": "Define a Caliper Event and provide examples."
      }
    },
    "count": 1,
    "startedAtTime": "2016-11-15T10:15:46.000Z",
    "endedAtTime": "2016-11-15T10:17:20.000Z"
  },
  "dateCreated": "2016-11-15T10:15:46.000Z",
  "startedAtTime": "2016-11-15T10:15:46.000Z",
  "endedAtTime": "2016-11-15T10:17:20.000Z",
  "extensions": {
      "value": "A Caliper Event describes a relationship established between an actor and an object.  The relationship is formed as a result of a purposeful action undertaken by the actor in connection to the object at a particular moment. A learner starting an assessment, annotating a reading, pausing a video, or posting a message to a forum, are examples of learning activities that Caliper models as events."
    }
}
```

Figure 117  - Response Extended JSON-LD

### B.55 Result

A Caliper `Result` represents the current score or grade as recorded in a grade book. The `Result` score value may represent an adjusted or scaled value and is considered mutable.

IRI  
<http://purl.imsglobal.org/caliper/Result>

Term  
Result

Supertype  
[Entity](#Entity)

Properties  
`Result` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `Result` is also provisioned with five additional optional properties: `attempt`, `maxResultScore`, `resultScore`, `scoredBy`, and `comment`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Result*. | Required |
| attempt | [Attempt](#Attempt) \| [IRI](#iriDef) | The associated [Attempt](#Attempt). The `attempt` value *MUST* be expressed either as an object or as a string corresponding to the attempt's [IRI](#iriDef). If an object representation is provided, the [Attempt](#Attempt) *SHOULD* reference both the [Person](#Person) making the [Attempt](#Attempt) and the assigned [DigitalResource](#digitalresource). | Optional |
| maxResultScore | decimal | A number with a fractional part denoted by a decimal separator that designates the maximum result score permitted. | Optional |
| resultScore | decimal | A number with a fractional part denoted by a decimal separator that designates the actual result score awarded. | Optional |
| scoredBy | [Agent](#Agent) \| [IRI](#iriDef) | The [Agent](#Agent) who scored or graded the [Attempt](#Attempt). The `scoredBy` value *MUST* be expressed either as an object or as a string corresponding to the scorer's [IRI](#iriDef). | Optional |
| comment | string | Plain text feedback provided by the scorer. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1/results/1",
  "type": "Result",
  "attempt": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "assignable": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
      "type": "Assessment"
    },
    "count": 1,
    "dateCreated": "2016-11-15T10:05:00.000Z",
    "startedAtTime": "2016-11-15T10:05:00.000Z",
    "endedAtTime": "2016-11-15T10:55:30.000Z",
    "duration": "PT50M30S"
  },
  "maxResultScore": 15.0,
  "resultScore": 10.0,
  "scoredBy": {
    "id": "https://example.edu/autograder",
    "type": "SoftwareApplication",
    "dateCreated": "2016-11-15T10:55:58.000Z"
  },
  "comment": "Consider retaking the assessment.",
  "dateCreated": "2016-11-15T10:56:00.000Z"
}
```

Figure 118  - Result JSON-LD

### B.56 Scale

A Caliper `Scale` is a generic type that represents a scale employed in order to capture some rating. Utilize `Scale` only if no suitable subtype exists to represent the scale being described.

IRI  
<https://purl.imsglobal.org/caliper/Scale>

Term  
Scale

Supertype  
[Entity](#Entity)

Subtypes  
[LikertScale](#LikertScale), [MultiselectScale](#MultiselectScale), [NumericScale](#NumericScale)

Properties  
`Scale` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *Scale*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/scale/1",
  "type": "Scale",
  "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 119  - Scale JSON-LD

### B.57 Score

A Caliper `Score` represents a "raw" or unadjusted numeric score or grade awarded for a given assignment submission. A grade book *SHOULD* treat the `scoreGiven` value as read-only and preserve it.

IRI  
<http://purl.imsglobal.org/caliper/Score>

Term  
Score

Supertype  
[Entity](#Entity)

Properties  
`Score` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `Score` is also provisioned with five additional optional properties: `attempt`, `maxScore`, `scoreGiven`, `scoredBy`, and `comment`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Score*. | Required |
| attempt | [Attempt](#Attempt) \| [IRI](#iriDef) | The associated [Attempt](#Attempt). The `attempt` value *MUST* be expressed either as an object or as a string corresponding to the attempt's [IRI](#iriDef). If an object representation is provided, the [Attempt](#Attempt) *SHOULD* reference both the [Person](#Person) who generated the [Attempt](#Attempt) and the assigned [DigitalResource](#digitalresource). | Optional |
| maxScore | decimal | A number with a fractional part denoted by a decimal separator that designates the maximum score permitted. | Optional |
| scoreGiven | decimal | A number with a fractional part denoted by a decimal separator that designates the actual score awarded. | Optional |
| scoredBy | [Agent](#Agent) \| [IRI](#iriDef) | The [Agent](#Agent) who scored or graded the [Attempt](#Attempt). The `scoredBy` value *MUST* be expressed either as an object or as a string corresponding to the scorer's [IRI](#iriDef). | Optional |
| comment | string | Plain text feedback provided by the scorer. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1/scores/1",
  "type": "Score",
  "attempt": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": "https://example.edu/users/554433",
    "assignable": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
    "count": 1,
    "dateCreated": "2016-11-15T10:05:00.000Z",
    "startedAtTime": "2016-11-15T10:05:00.000Z",
    "endedAtTime": "2016-11-15T10:55:30.000Z",
    "duration": "PT50M30S"
  },
  "maxScore": 15.0,
  "scoreGiven": 10.0,
  "scoredBy": {
    "id": "https://example.edu/autograder",
    "type": "SoftwareApplication",
    "dateCreated": "2016-11-15T10:55:58.000Z"
  },
  "comment": "auto-graded exam",
  "dateCreated": "2016-11-15T10:56:00.000Z"
}
```

Figure 120  - Score JSON-LD

### B.58 SearchResponse

A Caliper `SearchResponse` models a search engine response to an `actor` querying a searchable resource.

IRI  
<https://purl.imsglobal.org/caliper/SearchResponse>

Term  
SearchResponse

Supertype  
[Entity](#Entity)

Properties  
`SearchResponse` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `SearchResponse` is also provisioned with five additional properties: `searchProvider`, `searchTarget`, `query`, `searchResultsItemCount`, and `searchResults`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the term *SearchResponse*. | Required |
| searchProvider | [SoftwareApplication](#entity) \| [IRI](#iriDef) | The `SoftwareApplication` that is the provider of this `SearchResponse`. The `searchProvider` value *MUST* be expressed either as an object or as a string corresponding to the resources's IRI. | Optional |
| searchTarget | [Entity](#entity) \| [IRI](#iriDef) | The [Entity](#Entity), typically a `DigitalResource` or `SoftwareApplication`, that is the target of the search. The `resourceSearched` value *MUST* be expressed either as an object or as a string corresponding to the resources's IRI. | Optional |
| query | [Query](#query) \| [IRI](#iriDef) | The `Query` submitted by the `actor`. | Optional |
| searchResultsItemCount | integer | A total count of `searchResults` returned. If the `Query` submitted returned no results the count equal to zero (0). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/users/554433/response?query=1EdTech%20AND%20%28Caliper%20OR%20Analytics%29",
  "type": "SearchResponse",
  "searchProvider": {
    "id": "https://example.edu",
    "type": "SoftwareApplication"
  },
  "searchTarget": {
    "id": "https://example.edu/catalog",
    "type": "SoftwareApplication"
  },
  "query": {
    "id": "https://example.edu/users/554433/search?query=1EdTech%20AND%20%28Caliper%20OR%20Analytics%29",
    "type": "Query",
    "creator": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "searchTarget": "https://example.edu/catalog",
    "searchTerms": "1EdTech AND (Caliper OR Analytics)",
    "dateCreated": "2018-11-15T10:05:00.000Z"
  },
  "searchResultsItemCount": 3,
  "dateCreated": "2018-11-15T10:05:00.000Z"
}
```

Figure 121  - SearchResponse JSON-LD

### B.59 SelectTextResponse

A Caliper `SelectTextResponse` represents a response to an [AssessmentItem](#assessmentitem) in which the respondent is asked to identify text or a mapping from a presented paragraph or list.

IRI  
<http://purl.imsglobal.org/caliper/SelectTextResponse>

Term  
SelectTextResponse

Supertype  
[Response](#Response)

Properties  
`SelectTextResponse` inherits all properties defined by its supertype [Response](#Response), of which `id` and `type` are required. `SelectTextResponse` is also provisioned with the optional property `values`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *SelectTextResponse*. | Required |
| values | Array | An ordered collection of one or more selected options. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/4/users/554433/responses/1",
  "type": "SelectTextResponse",
  "attempt": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/4/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "assignable": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/4",
      "type": "AssessmentItem",
      "isPartOf": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
        "type": "Assessment"
      }
    },
    "count": 1,
    "startedAtTime": "2016-11-15T10:15:32.000Z",
    "endedAtTime": "2016-11-15T10:15:38.000Z"
  },
  "dateCreated": "2016-11-15T10:15:32.000Z",
  "startedAtTime": "2016-11-15T10:15:32.000Z",
  "endedAtTime": "2016-11-15T10:15:38.000Z",
  "values": [ "Information Model", "Sensor API", "Profiles" ]
}
```

Figure 122  - SelectTextResponse JSON-LD

### B.60 Session

A Caliper [Session](#Session) represents a web application user session.

IRI  
<https://purl.imsglobal.org/caliper/Session>

Term  
Session

Supertype  
[Entity](#Entity)

Subtypes  
[LitSession](#LtiSession)

Properties  
`Session` inherits all properties defined by its supertype [Entity](#Entity), of which `id` and `type` are required. `Session` is also provisioned with four additional optional properties: `user`, `startedAtTime`, `endedAtTime`, and `duration`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Session*. | Required |
| user | [Person](#Person) | The [Person](#Person) who initiated this `Session`. | Optional |
| client | [SoftwareApplication](#softwareapplication) | The [SoftwareApplication](#softwareapplication) that is hosting this `Session`. | Optional |
| startedAtTime | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the `Session` was commenced. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| endedAtTime | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the `Session` was completed or terminated. The value *MUST* be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |
| duration | Duration | A time interval that represents the time taken to complete the `Session`. If a duration is specified the value *MUST* conform to the ISO 8601 duration format. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
  "type": "Session",
  "user": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "startedAtTime": "2016-09-15T10:00:00.000Z"
}
```

Figure 123  - Session JSON-LD

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/sessions/1f6442a482de72ea6ad134943812bff564a76259",
  "type": "Session",
  "user": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "client": {
    "id": "urn:uuid:d71016dc-ed2f-46f9-ac2c-b93f15f38fdc",
    "type": "SoftwareApplication",
    "host": "https://example.edu",
    "userAgent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/53.0.2785.143 Safari/537.36",
    "ipAddress": "2001:0db8:85a3:0000:0000:8a2e:0370:7334"
  },
  "startedAtTime": "2018-09-15T10:00:00.000Z"
}
```

Figure 124  - Session with Client JSON-LD

### B.61 SharedAnnotation

A Caliper `SharedAnnotation` represents the act of sharing a reference to a [DigitalResource](#digitalresource) with other agents.

IRI  
<http://purl.imsglobal.org/caliper/SharedAnnotation>

Term  
SharedAnnotation

Supertype  
[Annotation](#Annotation)

Properties  
`SharedAnnotation` inherits all the properties and requirements defined for its supertype [Annotation](#Annotation), of which `id` and `type` are required. `SharedAnnotation` is also provisioned with the optional property `withAgents`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *SharedAnnotation*. | Required |
| withAgents | Array | An ordered collection of one or more [Agent](#Agent) entities, typically of type [Person](#Person), with whom the annotated [DigitalResource](#digitalresource) has been shared. Each array item *MUST* be expressed either as an object or as a string corresponding to the item's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/users/554433/etexts/201/shares/1",
  "type": "SharedAnnotation",
  "annotator": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "annotated": {
    "id": "https://example.edu/etexts/201.epub",
    "type": "Document"
  },
  "withAgents": [
    {
      "id": "https://example.edu/users/657585",
      "type": "Person"
    },
    {
      "id": "https://example.edu/users/667788",
      "type": "Person"
    }
  ],
  "dateCreated": "2016-08-01T09:00:00.000Z"
}
```

Figure 125  - SharedAnnotation JSON-LD

### B.62 SoftwareApplication

A Caliper `SoftwareApplication` represents a computer program, application, module, platform or system.

IRI  
<http://purl.imsglobal.org/caliper/SoftwareApplication>

Term  
SoftwareApplication

Supertype  
[Agent](#Agent)

Properties  
`SoftwareApplication` inherits all properties defined by its supertype [Agent](#Agent), of which `id` and `type` are required. `SoftwareApplication` is also provisioned with the optional property `version`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *SoftwareApplication*. | Required |
| host | string | String value that identifies the host of this `SoftwareApplication`. This property can be used to indicate the back-end service or domain hosting a front-end web application. | Optional |
| ipAddress | string | String value that, if present, can indicate the IPv4 or IPv6 address of this `SoftwareApplication`. This property can be used to indicate the user agent (browser) running a front-end web application. | Optional |
| userAgent | string | String with a value that describes the properties of the user agent hosting this `SoftwareApplication`. This field can be used to carry the user agent string reported by the browser running a front-end web application. | Optional |
| version | string | An optional string value that designates the current form or version of this `SoftwareApplication`. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/autograder",
  "type": "SoftwareApplication",
  "name": "Auto Grader",
  "description": "Automates assignment scoring.",
  "version": "2.5.2"
}
```

Figure 126  - SoftwareApplication JSON-LD

``` json
{
    "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
    "id": "urn:uuid:d71016dc-ed2f-46f9-ac2c-b93f15f38fdc",
    "type": "SoftwareApplication",
    "host": "https://example.edu",
    "userAgent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/53.0.2785.143 Safari/537.36",
    "ipAddress": "2001:0db8:85a3:0000:0000:8a2e:0370:7334"
}
```

Figure 127  - SoftwareApplication with UserAgent JSON-LD

### B.63 Survey

A Caliper `Survey` represents a research method for collecting data from a targeted group of respondents. The `Survey` provides a standardized process for gathering data that utilizes one or more [Questionnaire](#questionnaire) entities.

IRI  
<https://purl.imsglobal.org/caliper/Survey>

Term  
Survey

Supertype  
[Collection](#Collection)

Properties  
`Survey` inherits all properties defined by its supertype [Collection](#Collection), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *Survey*. | Required |
| items | array | An array of one or more [Questionnaire](#Questionnaire) entities that together comprise the `Survey`. Each array item *MUST* be expressed either as an object or as a string corresponding to the [Questionnaire](#Questionnaire) resource's IRI. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/collections/1",
  "type": "Survey",
  "items": [
    {
      "id": "https://example.edu/surveys/100/questionnaires/30",
      "type": "Questionnaire",
      "items": [
        {
          "id": "https://example.edu/surveys/100/questionnaires/30/items/1",
          "type": "QuestionnaireItem"
        },
        {
          "id": "https://example.edu/surveys/100/questionnaires/30/items/2",
          "type": "QuestionnaireItem"
        }
      ],
      "dateCreated": "2018-08-01T06:00:00.000Z"
    },
    {
      "id": "https://example.edu/surveys/100/questionnaires/31",
      "type": "Questionnaire",
      "items": [
        {
          "id": "https://example.edu/surveys/100/questionnaires/31/items/1",
          "type": "QuestionnaireItem"
        },
        {
          "id": "https://example.edu/surveys/100/questionnaires/31/items/2",
          "type": "QuestionnaireItem"
        }
      ],
      "dateCreated": "2018-08-01T06:00:00.000Z"
    }
  ]
}
```

Figure 128  - Survey JSON-LD

### B.64 SurveyInvitation

A Caliper `SurveyInvitation` represents a survey invitation sent to raters.

IRI  
<https://purl.imsglobal.org/caliper/SurveyInvitation>

Term  
SurveyInvitation

Supertype  
[DigitalResource](#digitalresource)

Properties  
`SurveyInvitation` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. `SurveyInvitation` is also provisioned with the optional properties `rater`, `survey`, `sentCount`, and `dateSent`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the Term *SurveyInvitation*. | Required |
| rater | [Person](#Person) \| [IRI](#iriDef) | The `Person` which will rate the `Survey`. The `rater` value MUST be expressed either as an object or as a string corresponding to the rater resource’s IRI. | Optional |
| survey | [Survey](#survey) \| [IRI](#iriDef) | The `Survey` that the invitation is for. The survey value MUST be expressed either as an object or as a string corresponding to the rater resource’s IRI. | Optional |
| sentCount | Integer | An integer value used to determine the amount of times the invitation was sent to the `rater`. | Optional |
| dateSent | DateTime | An ISO 8601 date and time value expressed with millisecond precision that describes when the `SurveyInvitation` was sent. The value MUST be expressed using the format YYYY-MM-DDTHH:mm:ss.SSSZ set to UTC with no offset specified. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/surveys/100/invitations/users/112233",
  "type": "SurveyInvitation",
  "sentCount": 1,
  "dateSent": "2018-11-15T10:05:00.000Z",
  "rater": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "survey": {
    "id": "https://example.edu/survey/1",
    "type": "Survey"
  },
  "dateCreated": "2018-08-01T06:00:00.000Z"
}
```

Figure 129  - SurveyInvitation JSON-LD

### B.65 TagAnnotation

A Caliper `TagAnnotation` represents the act of tagging a [DigitalResource](#digitalresource) with tags or labels.

IRI  
<http://purl.imsglobal.org/caliper/TagAnnotation>

Term  
TagAnnotation

Supertype  
[Annotation](#Annotation)

Properties  
`TagAnnotation` inherits all the properties and requirements defined for its supertype [Annotation](#Annotation), of which `id` and `type` are required. `TagAnnotation` is also provisioned with the optional property `tags`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *TagAnnotation*. | Required |
| tags | Array | An ordered collection of one or more string values that represent the tags associated with the annotated [DigitalResource](#digitalresource). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.com/users/554433/texts/imscaliperimplguide/tags/3",
  "type": "TagAnnotation",
  "annotator": {
    "id": "https://example.edu/users/554433",
    "type": "Person"
  },
  "annotated": {
    "id": "https://example.com/#/texts/imscaliperimplguide/cfi/6/10!/4/2/2/2@0:0",
    "type": "Page"
  },
  "tags": [ "profile", "event", "entity" ],
  "dateCreated": "2016-08-01T09:00:00.000Z"
}
```

Figure 130  - TagAnnotation JSON-LD

### B.66 Thread

A Caliper

Thread

represents a series of one or more messages that share a common subject and are connected by a reply or by date relationships.

IRI  
<https://purl.imsglobal.org/caliper/Thread>

Term  
Thread

Supertype  
[DigitalResourceCollection](#DigitalResourceCollection)

Properties  
`Thread` inherits all properties defined by its supertype [DigitalResourceCollection](#DigitalResourceCollection), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *Thread*. | Required |
| items | Array | An ordered collection of [Message](#Message) entities. Each array item *MUST* be expressed either as an object or as a string corresponding to the item's [IRI](#iriDef). | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1/topics/1",
  "type": "Thread",
  "name": "Caliper Information Model",
  "items": [
    {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1/topics/1/messages/1",
      "type": "Message"
    },
    {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1/topics/1/messages/2",
      "type": "Message",
      "replyTo": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1/topics/1/messages/1",
        "type": "Message"
      }
    },
    {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1/topics/1/messages/3",
      "type": "Message",
      "replyTo": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1/topics/1/messages/2",
        "type": "Message"
      }
    }
  ],
  "isPartOf": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/forums/1",
    "type": "Forum",
    "name": "Caliper Forum",
    "isPartOf": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1",
      "type": "CourseSection",
      "subOrganizationOf": {
        "id": "https://example.edu/terms/201601/courses/7",
        "type": "CourseOffering"
      }
    }
  },
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "dateModified": "2016-09-02T11:30:00.000Z"
}
```

Figure 131  - Thread JSON-LD

### B.67 TrueFalseResponse

A Caliper `TrueFalseResponse` represents a response to an [AssessmentItem](#assessmentitem) in which only two possible options are permitted (e.g., true/false, yes/no).

IRI  
<http://purl.imsglobal.org/caliper/TrueFalseResponse>

Term  
TrueFalseResponse

Supertype  
[Response](#Response)

Properties  
`TrueFalseResponse` inherits all properties defined by its supertype [Response](#Response), of which `id` and `type` are required. `TrueFalseResponse` is also provisioned with the optional property `value`. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *TrueFalseResponse*. | Required |
| value | string | A string value that provides the true/false, yes/no binary selection *SHOULD* be provided. | Optional |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/5/users/554433/responses/1",
  "type": "TrueFalseResponse",
  "attempt": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/5/users/554433/attempts/1",
    "type": "Attempt",
    "assignee": {
      "id": "https://example.edu/users/554433",
      "type": "Person"
    },
    "assignable": {
      "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1/items/5",
      "type": "AssessmentItem",
      "isPartOf": {
        "id": "https://example.edu/terms/201601/courses/7/sections/1/assess/1",
        "type": "Assessment"
      }
    },
    "count": 1,
    "startedAtTime": "2016-11-15T10:15:40.000Z",
    "endedAtTime": "2016-11-15T10:15:45.000Z"
  },
  "dateCreated": "2016-11-15T10:15:45.000Z",
  "startedAtTime": "2016-11-15T10:15:40.000Z",
  "endedAtTime": "2016-11-15T10:15:45.000Z",
  "value": "true"
}
```

Figure 132  - TrueFalseResponse JSON-LD

### B.68 VideoObject

A Caliper `VideoObject` represents a visual recording stored in digital form.

IRI  
<http://purl.imsglobal.org/caliper/VideoObject>

Term  
VideoObject

Supertype  
[MediaObject](#mediaobject)

Properties  
`VideoObject` inherits all properties defined by its supertype [MediaObject](#mediaobject), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *VideoObject*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/videos/1225",
  "type": "VideoObject",
  "mediaType": "video/ogg",
  "name": "Introduction to 1EdTech Caliper",
  "version": "1.1",
  "dateCreated": "2016-08-01T06:00:00.000Z",
  "dateModified": "2016-09-02T11:30:00.000Z",
  "duration": "PT1H12M27S"
}
```

Figure 133  - VideoObject JSON-LD

### B.69 WebPage

A Caliper `WebPage` represents a document containing markup that is suitable for display in a web browser.

IRI  
<http://purl.imsglobal.org/caliper/WebPage>

Term  
WebPage

Supertype  
[DigitalResource](#digitalresource)

Properties  
`WebPage` inherits all properties defined by its supertype [DigitalResource](#digitalresource), of which `id` and `type` are required. Additional type restrictions are described below:

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *WebPage*. | Required |

``` json
{
  "@context": "http://purl.imsglobal.org/ctx/caliper/v1p2",
  "id": "https://example.edu/terms/201601/courses/7/sections/1/pages/index.html",
  "type": "WebPage",
  "name": "CPS 435-01 Landing Page",
  "mediaType": "text/html",
  "isPartOf": {
    "id": "https://example.edu/terms/201601/courses/7/sections/1",
    "type": "CourseSection",
    "courseNumber": "CPS 435-01",
    "academicSession": "Fall 2016"
  }
}
```

Figure 134  - WebPage JSON-LD

## C. Entities with no id properties

The Selectors and System Identifiers in this section are intended to be directly addressable Entity nodes, and thus should be sent without an id property

### Selectors

A Caliper `Selector` represents a fragment, selection, or part of an [Entity](#Entity).

### C.1 TextPositionSelector

A Caliper `TextPositionSelector` represents a fragment or selection of textual content, the starting and ending positions of which are determined by the distance in characters from the initial character (position 0) of the enclosing full text.

IRI  
<http://purl.imsglobal.org/caliper/TextPositionSelector>

Term  
TextPositionSelector

Properties  
`TextPositionSelector` includes three required properties: `type`, `start`, and `end` Additional type restrictions are described below:

#### Properties

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *TextPositionSelector*. | Required |
| start | integer | The starting position of the selected text *MUST* be specified. The first character in the full text is character position 0. | Required |
| end | integer | The end position of the selected text *MUST* be specified. | Required |

### System Identifiers

A Caliper `SystemIdentifier` represents a single, system-local identifier for a Caliper [Entity](#Entity).

### C.2 System Identifier

A Caliper `SystemIdentifier` represents a single, system-local identifier for a Caliper [Entity](#Entity).

IRI  
<http://purl.imsglobal.org/caliper/SystemIdentifier>

Term  
SystemIdentifier

Properties  
`SystemIdentifier` includes two required properties: `identifier` and `identiferType`, as well as two optional properties: `source` and `extensions`. Additional type restrictions are described below:

### Properties

| Property | Type | Description | Disposition |
|----|----|----|----|
| type | [Term](#termDef) | The string value *MUST* be set to the [Term](#termDef) *SystemIdentifier*. | Required |
| identifierType | string | The string value *MUST* be set to the [System Identifier Type](#systemidentifiertype) constants that describes the `identifier`. | Required |
| identifier | string | Opaque string representing the system identifier value. | Required |
| source | [SoftwareApplication](#softwareapplication) \| [IRI](#iriDef) | The [SoftwareApplication](#softwareapplication) identified as the source (e.g., the creator or owner) of the system identifier. | Optional |
| extensions | Object | A map of additional attributes not defined by the model *MAY* be specified for a more concise representation of the `SystemIdentifier`. | Optional |

``` json
{
  "type": "SystemIdentifier",
  "identifier": "https://example.edu/users/554433",
  "identifierType": "LtiUserId",
  "source":  {
    "id": "https://example.edu",
    "type": "SoftwareApplication"
  }
}
```

Figure 135  - SoftwareApplication (front-end browser-based) - JSON-LD

## D. Actions

Caliper includes a vocabulary of actions for describing learning interactions. Each action [Term](#termDef) is based on the past-tense form of an English (en-US) verb. An action [Term](#termDef) can also indicate a change in a particular characteristic of the `object` (e.g., resolution, size, speed, volume). Each action [Term](#termDef) is mapped to a persistent [IRI](iriDef) listed in the external 1EdTech Caliper JSON-LD [context](http://purl.imsglobal.org/ctx/caliper/v1p2). Each action is also linked to one or more brief definitions ("glosses") derived in whole or in part from Princeton University's WordNet® project or the Wiktionary project in order to eliminate ambiguity and aid natural language processing.

Each Caliper [Event](#Event) type supports one or more of the actions listed below. The [Event](#Event) `action` property string value *MUST* be set to the appropriate [Term](termDef). Only one action may be specified per [Event](#Event).

### D.1 Abandoned

The *Abandoned* action signals that some [Entity](#Entity) was left behind or unfinished.

IRI  
https://purl.imsglobal.org/caliper/actions/Abandoned

Term  
Abandoned

Related Gloss(es)  
WordNet: [abandon](http://wordnet-rdf.princeton.edu/id/02232813-v) - *forsake, leave behind*

Supported by  
[Event](#Event)

### D.2 Accepted

The *Accepted* action signals that an affirmative reply was given with regard to some [Entity](#Entity). Inverse of [Declined](#action-declined).

IRI  
https://purl.imsglobal.org/caliper/actions/Accepted

Term  
Accepted

Related Gloss(es)  
WordNet: [accept, go for, consent](http://wordnet-rdf.princeton.edu/id/00799359-v) - *give an affirmative reply to; respond favorably to*

Supported by  
[Event](#Event), [SurveyInvitationEvent](#SurveyInvitationEvent)

### D.3 Activated

The *Activated* action signals that some [Entity](#Entity) was made active or put to work. Inverse of [Deactivated](#action-deactivated).

IRI  
https://purl.imsglobal.org/caliper/actions/Activated

Term  
Activated

Related Gloss(es)  
WordNet: [activate](http://wordnet-rdf.princeton.edu/id/00191014-v) - *make active or more active*

Supported by  
[Event](#Event), [AssignableEvent](#AssignableEvent)

### D.4 Added

The *Added* action signals that some [Entity](#Entity) was combined with or appended to some other [Entity](#Entity) or entities. Inverse of [Removed](#action-removed).

IRI  
https://purl.imsglobal.org/caliper/actions/Added

Term  
Added

Related Gloss(es)  
WordNet: [add](http://wordnet-rdf.princeton.edu/id/00182551-v) - *make an addition (to); join or combine or unite with others; increase the quality, quantity, size or scope of*

Supported by  
[Event](#Event)

### D.5 Archived

The *Archived* action signals that an [Entity](#Entity) was put into long-term storage.

IRI  
https://purl.imsglobal.org/caliper/actions/Archived

Term  
Archived

Related Gloss(es)  
WordNet: [archive, file away](http://wordnet-rdf.princeton.edu/id/01387292-v) - *put into an archive*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.6 Attached

The *Attached* action signals that some [Entity](#Entity) was affixed to or included with some other [Entity](#Entity).

IRI  
https://purl.imsglobal.org/caliper/actions/Attached

Term  
Attached

Related Gloss(es)  
WordNet: [attach](http://wordnet-rdf.princeton.edu/id/01299048-v) - *cause to be attached*

Supported by  
[Event](#Event)

### D.7 Bookmarked

The *Bookmarked* action signals that some location of interest within an [Entity](#Entity) was flagged or labeled.

IRI  
https://purl.imsglobal.org/caliper/actions/Bookmarked

Term  
Bookmarked

Related Gloss(es)  
WordNet: [bookmarker, bookmark](http://wordnet-rdf.princeton.edu/id/02874508-n) - *a marker (a piece of paper or ribbon) placed between the pages of a book to mark the reader's place*

Supported by  
[Event](#Event), [AnnotationEvent](#AnnotationEvent)

### D.8 ChangedResolution

The *ChangedResolution* action signals that a visual display's representation of detail (measured by pixel density) was changed or adjusted.

IRI  
https://purl.imsglobal.org/caliper/actions/ChangedResolution

Term  
ChangedResolution

Related Gloss(es)  
WordNet: [modify, alter, change](http://wordnet-rdf.princeton.edu/id/00126072-v) - *cause to change; make different; cause a transformation*

WordNet: [resolution](http://wordnet-rdf.princeton.edu/id/11526370-n) - *the number of pixels per square inch on a computer-generated display; the greater the resolution, the better the picture*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.9 ChangedSize

The *ChangedSize* action signals that the magnitude of some [Entity](#Entity) was modified.

IRI  
https://purl.imsglobal.org/caliper/actions/ChangedSize

Term  
ChangedSize

Related Gloss(es)  
WordNet: [modify, alter, change](http://wordnet-rdf.princeton.edu/id/00126072-v) - *cause to change; make different; cause a transformation*

WordNet: [size](http://wordnet-rdf.princeton.edu/id/05106204-n) - *the physical magnitude of something (how big it is)*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.10 ChangedSpeed

The *ChangedSpeed* action signals an altering of the rate of some process associated with an [Entity](#Entity).

IRI  
https://purl.imsglobal.org/caliper/actions/ChangedSpeed

Term  
ChangedSpeed

Related Gloss(es)  
WordNet: [modify, alter, change](http://wordnet-rdf.princeton.edu/id/00126072-v) - *cause to change; make different; cause a transformation*

WordNet: [velocity, speed](http://wordnet-rdf.princeton.edu/id/15307914-n) - *distance travelled per unit time*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.11 ChangedVolume

The *ChangedVolume* action signals an altering of the magnitude of sound originating from or related to some [Entity](#Entity).

IRI  
https://purl.imsglobal.org/caliper/actions/ChangedVolume

Term  
ChangedVolume

Related Gloss(es)  
WordNet: [modify, alter, change](http://wordnet-rdf.princeton.edu/id/00126072-v) - *cause to change; make different; cause a transformation*

WordNet: [intensity, volume, loudness](http://wordnet-rdf.princeton.edu/id/04997456-n) - *the magnitude of sound (usually in a specified direction)*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.12 Classified

The *Classified* action signals that some [Entity](#Entity) was placed or assigned to some class, group, kind, or type.

IRI  
https://purl.imsglobal.org/caliper/actions/Classified

Term  
Classified

Related Gloss(es)  
WordNet: [classify, relegate](http://wordnet-rdf.princeton.edu/id/00741667-v) - *assign to a class or kind*

Supported by  
[Event](#Event)

### D.13 ClosedPopout

The *ClosedPopout* action signals that a video popout was closed. Inverse of [OpenedPopout](#action-openedPopout).

IRI  
https://purl.imsglobal.org/caliper/actions/ClosedPopout

Term  
ClosedPopout

Related Gloss(es)  
WordNet: [close, shut](http://wordnet-rdf.princeton.edu/id/01349660-v) - *become closed*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.14 Commented

The *Commented* action signals that qualitative feedback in the form of a [Comment](#Comment) was provided.

IRI  
https://purl.imsglobal.org/caliper/actions/Commented

Term  
Commented

Related Gloss(es)  
WordNet: [comment, point out, remark, notice](http://wordnet-rdf.princeton.edu/id/01060446-v) - *make or write a comment on*

Supported by  
[Event](#Event), [FeedbackEvent](#FeedbackEvent)

### D.15 Completed

The *Completed* action signals that an [Entity](#Entity), or the work or activity associated with it, was finished.

IRI  
https://purl.imsglobal.org/caliper/actions/Completed

Term  
Completed

Related Gloss(es)  
WordNet: [finish, complete](http://wordnet-rdf.princeton.edu/id/00485097-v) - *come or bring to a finish or an end*

Supported by  
[Event](#Event), [AssessmentItemEvent](#assessmentitemevent), [QuestionnaireItemEvent](#QuestionnaireItemEvent)

### D.16 Copied

The *Copied* action signals that an [Entity](#Entity) was duplicated.

IRI  
https://purl.imsglobal.org/caliper/actions/Copied

Term  
Copied

Related Gloss(es)  
WordNet: [re-create, copy](http://wordnet-rdf.princeton.edu/id/01697776-v) - *make a replica of*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.17 Created

The *Created* action signals that a [DigitalResource](#digitalresource) was brought into existence. Inverse of [Deleted](#action-deleted).

IRI  
https://purl.imsglobal.org/caliper/actions/Created

Term  
Created

Related Gloss(es)  
WordNet: [make, create](http://wordnet-rdf.princeton.edu/id/01620211-v) - *make or cause to be or to become*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.18 Deactivated

The *Deactivated* action signals that some [Entity](#Entity) was made inactive or stopped. Inverse of [Activated](#action-activated).

IRI  
https://purl.imsglobal.org/caliper/actions/Deactivated

Term  
Deactivated

Related Gloss(es)  
WordNet: [inactivate, deactivate](http://wordnet-rdf.princeton.edu/id/00191849-v) - *make inactive*

Supported by  
[Event](#Event), [AssignableEvent](#AssignableEvent)

### D.19 Declined

The *Declined* action signals that a negative reply or refusal was given with regard to some [Entity](#Entity). Inverse of [Accepted](#action-accepted).

IRI  
https://purl.imsglobal.org/caliper/actions/Declined

Term  
Declined

Related Gloss(es)  
WordNet: [decline, turn down, reject, pass up, refuse](http://wordnet-rdf.princeton.edu/id/02242120-v) - *refuse to accept*

Supported by  
[Event](#Event), [SurveyInvitationEvent](#SurveyInvitationEvent)

### D.20 Deleted

The *Deleted* action signals that a [DigitalResource](#digitalresource) was removed permanently from a system. Inverse of [Created](#action-created).

IRI  
https://purl.imsglobal.org/caliper/actions/Deleted

Term  
Deleted

Related Gloss(es)  
WordNet: [delete, erase](http://wordnet-rdf.princeton.edu/id/01001860-v) - *wipe out digitally or magnetically recorded information*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.21 Described

The *Described* action signals that an explanation or elucidation of an [Entity](#Entity) was provided.

IRI  
https://purl.imsglobal.org/caliper/actions/Described

Term  
Described

Related Gloss(es)  
WordNet: [depict, draw, describe](http://wordnet-rdf.princeton.edu/id/00989103-v) - *give a description of*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.22 DisabledClosedCaptioning

The *DisabledClosedCaptioning* action signals that the option for visual display of plain text transcriptions of audio content was turned off. Inverse of [EnabledClosedCaptioning](#enabledclosedcaptioning).

IRI  
https://purl.imsglobal.org/caliper/actions/DisabledClosedCaptioning

Term  
DisabledClosedCaptioning

Related Gloss(es)  
WordNet: [incapacitate, disenable, disable](http://wordnet-rdf.princeton.edu/id/00513267-v) - *make unable to perform a certain action*

Wiktionary: [closed captioning](https://en.wiktionary.org/wiki/closed_captioning) - *The display of text on a television or video screen, usually a transcription of the audio portion of a program as it occurs (either verbatim or in edited form), most frequently used by the deaf and language learners.* Closed *captions are encoded invisibly, and displayed by a decoder.*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.23 Disliked

The *Disliked* action signals that a [Person](#Person) indicated disapproval of or negative feeling for an [Entity](#Entity). Inverse of [Liked](#action-liked).

IRI  
https://purl.imsglobal.org/caliper/actions/Disliked

Term  
Disliked

Related Gloss(es)  
WordNet: [dislike](http://wordnet-rdf.princeton.edu/id/01780648-v) - *have or feel a dislike or distaste for*

Supported by  
[Event](#Event)

### D.24 Downloaded

The *Downloaded* action signals that a copy of a [DigitalResource](#digitalresource) was transferred from a central or primary system to a remote or secondary system. Inverse of [Uploaded](#action-uploaded).

IRI  
https://purl.imsglobal.org/caliper/actions/Downloaded

Term  
Downloaded

Related Gloss(es)  
WordNet: [download](http://wordnet-rdf.princeton.edu/id/02238486-v) - *transfer a file or program from a central computer to a smaller computer or to a computer at a remote location*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.25 EnabledClosedCaptioning

The *EnabledClosedCaptioning* action signals that the option for visual display of plain text transcriptions of audio content was turned on. Inverse of [DisabledClosedCaptioning](#action-disabledClosedCaptioning).

IRI  
https://purl.imsglobal.org/caliper/actions/EnabledClosedCaptioning

Term  
EnabledClosedCaptioning

Related Gloss(es)  
WordNet: [enable](http://wordnet-rdf.princeton.edu/id/00513958-v) - *render capable or able for some task*

Wiktionary: [closed captioning](https://en.wiktionary.org/wiki/closed_captioning) - *The display of text on a television or video screen, usually a transcription of the audio portion of a program as it occurs (either verbatim or in edited form), most frequently used by the deaf and language learners.* Closed *captions are encoded invisibly, and displayed by a decoder.*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.26 Ended

The *Ended* action signals that a process associated with an [Entity](#Entity) concluded or was brought to a conclusion. Inverse of [Started](#action-started).

IRI  
https://purl.imsglobal.org/caliper/actions/Ended

Term  
Ended

Related Gloss(es)  
WordNet: [terminate, end](http://wordnet-rdf.princeton.edu/id/00353480-v) - *bring to an end or halt*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.27 EnteredFullScreen

The *EnteredFullScreen* action signals that a view mode that uses all of the available display surface of a screen was engaged. Inverse of [ExitedFullScreen](#action-exitedFullScreen).

IRI  
https://purl.imsglobal.org/caliper/actions/EnteredFullScreen

Term  
EnteredFullScreen

Related Gloss(es)  
WordNet: [move into, get into, go in, get in, enter, go into, come in](http://wordnet-rdf.princeton.edu/id/02020375-v) - *to come or go into*

Wiktionary: [full screen](https://en.wiktionary.org/wiki/full_screen) - *Of a window occupying all the available display surface of a screen*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.28 ExitedFullScreen

The *ExitedFullScreen* action signals that a view mode that uses all of the available display surface of a screen was left or closed. Inverse of [EnteredFullScreen](#action-enteredFullScreen).

IRI  
https://purl.imsglobal.org/caliper/actions/ExitedFullScreen

Term  
ExitedFullScreen

Related Gloss(es)  
WordNet: [exit, leave, get out, go out](http://wordnet-rdf.princeton.edu/id/02019450-v) - *move out of or depart from*

Wiktionary: [full screen](https://en.wiktionary.org/wiki/full_screen) - *Of a window occupying all the available display surface of a screen*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.29 ForwardedTo

The *ForwardedTo* action signals that an [Entity](#Entity) was sent or directed to another location.

IRI  
https://purl.imsglobal.org/caliper/actions/ForwardedTo

Term  
ForwardedTo

Related Gloss(es)  
WordNet: [send on, forward](http://wordnet-rdf.princeton.edu/id/01959367-v) - *send or ship onward from an intermediate post or station in transit*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.30 Graded

The *Graded* action signals that some work or [Entity](#Entity) was given a score or rank.

IRI  
https://purl.imsglobal.org/caliper/actions/Graded

Term  
Graded

Related Gloss(es)  
WordNet: [score, mark, grade](http://wordnet-rdf.princeton.edu/id/00659399-v) - *assign a grade or rank to, according to one's evaluation*

Supported by  
[Event](#Event), [GradeEvent](#GradeEvent)

### D.31 Hid

The *Hid* action signals that an [Entity](#Entity) was collapsed or removed from view to prevent discovery. Inverse of [Showed](#action-showed).

IRI  
https://purl.imsglobal.org/caliper/actions/Hid

Term  
Hid

Related Gloss(es)  
WordNet: [conceal, hide](http://wordnet-rdf.princeton.edu/id/02149298-v) - *prevent from being seen or discovered*

Supported by  
[Event](#Event)

### D.32 Highlighted

The *Highlighted* action signals that some content was marked to emphasize it or make it more noticeable.

IRI  
https://purl.imsglobal.org/caliper/actions/Highlighted

Term  
Highlighted

Related Gloss(es)  
WordNet: [spotlight, foreground, play up, highlight](http://wordnet-rdf.princeton.edu/id/00515150-v) - *move into the foreground to make more visible or prominent*

Supported by  
[Event](#Event), [AnnotationEvent](#AnnotationEvent)

### D.33 Identified

The *Identified* action signals that the essence or legitimacy of an [Entity](#Entity) was determined or established.

IRI  
https://purl.imsglobal.org/caliper/actions/Identified

Term  
Identified

Related Gloss(es)  
WordNet: [identify, place](http://wordnet-rdf.princeton.edu/id/00620568-v) - *recognize as being; establish the identity of someone or something*

Supported by  
[Event](#Event)

### D.34 JumpedTo

The *JumpedTo* action signals that the focus was changed from one location or state of an [Entity](#Entity) to another.

IRI  
https://purl.imsglobal.org/caliper/actions/JumpedTo

Term  
JumpedTo

Related Gloss(es)  
WordNet: [jump, leap](http://wordnet-rdf.princeton.edu/id/00561468-v) - *pass abruptly from one state or topic to another*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.35 Launched

The *Launched* action signals that a system has commenced a workflow that sends an [Agent](#Agent) from its own domain out to an external system.

IRI  
https://purl.imsglobal.org/caliper/actions/Launched

Term  
Launched

Related Gloss(es)  
WordNet: [launch, set in motion](http://wordnet-rdf.princeton.edu/id/01517828-v) - *get going; give impetus to*

Supported by  
[Event](#Event), [ToolLaunchEvent](#ToolLaunchEvent)

### D.36 Liked

The *Liked* action signals that a [Person](#Person) indicated approval of or positive feeling for an [Entity](#Entity). Inverse of [Disliked](#action-disliked).

IRI  
https://purl.imsglobal.org/caliper/actions/Liked

Term  
Liked

Related Gloss(es)  
WordNet: [like](http://wordnet-rdf.princeton.edu/id/01780873-v) - *be fond of*

Supported by  
[Event](#Event)

### D.37 Linked

The *Linked* action signals that two or more entities were connected by way of a [URI](#uriDef).

IRI  
https://purl.imsglobal.org/caliper/actions/Linked

Term  
Linked

Related Gloss(es)  
WordNet: [link up, link, connect, tie](http://wordnet-rdf.princeton.edu/id/01357376-v) - *connect, fasten, or put together two or more pieces*

Supported by  
[Event](#Event)

### D.38 LoggedIn

The *LoggedIn* action signals that authenticated access to a [SoftwareApplication](#softwareapplication) was granted. Inverse of [LoggedOut](#action-loggedOut).

IRI  
https://purl.imsglobal.org/caliper/actions/LoggedIn

Term  
LoggedIn

Related Gloss(es)  
WordNet: [log on, log in, log-in](http://wordnet-rdf.princeton.edu/id/02253955-v) - *enter a computer*

Supported by  
[Event](#Event), [SessionEvent](#SessionEvent)

### D.39 LoggedOut

The *LoggedOut* action signals that an authenticated visit to a [SoftwareApplication](#softwareapplication) was ended. Inverse of [LoggedIn](#action-loggedIn).

IRI  
https://purl.imsglobal.org/caliper/actions/LoggedOut

Term  
LoggedOut

Related Gloss(es)  
WordNet: [log out, log off](http://wordnet-rdf.princeton.edu/id/02254101-v) - *exit a computer*

Supported by  
[Event](#Event), [SessionEvent](#SessionEvent)

### D.40 MarkedAsRead

The *MarkedAsRead* action signals that an [Entity](#Entity) or some textual content was labeled as read or consumed. Inverse of [MarkedAsUnread](#markedasunread).

IRI  
https://purl.imsglobal.org/caliper/actions/MarkedAsRead

Term  
MarkedAsRead

Related Gloss(es)  
WordNet: [mark](http://wordnet-rdf.princeton.edu/id/00923709-v) - *designate as if by a mark*

WordNet: [read](http://wordnet-rdf.princeton.edu/id/00626756-v) - *interpret something that is written or printed*

Supported by  
[Event](#Event), [MessageEvent](#messageevent), [ThreadEvent](#ThreadEvent)

### D.41 MarkedAsUnread

The *MarkedAsUnread* action signals that an [Entity](#Entity) or some textual content was labeled as not yet read or consumed. Inverse of [MarkedAsRead](#action-markedAsRead).

IRI  
https://purl.imsglobal.org/caliper/actions/MarkedAsUnread

Term  
MarkedAsUnread

Related Gloss(es)  
WordNet: [mark](http://wordnet-rdf.princeton.edu/id/00923709-v) - *designate as if by a mark*

WordNet: [read](http://wordnet-rdf.princeton.edu/id/00626756-v) - *interpret something that is written or printed*

Supported by  
[Event](#Event), [MessageEvent](#messageevent), [ThreadEvent](#ThreadEvent)

### D.42 Modified

The *Modified* action signals that an [Entity](#Entity) was altered or changed.

IRI  
https://purl.imsglobal.org/caliper/actions/Modified

Term  
Modified

Related Gloss(es)  
WordNet: [modify, alter, change](http://wordnet-rdf.princeton.edu/id/00126072-v) - *cause to change; make different; cause a transformation*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.43 Muted

The *Muted* action signals that the sound associated with an [Entity](#Entity) was cut off or silenced. Inverse of [Unmuted](#action-unmuted).

IRI  
https://purl.imsglobal.org/caliper/actions/Muted

Term  
Muted

Related Gloss(es)  
WordNet: [dampen, tone down, damp, dull, muffle, mute](http://wordnet-rdf.princeton.edu/id/02195757-v) - *deaden (a sound or noise), especially by wrapping*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.44 NavigatedTo

The *NavigatedTo* action signals that an [Agent](#Agent) directed a movement from one location to another.

IRI  
https://purl.imsglobal.org/caliper/actions/NavigatedTo

Term  
NavigatedTo

Related Gloss(es)  
WordNet: [navigate](http://wordnet-rdf.princeton.edu/id/01936675-v) - *direct carefully and safely*

Supported by  
[Event](#Event), [NavigationEvent](#navigationevent)

### D.45 OpenedPopout

The *OpenedPopout* action signals that a video popout was opened. Inverse of [ClosedPopout](#action-closedPopout).

IRI  
https://purl.imsglobal.org/caliper/actions/OpenedPopout

Term  
OpenedPopout

Related Gloss(es)  
WordNet: [open, open up](http://wordnet-rdf.princeton.edu/id/02431018-v) - *start to operate or function or cause to start operating or functioning*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.46 OptedIn

The *OptedIn* action signals that a [Person](#Person) agreed to participate in an activity or complete a task. Inverse of [OptedOut](#optedout).

IRI  
https://purl.imsglobal.org/caliper/actions/OptedIn

Term  
OptedIn

Related Gloss(es)  
Wiktionary: [opt in](https://en.wiktionary.org/wiki/opt_in) - *To choose to participate in something*

Supported by  
[Event](#Event), [SurveyEvent](#SurveyEvent)

### D.47 OptedOut

The *OptedOut* action signals that a [Person](#Person) declined to participate in an activity or complete a task. Inverse of [OptedIn](#action-optedIn).

IRI  
https://purl.imsglobal.org/caliper/actions/OptedOut

Term  
OptedOut

Related Gloss(es)  
Wiktionary: [opt out](https://en.wiktionary.org/wiki/opt_out) - *To choose not to participate in something*

Supported by  
[Event](#Event), [SurveyEvent](#SurveyEvent)

### D.48 Paused

The *Paused* action signals that some task or process was temporarily stopped. Inverse of [Resumed](#action-resumed).

IRI  
https://purl.imsglobal.org/caliper/actions/Paused

Term  
Paused

Related Gloss(es)  
WordNet: [intermit, pause, break](http://wordnet-rdf.princeton.edu/id/00781106-v) - *cease an action temporarily*

Supported by  
[Event](#Event), [AssessmentEvent](#assessmentevent), [MediaEvent](#mediaevent)

### D.49 Posted

The *Posted* action signals that some [Entity](#Entity) was made accessible in a shared location.

IRI  
https://purl.imsglobal.org/caliper/actions/Posted

Term  
Posted

Related Gloss(es)  
WordNet: [post, put up](http://wordnet-rdf.princeton.edu/id/01573231-v) - *place so as to be noticed*

Supported by  
[Event](#Event), [MessageEvent](#messageevent)

### D.50 Printed

The *Printed* action signals that a mechanical process was invoked in order to produce a physical representation of an [Entity](#Entity).

IRI  
https://purl.imsglobal.org/caliper/actions/Printed

Term  
Printed

Related Gloss(es)  
WordNet: [print, impress](http://wordnet-rdf.princeton.edu/id/01751753-v) - *reproduce by printing*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.51 Published

The *Published* action signals that an [Entity](#Entity) was made available for public consumption.

IRI  
https://purl.imsglobal.org/caliper/actions/Published

Term  
Published

Related Gloss(es)  
WordNet: [release, issue, publish, put out, bring out](http://wordnet-rdf.princeton.edu/id/00969657-v) - *prepare and issue for public distribution or sale*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.52 Questioned

The *Questioned* action signals that some request for information was made.

IRI  
https://purl.imsglobal.org/caliper/actions/Questioned

Term  
Questioned

Related Gloss(es)  
WordNet: [question, query](http://wordnet-rdf.princeton.edu/id/00786670-v) - *pose a question*

Supported by  
[Event](#Event)

### D.53 Ranked

The *Ranked* action signals that quantitative feedback in the form of a [Rating](#Rating) was provided.

IRI  
https://purl.imsglobal.org/caliper/actions/Ranked

Term  
Ranked

Related Gloss(es)  
WordNet: [range, rank, order, rate, place, grade](http://wordnet-rdf.princeton.edu/id/00659723-v) - *assign a rank or rating to*

Supported by  
[Event](#Event), [FeedbackEvent](#FeedbackEvent)

### D.54 Recommended

The *Recommended* action signals that some [Entity](#Entity) was given a favorable label or review.

IRI  
https://purl.imsglobal.org/caliper/actions/Recommended

Term  
Recommended

Related Gloss(es)  
WordNet: [recommend, commend](http://wordnet-rdf.princeton.edu/id/00884469-v) - *express a good opinion of*

Supported by  
[Event](#Event)

### D.55 Removed

The *Removed* action signals the taking away or disposal of some [Entity](#Entity). Inverse of [Added](#action-added).

IRI  
https://purl.imsglobal.org/caliper/actions/Removed

Term  
Removed

Related Gloss(es)  
WordNet: [get rid of, remove](http://wordnet-rdf.princeton.edu/id/02228837-v) - *dispose of*

Supported by  
[Event](#Event)

### D.56 Reset

The *Reset* action signals that an [Entity](#Entity) was refreshed or returned to some initial state.

IRI  
https://purl.imsglobal.org/caliper/actions/Reset

Term  
Reset

Related Gloss(es)  
WordNet: [reset](http://wordnet-rdf.princeton.edu/id/00949623-v) - *set anew*

Supported by  
[Event](#Event), [AssessmentEvent](#assessmentevent)

### D.57 Restarted

The *Restarted* action signals that a process or task was begun again from some initial location, following a previous run or attempt.

IRI  
https://purl.imsglobal.org/caliper/actions/Restarted

Term  
Restarted

Related Gloss(es)  
WordNet: [resume, restart, re-start](http://wordnet-rdf.princeton.edu/id/00350758-v) - *take up or begin anew*

Supported by  
[Event](#Event), [AssessmentEvent](#assessmentevent), [MediaEvent](#mediaevent)

### D.58 Restored

The *Restored* action signals that an archived [Entity](#Entity) was retrieved from long-term storage. Inverse of [Archived](#action-archived).

IRI  
https://purl.imsglobal.org/caliper/actions/Restored

Term  
Restored

Related Gloss(es)  
WordNet: [restore, reconstruct](http://wordnet-rdf.princeton.edu/id/02558146-v) - *return to its original or usable and functioning condition*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.59 Resumed

The *Resumed* action signals that a process or task was started midway through after it was previously stopped at that place. Inverse of [Paused](#action-paused).

IRI  
https://purl.imsglobal.org/caliper/actions/Resumed

Term  
Resumed

Related Gloss(es)  
WordNet: [resume, restart, re-start](http://wordnet-rdf.princeton.edu/id/00350758-v) - *take up or begin anew*

Supported by  
[Event](#Event), [AssessmentEvent](#assessmentevent), [MediaEvent](#mediaevent)

### D.60 Retrieved

The *Retrieved* action signals that an [Entity](#Entity) was accessed or obtained from storage.

IRI  
https://purl.imsglobal.org/caliper/actions/Retrieved

Term  
Retrieved

Related Gloss(es)  
WordNet: [access](http://wordnet-rdf.princeton.edu/id/02253616-v) - *obtain or retrieve from a storage device; as of information on a computer*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.61 Returned

The *Returned* action signals that a workflow that started with the [Launched](#action-launched) action was completed, with the [Agent](#Agent) being directed back to an original location or system.

IRI  
https://purl.imsglobal.org/caliper/actions/Returned

Term  
Returned

Related Gloss(es)  
WordNet: [return](http://wordnet-rdf.princeton.edu/id/02008888-v) - *go or come back to place, condition, or activity where one was before*

Supported by  
[Event](#Event), [ToolLaunchEvent](#ToolLaunchEvent)

### D.62 Reviewed

The *Reviewed* action signals that an [Entity](#Entity) was looked over or appraised for its quality and completeness.

IRI  
https://purl.imsglobal.org/caliper/actions/Reviewed

Term  
Reviewed

Related Gloss(es)  
WordNet: [review, critique](http://wordnet-rdf.princeton.edu/id/00857194-v) - *appraise critically*

Supported by  
[Event](#Event), [AssignableEvent](#AssignableEvent)

### D.63 Rewound

The *Rewound* action signals that a process was moved back from a current place or state to a previous one.

IRI  
https://purl.imsglobal.org/caliper/actions/Rewound

Term  
Rewound

Related Gloss(es)  
WordNet: [rewind](http://wordnet-rdf.princeton.edu/id/01524927-v) - *wind (up) again*

Supported by  
[Event](#Event)

### D.64 Saved

The *Saved* action signals that the current state of an [Entity](#Entity) was stored for future use.

IRI  
https://purl.imsglobal.org/caliper/actions/Saved

Term  
Saved

Related Gloss(es)  
WordNet: [write, save](http://wordnet-rdf.princeton.edu/id/01000931-v) - *record data on a computer*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.65 Searched

The *Searched* action signals that a [Person](#Person) has queried an [Entity](#Entity) to find information or other entities.

IRI  
https://purl.imsglobal.org/caliper/actions/Searched

Term  
Searched

Related Gloss(es)  
WordNet: [search, explore, research](http://wordnet-rdf.princeton.edu/id/00649877-v) - *inquire into*

Supported by  
[Event](#Event), [SearchEvent](#SearchEvent)

### D.66 Sent

The *Sent* action signals that some [Entity](#Entity) was transmitted or transferred.

IRI  
https://purl.imsglobal.org/caliper/actions/Sent

Term  
Sent

Related Gloss(es)  
WordNet: [send, get off, send off](http://wordnet-rdf.princeton.edu/id/01064577-v) - *transfer*

Supported by  
[Event](#Event), [SurveyInvitationEvent](#SurveyInvitationEvent)

### D.67 Shared

The *Shared* action signals that a reference to an [Entity](#Entity) was communicated so that others might experience or learn from the [Entity](#Entity).

IRI  
https://purl.imsglobal.org/caliper/actions/Shared

Term  
Shared

Related Gloss(es)  
WordNet: [share](http://wordnet-rdf.princeton.edu/id/01065952-v) - *communicate*

Supported by  
[Event](#Event), [AnnotationEvent](#AnnotationEvent)

### D.68 Showed

The *Showed* action signals that an [Entity](#Entity) was revealed or made accessible to enable discovery. Inverse of [Hid](#action-hid).

IRI  
https://purl.imsglobal.org/caliper/actions/Showed

Term  
Showed

Related Gloss(es)  
WordNet: [show](http://wordnet-rdf.princeton.edu/id/02141597-v) - *make visible or noticeable*

Supported by  
[Event](#Event)

### D.69 Skipped

The *Skipped* action signals that some [Entity](#Entity) was passed over without being fully examined or completed.

IRI  
https://purl.imsglobal.org/caliper/actions/Skipped

Term  
Skipped

Related Gloss(es)  
WordNet: [jump, skip, pass over, skip over](http://wordnet-rdf.princeton.edu/id/00618188-v) - *bypass*

Supported by  
[Event](#Event), [AssessmentItemEvent](#assessmentitemevent), [QuestionnaireItemEvent](#QuestionnaireItemEvent)

### D.70 Started

The *Started* action signals that some process or task was begun or initiated.

IRI  
https://purl.imsglobal.org/caliper/actions/Started

Term  
Started

Related Gloss(es)  
WordNet: [commence, start, lead off, begin](http://wordnet-rdf.princeton.edu/id/00349400-v) - *set in motion, cause to start*

Supported by  
[Event](#Event), [AssessmentEvent](#assessmentevent), [AssessmentItemEvent](#assessmentitemevent), [QuestionnaireEvent](#QuestionnaireEvent), [QuestionnaireItemEvent](#QuestionnaireItemEvent)

### D.71 Submitted

The *Submitted* action signals that some [Entity](#Entity) was formally turned in for review or analysis.

IRI  
https://purl.imsglobal.org/caliper/actions/Submitted

Term  
Submitted

Related Gloss(es)  
WordNet: [submit, present](http://wordnet-rdf.princeton.edu/id/02267560-v) - *hand over formally*

Supported by  
[Event](#Event), [AssessmentEvent](#assessmentevent), [QuestionnaireEvent](#QuestionnaireEvent)

### D.72 Subscribed

The *Subscribed* action signals that a request was made for the regular delivery of information. Inverse of [Unsubscribed](#action-unsubscribed).

IRI  
https://purl.imsglobal.org/caliper/actions/Subscribed

Term  
Subscribed

Related Gloss(es)  
WordNet: [subscribe to, subscribe, take](http://wordnet-rdf.princeton.edu/id/02214527-v) - *receive or obtain regularly*

Supported by  
[Event](#Event), [ForumEvent](#forumevent)

### D.73 Tagged

The *Tagged* action signals that an [Entity](#Entity) or content was given a label to assist with future discovery and identification.

IRI  
https://purl.imsglobal.org/caliper/actions/Tagged

Term  
Tagged

Related Gloss(es)  
WordNet: [tag, mark, label](http://wordnet-rdf.princeton.edu/id/01591414-v) - *attach a tag or label to*

Supported by  
[Event](#Event), [AnnotationEvent](#AnnotationEvent)

### D.74 TimedOut

The *TimedOut* action signals that a user session was cancelled after a predetermined time interval passed without activity.

IRI  
https://purl.imsglobal.org/caliper/actions/TimedOut

Term  
TimedOut

Related Gloss(es)  
Wiktionary: [time out](https://en.wiktionary.org/wiki/time_out) - *of a task, to be terminated because it was not completed before a time limit*

Supported by  
[Event](#Event), [SessionEvent](#SessionEvent)

### D.75 Unmuted

The *Unmuted* action signals that the sound associated with an [Entity](#Entity) was enabled or made audible. Inverse of [Muted](#action-muted).

IRI  
https://purl.imsglobal.org/caliper/actions/Unmuted

Term  
Unmuted

Related Gloss(es)  
WordNet: [dampen, tone down, damp, dull, muffle, mute](http://wordnet-rdf.princeton.edu/id/02195757-v) - *deaden (a sound or noise), especially by wrapping*

Supported by  
[Event](#Event), [MediaEvent](#mediaevent)

### D.76 Unpublished

The *Unpublished* action signals that a published [Entity](#Entity) was rendered unavailable for public consumption. Inverse of [Published](#action-published).

IRI  
https://purl.imsglobal.org/caliper/actions/Unpublished

Term  
Unpublished

Related Gloss(es)  
WordNet: [release, issue, publish, put out, bring out](http://wordnet-rdf.princeton.edu/id/00969657-v) - *prepare and issue for public distribution or sale*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.77 Unsubscribed

The *Unsubscribed* action signals that a request was made for the regular delivery of information to be stopped or ceased. Inverse of [Subscribed](#action-subscribed).

IRI  
https://purl.imsglobal.org/caliper/actions/Unsubscribed

Term  
Unsubscribed

Related Gloss(es)  
WordNet: [subscribe to, subscribe, take](http://wordnet-rdf.princeton.edu/id/02214527-v) - *receive or obtain regularly*

Supported by  
[Event](#Event), [ForumEvent](#forumevent)

### D.78 Uploaded

The *Uploaded* action signals that a copy of a [DigitalResource](#digitalresource) was transferred from a remote or secondary system to a central or primary system. Inverse of [Downloaded](#action-downloaded).

IRI  
https://purl.imsglobal.org/caliper/actions/Uploaded

Term  
Uploaded

Related Gloss(es)  
WordNet: [upload](http://wordnet-rdf.princeton.edu/id/02238680-v) - *transfer a file or program to a central computer from a smaller computer or a computer at a remote location*

Supported by  
[Event](#Event), [ResourceManagementEvent](#ResourceManagementEvent)

### D.79 Used

The *Used* action signals that an [Agent](#Agent) utilized or employed an [Entity](#Entity) for some purpose.

IRI  
https://purl.imsglobal.org/caliper/actions/Used

Term  
Used

Related Gloss(es)  
WordNet: [utilise, use, employ, utilize, apply](http://wordnet-rdf.princeton.edu/id/01161188-v) - *put into service; make work or employ for a particular purpose or for its inherent or natural purpose*

Supported by  
[Event](#Event), [ToolUseEvent](#ToolUseEvent)

### D.80 Viewed

The *Viewed* action signals that a [Person](#Person) examined or studied a particular [Entity](#Entity).

IRI  
https://purl.imsglobal.org/caliper/actions/Viewed

Term  
Viewed

Related Gloss(es)  
WordNet: [consider, look at, view](http://wordnet-rdf.princeton.edu/id/02134765-v) - *look at carefully; study mentally*

Supported by  
[Event](#Event), [ViewEvent](#viewevent)

## E. Profile Terms

The `Event.profile` value specifies which profile the given Event should be interpreted within.

### E.1 GeneralProfile

Set the `Event.profile` value to *GeneralProfile* if the Event is meant to be interpreted within the [General Profile](#profile-general).

IRI  
caliper:profiles/GeneralProfile

Term  
GeneralProfile

### E.2 AnnotationProfile

Set the `Event.profile` value to *AnnotationProfile* if the Event is meant to be interpreted within the [Annotation Profile](#profile-annotation).

IRI  
caliper:profiles/AnnotationProfile

Term  
AnnotationProfile

### E.3 AssessmentProfile

Set the `Event.profile` value to *AssessmentProfile* if the Event is meant to be interpreted within the [Assessment Profile](#profile-assessment).

IRI  
caliper:profiles/AssessmentProfile

Term  
AssessmentProfile

### E.4 AssignableProfile

Set the `Event.profile` value to *AssignableProfile* if the Event is meant to be interpreted within the [Assignable Profile](#profile-assignable).

IRI  
caliper:profiles/AssignableProfile

Term  
AssignableProfile

### E.5 FeedbackProfile

Set the `Event.profile` value to *FeedbackProfile* if the Event is meant to be interpreted within the [Feedback Profile](#profile-feedback).

IRI  
caliper:profiles/FeedbackProfile

Term  
FeedbackProfile

### E.6 ForumProfile

Set the `Event.profile` value to *ForumProfile* if the Event is meant to be interpreted within the [Forum Profile](#profile-forum).

IRI  
caliper:profiles/ForumProfile

Term  
ForumProfile

### E.7 GradingProfile

Set the `Event.profile` value to *GradingProfile* if the Event is meant to be interpreted within the [Grading Profile](#profile-grading).

IRI  
caliper:profiles/GradingProfile

Term  
GradingProfile

### E.8 MediaProfile

Set the `Event.profile` value to *MediaProfile* if the Event is meant to be interpreted within the [Media Profile](#profile-media).

IRI  
caliper:profiles/MediaProfile

Term  
MediaProfile

### E.9 ReadingProfile

Set the `Event.profile` value to *ReadingProfile* if the Event is meant to be interpreted within the [Reading Profile](#profile-reading).

IRI  
caliper:profiles/ReadingProfile

Term  
ReadingProfile

### E.10 ResourceManagementProfile

Set the `Event.profile` value to *ResourceManagementProfile* if the Event is meant to be interpreted within the [ResourceManagement Profile](#resource-management-profile).

IRI  
caliper:profiles/ResourceManagementProfile

Term  
ResourceManagementProfile

### E.11 SearchProfile

Set the `Event.profile` value to *SearchProfile* if the Event is meant to be interpreted within the [Search Profile](#profile-search).

IRI  
caliper:profiles/SearchProfile

Term  
SearchProfile

### E.12 SessionProfile

Set the `Event.profile` value to *SessionProfile* if the Event is meant to be interpreted within the [Session Profile](#profile-session).

IRI  
caliper:profiles/SessionProfile

Term  
SessionProfile

### E.13 ToolLaunchProfile

Set the `Event.profile` value to *ToolLaunchProfile* if the Event is meant to be interpreted within the [ToolLaunch Profile](#tool-launch-profile).

IRI  
caliper:profiles/ToolLaunchProfile

Term  
ToolLaunchProfile

### E.14 ToolUseProfile

Set the `Event.profile` value to *ToolUseProfile* if the Event is meant to be interpreted within the [ToolUse Profile](#tool-use-profile).

IRI  
caliper:profiles/ToolUseProfile

Term  
ToolUseProfile

## F. LIS Roles

[Membership](#membership) includes an optional `roles` property for assigning one or more roles to an [Event](#Event) `actor` described as a `member` of an `organization`. Role values are limited to the list of Caliper role terms derived from the 1EdTech [LIS](#lisDef) specification. Assigning context roles should prove sufficient in most cases. Whenever a sub-role is specified, the related context role *SHOULD* also be included. For example, a role of `Instructor#TeachingAssistant` *SHOULD* always be accompanied by the `Instructor` role. This is for consistency in how roles are communicated across 1EdTech specifications, like LTI.

### F.1 Administrator

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership#Administrator

Term  
Administrator

Subrole(s)  
#### Administrator#Administrator

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Administrator#Administrator

Term  
Administrator#Administrator

#### Administrator#Developer

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Administrator#Developer

Term  
Administrator#Developer

#### Administrator#ExternalDeveloper

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Administrator#ExternalDeveloper

Term  
Administrator#ExternalDeveloper

#### Administrator#ExternalSupport

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Administrator#ExternalSupport

Term  
Administrator#ExternalSupport

#### Administrator#ExternalSystemAdministrator

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Administrator#ExternalSystemAdministrator

Term  
Administrator#ExternalSystemAdministrator

#### Administrator#Support

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Administrator#Support

Term  
Administrator#Support

#### Administrator#SystemAdministrator

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Administrator#SystemAdministrator

Term  
Administrator#SystemAdministrator

### F.2 ContentDeveloper

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership#ContentDeveloper

Term  
ContentDeveloper

Subrole(s)  
#### ContentDeveloper#ContentDeveloper

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/ContentDeveloper#ContentDeveloper

Term  
ContentDeveloper#ContentDeveloper

#### ContentDeveloper#ContentExpert

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/ContentDeveloper#ContentExpert

Term  
ContentDeveloper#ContentExpert

#### ContentDeveloper#ExternalContentExpert

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/ContentDeveloper#ExternalContentExpert

Term  
ContentDeveloper#ExternalContentExpert

#### ContentDeveloper#Librarian

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/ContentDeveloper#Librarian

Term  
ContentDeveloper#Librarian

### F.3 Instructor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership#Instructor

Term  
Instructor

Subrole(s)  
#### Instructor#ExternalInstructor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#ExternalInstructor

Term  
Instructor#ExternalInstructor

#### Instructor#Grader

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#Grader

Term  
Instructor#Grader

#### Instructor#GuestInstructor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#GuestInstructor

Term  
Instructor#GuestInstructor

#### Instructor#Instructor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#Instructor

Term  
Instructor#Instructor

#### Instructor#Lecturer

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#Lecturer

Term  
Instructor#Lecturer

#### Instructor#PrimaryInstructor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#PrimaryInstructor

Term  
Instructor#PrimaryInstructor

#### Instructor#SecondaryInstructor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#SecondaryInstructor

Term  
Instructor#SecondaryInstructor

#### Instructor#TeachingAssistant

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#TeachingAssistant

Term  
Instructor#TeachingAssistant

#### Instructor#TeachingAssistantGroup

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#TeachingAssistantGroup

Term  
Instructor#TeachingAssistantGroup

#### Instructor#TeachingAssistantOffering

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#TeachingAssistantOffering

Term  
Instructor#TeachingAssistantOffering

#### Instructor#TeachingAssistantSection

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#TeachingAssistantSection

Term  
Instructor#TeachingAssistantSection

#### Instructor#TeachingAssistantTemplate

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#TeachingAssistantTemplate

Term  
Instructor#TeachingAssistantTemplate

### F.4 Learner

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership#Learner

Term  
Learner

Subrole(s)  
#### Learner#ExternalLearner

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Learner#ExternalLearner

Term  
Learner#ExternalLearner

#### Learner#GuestLearner

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Learner#GuestLearner

Term  
Learner#GuestLearner

#### Learner#Learner

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Learner#Learner

Term  
Learner#Learner

#### Learner#NonCreditLearner

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Learner#NonCreditLearner

Term  
Learner#NonCreditLearner

### F.5 Manager

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership#Manager

Term  
Manager

Subrole(s)  
#### Manager#AreaManager

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Manager#AreaManager

Term  
Manager#AreaManager

#### Manager#CourseCoordinator

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Manager#CourseCoordinator

Term  
Manager#CourseCoordinator

#### Manager#ExternalObserver

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Manager#ExternalObserver

Term  
Manager#ExternalObserver

#### Manager#Manager

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Manager#Manager

Term  
Manager#Manager

#### Manager#Observer

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Manager#Observer

Term  
Manager#Observer

### F.6 Member

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership#Member

Term  
Member

Subrole(s)  
#### Member#Member

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Member#Member

Term  
Member#Member

### F.7 Mentor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership#Mentor

Term  
Mentor

Subrole(s)  
#### Mentor#Advisor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#Advisor

Term  
Mentor#Advisor

#### Mentor#ExternalAdvisor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#ExternalAdvisor

Term  
Mentor#ExternalAdvisor

#### Mentor#ExternalAuditor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#ExternalAuditor

Term  
Mentor#ExternalAuditor

#### Mentor#ExternalLearningFacilitator

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#ExternalLearningFacilitator

Term  
Mentor#ExternalLearningFacilitator

#### Mentor#ExternalMentor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#ExternalMentor

Term  
Mentor#ExternalMentor

#### Mentor#ExternalReviewer

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#ExternalReviewer

Term  
Mentor#ExternalReviewer

#### Mentor#ExternalTutor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#ExternalTutor

Term  
Mentor#ExternalTutor

#### Mentor#LearningFacilitator

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#LearningFacilitator

Term  
Mentor#LearningFacilitator

#### Mentor#Mentor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#Mentor

Term  
Mentor#Mentor

#### Mentor#Reviewer

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#Reviewer

Term  
Mentor#Reviewer

#### Mentor#Tutor

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Mentor#Tutor

Term  
Mentor#Tutor

### F.8 Officer

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership#Officer

Term  
Officer

Subrole(s)  
#### Officer#Chair

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Officer#Chair

Term  
Officer#Chair

#### Officer#Secretary

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Officer#Secretary

Term  
Officer#Secretary

#### Officer#Treasurer

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Officer#Treasurer

Term  
Officer#Treasurer

#### Officer#Vice-Chair

IRI  
http://purl.imsglobal.org/vocab/lis/v2/membership/Officer#Vice-Chair

Term  
Officer#Vice-Chair

## G. LIS Statuses

The status of a [Membership](#Membership) within an [Organization](#Organization) can be set to one of the following states: *Active* or *Inactive*.

### G.1 Active

Set the `Membership.status` value to *Active* if the [Membership](#Membership) is associated with an active `Membership.member`.

IRI  
http://purl.imsglobal.org/vocab/lis/v2/status#Active

Term  
Active

### G.2 Inactive

Set the `Membership.status` value to *Inactive* if the [Membership](#Membership) is associated with an inactive `Membership.member`.

IRI  
http://purl.imsglobal.org/vocab/lis/v2/status#Inactive

Term  
Inactive

## H. LTI Message Types

The Caliper [LtiLink](#LtiLink) is provisioned with an optional `messageType` property for describing the type of LTI message associated with the [ToolLaunchEvent](#ToolLaunchEvent). The value range is limited to the following string values:

### H.1 LtiDeepLinkingRequest

Set the `LtiLink.messageType` value to *LtiDeepLinkingRequest* if the [LtiLink](#LtiLink) is associated with an LTI deep linking request message.

IRI  
<https://purl.imsglobal.org/caliper/LtiDeepLinkingRequest>

Term  
LtiDeepLinkingRequest

### H.2 LtiResourceLinkRequest

Set the `LtiLink.messageType` value to *LtiResourceLinkRequest* if the [LtiLink](#LtiLink) is associated with an LTI resource link launch request message.

IRI  
<https://purl.imsglobal.org/caliper/LtiResourceLinkRequest>

Term  
LtiResourceLinkRequest

## I. System Identifier Types

Caliper provides a controlled vocabulary for enumerating various categories of [SystemIdentifier](#SystemIdentifier) types associated with a Caliper [Entity](#Entity) that may prove meaningful when exchanging identifiers between systems (especially with respect to other 1EdTech standards).

### I.1 AccountUserName

Set the `SystemIdentifier.identifierType` string value to *AccountUserName* if the [SystemIdentifier](#SystemIdentifier) is the username of a system account.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/AccountUserName

Term  
AccountUserName

### I.2 EmailAddress

Set the `SystemIdentifier.identifierType` string value to *EmailAddress* if the [SystemIdentifier](#SystemIdentifier) is an email address.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/EmailAddress

Term  
EmailAddress

### I.3 LisSourcedId

Set the `SystemIdentifier.identifierType` string value to *LisSourcedId* if the [SystemIdentifier](#SystemIdentifier) is a LIS `sourcedId`.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/LisSourcedId

Term  
LisSourcedId

### I.4 LtiContextId

Set the `SystemIdentifier.identifierType` string value to *LtiContextId* if the [SystemIdentifier](#SystemIdentifier) is an LTI `context.id`.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/LtiContextId

Term  
LtiContextId

### I.5 LtiDeploymentId

Set the `SystemIdentifier.identifierType` string value to *LtiDeploymentId* if the [SystemIdentifier](#SystemIdentifier) is an LTI `deployment_id`.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/LtiDeploymentId

Term  
LtiDeploymentId

### I.6 LtiPlatformId

Set the `SystemIdentifier.identifierType` string value to *LtiPlatformId* if the [SystemIdentifier](#SystemIdentifier) is an LTI `tool_platform.guid`.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/LtiPlatformId

Term  
LtiPlatformId

### I.7 LtiToolId

Set the `SystemIdentifier.identifierType` string value to *LtiToolId* if the [SystemIdentifier](#SystemIdentifier) is an LTI `tool_id`.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/LtiToolId

Term  
LtiToolId

### I.8 LtiUserId

Set the `SystemIdentifier.identifierType` string value to *LtiUserId* if the [SystemIdentifier](#SystemIdentifier) is an LTI `user_id`.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/LtiUserId

Term  
LtiUserId

### I.9 OneRosterSourcedId

Set the `SystemIdentifier.identifierType` string value to *OneRosterSourcedId* if the [SystemIdentifier](#SystemIdentifier) is a One Roster `sourcedId`.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/OneRosterSourcedId

Term  
OneRosterSourcedId

### I.10 Other

Set the `SystemIdentifier.identifierType` string value to *Other* if the [SystemIdentifier](#SystemIdentifier) has no matching enumerated type.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/Other

Term  
Other

### I.11 SisSourcedId

Set the `SystemIdentifier.identifierType` string value to *SisSourcedId* if the [SystemIdentifier](#SystemIdentifier) is a student information system (SIS) `sourcedId`.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/SisSourcedId

Term  
SisSourcedId

### I.12 SystemId

Set the `SystemIdentifier.identifierType` string value to *SystemId* if the [SystemIdentifier](#SystemIdentifier) is a system identifier.

IRI  
http://purl.imsglobal.org/vocab/systemIdentifiers/SystemId

Term  
SystemId

## J. Use Metrics

The [AggregateMeasure](#AggregateMeasure) entity includes a required `metric` property for denoting the metric related to the [ToolUseEvent](#ToolUseEvent). Metric string values are limited to the list of Caliper terms listed below.

### J.1 AssessmentsPassed

Set the `AggregateMeasure.metric` string value to *AssessmentsPassed* if the [AggregateMeasure](#AggregateMeasure) represents a count of assessments that have been passed by the learner.

IRI  
https://purl.imsglobal.org/caliper/metrics/AssessmentsPassed

Term  
AssessmentsPassed

### J.2 AssessmentsSubmitted

Set the `AggregateMeasure.metric` string value to *AssessmentsSubmitted* if the [AggregateMeasure](#AggregateMeasure) represents a count of assessments that have been submitted by the learner.

IRI  
https://purl.imsglobal.org/caliper/metrics/AssessmentsSubmitted

Term  
AssessmentsSubmitted

### J.3 MinutesOnTask

Set the `AggregateMeasure.metric` string value to *MinutesOnTask* if the [AggregateMeasure](#AggregateMeasure) represents active time spent by learner utilizing the tool.

IRI  
https://purl.imsglobal.org/caliper/metrics/MinutesOnTask

Term  
MinutesOnTask

### J.4 SkillsMastered

Set the `AggregateMeasure.metric` string value to *SkillsMastered* if the [AggregateMeasure](#AggregateMeasure) represents a count of learning skills or targets for which the learner has demonstrated understanding.

IRI  
https://purl.imsglobal.org/caliper/metrics/SkillsMastered

Term  
SkillsMastered

### J.5 StandardsMastered

Set the `AggregateMeasure.metric` string value to *StandardsMastered* if the [AggregateMeasure](#AggregateMeasure) represents a count of learning standards or competencies for which the learner has demonstrated understanding.

IRI  
https://purl.imsglobal.org/caliper/metrics/StandardsMastered

Term  
StandardsMastered

### J.6 UnitsCompleted

Set the `AggregateMeasure.metric` string value to *UnitsCompleted* if the [AggregateMeasure](#AggregateMeasure) represents a count of instructional units completed by the learner.

IRI  
https://purl.imsglobal.org/caliper/metrics/UnitsCompleted

Term  
UnitsCompleted

### J.7 UnitsPassed

Set the `AggregateMeasure.metric` string value to *UnitsPassed* if the [AggregateMeasure](#AggregateMeasure) represents a count of instructional units completed by the learner, submitted for evaluation, and scored with a passing mark.

IRI  
https://purl.imsglobal.org/caliper/metrics/UnitsPassed

Term  
UnitsPassed

### J.8 WordsRead

Set the `AggregateMeasure.metric` string value to *WordsRead* if the [AggregateMeasure](#AggregateMeasure) represents a count of the number of words read by the learner.

IRI  
https://purl.imsglobal.org/caliper/metrics/WordsRead

Term  
WordsRead

## K. Revision History

*This section is non-normative.*

### K.1 Version History

| Version No. | Release Date | Comments |
|----|----|----|
| 1EdTech Base Document 1.2 | 21 October 2020 | The first Base Document release. |
| 1EdTech Candidate Final Document 1.2 | 27 March 2020 | The first Candidate Final release. |

## L. References

### L.1 Normative references

\[CALIPER-12-CERT\]  
[Caliper Analytics® Sensor Certification Guide 1.2](https://www.imsglobal.org/spec/caliper/v1p2/cert). Mosbacker, Bracken; Whyte, Anthony. 1EdTech Consortium. URL: <https://www.imsglobal.org/spec/caliper/v1p2/cert>

\[CALIPER-12-CONTEXT\]  
[Caliper Analytics® JSON-LD Context 1.2](http://purl.imsglobal.org/ctx/caliper/v1p2/). Whyte, Anthony. 1EdTech Consortium. URL: <http://purl.imsglobal.org/ctx/caliper/v1p2/>

\[CALIPER-12-ERRATA\]  
[Caliper Analytics® Specification 1.2 Errata](https://www.imsglobal.org/spec/v1p2/errata/). 1EdTech Consortium. URL: <https://www.imsglobal.org/spec/v1p2/errata/>

\[JSON-LD\]  
[JSON-LD 1.0](https://www.w3.org/TR/json-ld/). Manu Sporny; Gregg Kellogg; Markus Lanthaler. W3C. 16 January 2014. W3C Recommendation. URL: <https://www.w3.org/TR/json-ld/>

\[LIS-20\]  
[1EdTech Learning Information Services v2.0](https://www.imsglobal.org/lis/). L. Feng; W. Lee; C. Smythe. 1EdTech Consortium. June 2011. URL: <https://www.imsglobal.org/lis/>

\[LTI-13\]  
[1EdTech Learning Tools Interoperability® Core Specification v1.3](https://www.imsglobal.org/spec/lti/v1p3/). C. Vervoort; N. Mills. 1EdTech Consortium. April 2019. 1EdTech Final Release. URL: <https://www.imsglobal.org/spec/lti/v1p3/>

\[LTI-DL-20\]  
[1EdTech Learning Tools Interoperability® Deep Linking 2.0](https://www.imsglobal.org/spec/lti-dl/v2p0/). C. Vervoort; E. Preston. 1EdTech Consortium. April 2019. 1EdTech Final Release. URL: <https://www.imsglobal.org/spec/lti-dl/v2p0/>

\[rdf-concepts\]  
[Resource Description Framework (RDF): Concepts and Abstract Syntax](https://www.w3.org/TR/rdf-concepts/). Graham Klyne; Jeremy Carroll. W3C. 10 February 2004. W3C Recommendation. URL: <https://www.w3.org/TR/rdf-concepts/>

\[RFC2119\]  
[Key words for use in RFCs to Indicate Requirement Levels](https://tools.ietf.org/html/rfc2119). S. Bradner. IETF. March 1997. Best Current Practice. URL: <https://tools.ietf.org/html/rfc2119>

\[RFC2396\]  
[Uniform Resource Identifiers (URI): Generic Syntax](https://tools.ietf.org/html/rfc2396). T. Berners-Lee; R. Fielding; L. Masinter. IETF. August 1998. Draft Standard. URL: <https://tools.ietf.org/html/rfc2396>

\[RFC3987\]  
[Internationalized Resource Identifiers (IRIs)](https://tools.ietf.org/html/rfc3987). M. Duerst; M. Suignard. IETF. January 2005. Proposed Standard. URL: <https://tools.ietf.org/html/rfc3987>

\[RFC4122\]  
[A Universally Unique IDentifier (UUID) URN Namespace](https://tools.ietf.org/html/rfc4122). P. Leach; M. Mealling; R. Salz. IETF. July 2005. Proposed Standard. URL: <https://tools.ietf.org/html/rfc4122>

\[RFC6750\]  
[The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://tools.ietf.org/html/rfc6750). M. Jones; D. Hardt. IETF. October 2012. Proposed Standard. URL: <https://tools.ietf.org/html/rfc6750>

\[RFC7231\]  
[Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content](https://httpwg.org/specs/rfc7231.html). R. Fielding, Ed.; J. Reschke, Ed.. IETF. June 2014. Proposed Standard. URL: <https://httpwg.org/specs/rfc7231.html>

\[RFC7807\]  
[Problem Details for HTTP APIs](https://tools.ietf.org/html/rfc7807). M. Nottingham; E. Wilde. IETF. March 2016. Proposed Standard. URL: <https://tools.ietf.org/html/rfc7807>

### L.2 Informative references

\[CALIPER-12-IMPL\]  
[Caliper Analytics® Sensor Implementation Guide 1.2](https://www.imsglobal.org/spec/caliper/v1p2/impl). Mosbacker, Bracken; Whyte, Anthony. 1EdTech Consortium. URL: <https://www.imsglobal.org/spec/caliper/v1p2/impl>

## M. List of Contributors

The following individuals contributed to the development of this document:

| Name              | Organization                   |
|-------------------|--------------------------------|
| Anthony Whyte     | University of Michigan         |
| Viktor Haag       | D2L                            |
| Andrew Gardener   | University of British Columbia |
| Yeona Jang        | Explorance                     |
| Dan Carroll       | Clever                         |
| Daniel Green      | VitalSource                    |
| Sam Sciolla       | University of Michigan         |
| Lance E Sloan     | University of Michigan         |
| Kara Armstrong    | Unizin                         |
| Markus Gylling    | 1EdTech                        |
| Linda Feng        | Unicon                         |
| André N'guettia   | Pennsylvania State University  |
| Eric Preston      | Blackboard, Inc.               |
| Oxana Jurosevic   | Instructure                    |
| Bracken Mosbacker | 1EdTech                        |
| Joshua McGhee     | 1EdTech                        |

[↑](#title)

1EdTech Consortium, Inc. ("1EdTech") is publishing the information contained in this document ("Specification") for purposes of scientific, experimental, and scholarly collaboration only.

1EdTech makes no warranty or representation regarding the accuracy or completeness of the Specification.

This material is provided on an "As Is" and "As Available" basis.

The Specification is at all times subject to change and revision without notice.

It is your sole responsibility to evaluate the usefulness, accuracy, and completeness of the Specification as it relates to you.

1EdTech would appreciate receiving your comments and suggestions.

Please contact 1EdTech through our website at http://www.imsglobal.org.

Please refer to Document Name: Caliper Analytics® Specification 1.2

Date: 27 March 2020

Specification Images: 

![](https://www.imsglobal.org/sites/default/files/specs/images/caliper/1p2/transparent.gif)
