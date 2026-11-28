---
title: "1EdTech Common Cartridge v1.3 Conformance"
source_url: https://www.imsglobal.org/cc/ccv1p3/imscc_Conformance-v1p3.html
fetched: 2026-11-28
fetched_with: curl
publisher: 1EdTech Consortium
license_terms: "Copyright © 2008 - 2013 1EdTech Consortium.; IPR policy: imsipr_policyFinal.pdf"
---

- [1.1       Conformance Testing Process](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-1)
- [Bug/Issues with Certification Suite](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-2)
- [1.1.1           Requirements for CC v1.3 Conformance](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-7)
- [1.1.2           Cartridge Testing](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-8)
- [1.1.3           Read & Write Tools](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-9)
- [1.1.4           Write Only Tools](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-10)
- [1.1.5           Runner Tools](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-11)
- [1.1.6           Read Tools](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-12)
- [1.1.7           Read/Write and Read Tool Conformance Testing](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-13)
- [1.1.8           Further Guidance on Tool Conformance Testing](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-14)
- [1.1.9           Common Cartridge Conformance Mark](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-15)
- [1.2       Cartridge Compliance](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-3)
- [1.2.1           Cartridge Assessments & Question Banks](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-16)
- [1.2.2           Scope of Cartridge Tests](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-17)
- [1.2.3           Limitations of Cartridge Testing](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-18)
- [1.3       Tool Compliance](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-4)
- [1.3.1           CC Compliance](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-19)
- [1.3.2           CC Authorization](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-20)
- [1.3.3           Cartridge Assessments & Question Banks](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-21)
- [1.3.4           Basic LTI](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-22)
- [1.3.5           Reading or Runner Tool Testing](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-23)
- [1.4       Test Data Set](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-5)
- [List of Contributors](/cc/ccv1p3/imscc_Conformance-v1p3.html#toc-6)

1EdTech Final Release

 

![1EdTech Logo](/sites/default/files/imslogo.png)

1EdTech Common Cartridge Profile: Conformance

 

Version 1.3 Final Specification

 

Date Issued:            15 July 2013

Latest version:         [/cc/index.html](/cc/index.html)

 

**IPR and Distribution Notices**\
Recipients of this document are requested to submit, with their comments, notification of any relevant patent claims or other intellectual property rights of which they may be aware that might be infringed by any implementation of the specification set forth in this document, and to provide supporting documentation.

1EdTech takes no position regarding the validity or scope of any intellectual property or other rights that might be claimed to pertain to the implementation or use of the technology described in this document or the extent to which any license under such rights might or might not be available; neither does it represent that it has made any effort to identify any such rights. Information on 1EdTech’s procedures with respect to rights in 1EdTech specifications can be found at the 1EdTech Intellectual Property Rights web page: [/imsipr_policyFinal.pdf](/sites/default/files/imsipr_policyFinal.pdf) .

Copyright © 2008 - 2013 1EdTech Consortium. All Rights Reserved.

Use of this specification to develop products or services is governed by the license with 1EdTech found on the 1EdTech website: [/license.html](/license.html) .

Permission is granted to all parties to use excerpts from this document as needed in producing requests for proposals.

The limited permissions granted above are perpetual and will not be revoked by 1EdTech or its successors or assigns.

THIS SPECIFICATION IS BEING OFFERED WITHOUT ANY WARRANTY WHATSOEVER, AND IN PARTICULAR, ANY WARRANTY OF NONINFRINGEMENT IS EXPRESSLY DISCLAIMED. ANY USE OF THIS SPECIFICATION SHALL BE MADE ENTIRELY AT THE IMPLEMENTER'S OWN RISK, AND NEITHER THE CONSORTIUM, NOR ANY OF ITS MEMBERS OR SUBMITTERS, SHALL HAVE ANY LIABILITY WHATSOEVER TO ANY IMPLEMENTER OR THIRD PARTY FOR ANY DAMAGES OF ANY NATURE WHATSOEVER, DIRECTLY OR INDIRECTLY, ARISING FROM THE USE OF THIS SPECIFICATION.

For comments and feedback, join the discussion at: [Common Cartridge Public Forum](/forums/ims-glc-public-forums-and-resources/common-cartridge-public-forum).

 

**© 2013 1EdTech Consortium, Inc.**\
**All Rights Reserved.**

The 1EdTech Logo, Learning Tools Interoperability (LTI), and Question and Test Interoperability (QTI) are trademarks of the 1EdTech Consortium, Inc. in the United States and/or other countries.\
Document Name:  1EdTech Common Cartridge Profile: Conformance v1.3 Final Release – Date: 15 July 2013

\

 

# 1                  Conformance

The Common Cartridge (CC) schema which profiles the Content Packaging (CP) v1.2 schema and the schemas which profile CC usage of LOM Metadata v1.0 and Question and Test Interoperability™ (QTI) v1.2.1 have been defined using the 1EdTech SchemaProf tool v1.0. The tool produces a set of derived schemas, corresponding to the CC schema and its profiled auxiliary schemas, against which any cartridge must validate.

SchemaProf also allows the application of additional constraints which further constrain how CC may be used. These encompass:

1\)      Static constraints: The parameters (e.g., file names) are fixed in the profile\
(Example: imsmanifest.xml must exist at the root of the package).

