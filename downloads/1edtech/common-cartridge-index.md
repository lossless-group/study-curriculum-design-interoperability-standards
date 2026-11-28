---
title: "1EdTech Common Cartridge specification index"
source_url: https://www.imsglobal.org/cc/index.html
fetched: 2026-11-28
fetched_with: curl
publisher: 1EdTech Consortium
license_terms: "© 2001-2023 1EdTech Consortium Inc."
---

# 1EdTech Common Cartridge® Specification

 

## 1EdTech Thin Common Cartridge® Profile: Implementation Guide (for CC v1.2 & v1.3)

(replaces Thin CC v1.3)

1EdTech has released the Thin Common Cartridge Profile Implementation Guide for CC v1.2 and V1.2 Final Specification in May 2015. The Thin CC profile is a greatly reduced subset of the Full Common Cartridge Specification versions v1.2 and v1.3 and as such is simpler for developers to implement. Thin CC® only contains:

- Learning Tools Interoperability® Links

- Web Links

- Metadata  

  Further information and test cartridges, as well as, guidance and support on conformance and implementation is provided through the [Common Cartridge Alliance](/cc/alliance.html). Vendors are encouraged to support Thin CC, CC v1.3, CC v1.2, CC v1.1 and the import of CC v1.0 cartridges to leverage the large number of CC v1.0 cartridges already available. Feedback is welcome in the [1EdTech Public Forums](/forums/ims-glc-public-forums-and-resources/common-cartridge-public-forum).

  **[1EdTech Thin Common Cartridge® Profile for CC v1.2 & v1.3 Implementation Guide](/cc/CCv1p0thin/ims_thinCC_impl-v1p0.html)**

 

## Version 1.3 - Final Specification

1EdTech has released the Common Cartridge version 1.3 Final Specification in July 2013. The changes in the revised version updates include:

- Cartridge manifest metadata must refer to version ‘1.3.0’.

- New namespace locations for Content Packaging and LOM schemas.

- Cartridge, resource, and assessment item metadata now include the complete LOM set.

- LTI links can now include full LOM metadata and curriculum standards metadata.

- Addition of new resource types: ‘IWB®’ for interactive whiteboard files, ‘EPUB3’ for EPub 3 files, and ‘APIP®’ for Accessible Portable Item Protocol™.

- Support for an extensible list of resource types.

- Resource descriptor file XML can now be provided inline in the imsmanifest.

