---
title: "Competencies and Academic Standards Exchange (CASE) Service 1.0"
source_url: https://www.imsglobal.org/spec/case/v1p0/
fetched: 2026-11-28
fetched_with: curl
publisher: 1EdTech Consortium
license_terms: "© 2020 1EdTech Consortium, Inc.; Use subject to 1EdTech specification license at http://www.imsglobal.org/speclicense.html; IPR policy: imsipr_policyFinal.pdf"
---

# 1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0

1EdTech Final Release\
Version 1.0

1EdTech Final Release

|  |  |
|----|----|
| Date Issued: | July 7, 2017 |
| Status: | This document is made available for adoption by the public community at large. |
| This version: | <https://www.imsglobal.org/spec/case/v1p0/> |

## IPR and Distribution Notice

Recipients of this document are requested to submit, with their comments, notification of any relevant patent claims or other intellectual property rights of which they may be aware that might be infringed by any implementation of the specification set forth in this document, and to provide supporting documentation.

1EdTech takes no position regarding the validity or scope of any intellectual property or other rights that might be claimed to pertain to the implementation or use of the technology described in this document or the extent to which any license under such rights might or might not be available; neither does it represent that it has made any effort to identify any such rights. Information on 1EdTech's procedures with respect to rights in 1EdTech specifications can be found at the 1EdTech Intellectual Property Rights web page: <http://www.imsglobal.org/ipr/imsipr_policyFinal.pdf>.

Use of this specification to develop products or services is governed by the license with 1EdTech found on the 1EdTech website: <http://www.imsglobal.org/speclicense.html>.

Permission is granted to all parties to use excerpts from this document as needed in producing requests for proposals.

The limited permissions granted above are perpetual and will not be revoked by 1EdTech or its successors or assigns.

THIS SPECIFICATION IS BEING OFFERED WITHOUT ANY WARRANTY WHATSOEVER, AND IN PARTICULAR, ANY WARRANTY OF NONINFRINGEMENT IS EXPRESSLY DISCLAIMED. ANY USE OF THIS SPECIFICATION SHALL BE MADE ENTIRELY AT THE IMPLEMENTER'S OWN RISK, AND NEITHER THE CONSORTIUM, NOR ANY OF ITS MEMBERS OR SUBMITTERS, SHALL HAVE ANY LIABILITY WHATSOEVER TO ANY IMPLEMENTER OR THIRD PARTY FOR ANY DAMAGES OF ANY NATURE WHATSOEVER, DIRECTLY OR INDIRECTLY, ARISING FROM THE USE OF THIS SPECIFICATION.

Public contributions, comments and questions can be posted here: <http://www.imsglobal.org/forums/ims-glc-public-forums-and-resources>.

© 2020 1EdTech Consortium, Inc. All Rights Reserved.

Trademark information: <http://www.imsglobal.org/copyright.html>

## Abstract

The Competencies and Academic Standards Exchange (CASE) Service specification is the definition of how systems achieve the exchange of information about learning standards and/or competencies. The key aim is to replace the current ways of documenting a learning standard and competency, typically a PDF or HTML document, by one which is machine readable both syntactically and semantically. Further, using this new specification it will be possible to electronically exchange these definitions so that applications, systems and tools can readily access this data.

## Table of Contents