2\)      Dynamic constraints: The parameters are taken from an instance document in the package (Example: href of a resource must point to a QTI file.

3\)      Conditional constraints: The constraint depends on a condition\
(Example: If parameter ‘contenttype’ is ‘question’ then attribute ‘href’ must point to a QTI file).

To be deemed to comply with the CC specification, cartridges must:

•       Successfully validate against the CC schema set.

•       Satisfy all of the additional constraints.

## 1.1       Conformance Testing Process

[Move to top](/cc/ccv1p3/imscc_Conformance-v1p3.html#table-of-contents)

1EdTech Common Cartridge conformance enables interoperability of the packaging and delivery of content. As the use of Common Cartridge grows in use as a way to facilitate the exchange of educational content, the need to both broaden and narrow the scope of the specification's functionality has arisen. This is why the Common Cartridge Accredited Profile Management Group (CCAPMG) revises the specification to include new features, such as Learning Tools Interoperability™ in CC v1.1, Curriculum standards in CC v1.2, and inline descriptor-file XML in CC v1.3.

While the specification's original developers decided on what they believed to be a minimum set of criteria that would enable interoperability between systems and content, in actual use the set of criteria needed may be in fact, less than what was described.  As more vendors and individuals are seeing the benefit of using Common Cartridge to package and exchange data, new tools are being developed which wish to make use of the Common Cartridge structure, but these tools may not have all the Common Cartridge functionality inherent in their tools. 

In 1EdTech, our goal is to enable interoperability and allow the broadest use of our standards while still maintaining the integrity of the specification and the use of 1EdTech standards at the core of tools. 

The CCAMPG is responsible for defining the criteria needed to achieve Common Cartridge conformance.  Based on requests from vendors, the CCAMPG has revised the requirements for achieving CC v1.3 Conformance.

There are different processes and/or tests to achieve Common Cartridge Compliance for different types of tools:

•           Cartridges

•           Read Tools - These are tools which read in cartridges.

•           Write Tools - These are tools which export or create cartridges.

•           Read/Write Tools - These are tools which both read cartridges and export cartridges. They are tools which are capable of both importing and exporting cartridges, where the cartridge imported will be the same as the cartridge exported.

•           Runners - These are tools which allow you to import and play common cartridges.

Up-to-date material on conformance can be found at: [/developers/alliance/conformance.cfm](/developers/alliance/conformance.cfm)

## Bug/Issues with Certification Suite

[Move to top](/cc/ccv1p3/imscc_Conformance-v1p3.html#table-of-contents)

If you encounter any bugs in the certification suites, you can send your issue to [bug-report@imsglobal.org](mailto:bug-report@imsglobal.org) or log it in github here:

[https://github.com/IMSGlobal/](https://github.com/IMSGlobal/certificationsuite-issues/issues)[certificationsuite-issues/](https://github.com/IMSGlobal/certificationsuite-issues/issues)[issues](https://github.com/IMSGlobal/certificationsuite-issues/issues)

### 1.1.1           Requirements for CC v1.3 Conformance

 

**Common Cartridge V1.3 Learning Platforms Allowable Exceptions List**

|  |  |  |
|----|----|----|
| **Features** | **Details** | **Allowed as an exception Common Cartridge v1.3** |
| **1EdTech Manifest File** |   | No |
| **Export in Common Cartridge Format** |   | Yes |
| **Roles Meta-data** | Instructor | No |
|   | Student | No |
|   | Mentor | Yes |
| ***.imscc file name*** |   | No |
| ***Inline Descriptor File XML*** |   | No |
| ***RESOURCE TYPES*** |   |   |
| **Basic LTI Links** |   | Yes |
| **Web Content** |   | No |
|   | intended use attribute | Yes |
| **Web Links** |   | No |
| **Associated Content** |   | No |
| **Question Types** |   |   |
|   | 1\) Multiple-Choice (single Response) | No |
|   | 2\) Multiple - Choice (multiple Response) | Yes |
|   | 3\) True/False | No |
|   | 4\) Essay | Yes |
|   | 5\) Simple fill in the blank | No |
|   | 6\) Pattern Match | Yes |
| **APIP File** |   | Yes |
| **IWB File** |   | Yes |
| **EPub3 File** |   | Yes |
| **Discussion Forum** |   | Yes |
| **Authorization** |   | Yes |
| **Extensions** |   | Yes |
| ***METADATA*** |   |   |
| **Curriculum Standards** |   | Yes |
| **All LOM Fields** |   | No |

