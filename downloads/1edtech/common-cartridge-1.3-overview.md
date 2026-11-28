---
title: "1EdTech Common Cartridge v1.3 Overview"
source_url: https://www.imsglobal.org/cc/ccv1p3/imscc_Overview-v1p3.html
fetched: 2026-11-28
fetched_with: curl
publisher: 1EdTech Consortium
license_terms: "Copyright © 2008 - 2013 1EdTech Consortium.; IPR policy: imsipr_policyFinal.pdf"
---

- [1.1       References](/cc/ccv1p3/imscc_Overview-v1p3.html#toc-1)
- [2.1       Updated LTI Link Description](/cc/ccv1p3/imscc_Overview-v1p3.html#toc-2)
- [2.2       Additional Resource Types](/cc/ccv1p3/imscc_Overview-v1p3.html#toc-3)
- [2.3       Resource Type Extensions](/cc/ccv1p3/imscc_Overview-v1p3.html#toc-4)
- [2.4       XML Descriptor File Inline in the 1EdTech Manifest](/cc/ccv1p3/imscc_Overview-v1p3.html#toc-5)
- [2.5       Support for Multiple Question Banks](/cc/ccv1p3/imscc_Overview-v1p3.html#toc-6)
- [2.6       Namespace Changes](/cc/ccv1p3/imscc_Overview-v1p3.html#toc-7)
- [List of Contributors](/cc/ccv1p3/imscc_Overview-v1p3.html#toc-8)

1EdTech Final Release

![1EdTech Logo](/sites/default/files/imslogo.png)

1EdTech Common Cartridge Profile: Overview

 

Version 1.3 Final Specification

Date Issued:            15 July 2013

Latest version:         [/cc/index.html](/cc/index.html)

 

**IPR and Distribution Notices**\
Recipients of this document are requested to submit, with their comments, notification of any relevant patent claims or other intellectual property rights of which they may be aware that might be infringed by any implementation of the specification set forth in this document, and to provide supporting documentation.

1EdTech takes no position regarding the validity or scope of any intellectual property or other rights that might be claimed to pertain to the implementation or use of the technology described in this document or the extent to which any license under such rights might or might not be available; neither does it represent that it has made any effort to identify any such rights. Information on 1EdTech’s procedures with respect to rights in 1EdTech specifications can be found at the 1EdTech Intellectual Property Rights web page: [/sites/default/files/imsipr_policyFinal.pdf](/sites/default/files/imsipr_policyFinal.pdf) .

Copyright © 2008 - 2013 1EdTech Consortium. All Rights Reserved.

Use of this specification to develop products or services is governed by the license with 1EdTech found on the 1EdTech website: [/license.html](/license.html) .

Permission is granted to all parties to use excerpts from this document as needed in producing requests for proposals.

The limited permissions granted above are perpetual and will not be revoked by 1EdTech or its successors or assigns.

THIS SPECIFICATION IS BEING OFFERED WITHOUT ANY WARRANTY WHATSOEVER, AND IN PARTICULAR, ANY WARRANTY OF NONINFRINGEMENT IS EXPRESSLY DISCLAIMED. ANY USE OF THIS SPECIFICATION SHALL BE MADE ENTIRELY AT THE IMPLEMENTER'S OWN RISK, AND NEITHER THE CONSORTIUM, NOR ANY OF ITS MEMBERS OR SUBMITTERS, SHALL HAVE ANY LIABILITY WHATSOEVER TO ANY IMPLEMENTER OR THIRD PARTY FOR ANY DAMAGES OF ANY NATURE WHATSOEVER, DIRECTLY OR INDIRECTLY, ARISING FROM THE USE OF THIS SPECIFICATION.

For comments and feedback, join the discussion at: [/forums/ims-glc-public-forums-and-resources/common-cartridge-public-forum](/forums/ims-glc-public-forums-and-resources/common-cartridge-public-forum)

 

 

**© 2013 1EdTech Consortium, Inc.**\
**All Rights Reserved.**

The 1EdTech Logo, Learning Tools Interoperability (LTI), Question and Test Interoperability (QTI), and Accessible Portable Item Protocol (APIP) are trademarks of the 1EdTech Consortium, Inc. in the United States and/or other countries.\
 Document Name:  1EdTech Common Cartridge Profile: Overview v1.3 Final Release – Date: 15 July 2013

\

# 1                  Overview

Common Cartridge is a set of open standards, freely available and without royalty, developed by a global industry consortium with over 80 voting members. These standards, if followed by content developers and learning platforms, enable strict interoperability between content and systems. The standards  support great flexibility in the type of digital content supported (content can actually be applications) and the location of the content (content and applications in a Common Cartridge can be distributed).

Common Cartridge solves two problems. The first is to provide a standard way to represent digital course materials for use in online learning systems so that content can be developed in one format and used across a wide variety of learning systems (often referred to as course management systems, learning management systems, virtual learning environments, or instructional management systems). The second is to enable new publishing models for online course materials and digital books that are modular, web-distributed, interactive, and customizable. The focus of Common Cartridge ususally centers around  the interactive collaborative learning situations, typically with a teacher, professor, or instructor involved in guiding learners. The learning materials can be online, offline, or both - a situation often referred to as hybrid or blended learning. Common Cartridge may be used to facilitate self-paced online learning as well, but Common Cartridge was developed specifically to enable support of online or blended interactive and collaborative courses and seminars that have become mainstream in the last 10 years for various types of education scenarios.

Use of Common Cartridge advances the state of digital content and systems for learning. It supports and enhances the dominant and proven paradigm for quality learning and educational experiences: Internet supported learning. Common Cartridge enhances learning experiences by enabling flexible combinations of learning resources in an assessment-rich and collaboration-rich environment. Common Cartridge also provides standards that are a base platform for interoperability, reusability, and customization of digital learning content, assessments, collaborative discussion forums, and a diverse set of learning applications. These standards support market efficiency and open up the market for greater choice in both content and platforms.

Common Cartridge specifies several things.

·         A format for exchange of content between systems so that there is a common way to interpret what the digital learning content is and how it is organized (1EdTech Common Cartridge). The content is described in a manifest and the components that make up the manifest may be in the exchanged package or external to the package (referenced by URL).

·         A standard for the metadata describing the content in the cartridge (1EdTech Learning Object Metadata) - Common Cartridge is extensible to allow other metadata schemas.  New with Common Cartridge v1.2 is support for optional curriculum standards metadata.  This metadata associates the cartridge, a resource, or question item with a specific curriculum standard identifier.  New with Common Cartridge v1.3 is support for any LOM field.

·         A standard for test items, tests, and assessments (1EdTech Question and Test Interoperability™). This standard allows learning systems to understand imported assessments natively - so they can be manipulated (such as deciding what items are to be used and where in the flow of a course) as needed in the learning system. Common Cartridge includes one (or more, since Common Cartridge 1.3) question banks (i.e., a QTI objectbank), offering instructors additional questions to those contained within the pre-configured assessments, which they can configure around the core material.

·         A standard for launching and exchanging data with external applications so that they can be part of a single learning experience orchestrated through the learning system (1EdTech Learning Tools Interoperability™). These can be literally any type of application in any location, such as social networking, wikis, external assessment systems, adaptive tutors, varieties of web-based content libraries, or other learning systems.

·         A controlled vocabulary to designate the intended use of web content in the cartridge.  Web content should be ingested unmodified, but some learning platforms treat content with different intended uses in different ways.  Common Cartridge v1.1 introduced the uses: “Lesson Plan” and “Syllabus”.  Common Cartridge v1.2 introduces the additional use “Assignment”.

·         A schema for populating online discussion forums for collaboration among students. This allows such forums to be pre-populated with potential exercises, discussion threads, and so forth.

·         A schema for populating web links. This allows learning platforms to be pre-populated with links to relevant external resources.

·         Authorization support has been optional for some time.  As of Common Cartridge v1.2, the support for authorization that appeared in Common Cartridge v1.0 and v1.1 was deprecated.  The former authorization approach is no longer recommended.  The current guidance is to use LTI links as the method for accessing remote and secure content.

For more information on Common Cartridge, consult the Frequently Asked Questions section of the 1EdTech website: [/cc/ccfaqs.html](/cc/ccfaqs.html).

## 1.1       References

[Move to top](/cc/ccv1p3/imscc_Overview-v1p3.html#table-of-contents)

\[LTI, 12\]                                *1EdTech Learning Tools Interoperability (LTI) v1.1*, *1EdTech*, August 2012.

\[DC, 03\]                                 *Dublin Core Metadata Element Set, Version 1.1* (ISO 15836:2003).

\[IEEE LOM, 05\]                  *IEEE LOM Schema Binding* (1484.12.3-2005).

\[CC,13b\]                               *1EdTech Common Cartridge Profile: Use Cases v1.3*, *1EdTech*, July 2013.

\[CC,13c\]                                *1EdTech Common Cartridge Profile: Conformance v1.3*, *1EdTech*, July 2013.

\[CC,13d\]                               *1EdTech Common Cartridge Profile: Appendices v1.3*, *1EdTech*, July 2013.

\[CC,13e\]                                *1EdTech Common Cartridge Profile: Implementation v1.3*, *1EdTech*, July 2013.

 

# 2                  What’s New in Common Cartridge 1.3

The Common Cartridge specification defines an open format for the distribution of rich, web-based content. It is designed to ensure the correct installation and operation of content across any Common Cartridge conformant platforms and tools. 

Version 1.0 was designed to offer existing implementations a low barrier to adoption of the Common Cartridge.

Version 1.1 reflected feedback from market adoption resulting in, most significantly, the inclusion of Basic Learning Tools Interoperability. 

Version 1.2 focused on the addition of optional curriculum standards metadata at the cartridge, resource, and question-item levels.

Modifications included in Version 1.3:

·         Cartridge manifest metadata must refer to version ‘1.3.0’.

·         New namespace locations for Content Packaging and LOM schemas.

·         Cartridge, resource, and assessment item metadata now include the complete LOM set.

·         LTI links can now include full LOM metadata and curriculum standards metadata.

·         Addition of new resource types: ‘IWB’ for interactive whiteboard files, ‘EPUB3’ for EPub 3 files, and ‘APIP’ for Accessible Portable Item Protocol™.

·         Support for an extensible list of resource types.

·         Resource descriptor file XML can now be provided inline in the imsmanifest.

·         More than one question bank is permitted.  In CC v1.2 and earlier, at most one question bank was allowed.

 

## 2.1       Updated LTI Link Description

[Move to top](/cc/ccv1p3/imscc_Overview-v1p3.html#table-of-contents)

Since CC v1.1, cartridges have been able to include LTI link resources, which were refered to as Basic Learning Tools Interoperability links.  CCv1.3, documentation drops the word “Basic” from descriptions in keeping with how the commuity refers to LTI today. 

New in CC v1.3 is the *metadata* element in the LTI link description.  This element can contain any LOM .  The *metadata* element also includes the same curriculum standards metadata as at the cartridge-, resource-, and item-level.  Inclusion of LOM and curriculum standards metadata in the LTI link description may appear unnecessarily redundant.  The reason for the inclusion is to allow use of the same XML description both in cartridges and elsewhere, where no containing resource element would be present.  For example, one application might want to send another just an LTI link description in a lightweight way, without the extra overhead of a cartridge.

\<cartridge_basiclti_link xmlns="http://www.imsglobal.org/xsd/imslticc_v1p3"\
          xmlns:blti="http://www.imsglobal.org/xsd/imsbasiclti_v1p0"\
          xmlns:lticm="http://www.imsglobal.org/xsd/imslticm_v1p0"\
          xmlns:lticp="http://www.imsglobal.org/xsd/imslticp_v1p0"\
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"\
          xsi:schemaLocation="http://www.imsglobal.org/xsd/imslticc_v1p3.xsd http://www.imsglobal.org/xsd/imslticp_v1p0 imslticp_v1p0.xsd http://www.imsglobal.org/xsd/imslticm_v1p0 imslticm_v1p0.xsd http://www.imsglobal.org/xsd/imsbasiclti_v1p0 imsbasiclti_v1p0p1.xsd"\>\
        \<blti:title\>BLTI Test\</blti:title\>\
        \<blti:description\>Test a BLTI Link\</blti:description\>\
        \<blti:custom\>\
          \<lticm:property name="keyname"\>value\</lticm:property\>\
        \</blti:custom\>\
        \<blti:extensions platform="my.lms.com"\>\
          \<lticm:property name="keyname"\>value\</lticm:property\>\
        \</blti:extensions\>\
        \<blti:launch_url\>http://www.imsglobal.org/developers/BLTI/tool.php \</blti:launch_url\>\
        \<blti:secure_launch_url\>http://www.imsglobal.org/developers/BLTI/tool.php \</blti:secure_launch_url\>\
        \<blti:icon\>url to an icon for this tool (optional)\</blti:icon\>\
        \<blti:secure_icon\>secure url to an icon for this tool (optional)\&gt;\</blti:secure_icon\>\
        \<blti:vendor\>\
          \<lticp:code\>ims.org\</lticp:code\>\
          \<lticp:name\>1EdTech Consortium\</lticp:name\>\
          \<lticp:description/\>\
          \<lticp:url\>http://www.imsglobal.org \</lticp:url\>\
          \<lticp:contact\>\
            \<lticp:email\>blti@imsglobal.org \</lticp:email\>\
          \</lticp:contact\>\
        \</blti:vendor\>\
        \<cartridge_bundle identifierref="BLTI001_Bundle"/\>\
        \<cartridge_icon identifierref="BLTI001_Icon"/\>\
        \<metadata\>\
          \<lomxmlns="http://ltsc.ieee.org/xsd/imsccv1p3/LOM/imscclti" \>\
            \<general\>\
              \<description\>\
                \<string\>...test to show LOM entry OK ...\</string\>\
              \</description\>\
            \</general\>\
          \</lom\>\
          \<curriculumStandardsMetadataSet xmlns="http://www.imsglobal.org/xsd/imsccv1p3/imscsmd_v1p0" \>\
            \<curriculumStandardsMetadata\>\
              \<setOfGUIDs\>\
                \<labelledGUID\>\
                  \<GUID\>123456\</GUID\>\
                \</labelledGUID\>\
              \</setOfGUIDs\>\
            \</curriculumStandardsMetadata\>\
          \</curriculumStandardsMetadataSet\>\
        \</metadata\>\
      \</cartridge_basiclti_link\>

## 2.2       Additional Resource Types

[Move to top](/cc/ccv1p3/imscc_Overview-v1p3.html#table-of-contents)

CC v1.3 adds resource types for the following:

- Accessible Portable Item Profile (APIP) files.  Note these likely can be checked by the 1EdTech Validator (validator.imsglobal.org).  A sample manifest resource entry for this type is:

 

    \<resource identifier="I_00003_R" type="imsapip_zipv1p0"\>\
      \<filehref="I_00003_R/apipv1p0_CoreTest_VC_IP_01.zip" /\>\
    \</resource\>

- \
  Interactive Whiteboard (IWB) files. Note that these likely can be checked by the 1EdTech Validator (validator.imsglobal.org).  A sample manifest resource entry for this type is:

 

    \<resource identifier="I_00006_R" type="imsiwb_iwbv1p0"\>\
      \<filehref="I_00006_R/validtest1.iwb"/\>\
    \</resource\>\
 

- EPub3 files.    A sample manifest resource entry for this type is:

 

    \<resource identifier="I_00007_R" type="idpfepub_epubv3p0"\>\
      \<filehref="I_00006_R/moby-dick-mo-20120206.epub" /\>\
    \</resource\>

 

## 2.3       Resource Type Extensions

[Move to top](/cc/ccv1p3/imscc_Overview-v1p3.html#table-of-contents)

The 1EdTech members recognize that there may be additional resource types that parties to an integration wish to exchange in a Common Cartridge.  Prior to CC v1.3, there was no mechanism to extend the list of resource types without updating the specification XSDs.  With CC v1.3, this constraint is lifted. 

The manifest file can contain resource of type *extension,* which will also specify a schema and version.  A list of these extensions (in a VDEX file) will be accessible programmatically to the 1EdTech CC Validator and other applications. Anyone wishing to create such a type will register it with 1EdTech (see the 1EdTech CC/LTI Alliance for details on the registration process) and the type will be added to the list of known extensions.  Once an extension is approved and its status is finalized, a named extension type will be added.  A sample manifest resource entry of this type is:

An example of the standards metadata is:

 

\<resource identifier="extensionresource1" type="assignment_xmlv1p0" href="Extension_R/assignment.xml"\>

\<metadata\>

\<schema\>assignment\</schema\>

\<schemaversion\>1.0\</schemaversion\>

\<lom:lom\>

\<lom:educational\>

\<lom:intendedEndUserRole\>

\<lom:source\>IMSGLC_CC_Rolesv1p2\</lom:source\>

\<lom:value\>Learner\</lom:value\>

\</lom:intendedEndUserRole\>

\</lom:educational\>

\<lom:educational\>

\<lom:intendedEndUserRole\>

\<lom:source\>IMSGLC_CC_Rolesv1p2\</lom:source\>

\<lom:value\>Instructor\</lom:value\>

\</lom:intendedEndUserRole\>

\</lom:educational\>

\</lom:lom\>

\</metadata\>

\<file href="Extension_R/assignment.xml"/\>

\<!-- Variant definition --\>

\<cpx:variant identifier="extensionresource1_variant" identifierref="extensionresource1_variant1"\>

\<cpx:metadata\>

\<!-- SOME FORM OF METADATA ADDED --\>

\</cpx:metadata\>

\</cpx:variant\>

\<!-- --\>

\</resource\>

\<!-- New variant resource \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* --\>

\<resource identifier="extensionresource1_variant1" type="webcontent"\>

\<file href="Extension_R/Variant1.html"/\>

\</resource\>

\<!-- \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* --\>

\</resources\>

 

## 2.4       XML Descriptor File Inline in the 1EdTech Manifest

[Move to top](/cc/ccv1p3/imscc_Overview-v1p3.html#table-of-contents)

Prior to CC v1.3, descriptions of assessments, question banks, discussion topics, LTI links, and web links needed to reside in XML files, which were referenced in the manifest.  In an effort to ease the transmission of a common cartridge, this constraint has been relaxed.  A manifest can now contain these descriptor files’ XML inline.  This means that the entire cartridge (should it consist of no dependent files) can be described in a single XML string and is thereby very easy to send and receive.

As an example, here is a resource entry that contains the XML for a discussion topic, which would otherwise have needed to reside in a stand-alone file.

 

\<resource identifier="Resource14" type="imsdt_xmlv1p3"\>\
      \<topicxmlns="http://www.imsglobal.org/xsd/imsccv1p3/imsdt_v1p3" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.imsglobal.org/xsd/imsccv1p3/imsdt_v1p3 http://www.imsglobal.org/profile/cc/ccv1p3/ccv1p3_imsdt_v1p3.xsd" \>\
        \<title\>Unit Reviews\</title\>\
        \<texttexttype="text/html"\>Welcome to Unit reviews ? a place to post constructive comments on this unit for the benefit of other learners and educators.\</text\>\
      \</topic\>\
    \</resource\>

 

Note that the content of the *resource* element is the exact same XML as would appear in the stand-alone file.  The same pattern is supported for the other descriptors.

## 2.5       Support for Multiple Question Banks

[Move to top](/cc/ccv1p3/imscc_Overview-v1p3.html#table-of-contents)

Prior to CC v1.3, at most one question bank was permitted per cartridge.  In CC v1.3 this limit is removed.

## 2.6       Namespace Changes

[Move to top](/cc/ccv1p3/imscc_Overview-v1p3.html#table-of-contents)

|  |  |  |
|----|----|----|
| **Namespace** | **Path** |   |
| http://www.imsglobal.org/xsd/imsccv1p3/imscp_v1p1 | http://www.imsglobal.org/profile/cc/ccv1p3/ccv1p3_imscp_v1p2_v1p0.xsd | XSD for Content Package. |
| http://ltsc.ieee.org/xsd/imsccv1p3/LOM/manifest | http://www.imsglobal.org/profile/cc/ccv1p3/LOM/ccv1p3_lommanifest_v1p0.xsd | XSD for the CC Manifest Metadata. |
| http://ltsc.ieee.org/xsd/imsccv1p3/LOM/resource | http://www.imsglobal.org/profile/cc/ccv1p3/LOM/ccv1p3_lomresource_v1p0.xsd | XSD for the CC Resource Metadata. |
| http://ltsc.ieee.org/xsd/imsccv1p3/LOM/imscclti | http://www.imsglobal.org/profile/cc/ccv1p3/LOM/ccv1p3_lomccltilink_v1p0.xsd | XSD for the CC LTI Link Metadata. |
| http://www.imsglobal.org/xsd/ims_qtiasiv1p2 | http://www.imsglobal.org/profile/cc/ccv1p3/ccv1p3_qtiasiv1p2p1_v1p0.xsd | XSD for QTI resources in the CC. |
| http://www.imsglobal.org/xsd/imsccv1p3/imswl_v1p3 | http://www.imsglobal.org/profile/cc/ccv1p3/ccv1p3_imswl_v1p3.xsd | XSD for Web Link resources in the CC. |
| http://www.imsglobal.org/xsd/imsccv1p3/imsdt_v1p3 | http://www.imsglobal.org/profile/cc/ccv1p3/ccv1p3_imsdt_v1p3.xsd | XSD for Discussion Topic resources in the CC. |
| http://www.imsglobal.org/xsd/imsccv1p3/imscsmd_v1p0 | http://www.imsglobal.org/profile/cc/ccv1p2/ccv1p3_imscsmd_v1p0.xsd | XSD for Curriculum Standards Metadata in the CC. |
| http://www.imsglobal.org/xsd/imsccv1p3/imsccauth_v1p3 | http://www.imsglobal.org/profile/cc/ccv1p3/ccv1p3_imsccauth_v1p3.xsd | XSD for authorization data in the CC. |
| http://www.imsglobal.org/xsd/imslticc_v1p3 | http://www.imsglobal.org/xsd/lti/ltiv1p3/imslticc_v1p3.xsd | XSD for the Basic LTI resource link descriptor held in the CC. |
| http://www.imsglobal.org/xsd/imsbasiclti_v1p0 | http://www.imsglobal.org/xsd/lti/ltiv1p0/imsbasiclti_v1p0p1.xsd | XSD for the core Basic LTI object. |
| http://www.imsglobal.org/xsd/imslticm_v1p0 | http://www.imsglobal.org/xsd/lti/ltiv1p0/imslticm_v1p0.xsd | XSD for common messaging objects in Basic LTI. |
| http://www.imsglobal.org/xsd/imslticp_v1p0 | http://www.imsglobal.org/xsd/lti/ltiv1p0/imslticp_v1p0.xsd | XSD for common objects in Basic LTI. |
| CC Extension Resource Files |  |  |
| http://www.imsglobal.org/xsd/imscc_extensions/assignment | http://www.imsglobal.org/profile/cc/cc_extensions/cc_extresource_assignmentv1p0_v1p0.xsd | XSD for the assignment extension resource. |
| VDEX Files |  |  |
| http://www.imsglobal.org/xsd/imsvdex_v1p0 | http://www.imsglobal.org/xsd/imsvdex_v1p0.xsd | XSD for VDEX files. |
| http://ltsc.ieee.org/xsd/LOM | http://www.imsglobal.org/xsd/imsmd_loose_v1p3p2.xsd | XSD for the LOM entries in VDEX instances. |

 

Yellow shaded rows denote where changes have been made from CCv1.2 release.

# About This Document

 

**Title:**                                                      1EdTech Common Cartridge Profile: Overview

**Editor:**                                                  Jeff Kahn (1EdTech)

**Version:**                                                1.3

**Version Date**:                                      15 July 2013

**Status:**                                                   **Final Specification**

**Summary:**                                            This document contains the profile information for Common Cartridge, an open format for the distribution of rich, web-based content.

**Purpose:**                                               This document has been approved by the 1EdTech Common Cartridge Accredited Profile Management Group and is made available for pubic adoption.

**Document Location:**                          [/cc/](/cc/)

 

## List of Contributors

[Move to top](/cc/ccv1p3/imscc_Overview-v1p3.html#table-of-contents)

The following individuals contributed to the development of this document:

|                   |                        |
|-------------------|------------------------|
| **Name**          | **Organization**       |
| Thor Anderson     | Utah Valley University |
| David Gappa       | Safari Montage         |
| Jeff Kahn         | 1EdTech Consortium     |
| Lisa Mattson      | 1EdTech Consortium     |
| Bracken Mosbacker | Instructure            |
| Bill Richardson   | Blackboard Inc.        |
| Colin Smythe      | 1EdTech Consortium     |
| Claude Vervoort   | Cengage                |
| Jennifer Whiting  | Florida Virtual School |
|                   |                        |

 

 

# Revision History

 

|  |  |  |
|----|----|----|
| **Version No.** | **Release Date** | **Comments** |
| Final v1.0 | 29 January 2009 | The first formal release of the CC specification. |
| Public Draft v1.1 | 9 November 2010 | The Public Draft of the CC v1.1 specification. |
| Revised Draft v1.1 | 6 December 2010 | Revised Public Draft of the CC v1.1 specification. |
| Revised Draft v1.1 | 24 December 2010 | Overview section added. |
| Final v1.1 | 10 January 2011 | The Final CC v1.1 specification. |
| Final v1.2 | 1 October 2011 | The Final CC v1.2 specification. |
| Final v1.3 | 15 July 2013 | The Final CC v1.3 specification. |
|   |   |   |

 

 

*1EdTech Consortium, Inc. ("1EdTech") is publishing the information contained in this* 1EdTech Common Cartridge Profile: Overview *("Specification") for purposes of scientific, experimental, and scholarly collaboration only.*\
*1EdTech makes no warranty or representation regarding the accuracy or completeness of the Specification.*\
*This material is provided on an "As Is" and "As Available" basis.*\
*The Specification is at all times subject to change and revision without notice.*\
*It is your sole responsibility to evaluate the usefulness, accuracy, and completeness of the Specification as it relates to you.*\
*1EdTech would appreciate receiving your comments and suggestions.*\
*Please contact 1EdTech through our website at* [*/*](/)\
*Please refer to this as Document Name:* 1EdTech Common Cartridge Profile: Overview  \
*Date:* 15 July 2013

 