1.  [1. Introduction](#introduction)
    1.  [1.1 Conformance Statements](#conformance-statements)
    2.  [1.2 Document Set](#document-set-0)
2.  [A. Revision History](#revision-history)
    1.  [A.1 Version History](#version-history)
    2.  [A.2 Changes in the Release](#changes-in-the-release)
3.  [B. References](#references)
    1.  [B.1 Normative references](#normative-references)
4.  [C. List of Contributors](#contributors)

## 1. Introduction[](#introduction)[](#introduction)

The Competencies and Academic Standards Exchange (CASE) specification defines how systems exchange and manage information about learning standards and/or competencies in a consistent and referenceable way. The key aim is to replace the current ways of documenting and referencing learning standards and competencies, which are typically published as a PDF or HTML document intended to be read by humans, by one which is also machine readable both syntactically and semantically. This allows for "Common Alignments" for content and referenceable unique identifiers for use in certificates and transcripts. Further, using this new specification it will be possible to electronically exchange these definitions so that applications, systems and tools can readily access and manage this data. This includes LMSs, Assessment tools, Curriculum Management applications, certificate and competency based evaluation systems and any other tool, process or content that would need to align to or reference a competency or framework.

### 1.1 Conformance Statements[](#conformance)[](#conformance-statements)

This document is an informative resource in the Document Set of the 1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0 specification \[[CASE-10](#bib-case-10 "Competencies and Academic Standards Exchange (CASE) Service Version 1.0")\]. As such, it does not include any normative requirements. Occurrences in this document of terms such as MAY, MUST, MUST NOT, SHOULD or RECOMMENDED have no impact on the conformance critera for implementors of this specification.

### 1.2 Document Set[](#document-set)[](#document-set-0)

The documents that make up this specification are:

- [Competencies and Academic Standards Exchange (CASE) Service Version 1.0](https://www.imsglobal.org/activity/case/)
- [1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: Information Model](https://www.imsglobal.org/spec/case/v1p0/caseservicev1p0_infomodelv1p0.html)
- [1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: REST/JSON Binding](https://www.imsglobal.org/spec/case/v1p0/caseservicev1p0_restbindv1p0.html)
- [1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: JSON-LD Binding](https://www.imsglobal.org/spec/case/v1p0/jsonld/)
- [1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: Best Practices and Implementation Guide](https://www.imsglobal.org/spec/case/v1p0/impl/)
- [1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: Conformance and Certification](https://www.imsglobal.org/spec/case/v1p0/cert/)
- [1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: OpenAPI Schema](https://purl.imsglobal.org/spec/case/v1p0/schema/openapi/)
- [1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: JSON Schema](https://purl.imsglobal.org/spec/case/v1p0/schema/json/)
- [1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: JSON-LD Context](https://purl.imsglobal.org/spec/case/v1p0/context/)

## A. Revision History[](#revisionhistory)[](#revision-history)

### A.1 Version History[](#version-history)[](#version-history)

| Version No. | Release Date | Comments |
|----|----|----|
| 1EdTech Final Release 1.0 | July 7, 2017 | The first formal Final Release that is ready for public adoption and implementation. |

### A.2 Changes in the Release[](#changes-in-the-release)[](#changes-in-the-release)

The changes made in this document are:

- The first formal Final Release that is ready for public adoption and implementation.

## B. References[](#references)

### B.1 Normative references[](#normative-references)

\[CASE-10\]  
[Competencies and Academic Standards Exchange (CASE) Service Version 1.0](https://www.imsglobal.org/activity/case/). 1EdTech Consortium. July 2017. 1EdTech Final Release. URL: <https://www.imsglobal.org/activity/case/>

\[CASE-CERT-10\]  
[1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: Conformance and Certification](https://www.imsglobal.org/spec/case/v1p0/cert/). 1EdTech Consortium. July 7, 2017. 1EdTech Final Release. URL: <https://www.imsglobal.org/spec/case/v1p0/cert/>

\[CASE-CONTEXT-10\]  
[1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: JSON-LD Context](https://purl.imsglobal.org/spec/case/v1p0/context/). 1EdTech Consortium. June 18, 2020. 1EdTech Candidate Final. URL: <https://purl.imsglobal.org/spec/case/v1p0/context/>

\[CASE-IMPL-10\]  
[1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: Best Practices and Implementation Guide](https://www.imsglobal.org/spec/case/v1p0/impl/). 1EdTech Consortium. July 7, 2017. 1EdTech Final Release. URL: <https://www.imsglobal.org/spec/case/v1p0/impl/>

\[CASE-INFO-10\]  
[1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: Information Model](https://www.imsglobal.org/spec/case/v1p0/caseservicev1p0_infomodelv1p0.html). 1EdTech Consortium. July 7, 2017. 1EdTech Final Release. URL: <https://www.imsglobal.org/spec/case/v1p0/caseservicev1p0_infomodelv1p0.html>

\[CASE-JSON-10\]  
[1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: JSON Schema](https://purl.imsglobal.org/spec/case/v1p0/schema/json/). 1EdTech Consortium. June 18, 2020. 1EdTech Candidate Final. URL: <https://purl.imsglobal.org/spec/case/v1p0/schema/json/>

\[CASE-JSONLD-10\]  
[1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: JSON-LD Binding](https://www.imsglobal.org/spec/case/v1p0/jsonld/). 1EdTech Consortium. June 18, 2020. 1EdTech Candidate Final. URL: <https://www.imsglobal.org/spec/case/v1p0/jsonld/>

\[CASE-OPEN-10\]  
[1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: OpenAPI Schema](https://purl.imsglobal.org/spec/case/v1p0/schema/openapi/). 1EdTech Consortium. July 7, 2017. 1EdTech Final Release. URL: <https://purl.imsglobal.org/spec/case/v1p0/schema/openapi/>

\[CASE-REST-10\]  
[1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0: REST/JSON Binding](https://www.imsglobal.org/spec/case/v1p0/caseservicev1p0_restbindv1p0.html). 1EdTech Consortium. July 7, 2017. 1EdTech Final Release. URL: <https://www.imsglobal.org/spec/case/v1p0/caseservicev1p0_restbindv1p0.html>

\[RFC2119\]  
[Key words for use in RFCs to Indicate Requirement Levels](https://tools.ietf.org/html/rfc2119). S. Bradner. IETF. March 1997. Best Current Practice. URL: <https://tools.ietf.org/html/rfc2119>

## C. List of Contributors[](#contributors)

The following individuals contributed to the development of this document:

| Name              | Organization                          |
|-------------------|---------------------------------------|
| Raymond Baranoski | SAFARI Montage (USA)                  |
| Diana Bidulescu   | Houston ISD (USA)                     |
| Adam Blum         | OpenEd (USA)                          |
| Jared Booth       | HMH (USA)                             |
| Clyde Boyer       | Trinity Education Group (USA)         |
| Barry Brahier     | Infinite Campus (USA)                 |
| Christine Case    | Trinity Education Group (USA)         |
| Joseph Chapman    | D2L (Canada)                          |
| Chris Chung       | 1EdTech (USA)                         |
| Deb Everhart      | Learning Objects (USA)                |
| David Gappa       | SAFARI Montage (USA)                  |
| Jeremy Gatza      | Florida Virtual School (USA)          |
| Jeff Grann        | Capella University (USA)              |
| Bob Grogan        | eLumen (USA)                          |
| Jeroen Hamers     | Kennisnet (Netherlands)               |
| Joel Hernandez    | eLumen (USA)                          |
| Jill Hobson       | 1EdTech (USA)                         |
| Chris Houston     | Capella University (USA)              |
| Jamey Hynds       | Katy ISD (USA)                        |
| Brian Kubota      | Pearson (USA)                         |
| Andy Kuritizky    | HMH (USA)                             |
| Mark Lueba        | 1EdTech (USA)                         |
| Karl Lloyd        | Instructure (USA)                     |
| Joshua Marks      | PCG (USA)                             |
| Lisa Mattson      | 1EdTech (USA)                         |
| David Mayes       | Gwinnett County Schools (USA)         |
| Greg Nadeau       | PCG (USA)                             |
| Henk Nijstad      | Kennisnet (Netherlands)               |
| Hugh Norwood      | Trinity Education Group (USA)         |
| Robert Pangborn   | IBM (USA)                             |
| Steve Polyak      | ACT (USA)                             |
| Brandt Redd       | Smarter Balance (USA)                 |
| Jennifer Reichlin | Pearson (USA)                         |
| William Santo     | D2L (Canada)                          |
| Bob Schloss       | IBM (USA)                             |
| McCall Smith      | Instructure (USA)                     |
| Colin Smyth       | 1EdTech (USA)                         |
| Davant Stewart    | Houston ISD (USA)                     |
| Stewart Sutton    | Dublin Core (USA)                     |
| Marcia van Oplo   | Kennisnet (Netherlands)               |
| Michele Wagner    | Baltimore County Public Schools (USA) |
| David Ward        | PCG (USA)                             |
| Jennifer Whiting  | Florida Virtual School (USA)          |
| Avi Yashchin      | IBM (USA)                             |

[↑](#title)

1EdTech Consortium, Inc. ("1EdTech") is publishing the information contained in this document ("Specification") for purposes of scientific, experimental, and scholarly collaboration only.

1EdTech makes no warranty or representation regarding the accuracy or completeness of the Specification.

This material is provided on an "As Is" and "As Available" basis.

The Specification is at all times subject to change and revision without notice.

It is your sole responsibility to evaluate the usefulness, accuracy, and completeness of the Specification as it relates to you.

1EdTech would appreciate receiving your comments and suggestions.

Please contact 1EdTech through our website at http://www.imsglobal.org.

Please refer to Document Name: 1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.0 1.0

Date: July 7, 2017