The new approach allows tools that do not inherently support functionality (such as discussion forums) the opportunity to gain Common Cartridge conformance.**  All systems that do not support a feature of Common Cartridge must fail gracefully and indicate to the user that they do not support the feature. All systems must import cartridges to gain conformance, they may not fail at import regardless of the features contained in the cartridge.**

**Applications for Conformance**\
We have grouped common types of tools together to allow testing for conformance to be done easily.  If tools do not fit into one of the categories below, they may apply to the CCAPMG for special requirements.

 

### 1.1.2           Cartridge Testing

•           Access the online validator ([/cc/statuschart.cfm](/cc/statuschart.cfm)) if you are testing a cartridge. Choose which profile you would like to test against - CC v1.0, CC v1.1, CC v1.2, or CCv1.3.

•           Upload your cartridge, click upload and the test will run.

•           When you have tested your cartridge and are ready to apply for conformance, go to the conformance validator ([/developers/alliance/conformancevalidator.cfm](/developers/alliance/conformancevalidator.cfm)) which will gather some data to make applying for conformance very easy.

•           You will be taken to the online validator. Upload your cartridge. Choose which profile you would like to test against - CC v1.0, CC v1.1, CC v1.2, or CCv1.3.

•           Once the test is complete click on the link that says Apply for Conformance.

•           Your cartridge test results will be posted in the form. Fill out the remaining data and click submit.

•           You will be contacted and then apply the appropriate conformance mark to the product identified.

 

### 1.1.3           Read & Write Tools

•           Each of the cartridges in the valid cartridge test data set are loaded into the tool and the contents saved locally in the tool's native database.

•           The tool is used to reconstruct each test cartridge in turn, each being exported as a cartridge. The exported cartridge should be renamed to distinguish it from the original test cartridge - i.e., ccvtd0008v1p13.zip would be saved as, e.g., fred0008.zip.

•           There is no requirement that the original cartridge metadata be carried forward to the exported cartridge (it is a new cartridge), but a new block of cartridge metadata should be created for the exported cartridge.

•           The person conducting the test should compare the original cartridge to that exported to ensure that:

—    There is no loss of content.

—    There is no loss of resource metadata.

—    Any resources requiring authorization, have the authorization requirement carried through to the exported cartridge.

—    Any approved resource type extension should be supported, if a corresponding feature exists in the product.

•           Each of the exported cartridges should be tested using the online validator ensuring that you choose which profile you would like to test against, i.e., for CCv1.1 conformance the latest version of the CCv1.1 profile should be used, for CC v1.2 the CC v1.2 , for CC v1.3 the CC v1.3 profile should be chosen, and so on.

