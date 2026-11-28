---
title: "CASE Service 1.1 Information Model"
source_url: https://www.imsglobal.org/sites/default/files/spec/case/v1p1/information_model/caseservicev1p1_infomodelv1p0.html
fetched: 2026-11-28
fetched_with: curl
publisher: 1EdTech Consortium
license_terms: "Copyright © 2025 1EdTech Consortium.; Use subject to 1EdTech specification license at https://www.imsglobal.org/speclicense.html; IPR policy: imsipr_policyFinal.pdf"
---

1EdTech Final Release

[![1EdTech Logo](files/general/1edtech_logo_color_with_tagline.svg)](https://www.1edtech.org)

# 1EdTech Competencies and Academic Standards Exchange (CASE) Service Version 1.1

1EdTech Final Release\
Version 1.0
======================

|                 |                                           |
|-----------------|-------------------------------------------|
| Date Issued:    | 24th January, 2025                        |
| Latest version: | <http://www.imsglobal.org/activity/case/> |

IPR and Distribution Notices

Recipients of this document are requested to submit, with their comments, notification of any relevant patent claims or other intellectual property rights of which they may be aware that might be infringed by any implementation of the specification set forth in this document, and to provide supporting documentation.

1EdTech takes no position regarding the validity or scope of any intellectual property or other rights that might be claimed to pertain to the implementation or use of the technology described in this document or the extent to which any license under such rights might or might not be available; neither does it represent that it has made any effort to identify any such rights. Information on 1EdTech's procedures with respect to rights in 1EdTech specifications can be found at the 1EdTech Intellectual Property Rights web page: [https://www.1edtech.org/ipr/1edtechipr_policyFinal.pdf](https://www.imsglobal.org/ipr/imsipr_policyFinal.pdf).

| Org Name | Date Election Made | Necessary Claims | Type |
|----|----|----|----|
| Common Good Learning Tools | 15th January 2025 | No | RF RAND (Required & Optional Elements) |
| Infinite Campus | 23rd January 2025 | No | RF RAND (Required & Optional Elements) |
| UNICON INC. | 14th January 2025 | No | RF RAND (Required & Optional Elements) |

Copyright © 2025 1EdTech Consortium. All Rights Reserved.

Use of this specification to develop products or services is governed by the license with 1EdTech found on the 1EdTech website: [https://www.1edtech.org/speclicense.html](https://www.imsglobal.org/speclicense.html).

Permission is granted to all parties to use excerpts from this document as needed in producing requests for proposals.

The limited permissions granted above are perpetual and will not be revoked by 1EdTech or its successors or assigns.

THIS SPECIFICATION IS BEING OFFERED WITHOUT ANY WARRANTY WHATSOEVER, AND IN PARTICULAR, ANY WARRANTY OF NONINFRINGEMENT IS EXPRESSLY DISCLAIMED. ANY USE OF THIS SPECIFICATION SHALL BE MADE ENTIRELY AT THE IMPLEMENTER'S OWN RISK, AND NEITHER THE CONSORTIUM, NOR ANY OF ITS MEMBERS OR SUBMITTERS, SHALL HAVE ANY LIABILITY WHATSOEVER TO ANY IMPLEMENTER OR THIRD PARTY FOR ANY DAMAGES OF ANY NATURE WHATSOEVER, DIRECTLY OR INDIRECTLY, ARISING FROM THE USE OF THIS SPECIFICATION.

Public contributions, comments and questions can be posted here: [www.1edtech.org/forums/1edtech-public-forums-and-resources](%20https://www.imsglobal.org/forums/ims-glc-public-forums-and-resources).

© 2025 1EdTechConsortium, Inc.\
All Rights Reserved.

Trademark information: [http://www.1edtech.org/copyright.html](http://www.imsglobal.org/copyright.html)

Document Name: 1EdTech Competencies and Academic Standards Exchange (CASE) Service 1.1

Revision: 24th January, 2025

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# Abstract

The Competencies and Academic Standards Exchange® (CASE®) Service standard facilitates the exchange of information about learning outcomes, competencies, and skills. By implementing CASE, it is possible to electronically exchange outcomes, skills, and competency definitions so applications, tools, and platforms can access the data so educators can act upon this data The key aim is to replace the current ways of documenting a learning standard and competency, typically a PDF or HTML document, by one which is machine readable both syntactically and semantically. Further, by using this new standard it will be possible to electronically exchange these definitions so that applications, systems and tools can readily access this data.

This document contains the specification of a new version of the CASE standard i.e. CASE 1.1. There has been no change to the set of service operations. The changes in CASE 1.1 are all related to the data model with the addition of several new properties and support for extensibility. The data exchange is described in an implementation-independent format i.e. using the 1EdTech model driven specification profile of the Unified Modeling Language (UML). The service description includes the definition of the data formats that are exchanged using a set of service operations.

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# Table of Contents

[Abstract](#Abstract)

1\. [Introduction](#Main1)

1.1 [Scope and Context](#Main1p1)

1.2 [Conventions](#Main1p2)

1.3 [Differences Between Version 1.0 and Version 1.1](#Main1p3)

1.4 [Structure of this Document](#Main1p4)

1.5 [Nomenclature](#Main1p5)

2\. [The Use-cases](#Main2)

2.1 [Use-case 1 (Obtaining the Definition of the Academic Standards/Competencies/Rubrics for a Module, Course or Programme)](#Main2p1)

2.2 [Use-case 2 (Obtaining an Academic Standard or Competency Definition)](#Main2p2)

2.3 [Use-case 3 (Obtaining a Rubric Definition)](#Main2p3)

2.4 [Use-case 4 (Obtaining the Associations between Academic Standards/Competency/Rubric Definitions)](#Main2p4)

2.5 [Use-case 5 (Obtaining All of the Detailed Definitions of the Academic Standards/Competencies/Rubrics for a Module, Course or Programme)](#Main2p5)

3\. [The Conceptual Model](#Main3)

3.1 [The Information to be Exchanged](#Main3p1)

3.2 [Logical Data Model](#Main3p2)

3.3 [Package Structure](#Main3p3)

3.4 [Interoperability Model](#Main3p4)

4\. [Service Architecture and Specification Model](#Main4)

4.1 [An Abstract Representation](#Main4p1)

4.2 [Service Architecture and Specification Model](#Main4p2)

4.3 [Service Objects](#Main4p3)

4.4 [A Synchronous Service](#Main4p4)

5\. [The Behavior Model](#Main5)

5.1 [Service Definition](#Behavior_1)

5.2 ["AssociationsManager" Interface Description](#Behavior_AssociationsManager)

5.2.1 ["getCFItemAssociations" Operation](#getCFItemAssociationsOperation)

5.2.2 ["getCFAssociation" Operation](#getCFAssociationOperation)

5.3 ["DefinitionsManager" Interface Description](#Behavior_DefinitionsManager)

5.3.1 ["getCFConcept" Operation](#getCFConceptOperation)

5.3.2 ["getCFSubject" Operation](#getCFSubjectOperation)

5.3.3 ["getCFLicense" Operation](#getCFLicenseOperation)

5.3.4 ["getCFItemType" Operation](#getCFItemTypeOperation)

5.3.5 ["getCFAssociationGrouping" Operation](#getCFAssociationGroupingOperation)

5.4 ["DocumentsManager" Interface Description](#Behavior_DocumentsManager)

5.4.1 ["getAllCFDocuments" Operation](#getAllCFDocumentsOperation)

5.4.2 ["getCFDocument" Operation](#getCFDocumentOperation)

5.5 ["ItemsManager" Interface Description](#Behavior_ItemsManager)

5.5.1 ["getCFItem" Operation](#getCFItemOperation)

5.6 ["PackagesManager" Interface Description](#Behavior_PackagesManager)

5.6.1 ["getCFPackage" Operation](#getCFPackageOperation)

5.7 ["RubricsManager" Interface Description](#Behavior_RubricsManager)

5.7.1 ["getCFRubric" Operation](#getCFRubricOperation)

6\. [The Interface Model](#Main6)

6.1 ["CFAssociation" Class Description](#Interface_CFAssociation)

6.1.1 ["CFDocumentURI" Attribute Description](#InterfaceAttribute_CFAssociation_CFDocumentURI)

6.2 ["CFAssociationGrouping" Class Description](#Interface_CFAssociationGrouping)

6.2.1 ["identifier" Attribute Description](#InterfaceAttribute_CFAssociationGrouping_identifier)

6.2.2 ["uri" Attribute Description](#InterfaceAttribute_CFAssociationGrouping_uri)

6.2.3 ["title" Attribute Description](#InterfaceAttribute_CFAssociationGrouping_title)

6.2.4 ["description" Attribute Description](#InterfaceAttribute_CFAssociationGrouping_description)

6.2.5 ["lastChangeDateTime" Attribute Description](#InterfaceAttribute_CFAssociationGrouping_lastChangeDateTime)

6.2.6 ["extensions" Attribute Description](#InterfaceAttribute_CFAssociationGrouping_extensions)

6.3 ["CFAssociationSet" Class Description](#Interface_CFAssociationSet)

6.3.1 ["CFItem" Attribute Description](#InterfaceAttribute_CFAssociationSet_CFItem)

6.3.2 ["CFAssociations" Attribute Description](#InterfaceAttribute_CFAssociationSet_CFAssociations)

6.4 ["CFConceptSet" Class Description](#Interface_CFConceptSet)

6.4.1 ["CFConcepts" Attribute Description](#InterfaceAttribute_CFConceptSet_CFConcepts)

6.5 ["CFDocument" Class Description](#Interface_CFDocument)

6.5.1 ["CFPackageURI" Attribute Description](#InterfaceAttribute_CFDocument_CFPackageURI)

6.6 ["CFDocumentSet" Class Description](#Interface_CFDocumentSet)

6.6.1 ["CFDocuments" Attribute Description](#InterfaceAttribute_CFDocumentSet_CFDocuments)

6.7 ["CFItem" Class Description](#Interface_CFItem)

6.7.1 ["CFDocumentURI" Attribute Description](#InterfaceAttribute_CFItem_CFDocumentURI)

6.8 ["CFItemTypeSet" Class Description](#Interface_CFItemTypeSet)

6.8.1 ["CFItemTypes" Attribute Description](#InterfaceAttribute_CFItemTypeSet_CFItemTypes)

6.9 ["CFLicense" Class Description](#Interface_CFLicense)

6.9.1 ["identifier" Attribute Description](#InterfaceAttribute_CFLicense_identifier)

6.9.2 ["uri" Attribute Description](#InterfaceAttribute_CFLicense_uri)

6.9.3 ["title" Attribute Description](#InterfaceAttribute_CFLicense_title)

6.9.4 ["description" Attribute Description](#InterfaceAttribute_CFLicense_description)

6.9.5 ["licenseText" Attribute Description](#InterfaceAttribute_CFLicense_licenseText)

6.9.6 ["lastChangeDateTime" Attribute Description](#InterfaceAttribute_CFLicense_lastChangeDateTime)

6.9.7 ["extensions" Attribute Description](#InterfaceAttribute_CFLicense_extensions)

6.10 ["CFPackage" Class Description](#Interface_CFPackage)

6.10.1 ["CFDocument" Attribute Description](#InterfaceAttribute_CFPackage_CFDocument)

6.10.2 ["CFItems" Attribute Description](#InterfaceAttribute_CFPackage_CFItems)

6.10.3 ["CFAssociations" Attribute Description](#InterfaceAttribute_CFPackage_CFAssociations)

6.10.4 ["CFDefinitions" Attribute Description](#InterfaceAttribute_CFPackage_CFDefinitions)

6.10.5 ["CFRubrics" Attribute Description](#InterfaceAttribute_CFPackage_CFRubrics)

6.10.6 ["extensions" Attribute Description](#InterfaceAttribute_CFPackage_extensions)

6.11 ["CFRubric" Class Description](#Interface_CFRubric)

6.11.1 ["identifier" Attribute Description](#InterfaceAttribute_CFRubric_identifier)

6.11.2 ["uri" Attribute Description](#InterfaceAttribute_CFRubric_uri)

6.11.3 ["title" Attribute Description](#InterfaceAttribute_CFRubric_title)

6.11.4 ["description" Attribute Description](#InterfaceAttribute_CFRubric_description)

6.11.5 ["lastChangeDateTime" Attribute Description](#InterfaceAttribute_CFRubric_lastChangeDateTime)

6.11.6 ["CFRubricCriteria" Attribute Description](#InterfaceAttribute_CFRubric_CFRubricCriteria)

6.11.7 ["extensions" Attribute Description](#InterfaceAttribute_CFRubric_extensions)

6.12 ["CFSubjectSet" Class Description](#Interface_CFSubjectSet)

6.12.1 ["CFSubjects" Attribute Description](#InterfaceAttribute_CFSubjectSet_CFSubjects)

6.13 ["UUID" Class Description](#Interface_UUID)

6.13.1 ["pattern" Attribute Description](#InterfaceAttribute_UUID_pattern)

6.14 ["imsx_StatusInfo" Class Description](#Interface_imsx_StatusInfo)

6.14.1 ["imsx_codeMajor" Attribute Description](#InterfaceAttribute_imsx_StatusInfo_imsx_codeMajor)

6.14.2 ["imsx_severity" Attribute Description](#InterfaceAttribute_imsx_StatusInfo_imsx_severity)

6.14.3 ["imsx_description" Attribute Description](#InterfaceAttribute_imsx_StatusInfo_imsx_description)

6.14.4 ["imsx_codeMinor" Attribute Description](#InterfaceAttribute_imsx_StatusInfo_imsx_codeMinor)

7\. [Data Model](#Main7)

7.1 [Data Class Descriptions](#Data)

7.1.1 ["CFAssociation" Class Description](#Data_CFAssociation)

7.1.1.1 ["CFDocumentURI" Attribute Description](#DataAttribute_CFAssociation_CFDocumentURI)

7.1.2 ["CFAssociationExtension" Class Description](#Data_CFAssociationExtension)

7.1.2.1 ["extensions" Attribute Description](#DataAttribute_CFAssociationExtension_extensions)

7.1.3 ["CFAssociationGrouping" Class Description](#Data_CFAssociationGrouping)

7.1.3.1 ["identifier" Attribute Description](#DataAttribute_CFAssociationGrouping_identifier)

7.1.3.2 ["uri" Attribute Description](#DataAttribute_CFAssociationGrouping_uri)

7.1.3.3 ["title" Attribute Description](#DataAttribute_CFAssociationGrouping_title)

7.1.3.4 ["description" Attribute Description](#DataAttribute_CFAssociationGrouping_description)

7.1.3.5 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFAssociationGrouping_lastChangeDateTime)

7.1.3.6 ["extensions" Attribute Description](#DataAttribute_CFAssociationGrouping_extensions)

7.1.4 ["CFAssociationGroupingExtension" Class Description](#Data_CFAssociationGroupingExtension)

7.1.4.1 ["extensions" Attribute Description](#DataAttribute_CFAssociationGroupingExtension_extensions)

7.1.5 ["CFAssociationSet" Class Description](#Data_CFAssociationSet)

7.1.5.1 ["CFItem" Attribute Description](#DataAttribute_CFAssociationSet_CFItem)

7.1.5.2 ["CFAssociations" Attribute Description](#DataAttribute_CFAssociationSet_CFAssociations)

7.1.6 ["CFConcept" Class Description](#Data_CFConcept)

7.1.6.1 ["identifier" Attribute Description](#DataAttribute_CFConcept_identifier)

7.1.6.2 ["uri" Attribute Description](#DataAttribute_CFConcept_uri)

7.1.6.3 ["title" Attribute Description](#DataAttribute_CFConcept_title)

7.1.6.4 ["keywords" Attribute Description](#DataAttribute_CFConcept_keywords)

7.1.6.5 ["hierarchyCode" Attribute Description](#DataAttribute_CFConcept_hierarchyCode)

7.1.6.6 ["description" Attribute Description](#DataAttribute_CFConcept_description)

7.1.6.7 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFConcept_lastChangeDateTime)

7.1.6.8 ["extensions" Attribute Description](#DataAttribute_CFConcept_extensions)

7.1.7 ["CFConceptExtension" Class Description](#Data_CFConceptExtension)

7.1.7.1 ["extensions" Attribute Description](#DataAttribute_CFConceptExtension_extensions)

7.1.8 ["CFConceptSet" Class Description](#Data_CFConceptSet)

7.1.8.1 ["CFConcepts" Attribute Description](#DataAttribute_CFConceptSet_CFConcepts)

7.1.9 ["CFDefinition" Class Description](#Data_CFDefinition)

7.1.9.1 ["CFConcepts" Attribute Description](#DataAttribute_CFDefinition_CFConcepts)

7.1.9.2 ["CFSubjects" Attribute Description](#DataAttribute_CFDefinition_CFSubjects)

7.1.9.3 ["CFLicenses" Attribute Description](#DataAttribute_CFDefinition_CFLicenses)

7.1.9.4 ["CFItemTypes" Attribute Description](#DataAttribute_CFDefinition_CFItemTypes)

7.1.9.5 ["CFAssociationGroupings" Attribute Description](#DataAttribute_CFDefinition_CFAssociationGroupings)

7.1.9.6 ["extensions" Attribute Description](#DataAttribute_CFDefinition_extensions)

7.1.10 ["CFDefinitionExtension" Class Description](#Data_CFDefinitionExtension)

7.1.10.1 ["extensions" Attribute Description](#DataAttribute_CFDefinitionExtension_extensions)

7.1.11 ["CFDocument" Class Description](#Data_CFDocument)

7.1.11.1 ["CFPackageURI" Attribute Description](#DataAttribute_CFDocument_CFPackageURI)

7.1.12 ["CFDocumentExtension" Class Description](#Data_CFDocumentExtension)

7.1.12.1 ["extensions" Attribute Description](#DataAttribute_CFDocumentExtension_extensions)

7.1.13 ["CFDocumentSet" Class Description](#Data_CFDocumentSet)

7.1.13.1 ["CFDocuments" Attribute Description](#DataAttribute_CFDocumentSet_CFDocuments)

7.1.14 ["CFItem" Class Description](#Data_CFItem)

7.1.14.1 ["CFDocumentURI" Attribute Description](#DataAttribute_CFItem_CFDocumentURI)

7.1.15 ["CFItemExtension" Class Description](#Data_CFItemExtension)

7.1.15.1 ["extensions" Attribute Description](#DataAttribute_CFItemExtension_extensions)

7.1.16 ["CFItemType" Class Description](#Data_CFItemType)

7.1.16.1 ["identifier" Attribute Description](#DataAttribute_CFItemType_identifier)

7.1.16.2 ["uri" Attribute Description](#DataAttribute_CFItemType_uri)

7.1.16.3 ["title" Attribute Description](#DataAttribute_CFItemType_title)

7.1.16.4 ["description" Attribute Description](#DataAttribute_CFItemType_description)

7.1.16.5 ["hierarchyCode" Attribute Description](#DataAttribute_CFItemType_hierarchyCode)

7.1.16.6 ["typeCode" Attribute Description](#DataAttribute_CFItemType_typeCode)

7.1.16.7 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFItemType_lastChangeDateTime)

7.1.16.8 ["extensions" Attribute Description](#DataAttribute_CFItemType_extensions)

7.1.17 ["CFItemTypeExtension" Class Description](#Data_CFItemTypeExtension)

7.1.17.1 ["extensions" Attribute Description](#DataAttribute_CFItemTypeExtension_extensions)

7.1.18 ["CFItemTypeSet" Class Description](#Data_CFItemTypeSet)

7.1.18.1 ["CFItemTypes" Attribute Description](#DataAttribute_CFItemTypeSet_CFItemTypes)

7.1.19 ["CFLicense" Class Description](#Data_CFLicense)

7.1.19.1 ["identifier" Attribute Description](#DataAttribute_CFLicense_identifier)

7.1.19.2 ["uri" Attribute Description](#DataAttribute_CFLicense_uri)

7.1.19.3 ["title" Attribute Description](#DataAttribute_CFLicense_title)

7.1.19.4 ["description" Attribute Description](#DataAttribute_CFLicense_description)

7.1.19.5 ["licenseText" Attribute Description](#DataAttribute_CFLicense_licenseText)

7.1.19.6 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFLicense_lastChangeDateTime)

7.1.19.7 ["extensions" Attribute Description](#DataAttribute_CFLicense_extensions)

7.1.20 ["CFLicenseExtension" Class Description](#Data_CFLicenseExtension)

7.1.20.1 ["extensions" Attribute Description](#DataAttribute_CFLicenseExtension_extensions)

7.1.21 ["CFPackage" Class Description](#Data_CFPackage)

7.1.21.1 ["CFDocument" Attribute Description](#DataAttribute_CFPackage_CFDocument)

7.1.21.2 ["CFItems" Attribute Description](#DataAttribute_CFPackage_CFItems)

7.1.21.3 ["CFAssociations" Attribute Description](#DataAttribute_CFPackage_CFAssociations)

7.1.21.4 ["CFDefinitions" Attribute Description](#DataAttribute_CFPackage_CFDefinitions)

7.1.21.5 ["CFRubrics" Attribute Description](#DataAttribute_CFPackage_CFRubrics)

7.1.21.6 ["extensions" Attribute Description](#DataAttribute_CFPackage_extensions)

7.1.22 ["CFPackageExtension" Class Description](#Data_CFPackageExtension)

7.1.22.1 ["extensions" Attribute Description](#DataAttribute_CFPackageExtension_extensions)

7.1.23 ["CFPckgAssociation" Class Description](#Data_CFPckgAssociation)

7.1.23.1 ["identifier" Attribute Description](#DataAttribute_CFPckgAssociation_identifier)

7.1.23.2 ["associationType" Attribute Description](#DataAttribute_CFPckgAssociation_associationType)

7.1.23.3 ["sequenceNumber" Attribute Description](#DataAttribute_CFPckgAssociation_sequenceNumber)

7.1.23.4 ["uri" Attribute Description](#DataAttribute_CFPckgAssociation_uri)

7.1.23.5 ["originNodeURI" Attribute Description](#DataAttribute_CFPckgAssociation_originNodeURI)

7.1.23.6 ["destinationNodeURI" Attribute Description](#DataAttribute_CFPckgAssociation_destinationNodeURI)

7.1.23.7 ["CFAssociationGroupingURI" Attribute Description](#DataAttribute_CFPckgAssociation_CFAssociationGroupingURI)

7.1.23.8 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFPckgAssociation_lastChangeDateTime)

7.1.23.9 ["notes" Attribute Description](#DataAttribute_CFPckgAssociation_notes)

7.1.23.10 ["extensions" Attribute Description](#DataAttribute_CFPckgAssociation_extensions)

7.1.24 ["CFPckgDocument" Class Description](#Data_CFPckgDocument)

7.1.24.1 ["identifier" Attribute Description](#DataAttribute_CFPckgDocument_identifier)

7.1.24.2 ["uri" Attribute Description](#DataAttribute_CFPckgDocument_uri)

7.1.24.3 ["frameworkType" Attribute Description](#DataAttribute_CFPckgDocument_frameworkType)

7.1.24.4 ["caseVersion" Attribute Description](#DataAttribute_CFPckgDocument_caseVersion)

7.1.24.5 ["creator" Attribute Description](#DataAttribute_CFPckgDocument_creator)

7.1.24.6 ["title" Attribute Description](#DataAttribute_CFPckgDocument_title)

7.1.24.7 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFPckgDocument_lastChangeDateTime)

7.1.24.8 ["officialSourceURL" Attribute Description](#DataAttribute_CFPckgDocument_officialSourceURL)

7.1.24.9 ["publisher" Attribute Description](#DataAttribute_CFPckgDocument_publisher)

7.1.24.10 ["description" Attribute Description](#DataAttribute_CFPckgDocument_description)

7.1.24.11 ["subject" Attribute Description](#DataAttribute_CFPckgDocument_subject)

7.1.24.12 ["subjectURI" Attribute Description](#DataAttribute_CFPckgDocument_subjectURI)

7.1.24.13 ["language" Attribute Description](#DataAttribute_CFPckgDocument_language)

7.1.24.14 ["version" Attribute Description](#DataAttribute_CFPckgDocument_version)

7.1.24.15 ["adoptionStatus" Attribute Description](#DataAttribute_CFPckgDocument_adoptionStatus)

7.1.24.16 ["statusStartDate" Attribute Description](#DataAttribute_CFPckgDocument_statusStartDate)

7.1.24.17 ["statusEndDate" Attribute Description](#DataAttribute_CFPckgDocument_statusEndDate)

7.1.24.18 ["licenseURI" Attribute Description](#DataAttribute_CFPckgDocument_licenseURI)

7.1.24.19 ["notes" Attribute Description](#DataAttribute_CFPckgDocument_notes)

7.1.24.20 ["extensions" Attribute Description](#DataAttribute_CFPckgDocument_extensions)

7.1.25 ["CFPckgItem" Class Description](#Data_CFPckgItem)

7.1.25.1 ["identifier" Attribute Description](#DataAttribute_CFPckgItem_identifier)

7.1.25.2 ["fullStatement" Attribute Description](#DataAttribute_CFPckgItem_fullStatement)

7.1.25.3 ["alternativeLabel" Attribute Description](#DataAttribute_CFPckgItem_alternativeLabel)

7.1.25.4 ["CFItemType" Attribute Description](#DataAttribute_CFPckgItem_CFItemType)

7.1.25.5 ["uri" Attribute Description](#DataAttribute_CFPckgItem_uri)

7.1.25.6 ["humanCodingScheme" Attribute Description](#DataAttribute_CFPckgItem_humanCodingScheme)

7.1.25.7 ["listEnumeration" Attribute Description](#DataAttribute_CFPckgItem_listEnumeration)

7.1.25.8 ["abbreviatedStatement" Attribute Description](#DataAttribute_CFPckgItem_abbreviatedStatement)

7.1.25.9 ["conceptKeywords" Attribute Description](#DataAttribute_CFPckgItem_conceptKeywords)

7.1.25.10 ["conceptKeywordsURI" Attribute Description](#DataAttribute_CFPckgItem_conceptKeywordsURI)

7.1.25.11 ["notes" Attribute Description](#DataAttribute_CFPckgItem_notes)

7.1.25.12 ["subject" Attribute Description](#DataAttribute_CFPckgItem_subject)

7.1.25.13 ["subjectURI" Attribute Description](#DataAttribute_CFPckgItem_subjectURI)

7.1.25.14 ["language" Attribute Description](#DataAttribute_CFPckgItem_language)

7.1.25.15 ["educationLevel" Attribute Description](#DataAttribute_CFPckgItem_educationLevel)

7.1.25.16 ["CFItemTypeURI" Attribute Description](#DataAttribute_CFPckgItem_CFItemTypeURI)

7.1.25.17 ["licenseURI" Attribute Description](#DataAttribute_CFPckgItem_licenseURI)

7.1.25.18 ["statusStartDate" Attribute Description](#DataAttribute_CFPckgItem_statusStartDate)

7.1.25.19 ["statusEndDate" Attribute Description](#DataAttribute_CFPckgItem_statusEndDate)

7.1.25.20 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFPckgItem_lastChangeDateTime)

7.1.25.21 ["extensions" Attribute Description](#DataAttribute_CFPckgItem_extensions)

7.1.26 ["CFRubric" Class Description](#Data_CFRubric)

7.1.26.1 ["identifier" Attribute Description](#DataAttribute_CFRubric_identifier)

7.1.26.2 ["uri" Attribute Description](#DataAttribute_CFRubric_uri)

7.1.26.3 ["title" Attribute Description](#DataAttribute_CFRubric_title)

7.1.26.4 ["description" Attribute Description](#DataAttribute_CFRubric_description)

7.1.26.5 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFRubric_lastChangeDateTime)

7.1.26.6 ["CFRubricCriteria" Attribute Description](#DataAttribute_CFRubric_CFRubricCriteria)

7.1.26.7 ["extensions" Attribute Description](#DataAttribute_CFRubric_extensions)

7.1.27 ["CFRubricCriterion" Class Description](#Data_CFRubricCriterion)

7.1.27.1 ["identifier" Attribute Description](#DataAttribute_CFRubricCriterion_identifier)

7.1.27.2 ["uri" Attribute Description](#DataAttribute_CFRubricCriterion_uri)

7.1.27.3 ["category" Attribute Description](#DataAttribute_CFRubricCriterion_category)

7.1.27.4 ["description" Attribute Description](#DataAttribute_CFRubricCriterion_description)

7.1.27.5 ["CFItemURI" Attribute Description](#DataAttribute_CFRubricCriterion_CFItemURI)

7.1.27.6 ["weight" Attribute Description](#DataAttribute_CFRubricCriterion_weight)

7.1.27.7 ["position" Attribute Description](#DataAttribute_CFRubricCriterion_position)

7.1.27.8 ["rubricId" Attribute Description](#DataAttribute_CFRubricCriterion_rubricId)

7.1.27.9 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFRubricCriterion_lastChangeDateTime)

7.1.27.10 ["CFRubricCriterionLevels" Attribute Description](#DataAttribute_CFRubricCriterion_CFRubricCriterionLevels)

7.1.27.11 ["extensions" Attribute Description](#DataAttribute_CFRubricCriterion_extensions)

7.1.28 ["CFRubricCriterionExtension" Class Description](#Data_CFRubricCriterionExtension)

7.1.28.1 ["extensions" Attribute Description](#DataAttribute_CFRubricCriterionExtension_extensions)

7.1.29 ["CFRubricCriterionLevel" Class Description](#Data_CFRubricCriterionLevel)

7.1.29.1 ["identifier" Attribute Description](#DataAttribute_CFRubricCriterionLevel_identifier)

7.1.29.2 ["uri" Attribute Description](#DataAttribute_CFRubricCriterionLevel_uri)

7.1.29.3 ["description" Attribute Description](#DataAttribute_CFRubricCriterionLevel_description)

7.1.29.4 ["quality" Attribute Description](#DataAttribute_CFRubricCriterionLevel_quality)

7.1.29.5 ["score" Attribute Description](#DataAttribute_CFRubricCriterionLevel_score)

7.1.29.6 ["feedback" Attribute Description](#DataAttribute_CFRubricCriterionLevel_feedback)

7.1.29.7 ["position" Attribute Description](#DataAttribute_CFRubricCriterionLevel_position)

7.1.29.8 ["rubricCriterionId" Attribute Description](#DataAttribute_CFRubricCriterionLevel_rubricCriterionId)

7.1.29.9 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFRubricCriterionLevel_lastChangeDateTime)

7.1.29.10 ["extensions" Attribute Description](#DataAttribute_CFRubricCriterionLevel_extensions)

7.1.30 ["CFRubricCriterionLevelExtension" Class Description](#Data_CFRubricCriterionLevelExtension)

7.1.30.1 ["extensions" Attribute Description](#DataAttribute_CFRubricCriterionLevelExtension_extensions)

7.1.31 ["CFRubricExtension" Class Description](#Data_CFRubricExtension)

7.1.31.1 ["extensions" Attribute Description](#DataAttribute_CFRubricExtension_extensions)

7.1.32 ["CFSubject" Class Description](#Data_CFSubject)

7.1.32.1 ["identifier" Attribute Description](#DataAttribute_CFSubject_identifier)

7.1.32.2 ["uri" Attribute Description](#DataAttribute_CFSubject_uri)

7.1.32.3 ["title" Attribute Description](#DataAttribute_CFSubject_title)

7.1.32.4 ["hierarchyCode" Attribute Description](#DataAttribute_CFSubject_hierarchyCode)

7.1.32.5 ["description" Attribute Description](#DataAttribute_CFSubject_description)

7.1.32.6 ["lastChangeDateTime" Attribute Description](#DataAttribute_CFSubject_lastChangeDateTime)

7.1.32.7 ["extensions" Attribute Description](#DataAttribute_CFSubject_extensions)

7.1.33 ["CFSubjectExtension" Class Description](#Data_CFSubjectExtension)

7.1.33.1 ["extensions" Attribute Description](#DataAttribute_CFSubjectExtension_extensions)

7.1.34 ["CFSubjectSet" Class Description](#Data_CFSubjectSet)

7.1.34.1 ["CFSubjects" Attribute Description](#DataAttribute_CFSubjectSet_CFSubjects)

7.1.35 ["LinkGenURI" Class Description](#Data_LinkGenURI)

7.1.35.1 ["title" Attribute Description](#DataAttribute_LinkGenURI_title)

7.1.35.2 ["identifier" Attribute Description](#DataAttribute_LinkGenURI_identifier)

7.1.35.3 ["uri" Attribute Description](#DataAttribute_LinkGenURI_uri)

7.1.35.4 ["targetType" Attribute Description](#DataAttribute_LinkGenURI_targetType)

7.1.36 ["LinkURI" Class Description](#Data_LinkURI)

7.1.36.1 ["title" Attribute Description](#DataAttribute_LinkURI_title)

7.1.36.2 ["identifier" Attribute Description](#DataAttribute_LinkURI_identifier)

7.1.36.3 ["uri" Attribute Description](#DataAttribute_LinkURI_uri)

7.1.37 ["imsx_CodeMinor" Class Description](#Data_imsx_CodeMinor)

7.1.37.1 ["imsx_codeMinorField" Attribute Description](#DataAttribute_imsx_CodeMinor_imsx_codeMinorField)

7.1.38 ["imsx_CodeMinorField" Class Description](#Data_imsx_CodeMinorField)

7.1.38.1 ["imsx_codeMinorFieldName" Attribute Description](#DataAttribute_imsx_CodeMinorField_imsx_codeMinorFieldName)

7.1.38.2 ["imsx_codeMinorFieldValue" Attribute Description](#DataAttribute_imsx_CodeMinorField_imsx_codeMinorFieldValue)

7.1.39 ["imsx_StatusInfo" Class Description](#Data_imsx_StatusInfo)

7.1.39.1 ["imsx_codeMajor" Attribute Description](#DataAttribute_imsx_StatusInfo_imsx_codeMajor)

7.1.39.2 ["imsx_severity" Attribute Description](#DataAttribute_imsx_StatusInfo_imsx_severity)

7.1.39.3 ["imsx_description" Attribute Description](#DataAttribute_imsx_StatusInfo_imsx_description)

7.1.39.4 ["imsx_codeMinor" Attribute Description](#DataAttribute_imsx_StatusInfo_imsx_codeMinor)

7.2 [Derived Class Descriptions](#Derived)

7.2.1 ["EnumExtString" Class Description](#Derived_EnumExtString)

7.2.1.1 ["pattern" Attribute Description](#DerivedAttribute_EnumExtString_pattern)

7.2.2 ["URL" Class Description](#Derived_URL)

7.2.3 ["UUID" Class Description](#Derived_UUID)

7.2.3.1 ["pattern" Attribute Description](#DerivedAttribute_UUID_pattern)

7.3 [Union Class Descriptions](#Union)

7.3.1 ["CFAssociationTypeExtEnum" Class Description](#Union_CFAssociationTypeExtEnum)

7.3.2 ["TargetTypeExtEnum" Class Description](#Union_TargetTypeExtEnum)

7.4 [Enumerated Vocabulary Descriptions](#Enumerated)

7.4.1 ["CFAssociationTypeEnum" Vocabulary Description](#Enumerated_CFAssociationTypeEnum)

7.4.2 ["CaseVersionEnum" Vocabulary Description](#Enumerated_CaseVersionEnum)

7.4.3 ["TargetTypeEnum" Vocabulary Description](#Enumerated_TargetTypeEnum)

7.4.4 ["imsx_CodeMajorEnum" Vocabulary Description](#Enumerated_imsx_CodeMajorEnum)

7.4.5 ["imsx_CodeMinorValueEnum" Vocabulary Description](#Enumerated_imsx_CodeMinorValueEnum)

7.4.6 ["imsx_SeverityEnum" Vocabulary Description](#Enumerated_imsx_SeverityEnum)

8\. [Data Privacy Implications](#Main8)

9\. [Link Data Definitions](#Main9)

9.1 [CFDocument Link Data Description](#LinkDataClass_CFDocument)

9.2 [CFItem Link Data Description](#LinkDataClass_CFItem)

9.3 [CFPackage Link Data Description](#LinkDataClass_CFPackage)

9.4 [CFRubric Link Data Description](#LinkDataClass_CFRubric)

9.5 [CFRubricCriterion Link Data Description](#LinkDataClass_CFRubricCriterion)

10\. [Extending and Profiling the Service](#Main10)

10.1 [Extending the Service](#Extend)

10.1.1 [Proprietary Operations](#Extendp1)

10.1.2 [Proprietary Data Elements](#Extendp2)

10.2 [Profiling the Service](#Profile)

[References](#References)

Appendix A [Modelling Concepts and Terms](#AppA)

A1 [Behavior Descriptions Explanations](#AppA1)

A1.1 [Service Diagrams](#AppA1.1)

A1.2 [Operation Descriptions](#AppA1.2)

A2 [Interface Descriptions Explanations](#AppA2)

A2.1 [Parameter Model Diagrams](#AppA2.1)

A2.2 [Class Descriptions](#AppA2.2)

A2.3 [Attribute Descriptions](#AppA2.3)

A3 [Data Model Descriptions Explanations](#AppA3)

A3.1 [Data Model Diagrams](#AppA3.1)

A3.2 [Class Descriptions](#AppA3.2)

A3.3 [Attribute and Characteristic Descriptions](#AppA3.3)

A3.4 [Enumerated Vocabulary Descriptions](#AppA3.4)

A3.5 [External Vocabulary Descriptions](#AppA3.5)

A3.6 [Import Class Descriptions](#AppA3.6)

A3.7 [Link Data Descriptions](#AppA3.7)

A3.8 [Privacy Data Descriptions](#AppA3.8)

A3.9 [Common Data Model Persistent Identifier Descriptions](#AppA3.9)

Appendix B [Service Status Codes](#AppB)

[B1 Definition of the Status Codes](#AppB1)

[B1.1 Definition of the "CodeMajor" Values](#AppB1.1)

[B1.2 Definition of the "Severity" Values](#AppB1.2)

[B1.3 Definition of the "CodeMinor" Values](#AppB1.3)

[About this Document](#AtD)

[List of Contributors](#LoC)

[Revision History](#Revision)

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# List of Figures

Figure 5.1 [Service interface definitions](#FigServiceInterfaces)

Figure 6.1 [CFAssociation class definitions](#FigInterfaceClass_InterfaceModel_CFAssociation)

Figure 6.2 [CFAssociationGrouping class definitions](#FigInterfaceClass_InterfaceModel_CFAssociationGrouping)

Figure 6.3 [CFAssociationSet class definitions](#FigInterfaceClass_InterfaceModel_CFAssociationSet)

Figure 6.4 [CFConceptSet class definitions](#FigInterfaceClass_InterfaceModel_CFConceptSet)

Figure 6.5 [CFDocument class definitions](#FigInterfaceClass_InterfaceModel_CFDocument)

Figure 6.6 [CFDocumentSet class definitions](#FigInterfaceClass_InterfaceModel_CFDocumentSet)

Figure 6.7 [CFItem class definitions](#FigInterfaceClass_InterfaceModel_CFItem)

Figure 6.8 [CFItemTypeSet class definitions](#FigInterfaceClass_InterfaceModel_CFItemTypeSet)

Figure 6.9 [CFLicense class definitions](#FigInterfaceClass_InterfaceModel_CFLicense)

Figure 6.10 [CFPackage class definitions](#FigInterfaceClass_InterfaceModel_CFPackage)

Figure 6.11 [CFRubric class definitions](#FigInterfaceClass_InterfaceModel_CFRubric)

Figure 6.12 [CFSubjectSet class definitions](#FigInterfaceClass_InterfaceModel_CFSubjectSet)

Figure 6.13 [UUID class definitions](#FigInterfaceClass_InterfaceModel_UUID)

Figure 6.14 [imsx_StatusInfo class definitions](#FigInterfaceClass_InterfaceModel_imsx_StatusInfo)

Figure 7.1.1 [CFAssociation class definitions](#FigDataClass_DataModel_CFAssociation)

Figure 7.1.2 [CFAssociationExtension class definitions](#FigDataClass_DataModel_CFAssociationExtension)

Figure 7.1.3 [CFAssociationGrouping class definitions](#FigDataClass_DataModel_CFAssociationGrouping)

Figure 7.1.4 [CFAssociationGroupingExtension class definitions](#FigDataClass_DataModel_CFAssociationGroupingExtension)

Figure 7.1.5 [CFAssociationSet class definitions](#FigDataClass_DataModel_CFAssociationSet)

Figure 7.1.6 [CFConcept class definitions](#FigDataClass_DataModel_CFConcept)

Figure 7.1.7 [CFConceptExtension class definitions](#FigDataClass_DataModel_CFConceptExtension)

Figure 7.1.8 [CFConceptSet class definitions](#FigDataClass_DataModel_CFConceptSet)

Figure 7.1.9 [CFDefinition class definitions](#FigDataClass_DataModel_CFDefinition)

Figure 7.1.10 [CFDefinitionExtension class definitions](#FigDataClass_DataModel_CFDefinitionExtension)

Figure 7.1.11 [CFDocument class definitions](#FigDataClass_DataModel_CFDocument)

Figure 7.1.12 [CFDocumentExtension class definitions](#FigDataClass_DataModel_CFDocumentExtension)

Figure 7.1.13 [CFDocumentSet class definitions](#FigDataClass_DataModel_CFDocumentSet)

Figure 7.1.14 [CFItem class definitions](#FigDataClass_DataModel_CFItem)

Figure 7.1.15 [CFItemExtension class definitions](#FigDataClass_DataModel_CFItemExtension)

Figure 7.1.16 [CFItemType class definitions](#FigDataClass_DataModel_CFItemType)

Figure 7.1.17 [CFItemTypeExtension class definitions](#FigDataClass_DataModel_CFItemTypeExtension)

Figure 7.1.18 [CFItemTypeSet class definitions](#FigDataClass_DataModel_CFItemTypeSet)

Figure 7.1.19 [CFLicense class definitions](#FigDataClass_DataModel_CFLicense)

Figure 7.1.20 [CFLicenseExtension class definitions](#FigDataClass_DataModel_CFLicenseExtension)

Figure 7.1.21 [CFPackage class definitions](#FigDataClass_DataModel_CFPackage)

Figure 7.1.22 [CFPackageExtension class definitions](#FigDataClass_DataModel_CFPackageExtension)

Figure 7.1.23 [CFPckgAssociation class definitions](#FigDataClass_DataModel_CFPckgAssociation)

Figure 7.1.24 [CFPckgDocument class definitions](#FigDataClass_DataModel_CFPckgDocument)

Figure 7.1.25 [CFPckgItem class definitions](#FigDataClass_DataModel_CFPckgItem)

Figure 7.1.26 [CFRubric class definitions](#FigDataClass_DataModel_CFRubric)

Figure 7.1.27 [CFRubricCriterion class definitions](#FigDataClass_DataModel_CFRubricCriterion)

Figure 7.1.28 [CFRubricCriterionExtension class definitions](#FigDataClass_DataModel_CFRubricCriterionExtension)

Figure 7.1.29 [CFRubricCriterionLevel class definitions](#FigDataClass_DataModel_CFRubricCriterionLevel)

Figure 7.1.30 [CFRubricCriterionLevelExtension class definitions](#FigDataClass_DataModel_CFRubricCriterionLevelExtension)

Figure 7.1.31 [CFRubricExtension class definitions](#FigDataClass_DataModel_CFRubricExtension)

Figure 7.1.32 [CFSubject class definitions](#FigDataClass_DataModel_CFSubject)

Figure 7.1.33 [CFSubjectExtension class definitions](#FigDataClass_DataModel_CFSubjectExtension)

Figure 7.1.34 [CFSubjectSet class definitions](#FigDataClass_DataModel_CFSubjectSet)

Figure 7.1.35 [LinkGenURI class definitions](#FigDataClass_DataModel_LinkGenURI)

Figure 7.1.36 [LinkURI class definitions](#FigDataClass_DataModel_LinkURI)

Figure 7.1.37 [imsx_CodeMinor class definitions](#FigDataClass_DataModel_imsx_CodeMinor)

Figure 7.1.38 [imsx_CodeMinorField class definitions](#FigDataClass_DataModel_imsx_CodeMinorField)

Figure 7.1.39 [imsx_StatusInfo class definitions](#FigDataClass_DataModel_imsx_StatusInfo)

Figure 7.2.1 [EnumExtString class definitions](#FigDerivedClass_DataModel_EnumExtString)

Figure 7.2.2 [URL class definitions](#FigDerivedClass_DataModel_URL)

Figure 7.2.3 [UUID class definitions](#FigDerivedClass_DataModel_UUID)

Figure 7.3.1 [CFAssociationTypeExtEnum class definitions](#FigUnionClass_DataModel_CFAssociationTypeExtEnum)

Figure 7.3.2 [TargetTypeExtEnum class definitions](#FigUnionClass_DataModel_TargetTypeExtEnum)

Figure 7.4.1 [CFAssociationTypeEnum class definitions](#FigEnumeratedClass_DataModel_CFAssociationTypeEnum)

Figure 7.4.2 [CaseVersionEnum class definitions](#FigEnumeratedClass_DataModel_CaseVersionEnum)

Figure 7.4.3 [TargetTypeEnum class definitions](#FigEnumeratedClass_DataModel_TargetTypeEnum)

Figure 7.4.4 [imsx_CodeMajorEnum class definitions](#FigEnumeratedClass_DataModel_imsx_CodeMajorEnum)

Figure 7.4.5 [imsx_CodeMinorValueEnum class definitions](#FigEnumeratedClass_DataModel_imsx_CodeMinorValueEnum)

Figure 7.4.6 [imsx_SeverityEnum class definitions](#FigEnumeratedClass_DataModel_imsx_SeverityEnum)

Figure 9.1 [CFDocument link data definition.](#FigLinkData_CFDocument)

Figure 9.2 [CFItem link data definition.](#FigLinkData_CFItem)

Figure 9.3 [CFPackage link data definition.](#FigLinkData_CFPackage)

Figure 9.4 [CFRubric link data definition.](#FigLinkData_CFRubric)

Figure 9.5 [CFRubricCriterion link data definition.](#FigLinkData_CFRubricCriterion)

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# List of Tables

Table 5.1 [The set of interfaces.](#TabServiceInterfaces)

Table 5.2 [The set of operations for the "AssociationsManager" interface.](#TabServiceInterfaces_AssociationsManager)

Table 5.3 [The set of operations for the "DefinitionsManager" interface.](#TabServiceInterfaces_DefinitionsManager)

Table 5.4 [The set of operations for the "DocumentsManager" interface.](#TabServiceInterfaces_DocumentsManager)

Table 5.5 [The set of operations for the "ItemsManager" interface.](#TabServiceInterfaces_ItemsManager)

Table 5.6 [The set of operations for the "PackagesManager" interface.](#TabServiceInterfaces_PackagesManager)

Table 5.7 [The set of operations for the "RubricsManager" interface.](#TabServiceInterfaces_RubricsManager)

Table 6.1 ["CFAssociation" Class Description](#TabServiceInterfaces_InterfaceModel_CFAssociation)

Table 6.1.1 ["CFDocumentURI" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFAssociation_CFDocumentURI)

Table 6.2 ["CFAssociationGrouping" Class Description](#TabServiceInterfaces_InterfaceModel_CFAssociationGrouping)

Table 6.2.1 ["identifier" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFAssociationGrouping_identifier)

Table 6.2.2 ["uri" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFAssociationGrouping_uri)

Table 6.2.3 ["title" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFAssociationGrouping_title)

Table 6.2.4 ["description" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFAssociationGrouping_description)

Table 6.2.5 ["lastChangeDateTime" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFAssociationGrouping_lastChangeDateTime)

Table 6.2.6 ["extensions" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFAssociationGrouping_extensions)

Table 6.3 ["CFAssociationSet" Class Description](#TabServiceInterfaces_InterfaceModel_CFAssociationSet)

Table 6.3.1 ["CFItem" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFAssociationSet_CFItem)

Table 6.3.2 ["CFAssociations" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFAssociationSet_CFAssociations)

Table 6.4 ["CFConceptSet" Class Description](#TabServiceInterfaces_InterfaceModel_CFConceptSet)

Table 6.4.1 ["CFConcepts" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFConceptSet_CFConcepts)

Table 6.5 ["CFDocument" Class Description](#TabServiceInterfaces_InterfaceModel_CFDocument)

Table 6.5.1 ["CFPackageURI" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFDocument_CFPackageURI)

Table 6.6 ["CFDocumentSet" Class Description](#TabServiceInterfaces_InterfaceModel_CFDocumentSet)

Table 6.6.1 ["CFDocuments" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFDocumentSet_CFDocuments)

Table 6.7 ["CFItem" Class Description](#TabServiceInterfaces_InterfaceModel_CFItem)

Table 6.7.1 ["CFDocumentURI" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFItem_CFDocumentURI)

Table 6.8 ["CFItemTypeSet" Class Description](#TabServiceInterfaces_InterfaceModel_CFItemTypeSet)

Table 6.8.1 ["CFItemTypes" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFItemTypeSet_CFItemTypes)

Table 6.9 ["CFLicense" Class Description](#TabServiceInterfaces_InterfaceModel_CFLicense)

Table 6.9.1 ["identifier" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFLicense_identifier)

Table 6.9.2 ["uri" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFLicense_uri)

Table 6.9.3 ["title" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFLicense_title)

Table 6.9.4 ["description" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFLicense_description)

Table 6.9.5 ["licenseText" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFLicense_licenseText)

Table 6.9.6 ["lastChangeDateTime" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFLicense_lastChangeDateTime)

Table 6.9.7 ["extensions" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFLicense_extensions)

Table 6.10 ["CFPackage" Class Description](#TabServiceInterfaces_InterfaceModel_CFPackage)

Table 6.10.1 ["CFDocument" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFPackage_CFDocument)

Table 6.10.2 ["CFItems" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFPackage_CFItems)

Table 6.10.3 ["CFAssociations" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFPackage_CFAssociations)

Table 6.10.4 ["CFDefinitions" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFPackage_CFDefinitions)

Table 6.10.5 ["CFRubrics" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFPackage_CFRubrics)

Table 6.10.6 ["extensions" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFPackage_extensions)

Table 6.11 ["CFRubric" Class Description](#TabServiceInterfaces_InterfaceModel_CFRubric)

Table 6.11.1 ["identifier" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFRubric_identifier)

Table 6.11.2 ["uri" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFRubric_uri)

Table 6.11.3 ["title" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFRubric_title)

Table 6.11.4 ["description" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFRubric_description)

Table 6.11.5 ["lastChangeDateTime" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFRubric_lastChangeDateTime)

Table 6.11.6 ["CFRubricCriteria" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFRubric_CFRubricCriteria)

Table 6.11.7 ["extensions" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFRubric_extensions)

Table 6.12 ["CFSubjectSet" Class Description](#TabServiceInterfaces_InterfaceModel_CFSubjectSet)

Table 6.12.1 ["CFSubjects" Attribute Description](#TabServiceInterfaces_InterfaceModel_CFSubjectSet_CFSubjects)

Table 6.13 ["UUID" Class Description](#TabServiceInterfaces_InterfaceModel_UUID)

Table 6.13.1 ["pattern" Attribute Description](#TabServiceInterfaces_InterfaceModel_UUID_pattern)

Table 6.14 ["imsx_StatusInfo" Class Description](#TabServiceInterfaces_InterfaceModel_imsx_StatusInfo)

Table 6.14.1 ["imsx_codeMajor" Attribute Description](#TabServiceInterfaces_InterfaceModel_imsx_StatusInfo_imsx_codeMajor)

Table 6.14.2 ["imsx_severity" Attribute Description](#TabServiceInterfaces_InterfaceModel_imsx_StatusInfo_imsx_severity)

Table 6.14.3 ["imsx_description" Attribute Description](#TabServiceInterfaces_InterfaceModel_imsx_StatusInfo_imsx_description)

Table 6.14.4 ["imsx_codeMinor" Attribute Description](#TabServiceInterfaces_InterfaceModel_imsx_StatusInfo_imsx_codeMinor)

Table 7.1.1 [CFAssociation class definitions](#TabCoreClass_DataModel_CFAssociation)

Table 7.1.1.1 [Description of the "CFDocumentURI" attribute for the "CFAssociation" class](#TabCoreClassAttr_DataModel_CFAssociation_CFDocumentURI)

Table 7.1.2 [CFAssociationExtension class definitions](#TabCoreClass_DataModel_CFAssociationExtension)

Table 7.1.2.1 [Description of the "extensions" attribute for the "CFAssociationExtension" class](#TabCoreClassAttr_DataModel_CFAssociationExtension_extensions)

Table 7.1.3 [CFAssociationGrouping class definitions](#TabCoreClass_DataModel_CFAssociationGrouping)

Table 7.1.3.1 [Description of the "identifier" attribute for the "CFAssociationGrouping" class](#TabCoreClassAttr_DataModel_CFAssociationGrouping_identifier)

Table 7.1.3.2 [Description of the "uri" attribute for the "CFAssociationGrouping" class](#TabCoreClassAttr_DataModel_CFAssociationGrouping_uri)

Table 7.1.3.3 [Description of the "title" attribute for the "CFAssociationGrouping" class](#TabCoreClassAttr_DataModel_CFAssociationGrouping_title)

Table 7.1.3.4 [Description of the "description" attribute for the "CFAssociationGrouping" class](#TabCoreClassAttr_DataModel_CFAssociationGrouping_description)

Table 7.1.3.5 [Description of the "lastChangeDateTime" attribute for the "CFAssociationGrouping" class](#TabCoreClassAttr_DataModel_CFAssociationGrouping_lastChangeDateTime)

Table 7.1.3.6 [Description of the "extensions" attribute for the "CFAssociationGrouping" class](#TabCoreClassAttr_DataModel_CFAssociationGrouping_extensions)

Table 7.1.4 [CFAssociationGroupingExtension class definitions](#TabCoreClass_DataModel_CFAssociationGroupingExtension)

Table 7.1.4.1 [Description of the "extensions" attribute for the "CFAssociationGroupingExtension" class](#TabCoreClassAttr_DataModel_CFAssociationGroupingExtension_extensions)

Table 7.1.5 [CFAssociationSet class definitions](#TabCoreClass_DataModel_CFAssociationSet)

Table 7.1.5.1 [Description of the "CFItem" attribute for the "CFAssociationSet" class](#TabCoreClassAttr_DataModel_CFAssociationSet_CFItem)

Table 7.1.5.2 [Description of the "CFAssociations" attribute for the "CFAssociationSet" class](#TabCoreClassAttr_DataModel_CFAssociationSet_CFAssociations)

Table 7.1.6 [CFConcept class definitions](#TabCoreClass_DataModel_CFConcept)

Table 7.1.6.1 [Description of the "identifier" attribute for the "CFConcept" class](#TabCoreClassAttr_DataModel_CFConcept_identifier)

Table 7.1.6.2 [Description of the "uri" attribute for the "CFConcept" class](#TabCoreClassAttr_DataModel_CFConcept_uri)

Table 7.1.6.3 [Description of the "title" attribute for the "CFConcept" class](#TabCoreClassAttr_DataModel_CFConcept_title)

Table 7.1.6.4 [Description of the "keywords" attribute for the "CFConcept" class](#TabCoreClassAttr_DataModel_CFConcept_keywords)

Table 7.1.6.5 [Description of the "hierarchyCode" attribute for the "CFConcept" class](#TabCoreClassAttr_DataModel_CFConcept_hierarchyCode)

Table 7.1.6.6 [Description of the "description" attribute for the "CFConcept" class](#TabCoreClassAttr_DataModel_CFConcept_description)

Table 7.1.6.7 [Description of the "lastChangeDateTime" attribute for the "CFConcept" class](#TabCoreClassAttr_DataModel_CFConcept_lastChangeDateTime)

Table 7.1.6.8 [Description of the "extensions" attribute for the "CFConcept" class](#TabCoreClassAttr_DataModel_CFConcept_extensions)

Table 7.1.7 [CFConceptExtension class definitions](#TabCoreClass_DataModel_CFConceptExtension)

Table 7.1.7.1 [Description of the "extensions" attribute for the "CFConceptExtension" class](#TabCoreClassAttr_DataModel_CFConceptExtension_extensions)

Table 7.1.8 [CFConceptSet class definitions](#TabCoreClass_DataModel_CFConceptSet)

Table 7.1.8.1 [Description of the "CFConcepts" attribute for the "CFConceptSet" class](#TabCoreClassAttr_DataModel_CFConceptSet_CFConcepts)

Table 7.1.9 [CFDefinition class definitions](#TabCoreClass_DataModel_CFDefinition)

Table 7.1.9.1 [Description of the "CFConcepts" attribute for the "CFDefinition" class](#TabCoreClassAttr_DataModel_CFDefinition_CFConcepts)

Table 7.1.9.2 [Description of the "CFSubjects" attribute for the "CFDefinition" class](#TabCoreClassAttr_DataModel_CFDefinition_CFSubjects)

Table 7.1.9.3 [Description of the "CFLicenses" attribute for the "CFDefinition" class](#TabCoreClassAttr_DataModel_CFDefinition_CFLicenses)

Table 7.1.9.4 [Description of the "CFItemTypes" attribute for the "CFDefinition" class](#TabCoreClassAttr_DataModel_CFDefinition_CFItemTypes)

Table 7.1.9.5 [Description of the "CFAssociationGroupings" attribute for the "CFDefinition" class](#TabCoreClassAttr_DataModel_CFDefinition_CFAssociationGroupings)

Table 7.1.9.6 [Description of the "extensions" attribute for the "CFDefinition" class](#TabCoreClassAttr_DataModel_CFDefinition_extensions)

Table 7.1.10 [CFDefinitionExtension class definitions](#TabCoreClass_DataModel_CFDefinitionExtension)

Table 7.1.10.1 [Description of the "extensions" attribute for the "CFDefinitionExtension" class](#TabCoreClassAttr_DataModel_CFDefinitionExtension_extensions)

Table 7.1.11 [CFDocument class definitions](#TabCoreClass_DataModel_CFDocument)

Table 7.1.11.1 [Description of the "CFPackageURI" attribute for the "CFDocument" class](#TabCoreClassAttr_DataModel_CFDocument_CFPackageURI)

Table 7.1.12 [CFDocumentExtension class definitions](#TabCoreClass_DataModel_CFDocumentExtension)

Table 7.1.12.1 [Description of the "extensions" attribute for the "CFDocumentExtension" class](#TabCoreClassAttr_DataModel_CFDocumentExtension_extensions)

Table 7.1.13 [CFDocumentSet class definitions](#TabCoreClass_DataModel_CFDocumentSet)

Table 7.1.13.1 [Description of the "CFDocuments" attribute for the "CFDocumentSet" class](#TabCoreClassAttr_DataModel_CFDocumentSet_CFDocuments)

Table 7.1.14 [CFItem class definitions](#TabCoreClass_DataModel_CFItem)

Table 7.1.14.1 [Description of the "CFDocumentURI" attribute for the "CFItem" class](#TabCoreClassAttr_DataModel_CFItem_CFDocumentURI)

Table 7.1.15 [CFItemExtension class definitions](#TabCoreClass_DataModel_CFItemExtension)

Table 7.1.15.1 [Description of the "extensions" attribute for the "CFItemExtension" class](#TabCoreClassAttr_DataModel_CFItemExtension_extensions)

Table 7.1.16 [CFItemType class definitions](#TabCoreClass_DataModel_CFItemType)

Table 7.1.16.1 [Description of the "identifier" attribute for the "CFItemType" class](#TabCoreClassAttr_DataModel_CFItemType_identifier)

Table 7.1.16.2 [Description of the "uri" attribute for the "CFItemType" class](#TabCoreClassAttr_DataModel_CFItemType_uri)

Table 7.1.16.3 [Description of the "title" attribute for the "CFItemType" class](#TabCoreClassAttr_DataModel_CFItemType_title)

Table 7.1.16.4 [Description of the "description" attribute for the "CFItemType" class](#TabCoreClassAttr_DataModel_CFItemType_description)

Table 7.1.16.5 [Description of the "hierarchyCode" attribute for the "CFItemType" class](#TabCoreClassAttr_DataModel_CFItemType_hierarchyCode)

Table 7.1.16.6 [Description of the "typeCode" attribute for the "CFItemType" class](#TabCoreClassAttr_DataModel_CFItemType_typeCode)

Table 7.1.16.7 [Description of the "lastChangeDateTime" attribute for the "CFItemType" class](#TabCoreClassAttr_DataModel_CFItemType_lastChangeDateTime)

Table 7.1.16.8 [Description of the "extensions" attribute for the "CFItemType" class](#TabCoreClassAttr_DataModel_CFItemType_extensions)

Table 7.1.17 [CFItemTypeExtension class definitions](#TabCoreClass_DataModel_CFItemTypeExtension)

Table 7.1.17.1 [Description of the "extensions" attribute for the "CFItemTypeExtension" class](#TabCoreClassAttr_DataModel_CFItemTypeExtension_extensions)

Table 7.1.18 [CFItemTypeSet class definitions](#TabCoreClass_DataModel_CFItemTypeSet)

Table 7.1.18.1 [Description of the "CFItemTypes" attribute for the "CFItemTypeSet" class](#TabCoreClassAttr_DataModel_CFItemTypeSet_CFItemTypes)

Table 7.1.19 [CFLicense class definitions](#TabCoreClass_DataModel_CFLicense)

Table 7.1.19.1 [Description of the "identifier" attribute for the "CFLicense" class](#TabCoreClassAttr_DataModel_CFLicense_identifier)

Table 7.1.19.2 [Description of the "uri" attribute for the "CFLicense" class](#TabCoreClassAttr_DataModel_CFLicense_uri)

Table 7.1.19.3 [Description of the "title" attribute for the "CFLicense" class](#TabCoreClassAttr_DataModel_CFLicense_title)

Table 7.1.19.4 [Description of the "description" attribute for the "CFLicense" class](#TabCoreClassAttr_DataModel_CFLicense_description)

Table 7.1.19.5 [Description of the "licenseText" attribute for the "CFLicense" class](#TabCoreClassAttr_DataModel_CFLicense_licenseText)

Table 7.1.19.6 [Description of the "lastChangeDateTime" attribute for the "CFLicense" class](#TabCoreClassAttr_DataModel_CFLicense_lastChangeDateTime)

Table 7.1.19.7 [Description of the "extensions" attribute for the "CFLicense" class](#TabCoreClassAttr_DataModel_CFLicense_extensions)

Table 7.1.20 [CFLicenseExtension class definitions](#TabCoreClass_DataModel_CFLicenseExtension)

Table 7.1.20.1 [Description of the "extensions" attribute for the "CFLicenseExtension" class](#TabCoreClassAttr_DataModel_CFLicenseExtension_extensions)

Table 7.1.21 [CFPackage class definitions](#TabCoreClass_DataModel_CFPackage)

Table 7.1.21.1 [Description of the "CFDocument" attribute for the "CFPackage" class](#TabCoreClassAttr_DataModel_CFPackage_CFDocument)

Table 7.1.21.2 [Description of the "CFItems" attribute for the "CFPackage" class](#TabCoreClassAttr_DataModel_CFPackage_CFItems)

Table 7.1.21.3 [Description of the "CFAssociations" attribute for the "CFPackage" class](#TabCoreClassAttr_DataModel_CFPackage_CFAssociations)

Table 7.1.21.4 [Description of the "CFDefinitions" attribute for the "CFPackage" class](#TabCoreClassAttr_DataModel_CFPackage_CFDefinitions)

Table 7.1.21.5 [Description of the "CFRubrics" attribute for the "CFPackage" class](#TabCoreClassAttr_DataModel_CFPackage_CFRubrics)

Table 7.1.21.6 [Description of the "extensions" attribute for the "CFPackage" class](#TabCoreClassAttr_DataModel_CFPackage_extensions)

Table 7.1.22 [CFPackageExtension class definitions](#TabCoreClass_DataModel_CFPackageExtension)

Table 7.1.22.1 [Description of the "extensions" attribute for the "CFPackageExtension" class](#TabCoreClassAttr_DataModel_CFPackageExtension_extensions)

Table 7.1.23 [CFPckgAssociation class definitions](#TabCoreClass_DataModel_CFPckgAssociation)

Table 7.1.23.1 [Description of the "identifier" attribute for the "CFPckgAssociation" class](#TabCoreClassAttr_DataModel_CFPckgAssociation_identifier)

Table 7.1.23.2 [Description of the "associationType" attribute for the "CFPckgAssociation" class](#TabCoreClassAttr_DataModel_CFPckgAssociation_associationType)

Table 7.1.23.3 [Description of the "sequenceNumber" attribute for the "CFPckgAssociation" class](#TabCoreClassAttr_DataModel_CFPckgAssociation_sequenceNumber)

Table 7.1.23.4 [Description of the "uri" attribute for the "CFPckgAssociation" class](#TabCoreClassAttr_DataModel_CFPckgAssociation_uri)

Table 7.1.23.5 [Description of the "originNodeURI" attribute for the "CFPckgAssociation" class](#TabCoreClassAttr_DataModel_CFPckgAssociation_originNodeURI)

Table 7.1.23.6 [Description of the "destinationNodeURI" attribute for the "CFPckgAssociation" class](#TabCoreClassAttr_DataModel_CFPckgAssociation_destinationNodeURI)

Table 7.1.23.7 [Description of the "CFAssociationGroupingURI" attribute for the "CFPckgAssociation" class](#TabCoreClassAttr_DataModel_CFPckgAssociation_CFAssociationGroupingURI)

Table 7.1.23.8 [Description of the "lastChangeDateTime" attribute for the "CFPckgAssociation" class](#TabCoreClassAttr_DataModel_CFPckgAssociation_lastChangeDateTime)

Table 7.1.23.9 [Description of the "notes" attribute for the "CFPckgAssociation" class](#TabCoreClassAttr_DataModel_CFPckgAssociation_notes)

Table 7.1.23.10 [Description of the "extensions" attribute for the "CFPckgAssociation" class](#TabCoreClassAttr_DataModel_CFPckgAssociation_extensions)

Table 7.1.24 [CFPckgDocument class definitions](#TabCoreClass_DataModel_CFPckgDocument)

Table 7.1.24.1 [Description of the "identifier" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_identifier)

Table 7.1.24.2 [Description of the "uri" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_uri)

Table 7.1.24.3 [Description of the "frameworkType" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_frameworkType)

Table 7.1.24.4 [Description of the "caseVersion" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_caseVersion)

Table 7.1.24.5 [Description of the "creator" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_creator)

Table 7.1.24.6 [Description of the "title" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_title)

Table 7.1.24.7 [Description of the "lastChangeDateTime" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_lastChangeDateTime)

Table 7.1.24.8 [Description of the "officialSourceURL" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_officialSourceURL)

Table 7.1.24.9 [Description of the "publisher" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_publisher)

Table 7.1.24.10 [Description of the "description" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_description)

Table 7.1.24.11 [Description of the "subject" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_subject)

Table 7.1.24.12 [Description of the "subjectURI" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_subjectURI)

Table 7.1.24.13 [Description of the "language" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_language)

Table 7.1.24.14 [Description of the "version" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_version)

Table 7.1.24.15 [Description of the "adoptionStatus" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_adoptionStatus)

Table 7.1.24.16 [Description of the "statusStartDate" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_statusStartDate)

Table 7.1.24.17 [Description of the "statusEndDate" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_statusEndDate)

Table 7.1.24.18 [Description of the "licenseURI" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_licenseURI)

Table 7.1.24.19 [Description of the "notes" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_notes)

Table 7.1.24.20 [Description of the "extensions" attribute for the "CFPckgDocument" class](#TabCoreClassAttr_DataModel_CFPckgDocument_extensions)

Table 7.1.25 [CFPckgItem class definitions](#TabCoreClass_DataModel_CFPckgItem)

Table 7.1.25.1 [Description of the "identifier" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_identifier)

Table 7.1.25.2 [Description of the "fullStatement" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_fullStatement)

Table 7.1.25.3 [Description of the "alternativeLabel" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_alternativeLabel)

Table 7.1.25.4 [Description of the "CFItemType" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_CFItemType)

Table 7.1.25.5 [Description of the "uri" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_uri)

Table 7.1.25.6 [Description of the "humanCodingScheme" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_humanCodingScheme)

Table 7.1.25.7 [Description of the "listEnumeration" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_listEnumeration)

Table 7.1.25.8 [Description of the "abbreviatedStatement" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_abbreviatedStatement)

Table 7.1.25.9 [Description of the "conceptKeywords" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_conceptKeywords)

Table 7.1.25.10 [Description of the "conceptKeywordsURI" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_conceptKeywordsURI)

Table 7.1.25.11 [Description of the "notes" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_notes)

Table 7.1.25.12 [Description of the "subject" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_subject)

Table 7.1.25.13 [Description of the "subjectURI" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_subjectURI)

Table 7.1.25.14 [Description of the "language" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_language)

Table 7.1.25.15 [Description of the "educationLevel" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_educationLevel)

Table 7.1.25.16 [Description of the "CFItemTypeURI" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_CFItemTypeURI)

Table 7.1.25.17 [Description of the "licenseURI" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_licenseURI)

Table 7.1.25.18 [Description of the "statusStartDate" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_statusStartDate)

Table 7.1.25.19 [Description of the "statusEndDate" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_statusEndDate)

Table 7.1.25.20 [Description of the "lastChangeDateTime" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_lastChangeDateTime)

Table 7.1.25.21 [Description of the "extensions" attribute for the "CFPckgItem" class](#TabCoreClassAttr_DataModel_CFPckgItem_extensions)

Table 7.1.26 [CFRubric class definitions](#TabCoreClass_DataModel_CFRubric)

Table 7.1.26.1 [Description of the "identifier" attribute for the "CFRubric" class](#TabCoreClassAttr_DataModel_CFRubric_identifier)

Table 7.1.26.2 [Description of the "uri" attribute for the "CFRubric" class](#TabCoreClassAttr_DataModel_CFRubric_uri)

Table 7.1.26.3 [Description of the "title" attribute for the "CFRubric" class](#TabCoreClassAttr_DataModel_CFRubric_title)

Table 7.1.26.4 [Description of the "description" attribute for the "CFRubric" class](#TabCoreClassAttr_DataModel_CFRubric_description)

Table 7.1.26.5 [Description of the "lastChangeDateTime" attribute for the "CFRubric" class](#TabCoreClassAttr_DataModel_CFRubric_lastChangeDateTime)

Table 7.1.26.6 [Description of the "CFRubricCriteria" attribute for the "CFRubric" class](#TabCoreClassAttr_DataModel_CFRubric_CFRubricCriteria)

Table 7.1.26.7 [Description of the "extensions" attribute for the "CFRubric" class](#TabCoreClassAttr_DataModel_CFRubric_extensions)

Table 7.1.27 [CFRubricCriterion class definitions](#TabCoreClass_DataModel_CFRubricCriterion)

Table 7.1.27.1 [Description of the "identifier" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_identifier)

Table 7.1.27.2 [Description of the "uri" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_uri)

Table 7.1.27.3 [Description of the "category" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_category)

Table 7.1.27.4 [Description of the "description" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_description)

Table 7.1.27.5 [Description of the "CFItemURI" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_CFItemURI)

Table 7.1.27.6 [Description of the "weight" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_weight)

Table 7.1.27.7 [Description of the "position" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_position)

Table 7.1.27.8 [Description of the "rubricId" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_rubricId)

Table 7.1.27.9 [Description of the "lastChangeDateTime" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_lastChangeDateTime)

Table 7.1.27.10 [Description of the "CFRubricCriterionLevels" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_CFRubricCriterionLevels)

Table 7.1.27.11 [Description of the "extensions" attribute for the "CFRubricCriterion" class](#TabCoreClassAttr_DataModel_CFRubricCriterion_extensions)

Table 7.1.28 [CFRubricCriterionExtension class definitions](#TabCoreClass_DataModel_CFRubricCriterionExtension)

Table 7.1.28.1 [Description of the "extensions" attribute for the "CFRubricCriterionExtension" class](#TabCoreClassAttr_DataModel_CFRubricCriterionExtension_extensions)

Table 7.1.29 [CFRubricCriterionLevel class definitions](#TabCoreClass_DataModel_CFRubricCriterionLevel)

Table 7.1.29.1 [Description of the "identifier" attribute for the "CFRubricCriterionLevel" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevel_identifier)

Table 7.1.29.2 [Description of the "uri" attribute for the "CFRubricCriterionLevel" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevel_uri)

Table 7.1.29.3 [Description of the "description" attribute for the "CFRubricCriterionLevel" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevel_description)

Table 7.1.29.4 [Description of the "quality" attribute for the "CFRubricCriterionLevel" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevel_quality)

Table 7.1.29.5 [Description of the "score" attribute for the "CFRubricCriterionLevel" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevel_score)

Table 7.1.29.6 [Description of the "feedback" attribute for the "CFRubricCriterionLevel" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevel_feedback)

Table 7.1.29.7 [Description of the "position" attribute for the "CFRubricCriterionLevel" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevel_position)

Table 7.1.29.8 [Description of the "rubricCriterionId" attribute for the "CFRubricCriterionLevel" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevel_rubricCriterionId)

Table 7.1.29.9 [Description of the "lastChangeDateTime" attribute for the "CFRubricCriterionLevel" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevel_lastChangeDateTime)

Table 7.1.29.10 [Description of the "extensions" attribute for the "CFRubricCriterionLevel" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevel_extensions)

Table 7.1.30 [CFRubricCriterionLevelExtension class definitions](#TabCoreClass_DataModel_CFRubricCriterionLevelExtension)

Table 7.1.30.1 [Description of the "extensions" attribute for the "CFRubricCriterionLevelExtension" class](#TabCoreClassAttr_DataModel_CFRubricCriterionLevelExtension_extensions)

Table 7.1.31 [CFRubricExtension class definitions](#TabCoreClass_DataModel_CFRubricExtension)

Table 7.1.31.1 [Description of the "extensions" attribute for the "CFRubricExtension" class](#TabCoreClassAttr_DataModel_CFRubricExtension_extensions)

Table 7.1.32 [CFSubject class definitions](#TabCoreClass_DataModel_CFSubject)

Table 7.1.32.1 [Description of the "identifier" attribute for the "CFSubject" class](#TabCoreClassAttr_DataModel_CFSubject_identifier)

Table 7.1.32.2 [Description of the "uri" attribute for the "CFSubject" class](#TabCoreClassAttr_DataModel_CFSubject_uri)

Table 7.1.32.3 [Description of the "title" attribute for the "CFSubject" class](#TabCoreClassAttr_DataModel_CFSubject_title)

Table 7.1.32.4 [Description of the "hierarchyCode" attribute for the "CFSubject" class](#TabCoreClassAttr_DataModel_CFSubject_hierarchyCode)

Table 7.1.32.5 [Description of the "description" attribute for the "CFSubject" class](#TabCoreClassAttr_DataModel_CFSubject_description)

Table 7.1.32.6 [Description of the "lastChangeDateTime" attribute for the "CFSubject" class](#TabCoreClassAttr_DataModel_CFSubject_lastChangeDateTime)

Table 7.1.32.7 [Description of the "extensions" attribute for the "CFSubject" class](#TabCoreClassAttr_DataModel_CFSubject_extensions)

Table 7.1.33 [CFSubjectExtension class definitions](#TabCoreClass_DataModel_CFSubjectExtension)

Table 7.1.33.1 [Description of the "extensions" attribute for the "CFSubjectExtension" class](#TabCoreClassAttr_DataModel_CFSubjectExtension_extensions)

Table 7.1.34 [CFSubjectSet class definitions](#TabCoreClass_DataModel_CFSubjectSet)

Table 7.1.34.1 [Description of the "CFSubjects" attribute for the "CFSubjectSet" class](#TabCoreClassAttr_DataModel_CFSubjectSet_CFSubjects)

Table 7.1.35 [LinkGenURI class definitions](#TabCoreClass_DataModel_LinkGenURI)

Table 7.1.35.1 [Description of the "title" attribute for the "LinkGenURI" class](#TabCoreClassAttr_DataModel_LinkGenURI_title)

Table 7.1.35.2 [Description of the "identifier" attribute for the "LinkGenURI" class](#TabCoreClassAttr_DataModel_LinkGenURI_identifier)

Table 7.1.35.3 [Description of the "uri" attribute for the "LinkGenURI" class](#TabCoreClassAttr_DataModel_LinkGenURI_uri)

Table 7.1.35.4 [Description of the "targetType" attribute for the "LinkGenURI" class](#TabCoreClassAttr_DataModel_LinkGenURI_targetType)

Table 7.1.36 [LinkURI class definitions](#TabCoreClass_DataModel_LinkURI)

Table 7.1.36.1 [Description of the "title" attribute for the "LinkURI" class](#TabCoreClassAttr_DataModel_LinkURI_title)

Table 7.1.36.2 [Description of the "identifier" attribute for the "LinkURI" class](#TabCoreClassAttr_DataModel_LinkURI_identifier)

Table 7.1.36.3 [Description of the "uri" attribute for the "LinkURI" class](#TabCoreClassAttr_DataModel_LinkURI_uri)

Table 7.1.37 [imsx_CodeMinor class definitions](#TabCoreClass_DataModel_imsx_CodeMinor)

Table 7.1.37.1 [Description of the "imsx_codeMinorField" attribute for the "imsx_CodeMinor" class](#TabCoreClassAttr_DataModel_imsx_CodeMinor_imsx_codeMinorField)

Table 7.1.38 [imsx_CodeMinorField class definitions](#TabCoreClass_DataModel_imsx_CodeMinorField)

Table 7.1.38.1 [Description of the "imsx_codeMinorFieldName" attribute for the "imsx_CodeMinorField" class](#TabCoreClassAttr_DataModel_imsx_CodeMinorField_imsx_codeMinorFieldName)

Table 7.1.38.2 [Description of the "imsx_codeMinorFieldValue" attribute for the "imsx_CodeMinorField" class](#TabCoreClassAttr_DataModel_imsx_CodeMinorField_imsx_codeMinorFieldValue)

Table 7.1.39 [imsx_StatusInfo class definitions](#TabCoreClass_DataModel_imsx_StatusInfo)

Table 7.1.39.1 [Description of the "imsx_codeMajor" attribute for the "imsx_StatusInfo" class](#TabCoreClassAttr_DataModel_imsx_StatusInfo_imsx_codeMajor)

Table 7.1.39.2 [Description of the "imsx_severity" attribute for the "imsx_StatusInfo" class](#TabCoreClassAttr_DataModel_imsx_StatusInfo_imsx_severity)

Table 7.1.39.3 [Description of the "imsx_description" attribute for the "imsx_StatusInfo" class](#TabCoreClassAttr_DataModel_imsx_StatusInfo_imsx_description)

Table 7.1.39.4 [Description of the "imsx_codeMinor" attribute for the "imsx_StatusInfo" class](#TabCoreClassAttr_DataModel_imsx_StatusInfo_imsx_codeMinor)

Table 7.2.1 [EnumExtString class definitions](#TabDerivedClass_DataModel_EnumExtString)

Table 7.2.1.1 [Description of the "pattern" attribute for the "EnumExtString" class](#TabDerivedClassAttr_DataModel_EnumExtString_pattern)

Table 7.2.2 [URL class definitions](#TabDerivedClass_DataModel_URL)

Table 7.2.3 [UUID class definitions](#TabDerivedClass_DataModel_UUID)

Table 7.2.3.1 [Description of the "pattern" attribute for the "UUID" class](#TabDerivedClassAttr_DataModel_UUID_pattern)

Table 7.3.1 [CFAssociationTypeExtEnum class description](#TabUnionClass_DataModel_CFAssociationTypeExtEnum)

Table 7.3.2 [TargetTypeExtEnum class description](#TabUnionClass_DataModel_TargetTypeExtEnum)

Table 7.4.1 [CFAssociationTypeEnum class definitions](#TabEnumeratedClass_DataModel_CFAssociationTypeEnum)

Table 7.4.2 [CaseVersionEnum class definitions](#TabEnumeratedClass_DataModel_CaseVersionEnum)

Table 7.4.3 [TargetTypeEnum class definitions](#TabEnumeratedClass_DataModel_TargetTypeEnum)

Table 7.4.4 [imsx_CodeMajorEnum class definitions](#TabEnumeratedClass_DataModel_imsx_CodeMajorEnum)

Table 7.4.5 [imsx_CodeMinorValueEnum class definitions](#TabEnumeratedClass_DataModel_imsx_CodeMinorValueEnum)

Table 7.4.6 [imsx_SeverityEnum class definitions](#TabEnumeratedClass_DataModel_imsx_SeverityEnum)

Table 9.1 [Description of the CFDocument link data class.](#TabLinkData_CFDocument)

Table 9.2 [Description of the CFItem link data class.](#TabLinkData_CFItem)

Table 9.3 [Description of the CFPackage link data class.](#TabLinkData_CFPackage)

Table 9.4 [Description of the CFRubric link data class.](#TabLinkData_CFRubric)

Table 9.5 [Description of the CFRubricCriterion link data class.](#TabLinkData_CFRubricCriterion)

Table A1.1 [The key to the descriptions of service model diagrams.](#AppA1.1)

Table A1.2 [The key to the operation description tables.](#AppA1.2)

Table A2.1 [The key to the descriptions of parameter model diagrams.](#AppA2.1)

Table A2.2 [The key to the descriptions of the data class tables.](#AppA2.2)

Table A2.3 [The key to the descriptions of the data attribute tables.](#AppA2.3)

Table A3.1 [The key to the descriptions of data model diagrams](#AppA3.1)

Table A3.2 [The key to the descriptions of the data class tables](#AppA3.2)

Table A3.3 [The key to the descriptions of the data attribute/characteristic tables](#AppA3.3)

Table A3.4 [The key to the descriptions of the enumerated vocabulary tables](#AppA3.4)

Table A3.5 [The key to the descriptions of the external vocabulary tables](#AppA3.5)

Table A3.6 [The key to the descriptions of the import class tables](#AppA3.6)

Table A3.7 [The key to the descriptions of the link data tables](#AppA3.7)

Table A3.8 [The key to the descriptions of the privacy class tables](#AppA3.8)

Table A3.9 [The key to the descriptions of the common data model persistent identifier tables](#AppA3.9)

Table B1.1 [Interpretation of the CodeMajor/Severity behavior matrix](#TabStatusCodes_BehaviorMatrix)

Table B1.2 [Definition of the CodeMajor status code values](#TabStatusCodes_CodeMajor)

Table B1.3 [Definition of the Severity status code values](#TabStatusCodes_Severity)

Table B1.4 [Definition of the CodeMinor status code field values](#TabStatusCodes_CodeMinor)

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 1. Introduction

This Section is NOT NORMATIVE.

## 1.1. Scope and Context

This document is the Competencies and Academic Standards Exchange (CASE) Service Model v1.0 and as such it is used as the basis for the development of the following documents:

- 1EdTech Competencies and Academic Standards Exchange (CASE) REST/JSON Binding v1.0 [\[CASE-BIND-11\]](#Ref_CASE-BIND-11) - the description of the REST/JSON binding, including the OpenAPI description, of the Information Model;
- 1EdTech Competencies and Academic Standards Exchange (CASE) Conformance and Certification v1.0 [\[CASE-CERT-11\]](#Ref_CASE-CERT-11) - the conformance guidelines for achieving CASE certification.

This information model defines the CASE Abstract Application Programming Interface (a-API). This service model is described using the Unified Modeling Language (UML) based upon the 1EdTech Model Driven Specification approach and the associated modelling toolkit [\[I-BAT, 06\]](#Ref_I-BAT06). This means that this specification is based upon the concepts of:

- Interoperability - the CASE service focuses on the exchange of learning standards and competencies definitions. There are no definitions in the specification on how the data is managed within the end-systems;
- Service-oriented - the CASE service specification defines the exchange of information in terms of the services being supplied by the collaboration of the systems;
- Behaviors and Data Models - the CASE service is defined in terms of their behaviors and data models. The behaviors cause changes in the state of the data model and the state of the data model will only be altered as a result of a clearly defined behavior;
- Multiple Bindings - the CASE service information model is defined using the Unified Modeling Language (UML). This enables reliable mapping of the information model into a range of different bindings. The bindings of immediate importance are to REST/JSON and JSON-Linked Data;
- Adoption - whenever appropriate, the CASE specification makes use of other 1EdTech and non-1EdTech standards and specifications.

## 1.2. Conventions

All sections marked as non-normative, all authoring guidelines, diagrams (with the exception of the UML diagrams), examples, and notes in this specification are non-normative. Everything else in this specification is normative.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [\[RFC 2119\]](#Ref_RFC2119). This means that from the perspective of conformance:

- 1EdTech considers nonconformant any implementation of this specification that fails to implement a MUST/REQUIRED/SHALL requirement or fails to abide by a MUST NOT/SHALL NOT prohibition;
- SHOULD/SHOULD NOT/RECOMMENDED statements constitute a best practice; ignoring a best practice does not violate conformance but implementers should carefully consider a decision to disregard such guidance;
- MAY/OPTIONAL statements indicate that implementers are entirely free to choose whether or not to implement the option.

The Conformance and Certification Guide for this specification may introduce greater normative constraints than those defined here for specific service or implementation categories.

The SHOULD/SHOULD NOT/RECOMMENDED statements MUST NOT be used in any document, or section of a document, that is responsible for defining the information model and/or the associated bindings and/or conformance and certification.

## 1.3. Differences Between Version 1.0 and Version 1.1

The list of differences between versions 1.0 and 1.1 is:

- The attribute 'frameworkType' has been added to the 'CFDocument' class - it is used to enable the type of framework to be defined/identified;
- The attribute 'caseVersion' has been added to the 'CFDocument' class - if present this MUST be set as '1.1';
- The attribute 'subject' has been added to the 'CFItem' class - to annotate the CFItem with the associated subject coverage;
- The attribute 'subjectURI' has been added to the 'CFItem' class - the set of URI links for the associated set of subjects;
- The attribute 'notes' has been added to the 'CFAssociation' class - human readable notes describing the association;
- The attribute 'targetType' has been added to 'LinkGenURI' class - allows the origin and destination nodes to be annotated with the type of association at the node. This is defined as an extensible enumerated vocabulary;
- The token value 'isTranslationOf' has been added to the enumerated vocabulary for the 'associationType' attribute for the 'CFAssociation' class;
- The data-type for the attribute 'fullStatement' in the 'CFItem' class has been changed from 'NormalizedString' to 'String' to enable the insertion of markup-based text;
- The data-type for the attribute 'description' in the 'CFDocument' class has been changed from 'NormalizedString' to 'String' to enable the insertion of markup-based text;
- The data-type for the attribute 'description' in the 'CFRubric' class has been changed from 'NormalizedString' to 'String' to enable the insertion of markup-based text;
- Support for extensibility has been added to the following classes:-
  - CFAssociation
  - CFAssociationGrouping
  - CFConcept
  - CFDefinition
  - CFDocument
  - CFItem
  - CFItemType
  - CFLicense
  - CFPackage
  - CFRubric
  - CFRubricCriterion
  - CFRubricCriterionLevel
  - CFSubject.

## 1.4. Structure of this Document

The structure of the rest of this document is:

|  |  |
|----|----|
| 2\. The Use-cases | The set of core use-cases supported by this specification. This includes the exchange of machine readable learning standards for Schools (K-12) and machine readable competency definitions for Higher Education (HE); |
| 3\. The Conceptual Model | The underlying conceptual data model and the set of relationships between the various learning standard and competency components. This includes schematic visualizations that are not based upon UML; |
| 4\. Service Architecture and Specification Model | An overview of the service including the key use-cases and the underlying service architecture and end-system service objects; |
| 5\. The Behavior Model | The definition of the operations of the service. This focuses on the description of the behaviors supported by the service. The behaviors are group as interfaces; |
| 6\. The Interface Model | The definition of the data models exchanged between the service End Systems. These are the parameters exchanged across the interoperability interface. These are an abbreviated description with the full set of details in the corresponding data class description; |
| 7\. Data Model | The definition of the data classes for the full data exchange. This addresses the data classes used to supplement the interface parameters. The descriptions are grouped according to their type e.g. data, enumeration, derived, etc. |
| 8\. Data Privacy Implications | Identification of the set of classes and their set of properties that MAY contain information that has privacy or privacy-related implications. Each property is identified in terms of the type of privacy; |
| 9\. Link Data Definitions | The set of descriptions for the link data definitions that are used to establish the intra- and inter- specification relationships; |
| 10\. Extending and Profiling the Service | An explanation of how the service can be extended, using the permitted points of extension and/or profiled. Profiling is the process by which the specification is tailored to a specific set of market/domain requirements; |
| References | The set of cited documents, normative and informative, that are used to support the technical details in this document; |
| Appendix A Modelling Concepts and Terms | An overview of the model driven approach, the concepts and the terms used by 1EdTech to create the service model representations (based upon a profile of UML), the corresponding set of bindings and the accompanying documentation (including this information model); |
| Appendix B Service Status Codes | A summary list of the status codes, and their causes, that can be returned by each of the operations forming the service. These describe the end-to-end status of the transaction. |

## 1.5. Nomenclature

|  |  |
|----|----|
| A-API | Abstract API |
| API | Application Programming Interface |
| CASE | Competencies and Academic Standards Exchange |
| CBE | Competency Based Education |
| Competency Framework | A set of statements created by and articulating skills and/or specific knowledge. |
| Competency Framework Association | A relationship between two Competency Framework Documents or two Competency Framework Items (the associations are defined using a set of predefined vocabulary). |
| Competency Framework Association Grouping | This is a set of associations that have been grouped together because they have some important relationship(s). One usage would be in identifying the set of cross-walk associations to other documents. |
| Competency Framework Document | A document that acts as a container for a collection of learning standard items, typically arranged in a hierarchical structure or classification scheme, reflecting expectations of learner competencies within a single subject area covering one or more levels. |
| Competency Framework Item | Content that either describes a specific competency (learning objective) or describes a grouping of competencies within the taxonomy of a Competency Framework Document. Educational standards are the learning goals for what students should know and be able to do at each grade level. Education standards, like Common Core are not a curriculum. Local communities and educators choose their own curriculum, which is a detailed plan for day-to-day teaching. In other words, the Common Core is what students need to know and be able to do, and curriculum is how students will learn it. The Common Core State Standards are educational standards for English language arts (ELA)/literacy and mathematics in grades K-12. |
| Competency Framework Package | A set of Competency Framework Document, Competency Framework Items and Competency Framework Associations released by a standard setting entity |
| Competency Framework Rubric | An entity that includes information about an instrument used to communicate expectations of quality around a task, product, or performance and/or used to delineate consistent criteria for grading. A CFRubric is defined by a set of CFRubricCriterion. |
| Competency Framework Rubric Criterion | An entity that defines a specific performance criterion. A CFRubricCriterion is defined by a set of CFRubricCriterionLevels. |
| Competency Framework Rubric Criterion Level | An entity that defines a specific performance criterion level for a rubric. Each level must have a distinct performance value. |
| GUID | Globally Unique Identifier (this may or may not also be a UUID) |
| HE | Higher Education |
| IETF | Internet Engineering Task Force |
| ISO | International Standards Organization |
| JSON | Java Script Object Notation |
| LMS | Learning Management System |
| REST | Representation State Transfer |
| RFC | Request for Comments |
| UML | Unified Modelling Language |
| URI | Uniform Resource Identifier |
| URL | Uniform Resource Locator |
| UUID | Universally Unique Identifier |
| VDEX | Vocabulary Definition and Exchange |
| XML | Exchange Markup Language |
| XSD | XML Schema Definition |

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 2. The Use-cases

The set of uses cases that can be supported by the usage of the CASE service are:

- Obtaining the definition of the academic standards/competencies/rubrics for a module, course or programme;
- Obtaining an academic standard or competency definition;
- Obtaining a rubric definition;
- Obtaining the associations between academic standards/competency/rubric definitions;
- Obtaining all of the detailed definitions of the academic standards/competencies/rubrics for a module, course or programme.

## 2.1. Use-case 1 (Obtaining the Definition of the Academic Standards/Competencies/Rubrics for a Module, Course or Programme)

The summary description for this use-case is given in Table 2.1.

[TABLE]

Table 2.1 Obtaining the definition of the academic standards/competencies/rubrics for a module, course or programme use-case. {.usecaseSummaryTable summary="The summary description for use-case 1." title="Use-case 1 Summary Description"}

## 2.2. Use-case 2 (Obtaining an Academic Standard or Competency Definition)

The summary description for this use-case is given in Table 2.2.

[TABLE]

Table 2.2 Obtaining an academic standard or competency definition use-case. {.usecaseSummaryTable summary="The summary description for use-case 2." title="Use-case 2 Summary Description"}

## 2.3. Use-case 3 (Obtaining a Rubric Definition)

The summary description for this use-case is given in Table 2.3.

[TABLE]

Table 2.3 Obtaining a rubric definition use-case. {.usecaseSummaryTable summary="The summary description for use-case 3." title="Use-case 3 Summary Description"}

## 2.4. Use-case 4 (Obtaining the Associations between Academic Standards/Competency/Rubric Definitions)

The summary description for this use-case is given in Table 2.4.

[TABLE]

Table 2.4 Obtaining the associations between academic standards/competency/rubric definitions use-case. {.usecaseSummaryTable summary="The summary description for use-case 4." title="Use-case 4 Summary Description"}

## 2.5. Use-case 5 (Obtaining All of the Detailed Definitions of the Academic Standards/Competencies/Rubrics for a Module, Course or Programme)

The summary description for this use-case is given in Table 2.5.

[TABLE]

Table 2.5 Obtaining all of the detailed definitions of the academic standards/competencies/rubrics for a module, course or programme use-case. {.usecaseSummaryTable summary="The summary description for use-case 5." title="Use-case 5 Summary Description"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 3. The Conceptual Model

## 3.1. The Information to be Exchanged

The CASE Service specification is the definition of how systems achieve the exchange of information about learning standards and/or competencies. Analysis of the underlying structure of both a competency and an academic standard determined that information constructs could be represented using the same data model. This enables the use of a single interoperability data model, which is composed of three core constructs:

- The root definition document - the top level structure that collects together the set of statements that define the individual competencies/academic standards. Within CASE this structure is identified as the CFDocument;
- The set of composition statements - the set of statements into which the top level competency/academic standards has been decomposed. Within CASE this structure is identified as the CFItem;
- The rubric - the detailed definition of how it can be determined that mastery of the associated competency/standard has been achieved. This requires the definition of specific criteria used for each of the scores that can be awarded during an assessment. Within CASE this structure is identified as the CFRubric.

The composition and logical structure of a competency/academic standard is shown in Figure 3.1. The document is the container for the set of competency/academic standard statements. In general these statements will themselves be broken into sub-statements, etc. The CASE specification defines a data model for this hierarchical structure with the hierarchy determined using a linked list approach.

![Diagram of the composition and logical structure of a competency/academic standard.](files/images/fig3p1_standardv1.jpg)

Figure 3.1 - The composition and logical structure of a competency/academic standard.

The breakdown of a competency/academic standard into its component statements must be undertaken by an appropriately skilled individual. The CASE specification is unconcerned by the actual breakdown i.e. the specification can be used to exchange any breakdown and the specification can also be used to describe the association between different breakdowns. A typical example of this is that every K-12 District will have a breakdown for subjects such as Maths, Physics, etc. and so these can be aligned using encoding in the CASE data model.

The composition and logical structure of a rubric is shown in Figure 3.2. A rubric is a matrix. Each row in the matrix is used to define a 'Criterion' and so the set of rows define the set of Rubric Criteria. For each row the set of columns are the rubric criterion level definitions with an associated score. In CASE each rubric criterion is defined in the CFRubricCriterion data model with the rubric criterion levels defined using the CFRubricCriterionLevel data model.

![Diagram of the composition and logical structure of a rubric.](files/images/fig3p2_rubricv1.jpg)

Figure 3.2 - The composition and logical structure of a rubric.

A rubric is associated to a competency/academic standard statement i.e. a CFRubric is linked to a CFItem. A CFRubric may be used for more than one CFItem but in terms of data interoperability there is a 1-to-1 relationship.

## 3.2. Logical Data Model

The data model for the CASE specification consists of a set of core classes which are used to define the data properties. A logical representation of the logical data model for the data structures in the CASE service is shown in Figure 3.3.

![Diagram of the logical data model CASE specification.](files/images/fig3p3_logicalmodelv1.jpg)

Figure 3.3 - The logical data model for the CASE specification.

The set of classes in the logical model are:

- CFPackage - this is the top-level container for the exchange of a single, complete, package of data. The CFDocument is the root structure and this determines the scope of information that must be contained within the CFPackage;
- CFDocument - this is the root for the associated academic standards or competency definitions. The mapping between the academic standard/competency and the range of the learning covered is an issue that must be covered by those defining the academic standard/competency;
- CFItem - an academic standard/competency document definition must include a set of CFItems in which the hierarchy of learning objects is defined and refined;
- CFAssociation - the set of associations between the root CFDocument and other CFDocuments (not included in the CFPackage) and between CFItems and other CFItems (not included in the CFPackage). This feature allows one competency framework to be aligned to other competency frameworks. An extensive vocabulary is available to define the type of association;
- CFDefinition - a container for the set of low-level definitions that are used to convert the logical CFDocument/CFItem structures into structures that have educational meaning. This structure only has meaning within the context of a CFPackage;
- CFConcept - a concept as used in defining an academic standard/competency. The actual concepts should be based upon an established vocabulary available for the application context;
- CFSubject - a subject as used in defining an academic standard/competency. The actual subjects should be based upon an established vocabulary available for the application context;
- CFLicense - a license for using an academic standard/competency;
- CFItemType - an item-type as used in defining an academic standard/competency;
- CFAssociationGroup - a grouping of associations when defining an academic standard/competency;
- CFRubric - a rubric as used in defining an academic standard/competency (consider this as a matrix);
- CFRubricCriterion - defining a row within the CFRubric matrix. A CFRubricCriterion is aligned to a CFItem;
- CFRubricCriterionLevel - the definitions of the individual points required for each level with the CFRubricCriterion (i.e. the definition of each column in the associated row).

## 3.3. Package Structure

A Competency Framework Package (CFPackage) is the structure that is used to contain a CFDocument and all of the associated components to create a complete and standalone structure i.e. a system using the CFPackage has no need for other contextual data. A schematic representation of the structure of a CASE package is shown in Figure 3.4.

![Diagram of the schematic representation of the structure of a CASE package.](files/images/fig3p4_packagestructurev1.jpg)

Figure 3.4 - A schematic representation of the structure of a CASE package.

The outer container, the CFPackage, has direct children of:

- CFDocument - the root structure for the set of definitions. There must be one, and only one, CFDocument structure;
- CFItems - the set of CFItems that are required to provide the complete set of definitions for the CFDocument i.e. the set of direct CFItem children and any of the recurring CFItem children for the CFItems;
- CFAssociations - the set of CFDocument and CFItem association records. The package does NOT include the associated CFDocuments or CFItems (these would need to be retrieved using the relevant CASE service calls);
- CFDefinition - this is a container, only one such container is permitted, for the set of detailed structures for the CFItems and CFDocument. The detailed structures are:-
  - CFConcepts - all of the CFConcepts used in the definitions and the associated set of child CFConcepts;
  - CFSubjects - all of the CFSubjects used in the definitions and the associated set of child CFSubjects;
  - CFLicenses - all of the CFLicenses for the use of the CFItems and CFDocument;
  - CFItemTypes - all of the CFItemTypes used in the definitions and the associated set of child CFItemTypes;
  - CFAssociationGroupings - all of the groups of CFAssociations;
- CFRubrics - the set of CFRubrics. The contained child structures are:-
  - CFRubricCriteria - the set of CFRubricCriterions i.e. required to enable the complete definitions for each of the CFRubric;
  - CFRubricCriterionLevels - the set of RubricCriteronLevels i.e. required to enable the complete definitions for each of the CFRubricCriterion (these are contained with the corresponding CFRubricCriterion structure).

## 3.4. Interoperability Model

The CASE service defines how data about learning standards and competencies is exchanged. It does not address how the data is stored and/or processed in the end-systems that exchange the information. A schematic representation of the service provided by the CASE specification is shown in Figure 3.5.

![Diagram of the interoperability supplied by the CASE service.](files/images/fig3p5_interoperabilitymodelv1.jpg)

Figure 3.5 - The interoperability supplied by the CASE service.

The CASE is realised as a set of Web Services (the actual implementation is defined by the associated binding specification and, currently, only a REST/JSON based binding is available). In CASE 1.0/1.1 only a pull service model is provided i.e. a consumer must read the data from a service provider. It is possible to chain systems together and so some systems could be both an CASE consumer and service provider. In the cases where an intermediate system acquires data from more than one service provider (it is a data aggregator) it must support both consumer and provider functionality.

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 4. Service Architecture and Specification Model

## 4.1. An Abstract Representation

It is important to remember that this document contains a description of the underlying information model in terms of the abstract Application Programming Interface (API). The manner in which this abstract representation is visualized is not intended to dictate the implementation form of the Service. The breakdown of the service into its interface classes is a convenient way to document the set of behaviors. The objective for producing these interfaces is to identify and define the messages that are exchanged between the end-systems to realize the system behaviors required of the service.

The internal organization of an implementation of the full abstract API is beyond the scope of this specification. The only constraint is that the external behavior of the abstract API complies with this specification. This means that a .NET, J2EE, etc. physical implementation of this abstract API does not have to represent the functionality using the same breakdown of operations/methods. This physical implementation is not subject to the conformance specification.

It is important to note that the UML representation of the interfaces is used to help develop and document the Information Model and various Bindings. It is not a requirement for a system to implement this interface as defined i.e. to use the same parameters, etc. Conformance against this specification will be confirmed by inspecting the appropriate binding of the information model and ensuring that the relevant information is present and that different sequences of activity result in the predicted and mandated behavior. It is essential that the behaviors described by each of the operations are fully supported and that the behaviors described by different sequences are also maintained.

## 4.2. Service Architecture and Specification Model

The basic architectural model for the CASE Service specification is shown in Figure 4.1. In this architecture the scope of the 1EdTech CASE Service specification is shown as the dotted line. The scope of the interoperability is the data and behavioral models of the objects being exchanged.

![Diagram of the CASE service architecture.](files/images/fig4p1_architecturev1.jpg)

Figure 4.1 - The CASE service architecture.

It is important to remember that the structure of the exchanged information has NO bearing on how the same information is contained within the 'consumer' and 'provider' CASE systems (the CASE repositories in the two end-systems). It is simply a representation of the data used to facilitate exchange between the end-systems. The only constraint on the end-system repositories is that they provide data persistence consistent with the required behavior.

## 4.3. Service Objects

The set of service objects that are exchanged between end-systems are:

- CFPackage - the container for the complete set of data for a CFDocument i.e. including its component CFItems, CFAssociations, etc.
- CFDocument - the container for the CFDocument data only i.e. it does not contain any of the components e.g. CFItems, etc.
- CFItem - the container for the CFItem data only;
- CFAssociation - the container for the CFAssociation data only (this could be for any type of association);
- CFConcept - the container for the CFConcept data and the child CFConcepts as defined by the hierarchy;
- CFSubject - the container for the CFSubject data and the child CFConcepts as defined by the hierarchy;
- CFLicense - the container for the CFLicense data only;
- CFItemType - the container for the CFItemType data and the child CFConcepts as defined by the hierarchy i.e. it does not include data about CFItems;
- CFAssociationGrouping - the container for the CFAssociationGrouping data only i.e. it does not include data about CFAssociations;
- CFRubric - the container for the CFRubric data and the associated CFRubricCriteria and CFRubricCriterionLevels.

The set of service collection objects that are exchanged between end-systems are:

- CFDocumentSet - the complete set of CFDocuments;
- CFAssociationSet - the set of CFAssociations for an identified CFItem and the CFItem data itself.

## 4.4. A Synchronous Service

The CASE Service is a synchronous service i.e. the consumer is blocked until the response from the provider is received. This means that a consumer can only have one outstanding request with a service provider. The corresponding sequence of actions is shown in Figure 4.2.

![Diagram of the action sequence for the CASE synchronous service.](files/images/fig4p2_syncservicev1.jpg)

Figure 4.2 - The action sequence for the CASE synchronous service.

Figure 4.2 shows the action sequence from the perspective of the consumer but it must be noted that a Service Provider will be expected to support concurrent requests (perhaps hundreds to thousands) from many consumers.

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 5. The Behavior Model

This Section is NORMATIVE

## 5.1 Service Definition

The model for the service representation is shown in Figure 5.1 and Table 5.1 (the syntax and semantics for this representation is described in [Appendix A1.1](#AppA1.1)). Following the service definition are the descriptions for the set of corresponding service operations (the syntax and semantics for these descriptions is described in [Appendix A1.2](#AppA1.2)).

![UML model of the service.](files/figures/FigBehavior_Service_CASEServiceGroup.svg)

Figure 5.1 - Service interface definitions.

| Interface | Description |
|----|----|
| [AssociationsManager](#Behavior_AssociationsManager) | The set of service operations that manage access to the Competency Framework Associations. Associations are to establish relationships between definitions from different sources. This interface manages the associations between CFDocuments and between CFItems. |
| [DefinitionsManager](#Behavior_DefinitionsManager) | The set of service operations that manage access to the Competency Framework Definitions. This interface manages the definitions of the: Competency Framework Concepts, Competency Framework Subjects, Competency Framework Licenses, Competency Framework Item Types and Competency Framework Association Groupings. |
| [DocumentsManager](#Behavior_DocumentsManager) | The set of service operations that manage access to the Competency Framework Documents. Documents are the root entry point for the definition of an academic standard/competency. This interface manages the document descriptions only i.e. it does not support the management of Items, Associations, etc. |
| [ItemsManager](#Behavior_ItemsManager) | The set of service operations that manage access to the Competency Framework Items. Items are the containers for the definitions in an academic standard/competency. This interface manages the Item descriptions only i.e. it does not support the management of Associations, etc. |
| [PackagesManager](#Behavior_PackagesManager) | The set of service operations that manage access to the Competency Framework Packages as a whole. A Competency Framework Package is a package that contains all of the arefacts that are used for the definition of a Competency Framework Document. |
| [RubricsManager](#Behavior_RubricsManager) | The set of service operations that manage access to the Competency Framework Rubrics. Rubrics associate the set of rubric criteria being defined for a specific academic standard/competency (defined as either a CFItem or a CFDocument). |

Table 5.1 The set of interfaces. {.operationListTable summary="The list of the interfaces in the service." title="The List of Interfaces"}

## 5.2 AssociationsManager Interface Description

The set of service operations that manage access to the Competency Framework Associations. Associations are to establish relationships between definitions from different sources. This interface manages the associations between CFDocuments and between CFItems.

The set of operations for this interface are summarized in Table 5.2.

| Operation | Description |
|----|----|
| [getCFItemAssociations](#getCFItemAssociationsOperation) | This is a request to the Service Provider to provide the all of the Competency Associations for the specified CFItem and the information about the CFItem itself. If the identified record cannot be found then the 'unknownobject' status code must be reported. |
| [getCFAssociation](#getCFAssociationOperation) | This is a request to the service provider to provide the information for the specific Competency Framework Association. If the identified record cannot be found then the 'unknownobject' status code must be reported. |

Table 5.2 The set of operations for the "AssociationsManager" interface. {.operationListTable summary="The list of the operations in the AssociationsManager interface." title="List of AssociationsManager Interface Operations"}

### 5.2.1 "getCFItemAssociations" Operation

[TABLE]

### 5.2.2 "getCFAssociation" Operation

[TABLE]

## 5.3 DefinitionsManager Interface Description

The set of service operations that manage access to the Competency Framework Definitions. This interface manages the definitions of the: Competency Framework Concepts, Competency Framework Subjects, Competency Framework Licenses, Competency Framework Item Types and Competency Framework Association Groupings.

The set of operations for this interface are summarized in Table 5.3.

| Operation | Description |
|----|----|
| [getCFConcept](#getCFConceptOperation) | This is a request to the Service Provider to provide the specified Competency Framework Concept and the set of children CFConcepts as identified by the hierarchy codes. If the identified record cannot be found then the 'unknownobject' status code must be reported. |
| [getCFSubject](#getCFSubjectOperation) | This is a request to the Service Provider to provide the specified Competency Framework Subject and the set of children CFSubjects as identified by the hierarchy codes. If the identified record cannot be found then the 'unknownobject' status code must be reported. |
| [getCFLicense](#getCFLicenseOperation) | This is a request to the Service Provider to provide the specified Competency Framework License. If the identified record cannot be found then the 'unknownobject' status code must be reported. |
| [getCFItemType](#getCFItemTypeOperation) | This is a request to the Service Provider to provide the specified Competency Framework Item Type and the set of children CFItemTypes as identified by the hierarchy codes. If the identified record cannot be found then the 'unknownobject' status code must be reported. |
| [getCFAssociationGrouping](#getCFAssociationGroupingOperation) | This is a request to the Service Provider to provide the specified Competency Framework Association Grouping. If the identified record cannot be found then the 'unknownobject' status code must be reported. |

Table 5.3 The set of operations for the "DefinitionsManager" interface. {.operationListTable summary="The list of the operations in the DefinitionsManager interface." title="List of DefinitionsManager Interface Operations"}

### 5.3.1 "getCFConcept" Operation

[TABLE]

### 5.3.2 "getCFSubject" Operation

[TABLE]

### 5.3.3 "getCFLicense" Operation

[TABLE]

### 5.3.4 "getCFItemType" Operation

[TABLE]

### 5.3.5 "getCFAssociationGrouping" Operation

[TABLE]

## 5.4 DocumentsManager Interface Description

The set of service operations that manage access to the Competency Framework Documents. Documents are the root entry point for the definition of an academic standard/competency. This interface manages the document descriptions only i.e. it does not support the management of Items, Associations, etc.

The set of operations for this interface are summarized in Table 5.4.

| Operation | Description |
|----|----|
| [getAllCFDocuments](#getAllCFDocumentsOperation) | This is a request to the Service Provider to provide all of the Competency Framework Documents. |
| [getCFDocument](#getCFDocumentOperation) | This is a request to the service provider to provide the information for the specific Competency Framework Document. If the identified record cannot be found then the 'unknownobject' status code must be reported. |

Table 5.4 The set of operations for the "DocumentsManager" interface. {.operationListTable summary="The list of the operations in the DocumentsManager interface." title="List of DocumentsManager Interface Operations"}

### 5.4.1 "getAllCFDocuments" Operation

[TABLE]

### 5.4.2 "getCFDocument" Operation

[TABLE]

## 5.5 ItemsManager Interface Description

The set of service operations that manage access to the Competency Framework Items. Items are the containers for the definitions in an academic standard/competency. This interface manages the Item descriptions only i.e. it does not support the management of Associations, etc.

The set of operations for this interface are summarized in Table 5.5.

| Operation | Description |
|----|----|
| [getCFItem](#getCFItemOperation) | This is a request to the Service Provider to provide the specified Competency Framework Item. If the identified record cannot be found then the 'unknownobject' status code must be reported. |

Table 5.5 The set of operations for the "ItemsManager" interface. {.operationListTable summary="The list of the operations in the ItemsManager interface." title="List of ItemsManager Interface Operations"}

### 5.5.1 "getCFItem" Operation

[TABLE]

## 5.6 PackagesManager Interface Description

The set of service operations that manage access to the Competency Framework Packages as a whole. A Competency Framework Package is a package that contains all of the arefacts that are used for the definition of a Competency Framework Document.

The set of operations for this interface are summarized in Table 5.6.

| Operation | Description |
|----|----|
| [getCFPackage](#getCFPackageOperation) | This is a request to the service provider to provide the information for the specific Competency Framework Package. If the identified record cannot be found then the 'unknownobject' status code must be reported. |

Table 5.6 The set of operations for the "PackagesManager" interface. {.operationListTable summary="The list of the operations in the PackagesManager interface." title="List of PackagesManager Interface Operations"}

### 5.6.1 "getCFPackage" Operation

[TABLE]

## 5.7 RubricsManager Interface Description

The set of service operations that manage access to the Competency Framework Rubrics. Rubrics associate the set of rubric criteria being defined for a specific academic standard/competency (defined as either a CFItem or a CFDocument).

The set of operations for this interface are summarized in Table 5.7.

| Operation | Description |
|----|----|
| [getCFRubric](#getCFRubricOperation) | This is a request to the service provider to provide the information for the specific Competency Framework Rubric. If the identified record cannot be found then the 'unknownobject' status code must be reported. |

Table 5.7 The set of operations for the "RubricsManager" interface. {.operationListTable summary="The list of the operations in the RubricsManager interface." title="List of RubricsManager Interface Operations"}

### 5.7.1 "getCFRubric" Operation

[TABLE]

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 6. The Interface Model

This Section is NORMATIVE

The set of operations described within the behavior model ([The Behavior Model](#Main5)) are based upon class descriptions specific to the parameters of the operations. All parameters are mandatory. The syntax and semantics for this representation is described in [Appendix A2](#AppA2).

## 6.1 CFAssociation Class Description

The data model for the "CFAssociation" class is shown in Figure 6.1 and the accompanying definition in Table 6.1.

![UML diagram of the CFAssociation class.](files/figures/FigInterface_Parameter_CFAssociation.svg)

Figure 6.1 - CFAssociation class definitions.

[TABLE]

Table 6.1 Description of the "CFAssociation" class. {.classDescriptionTable summary="The description of the CFAssociation class." title="CFAssociation Class Description"}

### 6.1.1 "CFDocumentURI" Attribute Description

The description of the "CFDocumentURI" attribute for the "CFAssociation" class is given in Table 6.1.1.

[TABLE]

Table 6.1.1 Description of the "CFDocumentURI" attribute for the "CFAssociation" class. {.attributeDescriptionTable summary="The description of the CFDocumentURI attribute for the CFAssociation class." title="CFDocumentURI Attribute Description"}

## 6.2 CFAssociationGrouping Class Description

The data model for the "CFAssociationGrouping" class is shown in Figure 6.2 and the accompanying definition in Table 6.2.

![UML diagram of the CFAssociationGrouping class.](files/figures/FigInterface_Parameter_CFAssociationGrouping.svg)

Figure 6.2 - CFAssociationGrouping class definitions.

[TABLE]

Table 6.2 Description of the "CFAssociationGrouping" class. {.classDescriptionTable summary="The description of the CFAssociationGrouping class." title="CFAssociationGrouping Class Description"}

### 6.2.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFAssociationGrouping" class is given in Table 6.2.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFAssociationGrouping. This is the primary way in which the exchange identification is achieved. |

Table 6.2.1 Description of the "identifier" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFAssociationGrouping class." title="identifier Attribute Description"}

### 6.2.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFAssociationGrouping" class is given in Table 6.2.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFAssociationGrouping using a network-resolvable URI. |

Table 6.2.2 Description of the "uri" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFAssociationGrouping class." title="uri Attribute Description"}

### 6.2.3 "title" Attribute Description

The description of the "title" attribute for the "CFAssociationGrouping" class is given in Table 6.2.3.

| Descriptor     | Definition                              |
|----------------|-----------------------------------------|
| Attribute Name | title                                   |
| Data Type      | NormalizedString (Primitive-type)       |
| Value Space    | See [Appendix A3.3](#AppA3.3).          |
| Scope          | Local ("-")                             |
| Multiplicity   | \[1\]                                   |
| Privacy        | There are NO privacy implications.      |
| Description    | The title of the CFAssociationGrouping. |

Table 6.2.3 Description of the "title" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the title attribute for the CFAssociationGrouping class." title="title Attribute Description"}

### 6.2.4 "description" Attribute Description

The description of the "description" attribute for the "CFAssociationGrouping" class is given in Table 6.2.4.

| Descriptor     | Definition                                                 |
|----------------|------------------------------------------------------------|
| Attribute Name | description                                                |
| Data Type      | String (Primitive-type)                                    |
| Value Space    | See [Appendix A3.3](#AppA3.3).                             |
| Scope          | Local ("-")                                                |
| Multiplicity   | \[0..1\]                                                   |
| Privacy        | There are NO privacy implications.                         |
| Description    | A human readable description of the CFAssociationGrouping. |

Table 6.2.4 Description of the "description" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFAssociationGrouping class." title="description Attribute Description"}

### 6.2.5 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFAssociationGrouping" class is given in Table 6.2.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 6.2.5 Description of the "lastChangeDateTime" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFAssociationGrouping class." title="lastChangeDateTime Attribute Description"}

### 6.2.6 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFAssociationGrouping" class is given in Table 6.2.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFAssociationGroupingExtension](#Data_CFAssociationGroupingExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 6.2.6 Description of the "extensions" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFAssociationGrouping class." title="extensions Attribute Description"}

## 6.3 CFAssociationSet Class Description

The data model for the "CFAssociationSet" class is shown in Figure 6.3 and the accompanying definition in Table 6.3.

![UML diagram of the CFAssociationSet class.](files/figures/FigInterface_Parameter_CFAssociationSet.svg)

Figure 6.3 - CFAssociationSet class definitions.

[TABLE]

Table 6.3 Description of the "CFAssociationSet" class. {.classDescriptionTable summary="The description of the CFAssociationSet class." title="CFAssociationSet Class Description"}

### 6.3.1 "CFItem" Attribute Description

The description of the "CFItem" attribute for the "CFAssociationSet" class is given in Table 6.3.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFItem |
| Data Type | [CFItem](#Data_CFItem) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | This is the container for the specified CFItem object. This is the content that either describes a specific competency (learning objective) or describes a grouping of competencies within the taxonomy of a Competency Framework Document. |

Table 6.3.1 Description of the "CFItem" attribute for the "CFAssociationSet" class. {.attributeDescriptionTable summary="The description of the CFItem attribute for the CFAssociationSet class." title="CFItem Attribute Description"}

### 6.3.2 "CFAssociations" Attribute Description

The description of the "CFAssociations" attribute for the "CFAssociationSet" class is given in Table 6.3.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFAssociations |
| Data Type | [CFPckgAssociation](#Data_CFPckgAssociation) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | This is the data for a single CFAssociation within the CFAssociationSet container. The association can be between CFDocuments or between CFItems |

Table 6.3.2 Description of the "CFAssociations" attribute for the "CFAssociationSet" class. {.attributeDescriptionTable summary="The description of the CFAssociations attribute for the CFAssociationSet class." title="CFAssociations Attribute Description"}

## 6.4 CFConceptSet Class Description

The data model for the "CFConceptSet" class is shown in Figure 6.4 and the accompanying definition in Table 6.4.

![UML diagram of the CFConceptSet class.](files/figures/FigInterface_Parameter_CFConceptSet.svg)

Figure 6.4 - CFConceptSet class definitions.

[TABLE]

Table 6.4 Description of the "CFConceptSet" class. {.classDescriptionTable summary="The description of the CFConceptSet class." title="CFConceptSet Class Description"}

### 6.4.1 "CFConcepts" Attribute Description

The description of the "CFConcepts" attribute for the "CFConceptSet" class is given in Table 6.4.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFConcepts |
| Data Type | [CFConcept](#Data_CFConcept) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of CFConcepts. The relationship between the CFConcepts is determined by the 'hierarchyCode'. The first CFConcept is that which has been specified in the call. The other CFConcepts are the set of children as determined by their place in the 'hierarchyCode' of the CFConcept. |

Table 6.4.1 Description of the "CFConcepts" attribute for the "CFConceptSet" class. {.attributeDescriptionTable summary="The description of the CFConcepts attribute for the CFConceptSet class." title="CFConcepts Attribute Description"}

## 6.5 CFDocument Class Description

The data model for the "CFDocument" class is shown in Figure 6.5 and the accompanying definition in Table 6.5.

![UML diagram of the CFDocument class.](files/figures/FigInterface_Parameter_CFDocument.svg)

Figure 6.5 - CFDocument class definitions.

[TABLE]

Table 6.5 Description of the "CFDocument" class. {.classDescriptionTable summary="The description of the CFDocument class." title="CFDocument Class Description"}

### 6.5.1 "CFPackageURI" Attribute Description

The description of the "CFPackageURI" attribute for the "CFDocument" class is given in Table 6.5.1.

[TABLE]

Table 6.5.1 Description of the "CFPackageURI" attribute for the "CFDocument" class. {.attributeDescriptionTable summary="The description of the CFPackageURI attribute for the CFDocument class." title="CFPackageURI Attribute Description"}

## 6.6 CFDocumentSet Class Description

The data model for the "CFDocumentSet" class is shown in Figure 6.6 and the accompanying definition in Table 6.6.

![UML diagram of the CFDocumentSet class.](files/figures/FigInterface_Parameter_CFDocumentSet.svg)

Figure 6.6 - CFDocumentSet class definitions.

[TABLE]

Table 6.6 Description of the "CFDocumentSet" class. {.classDescriptionTable summary="The description of the CFDocumentSet class." title="CFDocumentSet Class Description"}

### 6.6.1 "CFDocuments" Attribute Description

The description of the "CFDocuments" attribute for the "CFDocumentSet" class is given in Table 6.6.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFDocuments |
| Data Type | [CFDocument](#Data_CFDocument) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | This is the data for a single CFDocument within the CFDocumentSet container. |

Table 6.6.1 Description of the "CFDocuments" attribute for the "CFDocumentSet" class. {.attributeDescriptionTable summary="The description of the CFDocuments attribute for the CFDocumentSet class." title="CFDocuments Attribute Description"}

## 6.7 CFItem Class Description

The data model for the "CFItem" class is shown in Figure 6.7 and the accompanying definition in Table 6.7.

![UML diagram of the CFItem class.](files/figures/FigInterface_Parameter_CFItem.svg)

Figure 6.7 - CFItem class definitions.

[TABLE]

Table 6.7 Description of the "CFItem" class. {.classDescriptionTable summary="The description of the CFItem class." title="CFItem Class Description"}

### 6.7.1 "CFDocumentURI" Attribute Description

The description of the "CFDocumentURI" attribute for the "CFItem" class is given in Table 6.7.1.

[TABLE]

Table 6.7.1 Description of the "CFDocumentURI" attribute for the "CFItem" class. {.attributeDescriptionTable summary="The description of the CFDocumentURI attribute for the CFItem class." title="CFDocumentURI Attribute Description"}

## 6.8 CFItemTypeSet Class Description

The data model for the "CFItemTypeSet" class is shown in Figure 6.8 and the accompanying definition in Table 6.8.

![UML diagram of the CFItemTypeSet class.](files/figures/FigInterface_Parameter_CFItemTypeSet.svg)

Figure 6.8 - CFItemTypeSet class definitions.

[TABLE]

Table 6.8 Description of the "CFItemTypeSet" class. {.classDescriptionTable summary="The description of the CFItemTypeSet class." title="CFItemTypeSet Class Description"}

### 6.8.1 "CFItemTypes" Attribute Description

The description of the "CFItemTypes" attribute for the "CFItemTypeSet" class is given in Table 6.8.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFItemTypes |
| Data Type | [CFItemType](#Data_CFItemType) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of CFItemTypes. The relationship between the CFItemTypes is determined by the 'hierarchyCode'. The first CFItemType is that which has been specified in the call. The other CFItemTypes are the set of children as determined by their place in the 'hierarchyCode' of the CFItemType. |

Table 6.8.1 Description of the "CFItemTypes" attribute for the "CFItemTypeSet" class. {.attributeDescriptionTable summary="The description of the CFItemTypes attribute for the CFItemTypeSet class." title="CFItemTypes Attribute Description"}

## 6.9 CFLicense Class Description

The data model for the "CFLicense" class is shown in Figure 6.9 and the accompanying definition in Table 6.9.

![UML diagram of the CFLicense class.](files/figures/FigInterface_Parameter_CFLicense.svg)

Figure 6.9 - CFLicense class definitions.

[TABLE]

Table 6.9 Description of the "CFLicense" class. {.classDescriptionTable summary="The description of the CFLicense class." title="CFLicense Class Description"}

### 6.9.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFLicense" class is given in Table 6.9.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFLicense. This is the primary way in which the exchange identification is achieved. |

Table 6.9.1 Description of the "identifier" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFLicense class." title="identifier Attribute Description"}

### 6.9.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFLicense" class is given in Table 6.9.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFLicense using a network-resolvable URI. |

Table 6.9.2 Description of the "uri" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFLicense class." title="uri Attribute Description"}

### 6.9.3 "title" Attribute Description

The description of the "title" attribute for the "CFLicense" class is given in Table 6.9.3.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | title                              |
| Data Type      | NormalizedString (Primitive-type)  |
| Value Space    | See [Appendix A3.3](#AppA3.3).     |
| Scope          | Local ("-")                        |
| Multiplicity   | \[1\]                              |
| Privacy        | There are NO privacy implications. |
| Description    | The title of the CFLicense.        |

Table 6.9.3 Description of the "title" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the title attribute for the CFLicense class." title="title Attribute Description"}

### 6.9.4 "description" Attribute Description

The description of the "description" attribute for the "CFLicense" class is given in Table 6.9.4.

| Descriptor     | Definition                                     |
|----------------|------------------------------------------------|
| Attribute Name | description                                    |
| Data Type      | String (Primitive-type)                        |
| Value Space    | See [Appendix A3.3](#AppA3.3).                 |
| Scope          | Local ("-")                                    |
| Multiplicity   | \[0..1\]                                       |
| Privacy        | There are NO privacy implications.             |
| Description    | A human readable description of the CFLicense. |

Table 6.9.4 Description of the "description" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFLicense class." title="description Attribute Description"}

### 6.9.5 "licenseText" Attribute Description

The description of the "licenseText" attribute for the "CFLicense" class is given in Table 6.9.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | licenseText |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | Legal license text used by the organization to convey license permissions. This may include the actual license text, or a link to a web location containing the license as a document or as text. |

Table 6.9.5 Description of the "licenseText" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the licenseText attribute for the CFLicense class." title="licenseText Attribute Description"}

### 6.9.6 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFLicense" class is given in Table 6.9.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 6.9.6 Description of the "lastChangeDateTime" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFLicense class." title="lastChangeDateTime Attribute Description"}

### 6.9.7 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFLicense" class is given in Table 6.9.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFLicenseExtension](#Data_CFLicenseExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 6.9.7 Description of the "extensions" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFLicense class." title="extensions Attribute Description"}

## 6.10 CFPackage Class Description

The data model for the "CFPackage" class is shown in Figure 6.10 and the accompanying definition in Table 6.10.

![UML diagram of the CFPackage class.](files/figures/FigInterface_Parameter_CFPackage.svg)

Figure 6.10 - CFPackage class definitions.

[TABLE]

Table 6.10 Description of the "CFPackage" class. {.classDescriptionTable summary="The description of the CFPackage class." title="CFPackage Class Description"}

### 6.10.1 "CFDocument" Attribute Description

The description of the "CFDocument" attribute for the "CFPackage" class is given in Table 6.10.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFDocument |
| Data Type | [CFPckgDocument](#Data_CFPckgDocument) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | The root Competency Framework Document. There must be only one CFDocument. |

Table 6.10.1 Description of the "CFDocument" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the CFDocument attribute for the CFPackage class." title="CFDocument Attribute Description"}

### 6.10.2 "CFItems" Attribute Description

The description of the "CFItems" attribute for the "CFPackage" class is given in Table 6.10.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFItems |
| Data Type | [CFPckgItem](#Data_CFPckgItem) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of Competency Framework Items that are a components (direct or indirect children) of the root Competency Framework Document. There must be at least one Competency Framework Item. |

Table 6.10.2 Description of the "CFItems" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the CFItems attribute for the CFPackage class." title="CFItems Attribute Description"}

### 6.10.3 "CFAssociations" Attribute Description

The description of the "CFAssociations" attribute for the "CFPackage" class is given in Table 6.10.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFAssociations |
| Data Type | [CFPckgAssociation](#Data_CFPckgAssociation) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of Competency Framework Associations. This includes: the set of associations between the component CFItems and other CFItems; the set of associations between the root CFDocument and other CFDocuments. |

Table 6.10.3 Description of the "CFAssociations" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the CFAssociations attribute for the CFPackage class." title="CFAssociations Attribute Description"}

### 6.10.4 "CFDefinitions" Attribute Description

The description of the "CFDefinitions" attribute for the "CFPackage" class is given in Table 6.10.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFDefinitions |
| Data Type | [CFDefinition](#Data_CFDefinition) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The Competency Framework Definitions for the CFDocument and the associated component CFItems. The definitions contains the corresponding set of: CFConcepts, CFSubjects, CFLicenses, CFItemTypes and CFAssociationGroupings. |

Table 6.10.4 Description of the "CFDefinitions" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the CFDefinitions attribute for the CFPackage class." title="CFDefinitions Attribute Description"}

### 6.10.5 "CFRubrics" Attribute Description

The description of the "CFRubrics" attribute for the "CFPackage" class is given in Table 6.10.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFRubrics |
| Data Type | [CFRubric](#Data_CFRubric) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of Competency Framework CFRubrics including the associated CFRubricCriteria and CFRubrcCriterionLevels that are required to complete all of the information relevant to the parent CFRubric. |

Table 6.10.5 Description of the "CFRubrics" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the CFRubrics attribute for the CFPackage class." title="CFRubrics Attribute Description"}

### 6.10.6 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFPackage" class is given in Table 6.10.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFPackageExtension](#Data_CFPackageExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 6.10.6 Description of the "extensions" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFPackage class." title="extensions Attribute Description"}

## 6.11 CFRubric Class Description

The data model for the "CFRubric" class is shown in Figure 6.11 and the accompanying definition in Table 6.11.

![UML diagram of the CFRubric class.](files/figures/FigInterface_Parameter_CFRubric.svg)

Figure 6.11 - CFRubric class definitions.

[TABLE]

Table 6.11 Description of the "CFRubric" class. {.classDescriptionTable summary="The description of the CFRubric class." title="CFRubric Class Description"}

### 6.11.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFRubric" class is given in Table 6.11.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFRubric. This is the primary way in which the exchange identification is achieved. |

Table 6.11.1 Description of the "identifier" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFRubric class." title="identifier Attribute Description"}

### 6.11.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFRubric" class is given in Table 6.11.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFRubric using a network-resolvable URI. |

Table 6.11.2 Description of the "uri" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFRubric class." title="uri Attribute Description"}

### 6.11.3 "title" Attribute Description

The description of the "title" attribute for the "CFRubric" class is given in Table 6.11.3.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | title                              |
| Data Type      | NormalizedString (Primitive-type)  |
| Value Space    | See [Appendix A3.3](#AppA3.3).     |
| Scope          | Local ("-")                        |
| Multiplicity   | \[0..1\]                           |
| Privacy        | There are NO privacy implications. |
| Description    | The title of the CFRubric.         |

Table 6.11.3 Description of the "title" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the title attribute for the CFRubric class." title="title Attribute Description"}

### 6.11.4 "description" Attribute Description

The description of the "description" attribute for the "CFRubric" class is given in Table 6.11.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | description |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A human readable description of the CFRubric. In Version 1.1 the data-type for this attribute has been changed from NormalizedString. |

Table 6.11.4 Description of the "description" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFRubric class." title="description Attribute Description"}

### 6.11.5 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFRubric" class is given in Table 6.11.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 6.11.5 Description of the "lastChangeDateTime" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFRubric class." title="lastChangeDateTime Attribute Description"}

### 6.11.6 "CFRubricCriteria" Attribute Description

The description of the "CFRubricCriteria" attribute for the "CFRubric" class is given in Table 6.11.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFRubricCriteria |
| Data Type | [CFRubricCriterion](#Data_CFRubricCriterion) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of CFRubricCriterion that are required to complete the definition of the parent CFRubric. |

Table 6.11.6 Description of the "CFRubricCriteria" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the CFRubricCriteria attribute for the CFRubric class." title="CFRubricCriteria Attribute Description"}

### 6.11.7 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFRubric" class is given in Table 6.11.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFRubricExtension](#Data_CFRubricExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 6.11.7 Description of the "extensions" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFRubric class." title="extensions Attribute Description"}

## 6.12 CFSubjectSet Class Description

The data model for the "CFSubjectSet" class is shown in Figure 6.12 and the accompanying definition in Table 6.12.

![UML diagram of the CFSubjectSet class.](files/figures/FigInterface_Parameter_CFSubjectSet.svg)

Figure 6.12 - CFSubjectSet class definitions.

[TABLE]

Table 6.12 Description of the "CFSubjectSet" class. {.classDescriptionTable summary="The description of the CFSubjectSet class." title="CFSubjectSet Class Description"}

### 6.12.1 "CFSubjects" Attribute Description

The description of the "CFSubjects" attribute for the "CFSubjectSet" class is given in Table 6.12.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFSubjects |
| Data Type | [CFSubject](#Data_CFSubject) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of CFSubjects. The relationship between the CFSubjects is determined by the 'hierarchyCode'. The first CFSubject is that which has been specified in the call. The other CFSubjects are the set of children as determined by their place in the 'hierarchyCode' of the CFSubject. |

Table 6.12.1 Description of the "CFSubjects" attribute for the "CFSubjectSet" class. {.attributeDescriptionTable summary="The description of the CFSubjects attribute for the CFSubjectSet class." title="CFSubjects Attribute Description"}

## 6.13 UUID Class Description

The data model for the "UUID" class is shown in Figure 6.13 and the accompanying definition in Table 6.13.

![UML diagram of the UUID class.](files/figures/FigInterface_Parameter_UUID.svg)

Figure 6.13 - UUID class definitions.

[TABLE]

Table 6.13 Description of the "UUID" class. {.classDescriptionTable summary="The description of the UUID class." title="UUID Class Description"}

### 6.13.1 "pattern" Attribute Description

The description of the "pattern" attribute for the "UUID" class is given in Table 6.13.1.

[TABLE]

Table 6.13.1 Description of the "pattern" attribute for the "UUID" class. {.attributeDescriptionTable summary="The description of the pattern attribute for the UUID class." title="pattern Attribute Description"}

## 6.14 imsx_StatusInfo Class Description

The data model for the "imsx_StatusInfo" class is shown in Figure 6.14 and the accompanying definition in Table 6.14.

![UML diagram of the imsx_StatusInfo class.](files/figures/FigInterface_Parameter_imsx_StatusInfo.svg)

Figure 6.14 - imsx_StatusInfo class definitions.

[TABLE]

Table 6.14 Description of the "imsx_StatusInfo" class. {.classDescriptionTable summary="The description of the imsx_StatusInfo class." title="imsx_StatusInfo Class Description"}

### 6.14.1 "imsx_codeMajor" Attribute Description

The description of the "imsx_codeMajor" attribute for the "imsx_StatusInfo" class is given in Table 6.14.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_codeMajor |
| Data Type | [imsx_CodeMajorEnum](#Enumerated_imsx_CodeMajorEnum) |
| Value Space | Enumerated value set of: { success \| processing \| failure \| unsupported } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | The code major value (from the corresponding enumerated vocabulary). See Appendix B for further information on the interpretation of this set of codes. |

Table 6.14.1 Description of the "imsx_codeMajor" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_codeMajor attribute for the imsx_StatusInfo class." title="imsx_codeMajor Attribute Description"}

### 6.14.2 "imsx_severity" Attribute Description

The description of the "imsx_severity" attribute for the "imsx_StatusInfo" class is given in Table 6.14.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_severity |
| Data Type | [imsx_SeverityEnum](#Enumerated_imsx_SeverityEnum) |
| Value Space | Enumerated value set of: { status \| warning \| error } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | The severity value (from the corresponding enumerated vocabulary). See Appendix B for further information on the interpretation of this set of codes. |

Table 6.14.2 Description of the "imsx_severity" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_severity attribute for the imsx_StatusInfo class." title="imsx_severity Attribute Description"}

### 6.14.3 "imsx_description" Attribute Description

The description of the "imsx_description" attribute for the "imsx_StatusInfo" class is given in Table 6.14.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_description |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A human readable description supplied by the entity creating the status code information. |

Table 6.14.3 Description of the "imsx_description" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_description attribute for the imsx_StatusInfo class." title="imsx_description Attribute Description"}

### 6.14.4 "imsx_codeMinor" Attribute Description

The description of the "imsx_codeMinor" attribute for the "imsx_StatusInfo" class is given in Table 6.14.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_codeMinor |
| Data Type | [imsx_CodeMinor](#Data_imsx_CodeMinor) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The set of reported code minor status codes. See Appendix B for further information on the interpretation of this set of codes. |

Table 6.14.4 Description of the "imsx_codeMinor" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_codeMinor attribute for the imsx_StatusInfo class." title="imsx_codeMinor Attribute Description"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 7. Data Model

## 7.1. Data Class Descriptions

This Section is NORMATIVE.

All of the data classes used within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.2](#AppA3.2).

### 7.1.1 CFAssociation Class Description

The data model for the "CFAssociation" class is shown in Figure 7.1.1 and the accompanying definition in Table 7.1.1.

![UML diagram of the CFAssociation class.](files/figures/FigDataClass_DataModel_CFAssociation.svg)

Figure 7.1.1 - CFAssociation class definitions.

[TABLE]

Table 7.1.1 Description of the "CFAssociation" class. {.classDescriptionTable summary="The description of the CFAssociation class." title="CFAssociation Class Description"}

#### 7.1.1.1 "CFDocumentURI" Attribute Description

The description of the "CFDocumentURI" attribute for the "CFAssociation" class is given in Table 7.1.1.1.

[TABLE]

Table 7.1.1.1 Description of the "CFDocumentURI" attribute for the "CFAssociation" class. {.attributeDescriptionTable summary="The description of the CFDocumentURI attribute for the CFAssociation class." title="CFDocumentURI Attribute Description"}

### 7.1.2 CFAssociationExtension Class Description

The data model for the "CFAssociationExtension" class is shown in Figure 7.1.2 and the accompanying definition in Table 7.1.2.

![UML diagram of the CFAssociationExtension class.](files/figures/FigDataClass_DataModel_CFAssociationExtension.svg)

Figure 7.1.2 - CFAssociationExtension class definitions.

[TABLE]

Table 7.1.2 Description of the "CFAssociationExtension" class. {.classDescriptionTable summary="The description of the CFAssociationExtension class." title="CFAssociationExtension Class Description"}

#### 7.1.2.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFAssociationExtension" class is given in Table 7.1.2.1.

[TABLE]

Table 7.1.2.1 Description of the "extensions" attribute for the "CFAssociationExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFAssociationExtension class." title="extensions Attribute Description"}

### 7.1.3 CFAssociationGrouping Class Description

The data model for the "CFAssociationGrouping" class is shown in Figure 7.1.3 and the accompanying definition in Table 7.1.3.

![UML diagram of the CFAssociationGrouping class.](files/figures/FigDataClass_DataModel_CFAssociationGrouping.svg)

Figure 7.1.3 - CFAssociationGrouping class definitions.

[TABLE]

Table 7.1.3 Description of the "CFAssociationGrouping" class. {.classDescriptionTable summary="The description of the CFAssociationGrouping class." title="CFAssociationGrouping Class Description"}

#### 7.1.3.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFAssociationGrouping" class is given in Table 7.1.3.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFAssociationGrouping. This is the primary way in which the exchange identification is achieved. |

Table 7.1.3.1 Description of the "identifier" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFAssociationGrouping class." title="identifier Attribute Description"}

#### 7.1.3.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFAssociationGrouping" class is given in Table 7.1.3.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFAssociationGrouping using a network-resolvable URI. |

Table 7.1.3.2 Description of the "uri" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFAssociationGrouping class." title="uri Attribute Description"}

#### 7.1.3.3 "title" Attribute Description

The description of the "title" attribute for the "CFAssociationGrouping" class is given in Table 7.1.3.3.

| Descriptor     | Definition                              |
|----------------|-----------------------------------------|
| Attribute Name | title                                   |
| Data Type      | NormalizedString (Primitive-type)       |
| Value Space    | See [Appendix A3.3](#AppA3.3).          |
| Scope          | Local ("-")                             |
| Multiplicity   | \[1\]                                   |
| Privacy        | There are NO privacy implications.      |
| Description    | The title of the CFAssociationGrouping. |

Table 7.1.3.3 Description of the "title" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the title attribute for the CFAssociationGrouping class." title="title Attribute Description"}

#### 7.1.3.4 "description" Attribute Description

The description of the "description" attribute for the "CFAssociationGrouping" class is given in Table 7.1.3.4.

| Descriptor     | Definition                                                 |
|----------------|------------------------------------------------------------|
| Attribute Name | description                                                |
| Data Type      | String (Primitive-type)                                    |
| Value Space    | See [Appendix A3.3](#AppA3.3).                             |
| Scope          | Local ("-")                                                |
| Multiplicity   | \[0..1\]                                                   |
| Privacy        | There are NO privacy implications.                         |
| Description    | A human readable description of the CFAssociationGrouping. |

Table 7.1.3.4 Description of the "description" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFAssociationGrouping class." title="description Attribute Description"}

#### 7.1.3.5 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFAssociationGrouping" class is given in Table 7.1.3.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.3.5 Description of the "lastChangeDateTime" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFAssociationGrouping class." title="lastChangeDateTime Attribute Description"}

#### 7.1.3.6 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFAssociationGrouping" class is given in Table 7.1.3.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFAssociationGroupingExtension](#Data_CFAssociationGroupingExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.3.6 Description of the "extensions" attribute for the "CFAssociationGrouping" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFAssociationGrouping class." title="extensions Attribute Description"}

### 7.1.4 CFAssociationGroupingExtension Class Description

The data model for the "CFAssociationGroupingExtension" class is shown in Figure 7.1.4 and the accompanying definition in Table 7.1.4.

![UML diagram of the CFAssociationGroupingExtension class.](files/figures/FigDataClass_DataModel_CFAssociationGroupingExtension.svg)

Figure 7.1.4 - CFAssociationGroupingExtension class definitions.

[TABLE]

Table 7.1.4 Description of the "CFAssociationGroupingExtension" class. {.classDescriptionTable summary="The description of the CFAssociationGroupingExtension class." title="CFAssociationGroupingExtension Class Description"}

#### 7.1.4.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFAssociationGroupingExtension" class is given in Table 7.1.4.1.

[TABLE]

Table 7.1.4.1 Description of the "extensions" attribute for the "CFAssociationGroupingExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFAssociationGroupingExtension class." title="extensions Attribute Description"}

### 7.1.5 CFAssociationSet Class Description

The data model for the "CFAssociationSet" class is shown in Figure 7.1.5 and the accompanying definition in Table 7.1.5.

![UML diagram of the CFAssociationSet class.](files/figures/FigDataClass_DataModel_CFAssociationSet.svg)

Figure 7.1.5 - CFAssociationSet class definitions.

[TABLE]

Table 7.1.5 Description of the "CFAssociationSet" class. {.classDescriptionTable summary="The description of the CFAssociationSet class." title="CFAssociationSet Class Description"}

#### 7.1.5.1 "CFItem" Attribute Description

The description of the "CFItem" attribute for the "CFAssociationSet" class is given in Table 7.1.5.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFItem |
| Data Type | [CFItem](#Data_CFItem) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | This is the container for the specified CFItem object. This is the content that either describes a specific competency (learning objective) or describes a grouping of competencies within the taxonomy of a Competency Framework Document. |

Table 7.1.5.1 Description of the "CFItem" attribute for the "CFAssociationSet" class. {.attributeDescriptionTable summary="The description of the CFItem attribute for the CFAssociationSet class." title="CFItem Attribute Description"}

#### 7.1.5.2 "CFAssociations" Attribute Description

The description of the "CFAssociations" attribute for the "CFAssociationSet" class is given in Table 7.1.5.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFAssociations |
| Data Type | [CFPckgAssociation](#Data_CFPckgAssociation) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | This is the data for a single CFAssociation within the CFAssociationSet container. The association can be between CFDocuments or between CFItems |

Table 7.1.5.2 Description of the "CFAssociations" attribute for the "CFAssociationSet" class. {.attributeDescriptionTable summary="The description of the CFAssociations attribute for the CFAssociationSet class." title="CFAssociations Attribute Description"}

### 7.1.6 CFConcept Class Description

The data model for the "CFConcept" class is shown in Figure 7.1.6 and the accompanying definition in Table 7.1.6.

![UML diagram of the CFConcept class.](files/figures/FigDataClass_DataModel_CFConcept.svg)

Figure 7.1.6 - CFConcept class definitions.

[TABLE]

Table 7.1.6 Description of the "CFConcept" class. {.classDescriptionTable summary="The description of the CFConcept class." title="CFConcept Class Description"}

#### 7.1.6.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFConcept" class is given in Table 7.1.6.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFConcept. This is the primary way in which the exchange identification is achieved. |

Table 7.1.6.1 Description of the "identifier" attribute for the "CFConcept" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFConcept class." title="identifier Attribute Description"}

#### 7.1.6.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFConcept" class is given in Table 7.1.6.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFConcept using a network-resolvable URI. |

Table 7.1.6.2 Description of the "uri" attribute for the "CFConcept" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFConcept class." title="uri Attribute Description"}

#### 7.1.6.3 "title" Attribute Description

The description of the "title" attribute for the "CFConcept" class is given in Table 7.1.6.3.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | title                              |
| Data Type      | NormalizedString (Primitive-type)  |
| Value Space    | See [Appendix A3.3](#AppA3.3).     |
| Scope          | Local ("-")                        |
| Multiplicity   | \[1\]                              |
| Privacy        | There are NO privacy implications. |
| Description    | The title of the CFConcept.        |

Table 7.1.6.3 Description of the "title" attribute for the "CFConcept" class. {.attributeDescriptionTable summary="The description of the title attribute for the CFConcept class." title="title Attribute Description"}

#### 7.1.6.4 "keywords" Attribute Description

The description of the "keywords" attribute for the "CFConcept" class is given in Table 7.1.6.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | keywords |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | Defined listing of keywords delimited by '\]' that the concept encompasses. |

Table 7.1.6.4 Description of the "keywords" attribute for the "CFConcept" class. {.attributeDescriptionTable summary="The description of the keywords attribute for the CFConcept class." title="keywords Attribute Description"}

#### 7.1.6.5 "hierarchyCode" Attribute Description

The description of the "hierarchyCode" attribute for the "CFConcept" class is given in Table 7.1.6.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | hierarchyCode |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A human-referenceable code designated by the publisher to identify the item in the hierarchy of the Concepts. |

Table 7.1.6.5 Description of the "hierarchyCode" attribute for the "CFConcept" class. {.attributeDescriptionTable summary="The description of the hierarchyCode attribute for the CFConcept class." title="hierarchyCode Attribute Description"}

#### 7.1.6.6 "description" Attribute Description

The description of the "description" attribute for the "CFConcept" class is given in Table 7.1.6.6.

| Descriptor     | Definition                                     |
|----------------|------------------------------------------------|
| Attribute Name | description                                    |
| Data Type      | String (Primitive-type)                        |
| Value Space    | See [Appendix A3.3](#AppA3.3).                 |
| Scope          | Local ("-")                                    |
| Multiplicity   | \[0..1\]                                       |
| Privacy        | There are NO privacy implications.             |
| Description    | A human readable description of the CFConcept. |

Table 7.1.6.6 Description of the "description" attribute for the "CFConcept" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFConcept class." title="description Attribute Description"}

#### 7.1.6.7 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFConcept" class is given in Table 7.1.6.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.6.7 Description of the "lastChangeDateTime" attribute for the "CFConcept" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFConcept class." title="lastChangeDateTime Attribute Description"}

#### 7.1.6.8 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFConcept" class is given in Table 7.1.6.8.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFConceptExtension](#Data_CFConceptExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.6.8 Description of the "extensions" attribute for the "CFConcept" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFConcept class." title="extensions Attribute Description"}

### 7.1.7 CFConceptExtension Class Description

The data model for the "CFConceptExtension" class is shown in Figure 7.1.7 and the accompanying definition in Table 7.1.7.

![UML diagram of the CFConceptExtension class.](files/figures/FigDataClass_DataModel_CFConceptExtension.svg)

Figure 7.1.7 - CFConceptExtension class definitions.

[TABLE]

Table 7.1.7 Description of the "CFConceptExtension" class. {.classDescriptionTable summary="The description of the CFConceptExtension class." title="CFConceptExtension Class Description"}

#### 7.1.7.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFConceptExtension" class is given in Table 7.1.7.1.

[TABLE]

Table 7.1.7.1 Description of the "extensions" attribute for the "CFConceptExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFConceptExtension class." title="extensions Attribute Description"}

### 7.1.8 CFConceptSet Class Description

The data model for the "CFConceptSet" class is shown in Figure 7.1.8 and the accompanying definition in Table 7.1.8.

![UML diagram of the CFConceptSet class.](files/figures/FigDataClass_DataModel_CFConceptSet.svg)

Figure 7.1.8 - CFConceptSet class definitions.

[TABLE]

Table 7.1.8 Description of the "CFConceptSet" class. {.classDescriptionTable summary="The description of the CFConceptSet class." title="CFConceptSet Class Description"}

#### 7.1.8.1 "CFConcepts" Attribute Description

The description of the "CFConcepts" attribute for the "CFConceptSet" class is given in Table 7.1.8.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFConcepts |
| Data Type | [CFConcept](#Data_CFConcept) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of CFConcepts. The relationship between the CFConcepts is determined by the 'hierarchyCode'. The first CFConcept is that which has been specified in the call. The other CFConcepts are the set of children as determined by their place in the 'hierarchyCode' of the CFConcept. |

Table 7.1.8.1 Description of the "CFConcepts" attribute for the "CFConceptSet" class. {.attributeDescriptionTable summary="The description of the CFConcepts attribute for the CFConceptSet class." title="CFConcepts Attribute Description"}

### 7.1.9 CFDefinition Class Description

The data model for the "CFDefinition" class is shown in Figure 7.1.9 and the accompanying definition in Table 7.1.9.

![UML diagram of the CFDefinition class.](files/figures/FigDataClass_DataModel_CFDefinition.svg)

Figure 7.1.9 - CFDefinition class definitions.

[TABLE]

Table 7.1.9 Description of the "CFDefinition" class. {.classDescriptionTable summary="The description of the CFDefinition class." title="CFDefinition Class Description"}

#### 7.1.9.1 "CFConcepts" Attribute Description

The description of the "CFConcepts" attribute for the "CFDefinition" class is given in Table 7.1.9.1.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | CFConcepts                         |
| Data Type      | [CFConcept](#Data_CFConcept)       |
| Value Space    | Container \[ Unordered \]          |
| Scope          | Local ("-")                        |
| Multiplicity   | \[0.. unbounded\]                  |
| Privacy        | There are NO privacy implications. |
| Description    | The set of concept definitions.    |

Table 7.1.9.1 Description of the "CFConcepts" attribute for the "CFDefinition" class. {.attributeDescriptionTable summary="The description of the CFConcepts attribute for the CFDefinition class." title="CFConcepts Attribute Description"}

#### 7.1.9.2 "CFSubjects" Attribute Description

The description of the "CFSubjects" attribute for the "CFDefinition" class is given in Table 7.1.9.2.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | CFSubjects                         |
| Data Type      | [CFSubject](#Data_CFSubject)       |
| Value Space    | Container \[ Unordered \]          |
| Scope          | Local ("-")                        |
| Multiplicity   | \[0.. unbounded\]                  |
| Privacy        | There are NO privacy implications. |
| Description    | The set of subject definitions.    |

Table 7.1.9.2 Description of the "CFSubjects" attribute for the "CFDefinition" class. {.attributeDescriptionTable summary="The description of the CFSubjects attribute for the CFDefinition class." title="CFSubjects Attribute Description"}

#### 7.1.9.3 "CFLicenses" Attribute Description

The description of the "CFLicenses" attribute for the "CFDefinition" class is given in Table 7.1.9.3.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | CFLicenses                         |
| Data Type      | [CFLicense](#Data_CFLicense)       |
| Value Space    | Container \[ Unordered \]          |
| Scope          | Local ("-")                        |
| Multiplicity   | \[0.. unbounded\]                  |
| Privacy        | There are NO privacy implications. |
| Description    | The set of license definitions.    |

Table 7.1.9.3 Description of the "CFLicenses" attribute for the "CFDefinition" class. {.attributeDescriptionTable summary="The description of the CFLicenses attribute for the CFDefinition class." title="CFLicenses Attribute Description"}

#### 7.1.9.4 "CFItemTypes" Attribute Description

The description of the "CFItemTypes" attribute for the "CFDefinition" class is given in Table 7.1.9.4.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | CFItemTypes                        |
| Data Type      | [CFItemType](#Data_CFItemType)     |
| Value Space    | Container \[ Unordered \]          |
| Scope          | Local ("-")                        |
| Multiplicity   | \[0.. unbounded\]                  |
| Privacy        | There are NO privacy implications. |
| Description    | The set of item type definitions.  |

Table 7.1.9.4 Description of the "CFItemTypes" attribute for the "CFDefinition" class. {.attributeDescriptionTable summary="The description of the CFItemTypes attribute for the CFDefinition class." title="CFItemTypes Attribute Description"}

#### 7.1.9.5 "CFAssociationGroupings" Attribute Description

The description of the "CFAssociationGroupings" attribute for the "CFDefinition" class is given in Table 7.1.9.5.

| Descriptor     | Definition                                           |
|----------------|------------------------------------------------------|
| Attribute Name | CFAssociationGroupings                               |
| Data Type      | [CFAssociationGrouping](#Data_CFAssociationGrouping) |
| Value Space    | Container \[ Unordered \]                            |
| Scope          | Local ("-")                                          |
| Multiplicity   | \[0.. unbounded\]                                    |
| Privacy        | There are NO privacy implications.                   |
| Description    | The set of association grouping definitions.         |

Table 7.1.9.5 Description of the "CFAssociationGroupings" attribute for the "CFDefinition" class. {.attributeDescriptionTable summary="The description of the CFAssociationGroupings attribute for the CFDefinition class." title="CFAssociationGroupings Attribute Description"}

#### 7.1.9.6 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFDefinition" class is given in Table 7.1.9.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFDefinitionExtension](#Data_CFDefinitionExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.9.6 Description of the "extensions" attribute for the "CFDefinition" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFDefinition class." title="extensions Attribute Description"}

### 7.1.10 CFDefinitionExtension Class Description

The data model for the "CFDefinitionExtension" class is shown in Figure 7.1.10 and the accompanying definition in Table 7.1.10.

![UML diagram of the CFDefinitionExtension class.](files/figures/FigDataClass_DataModel_CFDefinitionExtension.svg)

Figure 7.1.10 - CFDefinitionExtension class definitions.

[TABLE]

Table 7.1.10 Description of the "CFDefinitionExtension" class. {.classDescriptionTable summary="The description of the CFDefinitionExtension class." title="CFDefinitionExtension Class Description"}

#### 7.1.10.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFDefinitionExtension" class is given in Table 7.1.10.1.

[TABLE]

Table 7.1.10.1 Description of the "extensions" attribute for the "CFDefinitionExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFDefinitionExtension class." title="extensions Attribute Description"}

### 7.1.11 CFDocument Class Description

The data model for the "CFDocument" class is shown in Figure 7.1.11 and the accompanying definition in Table 7.1.11.

![UML diagram of the CFDocument class.](files/figures/FigDataClass_DataModel_CFDocument.svg)

Figure 7.1.11 - CFDocument class definitions.

[TABLE]

Table 7.1.11 Description of the "CFDocument" class. {.classDescriptionTable summary="The description of the CFDocument class." title="CFDocument Class Description"}

#### 7.1.11.1 "CFPackageURI" Attribute Description

The description of the "CFPackageURI" attribute for the "CFDocument" class is given in Table 7.1.11.1.

[TABLE]

Table 7.1.11.1 Description of the "CFPackageURI" attribute for the "CFDocument" class. {.attributeDescriptionTable summary="The description of the CFPackageURI attribute for the CFDocument class." title="CFPackageURI Attribute Description"}

### 7.1.12 CFDocumentExtension Class Description

The data model for the "CFDocumentExtension" class is shown in Figure 7.1.12 and the accompanying definition in Table 7.1.12.

![UML diagram of the CFDocumentExtension class.](files/figures/FigDataClass_DataModel_CFDocumentExtension.svg)

Figure 7.1.12 - CFDocumentExtension class definitions.

[TABLE]

Table 7.1.12 Description of the "CFDocumentExtension" class. {.classDescriptionTable summary="The description of the CFDocumentExtension class." title="CFDocumentExtension Class Description"}

#### 7.1.12.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFDocumentExtension" class is given in Table 7.1.12.1.

[TABLE]

Table 7.1.12.1 Description of the "extensions" attribute for the "CFDocumentExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFDocumentExtension class." title="extensions Attribute Description"}

### 7.1.13 CFDocumentSet Class Description

The data model for the "CFDocumentSet" class is shown in Figure 7.1.13 and the accompanying definition in Table 7.1.13.

![UML diagram of the CFDocumentSet class.](files/figures/FigDataClass_DataModel_CFDocumentSet.svg)

Figure 7.1.13 - CFDocumentSet class definitions.

[TABLE]

Table 7.1.13 Description of the "CFDocumentSet" class. {.classDescriptionTable summary="The description of the CFDocumentSet class." title="CFDocumentSet Class Description"}

#### 7.1.13.1 "CFDocuments" Attribute Description

The description of the "CFDocuments" attribute for the "CFDocumentSet" class is given in Table 7.1.13.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFDocuments |
| Data Type | [CFDocument](#Data_CFDocument) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | This is the data for a single CFDocument within the CFDocumentSet container. |

Table 7.1.13.1 Description of the "CFDocuments" attribute for the "CFDocumentSet" class. {.attributeDescriptionTable summary="The description of the CFDocuments attribute for the CFDocumentSet class." title="CFDocuments Attribute Description"}

### 7.1.14 CFItem Class Description

The data model for the "CFItem" class is shown in Figure 7.1.14 and the accompanying definition in Table 7.1.14.

![UML diagram of the CFItem class.](files/figures/FigDataClass_DataModel_CFItem.svg)

Figure 7.1.14 - CFItem class definitions.

[TABLE]

Table 7.1.14 Description of the "CFItem" class. {.classDescriptionTable summary="The description of the CFItem class." title="CFItem Class Description"}

#### 7.1.14.1 "CFDocumentURI" Attribute Description

The description of the "CFDocumentURI" attribute for the "CFItem" class is given in Table 7.1.14.1.

[TABLE]

Table 7.1.14.1 Description of the "CFDocumentURI" attribute for the "CFItem" class. {.attributeDescriptionTable summary="The description of the CFDocumentURI attribute for the CFItem class." title="CFDocumentURI Attribute Description"}

### 7.1.15 CFItemExtension Class Description

The data model for the "CFItemExtension" class is shown in Figure 7.1.15 and the accompanying definition in Table 7.1.15.

![UML diagram of the CFItemExtension class.](files/figures/FigDataClass_DataModel_CFItemExtension.svg)

Figure 7.1.15 - CFItemExtension class definitions.

[TABLE]

Table 7.1.15 Description of the "CFItemExtension" class. {.classDescriptionTable summary="The description of the CFItemExtension class." title="CFItemExtension Class Description"}

#### 7.1.15.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFItemExtension" class is given in Table 7.1.15.1.

[TABLE]

Table 7.1.15.1 Description of the "extensions" attribute for the "CFItemExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFItemExtension class." title="extensions Attribute Description"}

### 7.1.16 CFItemType Class Description

The data model for the "CFItemType" class is shown in Figure 7.1.16 and the accompanying definition in Table 7.1.16.

![UML diagram of the CFItemType class.](files/figures/FigDataClass_DataModel_CFItemType.svg)

Figure 7.1.16 - CFItemType class definitions.

[TABLE]

Table 7.1.16 Description of the "CFItemType" class. {.classDescriptionTable summary="The description of the CFItemType class." title="CFItemType Class Description"}

#### 7.1.16.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFItemType" class is given in Table 7.1.16.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFItemType. This is the primary way in which the exchange identification is achieved. |

Table 7.1.16.1 Description of the "identifier" attribute for the "CFItemType" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFItemType class." title="identifier Attribute Description"}

#### 7.1.16.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFItemType" class is given in Table 7.1.16.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFItemType using a network-resolvable URI. |

Table 7.1.16.2 Description of the "uri" attribute for the "CFItemType" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFItemType class." title="uri Attribute Description"}

#### 7.1.16.3 "title" Attribute Description

The description of the "title" attribute for the "CFItemType" class is given in Table 7.1.16.3.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | title                              |
| Data Type      | NormalizedString (Primitive-type)  |
| Value Space    | See [Appendix A3.3](#AppA3.3).     |
| Scope          | Local ("-")                        |
| Multiplicity   | \[1\]                              |
| Privacy        | There are NO privacy implications. |
| Description    | The title of the CFItemType.       |

Table 7.1.16.3 Description of the "title" attribute for the "CFItemType" class. {.attributeDescriptionTable summary="The description of the title attribute for the CFItemType class." title="title Attribute Description"}

#### 7.1.16.4 "description" Attribute Description

The description of the "description" attribute for the "CFItemType" class is given in Table 7.1.16.4.

| Descriptor     | Definition                                      |
|----------------|-------------------------------------------------|
| Attribute Name | description                                     |
| Data Type      | String (Primitive-type)                         |
| Value Space    | See [Appendix A3.3](#AppA3.3).                  |
| Scope          | Local ("-")                                     |
| Multiplicity   | \[1\]                                           |
| Privacy        | There are NO privacy implications.              |
| Description    | A human readable description of the CFItemType. |

Table 7.1.16.4 Description of the "description" attribute for the "CFItemType" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFItemType class." title="description Attribute Description"}

#### 7.1.16.5 "hierarchyCode" Attribute Description

The description of the "hierarchyCode" attribute for the "CFItemType" class is given in Table 7.1.16.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | hierarchyCode |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A human-referenceable code designated by the publisher to identify the item in the hierarchy of ItemTypes. |

Table 7.1.16.5 Description of the "hierarchyCode" attribute for the "CFItemType" class. {.attributeDescriptionTable summary="The description of the hierarchyCode attribute for the CFItemType class." title="hierarchyCode Attribute Description"}

#### 7.1.16.6 "typeCode" Attribute Description

The description of the "typeCode" attribute for the "CFItemType" class is given in Table 7.1.16.6.

| Descriptor     | Definition                              |
|----------------|-----------------------------------------|
| Attribute Name | typeCode                                |
| Data Type      | NormalizedString (Primitive-type)       |
| Value Space    | See [Appendix A3.3](#AppA3.3).          |
| Scope          | Local ("-")                             |
| Multiplicity   | \[0..1\]                                |
| Privacy        | There are NO privacy implications.      |
| Description    | Text code used for type identification. |

Table 7.1.16.6 Description of the "typeCode" attribute for the "CFItemType" class. {.attributeDescriptionTable summary="The description of the typeCode attribute for the CFItemType class." title="typeCode Attribute Description"}

#### 7.1.16.7 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFItemType" class is given in Table 7.1.16.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.16.7 Description of the "lastChangeDateTime" attribute for the "CFItemType" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFItemType class." title="lastChangeDateTime Attribute Description"}

#### 7.1.16.8 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFItemType" class is given in Table 7.1.16.8.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFItemTypeExtension](#Data_CFItemTypeExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.16.8 Description of the "extensions" attribute for the "CFItemType" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFItemType class." title="extensions Attribute Description"}

### 7.1.17 CFItemTypeExtension Class Description

The data model for the "CFItemTypeExtension" class is shown in Figure 7.1.17 and the accompanying definition in Table 7.1.17.

![UML diagram of the CFItemTypeExtension class.](files/figures/FigDataClass_DataModel_CFItemTypeExtension.svg)

Figure 7.1.17 - CFItemTypeExtension class definitions.

[TABLE]

Table 7.1.17 Description of the "CFItemTypeExtension" class. {.classDescriptionTable summary="The description of the CFItemTypeExtension class." title="CFItemTypeExtension Class Description"}

#### 7.1.17.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFItemTypeExtension" class is given in Table 7.1.17.1.

[TABLE]

Table 7.1.17.1 Description of the "extensions" attribute for the "CFItemTypeExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFItemTypeExtension class." title="extensions Attribute Description"}

### 7.1.18 CFItemTypeSet Class Description

The data model for the "CFItemTypeSet" class is shown in Figure 7.1.18 and the accompanying definition in Table 7.1.18.

![UML diagram of the CFItemTypeSet class.](files/figures/FigDataClass_DataModel_CFItemTypeSet.svg)

Figure 7.1.18 - CFItemTypeSet class definitions.

[TABLE]

Table 7.1.18 Description of the "CFItemTypeSet" class. {.classDescriptionTable summary="The description of the CFItemTypeSet class." title="CFItemTypeSet Class Description"}

#### 7.1.18.1 "CFItemTypes" Attribute Description

The description of the "CFItemTypes" attribute for the "CFItemTypeSet" class is given in Table 7.1.18.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFItemTypes |
| Data Type | [CFItemType](#Data_CFItemType) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of CFItemTypes. The relationship between the CFItemTypes is determined by the 'hierarchyCode'. The first CFItemType is that which has been specified in the call. The other CFItemTypes are the set of children as determined by their place in the 'hierarchyCode' of the CFItemType. |

Table 7.1.18.1 Description of the "CFItemTypes" attribute for the "CFItemTypeSet" class. {.attributeDescriptionTable summary="The description of the CFItemTypes attribute for the CFItemTypeSet class." title="CFItemTypes Attribute Description"}

### 7.1.19 CFLicense Class Description

The data model for the "CFLicense" class is shown in Figure 7.1.19 and the accompanying definition in Table 7.1.19.

![UML diagram of the CFLicense class.](files/figures/FigDataClass_DataModel_CFLicense.svg)

Figure 7.1.19 - CFLicense class definitions.

[TABLE]

Table 7.1.19 Description of the "CFLicense" class. {.classDescriptionTable summary="The description of the CFLicense class." title="CFLicense Class Description"}

#### 7.1.19.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFLicense" class is given in Table 7.1.19.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFLicense. This is the primary way in which the exchange identification is achieved. |

Table 7.1.19.1 Description of the "identifier" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFLicense class." title="identifier Attribute Description"}

#### 7.1.19.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFLicense" class is given in Table 7.1.19.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFLicense using a network-resolvable URI. |

Table 7.1.19.2 Description of the "uri" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFLicense class." title="uri Attribute Description"}

#### 7.1.19.3 "title" Attribute Description

The description of the "title" attribute for the "CFLicense" class is given in Table 7.1.19.3.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | title                              |
| Data Type      | NormalizedString (Primitive-type)  |
| Value Space    | See [Appendix A3.3](#AppA3.3).     |
| Scope          | Local ("-")                        |
| Multiplicity   | \[1\]                              |
| Privacy        | There are NO privacy implications. |
| Description    | The title of the CFLicense.        |

Table 7.1.19.3 Description of the "title" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the title attribute for the CFLicense class." title="title Attribute Description"}

#### 7.1.19.4 "description" Attribute Description

The description of the "description" attribute for the "CFLicense" class is given in Table 7.1.19.4.

| Descriptor     | Definition                                     |
|----------------|------------------------------------------------|
| Attribute Name | description                                    |
| Data Type      | String (Primitive-type)                        |
| Value Space    | See [Appendix A3.3](#AppA3.3).                 |
| Scope          | Local ("-")                                    |
| Multiplicity   | \[0..1\]                                       |
| Privacy        | There are NO privacy implications.             |
| Description    | A human readable description of the CFLicense. |

Table 7.1.19.4 Description of the "description" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFLicense class." title="description Attribute Description"}

#### 7.1.19.5 "licenseText" Attribute Description

The description of the "licenseText" attribute for the "CFLicense" class is given in Table 7.1.19.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | licenseText |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | Legal license text used by the organization to convey license permissions. This may include the actual license text, or a link to a web location containing the license as a document or as text. |

Table 7.1.19.5 Description of the "licenseText" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the licenseText attribute for the CFLicense class." title="licenseText Attribute Description"}

#### 7.1.19.6 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFLicense" class is given in Table 7.1.19.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.19.6 Description of the "lastChangeDateTime" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFLicense class." title="lastChangeDateTime Attribute Description"}

#### 7.1.19.7 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFLicense" class is given in Table 7.1.19.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFLicenseExtension](#Data_CFLicenseExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.19.7 Description of the "extensions" attribute for the "CFLicense" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFLicense class." title="extensions Attribute Description"}

### 7.1.20 CFLicenseExtension Class Description

The data model for the "CFLicenseExtension" class is shown in Figure 7.1.20 and the accompanying definition in Table 7.1.20.

![UML diagram of the CFLicenseExtension class.](files/figures/FigDataClass_DataModel_CFLicenseExtension.svg)

Figure 7.1.20 - CFLicenseExtension class definitions.

[TABLE]

Table 7.1.20 Description of the "CFLicenseExtension" class. {.classDescriptionTable summary="The description of the CFLicenseExtension class." title="CFLicenseExtension Class Description"}

#### 7.1.20.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFLicenseExtension" class is given in Table 7.1.20.1.

[TABLE]

Table 7.1.20.1 Description of the "extensions" attribute for the "CFLicenseExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFLicenseExtension class." title="extensions Attribute Description"}

### 7.1.21 CFPackage Class Description

The data model for the "CFPackage" class is shown in Figure 7.1.21 and the accompanying definition in Table 7.1.21.

![UML diagram of the CFPackage class.](files/figures/FigDataClass_DataModel_CFPackage.svg)

Figure 7.1.21 - CFPackage class definitions.

[TABLE]

Table 7.1.21 Description of the "CFPackage" class. {.classDescriptionTable summary="The description of the CFPackage class." title="CFPackage Class Description"}

#### 7.1.21.1 "CFDocument" Attribute Description

The description of the "CFDocument" attribute for the "CFPackage" class is given in Table 7.1.21.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFDocument |
| Data Type | [CFPckgDocument](#Data_CFPckgDocument) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | The root Competency Framework Document. There must be only one CFDocument. |

Table 7.1.21.1 Description of the "CFDocument" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the CFDocument attribute for the CFPackage class." title="CFDocument Attribute Description"}

#### 7.1.21.2 "CFItems" Attribute Description

The description of the "CFItems" attribute for the "CFPackage" class is given in Table 7.1.21.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFItems |
| Data Type | [CFPckgItem](#Data_CFPckgItem) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of Competency Framework Items that are a components (direct or indirect children) of the root Competency Framework Document. There must be at least one Competency Framework Item. |

Table 7.1.21.2 Description of the "CFItems" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the CFItems attribute for the CFPackage class." title="CFItems Attribute Description"}

#### 7.1.21.3 "CFAssociations" Attribute Description

The description of the "CFAssociations" attribute for the "CFPackage" class is given in Table 7.1.21.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFAssociations |
| Data Type | [CFPckgAssociation](#Data_CFPckgAssociation) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of Competency Framework Associations. This includes: the set of associations between the component CFItems and other CFItems; the set of associations between the root CFDocument and other CFDocuments. |

Table 7.1.21.3 Description of the "CFAssociations" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the CFAssociations attribute for the CFPackage class." title="CFAssociations Attribute Description"}

#### 7.1.21.4 "CFDefinitions" Attribute Description

The description of the "CFDefinitions" attribute for the "CFPackage" class is given in Table 7.1.21.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFDefinitions |
| Data Type | [CFDefinition](#Data_CFDefinition) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The Competency Framework Definitions for the CFDocument and the associated component CFItems. The definitions contains the corresponding set of: CFConcepts, CFSubjects, CFLicenses, CFItemTypes and CFAssociationGroupings. |

Table 7.1.21.4 Description of the "CFDefinitions" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the CFDefinitions attribute for the CFPackage class." title="CFDefinitions Attribute Description"}

#### 7.1.21.5 "CFRubrics" Attribute Description

The description of the "CFRubrics" attribute for the "CFPackage" class is given in Table 7.1.21.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFRubrics |
| Data Type | [CFRubric](#Data_CFRubric) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of Competency Framework CFRubrics including the associated CFRubricCriteria and CFRubrcCriterionLevels that are required to complete all of the information relevant to the parent CFRubric. |

Table 7.1.21.5 Description of the "CFRubrics" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the CFRubrics attribute for the CFPackage class." title="CFRubrics Attribute Description"}

#### 7.1.21.6 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFPackage" class is given in Table 7.1.21.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFPackageExtension](#Data_CFPackageExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.21.6 Description of the "extensions" attribute for the "CFPackage" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFPackage class." title="extensions Attribute Description"}

### 7.1.22 CFPackageExtension Class Description

The data model for the "CFPackageExtension" class is shown in Figure 7.1.22 and the accompanying definition in Table 7.1.22.

![UML diagram of the CFPackageExtension class.](files/figures/FigDataClass_DataModel_CFPackageExtension.svg)

Figure 7.1.22 - CFPackageExtension class definitions.

[TABLE]

Table 7.1.22 Description of the "CFPackageExtension" class. {.classDescriptionTable summary="The description of the CFPackageExtension class." title="CFPackageExtension Class Description"}

#### 7.1.22.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFPackageExtension" class is given in Table 7.1.22.1.

[TABLE]

Table 7.1.22.1 Description of the "extensions" attribute for the "CFPackageExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFPackageExtension class." title="extensions Attribute Description"}

### 7.1.23 CFPckgAssociation Class Description

The data model for the "CFPckgAssociation" class is shown in Figure 7.1.23 and the accompanying definition in Table 7.1.23.

![UML diagram of the CFPckgAssociation class.](files/figures/FigDataClass_DataModel_CFPckgAssociation.svg)

Figure 7.1.23 - CFPckgAssociation class definitions.

[TABLE]

Table 7.1.23 Description of the "CFPckgAssociation" class. {.classDescriptionTable summary="The description of the CFPckgAssociation class." title="CFPckgAssociation Class Description"}

#### 7.1.23.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFPckgAssociation" class is given in Table 7.1.23.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFAssociation. This is the primary way in which the exchange identification is achieved. |

Table 7.1.23.1 Description of the "identifier" attribute for the "CFPckgAssociation" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFPckgAssociation class." title="identifier Attribute Description"}

#### 7.1.23.2 "associationType" Attribute Description

The description of the "associationType" attribute for the "CFPckgAssociation" class is given in Table 7.1.23.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | associationType |
| Data Type | [CFAssociationTypeExtEnum](#Union_CFAssociationTypeExtEnum) |
| Value Space | Container \[ Union \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | The type of association. This uses an extensible enumerated vocabulary. Changed in CASE 1.1. |

Table 7.1.23.2 Description of the "associationType" attribute for the "CFPckgAssociation" class. {.attributeDescriptionTable summary="The description of the associationType attribute for the CFPckgAssociation class." title="associationType Attribute Description"}

#### 7.1.23.3 "sequenceNumber" Attribute Description

The description of the "sequenceNumber" attribute for the "CFPckgAssociation" class is given in Table 7.1.23.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | sequenceNumber |
| Data Type | Integer (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is used to order associated objects. Associations can be created through mapping rather than strict hierarchy. As such the presentation of the list cannot be ordered by the objects in the list. They may be different based on the parent being viewed. Use of this property for sequencing is preferred over the use of the 'listEnumeration' property in the CFPckgItem class. |

Table 7.1.23.3 Description of the "sequenceNumber" attribute for the "CFPckgAssociation" class. {.attributeDescriptionTable summary="The description of the sequenceNumber attribute for the CFPckgAssociation class." title="sequenceNumber Attribute Description"}

#### 7.1.23.4 "uri" Attribute Description

The description of the "uri" attribute for the "CFPckgAssociation" class is given in Table 7.1.23.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFAssociation using a network-resolvable URI. |

Table 7.1.23.4 Description of the "uri" attribute for the "CFPckgAssociation" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFPckgAssociation class." title="uri Attribute Description"}

#### 7.1.23.5 "originNodeURI" Attribute Description

The description of the "originNodeURI" attribute for the "CFPckgAssociation" class is given in Table 7.1.23.5.

| Descriptor     | Definition                                     |
|----------------|------------------------------------------------|
| Attribute Name | originNodeURI                                  |
| Data Type      | [LinkGenURI](#Data_LinkGenURI)                 |
| Value Space    | Container \[ Unordered \]                      |
| Scope          | Local ("-")                                    |
| Multiplicity   | \[1\]                                          |
| Privacy        | There are NO privacy implications.             |
| Description    | The resolvable URI for the origin node object. |

Table 7.1.23.5 Description of the "originNodeURI" attribute for the "CFPckgAssociation" class. {.attributeDescriptionTable summary="The description of the originNodeURI attribute for the CFPckgAssociation class." title="originNodeURI Attribute Description"}

#### 7.1.23.6 "destinationNodeURI" Attribute Description

The description of the "destinationNodeURI" attribute for the "CFPckgAssociation" class is given in Table 7.1.23.6.

| Descriptor     | Definition                                          |
|----------------|-----------------------------------------------------|
| Attribute Name | destinationNodeURI                                  |
| Data Type      | [LinkGenURI](#Data_LinkGenURI)                      |
| Value Space    | Container \[ Unordered \]                           |
| Scope          | Local ("-")                                         |
| Multiplicity   | \[1\]                                               |
| Privacy        | There are NO privacy implications.                  |
| Description    | The resolvable URI for the destination node object. |

Table 7.1.23.6 Description of the "destinationNodeURI" attribute for the "CFPckgAssociation" class. {.attributeDescriptionTable summary="The description of the destinationNodeURI attribute for the CFPckgAssociation class." title="destinationNodeURI Attribute Description"}

#### 7.1.23.7 "CFAssociationGroupingURI" Attribute Description

The description of the "CFAssociationGroupingURI" attribute for the "CFPckgAssociation" class is given in Table 7.1.23.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFAssociationGroupingURI |
| Data Type | [LinkURI](#Data_LinkURI) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The network resolvable URI for the link data relationship to a CFAssociationGrouping. |

Table 7.1.23.7 Description of the "CFAssociationGroupingURI" attribute for the "CFPckgAssociation" class. {.attributeDescriptionTable summary="The description of the CFAssociationGroupingURI attribute for the CFPckgAssociation class." title="CFAssociationGroupingURI Attribute Description"}

#### 7.1.23.8 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFPckgAssociation" class is given in Table 7.1.23.8.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.23.8 Description of the "lastChangeDateTime" attribute for the "CFPckgAssociation" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFPckgAssociation class." title="lastChangeDateTime Attribute Description"}

#### 7.1.23.9 "notes" Attribute Description

The description of the "notes" attribute for the "CFPckgAssociation" class is given in Table 7.1.23.9.

| Descriptor | Definition |
|----|----|
| Attribute Name | notes |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A new attribute added in Version 1.1. Information about the CFAssociation. |

Table 7.1.23.9 Description of the "notes" attribute for the "CFPckgAssociation" class. {.attributeDescriptionTable summary="The description of the notes attribute for the CFPckgAssociation class." title="notes Attribute Description"}

#### 7.1.23.10 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFPckgAssociation" class is given in Table 7.1.23.10.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFAssociationExtension](#Data_CFAssociationExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.23.10 Description of the "extensions" attribute for the "CFPckgAssociation" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFPckgAssociation class." title="extensions Attribute Description"}

### 7.1.24 CFPckgDocument Class Description

The data model for the "CFPckgDocument" class is shown in Figure 7.1.24 and the accompanying definition in Table 7.1.24.

![UML diagram of the CFPckgDocument class.](files/figures/FigDataClass_DataModel_CFPckgDocument.svg)

Figure 7.1.24 - CFPckgDocument class definitions.

[TABLE]

Table 7.1.24 Description of the "CFPckgDocument" class. {.classDescriptionTable summary="The description of the CFPckgDocument class." title="CFPckgDocument Class Description"}

#### 7.1.24.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFPckgDocument" class is given in Table 7.1.24.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFDocument. This is the primary way in which the exchange identification is achieved. |

Table 7.1.24.1 Description of the "identifier" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFPckgDocument class." title="identifier Attribute Description"}

#### 7.1.24.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFPckgDocument" class is given in Table 7.1.24.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFDocument using a network-resolvable URI. |

Table 7.1.24.2 Description of the "uri" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFPckgDocument class." title="uri Attribute Description"}

#### 7.1.24.3 "frameworkType" Attribute Description

The description of the "frameworkType" attribute for the "CFPckgDocument" class is given in Table 7.1.24.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | frameworkType |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in version 1.1. This attribute allows framework creators to indicate what type of framework this is, for example course codes. In CASE 1.1. the only predefined type of framework is 'CourseCodes'. Other standardized framework types will be defined. |

Table 7.1.24.3 Description of the "frameworkType" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the frameworkType attribute for the CFPckgDocument class." title="frameworkType Attribute Description"}

#### 7.1.24.4 "caseVersion" Attribute Description

The description of the "caseVersion" attribute for the "CFPckgDocument" class is given in Table 7.1.24.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | caseVersion |
| Data Type | [CaseVersionEnum](#Enumerated_CaseVersionEnum) |
| Value Space | Enumerated value set of: { 1.1 } |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in version 1.1. Denotes the version of the CFDocument. If present it MUST have a value of '1.1'. |

Table 7.1.24.4 Description of the "caseVersion" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the caseVersion attribute for the CFPckgDocument class." title="caseVersion Attribute Description"}

#### 7.1.24.5 "creator" Attribute Description

The description of the "creator" attribute for the "CFPckgDocument" class is given in Table 7.1.24.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | creator |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | The entity with authority that promulgates the competency framework. This is the entity that authorized or created the competency framework. It could be an education agency, higher education institution, professional body. It is the owner of the competency framework. |

Table 7.1.24.5 Description of the "creator" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the creator attribute for the CFPckgDocument class." title="creator Attribute Description"}

#### 7.1.24.6 "title" Attribute Description

The description of the "title" attribute for the "CFPckgDocument" class is given in Table 7.1.24.6.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | title                              |
| Data Type      | NormalizedString (Primitive-type)  |
| Value Space    | See [Appendix A3.3](#AppA3.3).     |
| Scope          | Local ("-")                        |
| Multiplicity   | \[1\]                              |
| Privacy        | There are NO privacy implications. |
| Description    | The title of the CFDocument.       |

Table 7.1.24.6 Description of the "title" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the title attribute for the CFPckgDocument class." title="title Attribute Description"}

#### 7.1.24.7 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFPckgDocument" class is given in Table 7.1.24.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.24.7 Description of the "lastChangeDateTime" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFPckgDocument class." title="lastChangeDateTime Attribute Description"}

#### 7.1.24.8 "officialSourceURL" Attribute Description

The description of the "officialSourceURL" attribute for the "CFPckgDocument" class is given in Table 7.1.24.8.

| Descriptor | Definition |
|----|----|
| Attribute Name | officialSourceURL |
| Data Type | [URL](#Derived_URL) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The URL link to the formal citation of the original achievement standards document created for humans. |

Table 7.1.24.8 Description of the "officialSourceURL" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the officialSourceURL attribute for the CFPckgDocument class." title="officialSourceURL Attribute Description"}

#### 7.1.24.9 "publisher" Attribute Description

The description of the "publisher" attribute for the "CFPckgDocument" class is given in Table 7.1.24.9.

| Descriptor | Definition |
|----|----|
| Attribute Name | publisher |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The entity responsible for making the learning standards document available. |

Table 7.1.24.9 Description of the "publisher" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the publisher attribute for the CFPckgDocument class." title="publisher Attribute Description"}

#### 7.1.24.10 "description" Attribute Description

The description of the "description" attribute for the "CFPckgDocument" class is given in Table 7.1.24.10.

| Descriptor | Definition |
|----|----|
| Attribute Name | description |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A human readable description of the CFDocument. In Version 1.1 the data-type has been changed from NormalizedString. |

Table 7.1.24.10 Description of the "description" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFPckgDocument class." title="description Attribute Description"}

#### 7.1.24.11 "subject" Attribute Description

The description of the "subject" attribute for the "CFPckgDocument" class is given in Table 7.1.24.11.

| Descriptor | Definition |
|----|----|
| Attribute Name | subject |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The topic or academic subject of the Document (this should use some appropriate K-12, HE, etc. based vocabulary). |

Table 7.1.24.11 Description of the "subject" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the subject attribute for the CFPckgDocument class." title="subject Attribute Description"}

#### 7.1.24.12 "subjectURI" Attribute Description

The description of the "subjectURI" attribute for the "CFPckgDocument" class is given in Table 7.1.24.12.

| Descriptor | Definition |
|----|----|
| Attribute Name | subjectURI |
| Data Type | [LinkURI](#Data_LinkURI) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | A set of Link URIs denoting the set of subjects for the document as designated by the promulgating agency. |

Table 7.1.24.12 Description of the "subjectURI" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the subjectURI attribute for the CFPckgDocument class." title="subjectURI Attribute Description"}

#### 7.1.24.13 "language" Attribute Description

The description of the "language" attribute for the "CFPckgDocument" class is given in Table 7.1.24.13.

| Descriptor | Definition |
|----|----|
| Attribute Name | language |
| Data Type | Language (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The default language of the text used for the content in the learning standard document (use ISO 639-2 \[ISO 639\]). |

Table 7.1.24.13 Description of the "language" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the language attribute for the CFPckgDocument class." title="language Attribute Description"}

#### 7.1.24.14 "version" Attribute Description

The description of the "version" attribute for the "CFPckgDocument" class is given in Table 7.1.24.14.

| Descriptor | Definition |
|----|----|
| Attribute Name | version |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | Defines the revision of the document (the nature of this versioning is an implementation issue). |

Table 7.1.24.14 Description of the "version" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the version attribute for the CFPckgDocument class." title="version Attribute Description"}

#### 7.1.24.15 "adoptionStatus" Attribute Description

The description of the "adoptionStatus" attribute for the "CFPckgDocument" class is given in Table 7.1.24.15.

| Descriptor     | Definition                              |
|----------------|-----------------------------------------|
| Attribute Name | adoptionStatus                          |
| Data Type      | NormalizedString (Primitive-type)       |
| Value Space    | See [Appendix A3.3](#AppA3.3).          |
| Scope          | Local ("-")                             |
| Multiplicity   | \[0..1\]                                |
| Privacy        | There are NO privacy implications.      |
| Description    | The publication status of the document. |

Table 7.1.24.15 Description of the "adoptionStatus" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the adoptionStatus attribute for the CFPckgDocument class." title="adoptionStatus Attribute Description"}

#### 7.1.24.16 "statusStartDate" Attribute Description

The description of the "statusStartDate" attribute for the "CFPckgDocument" class is given in Table 7.1.24.16.

| Descriptor     | Definition                              |
|----------------|-----------------------------------------|
| Attribute Name | statusStartDate                         |
| Data Type      | Date (Primitive-type)                   |
| Value Space    | See [Appendix A3.3](#AppA3.3).          |
| Scope          | Local ("-")                             |
| Multiplicity   | \[0..1\]                                |
| Privacy        | There are NO privacy implications.      |
| Description    | The date the CFDocument status started. |

Table 7.1.24.16 Description of the "statusStartDate" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the statusStartDate attribute for the CFPckgDocument class." title="statusStartDate Attribute Description"}

#### 7.1.24.17 "statusEndDate" Attribute Description

The description of the "statusEndDate" attribute for the "CFPckgDocument" class is given in Table 7.1.24.17.

| Descriptor | Definition |
|----|----|
| Attribute Name | statusEndDate |
| Data Type | Date (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The date the CFDocument status ended or changed to another status. |

Table 7.1.24.17 Description of the "statusEndDate" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the statusEndDate attribute for the CFPckgDocument class." title="statusEndDate Attribute Description"}

#### 7.1.24.18 "licenseURI" Attribute Description

The description of the "licenseURI" attribute for the "CFPckgDocument" class is given in Table 7.1.24.18.

| Descriptor | Definition |
|----|----|
| Attribute Name | licenseURI |
| Data Type | [LinkURI](#Data_LinkURI) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A link to a legal document controlling permission to do something with the standards document. |

Table 7.1.24.18 Description of the "licenseURI" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the licenseURI attribute for the CFPckgDocument class." title="licenseURI Attribute Description"}

#### 7.1.24.19 "notes" Attribute Description

The description of the "notes" attribute for the "CFPckgDocument" class is given in Table 7.1.24.19.

| Descriptor     | Definition                                            |
|----------------|-------------------------------------------------------|
| Attribute Name | notes                                                 |
| Data Type      | String (Primitive-type)                               |
| Value Space    | See [Appendix A3.3](#AppA3.3).                        |
| Scope          | Local ("-")                                           |
| Multiplicity   | \[0..1\]                                              |
| Privacy        | There are NO privacy implications.                    |
| Description    | Any text used to comment on the published CFDocument. |

Table 7.1.24.19 Description of the "notes" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the notes attribute for the CFPckgDocument class." title="notes Attribute Description"}

#### 7.1.24.20 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFPckgDocument" class is given in Table 7.1.24.20.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFDocumentExtension](#Data_CFDocumentExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.24.20 Description of the "extensions" attribute for the "CFPckgDocument" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFPckgDocument class." title="extensions Attribute Description"}

### 7.1.25 CFPckgItem Class Description

The data model for the "CFPckgItem" class is shown in Figure 7.1.25 and the accompanying definition in Table 7.1.25.

![UML diagram of the CFPckgItem class.](files/figures/FigDataClass_DataModel_CFPckgItem.svg)

Figure 7.1.25 - CFPckgItem class definitions.

[TABLE]

Table 7.1.25 Description of the "CFPckgItem" class. {.classDescriptionTable summary="The description of the CFPckgItem class." title="CFPckgItem Class Description"}

#### 7.1.25.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFPckgItem" class is given in Table 7.1.25.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFItem. This is the primary way in which the exchange identification is achieved. |

Table 7.1.25.1 Description of the "identifier" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFPckgItem class." title="identifier Attribute Description"}

#### 7.1.25.2 "fullStatement" Attribute Description

The description of the "fullStatement" attribute for the "CFPckgItem" class is given in Table 7.1.25.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | fullStatement |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | The text of the statement. The textual content that either describes a specific competency or describes a less granular group of competencies within the taxonomy of the standards document. In Version 1.1 the data-type was changed from NormalizedString. |

Table 7.1.25.2 Description of the "fullStatement" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the fullStatement attribute for the CFPckgItem class." title="fullStatement Attribute Description"}

#### 7.1.25.3 "alternativeLabel" Attribute Description

The description of the "alternativeLabel" attribute for the "CFPckgItem" class is given in Table 7.1.25.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | alternativeLabel |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | An alternate 'term' for Competency. Some institutions may want to render their achievements as outcomes, or objectives, etc. Semantically they are the same as Competencies, but diversity of terms is used. This allows for the flexibility for the institution to define their own term for 'Competency' and not being locked into it. |

Table 7.1.25.3 Description of the "alternativeLabel" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the alternativeLabel attribute for the CFPckgItem class." title="alternativeLabel Attribute Description"}

#### 7.1.25.4 "CFItemType" Attribute Description

The description of the "CFItemType" attribute for the "CFPckgItem" class is given in Table 7.1.25.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFItemType |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The textual label identifying the class of the statement as designated by the promulgating body. |

Table 7.1.25.4 Description of the "CFItemType" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the CFItemType attribute for the CFPckgItem class." title="CFItemType Attribute Description"}

#### 7.1.25.5 "uri" Attribute Description

The description of the "uri" attribute for the "CFPckgItem" class is given in Table 7.1.25.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFItem using a network-resolvable URI. |

Table 7.1.25.5 Description of the "uri" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFPckgItem class." title="uri Attribute Description"}

#### 7.1.25.6 "humanCodingScheme" Attribute Description

The description of the "humanCodingScheme" attribute for the "CFPckgItem" class is given in Table 7.1.25.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | humanCodingScheme |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A human-referenceable code designated by the publisher to identify the item among learning standard items. |

Table 7.1.25.6 Description of the "humanCodingScheme" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the humanCodingScheme attribute for the CFPckgItem class." title="humanCodingScheme Attribute Description"}

#### 7.1.25.7 "listEnumeration" Attribute Description

The description of the "listEnumeration" attribute for the "CFPckgItem" class is given in Table 7.1.25.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | listEnumeration |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A set of one or more alphanumeric characters and/or symbol denoting the positioning of the statement being described in a sequential listing of statements. Use of the 'sequenceNumber' in the CFPckgAssociation class is preferred over the use of this property for sequencing. |

Table 7.1.25.7 Description of the "listEnumeration" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the listEnumeration attribute for the CFPckgItem class." title="listEnumeration Attribute Description"}

#### 7.1.25.8 "abbreviatedStatement" Attribute Description

The description of the "abbreviatedStatement" attribute for the "CFPckgItem" class is given in Table 7.1.25.8.

| Descriptor     | Definition                                    |
|----------------|-----------------------------------------------|
| Attribute Name | abbreviatedStatement                          |
| Data Type      | NormalizedString (Primitive-type)             |
| Value Space    | See [Appendix A3.3](#AppA3.3).                |
| Scope          | Local ("-")                                   |
| Multiplicity   | \[0..1\]                                      |
| Privacy        | There are NO privacy implications.            |
| Description    | An abbreviated version of the Full Statement. |

Table 7.1.25.8 Description of the "abbreviatedStatement" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the abbreviatedStatement attribute for the CFPckgItem class." title="abbreviatedStatement Attribute Description"}

#### 7.1.25.9 "conceptKeywords" Attribute Description

The description of the "conceptKeywords" attribute for the "CFPckgItem" class is given in Table 7.1.25.9.

| Descriptor | Definition |
|----|----|
| Attribute Name | conceptKeywords |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The significant topicality of the CFItem using free-text keywords and phrases. |

Table 7.1.25.9 Description of the "conceptKeywords" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the conceptKeywords attribute for the CFPckgItem class." title="conceptKeywords Attribute Description"}

#### 7.1.25.10 "conceptKeywordsURI" Attribute Description

The description of the "conceptKeywordsURI" attribute for the "CFPckgItem" class is given in Table 7.1.25.10.

| Descriptor | Definition |
|----|----|
| Attribute Name | conceptKeywordsURI |
| Data Type | [LinkURI](#Data_LinkURI) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The significant topicality of the CFItem using a controlled vocabulary maintained as linked data. |

Table 7.1.25.10 Description of the "conceptKeywordsURI" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the conceptKeywordsURI attribute for the CFPckgItem class." title="conceptKeywordsURI Attribute Description"}

#### 7.1.25.11 "notes" Attribute Description

The description of the "notes" attribute for the "CFPckgItem" class is given in Table 7.1.25.11.

| Descriptor     | Definition                                              |
|----------------|---------------------------------------------------------|
| Attribute Name | notes                                                   |
| Data Type      | String (Primitive-type)                                 |
| Value Space    | See [Appendix A3.3](#AppA3.3).                          |
| Scope          | Local ("-")                                             |
| Multiplicity   | \[0..1\]                                                |
| Privacy        | There are NO privacy implications.                      |
| Description    | Information about the derivation of a CFItem statement. |

Table 7.1.25.11 Description of the "notes" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the notes attribute for the CFPckgItem class." title="notes Attribute Description"}

#### 7.1.25.12 "subject" Attribute Description

The description of the "subject" attribute for the "CFPckgItem" class is given in Table 7.1.25.12.

| Descriptor | Definition |
|----|----|
| Attribute Name | subject |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | A new attribute added in Version 1.1. The topic or academic subject of the Item (this should use some appropriate K-12, HE, etc. based vocabulary). |

Table 7.1.25.12 Description of the "subject" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the subject attribute for the CFPckgItem class." title="subject Attribute Description"}

#### 7.1.25.13 "subjectURI" Attribute Description

The description of the "subjectURI" attribute for the "CFPckgItem" class is given in Table 7.1.25.13.

| Descriptor | Definition |
|----|----|
| Attribute Name | subjectURI |
| Data Type | [LinkURI](#Data_LinkURI) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | A new attribute added in Version 1.1. A set of Link URIs denoting the set of subjects for the Item as designated by the promulgating agency. |

Table 7.1.25.13 Description of the "subjectURI" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the subjectURI attribute for the CFPckgItem class." title="subjectURI Attribute Description"}

#### 7.1.25.14 "language" Attribute Description

The description of the "language" attribute for the "CFPckgItem" class is given in Table 7.1.25.14.

| Descriptor | Definition |
|----|----|
| Attribute Name | language |
| Data Type | Language (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The default language of the text used for the content in the learning standard document (use ISO 639-2 \[ISO 639\]). |

Table 7.1.25.14 Description of the "language" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the language attribute for the CFPckgItem class." title="language Attribute Description"}

#### 7.1.25.15 "educationLevel" Attribute Description

The description of the "educationLevel" attribute for the "CFPckgItem" class is given in Table 7.1.25.15.

| Descriptor | Definition |
|----|----|
| Attribute Name | educationLevel |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The education level, grade level or primary instructional level at which a CFItem is intended |

Table 7.1.25.15 Description of the "educationLevel" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the educationLevel attribute for the CFPckgItem class." title="educationLevel Attribute Description"}

#### 7.1.25.16 "CFItemTypeURI" Attribute Description

The description of the "CFItemTypeURI" attribute for the "CFPckgItem" class is given in Table 7.1.25.16.

| Descriptor     | Definition                                           |
|----------------|------------------------------------------------------|
| Attribute Name | CFItemTypeURI                                        |
| Data Type      | [LinkURI](#Data_LinkURI)                             |
| Value Space    | Container \[ Unordered \]                            |
| Scope          | Local ("-")                                          |
| Multiplicity   | \[0..1\]                                             |
| Privacy        | There are NO privacy implications.                   |
| Description    | This is the linked data location for the CFItemType. |

Table 7.1.25.16 Description of the "CFItemTypeURI" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the CFItemTypeURI attribute for the CFPckgItem class." title="CFItemTypeURI Attribute Description"}

#### 7.1.25.17 "licenseURI" Attribute Description

The description of the "licenseURI" attribute for the "CFPckgItem" class is given in Table 7.1.25.17.

| Descriptor | Definition |
|----|----|
| Attribute Name | licenseURI |
| Data Type | [LinkURI](#Data_LinkURI) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A link to a legal document controlling permission to do something with the CFItem. |

Table 7.1.25.17 Description of the "licenseURI" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the licenseURI attribute for the CFPckgItem class." title="licenseURI Attribute Description"}

#### 7.1.25.18 "statusStartDate" Attribute Description

The description of the "statusStartDate" attribute for the "CFPckgItem" class is given in Table 7.1.25.18.

| Descriptor     | Definition                          |
|----------------|-------------------------------------|
| Attribute Name | statusStartDate                     |
| Data Type      | Date (Primitive-type)               |
| Value Space    | See [Appendix A3.3](#AppA3.3).      |
| Scope          | Local ("-")                         |
| Multiplicity   | \[0..1\]                            |
| Privacy        | There are NO privacy implications.  |
| Description    | The date the CFItem status started. |

Table 7.1.25.18 Description of the "statusStartDate" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the statusStartDate attribute for the CFPckgItem class." title="statusStartDate Attribute Description"}

#### 7.1.25.19 "statusEndDate" Attribute Description

The description of the "statusEndDate" attribute for the "CFPckgItem" class is given in Table 7.1.25.19.

| Descriptor | Definition |
|----|----|
| Attribute Name | statusEndDate |
| Data Type | Date (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The date the CFItem status ended or changed to another status. |

Table 7.1.25.19 Description of the "statusEndDate" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the statusEndDate attribute for the CFPckgItem class." title="statusEndDate Attribute Description"}

#### 7.1.25.20 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFPckgItem" class is given in Table 7.1.25.20.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.25.20 Description of the "lastChangeDateTime" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFPckgItem class." title="lastChangeDateTime Attribute Description"}

#### 7.1.25.21 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFPckgItem" class is given in Table 7.1.25.21.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFItemExtension](#Data_CFItemExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.25.21 Description of the "extensions" attribute for the "CFPckgItem" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFPckgItem class." title="extensions Attribute Description"}

### 7.1.26 CFRubric Class Description

The data model for the "CFRubric" class is shown in Figure 7.1.26 and the accompanying definition in Table 7.1.26.

![UML diagram of the CFRubric class.](files/figures/FigDataClass_DataModel_CFRubric.svg)

Figure 7.1.26 - CFRubric class definitions.

[TABLE]

Table 7.1.26 Description of the "CFRubric" class. {.classDescriptionTable summary="The description of the CFRubric class." title="CFRubric Class Description"}

#### 7.1.26.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFRubric" class is given in Table 7.1.26.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFRubric. This is the primary way in which the exchange identification is achieved. |

Table 7.1.26.1 Description of the "identifier" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFRubric class." title="identifier Attribute Description"}

#### 7.1.26.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFRubric" class is given in Table 7.1.26.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFRubric using a network-resolvable URI. |

Table 7.1.26.2 Description of the "uri" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFRubric class." title="uri Attribute Description"}

#### 7.1.26.3 "title" Attribute Description

The description of the "title" attribute for the "CFRubric" class is given in Table 7.1.26.3.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | title                              |
| Data Type      | NormalizedString (Primitive-type)  |
| Value Space    | See [Appendix A3.3](#AppA3.3).     |
| Scope          | Local ("-")                        |
| Multiplicity   | \[0..1\]                           |
| Privacy        | There are NO privacy implications. |
| Description    | The title of the CFRubric.         |

Table 7.1.26.3 Description of the "title" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the title attribute for the CFRubric class." title="title Attribute Description"}

#### 7.1.26.4 "description" Attribute Description

The description of the "description" attribute for the "CFRubric" class is given in Table 7.1.26.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | description |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A human readable description of the CFRubric. In Version 1.1 the data-type for this attribute has been changed from NormalizedString. |

Table 7.1.26.4 Description of the "description" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFRubric class." title="description Attribute Description"}

#### 7.1.26.5 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFRubric" class is given in Table 7.1.26.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.26.5 Description of the "lastChangeDateTime" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFRubric class." title="lastChangeDateTime Attribute Description"}

#### 7.1.26.6 "CFRubricCriteria" Attribute Description

The description of the "CFRubricCriteria" attribute for the "CFRubric" class is given in Table 7.1.26.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFRubricCriteria |
| Data Type | [CFRubricCriterion](#Data_CFRubricCriterion) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of CFRubricCriterion that are required to complete the definition of the parent CFRubric. |

Table 7.1.26.6 Description of the "CFRubricCriteria" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the CFRubricCriteria attribute for the CFRubric class." title="CFRubricCriteria Attribute Description"}

#### 7.1.26.7 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFRubric" class is given in Table 7.1.26.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFRubricExtension](#Data_CFRubricExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.26.7 Description of the "extensions" attribute for the "CFRubric" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFRubric class." title="extensions Attribute Description"}

### 7.1.27 CFRubricCriterion Class Description

The data model for the "CFRubricCriterion" class is shown in Figure 7.1.27 and the accompanying definition in Table 7.1.27.

![UML diagram of the CFRubricCriterion class.](files/figures/FigDataClass_DataModel_CFRubricCriterion.svg)

Figure 7.1.27 - CFRubricCriterion class definitions.

[TABLE]

Table 7.1.27 Description of the "CFRubricCriterion" class. {.classDescriptionTable summary="The description of the CFRubricCriterion class." title="CFRubricCriterion Class Description"}

#### 7.1.27.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFRubricCriterion. This is the primary way in which the exchange identification is achieved. |

Table 7.1.27.1 Description of the "identifier" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFRubricCriterion class." title="identifier Attribute Description"}

#### 7.1.27.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFRubricCriterion using a network-resolvable URI. |

Table 7.1.27.2 Description of the "uri" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFRubricCriterion class." title="uri Attribute Description"}

#### 7.1.27.3 "category" Attribute Description

The description of the "category" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | category |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A textual label for category by which CFRubricCriterion may be grouped. |

Table 7.1.27.3 Description of the "category" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the category attribute for the CFRubricCriterion class." title="category Attribute Description"}

#### 7.1.27.4 "description" Attribute Description

The description of the "description" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.4.

| Descriptor     | Definition                                             |
|----------------|--------------------------------------------------------|
| Attribute Name | description                                            |
| Data Type      | String (Primitive-type)                                |
| Value Space    | See [Appendix A3.3](#AppA3.3).                         |
| Scope          | Local ("-")                                            |
| Multiplicity   | \[0..1\]                                               |
| Privacy        | There are NO privacy implications.                     |
| Description    | A human readable description of the CFRubricCriterion. |

Table 7.1.27.4 Description of the "description" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFRubricCriterion class." title="description Attribute Description"}

#### 7.1.27.5 "CFItemURI" Attribute Description

The description of the "CFItemURI" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.5.

[TABLE]

Table 7.1.27.5 Description of the "CFItemURI" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the CFItemURI attribute for the CFRubricCriterion class." title="CFItemURI Attribute Description"}

#### 7.1.27.6 "weight" Attribute Description

The description of the "weight" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | weight |
| Data Type | Float (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A numeric weight assigned to this CFRubricCriterion, used for scored rubrics. |

Table 7.1.27.6 Description of the "weight" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the weight attribute for the CFRubricCriterion class." title="weight Attribute Description"}

#### 7.1.27.7 "position" Attribute Description

The description of the "position" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | position |
| Data Type | Integer (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A numeric value representing this criterion's position in the criteria list for this CFRubric. |

Table 7.1.27.7 Description of the "position" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the position attribute for the CFRubricCriterion class." title="position Attribute Description"}

#### 7.1.27.8 "rubricId" Attribute Description

The description of the "rubricId" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.8.

[TABLE]

Table 7.1.27.8 Description of the "rubricId" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the rubricId attribute for the CFRubricCriterion class." title="rubricId Attribute Description"}

#### 7.1.27.9 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.9.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.27.9 Description of the "lastChangeDateTime" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFRubricCriterion class." title="lastChangeDateTime Attribute Description"}

#### 7.1.27.10 "CFRubricCriterionLevels" Attribute Description

The description of the "CFRubricCriterionLevels" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.10.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFRubricCriterionLevels |
| Data Type | [CFRubricCriterionLevel](#Data_CFRubricCriterionLevel) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of CFRubricCriterionLevels that are required to complete the definition of the parent CFRubricCriterion. |

Table 7.1.27.10 Description of the "CFRubricCriterionLevels" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the CFRubricCriterionLevels attribute for the CFRubricCriterion class." title="CFRubricCriterionLevels Attribute Description"}

#### 7.1.27.11 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFRubricCriterion" class is given in Table 7.1.27.11.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFRubricCriterionExtension](#Data_CFRubricCriterionExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.27.11 Description of the "extensions" attribute for the "CFRubricCriterion" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFRubricCriterion class." title="extensions Attribute Description"}

### 7.1.28 CFRubricCriterionExtension Class Description

The data model for the "CFRubricCriterionExtension" class is shown in Figure 7.1.28 and the accompanying definition in Table 7.1.28.

![UML diagram of the CFRubricCriterionExtension class.](files/figures/FigDataClass_DataModel_CFRubricCriterionExtension.svg)

Figure 7.1.28 - CFRubricCriterionExtension class definitions.

[TABLE]

Table 7.1.28 Description of the "CFRubricCriterionExtension" class. {.classDescriptionTable summary="The description of the CFRubricCriterionExtension class." title="CFRubricCriterionExtension Class Description"}

#### 7.1.28.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFRubricCriterionExtension" class is given in Table 7.1.28.1.

[TABLE]

Table 7.1.28.1 Description of the "extensions" attribute for the "CFRubricCriterionExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFRubricCriterionExtension class." title="extensions Attribute Description"}

### 7.1.29 CFRubricCriterionLevel Class Description

The data model for the "CFRubricCriterionLevel" class is shown in Figure 7.1.29 and the accompanying definition in Table 7.1.29.

![UML diagram of the CFRubricCriterionLevel class.](files/figures/FigDataClass_DataModel_CFRubricCriterionLevel.svg)

Figure 7.1.29 - CFRubricCriterionLevel class definitions.

[TABLE]

Table 7.1.29 Description of the "CFRubricCriterionLevel" class. {.classDescriptionTable summary="The description of the CFRubricCriterionLevel class." title="CFRubricCriterionLevel Class Description"}

#### 7.1.29.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFRubricCriterionLevel" class is given in Table 7.1.29.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFRubricCriterionLevel. This is the primary way in which the exchange identification is achieved. |

Table 7.1.29.1 Description of the "identifier" attribute for the "CFRubricCriterionLevel" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFRubricCriterionLevel class." title="identifier Attribute Description"}

#### 7.1.29.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFRubricCriterionLevel" class is given in Table 7.1.29.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFRubricCriterionLevel using a network-resolvable URI. |

Table 7.1.29.2 Description of the "uri" attribute for the "CFRubricCriterionLevel" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFRubricCriterionLevel class." title="uri Attribute Description"}

#### 7.1.29.3 "description" Attribute Description

The description of the "description" attribute for the "CFRubricCriterionLevel" class is given in Table 7.1.29.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | description |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A human readable description of the CFRubricCriterionLevel. |

Table 7.1.29.3 Description of the "description" attribute for the "CFRubricCriterionLevel" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFRubricCriterionLevel class." title="description Attribute Description"}

#### 7.1.29.4 "quality" Attribute Description

The description of the "quality" attribute for the "CFRubricCriterionLevel" class is given in Table 7.1.29.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | quality |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A qualitative description of this degree of achievement used for column headers or row labels in tabular rubrics. |

Table 7.1.29.4 Description of the "quality" attribute for the "CFRubricCriterionLevel" class. {.attributeDescriptionTable summary="The description of the quality attribute for the CFRubricCriterionLevel class." title="quality Attribute Description"}

#### 7.1.29.5 "score" Attribute Description

The description of the "score" attribute for the "CFRubricCriterionLevel" class is given in Table 7.1.29.5.

| Descriptor     | Definition                                   |
|----------------|----------------------------------------------|
| Attribute Name | score                                        |
| Data Type      | Float (Primitive-type)                       |
| Value Space    | See [Appendix A3.3](#AppA3.3).               |
| Scope          | Local ("-")                                  |
| Multiplicity   | \[0..1\]                                     |
| Privacy        | There are NO privacy implications.           |
| Description    | The points awarded for achieving this level. |

Table 7.1.29.5 Description of the "score" attribute for the "CFRubricCriterionLevel" class. {.attributeDescriptionTable summary="The description of the score attribute for the CFRubricCriterionLevel class." title="score Attribute Description"}

#### 7.1.29.6 "feedback" Attribute Description

The description of the "feedback" attribute for the "CFRubricCriterionLevel" class is given in Table 7.1.29.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | feedback |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | Pre-defined feedback text to be relayed to the person or organization being evaluated. This may include guidance and suggestions for improvement or development. |

Table 7.1.29.6 Description of the "feedback" attribute for the "CFRubricCriterionLevel" class. {.attributeDescriptionTable summary="The description of the feedback attribute for the CFRubricCriterionLevel class." title="feedback Attribute Description"}

#### 7.1.29.7 "position" Attribute Description

The description of the "position" attribute for the "CFRubricCriterionLevel" class is given in Table 7.1.29.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | position |
| Data Type | Integer (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A numeric value representing the level's position in the list of levels defined for the CFRubricCriterion. |

Table 7.1.29.7 Description of the "position" attribute for the "CFRubricCriterionLevel" class. {.attributeDescriptionTable summary="The description of the position attribute for the CFRubricCriterionLevel class." title="position Attribute Description"}

#### 7.1.29.8 "rubricCriterionId" Attribute Description

The description of the "rubricCriterionId" attribute for the "CFRubricCriterionLevel" class is given in Table 7.1.29.8.

[TABLE]

Table 7.1.29.8 Description of the "rubricCriterionId" attribute for the "CFRubricCriterionLevel" class. {.attributeDescriptionTable summary="The description of the rubricCriterionId attribute for the CFRubricCriterionLevel class." title="rubricCriterionId Attribute Description"}

#### 7.1.29.9 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFRubricCriterionLevel" class is given in Table 7.1.29.9.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.29.9 Description of the "lastChangeDateTime" attribute for the "CFRubricCriterionLevel" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFRubricCriterionLevel class." title="lastChangeDateTime Attribute Description"}

#### 7.1.29.10 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFRubricCriterionLevel" class is given in Table 7.1.29.10.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFRubricCriterionLevelExtension](#Data_CFRubricCriterionLevelExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.29.10 Description of the "extensions" attribute for the "CFRubricCriterionLevel" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFRubricCriterionLevel class." title="extensions Attribute Description"}

### 7.1.30 CFRubricCriterionLevelExtension Class Description

The data model for the "CFRubricCriterionLevelExtension" class is shown in Figure 7.1.30 and the accompanying definition in Table 7.1.30.

![UML diagram of the CFRubricCriterionLevelExtension class.](files/figures/FigDataClass_DataModel_CFRubricCriterionLevelExtension.svg)

Figure 7.1.30 - CFRubricCriterionLevelExtension class definitions.

[TABLE]

Table 7.1.30 Description of the "CFRubricCriterionLevelExtension" class. {.classDescriptionTable summary="The description of the CFRubricCriterionLevelExtension class." title="CFRubricCriterionLevelExtension Class Description"}

#### 7.1.30.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFRubricCriterionLevelExtension" class is given in Table 7.1.30.1.

[TABLE]

Table 7.1.30.1 Description of the "extensions" attribute for the "CFRubricCriterionLevelExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFRubricCriterionLevelExtension class." title="extensions Attribute Description"}

### 7.1.31 CFRubricExtension Class Description

The data model for the "CFRubricExtension" class is shown in Figure 7.1.31 and the accompanying definition in Table 7.1.31.

![UML diagram of the CFRubricExtension class.](files/figures/FigDataClass_DataModel_CFRubricExtension.svg)

Figure 7.1.31 - CFRubricExtension class definitions.

[TABLE]

Table 7.1.31 Description of the "CFRubricExtension" class. {.classDescriptionTable summary="The description of the CFRubricExtension class." title="CFRubricExtension Class Description"}

#### 7.1.31.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFRubricExtension" class is given in Table 7.1.31.1.

[TABLE]

Table 7.1.31.1 Description of the "extensions" attribute for the "CFRubricExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFRubricExtension class." title="extensions Attribute Description"}

### 7.1.32 CFSubject Class Description

The data model for the "CFSubject" class is shown in Figure 7.1.32 and the accompanying definition in Table 7.1.32.

![UML diagram of the CFSubject class.](files/figures/FigDataClass_DataModel_CFSubject.svg)

Figure 7.1.32 - CFSubject class definitions.

[TABLE]

Table 7.1.32 Description of the "CFSubject" class. {.classDescriptionTable summary="The description of the CFSubject class." title="CFSubject Class Description"}

#### 7.1.32.1 "identifier" Attribute Description

The description of the "identifier" attribute for the "CFSubject" class is given in Table 7.1.32.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier for the CFSubject. This is the primary way in which the exchange identification is achieved. |

Table 7.1.32.1 Description of the "identifier" attribute for the "CFSubject" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the CFSubject class." title="identifier Attribute Description"}

#### 7.1.32.2 "uri" Attribute Description

The description of the "uri" attribute for the "CFSubject" class is given in Table 7.1.32.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous reference to the CFSubject using a network-resolvable URI. |

Table 7.1.32.2 Description of the "uri" attribute for the "CFSubject" class. {.attributeDescriptionTable summary="The description of the uri attribute for the CFSubject class." title="uri Attribute Description"}

#### 7.1.32.3 "title" Attribute Description

The description of the "title" attribute for the "CFSubject" class is given in Table 7.1.32.3.

| Descriptor     | Definition                         |
|----------------|------------------------------------|
| Attribute Name | title                              |
| Data Type      | NormalizedString (Primitive-type)  |
| Value Space    | See [Appendix A3.3](#AppA3.3).     |
| Scope          | Local ("-")                        |
| Multiplicity   | \[1\]                              |
| Privacy        | There are NO privacy implications. |
| Description    | The title of the CFSubject.        |

Table 7.1.32.3 Description of the "title" attribute for the "CFSubject" class. {.attributeDescriptionTable summary="The description of the title attribute for the CFSubject class." title="title Attribute Description"}

#### 7.1.32.4 "hierarchyCode" Attribute Description

The description of the "hierarchyCode" attribute for the "CFSubject" class is given in Table 7.1.32.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | hierarchyCode |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A human-referenceable code designated by the publisher to identify the item in the hierarchy of the subjects. |

Table 7.1.32.4 Description of the "hierarchyCode" attribute for the "CFSubject" class. {.attributeDescriptionTable summary="The description of the hierarchyCode attribute for the CFSubject class." title="hierarchyCode Attribute Description"}

#### 7.1.32.5 "description" Attribute Description

The description of the "description" attribute for the "CFSubject" class is given in Table 7.1.32.5.

| Descriptor     | Definition                                     |
|----------------|------------------------------------------------|
| Attribute Name | description                                    |
| Data Type      | String (Primitive-type)                        |
| Value Space    | See [Appendix A3.3](#AppA3.3).                 |
| Scope          | Local ("-")                                    |
| Multiplicity   | \[0..1\]                                       |
| Privacy        | There are NO privacy implications.             |
| Description    | A human readable description of the CFSubject. |

Table 7.1.32.5 Description of the "description" attribute for the "CFSubject" class. {.attributeDescriptionTable summary="The description of the description attribute for the CFSubject class." title="description Attribute Description"}

#### 7.1.32.6 "lastChangeDateTime" Attribute Description

The description of the "lastChangeDateTime" attribute for the "CFSubject" class is given in Table 7.1.32.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | lastChangeDateTime |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A system generated timestamp of the most recent change to this record. This conforms to ISO 8601 dateTime definition [\[ISO 8601\]](#Ref_ISO8601). |

Table 7.1.32.6 Description of the "lastChangeDateTime" attribute for the "CFSubject" class. {.attributeDescriptionTable summary="The description of the lastChangeDateTime attribute for the CFSubject class." title="lastChangeDateTime Attribute Description"}

#### 7.1.32.7 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFSubject" class is given in Table 7.1.32.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | [CFSubjectExtension](#Data_CFSubjectExtension) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | This is a new attribute added in Version 1.1. This enables extension of this class. The actual extension mechanism is dependent upon the binding technology being used. |

Table 7.1.32.7 Description of the "extensions" attribute for the "CFSubject" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFSubject class." title="extensions Attribute Description"}

### 7.1.33 CFSubjectExtension Class Description

The data model for the "CFSubjectExtension" class is shown in Figure 7.1.33 and the accompanying definition in Table 7.1.33.

![UML diagram of the CFSubjectExtension class.](files/figures/FigDataClass_DataModel_CFSubjectExtension.svg)

Figure 7.1.33 - CFSubjectExtension class definitions.

[TABLE]

Table 7.1.33 Description of the "CFSubjectExtension" class. {.classDescriptionTable summary="The description of the CFSubjectExtension class." title="CFSubjectExtension Class Description"}

#### 7.1.33.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "CFSubjectExtension" class is given in Table 7.1.33.1.

[TABLE]

Table 7.1.33.1 Description of the "extensions" attribute for the "CFSubjectExtension" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the CFSubjectExtension class." title="extensions Attribute Description"}

### 7.1.34 CFSubjectSet Class Description

The data model for the "CFSubjectSet" class is shown in Figure 7.1.34 and the accompanying definition in Table 7.1.34.

![UML diagram of the CFSubjectSet class.](files/figures/FigDataClass_DataModel_CFSubjectSet.svg)

Figure 7.1.34 - CFSubjectSet class definitions.

[TABLE]

Table 7.1.34 Description of the "CFSubjectSet" class. {.classDescriptionTable summary="The description of the CFSubjectSet class." title="CFSubjectSet Class Description"}

#### 7.1.34.1 "CFSubjects" Attribute Description

The description of the "CFSubjects" attribute for the "CFSubjectSet" class is given in Table 7.1.34.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | CFSubjects |
| Data Type | [CFSubject](#Data_CFSubject) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Privacy | There are NO privacy implications. |
| Description | The set of CFSubjects. The relationship between the CFSubjects is determined by the 'hierarchyCode'. The first CFSubject is that which has been specified in the call. The other CFSubjects are the set of children as determined by their place in the 'hierarchyCode' of the CFSubject. |

Table 7.1.34.1 Description of the "CFSubjects" attribute for the "CFSubjectSet" class. {.attributeDescriptionTable summary="The description of the CFSubjects attribute for the CFSubjectSet class." title="CFSubjects Attribute Description"}

### 7.1.35 LinkGenURI Class Description

The data model for the "LinkGenURI" class is shown in Figure 7.1.35 and the accompanying definition in Table 7.1.35.

![UML diagram of the LinkGenURI class.](files/figures/FigDataClass_DataModel_LinkGenURI.svg)

Figure 7.1.35 - LinkGenURI class definitions.

[TABLE]

Table 7.1.35 Description of the "LinkGenURI" class. {.classDescriptionTable summary="The description of the LinkGenURI class." title="LinkGenURI Class Description"}

#### 7.1.35.1 "title" Attribute Description

The description of the "title" attribute for the "LinkGenURI" class is given in Table 7.1.35.1.

| Descriptor     | Definition                                        |
|----------------|---------------------------------------------------|
| Attribute Name | title                                             |
| Data Type      | NormalizedString (Primitive-type)                 |
| Value Space    | See [Appendix A3.3](#AppA3.3).                    |
| Scope          | Local ("-")                                       |
| Multiplicity   | \[1\]                                             |
| Privacy        | There are NO privacy implications.                |
| Description    | A human readable title for the associated object. |

Table 7.1.35.1 Description of the "title" attribute for the "LinkGenURI" class. {.attributeDescriptionTable summary="The description of the title attribute for the LinkGenURI class." title="title Attribute Description"}

#### 7.1.35.2 "identifier" Attribute Description

The description of the "identifier" attribute for the "LinkGenURI" class is given in Table 7.1.35.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier (this may or may not be a UUID) for the associated object. |

Table 7.1.35.2 Description of the "identifier" attribute for the "LinkGenURI" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the LinkGenURI class." title="identifier Attribute Description"}

#### 7.1.35.3 "uri" Attribute Description

The description of the "uri" attribute for the "LinkGenURI" class is given in Table 7.1.35.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A network-resolvable URI pointing to the authoritative reference for the associated object. |

Table 7.1.35.3 Description of the "uri" attribute for the "LinkGenURI" class. {.attributeDescriptionTable summary="The description of the uri attribute for the LinkGenURI class." title="uri Attribute Description"}

#### 7.1.35.4 "targetType" Attribute Description

The description of the "targetType" attribute for the "LinkGenURI" class is given in Table 7.1.35.4.

[TABLE]

Table 7.1.35.4 Description of the "targetType" attribute for the "LinkGenURI" class. {.attributeDescriptionTable summary="The description of the targetType attribute for the LinkGenURI class." title="targetType Attribute Description"}

### 7.1.36 LinkURI Class Description

The data model for the "LinkURI" class is shown in Figure 7.1.36 and the accompanying definition in Table 7.1.36.

![UML diagram of the LinkURI class.](files/figures/FigDataClass_DataModel_LinkURI.svg)

Figure 7.1.36 - LinkURI class definitions.

[TABLE]

Table 7.1.36 Description of the "LinkURI" class. {.classDescriptionTable summary="The description of the LinkURI class." title="LinkURI Class Description"}

#### 7.1.36.1 "title" Attribute Description

The description of the "title" attribute for the "LinkURI" class is given in Table 7.1.36.1.

| Descriptor     | Definition                                        |
|----------------|---------------------------------------------------|
| Attribute Name | title                                             |
| Data Type      | NormalizedString (Primitive-type)                 |
| Value Space    | See [Appendix A3.3](#AppA3.3).                    |
| Scope          | Local ("-")                                       |
| Multiplicity   | \[1\]                                             |
| Privacy        | There are NO privacy implications.                |
| Description    | A human readable title for the associated object. |

Table 7.1.36.1 Description of the "title" attribute for the "LinkURI" class. {.attributeDescriptionTable summary="The description of the title attribute for the LinkURI class." title="title Attribute Description"}

#### 7.1.36.2 "identifier" Attribute Description

The description of the "identifier" attribute for the "LinkURI" class is given in Table 7.1.36.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [UUID](#Derived_UUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | An unambiguous, synthetic, globally unique identifier (UUID) for the associated object. |

Table 7.1.36.2 Description of the "identifier" attribute for the "LinkURI" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the LinkURI class." title="identifier Attribute Description"}

#### 7.1.36.3 "uri" Attribute Description

The description of the "uri" attribute for the "LinkURI" class is given in Table 7.1.36.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | uri |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | A network-resolvable URI pointing to the authoritative reference for the associated object. |

Table 7.1.36.3 Description of the "uri" attribute for the "LinkURI" class. {.attributeDescriptionTable summary="The description of the uri attribute for the LinkURI class." title="uri Attribute Description"}

### 7.1.37 imsx_CodeMinor Class Description

The data model for the "imsx_CodeMinor" class is shown in Figure 7.1.37 and the accompanying definition in Table 7.1.37.

![UML diagram of the imsx_CodeMinor class.](files/figures/FigDataClass_DataModel_imsx_CodeMinor.svg)

Figure 7.1.37 - imsx_CodeMinor class definitions.

[TABLE]

Table 7.1.37 Description of the "imsx_CodeMinor" class. {.classDescriptionTable summary="The description of the imsx_CodeMinor class." title="imsx_CodeMinor Class Description"}

#### 7.1.37.1 "imsx_codeMinorField" Attribute Description

The description of the "imsx_codeMinorField" attribute for the "imsx_CodeMinor" class is given in Table 7.1.37.1.

| Descriptor     | Definition                                       |
|----------------|--------------------------------------------------|
| Attribute Name | imsx_codeMinorField                              |
| Data Type      | [imsx_CodeMinorField](#Data_imsx_CodeMinorField) |
| Value Space    | Container \[ Sequence \]                         |
| Scope          | Local ("-")                                      |
| Multiplicity   | \[1.. unbounded\]                                |
| Privacy        | There are NO privacy implications.               |
| Description    | Each reported code minor status code.            |

Table 7.1.37.1 Description of the "imsx_codeMinorField" attribute for the "imsx_CodeMinor" class. {.attributeDescriptionTable summary="The description of the imsx_codeMinorField attribute for the imsx_CodeMinor class." title="imsx_codeMinorField Attribute Description"}

### 7.1.38 imsx_CodeMinorField Class Description

The data model for the "imsx_CodeMinorField" class is shown in Figure 7.1.38 and the accompanying definition in Table 7.1.38.

![UML diagram of the imsx_CodeMinorField class.](files/figures/FigDataClass_DataModel_imsx_CodeMinorField.svg)

Figure 7.1.38 - imsx_CodeMinorField class definitions.

[TABLE]

Table 7.1.38 Description of the "imsx_CodeMinorField" class. {.classDescriptionTable summary="The description of the imsx_CodeMinorField class." title="imsx_CodeMinorField Class Description"}

#### 7.1.38.1 "imsx_codeMinorFieldName" Attribute Description

The description of the "imsx_codeMinorFieldName" attribute for the "imsx_CodeMinorField" class is given in Table 7.1.38.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_codeMinorFieldName |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | This should contain the identity of the system that has produced the code minor status code report. |

Table 7.1.38.1 Description of the "imsx_codeMinorFieldName" attribute for the "imsx_CodeMinorField" class. {.attributeDescriptionTable summary="The description of the imsx_codeMinorFieldName attribute for the imsx_CodeMinorField class." title="imsx_codeMinorFieldName Attribute Description"}

#### 7.1.38.2 "imsx_codeMinorFieldValue" Attribute Description

The description of the "imsx_codeMinorFieldValue" attribute for the "imsx_CodeMinorField" class is given in Table 7.1.38.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_codeMinorFieldValue |
| Data Type | [imsx_CodeMinorValueEnum](#Enumerated_imsx_CodeMinorValueEnum) |
| Value Space | Enumerated value set of: { fullsuccess \| invalid_sort_field \| invalid_selection_field \| forbidden \| unauthorised_request \| internal_server_error \| unknownobject \| server_busy \| invalid_uuid } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | The code minor status code (this is a value from the corresponding enumerated vocabulary). |

Table 7.1.38.2 Description of the "imsx_codeMinorFieldValue" attribute for the "imsx_CodeMinorField" class. {.attributeDescriptionTable summary="The description of the imsx_codeMinorFieldValue attribute for the imsx_CodeMinorField class." title="imsx_codeMinorFieldValue Attribute Description"}

### 7.1.39 imsx_StatusInfo Class Description

The data model for the "imsx_StatusInfo" class is shown in Figure 7.1.39 and the accompanying definition in Table 7.1.39.

![UML diagram of the imsx_StatusInfo class.](files/figures/FigDataClass_DataModel_imsx_StatusInfo.svg)

Figure 7.1.39 - imsx_StatusInfo class definitions.

[TABLE]

Table 7.1.39 Description of the "imsx_StatusInfo" class. {.classDescriptionTable summary="The description of the imsx_StatusInfo class." title="imsx_StatusInfo Class Description"}

#### 7.1.39.1 "imsx_codeMajor" Attribute Description

The description of the "imsx_codeMajor" attribute for the "imsx_StatusInfo" class is given in Table 7.1.39.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_codeMajor |
| Data Type | [imsx_CodeMajorEnum](#Enumerated_imsx_CodeMajorEnum) |
| Value Space | Enumerated value set of: { success \| processing \| failure \| unsupported } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | The code major value (from the corresponding enumerated vocabulary). See Appendix B for further information on the interpretation of this set of codes. |

Table 7.1.39.1 Description of the "imsx_codeMajor" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_codeMajor attribute for the imsx_StatusInfo class." title="imsx_codeMajor Attribute Description"}

#### 7.1.39.2 "imsx_severity" Attribute Description

The description of the "imsx_severity" attribute for the "imsx_StatusInfo" class is given in Table 7.1.39.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_severity |
| Data Type | [imsx_SeverityEnum](#Enumerated_imsx_SeverityEnum) |
| Value Space | Enumerated value set of: { status \| warning \| error } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Privacy | There are NO privacy implications. |
| Description | The severity value (from the corresponding enumerated vocabulary). See Appendix B for further information on the interpretation of this set of codes. |

Table 7.1.39.2 Description of the "imsx_severity" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_severity attribute for the imsx_StatusInfo class." title="imsx_severity Attribute Description"}

#### 7.1.39.3 "imsx_description" Attribute Description

The description of the "imsx_description" attribute for the "imsx_StatusInfo" class is given in Table 7.1.39.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_description |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | A human readable description supplied by the entity creating the status code information. |

Table 7.1.39.3 Description of the "imsx_description" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_description attribute for the imsx_StatusInfo class." title="imsx_description Attribute Description"}

#### 7.1.39.4 "imsx_codeMinor" Attribute Description

The description of the "imsx_codeMinor" attribute for the "imsx_StatusInfo" class is given in Table 7.1.39.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_codeMinor |
| Data Type | [imsx_CodeMinor](#Data_imsx_CodeMinor) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Privacy | There are NO privacy implications. |
| Description | The set of reported code minor status codes. See Appendix B for further information on the interpretation of this set of codes. |

Table 7.1.39.4 Description of the "imsx_codeMinor" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_codeMinor attribute for the imsx_StatusInfo class." title="imsx_codeMinor Attribute Description"}

## 7.2. Derived Class Descriptions

This Section is NORMATIVE.

All of the derived data classes used within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.2](#AppA3.2).

### 7.2.1 EnumExtString Class Description

The data model for the "EnumExtString" class is shown in Figure 7.2.1 and the accompanying definition in Table 7.2.1.

![UML diagram of the EnumExtString class.](files/figures/FigDerivedClass_DataModel_EnumExtString.svg)

Figure 7.2.1 - EnumExtString class definitions.

[TABLE]

Table 7.2.1 Description of the "EnumExtString" class. {.classDescriptionTable summary="The description of the EnumExtString class." title="EnumExtString Class Description"}

#### 7.2.1.1 "pattern" Attribute Description

The description of the "pattern" attribute for the "EnumExtString" class is given in Table 7.2.1.

[TABLE]

Table 7.2.1 Description of the "pattern" attribute for the "EnumExtString" class. {.attributeDescriptionTable summary="The description of the pattern attribute for the EnumExtString class." title="pattern Attribute Description"}

### 7.2.2 URL Class Description

The data model for the "URL" class is shown in Figure 7.2.2 and the accompanying definition in Table 7.2.2.

![UML diagram of the URL class.](files/figures/FigDerivedClass_DataModel_URL.svg)

Figure 7.2.2 - URL class definitions.

[TABLE]

Table 7.2.2 Description of the "URL" class. {.classDescriptionTable summary="The description of the URL class." title="URL Class Description"}

### 7.2.3 UUID Class Description

The data model for the "UUID" class is shown in Figure 7.2.3 and the accompanying definition in Table 7.2.3.

![UML diagram of the UUID class.](files/figures/FigDerivedClass_DataModel_UUID.svg)

Figure 7.2.3 - UUID class definitions.

[TABLE]

Table 7.2.3 Description of the "UUID" class. {.classDescriptionTable summary="The description of the UUID class." title="UUID Class Description"}

#### 7.2.3.1 "pattern" Attribute Description

The description of the "pattern" attribute for the "UUID" class is given in Table 7.2.3.

[TABLE]

Table 7.2.3 Description of the "pattern" attribute for the "UUID" class. {.attributeDescriptionTable summary="The description of the pattern attribute for the UUID class." title="pattern Attribute Description"}

## 7.3. Union Class Descriptions

The set of union classes used within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.2](#AppA3.2).

### 7.3.1 CFAssociationTypeExtEnum Class Description

The data model for the "CFAssociationTypeExtEnum" class is shown in Figure 7.3.1 and the accompanying definition in Table 7.3.1.

![UML diagram of the CFAssociationTypeExtEnum class.](files/figures/FigUnionClass_DataModel_CFAssociationTypeExtEnum.svg)

Figure 7.3.1 - CFAssociationTypeExtEnum class definitions.

[TABLE]

Table 7.3.1 Description of the "CFAssociationTypeExtEnum" class. {.classDescriptionTable summary="The description of the CFAssociationTypeExtEnum class." title="CFAssociationTypeExtEnum Class Description"}

### 7.3.2 TargetTypeExtEnum Class Description

The data model for the "TargetTypeExtEnum" class is shown in Figure 7.3.2 and the accompanying definition in Table 7.3.2.

![UML diagram of the TargetTypeExtEnum class.](files/figures/FigUnionClass_DataModel_TargetTypeExtEnum.svg)

Figure 7.3.2 - TargetTypeExtEnum class definitions.

[TABLE]

Table 7.3.2 Description of the "TargetTypeExtEnum" class. {.classDescriptionTable summary="The description of the TargetTypeExtEnum class." title="TargetTypeExtEnum Class Description"}

## 7.4. Enumerated Vocabulary Descriptions

This Section is NORMATIVE.

All of the enumerated vocabularies used within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.4](#AppA3.4).

### 7.4.1 CFAssociationTypeEnum Vocabulary Description

The enumerated set of values for the type of association between CFItems or between CFDocuments. Changed in CASE 1.1. The data model for the "CFAssociationTypeEnum" enumerated class is shown in Figure 7.4.1 and the accompanying vocabulary definition in Table 7.4.1.

![UML diagram of the CFAssociationTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_CFAssociationTypeEnum.svg)

Figure 7.4.1 - CFAssociationTypeEnum class definitions.

[TABLE]

Table 7.4.1 Description of the "CFAssociationTypeEnum" enumerated vocabulary terms. {.classDescriptionTable summary="The description of the CFAssociationTypeEnum enumerated class." title="CFAssociationTypeEnum Vocabulary Class Description"}

### 7.4.2 CaseVersionEnum Vocabulary Description

The set of values permitted to denote which version of the CASE specification is used to validate the content. The data model for the "CaseVersionEnum" enumerated class is shown in Figure 7.4.2 and the accompanying vocabulary definition in Table 7.4.2.

![UML diagram of the CaseVersionEnum class.](files/figures/FigEnumeratedClass_DataModel_CaseVersionEnum.svg)

Figure 7.4.2 - CaseVersionEnum class definitions.

[TABLE]

Table 7.4.2 Description of the "CaseVersionEnum" enumerated vocabulary terms. {.classDescriptionTable summary="The description of the CaseVersionEnum enumerated class." title="CaseVersionEnum Vocabulary Class Description"}

### 7.4.3 TargetTypeEnum Vocabulary Description

The set of permitted values for the type of target. The data model for the "TargetTypeEnum" enumerated class is shown in Figure 7.4.3 and the accompanying vocabulary definition in Table 7.4.3.

![UML diagram of the TargetTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_TargetTypeEnum.svg)

Figure 7.4.3 - TargetTypeEnum class definitions.

[TABLE]

Table 7.4.3 Description of the "TargetTypeEnum" enumerated vocabulary terms. {.classDescriptionTable summary="The description of the TargetTypeEnum enumerated class." title="TargetTypeEnum Vocabulary Class Description"}

### 7.4.4 imsx_CodeMajorEnum Vocabulary Description

This is the set of primary status report values i.e. the major code assigned to the status block. This is used in conjunction with the 'Severity' structure in the status object. See [Appendix B](#AppB) for further information on the interpretation of this set of codes. The data model for the "imsx_CodeMajorEnum" enumerated class is shown in Figure 7.4.4 and the accompanying vocabulary definition in Table 7.4.4.

![UML diagram of the imsx_CodeMajorEnum class.](files/figures/FigEnumeratedClass_DataModel_imsx_CodeMajorEnum.svg)

Figure 7.4.4 - imsx_CodeMajorEnum class definitions.

[TABLE]

Table 7.4.4 Description of the "imsx_CodeMajorEnum" enumerated vocabulary terms. {.classDescriptionTable summary="The description of the imsx_CodeMajorEnum enumerated class." title="imsx_CodeMajorEnum Vocabulary Class Description"}

### 7.4.5 imsx_CodeMinorValueEnum Vocabulary Description

This is the set of codeMinor status codes that are used to provide further insight into the completion status of the end-to-end transaction i.e. this should be used to provide more information than would be supplied be a HTTP code. See [Appendix B](#AppB) for further information on the interpretation of this set of codes. The data model for the "imsx_CodeMinorValueEnum" enumerated class is shown in Figure 7.4.5 and the accompanying vocabulary definition in Table 7.4.5.

![UML diagram of the imsx_CodeMinorValueEnum class.](files/figures/FigEnumeratedClass_DataModel_imsx_CodeMinorValueEnum.svg)

Figure 7.4.5 - imsx_CodeMinorValueEnum class definitions.

[TABLE]

Table 7.4.5 Description of the "imsx_CodeMinorValueEnum" enumerated vocabulary terms. {.classDescriptionTable summary="The description of the imsx_CodeMinorValueEnum enumerated class." title="imsx_CodeMinorValueEnum Vocabulary Class Description"}

### 7.4.6 imsx_SeverityEnum Vocabulary Description

This is the context for the status report values. This is used in conjunction with the 'CodeMajor' structure in the status object. See [Appendix B](#AppB) for further information on the interpretation of this set of codes. The data model for the "imsx_SeverityEnum" enumerated class is shown in Figure 7.4.6 and the accompanying vocabulary definition in Table 7.4.6.

![UML diagram of the imsx_SeverityEnum class.](files/figures/FigEnumeratedClass_DataModel_imsx_SeverityEnum.svg)

Figure 7.4.6 - imsx_SeverityEnum class definitions.

[TABLE]

Table 7.4.6 Description of the "imsx_SeverityEnum" enumerated vocabulary terms. {.classDescriptionTable summary="The description of the imsx_SeverityEnum enumerated class." title="imsx_SeverityEnum Vocabulary Class Description"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 8. Data Privacy Implications

This Section is NORMATIVE.

All of the privacy implications contained within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.8](#AppA3.8). All of the corresponding concepts and methods for these privacy annotations are defined in the 1EdTech Privacy Framework [\[PRIVACY-10\]](#Ref_PRIVACY-10).

There are no privacy implications when using this specification.

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 9. Link Data Definitions

This Section is NORMATIVE.

All of the link data for the relationships used within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.7](#AppA3.7).

## 9.1 CFDocument Link Data Description

The description for the "CFDocument" link data class is shown in Figure 9.1 and defined in Table 9.1.

![UML diagram of the CFDocument link data definition.](files/figures/FigLinkDataClass_CFDocument.svg)

Figure 9.1 - CFDocument link data definition.

[TABLE]

Table 9.1 Description of the "CFDocument" link data class. {.classDescriptionTable summary="The description of the CFDocument link data class." title="CFDocument Link Data Description"}

## 9.2 CFItem Link Data Description

The description for the "CFItem" link data class is shown in Figure 9.2 and defined in Table 9.2.

![UML diagram of the CFItem link data definition.](files/figures/FigLinkDataClass_CFItem.svg)

Figure 9.2 - CFItem link data definition.

[TABLE]

Table 9.2 Description of the "CFItem" link data class. {.classDescriptionTable summary="The description of the CFItem link data class." title="CFItem Link Data Description"}

## 9.3 CFPackage Link Data Description

The description for the "CFPackage" link data class is shown in Figure 9.3 and defined in Table 9.3.

![UML diagram of the CFPackage link data definition.](files/figures/FigLinkDataClass_CFPackage.svg)

Figure 9.3 - CFPackage link data definition.

[TABLE]

Table 9.3 Description of the "CFPackage" link data class. {.classDescriptionTable summary="The description of the CFPackage link data class." title="CFPackage Link Data Description"}

## 9.4 CFRubric Link Data Description

The description for the "CFRubric" link data class is shown in Figure 9.4 and defined in Table 9.4.

![UML diagram of the CFRubric link data definition.](files/figures/FigLinkDataClass_CFRubric.svg)

Figure 9.4 - CFRubric link data definition.

[TABLE]

Table 9.4 Description of the "CFRubric" link data class. {.classDescriptionTable summary="The description of the CFRubric link data class." title="CFRubric Link Data Description"}

## 9.5 CFRubricCriterion Link Data Description

The description for the "CFRubricCriterion" link data class is shown in Figure 9.5 and defined in Table 9.5.

![UML diagram of the CFRubricCriterion link data definition.](files/figures/FigLinkDataClass_CFRubricCriterion.svg)

Figure 9.5 - CFRubricCriterion link data definition.

[TABLE]

Table 9.5 Description of the "CFRubricCriterion" link data class. {.classDescriptionTable summary="The description of the CFRubricCriterion link data class." title="CFRubricCriterion Link Data Description"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 10. Extending and Profiling the Service

This Section is NOT NORMATIVE.

## 10.1. Extending the Service

Proprietary extensions of the service are based upon two approaches:

- The extension of the data models being manipulated by the current set of operations;
- The inclusion of new operations to support new proprietary functionality.

It is NOT permitted to change the behavior of the current set of operations. Such changes MUST be supported by the creation of new operations.

### 10.1.1. Proprietary Operations

The definition of new operations should follow the same format as adopted herein. The new operations should be defined using a new interface type. Every operation must result in the return of a status code that describes the final state of the request on the target end system.

An example of creating such an extension is given in the accompanying Best Practices document [\[CASE-IMPL-11\]](#Ref_CASE-IMPL-11).

### 10.1.2. Proprietary Data Elements

It is recognized that implementers may wish to extend the specification. The preferred mechanism for doing this is for implementers to use an extension space within the OneRoster data model, and then set their parsers to read those extension attributes. Extensions are ONLY permitted using the 'extensions' attribute within each of the first class objects. The form of the extension is dependent on the binding technology. The extension points are within the following classes:

- CFAssociationGrouping
- CFConcept
- CFDefinition
- CFItemType
- CFLicense
- CFPackage
- CFPckgAssociation
- CFPckgDocument
- CFPckgItem
- CFRubric
- CFRubricCriterion
- CFRubricLevel
- CFSubject

## 10.2. Profiling the Service

This Service can be profiled. In general, Profiling is used to:

- Refine which Interfaces are used and which operations are supported for each Interface;
- Refine the data models by increasing the constraints on the base definitions.

Valid Profiles must be restrictive i.e. optional features can be removed or constraints increased but new features must not be added. A Profile of this service is made by annotating the UML supplied with the documentation for the specification.

It is strongly recommended that a profile of this specification is undertaken either by, or with the close support, of 1EdTech. However, no matter who is responsible for creating the profile artifacts (documents, OpenAPI files, XSDs, etc.), it is strongly recommended that the 1EdTech specification tools are used. This will ensure that the artifacts are consistent with the base specifications and that useful support documentation is automatically produced e.g. creation of a document that summarises the differences between the base specification and the profile. Organizations wishing to produce a profile of this specification should contact the 1EdTech VP of Operations at: <operations@1edtech.org>.

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# References

|  |  |
|----|----|
| \[BCP 47\] | Matching of Language Tags (RFC 4647) and Tags for Identifying Languages (RFC 5646), A.Phillips and M.Davis, Internet Engineering Task Force, September 2009, <https://www.rfc-editor.org/info/bcp47>. |
| \[CASE-BIND-11\] | 1EdTech Competencies and Academic Standards Exchange (CASE) 1.1 REST/JSON Binding Final Release 1.0 Document, P.Williams, S.Haught and C.Smythe, 1EdTech Consortium Inc., September 2024, <http://www.imsglobal.org/case/casev1p1/caseservicev1p1_restbindv1p0.html>. |
| \[CASE-CERT-11\] | 1EdTech Competencies and Academic Standards Exchange (CASE) 1.1 Conformance and Certification Final Release 1.0 Document, P.Williams, S.Haught and C.Smythe, 1EdTech Consortium Inc., September 2024, <http://www.imsglobal.org/case/casev1p1/caseservicev1p1_conformancev1p0.html>. |
| \[CASE-IMPL-11\] | 1EdTech Competencies and Academic Standards Exchange (CASE) 1.1 Best Practices and Implementation Guide Final Release 1.0 Document, P.Williams, S.Haught and C.Smythe, 1EdTech Consortium Inc., September 2024, <http://www.imsglobal.org/case/casev1p1/caseservicev1p1_bpigv1p0.html>. |
| \[I-BAT, 06\] | 1EdTech Binding Auto-generation Toolkit (I-BAT), C.Smythe, 1EdTech Consortium Inc., July 2006. |
| \[ISO 8601\] | ISO8601:2004 Data elements and interchange formats - Information interchange - Representation of dates and times, ISO, International Standards Organization (ISO), 2000. |
| \[Privacy, 24\] | 1EdTech Privacy Framework 1.0 Candidate Final 1.0, C.Smythe and J.McGhee, 1EdTech Consortium Inc., September 2024, <https://www.imsglobal.org/spec/privacy/v1p1/>. |
| \[RFC 2119\] | Key words for use in RFCs to Indicate Requirement Levels, S.Bradner, IETF (RFC 2119), March 1997, <https://tools.ietf.org/html/rfc2119.txt>. |
| \[RFC 3066\] | Tags for the Identification of Languages, H.Alvestrand, IETF (RFC 3066), January 2001, <https://tools.ietf.org/html/rfc3006.txt>. |
| \[Security, 21\] | 1EdTech Security Framework 1.1 Final Release 1.0, C.Smythe, N.Mills, C.Vervoort and M.Mckell, 1EdTech Consortium Inc., July 2021, <https://www.imsglobal.org/spec/security/v1p1/>. |
| \[VDEX, 04\] | 1EdTech Vocabulary Definition Exchange (VDEX) 1.0, A.Cooper, 1EdTech Consortium Inc., February 2004, <https://www.imsglobal.org/vdex/vdexv1p0/imsvdex_infov1p0.html>. |

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# Appendix A Modelling Concepts and Terms

## A1 Behavior Descriptions Explanations

This section is NOT NORMATIVE.

### A1.1 Service Model Diagrams

Table A1.1 provides the key to the descriptions of service model diagrams.

| Feature | Definition and Usage |
|----|----|
| Service Model Package | Each synchronous or asynchronous service model description is enclosed in a UML Package that has the stereotype of « serviceModel » under which is the name of the service being described. A service must have at least one Interface (the breakdown of the service into the component transactions is a design decision). |
| Interface Class | Each interface description is enclosed in a UML Package that has the stereotype of « Interface » under which is the name of the interface being described. An interface is a collection of operations that support a common set of transaction objectives. An interface must have at least one operation. An Interface class has no attributes. |
| Operation Description | The behaviors provided by an interface are defined by the set of operations. Each operation must have a unique name and is accompanied by the set of parameters that are sent to the service (in) and those returned by the service (out). An operation can also have a formal return parameter whose form and usage depends upon the actual binding realisation. The description may also include a stereotype for the identification of the nature operation e.g. read, create, etc. |

Table A1.1 The key to the descriptions of service model diagrams. {.attributeDescriptionTable summary="The key to the descriptions of the service model diagrams." title="The key to the service model diagrams"}

### A1.2 Operation Descriptions

Table A1.2 provides the key to the descriptions of the operation tables.

[TABLE]

Table A1.2 The key to the operation description tables. {.attributeDescriptionTable summary="The key to the descriptions operation description tables." title="The key to the operation description tables."}

## A2 Interface Descriptions Explanations

This section is NOT NORMATIVE.

### A2.1 Parameter Model Diagrams

Table A2.1 provides the key to the descriptions of parameter data model diagrams.

| Feature | Definition and Usage |
|----|----|
| Data Model Package | Each parameter data model description is enclosed in a UML Package that has the stereotype of « dataModel » under which is the name of the class being described. |
| DerivedType Class | This is a class that is identified by the stereotype « DerivedType » under which is the name of the data-type. A derived class is one that is derived either from another derived class or a PrimitiveType class. |
| Enumeration Class | This is a class that is identified by the stereotype « Enumeration » under which is the name of the enumeration data-type. The enumeration class consists of the list of tokens that are the permitted values of the assigned attribute. |
| Selection Class | This is a class that is identified by the stereotype « Selection » under which is the name of the data-type. The selection means that only one of the listed attributes make occur in an instance. If this is an abstract class then multiple iterations of the instance may occur and the multiplicity of the attribute defines the constraints on the number of times the attribute can occur in the full instance. |
| Sequence Class | This is a class that is identified by the stereotype « Sequence » under which is the name of the data-type. The sequence means that the listed attributes must occur only in the order of the attributes listed on the class. The associated multiplicity defines the number of times the attribute may occur consecutively in the instance. |
| Unordered Class | This is a class that is identified by the stereotype « Unordered » under which is the name of the data-type. The unordering means that the listed attributes may occur in any order but the associated multiplicity for the attribute must be followed (when binding to XML this requires the use of Schematron rules to enforce the multiplicity). |
| Attribute Description | Each class contains a set of attributes. Each attribute description consists of the scope, name, data-type and multiplicity (see [Appendix A2.3](#AppA2.3) for a more complete description). |
| Composition Arrow | This is an arrow with a filled diamond head to indicate that the child class is a composite structure of the parent class i.e. the child class only exists within the context of the parent class. This association allows complex structures to be constructed with common subcomponents. |

Table A2.1 The key to the descriptions of parameter model diagrams. {.attributeDescriptionTable summary="The key to the descriptions of the data model diagrams for the parameter definitions." title="The key to the parameter model diagrams"}

### A2.2 Class Descriptions

Table A2.2 provides the key to the descriptions of the parameter data class tables.

[TABLE]

Table A2.2 The key to the descriptions of the data class tables. {.classDescriptionTable summary="The key to the descriptions of the data class tables." title="The key to the descriptions of the data class tables"}

### A2.3 Attribute Descriptions

Table A2.3 provides the key to the descriptions of the data attributes for the data classes for the operation parameters.

[TABLE]

Table A2.3 The key to the descriptions of the data attribute tables. {.attributeDescriptionTable summary="The key to the descriptions of the data attribute tables." title="The key to the descriptions of the data attribute tables"}

## A3 Data Model Descriptions Explanations

This section is NOT NORMATIVE.

### A3.1 Data Model Diagrams

Table A3.1 provides the key to the descriptions of data model diagrams.

| Feature | Definition and Usage |
|----|----|
| Data Model Package | Each data model description is enclosed in a UML Package that has the stereotype of « dataModel » under which is the name of the data model diagram being described. Only one logical data model can be described. |
| DerivedType Class | This is a class that is identified by the stereotype « DerivedType » under which is the name of the data-type. A derived class is one that is derived either from another derived class or a PrimitiveType class. |
| Enumeration Class | This is a class that is identified by the stereotype « Enumeration » under which is the name of the enumeration data-type. The enumeration class consists of the list of tokens that are the permitted values of the assigned attribute. |
| Enumerated List Class | This is a class that is identified by the stereotype « EnumeratedList » under which is the name of the enumerated list data-type. The enumeration list class consists of the list of tokens that are the permitted values of the assigned attribute. A list of tokens is permitted using comma separation. |
| PrimitiveType Class | This is a class that is identified by the stereotype « PrimitiveType » under which is the name of the primitive data-type. A PrimitiveType is one of the many base data-types on which a data model can be built (see [Appendix A3.3](#AppA3.3) for the set of primitive types that are available). |
| Selection Class | This is a class that is identified by the stereotype « Selection » under which is the name of the data-type. The selection means that only one of the listed attributes make occur in an instance. If this is an abstract class then multiple iterations of the instance may occur and the multiplicity of the attribute defines the constraints on the number of times the attribute can occur in the full instance. If the stereotype and associated name of the class are in italics this denotes the class is abstract. |
| Sequence Class | This is a class that is identified by the stereotype « Sequence » under which is the name of the data-type. The sequence means that the listed attributes must occur only in the order of the attributes listed on the class. The associated multiplicity defines the number of times the attribute may occur consecutively in the instance. If the stereotype and associated name of the class are in italics this denotes the class is abstract. |
| Unordered Class | This is a class that is identified by the stereotype « Unordered » under which is the name of the data-type. The unordering means that the listed attributes may occur in any order but the associated multiplicity for the attribute must be followed (when binding to XML this requires the use of Schematron rules to enforce the multiplicity). If the stereotype and associated name of the class are in italics this denotes the class is abstract. |
| List Class | This is a class that is identified by the stereotype « List » under which is the name of the data-type. A list class is one in which the associated instance will consist of a list of objects that conform to the permitted data-types of the list (the superclasses for the list class). The terms in the list are separated by a space. |
| Union Class | This is a class that is identified by the stereotype « Union » under which is the name of the data-type. A union class is one in which the associated instance will consist of objects that conform to any of the permitted data-types of the union (the superclasses for the union class). |
| Characteristic Description | Many classes contain a set of characteristics (the set of characteristics are listed under the stereotype « Characteristics »). Each characteristic description consists of the scope, name, data-type and multiplicity (see [Appendix A3.3](#AppA3.3) for a more complete description). Note that when bound to XSD/XML, a characteristic is mapped to an XML attribute. |
| Attribute Description | Many classes contain a set of attributes (the set of attributes are listed under the stereotype « Attributes »). Each attribute description consists of the scope, name, data-type and multiplicity (see [Appendix A3.3](#AppA3.3) for a more complete description). Note when bound to XSD/XML, an attribute is mapped to an XML element. |
| Aggregation Arrow | This is an arrow with a white diamond head to indicate that the child class is an aggregate structure to the parent class i.e. the child class may exist without the context of the parent class. This association allows complex structures to be constructed with common subcomponents. |
| Composition Arrow | This is an arrow with a filled diamond head to indicate that the child class is a composite structure of the parent class i.e. the child class only exists within the context of the parent class. This association allows complex structures to be constructed with common subcomponents. |
| Generalization Arrow | This is an arrow with a white arrow head to indicate the class/superclass relationship. The arrow points in the direction of generality i.e. from the class to the super class. |

Table A3.1 The key to the descriptions of data model diagrams. {.classDescriptionTable summary="The key to the descriptions of the data model diagrams." title="The key to the data model diagrams"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

### A3.2 Class Descriptions

Table A3.2 provides the key to the descriptions of the data class tables.

[TABLE]

Table A3.2 The key to the descriptions of the data class tables. {.classDescriptionTable summary="The key to the descriptions of the data class tables." title="The key to the descriptions of the data class tables"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

### A3.3 Attribute and Characteristic Descriptions

Table A3.3 provides the key to the descriptions of the data attributes/characteristics for the data classes.

[TABLE]

Table A3.3 The key to the descriptions of the data attribute/characteristic tables. {.attributeDescriptionTable summary="The key to the descriptions of the data attribute/characteristic tables." title="The key to the descriptions of the data attribute tables"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

### A3.4 Enumerated Vocabulary Descriptions

Table A3.4 provides the key to the descriptions of the enumerated vocabulary classes. These are vocabularies that will be contained within the binding form itself. They are contained within a class that has a stereotype of either « Enumeration » or « EnumeratedList ».

| Category   | Definition                                             |
|------------|--------------------------------------------------------|
| Term       | The vocabulary token itself i.e. the vocabulary entry. |
| Definition | The meaning of the term and how it should be used.     |

Table A3.4 The key to the descriptions of the enumerated vocabulary tables. {.classDescriptionTable summary="The key to the descriptions of the enumerated vocabulary tables." title="The key to the descriptions of the enumerated vocabulary tables"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

### A3.5 External Vocabulary Descriptions

Table A3.5 provides the key to the descriptions of the external vocabulary classes. These are vocabularies that will be contained in some independent format e.g. using the 1EdTech VDEX [\[VDEX, 04\]](#Ref_VDEX04).

| Category | Definition |
|----|----|
| Term | The vocabulary token itself i.e. the vocabulary entry. |
| Definition | The meaning of the term and how it should be used. This consists of the "Caption" and "Description" of the vocabulary term. The caption is used to provide a human readable label for the term. |

Table A3.5 The key to the descriptions of the external vocabulary tables. {.classDescriptionTable summary="The key to the descriptions of the external vocabulary tables." title="The key to the descriptions of the external vocabulary tables"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

### A3.6 Import Class Descriptions

Table A3.6 provides the key to the descriptions of the import classes.

| Category | Definition |
|----|----|
| Import Class Name | The name of the class. |
| Parent Classes | The list of parent classes, and the associated children, that use this imported class. Each class and attribute name has a link to its corresponding tabular description in the information model. |
| Description | The description of how the class is used within the data model. |

Table A3.6 The key to the descriptions of the imported class tables. {.importDescriptionTable summary="The key to the descriptions of the imported class tables." title="The key to the descriptions of the imported class tables"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

### A3.7 Link Data Descriptions

Table A3.7 provides the key to the descriptions of the link data definitions.

[TABLE]

Table A3.7 The key to the descriptions of the link data tables. {.importDescriptionTable summary="The key to the descriptions of the link data tables." title="The key to the descriptions of the link data tables"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

### A3.8 Privacy Data Descriptions

Table A3.8 provides the key to the descriptions of the privacy data definitions.

[TABLE]

Table A3.8 The key to the descriptions of the privacy class tables. {.importDescriptionTable summary="The key to the descriptions of the privacy class tables." title="The key to the descriptions of the privacy class tables"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

### A3.9 Common Data Model Persistent Identifier Descriptions

Table A3.9 provides the key to the descriptions of the common data model persistent identifier definitions.

[TABLE]

Table A3.9 The key to the descriptions of the common data model persistent identifier tables. {.importDescriptionTable summary="The key to the descriptions of the common data model persistent identifier tables." title="The key to the descriptions of the common data model persistent identifier tables"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# Appendix B Service Status Codes

This Section is NORMATIVE

When a behavior-based 1EdTech service model is developed each operation is required to return status information. This status information provides contextual information about the completed success or otherwise of the operation. There are two types of status information that are available to the end-systems:

- Business transaction - these are the status reports that reflect the business logic of the transactions being exchanged by the end-systems. This status information will be contained within the message header under a specially defined data structure. The status information contained herein is also used to contain any error codes i.e. error reporting is handled as a subset of status information reporting;
- Messaging/Service Handler faults - this is the messaging/service handler fault codes that are reported by the underlying messaging and web service infrastructure and which are carried in the service message headers.

## B1 Definition of the Status Codes

The status information for the business transactions is carried in a single status information object that contains the following sub-structures:

- CodeMajor - the major code assigned to the status block (this is a fixed enumerated list). This is used in conjunction with the "Severity";
- Severity - the severity of the status report (this is a fixed enumerated list). This is used in conjunction with the "CodeMajor";
- CodeMinor - this is a detailed report code structure that is used to identify specific causes of failure. A set of codes can be defined for each transaction ([Appendix B1.3](#AppB1.3)).

The interpretation of the "CodeMajor/Severity" behavior matrix is summarized in Table B1.1.

| Severity | CodeMajor |  |  |  |
|----|----|----|----|----|
|  | "Success" | "Processing" | "Failure" | "Unsupported" |
| "Status" | The transaction request has been completed successfully. | The transaction request is being processed at the destination i.e. the request has been received and acknowledged. This combination is used in asynchronous services. | The transaction request has failed. The detailed reason will be reported in the accompanying "codeMinor" fields. | The destination service handler does not support the requested operation. This is the required default response for an unsupported operation by an implementation. |
| "Warning" | Some of the request has been completed successfully e.g. partial data storage, etc. | The request has been transmitted but acknowledgement of receipt at the destination has not been received. This combination is used in asynchronous services. | Not permitted. | Not permitted. |
| "Error" | Not permitted. | An error has been detected in the immediate transmission communications handler i.e. the message has not left the local end-system. | There has been a failure in the end-to-end system communications mechanism and so the request has not been delivered. | The destination service handler does not recognise the requested operation i.e. it is an unknown service extension. |

Table B1.1 Interpretation of the "CodeMajor/Severity" behavior matrix. {#TabStatusCodes_BehaviorMatrix .codeMajorSeverityMatrix summary="Details for the interpretation of the CodeMajor/Severity value matrix." title="Interpretation of the CodeMajor/Severity matrix."}

### B1.1 Definition of the "CodeMajor" Values

The set of codes used for the "codeMajor" status code field are defined in Table B1.2.

| Status Code | Description |
|----|----|
| success | Denotes that the request has been successfully completed. If the associated 'severity' value is 'warning' then the request has been partially successful i.e. best effort by the service provider. Other parts of the status information may provide more insight into a partial success response. |
| processing | Denotes that the request is being processed at the destination or there has been a local transmission failure. This value is used in asynchronous services. |
| failure | Denotes that the transaction request has failed. The detailed reason will be reported in the accompanying 'codeMinor' fields. |
| unsupported | Denotes that the service provider does not support the requested operation. This is the required default response for an unsupported operation by an implementation. |

Table B1.2 Definition of the "CodeMajor" status code values. {#TabStatusCodes_CodeMajor .statusCodeTable summary="Details about the status code values for the CodeMajor." title="Definition of the CodeMajor values."}

### B1.2 Definition of the "Severity" Values

The set of codes used for the "severity" status code field are defined in Table B1.3.

| Status Code | Description |
|----|----|
| status | The request has been completed and a response was received from the Service Provider. |
| warning | The request has only been partially completed. For an asynchronous service a further response should be expected. |
| error | A significant error has occurred in processing the request and so the request was not completed (the Service Provider may not even have received the request). |

Table B1.3 Definition of the "Severity" status code values. {#TabStatusCodes_Severity .statusCodeTable summary="Details about the status code values for the Severity." title="Definition of the Severity values."}

### B1.3 Definition of the "CodeMinor" Values

The set of codes used for the "codeMinor" status code field are defined in Table B1.4.

| Status Code | Description |
|----|----|
| createsuccess | The request has been fully and successfully implemented by the Service Provider. For a REST binding this will have an HTTP code of '201' for a successful 'PUT' request. |
| deletesuccess | The request has been fully and successfully implemented by the Service Provider. For a REST binding this will have an HTTP code of '204' for a successful 'DELETE' request. |
| forbidden | This is used to indicate that the server can be reached and process the request but refuses to take any further action. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '403'. |
| fullsuccess | The request has been fully and successfully implemented by the Service Provider. For a REST binding this will have an HTTP code of '200' for a successful 'GET' request; '201' for a successful 'PUT' request; '204' for a successful 'DELETE' request. |
| internal_server_error | This should be used only if there is catastrophic error and there is not a more appropriate code. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '500'. |
| invaliddata | This error condition may occur if a JSON request/response body contains well-formed (i.e. syntactically correct), but semantically erroneous, JSON instructions. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and a HTTP code of '422'. |
| invalid_filter_field | An invalid filter field was supplied and so the filtering was not possible. No data has been returned. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '400'. |
| invalid_selection_field | An invalid selection field was supplied and data filtering on the selection criteria was not possible. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '400'. |
| invalid_sort_field | An invalid sort field was supplied and sorting was not possible. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '400'. |
| invalid_uuid | An invalid UUID was supplied. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '404'. |
| readsuccess | The request has been fully and successfully implemented by the Service Provider. For a REST binding this will have an HTTP code of '200' for a successful 'GET' request. |
| replacesuccess | The request has been fully and successfully implemented by the Service Provider. For a REST binding this will have an HTTP code of '201' for a successful 'PUT' request. |
| server_busy | The server is receiving too many requests. Retry at a later time. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '429'. |
| unauthorised_request | The request was not correctly authorised. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '401'. |
| unknownobject | The supplied identifier is unknown in the Service Provider and so the object could not be changed. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '404'. |
| unsupported | Denotes that the service provider does not support the requested operation. This is the required default response for an unsupported operation by an implementation. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '405'. |

Table B1.4 Definition of the "CodeMinor" status code field values. {#TabStatusCodes_CodeMinor .statusCodeTable summary="Details about the status code values for the CodeMinor field." title="Definition of the CodeMinor field values"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# About this Document

[TABLE]

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

## List of Contributors

The following individuals contributed to the development of this document:

|  |  |
|----|----|
| Raymond Baranoski | Safari Montage (USA) |
| Radian Baskoro | PowerSchool (USA) |
| Diana Bidulescu | Houston ISD (USA) |
| Diego del Blanco | Unicon, Inc. (USA) |
| Jared Booth | HMH (USA) |
| Clyde Boyer | Trinity Education Group (USA) |
| Steve Buettner | Edina Public Schools (USA) |
| Heather Carle | Territorium (USA) |
| Christine Case | Trinity Education Group (USA) |
| Joseph Chapman | D2L (Canada) |
| Christian Clark | Southern New Hampshire University (USA) |
| Monica Dalvi | Amplify (USA) |
| Brandon Dorman | ACT (USA) |
| Davonne Eldridge | North Dakota Information Technology Deparment (USA) |
| Deb Everhart | Cengage (USA) |
| Jeramy Gatza | Florida Virtual School (USA) |
| Joe Green | Territoruim (USA) |
| Lori Griffin | SAFARI Montage (USA) |
| Bob Grogan | Elumen (USA) |
| Viktor Haag | Desire2Learn (Canada) |
| Jeroen Hamers | Kennisnet (Netherlands) |
| Susan Haught | 1EdTech Consortium (USA) |
| Joel Hernandez | Elumen (USA) |
| Ben Herndon | PowerSchool (USA) |
| Joshua Heyman | Southern New Hampshire Universtiy (USA) |
| Chris Houston | 1EdTech Consortium (USA) |
| Jamey Hynds | Katy ISD (USA) |
| Angela Ingram | GaDOE (USA) |
| Paul Katula | Maryland Department of Education (USA) |
| Lisa Keeter | Kentucky Department of Education (USA |
| Christophe Konstantinos | TAO Testing (USA) |
| Tracy Korsmo | North Dakota Department of Public Instruction (USA) |
| Brian Kubota | Pearson (USA) |

|                   |                                              |
|-------------------|----------------------------------------------|
| Andy Kuritizky    | Edmentum (USA)                               |
| Emma Lee          | University of Montana (USA)                  |
| Mark Leuba        | 1EdTech Consortium (USA)                     |
| Catherine London  | Southern New Hampshire University (USA)      |
| Lisa Mattson      | 1EdTech Consortium (USA)                     |
| David Mayes       | Gwinnett County Schools (USA)                |
| Michael Moore     | Desire2Learn (Canada)                        |
| Kristen Morton    | PowerSchool (USA)                            |
| Scott Murray      | PowerSchool (USA)                            |
| Henk Nijstad      | Kennisnet (Netherlands)                      |
| Hugh Norwood      | Trinity Education Group (USA)                |
| Keith Osburn      | Georgia Department of Education (USA)        |
| Robert Pangborn   | IBM (USA)                                    |
| Steve Polyak      | ACT (USA)                                    |
| Shana Rafalaski   | SAFARI Montage (USA)                         |
| Jennifer Reichlin | Pearson (USA)                                |
| Bob Schloss       | IBM (USA)                                    |
| McCall Smith      | Instructure (USA)                            |
| Colin Smythe      | 1EdTech Consortium (USA)                     |
| Wendy Stephens    | South Carolina Department of Education (USA) |
| Davant Stewart    | Houston ISD (USA)                            |
| Taryn Sullivan    | Google (USA)                                 |
| Stewart Sutton    | Dublin Core (USA)                            |
| Carrie Vail       | PowerSchool (USA)                            |
| Marcia van Oplo   | Kennisnet (Netherlands)                      |
| Michele Wagner    | Baltimore County Public Schools (USA)        |
| Brian Wales       | SAFARI Montage (USA)                         |
| Jennifer Whiting  | District School Board of Pasco County (USA)  |
| Pepper Williams   | Common Good Learning Tools (USA)             |
| Darcy Wither      | Desire2Learn (Canada)                        |
| Avi Yashchin      | IBM (USA)                                    |
| Luke Zenger       | Infinite Campus (USA)                        |

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

## Revision History

| Version No. | Release Date | Comments |
|----|----|----|
| Final Release 1.0 | 7th July, 2017 | The original Final Release. This declares the standard ready for public adoption. |
| Final Release 1.1 | 24th January, 2025 | This is the second release of this specification. A number of data model changes have been made. There are no changes to the service model i.e. the set of endpoints. |
|  |  |  |

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

1EdTech Consortium, Inc. ("1EdTech") is publishing the information contained in this document ("Specification") for purposes of scientific, experimental, and scholarly collaboration only.

1EdTech makes no warranty or representation regarding the accuracy or completeness of the Specification.

This material is provided on an "As Is" and "As Available" basis.

The Specification is at all times subject to change and revision without notice.

It is your sole responsibility to evaluate the usefulness, accuracy, and completeness of the Specification as it relates to you.

1EdTech would appreciate receiving your comments and suggestions.

Please contact 1EdTech through our website at <https://www.1edtech.org>.

Please refer to Document Name: 1EdTech Competencies and Academic Standards Exchange (CASE) Service 1.1

Date: 24th January, 2025

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------