- More than one question bank is permitted.  In CC v1.2 and earlier, at most one question bank was allowed.

   

  Further information and test cartridges, as well as, guidance and support on conformance and implementation is provided through the [Common Cartridge Alliance](/cc/alliance.html). Vendors are encouraged to support CC v1.3, CC v1.2, CC v1.1 and the import of CC v1.0 cartridges to leverage the large number of CC v1.0 cartridges already available. Feedback is welcome in the [1EdTech Public Forums](/forums/ims-glc-public-forums-and-resources/common-cartridge-public-forum).

   

  Note that 1EdTech has a [Extension Registry](/cc/extensionregistry.cfm) which provides information about the current provisional extensions

   

  - [1EdTech Common Cartridge® v1.3 Overview](/cc/ccv1p3/imscc_Overview-v1p3.html)
  - [1EdTech Common Cartridge® v1.3 Implementation](/cc/ccv1p3/imscc_Implementation-v1p3.html) (updated June 2014)
  - [1EdTech Common Cartridge® v1.3 Conformance](/cc/ccv1p3/imscc_Conformance-v1p3.html)
  - [1EdTech Common Cartridge® v1.3 Usecases](/cc/ccv1p3/imscc_UseCases-v1p3.html)
  - [1EdTech Common Cartridge® v1.3 Appendices](/cc/ccv1p3/imscc_Appendices-v1p3.html)

   

  **Version 1.3 -Final Specification and Schemas- PDF**\
  [Download the PDF documents and schemas](/specificationdownload.cfm)

   

  |  |  |  |  |
  |----|----|----|----|
  | **Namespace** | **Path** |  |  |
  | /xsd/imsccv1p3/imscp_v1p1 | /profile/cc/ccv1p3/ccv1p3_imscp_v1p2_v1p0.xsd |  |  |
  | http://ltsc.ieee.org/xsd/imsccv1p3/LOM/manifest | /profile/cc/ccv1p3/LOM/ccv1p3_lommanifest_v1p0.xsd |  |  |
  | http://ltsc.ieee.org/xsd/imsccv1p3/LOM/resource | /profile/cc/ccv1p3/LOM/ccv1p3_lomresource_v1p0.xsd |  |  |
  | http://ltsc.ieee.org/xsd/imsccv1p3/LOM/imscclti | /profile/cc/ccv1p3/LOM/ccv1p3_lomccltilink_v1p0.xsd |  |  |
  | /xsd/ims_qtiasiv1p2 | /profile/cc/ccv1p3/ccv1p3_qtiasiv1p2p1_v1p0.xsd |  |  |
  | /xsd/imsccv1p3/imswl_v1p3 | /profile/cc/ccv1p3/ccv1p3_imswl_v1p3.xsd |  |  |
  | /xsd/imsccv1p3/imsdt_v1p3 | /profile/cc/ccv1p3/ccv1p3_imsdt_v1p3.xsd |  |  |
  | /xsd/imsccv1p3/imscsmd_v1p0 | /profile/cc/ccv1p3/ccv1p3_imscsmd_v1p0.xsd |  |  |
  | /xsd/imsccv1p3/imsccauth_v1p3 | /profile/cc/ccv1p3/ccv1p3_imsccauth_v1p3.xsd |  |  |
  | /xsd/imslticc_v1p3 | /xsd/lti/ltiv1p3/imslticc_v1p3.xsd |  |  |
  | /xsd/imsbasiclti_v1p0 | /xsd/lti/ltiv1p0/imsbasiclti_v1p0p1.xsd |  |  |
  | /xsd/imslticm_v1p0 | /xsd/lti/ltiv1p0/imslticm_v1p0.xsd |  |  |
  | /xsd/imslticp_v1p0 | /xsd/lti/ltiv1p0/imslticp_v1p0.xsd |  |  |
  | /xsd/imsccv1p3/imscp_extensionv1p2 | /profile/cc/ccv1p3/ccv1p3_cpextensionv1p2_v1p0.xsd |  |  |
  | CC Extension Resource Files |  |  |  |
  | /xsd/imscc_extensions/assignment | /profile/cc/cc_extensions/cc_extresource_assignmentv1p0_v1p0.xsd |  |  |
  | VDEX Files |  |  |  |
  | /xsd/imsvdex_v1p0 | /xsd/imsvdex_v1p0.xsd |  |  |
  | http://ltsc.ieee.org/xsd/LOM | /xsd/imsmd_loose_v1p3p2.xsd |  |  |

  ## Version 1.2 - Final Specification

  1EdTech has released the Common Cartridge version 1.2 Final Specification in October 2011. The changes in the revised version updates include:

   

  - Cartridge manifest metadata must refer to version ‘1.2.0’.
  - Cartridge, Resource, and Item metadata can now include curriculum standards.
  - Addition of another optional *intendeduse* attribute for Web Content Resources; initial attribute values introduced in CC v1.1 were: ‘*lessonplan’*, ‘*syllabus’* and * ‘unspecified’*.  Version 1.2 addes the value ‘assignment’.
  - New namespace locations for all schemas.
  - QTI items must include the cc_profile metadata.
  - QTI Fill-In-The_Blank response processing will allow OR in addition to AND and NOT.  This is not strictly something new, but rather OR was omitted incorrectly from CC v1.1.

   

  Further information and test cartridges, as well as, guidance and support on conformance and implementation is provided through the [Common Cartridge Alliance](/cc/alliance.html). Vendors are encouraged to support CC v1.2 and CC v1.2 and the import of CC v1.0 cartridges to leverage the large number of CC v1.0 cartridges already available. Feedback is welcome in the [1EdTech Public Forums](/forums/ims-glc-public-forums-and-resources/common-cartridge-public-forum).

   

  Note that 1EdTech has a [GUID Registry](/cc/guidregistry1.cfm) which allows for the registration of Curriculum Standard Provider information.

   

  - [1EdTech Common Cartridge® v1.2 Overview](/cc/ccv1p2/imscc_profilev1p2-Overview.html)
  - [1EdTech Common Cartridge® v1.2 Implementation](/cc/ccv1p2/imscc_profilev1p2-Implementation.html)
  - [1EdTech Common Cartridge® v1.2 Conformance](/cc/ccv1p2/imscc_profilev1p2-Conformance.html)
  - [1EdTech Common Cartridge® v1.2 Usecases](/cc/ccv1p2/imscc_profilev1p2-UseCases.html)
  - [1EdTech Common Cartridge® v1.2 Appendices](/cc/ccv1p2/imscc_profilev1p2-Appendices.html)

   

  **Version 1.2 -Final Specification and Schemas- PDF**\
  [Download the PDF documents and schemas](/specificationdownload.cfm)

   

  **Version 1.2 - Namespaces**

  |  |  |
  |----|----|
  | **Namespace** | **Path** |
  | /xsd/imsccv1p2/imscp_v1p1 | [/profile/cc/ccv1p2/ccv1p2_imscp_v1p2_v1p0.xsd](/sites/default/files/profile/cc/ccv1p2/ccv1p2_imscp_v1p2_v1p0.xsd) |
  | /xsd/imsccv1p2/imsccauth_v1p2 | [/profile/cc/ccv1p2/ccv1p2_imsccauth_v1p2.xsd](/sites/default/files/profile/cc/ccv1p2/ccv1p2_imsccauth_v1p2.xsd) |
  | http://ltsc.ieee.org/xsd/imsccv1p2/LOM/manifest | [/profile/cc/ccv1p2/LOM/ccv1p2_lommanifest_v1p0.xsd](/sites/default/files/profile/cc/ccv1p2/LOM/ccv1p2_lommanifest_v1p0.xsd) |
  | http://ltsc.ieee.org/xsd/imsccv1p2/LOM/resource | [/profile/cc/ccv1p2/LOM/ccv1p2_lomresource_v1p0.xsd](/sites/default/files/profile/cc/ccv1p2/LOM/ccv1p2_lomresource_v1p0.xsd) |
  | /xsd/ims_qtiasiv1p2 | [/profile/cc/ccv1p2/ccv1p2_qtiasiv1p2p1_v1p0.xsd](/sites/default/files/profile/cc/ccv1p2/ccv1p2_qtiasiv1p2p1_v1p0.xsd) |
  | /xsd/imsccv1p2/imswl_v1p2 | [/profile/cc/ccv1p2/ccv1p2_imswl_v1p2.xsd](/sites/default/files/profile/cc/ccv1p2/ccv1p2_imswl_v1p2.xsd) |
  | /xsd/imsccv1p2/imsdt_v1p2 | [/profile/cc/ccv1p2/ccv1p2_imsdt_v1p2.xsd](/sites/default/files/profile/cc/ccv1p2/ccv1p2_imsdt_v1p2.xsd) |
  | /xsd/imsccv1p2/imscsmd_v1p0 | [/profile/cc/ccv1p2/ccv1p2_imscsmd_v1p0.xsd](/sites/default/files/profile/cc/ccv1p2/ccv1p2_imscsmd_v1p0.xsd) |
  | /xsd/imslticc_v1p0 | [/xsd/lti/ltiv1p0/imslticc_v1p0p1.xsd](/sites/default/files/xsd/lti/ltiv1p0/imslticc_v1p0p1.xsd) |
  | /xsd/imslticp_v1p0 | [/xsd/lti/ltiv1p0/imslticp_v1p0p1.xsd](/sites/default/files/xsd/lti/ltiv1p0/imslticp_v1p0p1.xsd) |
  | /xsd/imslticm_v1p0 | [/xsd/lti/ltiv1p0/imslticm_v1p0.xsd](/sites/default/files/xsd/lti/ltiv1p0/imslticm_v1p0.xsd) |
  | /xsd/imsbasiclti_v1p0 | [/xsd/lti/ltiv1p0/imsbasiclti_v1p0p1.xsd](/sites/default/files/xsd/lti/ltiv1p0/imsbasiclti_v1p0p1.xsd) |

   

   

   

  ## Version 1.1 - Final Specification (revised May 10, 2011)

  1EdTech has released the Common Cartridge version 1.1 Final Specification in February 2011 and the revised version in May 2011. The changes in the revised version updates include:

  - Correction made to the path locations of the schema files. ( In appendices and Implementation Guide)

  Further information and test cartridges, as well as, guidance and support on conformance and implementation is provided through the [Common Cartridge Alliance](/cc/alliance.html). Vendors are encouraged to support CC v1.1 and the import of CC v1.0 cartridges to leverage the large number of CC v1.0 cartridges already available. Feedback is welcome in the [1EdTech Public Forums](/forums/ims-glc-public-forums-and-resources/common-cartridge-public-forum).

   

  - [1EdTech Common Cartridge® v1.1 Overview](/cc/ccv1p1/imscc_profilev1p1-Overview.html)
  - [1EdTech Common Cartridge® v1.1 Implementation](/cc/ccv1p1/imscc_profilev1p1-Implementation.html)
  - [1EdTech Common Cartridge® v1.1 Conformance](/cc/ccv1p1/imscc_profilev1p1-Conformance.html)
  - [1EdTech Common Cartridge® v1.1 Usecases](/cc/ccv1p1/imscc_profilev1p1-UseCases.html)
  - [1EdTech Common Cartridge® v1.1 Appendices](/cc/ccv1p1/imscc_profilev1p1-Appendices.html)

   

  **Version 1.1 -Final Specification and Schemas- PDF**\
  [Download the PDF documents and schemas](/specificationdownload.cfm)

  **Version 1.1 - Namespaces** (Updated 29 March 2011)

  |  |  |
  |----|----|
  | **Namespace** | **Path** |
  | /xsd/imsccv1p1/imscp_v1p1 | [/profile/cc/ccv1p1/ccv1p1_imscp_v1p2_v1p0.xsd](/sites/default/files/profile/cc/ccv1p1/ccv1p1_imscp_v1p2_v1p0.xsd) |
  | /xsd/imsccv1p1/imsccauth_v1p1 | [/profile/cc/ccv1p1/ccv1p1_imscp_v1p1_v1p0.xsd](/sites/default/files/profile/cc/ccv1p1/ccv1p1_imscp_v1p1_v1p0.xsd) |
  | http://ltsc.ieee.org/xsd/imsccv1p1/LOM/manifest | [/profile/cc/ccv1p1/LOM/ccv1p1_lommanifest_v1p0.xsd](/sites/default/files/profile/cc/ccv1p1/LOM/ccv1p1_lommanifest_v1p0.xsd) |
  | http://ltsc.ieee.org/xsd/imsccv1p1/LOM/resource | [/profile/cc/ccv1p1/LOM/ccv1p1_lomresource_v1p0.xsd](/sites/default/files/profile/cc/ccv1p1/LOM/ccv1p1_lomresource_v1p0.xsd) |
  | /xsd/ims_qtiasiv1p2 | [/profile/cc/ccv1p1/ccv1p1_qtiasiv1p2p1_v1p0.xsd](/sites/default/files/profile/cc/ccv1p1/ccv1p1_qtiasiv1p2p1_v1p0.xsd) |
  | /xsd/imsccv1p1/imswl_v1p1 | [/profile/cc/ccv1p1/ccv1p1_imswl_v1p1.xsd](/sites/default/files/profile/cc/ccv1p1/ccv1p1_imswl_v1p1.xsd) |
  | /xsd/imsccv1p1/imsdt_v1p1 | [/profile/cc/ccv1p1/ccv1p1_imsdt_v1p1.xsd](/sites/default/files/profile/cc/ccv1p1/ccv1p1_imsdt_v1p1.xsd) |

  ------------------------------------------------------------------------

  ## Version 1.0 - Final Specification

  - [1EdTech Common Cartridge® Profile v1](/cc/ccv1p0/imscc_profilev1p0.html)
  - [1EdTech Common Cartridge® Authorization Web Service](/cc/authv1p0/imscc_authv1p0.html)\
    \
     

  **Version 1.0 -Final Specification and Schemas- PDF**\
  [Download the PDF documents and schemas](/specificationdownload.cfm)

  **Version 1.0 - 1EdTech Common Cartridge WSDL**\
  [AuthorizationSyncSingle.wsdl](/sites/default/files/services/cc/wsdl/AuthorizationSyncSingle.wsdl)

  **Version 1.0 -1EdTech Common Cartridge Final Namespaces to Schema Locations**

  [TABLE]

   

   

 