•           Upon satisfactory completion of the above tests, email conformance@imsglobal.org stating:

—     the date that testing was completed,

—     the product tested (and version number),

—     the conformance established (e.g. CCv1.1, CC v1.2, CC v1.3, etc),

—     indicate that you have achieved conformance for a read/write tool, indicate if you do not support all targeted Common Cartridge version,

—     the version of the CC valid cartridge test data set used.

•           You will be contacted and then apply the appropriate conformance mark to the product identified.

 

### 1.1.4           Write Only Tools

•           Any cartridge that is exported should be tested using the 1EdTech online validator choosing CC v1.x profile for testing.

•           Upon satisfactory completion of the above test, email conformance@imsglobal.org stating:

—    the date that testing was completed,

—    the product tested (and version number),

—    the conformance established (e.g., CCv1.1, CC v1.2, CC v1.3 etc),

—    indicate that you have achieved conformance for a write only tool and any functionality you do not support.

•           You will be contacted and then apply the appropriate conformance mark to the product identified.

 

### 1.1.5           Runner Tools

•           Download the valid test data set.

•           Import all of the test cartridges into your product.

•           Ensure that the cartridges display properly and all functionality is working.

•           Upon satisfactory completion of the above test, email conformance@imsglobal.org stating:

—    the date that testing was completed,

—    the product tested (and version number),

—    the conformance established (e.g., CCv1.0, CC v1.1, CC v1.2, CC v1.3, etc),

—    indicate that you have achieved conformance for a runner tool (indicate if you do not support all of the targeted Common Cartridge functionality.

•           You will be contacted and then apply the appropriate conformance mark to the product identified.

 

### 1.1.6           Read Tools

•           Download the valid test data set.

•           Import all of the test cartridges into your product.

•           Ensure that the cartridges display properly and all functionality is working.

•           Once you have passed all of the tests successfully, send an email to conformance@imsglobal.org including the following:

—    the date that testing was completed,

—    the product tested (and version number),

—    the conformance established (i.e. CCv1.2, CC v1.3),

—    the profile version of the CC test tool used,

—    the version of the CC valid cartridge test data set used,

—    the type of tool tested (tool).

•           You will be contacted and then apply the appropriate conformance mark to the product identified.

 

### 1.1.7           Read/Write and Read Tool Conformance Testing

Conformance testing of an LMS or Tool is performed by self-inspection on the part of the vendor or supplier. A set of valid cartridges (the valid cartridge test data set) is available for this purpose from the CC & LTI Alliance implementer’s tools page ([/developers/alliance/testharness.cfm](/developers/alliance/testharness.cfm)). This test data set has been designed to cover all of the features of the Common Cartridge specification and each cartridge has been validated using the cartridge testing tool.

Conformance testing of a read/write and read tools should be conducted as follows. For each cartridge in the valid cartridge test data set, the operator should:

•           Use the import function to import the cartridge into the database.

•           Verify by inspection that the cartridge contents has been correctly identified by the import routine and loaded appropriately into the database.

•           Run through the content, logged-on with instructor privileges to ensure that all of the features present are handled correctly by the tool.

•           Run through the content, logged-on with learner privileges to ensure that all of the features present are handled correctly by the tool.

If the tool is able to import and/or export and process without issue, all of the cartridges in the valid cartridge test data set, then the tool is deemed to have successfully passed testing and the CC conformance mark can be applied.

 

### 1.1.8           Further Guidance on Tool Conformance Testing

The following areas need to be inspected to establish that an LMS imports and executes a cartridge correctly:

•           On import, the tool should confirm that the cartridge has imported correctly or provide notification of any errors that occurred. Error messages should attempt to direct the user to the problem within the cartridge such as identify a resource that could not be located within the cartridge.

•           If the cartridge requires import authorization, the tool should prompt the user for an authorization key and confirm the authorization through the specified web service. If the tool does not support authorization, the cartridge should be rejected.

•           Verify that each item listed in the manifest appears in the content area for the course. The browsing structure should match that in the manifest.

•           Test each media link to confirm that it responds properly. Web content links should direct you to the appropriate site. References to content local to the cartridge should find the referenced media and open the media with the appropriate device. (It is appropriate to attach a style sheet for html content local to the cartridge. These style sheets should be respected in the display of content.)

•           If authorization is required at the content level, confirm that the LMS directs the user through the authorization process (same as above) prior to allowing access to the content. Authorization is not required for administrators or instructors. Again, if authorization is not supported, access to the content should be denied.

•           Assessment items: Import will vary depending on the tool. However, the tool should support any assessment option (time limit, feedback, question type) that is available for native content.

•           Verify that discussion topics import into a discussion forum appropriate for the course.. A new topic should be created using the ‘text’ field in the xml as the prompt. Check each attachment link. Post to the topic as a test.

•           If a corresponding feature exists in an importing or exporting product,  support should extend to include any approved extensions.  In order to facilitate the discovery and provision of provisional and approved extensions, 1EdTech will develop and offer a registry of extensions.

 

 

### 1.1.9           Common Cartridge Conformance Mark

After you have submitted your successful conformance information to [conformance@imsglobal.org](mailto:compliance@imsglobal.org), you may then apply the appropriate conformance mark. The [CC/BLTI conformance chart](/cc/statuschart.html) will list your conformance details. If you have any questions, please feel free to [contact us](mailto:compliance@imsglobal.org) at any point.

Membership in the Common Cartridge & Learning Tools Interoperability Alliance is the only way to achieve official conformance to the Common Cartridge (CC) standard. Digital content or learning platforms must exhibit the marks shown here, signifying achievement of the official conformance process, to be compliant to 1EdTech CC. Products without these marks are not considered to be compliant by 1EdTech.

## 1.2       Cartridge Compliance

[Move to top](/cc/ccv1p3/imscc_Conformance-v1p3.html#table-of-contents)

1EdTech has an online self-test tool to check cartridges.  Users may check for valid cartridges at [/](/).  1EdTech also supplied valid test cartridges, example cartridges, and other support tools for 1EdTech Common Cartridge Alliance Members.  Members of the Alliance can apply for Common Cartridge Compliance.

Note that with the inclusion of Basic Learing Tools Interoperability (BLTI) in CC v1.1, CC v1.2, and CC v1.3, it may be useful to consider BLTI Conformance along with CC.  For information about Basic Learning Tools Interoperability Conformance, visit: [/developers/alliance/LTI/blti-cert/index.cfm](/developers/alliance/LTI/blti-cert/index.cfm).

### 1.2.1           Cartridge Assessments & Question Banks

The Common Cartridge supports profiles of the following question types:

•       Multiple Choice (Single Response)

•       Multiple Choice (Multiple Response)

•       True/False

•       Essay

•       Simple Fill in the Blank – single response box with single correct answer that is processed as an exact match

•       Pattern Match – single response box with multiple potential answers that support exact match, containment matching

The profiles for each of these question types describe how they support optional features such as:

•       feedback

•       hints

•       sample solutions

•       relative scoring

In addition, questions support optional meta-data attributes which describe:

•       a suggested weighting for the question in the assessment

•       a category for the question

Section 4.10 in the *Common Cartridge Profile: Implementation* \[CC,11e\] document describes the use of these features as they are supported by the CC profile of QTIv1.2.1. Cartridge implementers wishing to use these optional features must adhere to the CC QTI schema and cartridges will be tested for compliance. However, it should be noted that support for these optional features is not mandatory for CC compliant platforms. Thus it cannot be assumed that all optional QTI features harnessed in a cartridge will be supported by a given platform.

### 1.2.2           Scope of Cartridge Tests

1EdTech provides an online cartridge validation tool.  The tool is located at: [/cc/statuschart.cfm](/cc/statuschart.cfm).

This test system is made available free-of-charge so that you can perform your own testing of cartridges for conformance with the 1EdTech Common Cartridge v1.x specification.

The validator will:

•           Test unzipping the cartridge.

•           Test correctness and completeness of references in imsmanifest.

•           Do XML validation of all XML files in the cartridge using namespaces for which profiles are defined in the CC spec (including imsmanifest and all QTI files).

•           Report XML files in the package which were not checked (either since they did not concern CC or the namespace given was incorrect).

•           Do Schematron validation for all XML files in the package for which the CC spec has defined conditional modifications.

•           Enable further Content Packaging specific tests, not currently required by the CC profile (n.b. for inter-package references using xpointer, the test will confirm the existence of the remote package, but will not interrogate its content).

•           Add support for additional constraints as created with SchemaProf, including:

-          Checking restriction of Mime types and file size.

-          Validating XML files in the package against arbitrary schemas specified in the domain profile.

-          Check correct use of VDEX vocabularies.

•           Perform full validation against auxiliary profiles including an assertions and constraints associated with them.

### 1.2.3           Limitations of Cartridge Testing

•       The testing tool will ensure the presence of appropriate media files for a learning application resource (e.g., mpg, jpg), but not verify their internal structure.

•       The testing tool will not apply run-time tests to the cartridge content.

•       CC requires that the cartridge meta-data identifies any client-side players or web-browser plug-ins required to run the content. This is expressed as free-text and so will not be tested.

## 1.3       Tool Compliance

[Move to top](/cc/ccv1p3/imscc_Conformance-v1p3.html#table-of-contents)

From an tool perspective, the CC specification defines:

•       The syntax for cartridges which a platform must be able to successfully import.

•       A set of features that the tool must be capable of supporting at runtime.

The criteria for platform compliance are:

•       Successful import of compliant cartridges without error.

•       Correct runtime delivery of the content and features defined in compliant cartridges.

No runtime model is defined for Common Cartridge, this being left as an issue for the implementer and therefore runtime behavior (in particular presentation) will differ across platforms.

A test data set of cartridges has been constructed for evaluating platform compliance as is described below.

Platform vendors are required to assess compliance by self-inspection using the available test data set corresponding to the version of CC that they have implemented.

### 1.3.1           CC Compliance

Only platforms which meet the conformance requirements identified in the CC specification and apply through 1EdTech GLC and can claim CC compliance.  1EdTech GLC maintains the only official source of Common Cartridge compliance.  See [/cc/statuschart.html](/cc/statuschart.html).

### 1.3.2           CC Authorization

We suggest that protection of content in cartridges be done with Basic Learning Tools Interoperability.

### 1.3.3           Cartridge Assessments & Question Banks

Section 4.10 describes the use of optional QTI features as they are supported by the CC profile of QTIv1.2.1. learning platforms / tools must support the six basic question types, but it is not mandated that a platform must support any of these optional features. Thus when a compliant platform encounters such optional features included in a cartridge, the platform is at liberty to ignore any which it does not implement.

The 1EdTech QTI specification offers great flexibility for implementers to select those features they wish to support or are required by their users. Given the present variability in existing QTI implementations, it is not feasible at this stage to mandate that all platforms must support all optional features associated with the supported question types.

### 1.3.4           Basic LTI

Conformance for Basic LTI is granted through the 1EdTech CC-LTI Alliance and consists of certification testing for TC and TP implementations. For additional information about conformance, visit the CC-LTI Alliance here: [/cc/alliance.html](/cc/alliance.html).

### 1.3.5           Reading or Runner Tool Testing

The tool vendor will conduct a self-administered test, based on the CC test data set. The platform must correctly import, store and deliver all of the examples in the test data set.

The following guidelines are offered for testing import of Common Cartridges into a tool:

•       On import, a tool should confirm that package has imported properly or that there were errors importing the package. Error messages should attempt to direct the user to the problem within the package such as identify a resource that could not be located within the package.

•       If the package requires import authorization, the tool should prompt the user for an authorization key and confirm the authorization through the specified web service. If the TOOL does not support authorization, the package should be rejected.

•       Verify that each item listed in the manifest appears in the content area for the course. The browsing structure should match that in the manifest.

•       Test each media link to confirm that it responds properly. Web content links should direct you to the appropriate site. References to content local to the package should a) find the referenced media and b) open the media with the appropriate device. (It is appropriate to attach a style sheet for html content local to the package. These style sheets should be respected in the display of content.)

•       If authorization is required at the content level, confirm that the TOOL directs the user through the authorization process (same as above) prior to allowing access to the content. Authorization is not required for administrators or instructors. Again, if authorization is not supported, access to the content should be denied.

•       Assessment items: Import will vary depending on the tool. However, the tool should support any assessment option (time limit, feedback, question type) that is available for native content.

•       Verify that discussion topics import into a discussion forum appropriate for the course. A new topic should be created using the \<text\> in the xml as the prompt. Check each attachment link. Post to the topic as a test.

•       If an web resource has an *intendeduse* and the tool support special handling, such special handling should be employed.

## 1.4       Test Data Set

[Move to top](/cc/ccv1p3/imscc_Conformance-v1p3.html#table-of-contents)

A test data set of cartridges is available to members of the CC Alliance to enable self-testing of platforms for CC compliance. The test data set is comprised of two sets of example cartridges:

•        Valid cartridges which exercise the scope of the features supported in the Common Cartridge.

•        Known error cartridges which provide coverage of errors liable to occur in cartridges.

Implementers requiring access to the test data set should visit: [/cc/jointhealliance.cfm](/cc/jointhealliance.cfm)

 

# About This Document

 

**Title:**                                                      1EdTech Common Cartridge Profile: Conformance

**Editor:**                                                  Lisa Mattson (1EdTech)

**Version:**                                                1.3

**Version Date**:                                      15 July 2013

**Status:**                                                   **Final Specification**

**Summary:**                                            This document contains the profile information for Common Cartridge, an open format for the distribution of rich, web-based content.

**Purpose:**                                               This document has been approved by the 1EdTech Common Cartridge Accredited Profile Management Group and is made available for pubic adoption.

**Document Location:**                          [/cc/](/cc/)

 

 

 

## List of Contributors

[Move to top](/cc/ccv1p3/imscc_Conformance-v1p3.html#table-of-contents)

The following individuals contributed to the development of this document:

|                   |                        |
|-------------------|------------------------|
| **Name**          | **Organization**       |
| Thor Anderson     | Utah Valley University |
| David Gappa       | Safari Montage         |
| Jeff Kahn         | 1EdTech Consortium     |
| Lisa Mattson      | 1EdTech Consortium     |
| Colin Smythe      | 1EdTech Consortium     |
| Claude Vervoort   | Cengage Learning       |
| Jennifer Whiting  | Florida Virtual School |
| Bracken Mosbacker | Instructure            |
|                   |                        |

 

# Revision History

 

|  |  |  |
|----|----|----|
| **Version No.** | **Release Date** | **Comments** |
| Final v1.0 | 29 January 2009 | The first formal release of the CC specification. |
| Public Draft v1.1 | 9 November 2010 | The Public Draft of the CC v1.1 specification. |
| Revised Draft v1.1 | 6 December 2010 | Revised Public Draft of the CC v1.1 specification. |
| Revised Draft v1.1 | 24 December 2010 | This document now contains Conformance only. |
| Final v1.1 | 10 January 2011 | The Final CC v1.1 specification. |
| Final v1.2 | 1 October 2011 | The Final CC v1.2 specification. |
| Final v1.3 | 15 July 2013 | The Final CC v1.3 specification. |
|   |   |   |

 

 

*1EdTech Consortium, Inc. ("1EdTech") is publishing the information contained in this* 1EdTech Common Cartridge Profile: Conformance *("Specification") for purposes of scientific, experimental, and scholarly collaboration only.*\
*1EdTech makes no warranty or representation regarding the accuracy or completeness of the Specification.*\
*This material is provided on an "As Is" and "As Available" basis.*\
*The Specification is at all times subject to change and revision without notice.*\
*It is your sole responsibility to evaluate the usefulness, accuracy, and completeness of the Specification as it relates to you.*\
*1EdTech would appreciate receiving your comments and suggestions.*\
*Please contact 1EdTech through our website at* [/](/)\
*Please refer to this as Document Name:* 1EdTech Common Cartridge Profile: Conformance  \
*Date:* 15 July 2013

 

 

 
