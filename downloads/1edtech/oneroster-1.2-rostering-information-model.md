---
title: "OneRoster 1.2 Rostering Service Information Model"
source_url: https://www.imsglobal.org/spec/oneroster/v1p2/rostering/info
fetched: 2026-11-28
fetched_with: curl
publisher: 1EdTech Consortium
license_terms: "Copyright © 2022 IMS Global Learning Consortium.; Use subject to 1EdTech specification license at http://www.imsglobal.org/speclicense.html; IPR policy: imsipr_policyFinal.pdf"
---

IMS Final Release

[![IMS Global Logo](files/general/imslogo.png)](http://www.imsglobal.org)

# IMS OneRoster Rostering Service Version 1.2

IMS Final Release\
Version 1.0
==================

|                 |                                                   |
|-----------------|---------------------------------------------------|
| Date Issued:    | 19th September 2022                               |
| Latest version: | <http://www.imsglobal.org/activity/onerosterlis/> |

IPR and Distribution Notices

Recipients of this document are requested to submit, with their comments, notification of any relevant patent claims or other intellectual property rights of which they may be aware that might be infringed by any implementation of the specification set forth in this document, and to provide supporting documentation.

IMS takes no position regarding the validity or scope of any intellectual property or other rights that might be claimed to pertain to the implementation or use of the technology described in this document or the extent to which any license under such rights might or might not be available; neither does it represent that it has made any effort to identify any such rights. Information on IMS's procedures with respect to rights in IMS specifications can be found at the IMS Intellectual Property Rights web page: <http://www.imsglobal.org/ipr/imsipr_policyFinal.pdf>.

| Org Name | Date Election Made | Necessary Claims | Type |
|----|----|----|----|
| Anthology Inc. | 10th August 2022 | No | RF RAND (Required & Optional Elements) |
| D2L Corporation | 21st July 2022 | No | RF RAND (Required & Optional Elements) |
| Gwinnett County Public Schools | 22nd July 2022 | No | RF RAND (Required & Optional Elements) |
| Infinite Campus Inc | 25th July 2022 | No | RF RAND (Required & Optional Elements) |
| Microsoft Corporation | 8th August 2022 | No | RF RAND (Required & Optional Elements) |
| SameGoal Inc | 21st July 2022 | No | RF RAND (Required & Optional Elements) |

Copyright © 2022 IMS Global Learning Consortium. All Rights Reserved.

Use of this specification to develop products or services is governed by the license with IMS found on the IMS website: <http://www.imsglobal.org/speclicense.html>.

Permission is granted to all parties to use excerpts from this document as needed in producing requests for proposals.

The limited permissions granted above are perpetual and will not be revoked by IMS or its successors or assigns.

THIS SPECIFICATION IS BEING OFFERED WITHOUT ANY WARRANTY WHATSOEVER, AND IN PARTICULAR, ANY WARRANTY OF NONINFRINGEMENT IS EXPRESSLY DISCLAIMED. ANY USE OF THIS SPECIFICATION SHALL BE MADE ENTIRELY AT THE IMPLEMENTER'S OWN RISK, AND NEITHER THE CONSORTIUM, NOR ANY OF ITS MEMBERS OR SUBMITTERS, SHALL HAVE ANY LIABILITY WHATSOEVER TO ANY IMPLEMENTER OR THIRD PARTY FOR ANY DAMAGES OF ANY NATURE WHATSOEVER, DIRECTLY OR INDIRECTLY, ARISING FROM THE USE OF THIS SPECIFICATION.

Public contributions, comments and questions can be posted here: [www.imsglobal.org/forums/ims-glc-public-forums-and-resources](%20https://www.imsglobal.org/forums/ims-glc-public-forums-and-resources).

© 2022 IMS Global Learning Consortium, Inc.\
All Rights Reserved.

Trademark information: <http://www.imsglobal.org/copyright.html>

Document Name: IMS OneRoster Rostering Service v1.2

Revision: 19th September 2022

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# Abstract

The IMS OneRoster (OR) standard addresses the exchange of student data (primarily about people, courses, enrollments and grades) between different educational systems for the specific needs of K-12. The primary use-case is the exchange of data between a Student Information System (SIS) and Learning Management System (LMS). In OR 1.2, the service has been split into three core services:

- OneRoster Rostering Service - described in this document;
- OneRoster Gradebook Service [\[OR-GBK-SM-12\]](#Ref_OR-GBK-SM-12) - to enable the exchange of information about results which may be aligned as lineItems and categories which are collections of lineItems;
- OneRoster Resources Service [\[OR-RES-SM-12\]](#Ref_OR-RES-SM-12) - to enable the exchange of information about the resources allocated to classes, courses and users.

This OR 1.2 Rostering Service provides the ability to manage the exchange of information about people, classes, courses, organizations and enrollments. In this document the data exchange is described in an implementation-independent format i.e. using a profile of the Unified Modeling Language (UML). The service description includes the definition of the data formats that are exchanged using a set of service operations.

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# Table of Contents

[Abstract](#Abstract)

1\. [Introduction](#Main1)

1.1 [Scope and Context](#Main1p1)

1.2 [Conventions](#Main1p2)

1.3 [Changes in Rostering Service 1.2](#Main1p3)

1.4 [Structure of this Document](#Main1p4)

1.5 [Nomenclature](#Main1p5)

2\. [Use-cases](#Main2)

3\. [Service Architecture and Specification Model](#Main3)

3.1 [An Abstract Representation](#Main3p1)

3.2 [Service Providers and Service Consumers](#Main3p2)

3.3 [Service Objects](#Main3p3)

3.4 [Synchronous and Asynchronous Services](#Main3p4)

3.5 [OneRoster Rostering, Resources and Gradebook Choreography](#Main3p5)

4\. [The Behavior Model](#Main4)

4.1 [Service Definition](#Behavior_1)

4.2 ["AcademicSessionsManagement" Interface Description](#Behavior_AcademicSessionsManagement)

4.2.1 ["getAllAcademicSessions" Operation](#getAllAcademicSessionsOperation)

4.2.2 ["getAcademicSession" Operation](#getAcademicSessionOperation)

4.3 ["ClassesManagement" Interface Description](#Behavior_ClassesManagement)

4.3.1 ["getAllClasses" Operation](#getAllClassesOperation)

4.3.2 ["getClass" Operation](#getClassOperation)

4.3.3 ["getStudentsForClass" Operation](#getStudentsForClassOperation)

4.3.4 ["getTeachersForClass" Operation](#getTeachersForClassOperation)

4.4 ["CoursesManagement" Interface Description](#Behavior_CoursesManagement)

4.4.1 ["getAllCourses" Operation](#getAllCoursesOperation)

4.4.2 ["getCourse" Operation](#getCourseOperation)

4.4.3 ["getClassesForCourse" Operation](#getClassesForCourseOperation)

4.5 ["DemographicsManagement" Interface Description](#Behavior_DemographicsManagement)

4.5.1 ["getAllDemographics" Operation](#getAllDemographicsOperation)

4.5.2 ["getDemographics" Operation](#getDemographicsOperation)

4.6 ["EnrollmentsManagement" Interface Description](#Behavior_EnrollmentsManagement)

4.6.1 ["getAllEnrollments" Operation](#getAllEnrollmentsOperation)

4.6.2 ["getEnrollment" Operation](#getEnrollmentOperation)

4.7 ["GradingPeriodsManagement" Interface Description](#Behavior_GradingPeriodsManagement)

4.7.1 ["getAllGradingPeriods" Operation](#getAllGradingPeriodsOperation)

4.7.2 ["getGradingPeriod" Operation](#getGradingPeriodOperation)

4.8 ["OrgsManagement" Interface Description](#Behavior_OrgsManagement)

4.8.1 ["getAllOrgs" Operation](#getAllOrgsOperation)

4.8.2 ["getOrg" Operation](#getOrgOperation)

4.9 ["SchoolsManagement" Interface Description](#Behavior_SchoolsManagement)

4.9.1 ["getAllSchools" Operation](#getAllSchoolsOperation)

4.9.2 ["getSchool" Operation](#getSchoolOperation)

4.9.3 ["getCoursesForSchool" Operation](#getCoursesForSchoolOperation)

4.9.4 ["getEnrollmentsForClassInSchool" Operation](#getEnrollmentsForClassInSchoolOperation)

4.9.5 ["getStudentsForClassInSchool" Operation](#getStudentsForClassInSchoolOperation)

4.9.6 ["getTeachersForClassInSchool" Operation](#getTeachersForClassInSchoolOperation)

4.9.7 ["getEnrollmentsForSchool" Operation](#getEnrollmentsForSchoolOperation)

4.9.8 ["getStudentsForSchool" Operation](#getStudentsForSchoolOperation)

4.9.9 ["getTeachersForSchool" Operation](#getTeachersForSchoolOperation)

4.9.10 ["getTermsForSchool" Operation](#getTermsForSchoolOperation)

4.9.11 ["getClassesForSchool" Operation](#getClassesForSchoolOperation)

4.10 ["StudentsManagement" Interface Description](#Behavior_StudentsManagement)

4.10.1 ["getAllStudents" Operation](#getAllStudentsOperation)

4.10.2 ["getStudent" Operation](#getStudentOperation)

4.10.3 ["getClassesForStudent" Operation](#getClassesForStudentOperation)

4.11 ["TeachersManagement" Interface Description](#Behavior_TeachersManagement)

4.11.1 ["getAllTeachers" Operation](#getAllTeachersOperation)

4.11.2 ["getTeacher" Operation](#getTeacherOperation)

4.11.3 ["getClassesForTeacher" Operation](#getClassesForTeacherOperation)

4.12 ["TermsManagement" Interface Description](#Behavior_TermsManagement)

4.12.1 ["getAllTerms" Operation](#getAllTermsOperation)

4.12.2 ["getTerm" Operation](#getTermOperation)

4.12.3 ["getClassesForTerm" Operation](#getClassesForTermOperation)

4.12.4 ["getGradingPeriodsForTerm" Operation](#getGradingPeriodsForTermOperation)

4.13 ["UsersManagement" Interface Description](#Behavior_UsersManagement)

4.13.1 ["getAllUsers" Operation](#getAllUsersOperation)

4.13.2 ["getUser" Operation](#getUserOperation)

4.13.3 ["getClassesForUser" Operation](#getClassesForUserOperation)

5\. [The Interface Data Model](#Main5)

5.1 ["AcademicSessionSet" Class Description](#Interface_AcademicSessionSet)

5.1.1 ["academicSessions" Attribute Description](#InterfaceAttribute_AcademicSessionSet_academicSessions)

5.2 ["ClassSet" Class Description](#Interface_ClassSet)

5.2.1 ["classes" Attribute Description](#InterfaceAttribute_ClassSet_classes)

5.3 ["CourseSet" Class Description](#Interface_CourseSet)

5.3.1 ["courses" Attribute Description](#InterfaceAttribute_CourseSet_courses)

5.4 ["DemographicsSet" Class Description](#Interface_DemographicsSet)

5.4.1 ["demographics" Attribute Description](#InterfaceAttribute_DemographicsSet_demographics)

5.5 ["EnrollmentSet" Class Description](#Interface_EnrollmentSet)

5.5.1 ["enrollments" Attribute Description](#InterfaceAttribute_EnrollmentSet_enrollments)

5.6 ["GUID" Class Description](#Interface_GUID)

5.7 ["OrgSet" Class Description](#Interface_OrgSet)

5.7.1 ["orgs" Attribute Description](#InterfaceAttribute_OrgSet_orgs)

5.8 ["SingleAcademicSession" Class Description](#Interface_SingleAcademicSession)

5.8.1 ["academicSession" Attribute Description](#InterfaceAttribute_SingleAcademicSession_academicSession)

5.9 ["SingleClass" Class Description](#Interface_SingleClass)

5.9.1 ["class" Attribute Description](#InterfaceAttribute_SingleClass_class)

5.10 ["SingleCourse" Class Description](#Interface_SingleCourse)

5.10.1 ["course" Attribute Description](#InterfaceAttribute_SingleCourse_course)

5.11 ["SingleDemographics" Class Description](#Interface_SingleDemographics)

5.11.1 ["demographics" Attribute Description](#InterfaceAttribute_SingleDemographics_demographics)

5.12 ["SingleEnrollment" Class Description](#Interface_SingleEnrollment)

5.12.1 ["enrollment" Attribute Description](#InterfaceAttribute_SingleEnrollment_enrollment)

5.13 ["SingleOrg" Class Description](#Interface_SingleOrg)

5.13.1 ["org" Attribute Description](#InterfaceAttribute_SingleOrg_org)

5.14 ["SingleUser" Class Description](#Interface_SingleUser)

5.14.1 ["user" Attribute Description](#InterfaceAttribute_SingleUser_user)

5.15 ["UserSet" Class Description](#Interface_UserSet)

5.15.1 ["users" Attribute Description](#InterfaceAttribute_UserSet_users)

5.16 ["imsx_StatusInfo" Class Description](#Interface_imsx_StatusInfo)

5.16.1 ["imsx_codeMajor" Attribute Description](#InterfaceAttribute_imsx_StatusInfo_imsx_codeMajor)

5.16.2 ["imsx_severity" Attribute Description](#InterfaceAttribute_imsx_StatusInfo_imsx_severity)

5.16.3 ["imsx_description" Attribute Description](#InterfaceAttribute_imsx_StatusInfo_imsx_description)

5.16.4 ["imsx_CodeMinor" Attribute Description](#InterfaceAttribute_imsx_StatusInfo_imsx_CodeMinor)

6\. [The Data Model](#Main6)

6.1 [Data Class Descriptions](#Data)

6.1.1 ["AcadSessionGUIDRef" Class Description](#Data_AcadSessionGUIDRef)

6.1.1.1 ["type" Attribute Description](#DataAttribute_AcadSessionGUIDRef_type)

6.1.2 ["AcademicSession" Class Description](#Data_AcademicSession)

6.1.2.1 ["title" Attribute Description](#DataAttribute_AcademicSession_title)

6.1.2.2 ["startDate" Attribute Description](#DataAttribute_AcademicSession_startDate)

6.1.2.3 ["endDate" Attribute Description](#DataAttribute_AcademicSession_endDate)

6.1.2.4 ["type" Attribute Description](#DataAttribute_AcademicSession_type)

6.1.2.5 ["parent" Attribute Description](#DataAttribute_AcademicSession_parent)

6.1.2.6 ["children" Attribute Description](#DataAttribute_AcademicSession_children)

6.1.2.7 ["schoolYear" Attribute Description](#DataAttribute_AcademicSession_schoolYear)

6.1.3 ["AcademicSessionSet" Class Description](#Data_AcademicSessionSet)

6.1.3.1 ["academicSessions" Attribute Description](#DataAttribute_AcademicSessionSet_academicSessions)

6.1.4 ["Base" Class Description](#Data_Base)

6.1.4.1 ["sourcedId" Attribute Description](#DataAttribute_Base_sourcedId)

6.1.4.2 ["status" Attribute Description](#DataAttribute_Base_status)

6.1.4.3 ["dateLastModified" Attribute Description](#DataAttribute_Base_dateLastModified)

6.1.4.4 ["metadata" Attribute Description](#DataAttribute_Base_metadata)

6.1.5 ["Class" Class Description](#Data_Class)

6.1.5.1 ["title" Attribute Description](#DataAttribute_Class_title)

6.1.5.2 ["classCode" Attribute Description](#DataAttribute_Class_classCode)

6.1.5.3 ["classType" Attribute Description](#DataAttribute_Class_classType)

6.1.5.4 ["location" Attribute Description](#DataAttribute_Class_location)

6.1.5.5 ["grades" Attribute Description](#DataAttribute_Class_grades)

6.1.5.6 ["subjects" Attribute Description](#DataAttribute_Class_subjects)

6.1.5.7 ["course" Attribute Description](#DataAttribute_Class_course)

6.1.5.8 ["school" Attribute Description](#DataAttribute_Class_school)

6.1.5.9 ["terms" Attribute Description](#DataAttribute_Class_terms)

6.1.5.10 ["subjectCodes" Attribute Description](#DataAttribute_Class_subjectCodes)

6.1.5.11 ["periods" Attribute Description](#DataAttribute_Class_periods)

6.1.5.12 ["resources" Attribute Description](#DataAttribute_Class_resources)

6.1.6 ["ClassGUIDRef" Class Description](#Data_ClassGUIDRef)

6.1.6.1 ["type" Attribute Description](#DataAttribute_ClassGUIDRef_type)

6.1.7 ["ClassSet" Class Description](#Data_ClassSet)

6.1.7.1 ["classes" Attribute Description](#DataAttribute_ClassSet_classes)

6.1.8 ["Course" Class Description](#Data_Course)

6.1.8.1 ["title" Attribute Description](#DataAttribute_Course_title)

6.1.8.2 ["schoolYear" Attribute Description](#DataAttribute_Course_schoolYear)

6.1.8.3 ["courseCode" Attribute Description](#DataAttribute_Course_courseCode)

6.1.8.4 ["grades" Attribute Description](#DataAttribute_Course_grades)

6.1.8.5 ["subjects" Attribute Description](#DataAttribute_Course_subjects)

6.1.8.6 ["org" Attribute Description](#DataAttribute_Course_org)

6.1.8.7 ["subjectCodes" Attribute Description](#DataAttribute_Course_subjectCodes)

6.1.8.8 ["resources" Attribute Description](#DataAttribute_Course_resources)

6.1.9 ["CourseGUIDRef" Class Description](#Data_CourseGUIDRef)

6.1.9.1 ["type" Attribute Description](#DataAttribute_CourseGUIDRef_type)

6.1.10 ["CourseSet" Class Description](#Data_CourseSet)

6.1.10.1 ["courses" Attribute Description](#DataAttribute_CourseSet_courses)

6.1.11 ["Credential" Class Description](#Data_Credential)

6.1.11.1 ["type" Attribute Description](#DataAttribute_Credential_type)

6.1.11.2 ["username" Attribute Description](#DataAttribute_Credential_username)

6.1.11.3 ["password" Attribute Description](#DataAttribute_Credential_password)

6.1.11.4 ["extensions" Attribute Description](#DataAttribute_Credential_extensions)

6.1.12 ["Demographics" Class Description](#Data_Demographics)

6.1.12.1 ["birthDate" Attribute Description](#DataAttribute_Demographics_birthDate)

6.1.12.2 ["sex" Attribute Description](#DataAttribute_Demographics_sex)

6.1.12.3 ["americanIndianOrAlaskaNative" Attribute Description](#DataAttribute_Demographics_americanIndianOrAlaskaNative)

6.1.12.4 ["asian" Attribute Description](#DataAttribute_Demographics_asian)

6.1.12.5 ["blackOrAfricanAmerican" Attribute Description](#DataAttribute_Demographics_blackOrAfricanAmerican)

6.1.12.6 ["nativeHawaiianOrOtherPacificIslander" Attribute Description](#DataAttribute_Demographics_nativeHawaiianOrOtherPacificIslander)

6.1.12.7 ["white" Attribute Description](#DataAttribute_Demographics_white)

6.1.12.8 ["demographicRaceTwoOrMoreRaces" Attribute Description](#DataAttribute_Demographics_demographicRaceTwoOrMoreRaces)

6.1.12.9 ["hispanicOrLatinoEthnicity" Attribute Description](#DataAttribute_Demographics_hispanicOrLatinoEthnicity)

6.1.12.10 ["countryOfBirthCode" Attribute Description](#DataAttribute_Demographics_countryOfBirthCode)

6.1.12.11 ["stateOfBirthAbbreviation" Attribute Description](#DataAttribute_Demographics_stateOfBirthAbbreviation)

6.1.12.12 ["cityOfBirth" Attribute Description](#DataAttribute_Demographics_cityOfBirth)

6.1.12.13 ["publicSchoolResidenceStatus" Attribute Description](#DataAttribute_Demographics_publicSchoolResidenceStatus)

6.1.13 ["DemographicsSet" Class Description](#Data_DemographicsSet)

6.1.13.1 ["demographics" Attribute Description](#DataAttribute_DemographicsSet_demographics)

6.1.14 ["Enrollment" Class Description](#Data_Enrollment)

6.1.14.1 ["user" Attribute Description](#DataAttribute_Enrollment_user)

6.1.14.2 ["class" Attribute Description](#DataAttribute_Enrollment_class)

6.1.14.3 ["school" Attribute Description](#DataAttribute_Enrollment_school)

6.1.14.4 ["role" Attribute Description](#DataAttribute_Enrollment_role)

6.1.14.5 ["primary" Attribute Description](#DataAttribute_Enrollment_primary)

6.1.14.6 ["beginDate" Attribute Description](#DataAttribute_Enrollment_beginDate)

6.1.14.7 ["endDate" Attribute Description](#DataAttribute_Enrollment_endDate)

6.1.15 ["EnrollmentSet" Class Description](#Data_EnrollmentSet)

6.1.15.1 ["enrollments" Attribute Description](#DataAttribute_EnrollmentSet_enrollments)

6.1.16 ["GUIDRef" Class Description](#Data_GUIDRef)

6.1.16.1 ["href" Attribute Description](#DataAttribute_GUIDRef_href)

6.1.16.2 ["sourcedId" Attribute Description](#DataAttribute_GUIDRef_sourcedId)

6.1.17 ["Metadata" Class Description](#Data_Metadata)

6.1.17.1 ["extensions" Attribute Description](#DataAttribute_Metadata_extensions)

6.1.18 ["Org" Class Description](#Data_Org)

6.1.18.1 ["name" Attribute Description](#DataAttribute_Org_name)

6.1.18.2 ["type" Attribute Description](#DataAttribute_Org_type)

6.1.18.3 ["identifier" Attribute Description](#DataAttribute_Org_identifier)

6.1.18.4 ["parent" Attribute Description](#DataAttribute_Org_parent)

6.1.18.5 ["children" Attribute Description](#DataAttribute_Org_children)

6.1.19 ["OrgGUIDRef" Class Description](#Data_OrgGUIDRef)

6.1.19.1 ["type" Attribute Description](#DataAttribute_OrgGUIDRef_type)

6.1.20 ["OrgSet" Class Description](#Data_OrgSet)

6.1.20.1 ["orgs" Attribute Description](#DataAttribute_OrgSet_orgs)

6.1.21 ["ResourceGUIDRef" Class Description](#Data_ResourceGUIDRef)

6.1.21.1 ["type" Attribute Description](#DataAttribute_ResourceGUIDRef_type)

6.1.22 ["Role" Class Description](#Data_Role)

6.1.22.1 ["roleType" Attribute Description](#DataAttribute_Role_roleType)

6.1.22.2 ["role" Attribute Description](#DataAttribute_Role_role)

6.1.22.3 ["org" Attribute Description](#DataAttribute_Role_org)

6.1.22.4 ["userProfile" Attribute Description](#DataAttribute_Role_userProfile)

6.1.22.5 ["beginDate" Attribute Description](#DataAttribute_Role_beginDate)

6.1.22.6 ["endDate" Attribute Description](#DataAttribute_Role_endDate)

6.1.23 ["SingleAcademicSession" Class Description](#Data_SingleAcademicSession)

6.1.23.1 ["academicSession" Attribute Description](#DataAttribute_SingleAcademicSession_academicSession)

6.1.24 ["SingleClass" Class Description](#Data_SingleClass)

6.1.24.1 ["class" Attribute Description](#DataAttribute_SingleClass_class)

6.1.25 ["SingleCourse" Class Description](#Data_SingleCourse)

6.1.25.1 ["course" Attribute Description](#DataAttribute_SingleCourse_course)

6.1.26 ["SingleDemographics" Class Description](#Data_SingleDemographics)

6.1.26.1 ["demographics" Attribute Description](#DataAttribute_SingleDemographics_demographics)

6.1.27 ["SingleEnrollment" Class Description](#Data_SingleEnrollment)

6.1.27.1 ["enrollment" Attribute Description](#DataAttribute_SingleEnrollment_enrollment)

6.1.28 ["SingleOrg" Class Description](#Data_SingleOrg)

6.1.28.1 ["org" Attribute Description](#DataAttribute_SingleOrg_org)

6.1.29 ["SingleUser" Class Description](#Data_SingleUser)

6.1.29.1 ["user" Attribute Description](#DataAttribute_SingleUser_user)

6.1.30 ["User" Class Description](#Data_User)

6.1.30.1 ["userMasterIdentifier" Attribute Description](#DataAttribute_User_userMasterIdentifier)

6.1.30.2 ["username" Attribute Description](#DataAttribute_User_username)

6.1.30.3 ["userIds" Attribute Description](#DataAttribute_User_userIds)

6.1.30.4 ["enabledUser" Attribute Description](#DataAttribute_User_enabledUser)

6.1.30.5 ["givenName" Attribute Description](#DataAttribute_User_givenName)

6.1.30.6 ["familyName" Attribute Description](#DataAttribute_User_familyName)

6.1.30.7 ["middleName" Attribute Description](#DataAttribute_User_middleName)

6.1.30.8 ["preferredFirstName" Attribute Description](#DataAttribute_User_preferredFirstName)

6.1.30.9 ["preferredMiddleName" Attribute Description](#DataAttribute_User_preferredMiddleName)

6.1.30.10 ["preferredLastName" Attribute Description](#DataAttribute_User_preferredLastName)

6.1.30.11 ["pronouns" Attribute Description](#DataAttribute_User_pronouns)

6.1.30.12 ["roles" Attribute Description](#DataAttribute_User_roles)

6.1.30.13 ["userProfiles" Attribute Description](#DataAttribute_User_userProfiles)

6.1.30.14 ["primaryOrg" Attribute Description](#DataAttribute_User_primaryOrg)

6.1.30.15 ["identifier" Attribute Description](#DataAttribute_User_identifier)

6.1.30.16 ["email" Attribute Description](#DataAttribute_User_email)

6.1.30.17 ["sms" Attribute Description](#DataAttribute_User_sms)

6.1.30.18 ["phone" Attribute Description](#DataAttribute_User_phone)

6.1.30.19 ["agents" Attribute Description](#DataAttribute_User_agents)

6.1.30.20 ["grades" Attribute Description](#DataAttribute_User_grades)

6.1.30.21 ["password" Attribute Description](#DataAttribute_User_password)

6.1.30.22 ["resources" Attribute Description](#DataAttribute_User_resources)

6.1.31 ["UserGUIDRef" Class Description](#Data_UserGUIDRef)

6.1.31.1 ["type" Attribute Description](#DataAttribute_UserGUIDRef_type)

6.1.32 ["UserId" Class Description](#Data_UserId)

6.1.32.1 ["type" Attribute Description](#DataAttribute_UserId_type)

6.1.32.2 ["identifier" Attribute Description](#DataAttribute_UserId_identifier)

6.1.33 ["UserProfile" Class Description](#Data_UserProfile)

6.1.33.1 ["profileId" Attribute Description](#DataAttribute_UserProfile_profileId)

6.1.33.2 ["profileType" Attribute Description](#DataAttribute_UserProfile_profileType)

6.1.33.3 ["vendorId" Attribute Description](#DataAttribute_UserProfile_vendorId)

6.1.33.4 ["applicationId" Attribute Description](#DataAttribute_UserProfile_applicationId)

6.1.33.5 ["description" Attribute Description](#DataAttribute_UserProfile_description)

6.1.33.6 ["credentials" Attribute Description](#DataAttribute_UserProfile_credentials)

6.1.34 ["UserSet" Class Description](#Data_UserSet)

6.1.34.1 ["users" Attribute Description](#DataAttribute_UserSet_users)

6.1.35 ["imsx_CodeMinor" Class Description](#Data_imsx_CodeMinor)

6.1.35.1 ["imsx_codeMinorField" Attribute Description](#DataAttribute_imsx_CodeMinor_imsx_codeMinorField)

6.1.36 ["imsx_CodeMinorField" Class Description](#Data_imsx_CodeMinorField)

6.1.36.1 ["imsx_codeMinorFieldName" Attribute Description](#DataAttribute_imsx_CodeMinorField_imsx_codeMinorFieldName)

6.1.36.2 ["imsx_codeMinorFieldValue" Attribute Description](#DataAttribute_imsx_CodeMinorField_imsx_codeMinorFieldValue)

6.1.37 ["imsx_StatusInfo" Class Description](#Data_imsx_StatusInfo)

6.1.37.1 ["imsx_codeMajor" Attribute Description](#DataAttribute_imsx_StatusInfo_imsx_codeMajor)

6.1.37.2 ["imsx_severity" Attribute Description](#DataAttribute_imsx_StatusInfo_imsx_severity)

6.1.37.3 ["imsx_description" Attribute Description](#DataAttribute_imsx_StatusInfo_imsx_description)

6.1.37.4 ["imsx_CodeMinor" Attribute Description](#DataAttribute_imsx_StatusInfo_imsx_CodeMinor)

6.2 [Derived Class Descriptions](#Derived)

6.2.1 ["EnumExtString" Class Description](#Derived_EnumExtString)

6.2.1.1 ["pattern" Attribute Description](#DerivedAttribute_EnumExtString_pattern)

6.2.2 ["GUID" Class Description](#Derived_GUID)

6.2.3 ["Identifier" Class Description](#Derived_Identifier)

6.3 [Enumerated Vocabulary Descriptions](#Enum)

6.3.1 ["AcadSessionGUIDRefTypeEnum" Vocabulary Description](#Enumerated_AcadSessionGUIDRefTypeEnum)

6.3.2 ["BaseStatusEnum" Vocabulary Description](#Enumerated_BaseStatusEnum)

6.3.3 ["ClassGUIDRefTypeEnum" Vocabulary Description](#Enumerated_ClassGUIDRefTypeEnum)

6.3.4 ["ClassTypeEnum" Vocabulary Description](#Enumerated_ClassTypeEnum)

6.3.5 ["CourseGUIDRefTypeEnum" Vocabulary Description](#Enumerated_CourseGUIDRefTypeEnum)

6.3.6 ["EnrolRoleEnum" Vocabulary Description](#Enumerated_EnrolRoleEnum)

6.3.7 ["GenderEnum" Vocabulary Description](#Enumerated_GenderEnum)

6.3.8 ["OrgGUIDRefTypeEnum" Vocabulary Description](#Enumerated_OrgGUIDRefTypeEnum)

6.3.9 ["OrgTypeEnum" Vocabulary Description](#Enumerated_OrgTypeEnum)

6.3.10 ["ResourceGUIDRefTypeEnum" Vocabulary Description](#Enumerated_ResourceGUIDRefTypeEnum)

6.3.11 ["RoleEnum" Vocabulary Description](#Enumerated_RoleEnum)

6.3.12 ["RoleTypeEnum" Vocabulary Description](#Enumerated_RoleTypeEnum)

6.3.13 ["SessionTypeEnum" Vocabulary Description](#Enumerated_SessionTypeEnum)

6.3.14 ["TrueFalseEnum" Vocabulary Description](#Enumerated_TrueFalseEnum)

6.3.15 ["UserGUIDRefTypeEnum" Vocabulary Description](#Enumerated_UserGUIDRefTypeEnum)

6.3.16 ["imsx_CodeMajorEnum" Vocabulary Description](#Enumerated_imsx_CodeMajorEnum)

6.3.17 ["imsx_CodeMinorValueEnum" Vocabulary Description](#Enumerated_imsx_CodeMinorValueEnum)

6.3.18 ["imsx_SeverityEnum" Vocabulary Description](#Enumerated_imsx_SeverityEnum)

6.4 [Union Class Descriptions](#Union)

6.4.1 ["ClassTypeEnumExt" Class Description](#Union_ClassTypeEnumExt)

6.4.2 ["EnrolRoleEnumExt" Class Description](#Union_EnrolRoleEnumExt)

6.4.3 ["GenderEnumExt" Class Description](#Union_GenderEnumExt)

6.4.4 ["OrgTypeEnumExt" Class Description](#Union_OrgTypeEnumExt)

6.4.5 ["RoleEnumExt" Class Description](#Union_RoleEnumExt)

6.4.6 ["SessionTypeEnumExt" Class Description](#Union_SessionTypeEnumExt)

7\. [Link Data Definitions](#Main7)

7.1 [AcademicSession Link Data Description](#LinkDataClass_AcademicSession)

7.2 [Class Link Data Description](#LinkDataClass_Class)

7.3 [Course Link Data Description](#LinkDataClass_Course)

7.4 [Org Link Data Description](#LinkDataClass_Org)

7.5 [Resource Link Data Description](#LinkDataClass_Resource)

7.6 [User Link Data Description](#LinkDataClass_User)

7.7 [UserProfile Link Data Description](#LinkDataClass_UserProfile)

8\. [Extending and Profiling the Service](#Main8)

8.1 [Extending the Specification](#Main7p1)

8.1.1 [Proprietary Operations](#Main7p1p1)

8.1.2 [Proprietary Data Elements](#Main7p1p2)

8.1.3 [Proprietary Vocabulary Terms](#Main7p1p3)

8.2 [Profiling the Specification](#Main7p2)

[References](#References)

Appendix A [Modelling Concepts and Terms](#AppA)

A1 [Behavior Descriptions Explanations](#AppA1)

A1.1 [Service Diagrams](#AppA1.1)

A1.2 [Operation Descriptions](#AppA1.2)

A2 [InterfaceDescriptions Explanations](#AppA2)

A2.1 [Parameter Model Diagrams](#AppA2.1)

A2.2 [Class Descriptions](#AppA2.2)

A2.3 [Attribute Descriptions](#AppA2.3)

A3 [Data Model Descriptions Explanantions](#AppA3)

A3.1 [Data Model Diagrams](#AppA3.1)

A3.2 [Class Descriptions](#AppA3.2)

A3.3 [Attribute and Characteristic Descriptions](#AppA3.3)

A3.4 [Enumerated Vocabulary Descriptions](#AppA3.4)

A3.5 [External Vocabulary Descriptions](#AppA3.5)

A3.6 [Import Class Descriptions](#AppA3.6)

A3.7 [Link Data Descriptions](#AppA3.7)

A3.8 [Common Data Model Persistent Identifier Descriptions](#AppA3.8)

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

Figure 4.1 [Service interface definitions](#FigServiceInterfaces)

Figure 5.1 [AcademicSessionSet class definitions](#FigInterfaceClass_InterfaceModel_AcademicSessionSet)

Figure 5.2 [ClassSet class definitions](#FigInterfaceClass_InterfaceModel_ClassSet)

Figure 5.3 [CourseSet class definitions](#FigInterfaceClass_InterfaceModel_CourseSet)

Figure 5.4 [DemographicsSet class definitions](#FigInterfaceClass_InterfaceModel_DemographicsSet)

Figure 5.5 [EnrollmentSet class definitions](#FigInterfaceClass_InterfaceModel_EnrollmentSet)

Figure 5.6 [GUID class definitions](#FigInterfaceClass_InterfaceModel_GUID)

Figure 5.7 [OrgSet class definitions](#FigInterfaceClass_InterfaceModel_OrgSet)

Figure 5.8 [SingleAcademicSession class definitions](#FigInterfaceClass_InterfaceModel_SingleAcademicSession)

Figure 5.9 [SingleClass class definitions](#FigInterfaceClass_InterfaceModel_SingleClass)

Figure 5.10 [SingleCourse class definitions](#FigInterfaceClass_InterfaceModel_SingleCourse)

Figure 5.11 [SingleDemographics class definitions](#FigInterfaceClass_InterfaceModel_SingleDemographics)

Figure 5.12 [SingleEnrollment class definitions](#FigInterfaceClass_InterfaceModel_SingleEnrollment)

Figure 5.13 [SingleOrg class definitions](#FigInterfaceClass_InterfaceModel_SingleOrg)

Figure 5.14 [SingleUser class definitions](#FigInterfaceClass_InterfaceModel_SingleUser)

Figure 5.15 [UserSet class definitions](#FigInterfaceClass_InterfaceModel_UserSet)

Figure 5.16 [imsx_StatusInfo class definitions](#FigInterfaceClass_InterfaceModel_imsx_StatusInfo)

Figure 6.1.1 [AcadSessionGUIDRef class definitions](#FigDataClass_DataModel_AcadSessionGUIDRef)

Figure 6.1.2 [AcademicSession class definitions](#FigDataClass_DataModel_AcademicSession)

Figure 6.1.3 [AcademicSessionSet class definitions](#FigDataClass_DataModel_AcademicSessionSet)

Figure 6.1.4 [Base class definitions](#FigDataClass_DataModel_Base)

Figure 6.1.5 [Class class definitions](#FigDataClass_DataModel_Class)

Figure 6.1.6 [ClassGUIDRef class definitions](#FigDataClass_DataModel_ClassGUIDRef)

Figure 6.1.7 [ClassSet class definitions](#FigDataClass_DataModel_ClassSet)

Figure 6.1.8 [Course class definitions](#FigDataClass_DataModel_Course)

Figure 6.1.9 [CourseGUIDRef class definitions](#FigDataClass_DataModel_CourseGUIDRef)

Figure 6.1.10 [CourseSet class definitions](#FigDataClass_DataModel_CourseSet)

Figure 6.1.11 [Credential class definitions](#FigDataClass_DataModel_Credential)

Figure 6.1.12 [Demographics class definitions](#FigDataClass_DataModel_Demographics)

Figure 6.1.13 [DemographicsSet class definitions](#FigDataClass_DataModel_DemographicsSet)

Figure 6.1.14 [Enrollment class definitions](#FigDataClass_DataModel_Enrollment)

Figure 6.1.15 [EnrollmentSet class definitions](#FigDataClass_DataModel_EnrollmentSet)

Figure 6.1.16 [GUIDRef class definitions](#FigDataClass_DataModel_GUIDRef)

Figure 6.1.17 [Metadata class definitions](#FigDataClass_DataModel_Metadata)

Figure 6.1.18 [Org class definitions](#FigDataClass_DataModel_Org)

Figure 6.1.19 [OrgGUIDRef class definitions](#FigDataClass_DataModel_OrgGUIDRef)

Figure 6.1.20 [OrgSet class definitions](#FigDataClass_DataModel_OrgSet)

Figure 6.1.21 [ResourceGUIDRef class definitions](#FigDataClass_DataModel_ResourceGUIDRef)

Figure 6.1.22 [Role class definitions](#FigDataClass_DataModel_Role)

Figure 6.1.23 [SingleAcademicSession class definitions](#FigDataClass_DataModel_SingleAcademicSession)

Figure 6.1.24 [SingleClass class definitions](#FigDataClass_DataModel_SingleClass)

Figure 6.1.25 [SingleCourse class definitions](#FigDataClass_DataModel_SingleCourse)

Figure 6.1.26 [SingleDemographics class definitions](#FigDataClass_DataModel_SingleDemographics)

Figure 6.1.27 [SingleEnrollment class definitions](#FigDataClass_DataModel_SingleEnrollment)

Figure 6.1.28 [SingleOrg class definitions](#FigDataClass_DataModel_SingleOrg)

Figure 6.1.29 [SingleUser class definitions](#FigDataClass_DataModel_SingleUser)

Figure 6.1.30 [User class definitions](#FigDataClass_DataModel_User)

Figure 6.1.31 [UserGUIDRef class definitions](#FigDataClass_DataModel_UserGUIDRef)

Figure 6.1.32 [UserId class definitions](#FigDataClass_DataModel_UserId)

Figure 6.1.33 [UserProfile class definitions](#FigDataClass_DataModel_UserProfile)

Figure 6.1.34 [UserSet class definitions](#FigDataClass_DataModel_UserSet)

Figure 6.1.35 [imsx_CodeMinor class definitions](#FigDataClass_DataModel_imsx_CodeMinor)

Figure 6.1.36 [imsx_CodeMinorField class definitions](#FigDataClass_DataModel_imsx_CodeMinorField)

Figure 6.1.37 [imsx_StatusInfo class definitions](#FigDataClass_DataModel_imsx_StatusInfo)

Figure 6.2.1 [EnumExtString class definitions](#FigDerivedClass_DataModel_EnumExtString)

Figure 6.2.2 [GUID class definitions](#FigDerivedClass_DataModel_GUID)

Figure 6.2.3 [Identifier class definitions](#FigDerivedClass_DataModel_Identifier)

Figure 6.3.1 [AcadSessionGUIDRefTypeEnum class definitions](#FigEnumeratedClass_DataModel_AcadSessionGUIDRefTypeEnum)

Figure 6.3.2 [BaseStatusEnum class definitions](#FigEnumeratedClass_DataModel_BaseStatusEnum)

Figure 6.3.3 [ClassGUIDRefTypeEnum class definitions](#FigEnumeratedClass_DataModel_ClassGUIDRefTypeEnum)

Figure 6.3.4 [ClassTypeEnum class definitions](#FigEnumeratedClass_DataModel_ClassTypeEnum)

Figure 6.3.5 [CourseGUIDRefTypeEnum class definitions](#FigEnumeratedClass_DataModel_CourseGUIDRefTypeEnum)

Figure 6.3.6 [EnrolRoleEnum class definitions](#FigEnumeratedClass_DataModel_EnrolRoleEnum)

Figure 6.3.7 [GenderEnum class definitions](#FigEnumeratedClass_DataModel_GenderEnum)

Figure 6.3.8 [OrgGUIDRefTypeEnum class definitions](#FigEnumeratedClass_DataModel_OrgGUIDRefTypeEnum)

Figure 6.3.9 [OrgTypeEnum class definitions](#FigEnumeratedClass_DataModel_OrgTypeEnum)

Figure 6.3.10 [ResourceGUIDRefTypeEnum class definitions](#FigEnumeratedClass_DataModel_ResourceGUIDRefTypeEnum)

Figure 6.3.11 [RoleEnum class definitions](#FigEnumeratedClass_DataModel_RoleEnum)

Figure 6.3.12 [RoleTypeEnum class definitions](#FigEnumeratedClass_DataModel_RoleTypeEnum)

Figure 6.3.13 [SessionTypeEnum class definitions](#FigEnumeratedClass_DataModel_SessionTypeEnum)

Figure 6.3.14 [TrueFalseEnum class definitions](#FigEnumeratedClass_DataModel_TrueFalseEnum)

Figure 6.3.15 [UserGUIDRefTypeEnum class definitions](#FigEnumeratedClass_DataModel_UserGUIDRefTypeEnum)

Figure 6.3.16 [imsx_CodeMajorEnum class definitions](#FigEnumeratedClass_DataModel_imsx_CodeMajorEnum)

Figure 6.3.17 [imsx_CodeMinorValueEnum class definitions](#FigEnumeratedClass_DataModel_imsx_CodeMinorValueEnum)

Figure 6.3.18 [imsx_SeverityEnum class definitions](#FigEnumeratedClass_DataModel_imsx_SeverityEnum)

Figure 6.4.1 [ClassTypeEnumExt class definitions](#FigUnionClass_DataModel_ClassTypeEnumExt)

Figure 6.4.2 [EnrolRoleEnumExt class definitions](#FigUnionClass_DataModel_EnrolRoleEnumExt)

Figure 6.4.3 [GenderEnumExt class definitions](#FigUnionClass_DataModel_GenderEnumExt)

Figure 6.4.4 [OrgTypeEnumExt class definitions](#FigUnionClass_DataModel_OrgTypeEnumExt)

Figure 6.4.5 [RoleEnumExt class definitions](#FigUnionClass_DataModel_RoleEnumExt)

Figure 6.4.6 [SessionTypeEnumExt class definitions](#FigUnionClass_DataModel_SessionTypeEnumExt)

Figure 7.1 [AcademicSession link data definition.](#FigLinkData_AcademicSession)

Figure 7.2 [Class link data definition.](#FigLinkData_Class)

Figure 7.3 [Course link data definition.](#FigLinkData_Course)

Figure 7.4 [Org link data definition.](#FigLinkData_Org)

Figure 7.5 [Resource link data definition.](#FigLinkData_Resource)

Figure 7.6 [User link data definition.](#FigLinkData_User)

Figure 7.7 [UserProfile link data definition.](#FigLinkData_UserProfile)

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# List of Tables

Table 4.1 [The set of interfaces.](#TabServiceInterfaces)

Table 4.2 [The set of operations for the "AcademicSessionsManagement" interface.](#TabServiceInterfaces_AcademicSessionsManagement)

Table 4.3 [The set of operations for the "ClassesManagement" interface.](#TabServiceInterfaces_ClassesManagement)

Table 4.4 [The set of operations for the "CoursesManagement" interface.](#TabServiceInterfaces_CoursesManagement)

Table 4.5 [The set of operations for the "DemographicsManagement" interface.](#TabServiceInterfaces_DemographicsManagement)

Table 4.6 [The set of operations for the "EnrollmentsManagement" interface.](#TabServiceInterfaces_EnrollmentsManagement)

Table 4.7 [The set of operations for the "GradingPeriodsManagement" interface.](#TabServiceInterfaces_GradingPeriodsManagement)

Table 4.8 [The set of operations for the "OrgsManagement" interface.](#TabServiceInterfaces_OrgsManagement)

Table 4.9 [The set of operations for the "SchoolsManagement" interface.](#TabServiceInterfaces_SchoolsManagement)

Table 4.10 [The set of operations for the "StudentsManagement" interface.](#TabServiceInterfaces_StudentsManagement)

Table 4.11 [The set of operations for the "TeachersManagement" interface.](#TabServiceInterfaces_TeachersManagement)

Table 4.12 [The set of operations for the "TermsManagement" interface.](#TabServiceInterfaces_TermsManagement)

Table 4.13 [The set of operations for the "UsersManagement" interface.](#TabServiceInterfaces_UsersManagement)

Table 5.1 ["AcademicSessionSet" Class Description](#TabServiceInterfaces_InterfaceModel_AcademicSessionSet)

Table 5.1.1 ["academicSessions" Attribute Description](#TabServiceInterfaces_InterfaceModel_AcademicSessionSet_academicSessions)

Table 5.2 ["ClassSet" Class Description](#TabServiceInterfaces_InterfaceModel_ClassSet)

Table 5.2.1 ["classes" Attribute Description](#TabServiceInterfaces_InterfaceModel_ClassSet_classes)

Table 5.3 ["CourseSet" Class Description](#TabServiceInterfaces_InterfaceModel_CourseSet)

Table 5.3.1 ["courses" Attribute Description](#TabServiceInterfaces_InterfaceModel_CourseSet_courses)

Table 5.4 ["DemographicsSet" Class Description](#TabServiceInterfaces_InterfaceModel_DemographicsSet)

Table 5.4.1 ["demographics" Attribute Description](#TabServiceInterfaces_InterfaceModel_DemographicsSet_demographics)

Table 5.5 ["EnrollmentSet" Class Description](#TabServiceInterfaces_InterfaceModel_EnrollmentSet)

Table 5.5.1 ["enrollments" Attribute Description](#TabServiceInterfaces_InterfaceModel_EnrollmentSet_enrollments)

Table 5.6 ["GUID" Class Description](#TabServiceInterfaces_InterfaceModel_GUID)

Table 5.7 ["OrgSet" Class Description](#TabServiceInterfaces_InterfaceModel_OrgSet)

Table 5.7.1 ["orgs" Attribute Description](#TabServiceInterfaces_InterfaceModel_OrgSet_orgs)

Table 5.8 ["SingleAcademicSession" Class Description](#TabServiceInterfaces_InterfaceModel_SingleAcademicSession)

Table 5.8.1 ["academicSession" Attribute Description](#TabServiceInterfaces_InterfaceModel_SingleAcademicSession_academicSession)

Table 5.9 ["SingleClass" Class Description](#TabServiceInterfaces_InterfaceModel_SingleClass)

Table 5.9.1 ["class" Attribute Description](#TabServiceInterfaces_InterfaceModel_SingleClass_class)

Table 5.10 ["SingleCourse" Class Description](#TabServiceInterfaces_InterfaceModel_SingleCourse)

Table 5.10.1 ["course" Attribute Description](#TabServiceInterfaces_InterfaceModel_SingleCourse_course)

Table 5.11 ["SingleDemographics" Class Description](#TabServiceInterfaces_InterfaceModel_SingleDemographics)

Table 5.11.1 ["demographics" Attribute Description](#TabServiceInterfaces_InterfaceModel_SingleDemographics_demographics)

Table 5.12 ["SingleEnrollment" Class Description](#TabServiceInterfaces_InterfaceModel_SingleEnrollment)

Table 5.12.1 ["enrollment" Attribute Description](#TabServiceInterfaces_InterfaceModel_SingleEnrollment_enrollment)

Table 5.13 ["SingleOrg" Class Description](#TabServiceInterfaces_InterfaceModel_SingleOrg)

Table 5.13.1 ["org" Attribute Description](#TabServiceInterfaces_InterfaceModel_SingleOrg_org)

Table 5.14 ["SingleUser" Class Description](#TabServiceInterfaces_InterfaceModel_SingleUser)

Table 5.14.1 ["user" Attribute Description](#TabServiceInterfaces_InterfaceModel_SingleUser_user)

Table 5.15 ["UserSet" Class Description](#TabServiceInterfaces_InterfaceModel_UserSet)

Table 5.15.1 ["users" Attribute Description](#TabServiceInterfaces_InterfaceModel_UserSet_users)

Table 5.16 ["imsx_StatusInfo" Class Description](#TabServiceInterfaces_InterfaceModel_imsx_StatusInfo)

Table 5.16.1 ["imsx_codeMajor" Attribute Description](#TabServiceInterfaces_InterfaceModel_imsx_StatusInfo_imsx_codeMajor)

Table 5.16.2 ["imsx_severity" Attribute Description](#TabServiceInterfaces_InterfaceModel_imsx_StatusInfo_imsx_severity)

Table 5.16.3 ["imsx_description" Attribute Description](#TabServiceInterfaces_InterfaceModel_imsx_StatusInfo_imsx_description)

Table 5.16.4 ["imsx_CodeMinor" Attribute Description](#TabServiceInterfaces_InterfaceModel_imsx_StatusInfo_imsx_CodeMinor)

Table 6.1.1 [AcadSessionGUIDRef class definitions](#TabCoreClass_DataModel_AcadSessionGUIDRef)

Table 6.1.1.1 [Description of the "type" attribute for the "AcadSessionGUIDRef" class](#TabCoreClassAttr_DataModel_AcadSessionGUIDRef_type)

Table 6.1.2 [AcademicSession class definitions](#TabCoreClass_DataModel_AcademicSession)

Table 6.1.2.1 [Description of the "title" attribute for the "AcademicSession" class](#TabCoreClassAttr_DataModel_AcademicSession_title)

Table 6.1.2.2 [Description of the "startDate" attribute for the "AcademicSession" class](#TabCoreClassAttr_DataModel_AcademicSession_startDate)

Table 6.1.2.3 [Description of the "endDate" attribute for the "AcademicSession" class](#TabCoreClassAttr_DataModel_AcademicSession_endDate)

Table 6.1.2.4 [Description of the "type" attribute for the "AcademicSession" class](#TabCoreClassAttr_DataModel_AcademicSession_type)

Table 6.1.2.5 [Description of the "parent" attribute for the "AcademicSession" class](#TabCoreClassAttr_DataModel_AcademicSession_parent)

Table 6.1.2.6 [Description of the "children" attribute for the "AcademicSession" class](#TabCoreClassAttr_DataModel_AcademicSession_children)

Table 6.1.2.7 [Description of the "schoolYear" attribute for the "AcademicSession" class](#TabCoreClassAttr_DataModel_AcademicSession_schoolYear)

Table 6.1.3 [AcademicSessionSet class definitions](#TabCoreClass_DataModel_AcademicSessionSet)

Table 6.1.3.1 [Description of the "academicSessions" attribute for the "AcademicSessionSet" class](#TabCoreClassAttr_DataModel_AcademicSessionSet_academicSessions)

Table 6.1.4 [Base class definitions](#TabCoreClass_DataModel_Base)

Table 6.1.4.1 [Description of the "sourcedId" attribute for the "Base" class](#TabCoreClassAttr_DataModel_Base_sourcedId)

Table 6.1.4.2 [Description of the "status" attribute for the "Base" class](#TabCoreClassAttr_DataModel_Base_status)

Table 6.1.4.3 [Description of the "dateLastModified" attribute for the "Base" class](#TabCoreClassAttr_DataModel_Base_dateLastModified)

Table 6.1.4.4 [Description of the "metadata" attribute for the "Base" class](#TabCoreClassAttr_DataModel_Base_metadata)

Table 6.1.5 [Class class definitions](#TabCoreClass_DataModel_Class)

Table 6.1.5.1 [Description of the "title" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_title)

Table 6.1.5.2 [Description of the "classCode" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_classCode)

Table 6.1.5.3 [Description of the "classType" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_classType)

Table 6.1.5.4 [Description of the "location" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_location)

Table 6.1.5.5 [Description of the "grades" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_grades)

Table 6.1.5.6 [Description of the "subjects" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_subjects)

Table 6.1.5.7 [Description of the "course" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_course)

Table 6.1.5.8 [Description of the "school" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_school)

Table 6.1.5.9 [Description of the "terms" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_terms)

Table 6.1.5.10 [Description of the "subjectCodes" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_subjectCodes)

Table 6.1.5.11 [Description of the "periods" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_periods)

Table 6.1.5.12 [Description of the "resources" attribute for the "Class" class](#TabCoreClassAttr_DataModel_Class_resources)

Table 6.1.6 [ClassGUIDRef class definitions](#TabCoreClass_DataModel_ClassGUIDRef)

Table 6.1.6.1 [Description of the "type" attribute for the "ClassGUIDRef" class](#TabCoreClassAttr_DataModel_ClassGUIDRef_type)

Table 6.1.7 [ClassSet class definitions](#TabCoreClass_DataModel_ClassSet)

Table 6.1.7.1 [Description of the "classes" attribute for the "ClassSet" class](#TabCoreClassAttr_DataModel_ClassSet_classes)

Table 6.1.8 [Course class definitions](#TabCoreClass_DataModel_Course)

Table 6.1.8.1 [Description of the "title" attribute for the "Course" class](#TabCoreClassAttr_DataModel_Course_title)

Table 6.1.8.2 [Description of the "schoolYear" attribute for the "Course" class](#TabCoreClassAttr_DataModel_Course_schoolYear)

Table 6.1.8.3 [Description of the "courseCode" attribute for the "Course" class](#TabCoreClassAttr_DataModel_Course_courseCode)

Table 6.1.8.4 [Description of the "grades" attribute for the "Course" class](#TabCoreClassAttr_DataModel_Course_grades)

Table 6.1.8.5 [Description of the "subjects" attribute for the "Course" class](#TabCoreClassAttr_DataModel_Course_subjects)

Table 6.1.8.6 [Description of the "org" attribute for the "Course" class](#TabCoreClassAttr_DataModel_Course_org)

Table 6.1.8.7 [Description of the "subjectCodes" attribute for the "Course" class](#TabCoreClassAttr_DataModel_Course_subjectCodes)

Table 6.1.8.8 [Description of the "resources" attribute for the "Course" class](#TabCoreClassAttr_DataModel_Course_resources)

Table 6.1.9 [CourseGUIDRef class definitions](#TabCoreClass_DataModel_CourseGUIDRef)

Table 6.1.9.1 [Description of the "type" attribute for the "CourseGUIDRef" class](#TabCoreClassAttr_DataModel_CourseGUIDRef_type)

Table 6.1.10 [CourseSet class definitions](#TabCoreClass_DataModel_CourseSet)

Table 6.1.10.1 [Description of the "courses" attribute for the "CourseSet" class](#TabCoreClassAttr_DataModel_CourseSet_courses)

Table 6.1.11 [Credential class definitions](#TabCoreClass_DataModel_Credential)

Table 6.1.11.1 [Description of the "type" attribute for the "Credential" class](#TabCoreClassAttr_DataModel_Credential_type)

Table 6.1.11.2 [Description of the "username" attribute for the "Credential" class](#TabCoreClassAttr_DataModel_Credential_username)

Table 6.1.11.3 [Description of the "password" attribute for the "Credential" class](#TabCoreClassAttr_DataModel_Credential_password)

Table 6.1.11.4 [Description of the "extensions" attribute for the "Credential" class](#TabCoreClassAttr_DataModel_Credential_extensions)

Table 6.1.12 [Demographics class definitions](#TabCoreClass_DataModel_Demographics)

Table 6.1.12.1 [Description of the "birthDate" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_birthDate)

Table 6.1.12.2 [Description of the "sex" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_sex)

Table 6.1.12.3 [Description of the "americanIndianOrAlaskaNative" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_americanIndianOrAlaskaNative)

Table 6.1.12.4 [Description of the "asian" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_asian)

Table 6.1.12.5 [Description of the "blackOrAfricanAmerican" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_blackOrAfricanAmerican)

Table 6.1.12.6 [Description of the "nativeHawaiianOrOtherPacificIslander" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_nativeHawaiianOrOtherPacificIslander)

Table 6.1.12.7 [Description of the "white" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_white)

Table 6.1.12.8 [Description of the "demographicRaceTwoOrMoreRaces" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_demographicRaceTwoOrMoreRaces)

Table 6.1.12.9 [Description of the "hispanicOrLatinoEthnicity" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_hispanicOrLatinoEthnicity)

Table 6.1.12.10 [Description of the "countryOfBirthCode" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_countryOfBirthCode)

Table 6.1.12.11 [Description of the "stateOfBirthAbbreviation" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_stateOfBirthAbbreviation)

Table 6.1.12.12 [Description of the "cityOfBirth" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_cityOfBirth)

Table 6.1.12.13 [Description of the "publicSchoolResidenceStatus" attribute for the "Demographics" class](#TabCoreClassAttr_DataModel_Demographics_publicSchoolResidenceStatus)

Table 6.1.13 [DemographicsSet class definitions](#TabCoreClass_DataModel_DemographicsSet)

Table 6.1.13.1 [Description of the "demographics" attribute for the "DemographicsSet" class](#TabCoreClassAttr_DataModel_DemographicsSet_demographics)

Table 6.1.14 [Enrollment class definitions](#TabCoreClass_DataModel_Enrollment)

Table 6.1.14.1 [Description of the "user" attribute for the "Enrollment" class](#TabCoreClassAttr_DataModel_Enrollment_user)

Table 6.1.14.2 [Description of the "class" attribute for the "Enrollment" class](#TabCoreClassAttr_DataModel_Enrollment_class)

Table 6.1.14.3 [Description of the "school" attribute for the "Enrollment" class](#TabCoreClassAttr_DataModel_Enrollment_school)

Table 6.1.14.4 [Description of the "role" attribute for the "Enrollment" class](#TabCoreClassAttr_DataModel_Enrollment_role)

Table 6.1.14.5 [Description of the "primary" attribute for the "Enrollment" class](#TabCoreClassAttr_DataModel_Enrollment_primary)

Table 6.1.14.6 [Description of the "beginDate" attribute for the "Enrollment" class](#TabCoreClassAttr_DataModel_Enrollment_beginDate)

Table 6.1.14.7 [Description of the "endDate" attribute for the "Enrollment" class](#TabCoreClassAttr_DataModel_Enrollment_endDate)

Table 6.1.15 [EnrollmentSet class definitions](#TabCoreClass_DataModel_EnrollmentSet)

Table 6.1.15.1 [Description of the "enrollments" attribute for the "EnrollmentSet" class](#TabCoreClassAttr_DataModel_EnrollmentSet_enrollments)

Table 6.1.16 [GUIDRef class definitions](#TabCoreClass_DataModel_GUIDRef)

Table 6.1.16.1 [Description of the "href" attribute for the "GUIDRef" class](#TabCoreClassAttr_DataModel_GUIDRef_href)

Table 6.1.16.2 [Description of the "sourcedId" attribute for the "GUIDRef" class](#TabCoreClassAttr_DataModel_GUIDRef_sourcedId)

Table 6.1.17 [Metadata class definitions](#TabCoreClass_DataModel_Metadata)

Table 6.1.17.1 [Description of the "extensions" attribute for the "Metadata" class](#TabCoreClassAttr_DataModel_Metadata_extensions)

Table 6.1.18 [Org class definitions](#TabCoreClass_DataModel_Org)

Table 6.1.18.1 [Description of the "name" attribute for the "Org" class](#TabCoreClassAttr_DataModel_Org_name)

Table 6.1.18.2 [Description of the "type" attribute for the "Org" class](#TabCoreClassAttr_DataModel_Org_type)

Table 6.1.18.3 [Description of the "identifier" attribute for the "Org" class](#TabCoreClassAttr_DataModel_Org_identifier)

Table 6.1.18.4 [Description of the "parent" attribute for the "Org" class](#TabCoreClassAttr_DataModel_Org_parent)

Table 6.1.18.5 [Description of the "children" attribute for the "Org" class](#TabCoreClassAttr_DataModel_Org_children)

Table 6.1.19 [OrgGUIDRef class definitions](#TabCoreClass_DataModel_OrgGUIDRef)

Table 6.1.19.1 [Description of the "type" attribute for the "OrgGUIDRef" class](#TabCoreClassAttr_DataModel_OrgGUIDRef_type)

Table 6.1.20 [OrgSet class definitions](#TabCoreClass_DataModel_OrgSet)

Table 6.1.20.1 [Description of the "orgs" attribute for the "OrgSet" class](#TabCoreClassAttr_DataModel_OrgSet_orgs)

Table 6.1.21 [ResourceGUIDRef class definitions](#TabCoreClass_DataModel_ResourceGUIDRef)

Table 6.1.21.1 [Description of the "type" attribute for the "ResourceGUIDRef" class](#TabCoreClassAttr_DataModel_ResourceGUIDRef_type)

Table 6.1.22 [Role class definitions](#TabCoreClass_DataModel_Role)

Table 6.1.22.1 [Description of the "roleType" attribute for the "Role" class](#TabCoreClassAttr_DataModel_Role_roleType)

Table 6.1.22.2 [Description of the "role" attribute for the "Role" class](#TabCoreClassAttr_DataModel_Role_role)

Table 6.1.22.3 [Description of the "org" attribute for the "Role" class](#TabCoreClassAttr_DataModel_Role_org)

Table 6.1.22.4 [Description of the "userProfile" attribute for the "Role" class](#TabCoreClassAttr_DataModel_Role_userProfile)

Table 6.1.22.5 [Description of the "beginDate" attribute for the "Role" class](#TabCoreClassAttr_DataModel_Role_beginDate)

Table 6.1.22.6 [Description of the "endDate" attribute for the "Role" class](#TabCoreClassAttr_DataModel_Role_endDate)

Table 6.1.23 [SingleAcademicSession class definitions](#TabCoreClass_DataModel_SingleAcademicSession)

Table 6.1.23.1 [Description of the "academicSession" attribute for the "SingleAcademicSession" class](#TabCoreClassAttr_DataModel_SingleAcademicSession_academicSession)

Table 6.1.24 [SingleClass class definitions](#TabCoreClass_DataModel_SingleClass)

Table 6.1.24.1 [Description of the "class" attribute for the "SingleClass" class](#TabCoreClassAttr_DataModel_SingleClass_class)

Table 6.1.25 [SingleCourse class definitions](#TabCoreClass_DataModel_SingleCourse)

Table 6.1.25.1 [Description of the "course" attribute for the "SingleCourse" class](#TabCoreClassAttr_DataModel_SingleCourse_course)

Table 6.1.26 [SingleDemographics class definitions](#TabCoreClass_DataModel_SingleDemographics)

Table 6.1.26.1 [Description of the "demographics" attribute for the "SingleDemographics" class](#TabCoreClassAttr_DataModel_SingleDemographics_demographics)

Table 6.1.27 [SingleEnrollment class definitions](#TabCoreClass_DataModel_SingleEnrollment)

Table 6.1.27.1 [Description of the "enrollment" attribute for the "SingleEnrollment" class](#TabCoreClassAttr_DataModel_SingleEnrollment_enrollment)

Table 6.1.28 [SingleOrg class definitions](#TabCoreClass_DataModel_SingleOrg)

Table 6.1.28.1 [Description of the "org" attribute for the "SingleOrg" class](#TabCoreClassAttr_DataModel_SingleOrg_org)

Table 6.1.29 [SingleUser class definitions](#TabCoreClass_DataModel_SingleUser)

Table 6.1.29.1 [Description of the "user" attribute for the "SingleUser" class](#TabCoreClassAttr_DataModel_SingleUser_user)

Table 6.1.30 [User class definitions](#TabCoreClass_DataModel_User)

Table 6.1.30.1 [Description of the "userMasterIdentifier" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_userMasterIdentifier)

Table 6.1.30.2 [Description of the "username" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_username)

Table 6.1.30.3 [Description of the "userIds" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_userIds)

Table 6.1.30.4 [Description of the "enabledUser" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_enabledUser)

Table 6.1.30.5 [Description of the "givenName" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_givenName)

Table 6.1.30.6 [Description of the "familyName" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_familyName)

Table 6.1.30.7 [Description of the "middleName" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_middleName)

Table 6.1.30.8 [Description of the "preferredFirstName" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_preferredFirstName)

Table 6.1.30.9 [Description of the "preferredMiddleName" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_preferredMiddleName)

Table 6.1.30.10 [Description of the "preferredLastName" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_preferredLastName)

Table 6.1.30.11 [Description of the "pronouns" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_pronouns)

Table 6.1.30.12 [Description of the "roles" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_roles)

Table 6.1.30.13 [Description of the "userProfiles" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_userProfiles)

Table 6.1.30.14 [Description of the "primaryOrg" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_primaryOrg)

Table 6.1.30.15 [Description of the "identifier" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_identifier)

Table 6.1.30.16 [Description of the "email" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_email)

Table 6.1.30.17 [Description of the "sms" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_sms)

Table 6.1.30.18 [Description of the "phone" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_phone)

Table 6.1.30.19 [Description of the "agents" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_agents)

Table 6.1.30.20 [Description of the "grades" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_grades)

Table 6.1.30.21 [Description of the "password" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_password)

Table 6.1.30.22 [Description of the "resources" attribute for the "User" class](#TabCoreClassAttr_DataModel_User_resources)

Table 6.1.31 [UserGUIDRef class definitions](#TabCoreClass_DataModel_UserGUIDRef)

Table 6.1.31.1 [Description of the "type" attribute for the "UserGUIDRef" class](#TabCoreClassAttr_DataModel_UserGUIDRef_type)

Table 6.1.32 [UserId class definitions](#TabCoreClass_DataModel_UserId)

Table 6.1.32.1 [Description of the "type" attribute for the "UserId" class](#TabCoreClassAttr_DataModel_UserId_type)

Table 6.1.32.2 [Description of the "identifier" attribute for the "UserId" class](#TabCoreClassAttr_DataModel_UserId_identifier)

Table 6.1.33 [UserProfile class definitions](#TabCoreClass_DataModel_UserProfile)

Table 6.1.33.1 [Description of the "profileId" attribute for the "UserProfile" class](#TabCoreClassAttr_DataModel_UserProfile_profileId)

Table 6.1.33.2 [Description of the "profileType" attribute for the "UserProfile" class](#TabCoreClassAttr_DataModel_UserProfile_profileType)

Table 6.1.33.3 [Description of the "vendorId" attribute for the "UserProfile" class](#TabCoreClassAttr_DataModel_UserProfile_vendorId)

Table 6.1.33.4 [Description of the "applicationId" attribute for the "UserProfile" class](#TabCoreClassAttr_DataModel_UserProfile_applicationId)

Table 6.1.33.5 [Description of the "description" attribute for the "UserProfile" class](#TabCoreClassAttr_DataModel_UserProfile_description)

Table 6.1.33.6 [Description of the "credentials" attribute for the "UserProfile" class](#TabCoreClassAttr_DataModel_UserProfile_credentials)

Table 6.1.34 [UserSet class definitions](#TabCoreClass_DataModel_UserSet)

Table 6.1.34.1 [Description of the "users" attribute for the "UserSet" class](#TabCoreClassAttr_DataModel_UserSet_users)

Table 6.1.35 [imsx_CodeMinor class definitions](#TabCoreClass_DataModel_imsx_CodeMinor)

Table 6.1.35.1 [Description of the "imsx_codeMinorField" attribute for the "imsx_CodeMinor" class](#TabCoreClassAttr_DataModel_imsx_CodeMinor_imsx_codeMinorField)

Table 6.1.36 [imsx_CodeMinorField class definitions](#TabCoreClass_DataModel_imsx_CodeMinorField)

Table 6.1.36.1 [Description of the "imsx_codeMinorFieldName" attribute for the "imsx_CodeMinorField" class](#TabCoreClassAttr_DataModel_imsx_CodeMinorField_imsx_codeMinorFieldName)

Table 6.1.36.2 [Description of the "imsx_codeMinorFieldValue" attribute for the "imsx_CodeMinorField" class](#TabCoreClassAttr_DataModel_imsx_CodeMinorField_imsx_codeMinorFieldValue)

Table 6.1.37 [imsx_StatusInfo class definitions](#TabCoreClass_DataModel_imsx_StatusInfo)

Table 6.1.37.1 [Description of the "imsx_codeMajor" attribute for the "imsx_StatusInfo" class](#TabCoreClassAttr_DataModel_imsx_StatusInfo_imsx_codeMajor)

Table 6.1.37.2 [Description of the "imsx_severity" attribute for the "imsx_StatusInfo" class](#TabCoreClassAttr_DataModel_imsx_StatusInfo_imsx_severity)

Table 6.1.37.3 [Description of the "imsx_description" attribute for the "imsx_StatusInfo" class](#TabCoreClassAttr_DataModel_imsx_StatusInfo_imsx_description)

Table 6.1.37.4 [Description of the "imsx_CodeMinor" attribute for the "imsx_StatusInfo" class](#TabCoreClassAttr_DataModel_imsx_StatusInfo_imsx_CodeMinor)

Table 6.2.1 [EnumExtString class definitions](#TabDerivedClass_DataModel_EnumExtString)

Table 6.2.1.1 [Description of the "pattern" attribute for the "EnumExtString" class](#TabDerivedClassAttr_DataModel_EnumExtString_pattern)

Table 6.2.2 [GUID class definitions](#TabDerivedClass_DataModel_GUID)

Table 6.2.3 [Identifier class definitions](#TabDerivedClass_DataModel_Identifier)

Table 6.3.1 [AcadSessionGUIDRefTypeEnum class definitions](#TabEnumeratedClass_DataModel_AcadSessionGUIDRefTypeEnum)

Table 6.3.2 [BaseStatusEnum class definitions](#TabEnumeratedClass_DataModel_BaseStatusEnum)

Table 6.3.3 [ClassGUIDRefTypeEnum class definitions](#TabEnumeratedClass_DataModel_ClassGUIDRefTypeEnum)

Table 6.3.4 [ClassTypeEnum class definitions](#TabEnumeratedClass_DataModel_ClassTypeEnum)

Table 6.3.5 [CourseGUIDRefTypeEnum class definitions](#TabEnumeratedClass_DataModel_CourseGUIDRefTypeEnum)

Table 6.3.6 [EnrolRoleEnum class definitions](#TabEnumeratedClass_DataModel_EnrolRoleEnum)

Table 6.3.7 [GenderEnum class definitions](#TabEnumeratedClass_DataModel_GenderEnum)

Table 6.3.8 [OrgGUIDRefTypeEnum class definitions](#TabEnumeratedClass_DataModel_OrgGUIDRefTypeEnum)

Table 6.3.9 [OrgTypeEnum class definitions](#TabEnumeratedClass_DataModel_OrgTypeEnum)

Table 6.3.10 [ResourceGUIDRefTypeEnum class definitions](#TabEnumeratedClass_DataModel_ResourceGUIDRefTypeEnum)

Table 6.3.11 [RoleEnum class definitions](#TabEnumeratedClass_DataModel_RoleEnum)

Table 6.3.12 [RoleTypeEnum class definitions](#TabEnumeratedClass_DataModel_RoleTypeEnum)

Table 6.3.13 [SessionTypeEnum class definitions](#TabEnumeratedClass_DataModel_SessionTypeEnum)

Table 6.3.14 [TrueFalseEnum class definitions](#TabEnumeratedClass_DataModel_TrueFalseEnum)

Table 6.3.15 [UserGUIDRefTypeEnum class definitions](#TabEnumeratedClass_DataModel_UserGUIDRefTypeEnum)

Table 6.3.16 [imsx_CodeMajorEnum class definitions](#TabEnumeratedClass_DataModel_imsx_CodeMajorEnum)

Table 6.3.17 [imsx_CodeMinorValueEnum class definitions](#TabEnumeratedClass_DataModel_imsx_CodeMinorValueEnum)

Table 6.3.18 [imsx_SeverityEnum class definitions](#TabEnumeratedClass_DataModel_imsx_SeverityEnum)

Table 6.4.1 [ClassTypeEnumExt class description](#TabUnionClass_DataModel_ClassTypeEnumExt)

Table 6.4.2 [EnrolRoleEnumExt class description](#TabUnionClass_DataModel_EnrolRoleEnumExt)

Table 6.4.3 [GenderEnumExt class description](#TabUnionClass_DataModel_GenderEnumExt)

Table 6.4.4 [OrgTypeEnumExt class description](#TabUnionClass_DataModel_OrgTypeEnumExt)

Table 6.4.5 [RoleEnumExt class description](#TabUnionClass_DataModel_RoleEnumExt)

Table 6.4.6 [SessionTypeEnumExt class description](#TabUnionClass_DataModel_SessionTypeEnumExt)

Table 7.1 [Description of the AcademicSession link data class.](#TabLinkData_AcademicSession)

Table 7.2 [Description of the Class link data class.](#TabLinkData_Class)

Table 7.3 [Description of the Course link data class.](#TabLinkData_Course)

Table 7.4 [Description of the Org link data class.](#TabLinkData_Org)

Table 7.5 [Description of the Resource link data class.](#TabLinkData_Resource)

Table 7.6 [Description of the User link data class.](#TabLinkData_User)

Table 7.7 [Description of the UserProfile link data class.](#TabLinkData_UserProfile)

Table A3.1 [The key to the descriptions of data model diagrams](#AppA3.1)

Table A3.2 [The key to the descriptions of the data class tables](#AppA3.2)

Table A3.3 [The key to the descriptions of the data attribute/characteristic tables](#AppA3.3)

Table A3.4 [The key to the descriptions of the enumerated vocabulary tables](#AppA3.4)

Table A3.5 [The key to the descriptions of the external vocabulary tables](#AppA3.5)

Table A3.6 [The key to the descriptions of the import class tables](#AppA3.6)

Table A3.7 [The key to the descriptions of the link data tables](#AppA3.7)

Table A3.8 [The key to the descriptions of the common data model persistent identifier tables](#AppA3.8)

Table B1.1 [Interpretation of the CodeMajor/Severity behavior matrix](#TabStatusCodes_BehaviorMatrix)

Table B1.2 [Definition of the CodeMajor status code values](#TabStatusCodes_CodeMajor)

Table B1.3 [Definition of the Severity status code values](#TabStatusCodes_Severity)

Table B1.4 [Definition of the CodeMinor status code field values](#TabStatusCodes_CodeMinor)

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 1. Introduction

This Section is NOT NORMATIVE.

## 1.1. Scope and Context

This document is the OneRoster 1.2 Rostering Service Model and as such it is used as the basis for the development of the following documents:

- OneRoster 1.2 Rostering REST/JSON Binding 1.0 [\[OR-ROS-RJ-12\]](#Ref_OR-ROS-RJ-12) - the description of the REST/JSON binding, including the OpenAPI description, for the Information Model;
- OneRoster 1.2 Implementation Guide 1.0 [\[OR-IMPL-12\]](#Ref_OR-IMPL-12) - the recommended best practices for implementing the set of OneRoster services;
- OneRoster 1.2 Conformance and Certification 1.0 [\[OR-CERT-12\]](#Ref_OR-CERT-12) - the conformance guidelines for achieving OneRoster Resources certification.

This information model defines the OneRoster Rostering Abstract Application Programming Interface (a-API). This service model is described using the Unified Modeling Language (UML) based upon the 1EdTech Model Driven Specification approach and the associated modelling toolkit [\[I-BAT, 06\]](#Ref_I-BAT06). This means that this specification is based upon the concepts of:

- Interoperability - the OneRoster Rostering service focuses on the exchange of exchange of information about people, classes, courses, organizations and enrollments. There are no definitions in the specification on how the data is managed within the end-systems;
- Service-oriented - the OneRoster Rostering service specification defines the exchange of information in terms of the services being supplied by the collaboration of the systems.

## 1.2. Conventions

All sections marked as non-normative, all authoring guidelines, diagrams (with the exception of the UML diagrams), examples, and notes in this specification are non-normative. Everything else in this specification is normative.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [\[RFC 2119\]](#Ref_RFC2119). This means that from the perspective of conformance:

- IMS considers nonconformant any implementation of this specification that fails to implement a MUST/REQUIRED/SHALL requirement or fails to abide by a MUST NOT/SHALL NOT prohibition;
- SHOULD/SHOULD NOT/RECOMMENDED statements constitute a best practice; ignoring a best practice does not violate conformance but implementers should carefully consdier a decision to disregard such guidance;
- MAY/OPTIONAL statements indicate that implementers are entirely free to choose whether or not to implement the option.

The Conformance and Certification Guide for this specification may introduce greater normative constraints than those defined here for specific service or implementation categories.

The SHOULD/SHOULD NOT/RECOMMENDED statements MUST NOT be used in any document, or section of a document, that is responsible for defining the information model and/or the associated bindings and/or conformance and certification.

## 1.3. Changes in Rostering Service 1.2

The set of changes made between OR 1.1 and OR 1.2 with respect to rostering are:

- The Rostering parts of the OneRoster specification have been separated out into their own Service Model and REST/JSON Binding documents;
- The endpoints have been annotated as '/ims/oneroster/rostering/v1p2' to replace the '/ims/oneroster/v1p1';
- The attributes 'preferredFirstName', 'preferredMiddleName', and 'preferredLastName' have been added to the 'User' class;
- The enumeration vocabulary for the attribute 'sex' in the 'Demographics' class has been extended with the tokens 'other' and 'unspecified';
- The 'userMasterIdentifier' attribute has been added to the 'User' class enable the assignment of a definitive globally unque identifier (not the interoperability 'sourcedId' for the user);
- The 'roles' attribute has been added to the 'User' class and the 'Roles' class has been added to enable the assignment of any combination of role/org/account mappings for a user;
- The 'resources' attribute has been added to the 'User' class to allow identification of the set of resources available to the user;
- The 'role' and 'orgs' attributes have been removed from the 'User' class;
- The 'primaryOrg' attribute has been added to the 'User' class;
- The 'userProfiles' attribute has been added to the 'User' class and the UserProfiles' and 'Credential' classes have been added to enable the assignment of profiles to a user. A profile enables the management of credentials for access to a system;
- The 'ClassTypeEnum', 'GenderEnum', 'OrgTypeEnum', 'RoleEnum' and 'SessionTypeEnum' vocabularies have been made extensible to enable easier profiling and internationalisation;
- All references to the CEDS/SCEDS vocabularies have been removed so that such vocabularies can be replaced by those that are more relevant to a geographic region;
- Use of OAuth 1.0a message signing has been removed. The use of OAuth 2.0 Bearer Tokens (Client Credentials Grant) is required instead. The security architecture has been aligned to the IMS Security Framework [\[Security, 21\]](#Ref_Security21).

## 1.4. Structure of this Document

The structure of the rest of this document is:

|  |  |
|----|----|
| 2\. Use-cases | The set of rostering use-cases that are a supported by this service. Only a one-line summary of each use-case is provided; |
| 3\. Service Architecture and Specification Model | An overview of the service and the underlying service architecture and end-system service objects; |
| 4\. The Behavior Model | The definition of the operations of the service. This focuses on the description of the behaviors supported by the service. The behaviors are grouped as interfaces; |
| 5\. The Interface Data Model | The definition of the data models exchanged between the service End Systems. These are the parameters exchanged across the interoperability interface. These are an abbreviated description with the full set of details in the corresponding data class description; |
| 6\. The Data Model | The definition of the data classes for the full data exchange. This addresses the data classes used to supplement the interface parameters. The descriptions are grouped according to their type e.g. data, enumeration, derived, etc. |
| 7\. Link Data Definitions | The set of descriptions for the link data definitions that are used to establish the intra- and inter- specification relationships; |
| 8\. Extending and Profiling the Service | An explanation of how the service can be extended, using the permitted points of extension and/or profiled. Profiling is the process by which the specification is tailored to a specific set of market/domain requirements; |
| References | The set of cited documents, normative and informative, that are used to support the technical details in this document; |
| Appendix A Modelling Concepts and Terms | An overview of the model driven approach, the concepts and the terms used by IMS to create the service model representations (based upon a profile of UML), the corresponding set of bindings and the accompanying documentation (including this information model); |
| Appendix B Service Status Codes | A summary list of the status codes, and their causes, that can be returned by each of the operations forming the service. These describe the end-to-end status of the transaction. |

## 1.5. Nomenclature

|       |                                          |
|-------|------------------------------------------|
| API   | Application Programming Interface        |
| CEDS  | Common Education Data Standards          |
| GUID  | Globally Unique Identifier               |
| HTTP  | Hypertext Transfer Protocol              |
| I-BAT | IMS Binding Autogeneration Toolkit       |
| IETF  | Internet Engineering Task Force          |
| JSON  | Java Script Object Notation              |
| LIS   | Learning Information Services            |
| NCES  | National Centre for Education Statistics |
| PII   | Personally Identifiable Information      |
| REST  | Representational State Transfer          |
| RFC   | Request for Comments                     |
| TLS   | Transport Layer Security                 |
| UML   | Unified Modeling Language                |
| URI   | Uniform Resource Identifier              |
| URL   | Uniform Resource Locator                 |
| UTC   | Coordinated Universal Time               |
| YAML  | Yet Another Markup Language              |

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 2. Use-cases

This Section is NOT NORMATIVE.

The set of use-cases addressed by the OR Rostering Service are summarised in Table 2.1.

[TABLE]

Table 2.1 - The list of use-cases enabled by this OneRoster service. {.statusCodeTable summary="A brief description of the six uses-cases enabled by using the OneRoster 1.2 Rostering service." title="The list of use-cases enabled by this OneRoster service."}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 3. Service Architecture and Specification Model

This Section is NOT NORMATIVE.

## 3.1. An Abstract Representation

It is important to remember that this document contains a description of the underlying information model in terms of the abstract Application Programming Interface (API). The manner in which this abstract representation is visualized is not intended to dictate the implementation form of the Service. The breakdown of the service into its interface classes is a convenient way to document the set of behaviors. The objective for producing these interfaces is to identify and define the messages that are exchanged between the end-systems to realize the system behaviors required of the service.

The internal organization of an implementation of the full abstract API is beyond the scope of this specification. The only constraint is that the external behavior of the abstract API complies with this specification. This means that a .NET, J2EE, etc. physical implementation of this abstract API does not have to represent the functionality using the same breakdown of operations/methods. This physical implementation is not subject to the conformance specification.

It is important to note that the UML representation of the interfaces is used to help develop and document the Service Model and various Bindings. It is not a requirement for a system to implement this interface as defined i.e. to use the same parameters, etc. Conformance against this specification will be confirmed by inspecting the appropriate binding of the information model and ensuring that the relevant information is present and that different sequences of activity result in the predicted and mandated behavior. It is essential that the behaviors described by each of the operations are fully supported and that the behaviors described by different sequences are also maintained.

## 3.2. Service Providers and Service Consumers

The basic architectural model for the OR Rostering Service specification is shown in Figure 3.1. In this architecture the scope of the IMS OR Rostering Service specification is shown as the dotted line. The scope of the interoperability is the data and behavioral models of the objects being exchanged.

![Diagram of the OR Rostering service architecture.](files/images/fig3p1_architecturev1.jpg)

Figure 3.1 - The OR Resources service architecture.

It is important to remember that the structure of the exchanged information has NO bearing on how the same information is contained within the 'consumer' and 'provider' OR Rostering systems (the OR Rostering repositories in the two end-systems). It is simply a representation of the data used to facilitate exchange between the end-systems. The only constraint on the end-system repositories is that they provide data persistence consistent with the required behavior.

## 3.3. Service Objects

The set of single objects that can be exchanged between OR Rostering end-systems are:

- An 'academicSession' - a duration over which teaching and learning occurs. This includes a 'term' or 'gradingPeriod' which are types of 'academicSession';
- A 'class' - a teaching activity for a course. Each course will be taught through one or more classes;
- A 'course' - a course of study that, typically, has a shared curriculum although it may be taught to different students by different teachers;
- A 'demographics' - the set of demographics information for a user;
- An 'enrollment' - a user is enrolled on a class delivered by an 'org';
- An 'org' - the information about an organization. This includes a 'school' which is a type of 'org';
- A 'user' - the information about a user. This includes a 'student' or 'teacher' who are types of 'user'. This information includes the roles for the user in the corresponding 'orgs' and the set of userProfiles for a user on the various systems/tools/apps that could be used.

The set of collection objects that can be exchanged between OR Rostering end-systems are:

- A collection of 'academicSessions';
- A collection of 'classes';
- A collection of 'courses';
- A collection of 'demographics';
- A collection of 'enrollments';
- A collection of 'orgs';
- A collection of 'users' - this includes the set of roles and userProfiles for each user.

The relationships between the core classes in OR Rostering are shown in Figure 3.2.

![Diagram of the relationships between the core classes in the Rostering data model.](files/images/fig3p2_rostermodelv1.jpg)

Figure 3.2 - The relationships between the core classes in the Rostering data model.

The key relationships shown in Figure 3.2 are:

- A course will be delived by one or more classes. Each course is assigned to a single 'org' and an org' may be responsible for any number of courses;
- A user is enrolled on a class. A user may be enrolled on more than one class and each class will have one or more enrolled users;
- Each class will be delivered in a specific 'academicSession' and any number of classes may be delivered in an 'academicSession';
- Each 'academicSession' will be handled by an 'org' and each 'org' will be responsible for any number of academicSessions;
- Each user may have a demographics description and each demographics is assigned to a single user only;
- A user must have at least one role and each role is assigned in the context of a single org. A user may have many roles in many orgs (denoted by many role-org mappings);
- A user may have one or more profiles and each profile is assigned to a single user. A role may be aligned to a user profile.

## 3.4. Synchronous and Asynchronous Services

The OR Rostering Service is a synchronous service i.e. the consumer is blocked until the response from the provider is received. This means that a consumer can only have one outstanding request with a service provider. The corresponding sequence of actions is shown in Figure 3.3.

![Diagram of the action sequence for the OR Rostering synchronous service.](files/images/fig3p3_syncservicev1.jpg)

Figure 3.3 - The action sequence for the OR Rostering synchronous service.

Figure 3.3 shows the action sequence from the prespective of the consumer but it must be noted that a Service Provider will be expected to support concurrent requests from many consumers.

## 3.5. OneRoster Rostering, Resources and Gradebook Choreography

The rostering data model, and associated services, is the core of the OneRoster specification. Choreography with the other OneRoster services is dependent upon:

- Resources Service - apart from the 'getAllResources()' call, the other Resources Service calls require provision of a 'sourcedId' to identify either the resource itself or the associated class or course or user. Therefore, support for the Resources endpoints should also require support for the OR Rostering endpoints. The Class, Course and User classes contain the set of sourcedIds for the resources associated with the class, course or user retrospectively and so this is the entry point for obtaining the associated resource allocations;
- Gradebook Service - there is a complex relationship between the Rostering and Gradebook Services. The data model for the Gradebook consists of Results, LineItems, Categories and ScoreScales. Many of the Gradebook Service endpoints use the 'sourcedId' for a specific 'class', 'student', teacher', 'academicSesson', etc. Therefore, any system that supports the Gradebook Service should also support the Rostering Service so that knowledge and validation of the associated users, classes, etc. can be undertaken.

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 4. The Behavior Model

This Section is NORMATIVE

## 4.1 Service Definition

The model for the service representation is shown in Figure 4.1 and Table 4.1 (the syntax and semantics for this representation is described in [Appendix A1.1](#AppA1.1)). Following the service definition are the descriptions for the set of corresponding service operations (the syntax and semantics for these descriptions is described in [Appendix A1.2](#AppA1.2)).

![UML model of the service.](files/figures/FigBehavior_Service_OneRosterRosteringService.svg)

Figure 4.1 - Service interface definitions.

| Interface | Description |
|----|----|
| [AcademicSessionsManagement](#Behavior_AcademicSessionsManagement) | This enables the management of academic sessions i.e. periods of academic activity. |
| [ClassesManagement](#Behavior_ClassesManagement) | This enables the management of Classes i.e. scheduled learning of courses. |
| [CoursesManagement](#Behavior_CoursesManagement) | This enables the management of Courses i.e. programme of study. |
| [DemographicsManagement](#Behavior_DemographicsManagement) | This enables the management of demographics information (each assigned to a specific user). The sourcedIds for the user and the demograohics records should be the same. |
| [EnrollmentsManagement](#Behavior_EnrollmentsManagement) | This enables the management of the enrollments of users (teachers, students, etc.) on classes supplied by schools. |
| [GradingPeriodsManagement](#Behavior_GradingPeriodsManagement) | This enables the management of grading periods i.e. specific academic sessions. |
| [OrgsManagement](#Behavior_OrgsManagement) | This enables the management of orgs i.e. an organization involved in the learning in some form or other. |
| [SchoolsManagement](#Behavior_SchoolsManagement) | This enables the management of information about schools. A school is a type of 'org'. |
| [StudentsManagement](#Behavior_StudentsManagement) | This enables the management of information about students (a student is a type of 'user'). |
| [TeachersManagement](#Behavior_TeachersManagement) | This enables the management of information about teachers (a teacher is a type of 'user'). |
| [TermsManagement](#Behavior_TermsManagement) | This enables the management of information about terms (a term is a type of 'academicSession'). |
| [UsersManagement](#Behavior_UsersManagement) | This enables the management of information about users (including students and teachers). |

Table 4.1 The set of interfaces. {.operationListTable summary="The list of the interfaces in the service." title="The List of Interfaces"}

## 4.2 AcademicSessionsManagement Interface Description

This enables the management of academic sessions i.e. periods of academic activity.

The set of operations for this interface are summarized in Table 4.2.

| Operation | Description |
|----|----|
| [getAllAcademicSessions](#getAllAcademicSessionsOperation) | To read, get, a collection of academic sessions i.e. all academic sessions. |
| [getAcademicSession](#getAcademicSessionOperation) | To read, get, a specific academic session. If the specified academic session cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.2 The set of operations for the "AcademicSessionsManagement" interface. {.operationListTable summary="The list of the operations in the AcademicSessionsManagement interface." title="List of AcademicSessionsManagement Interface Operations"}

### 4.2.1 "getAllAcademicSessions" Operation

[TABLE]

### 4.2.2 "getAcademicSession" Operation

[TABLE]

## 4.3 ClassesManagement Interface Description

This enables the management of Classes i.e. scheduled learning of courses.

The set of operations for this interface are summarized in Table 4.3.

| Operation | Description |
|----|----|
| [getAllClasses](#getAllClassesOperation) | To read, get, a collection of classes i.e. all classes. |
| [getClass](#getClassOperation) | To read, get, a specific class. If the specified class cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getStudentsForClass](#getStudentsForClassOperation) | To read, get, the collection of students associated with a specific class. If the specified class cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getTeachersForClass](#getTeachersForClassOperation) | To read, get, the collection of teachers associated with a specific class. If the specified class cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.3 The set of operations for the "ClassesManagement" interface. {.operationListTable summary="The list of the operations in the ClassesManagement interface." title="List of ClassesManagement Interface Operations"}

### 4.3.1 "getAllClasses" Operation

[TABLE]

### 4.3.2 "getClass" Operation

[TABLE]

### 4.3.3 "getStudentsForClass" Operation

[TABLE]

### 4.3.4 "getTeachersForClass" Operation

[TABLE]

## 4.4 CoursesManagement Interface Description

This enables the management of Courses i.e. programme of study.

The set of operations for this interface are summarized in Table 4.4.

| Operation | Description |
|----|----|
| [getAllCourses](#getAllCoursesOperation) | To read, get, a collection of courses i.e. all courses. |
| [getCourse](#getCourseOperation) | To read, get, a specific course. If the specified course cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getClassesForCourse](#getClassesForCourseOperation) | To get the set of classes related to a specific course. If the specified course cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.4 The set of operations for the "CoursesManagement" interface. {.operationListTable summary="The list of the operations in the CoursesManagement interface." title="List of CoursesManagement Interface Operations"}

### 4.4.1 "getAllCourses" Operation

[TABLE]

### 4.4.2 "getCourse" Operation

[TABLE]

### 4.4.3 "getClassesForCourse" Operation

[TABLE]

## 4.5 DemographicsManagement Interface Description

This enables the management of demographics information (each assigned to a specific user). The sourcedIds for the user and the demograohics records should be the same.

The set of operations for this interface are summarized in Table 4.5.

| Operation | Description |
|----|----|
| [getAllDemographics](#getAllDemographicsOperation) | To read, get, a collection of demographics i.e. all demographics. |
| [getDemographics](#getDemographicsOperation) | To read, get, a specific user demographics. If the specified user and/or demographics recrds cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.5 The set of operations for the "DemographicsManagement" interface. {.operationListTable summary="The list of the operations in the DemographicsManagement interface." title="List of DemographicsManagement Interface Operations"}

### 4.5.1 "getAllDemographics" Operation

[TABLE]

### 4.5.2 "getDemographics" Operation

[TABLE]

## 4.6 EnrollmentsManagement Interface Description

This enables the management of the enrollments of users (teachers, students, etc.) on classes supplied by schools.

The set of operations for this interface are summarized in Table 4.6.

| Operation | Description |
|----|----|
| [getAllEnrollments](#getAllEnrollmentsOperation) | To read, get, a collection of enrollments i.e. all enrollments. |
| [getEnrollment](#getEnrollmentOperation) | To read, get, a specific enrollment. If the specified enrollment cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.6 The set of operations for the "EnrollmentsManagement" interface. {.operationListTable summary="The list of the operations in the EnrollmentsManagement interface." title="List of EnrollmentsManagement Interface Operations"}

### 4.6.1 "getAllEnrollments" Operation

[TABLE]

### 4.6.2 "getEnrollment" Operation

[TABLE]

## 4.7 GradingPeriodsManagement Interface Description

This enables the management of grading periods i.e. specific academic sessions.

The set of operations for this interface are summarized in Table 4.7.

| Operation | Description |
|----|----|
| [getAllGradingPeriods](#getAllGradingPeriodsOperation) | To read, get, a collection of grading periods i.e. all academic sessions. |
| [getGradingPeriod](#getGradingPeriodOperation) | To read, get, a specific grading period. If the specified grading period cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.7 The set of operations for the "GradingPeriodsManagement" interface. {.operationListTable summary="The list of the operations in the GradingPeriodsManagement interface." title="List of GradingPeriodsManagement Interface Operations"}

### 4.7.1 "getAllGradingPeriods" Operation

[TABLE]

### 4.7.2 "getGradingPeriod" Operation

[TABLE]

## 4.8 OrgsManagement Interface Description

This enables the management of orgs i.e. an organization involved in the learning in some form or other.

The set of operations for this interface are summarized in Table 4.8.

| Operation | Description |
|----|----|
| [getAllOrgs](#getAllOrgsOperation) | To read, get, a collection of orgs i.e. all orgs. |
| [getOrg](#getOrgOperation) | To read, get, a specific org. If the specified org cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.8 The set of operations for the "OrgsManagement" interface. {.operationListTable summary="The list of the operations in the OrgsManagement interface." title="List of OrgsManagement Interface Operations"}

### 4.8.1 "getAllOrgs" Operation

[TABLE]

### 4.8.2 "getOrg" Operation

[TABLE]

## 4.9 SchoolsManagement Interface Description

This enables the management of information about schools. A school is a type of 'org'.

The set of operations for this interface are summarized in Table 4.9.

| Operation | Description |
|----|----|
| [getAllSchools](#getAllSchoolsOperation) | To read, get, a collection of schools i.e. all schools. |
| [getSchool](#getSchoolOperation) | To read, get, a specific school. If the specified school cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getCoursesForSchool](#getCoursesForSchoolOperation) | To read, get, the collection of courses associated with a specific school. If the specified school cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getEnrollmentsForClassInSchool](#getEnrollmentsForClassInSchoolOperation) | To read, get, the collection of enrollments associated with a specific class at a specific school. If the specified school and/or class cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getStudentsForClassInSchool](#getStudentsForClassInSchoolOperation) | To read, get, the collection of students associated with a specific class at a specific school. If the specified school and/or class cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getTeachersForClassInSchool](#getTeachersForClassInSchoolOperation) | To read, get, the collection of teachers associated with a specific class at a specific school. If the specified school and/or class cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getEnrollmentsForSchool](#getEnrollmentsForSchoolOperation) | To read, get, the collection of enrollments associated with a specific school. If the specified school cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getStudentsForSchool](#getStudentsForSchoolOperation) | To read, get, the collection of students associated with a specific school. If the specified school cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getTeachersForSchool](#getTeachersForSchoolOperation) | To read, get, the collection of teachers associated with a specific school. If the specified school cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getTermsForSchool](#getTermsForSchoolOperation) | To read, get, the collection of terms associated with a specific school. If the specified school cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getClassesForSchool](#getClassesForSchoolOperation) | To read, get, the collection of classes associated with a specific school. If the specified school cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.9 The set of operations for the "SchoolsManagement" interface. {.operationListTable summary="The list of the operations in the SchoolsManagement interface." title="List of SchoolsManagement Interface Operations"}

### 4.9.1 "getAllSchools" Operation

[TABLE]

### 4.9.2 "getSchool" Operation

[TABLE]

### 4.9.3 "getCoursesForSchool" Operation

[TABLE]

### 4.9.4 "getEnrollmentsForClassInSchool" Operation

[TABLE]

### 4.9.5 "getStudentsForClassInSchool" Operation

[TABLE]

### 4.9.6 "getTeachersForClassInSchool" Operation

[TABLE]

### 4.9.7 "getEnrollmentsForSchool" Operation

[TABLE]

### 4.9.8 "getStudentsForSchool" Operation

[TABLE]

### 4.9.9 "getTeachersForSchool" Operation

[TABLE]

### 4.9.10 "getTermsForSchool" Operation

[TABLE]

### 4.9.11 "getClassesForSchool" Operation

[TABLE]

## 4.10 StudentsManagement Interface Description

This enables the management of information about students (a student is a type of 'user').

The set of operations for this interface are summarized in Table 4.10.

| Operation | Description |
|----|----|
| [getAllStudents](#getAllStudentsOperation) | To read, get, a collection of students i.e. all students. |
| [getStudent](#getStudentOperation) | To read, get, a specific student. If the specified student cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getClassesForStudent](#getClassesForStudentOperation) | To get the set of classes related to a specific student. If the specified student cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.10 The set of operations for the "StudentsManagement" interface. {.operationListTable summary="The list of the operations in the StudentsManagement interface." title="List of StudentsManagement Interface Operations"}

### 4.10.1 "getAllStudents" Operation

[TABLE]

### 4.10.2 "getStudent" Operation

[TABLE]

### 4.10.3 "getClassesForStudent" Operation

[TABLE]

## 4.11 TeachersManagement Interface Description

This enables the management of information about teachers (a teacher is a type of 'user').

The set of operations for this interface are summarized in Table 4.11.

| Operation | Description |
|----|----|
| [getAllTeachers](#getAllTeachersOperation) | To read, get, a collection of teachers i.e. all teachers. |
| [getTeacher](#getTeacherOperation) | To read, get, a specific teacher. If the specified teacher cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getClassesForTeacher](#getClassesForTeacherOperation) | To get the set of classes related to a specific teacher. If the specified teacher cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.11 The set of operations for the "TeachersManagement" interface. {.operationListTable summary="The list of the operations in the TeachersManagement interface." title="List of TeachersManagement Interface Operations"}

### 4.11.1 "getAllTeachers" Operation

[TABLE]

### 4.11.2 "getTeacher" Operation

[TABLE]

### 4.11.3 "getClassesForTeacher" Operation

[TABLE]

## 4.12 TermsManagement Interface Description

This enables the management of information about terms (a term is a type of 'academicSession').

The set of operations for this interface are summarized in Table 4.12.

| Operation | Description |
|----|----|
| [getAllTerms](#getAllTermsOperation) | To read, get, a collection of terms i.e. all terms. |
| [getTerm](#getTermOperation) | To read, get, a specific term. If the specified term cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getClassesForTerm](#getClassesForTermOperation) | To get the set of classes related to a specific term. If the specified term cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getGradingPeriodsForTerm](#getGradingPeriodsForTermOperation) | To get the set of grading periods related to a specific term. If the specified term cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.12 The set of operations for the "TermsManagement" interface. {.operationListTable summary="The list of the operations in the TermsManagement interface." title="List of TermsManagement Interface Operations"}

### 4.12.1 "getAllTerms" Operation

[TABLE]

### 4.12.2 "getTerm" Operation

[TABLE]

### 4.12.3 "getClassesForTerm" Operation

[TABLE]

### 4.12.4 "getGradingPeriodsForTerm" Operation

[TABLE]

## 4.13 UsersManagement Interface Description

This enables the management of information about users (including students and teachers).

The set of operations for this interface are summarized in Table 4.13.

| Operation | Description |
|----|----|
| [getAllUsers](#getAllUsersOperation) | To read, get, a collection of users i.e. all users (including students and teachers). |
| [getUser](#getUserOperation) | To read, get, a specific user. If the specified user cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |
| [getClassesForUser](#getClassesForUserOperation) | To get the set of classes related to a specific user. If the specified user cannot be identified within the service provider then a status code of 'unknownobject' must be reported. |

Table 4.13 The set of operations for the "UsersManagement" interface. {.operationListTable summary="The list of the operations in the UsersManagement interface." title="List of UsersManagement Interface Operations"}

### 4.13.1 "getAllUsers" Operation

[TABLE]

### 4.13.2 "getUser" Operation

[TABLE]

### 4.13.3 "getClassesForUser" Operation

[TABLE]

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 5. The Interface Data Model

This Section is NORMATIVE

The set of operations described within the behavior model ([The Behavior Model](#Main4)) are based upon class descriptions specific to the parameters of the operations. All parameters are mandatory. The syntax and semantics for this representation is described in [Appendix A2](#AppA2).

## 5.1 AcademicSessionSet Class Description

The data model for the "AcademicSessionSet" class is shown in Figure 5.1 and the accompanying definition in Table 5.1.

![UML diagram of the AcademicSessionSet class.](files/figures/FigInterface_Parameter_AcademicSessionSet.svg)

Figure 5.1 - AcademicSessionSet class definitions.

[TABLE]

Table 5.1 Description of the "AcademicSessionSet" class. {.classDescriptionTable summary="The description of the AcademicSessionSet class." title="AcademicSessionSet Class Description"}

### 5.1.1 "academicSessions" Attribute Description

The description of the "academicSessions" attribute for the "AcademicSessionSet" class is given in Table 5.1.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | academicSessions |
| Data Type | [AcademicSession](#Data_AcademicSession) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of academicSession instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 5.1.1 Description of the "academicSessions" attribute for the "AcademicSessionSet" class. {.attributeDescriptionTable summary="The description of the academicSessions attribute for the AcademicSessionSet class." title="academicSessions Attribute Description"}

## 5.2 ClassSet Class Description

The data model for the "ClassSet" class is shown in Figure 5.2 and the accompanying definition in Table 5.2.

![UML diagram of the ClassSet class.](files/figures/FigInterface_Parameter_ClassSet.svg)

Figure 5.2 - ClassSet class definitions.

[TABLE]

Table 5.2 Description of the "ClassSet" class. {.classDescriptionTable summary="The description of the ClassSet class." title="ClassSet Class Description"}

### 5.2.1 "classes" Attribute Description

The description of the "classes" attribute for the "ClassSet" class is given in Table 5.2.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | classes |
| Data Type | [Class](#Data_Class) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of class instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 5.2.1 Description of the "classes" attribute for the "ClassSet" class. {.attributeDescriptionTable summary="The description of the classes attribute for the ClassSet class." title="classes Attribute Description"}

## 5.3 CourseSet Class Description

The data model for the "CourseSet" class is shown in Figure 5.3 and the accompanying definition in Table 5.3.

![UML diagram of the CourseSet class.](files/figures/FigInterface_Parameter_CourseSet.svg)

Figure 5.3 - CourseSet class definitions.

[TABLE]

Table 5.3 Description of the "CourseSet" class. {.classDescriptionTable summary="The description of the CourseSet class." title="CourseSet Class Description"}

### 5.3.1 "courses" Attribute Description

The description of the "courses" attribute for the "CourseSet" class is given in Table 5.3.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | courses |
| Data Type | [Course](#Data_Course) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of course instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 5.3.1 Description of the "courses" attribute for the "CourseSet" class. {.attributeDescriptionTable summary="The description of the courses attribute for the CourseSet class." title="courses Attribute Description"}

## 5.4 DemographicsSet Class Description

The data model for the "DemographicsSet" class is shown in Figure 5.4 and the accompanying definition in Table 5.4.

![UML diagram of the DemographicsSet class.](files/figures/FigInterface_Parameter_DemographicsSet.svg)

Figure 5.4 - DemographicsSet class definitions.

[TABLE]

Table 5.4 Description of the "DemographicsSet" class. {.classDescriptionTable summary="The description of the DemographicsSet class." title="DemographicsSet Class Description"}

### 5.4.1 "demographics" Attribute Description

The description of the "demographics" attribute for the "DemographicsSet" class is given in Table 5.4.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | demographics |
| Data Type | [Demographics](#Data_Demographics) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of demographics instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 5.4.1 Description of the "demographics" attribute for the "DemographicsSet" class. {.attributeDescriptionTable summary="The description of the demographics attribute for the DemographicsSet class." title="demographics Attribute Description"}

## 5.5 EnrollmentSet Class Description

The data model for the "EnrollmentSet" class is shown in Figure 5.5 and the accompanying definition in Table 5.5.

![UML diagram of the EnrollmentSet class.](files/figures/FigInterface_Parameter_EnrollmentSet.svg)

Figure 5.5 - EnrollmentSet class definitions.

[TABLE]

Table 5.5 Description of the "EnrollmentSet" class. {.classDescriptionTable summary="The description of the EnrollmentSet class." title="EnrollmentSet Class Description"}

### 5.5.1 "enrollments" Attribute Description

The description of the "enrollments" attribute for the "EnrollmentSet" class is given in Table 5.5.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | enrollments |
| Data Type | [Enrollment](#Data_Enrollment) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of enrollment instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 5.5.1 Description of the "enrollments" attribute for the "EnrollmentSet" class. {.attributeDescriptionTable summary="The description of the enrollments attribute for the EnrollmentSet class." title="enrollments Attribute Description"}

## 5.6 GUID Class Description

The data model for the "GUID" class is shown in Figure 5.6 and the accompanying definition in Table 5.6.

![UML diagram of the GUID class.](files/figures/FigInterface_Parameter_GUID.svg)

Figure 5.6 - GUID class definitions.

[TABLE]

Table 5.6 Description of the "GUID" class. {.classDescriptionTable summary="The description of the GUID class." title="GUID Class Description"}

## 5.7 OrgSet Class Description

The data model for the "OrgSet" class is shown in Figure 5.7 and the accompanying definition in Table 5.7.

![UML diagram of the OrgSet class.](files/figures/FigInterface_Parameter_OrgSet.svg)

Figure 5.7 - OrgSet class definitions.

[TABLE]

Table 5.7 Description of the "OrgSet" class. {.classDescriptionTable summary="The description of the OrgSet class." title="OrgSet Class Description"}

### 5.7.1 "orgs" Attribute Description

The description of the "orgs" attribute for the "OrgSet" class is given in Table 5.7.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | orgs |
| Data Type | [Org](#Data_Org) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of org instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 5.7.1 Description of the "orgs" attribute for the "OrgSet" class. {.attributeDescriptionTable summary="The description of the orgs attribute for the OrgSet class." title="orgs Attribute Description"}

## 5.8 SingleAcademicSession Class Description

The data model for the "SingleAcademicSession" class is shown in Figure 5.8 and the accompanying definition in Table 5.8.

![UML diagram of the SingleAcademicSession class.](files/figures/FigInterface_Parameter_SingleAcademicSession.svg)

Figure 5.8 - SingleAcademicSession class definitions.

[TABLE]

Table 5.8 Description of the "SingleAcademicSession" class. {.classDescriptionTable summary="The description of the SingleAcademicSession class." title="SingleAcademicSession Class Description"}

### 5.8.1 "academicSession" Attribute Description

The description of the "academicSession" attribute for the "SingleAcademicSession" class is given in Table 5.8.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | academicSession |
| Data Type | [AcademicSession](#Data_AcademicSession) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single academicSession for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 5.8.1 Description of the "academicSession" attribute for the "SingleAcademicSession" class. {.attributeDescriptionTable summary="The description of the academicSession attribute for the SingleAcademicSession class." title="academicSession Attribute Description"}

## 5.9 SingleClass Class Description

The data model for the "SingleClass" class is shown in Figure 5.9 and the accompanying definition in Table 5.9.

![UML diagram of the SingleClass class.](files/figures/FigInterface_Parameter_SingleClass.svg)

Figure 5.9 - SingleClass class definitions.

[TABLE]

Table 5.9 Description of the "SingleClass" class. {.classDescriptionTable summary="The description of the SingleClass class." title="SingleClass Class Description"}

### 5.9.1 "class" Attribute Description

The description of the "class" attribute for the "SingleClass" class is given in Table 5.9.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | class |
| Data Type | [Class](#Data_Class) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single class for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 5.9.1 Description of the "class" attribute for the "SingleClass" class. {.attributeDescriptionTable summary="The description of the class attribute for the SingleClass class." title="class Attribute Description"}

## 5.10 SingleCourse Class Description

The data model for the "SingleCourse" class is shown in Figure 5.10 and the accompanying definition in Table 5.10.

![UML diagram of the SingleCourse class.](files/figures/FigInterface_Parameter_SingleCourse.svg)

Figure 5.10 - SingleCourse class definitions.

[TABLE]

Table 5.10 Description of the "SingleCourse" class. {.classDescriptionTable summary="The description of the SingleCourse class." title="SingleCourse Class Description"}

### 5.10.1 "course" Attribute Description

The description of the "course" attribute for the "SingleCourse" class is given in Table 5.10.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | course |
| Data Type | [Course](#Data_Course) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single course for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 5.10.1 Description of the "course" attribute for the "SingleCourse" class. {.attributeDescriptionTable summary="The description of the course attribute for the SingleCourse class." title="course Attribute Description"}

## 5.11 SingleDemographics Class Description

The data model for the "SingleDemographics" class is shown in Figure 5.11 and the accompanying definition in Table 5.11.

![UML diagram of the SingleDemographics class.](files/figures/FigInterface_Parameter_SingleDemographics.svg)

Figure 5.11 - SingleDemographics class definitions.

[TABLE]

Table 5.11 Description of the "SingleDemographics" class. {.classDescriptionTable summary="The description of the SingleDemographics class." title="SingleDemographics Class Description"}

### 5.11.1 "demographics" Attribute Description

The description of the "demographics" attribute for the "SingleDemographics" class is given in Table 5.11.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | demographics |
| Data Type | [Demographics](#Data_Demographics) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single demographics for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 5.11.1 Description of the "demographics" attribute for the "SingleDemographics" class. {.attributeDescriptionTable summary="The description of the demographics attribute for the SingleDemographics class." title="demographics Attribute Description"}

## 5.12 SingleEnrollment Class Description

The data model for the "SingleEnrollment" class is shown in Figure 5.12 and the accompanying definition in Table 5.12.

![UML diagram of the SingleEnrollment class.](files/figures/FigInterface_Parameter_SingleEnrollment.svg)

Figure 5.12 - SingleEnrollment class definitions.

[TABLE]

Table 5.12 Description of the "SingleEnrollment" class. {.classDescriptionTable summary="The description of the SingleEnrollment class." title="SingleEnrollment Class Description"}

### 5.12.1 "enrollment" Attribute Description

The description of the "enrollment" attribute for the "SingleEnrollment" class is given in Table 5.12.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | enrollment |
| Data Type | [Enrollment](#Data_Enrollment) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single enrollment for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 5.12.1 Description of the "enrollment" attribute for the "SingleEnrollment" class. {.attributeDescriptionTable summary="The description of the enrollment attribute for the SingleEnrollment class." title="enrollment Attribute Description"}

## 5.13 SingleOrg Class Description

The data model for the "SingleOrg" class is shown in Figure 5.13 and the accompanying definition in Table 5.13.

![UML diagram of the SingleOrg class.](files/figures/FigInterface_Parameter_SingleOrg.svg)

Figure 5.13 - SingleOrg class definitions.

[TABLE]

Table 5.13 Description of the "SingleOrg" class. {.classDescriptionTable summary="The description of the SingleOrg class." title="SingleOrg Class Description"}

### 5.13.1 "org" Attribute Description

The description of the "org" attribute for the "SingleOrg" class is given in Table 5.13.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | org |
| Data Type | [Org](#Data_Org) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single org for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 5.13.1 Description of the "org" attribute for the "SingleOrg" class. {.attributeDescriptionTable summary="The description of the org attribute for the SingleOrg class." title="org Attribute Description"}

## 5.14 SingleUser Class Description

The data model for the "SingleUser" class is shown in Figure 5.14 and the accompanying definition in Table 5.14.

![UML diagram of the SingleUser class.](files/figures/FigInterface_Parameter_SingleUser.svg)

Figure 5.14 - SingleUser class definitions.

[TABLE]

Table 5.14 Description of the "SingleUser" class. {.classDescriptionTable summary="The description of the SingleUser class." title="SingleUser Class Description"}

### 5.14.1 "user" Attribute Description

The description of the "user" attribute for the "SingleUser" class is given in Table 5.14.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | user |
| Data Type | [User](#Data_User) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single user for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 5.14.1 Description of the "user" attribute for the "SingleUser" class. {.attributeDescriptionTable summary="The description of the user attribute for the SingleUser class." title="user Attribute Description"}

## 5.15 UserSet Class Description

The data model for the "UserSet" class is shown in Figure 5.15 and the accompanying definition in Table 5.15.

![UML diagram of the UserSet class.](files/figures/FigInterface_Parameter_UserSet.svg)

Figure 5.15 - UserSet class definitions.

[TABLE]

Table 5.15 Description of the "UserSet" class. {.classDescriptionTable summary="The description of the UserSet class." title="UserSet Class Description"}

### 5.15.1 "users" Attribute Description

The description of the "users" attribute for the "UserSet" class is given in Table 5.15.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | users |
| Data Type | [User](#Data_User) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of user instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 5.15.1 Description of the "users" attribute for the "UserSet" class. {.attributeDescriptionTable summary="The description of the users attribute for the UserSet class." title="users Attribute Description"}

## 5.16 imsx_StatusInfo Class Description

The data model for the "imsx_StatusInfo" class is shown in Figure 5.16 and the accompanying definition in Table 5.16.

![UML diagram of the imsx_StatusInfo class.](files/figures/FigInterface_Parameter_imsx_StatusInfo.svg)

Figure 5.16 - imsx_StatusInfo class definitions.

[TABLE]

Table 5.16 Description of the "imsx_StatusInfo" class. {.classDescriptionTable summary="The description of the imsx_StatusInfo class." title="imsx_StatusInfo Class Description"}

### 5.16.1 "imsx_codeMajor" Attribute Description

The description of the "imsx_codeMajor" attribute for the "imsx_StatusInfo" class is given in Table 5.16.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_codeMajor |
| Data Type | [imsx_CodeMajorEnum](#Enumerated_imsx_CodeMajorEnum) |
| Value Space | Enumerated value set of: { success \| processing \| failure \| unsupported } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The code major value (from the corresponding enumerated vocabulary). See Appendix B for further information on the interpretation of this set of codes. The permitted vocabulary for the values for the CodeMajor field. |

Table 5.16.1 Description of the "imsx_codeMajor" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_codeMajor attribute for the imsx_StatusInfo class." title="imsx_codeMajor Attribute Description"}

### 5.16.2 "imsx_severity" Attribute Description

The description of the "imsx_severity" attribute for the "imsx_StatusInfo" class is given in Table 5.16.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_severity |
| Data Type | [imsx_SeverityEnum](#Enumerated_imsx_SeverityEnum) |
| Value Space | Enumerated value set of: { status \| warning \| error } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The severity value (from the corresponding enumerated vocabulary). See Appendix B for further information on the interpretation of this set of codes. |

Table 5.16.2 Description of the "imsx_severity" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_severity attribute for the imsx_StatusInfo class." title="imsx_severity Attribute Description"}

### 5.16.3 "imsx_description" Attribute Description

The description of the "imsx_description" attribute for the "imsx_StatusInfo" class is given in Table 5.16.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_description |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | A human readable description supplied by the entity creating the status code information. |

Table 5.16.3 Description of the "imsx_description" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_description attribute for the imsx_StatusInfo class." title="imsx_description Attribute Description"}

### 5.16.4 "imsx_CodeMinor" Attribute Description

The description of the "imsx_CodeMinor" attribute for the "imsx_StatusInfo" class is given in Table 5.16.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_CodeMinor |
| Data Type | [imsx_CodeMinor](#Data_imsx_CodeMinor) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The set of reported code minor status codes. See Appendix B for further information on the interpretation of this set of codes. |

Table 5.16.4 Description of the "imsx_CodeMinor" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_CodeMinor attribute for the imsx_StatusInfo class." title="imsx_CodeMinor Attribute Description"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 6. The Data Model

## 6.1. Data Class Descriptions

This Section is NORMATIVE.

All of the data classes used within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.2](#AppA3.2).

### 6.1.1 AcadSessionGUIDRef Class Description

The data model for the "AcadSessionGUIDRef" class is shown in Figure 6.1.1 and the accompanying definition in Table 6.1.1.

![UML diagram of the AcadSessionGUIDRef class.](files/figures/FigDataClass_DataModel_AcadSessionGUIDRef.svg)

Figure 6.1.1 - AcadSessionGUIDRef class definitions.

[TABLE]

Table 6.1.1 Description of the "AcadSessionGUIDRef" class. {.classDescriptionTable summary="The description of the AcadSessionGUIDRef class." title="AcadSessionGUIDRef Class Description"}

#### 6.1.1.1 "type" Attribute Description

The description of the "type" attribute for the "AcadSessionGUIDRef" class is given in Table 6.1.1.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | type |
| Data Type | [AcadSessionGUIDRefTypeEnum](#Enumerated_AcadSessionGUIDRefTypeEnum) |
| Value Space | Enumerated value set of: { academicSession } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The type of object being referenced i.e. an 'academicSession'. |

Table 6.1.1.1 Description of the "type" attribute for the "AcadSessionGUIDRef" class. {.attributeDescriptionTable summary="The description of the type attribute for the AcadSessionGUIDRef class." title="type Attribute Description"}

### 6.1.2 AcademicSession Class Description

The data model for the "AcademicSession" class is shown in Figure 6.1.2 and the accompanying definition in Table 6.1.2.

![UML diagram of the AcademicSession class.](files/figures/FigDataClass_DataModel_AcademicSession.svg)

Figure 6.1.2 - AcademicSession class definitions.

[TABLE]

Table 6.1.2 Description of the "AcademicSession" class. {.classDescriptionTable summary="The description of the AcademicSession class." title="AcademicSession Class Description"}

#### 6.1.2.1 "title" Attribute Description

The description of the "title" attribute for the "AcademicSession" class is given in Table 6.1.2.1.

| Descriptor     | Definition                                |
|----------------|-------------------------------------------|
| Attribute Name | title                                     |
| Data Type      | NormalizedString (Primitive-type)         |
| Value Space    | See [Appendix A3.3](#AppA3.3).            |
| Scope          | Local ("-")                               |
| Multiplicity   | \[1\]                                     |
| Description    | The title/label for the academic session. |

Table 6.1.2.1 Description of the "title" attribute for the "AcademicSession" class. {.attributeDescriptionTable summary="The description of the title attribute for the AcademicSession class." title="title Attribute Description"}

#### 6.1.2.2 "startDate" Attribute Description

The description of the "startDate" attribute for the "AcademicSession" class is given in Table 6.1.2.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | startDate |
| Data Type | Date (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The start date for the academic session. The start date is included in the academic session. This is in [\[ISO 8601\]](#Ref_ISO8601) format of 'YYYY-MM-DD'. |

Table 6.1.2.2 Description of the "startDate" attribute for the "AcademicSession" class. {.attributeDescriptionTable summary="The description of the startDate attribute for the AcademicSession class." title="startDate Attribute Description"}

#### 6.1.2.3 "endDate" Attribute Description

The description of the "endDate" attribute for the "AcademicSession" class is given in Table 6.1.2.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | endDate |
| Data Type | Date (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The end date for the academic session. The end date is excluded from the academic session. This is in [\[ISO 8601\]](#Ref_ISO8601) format of 'YYYY-MM-DD'. |

Table 6.1.2.3 Description of the "endDate" attribute for the "AcademicSession" class. {.attributeDescriptionTable summary="The description of the endDate attribute for the AcademicSession class." title="endDate Attribute Description"}

#### 6.1.2.4 "type" Attribute Description

The description of the "type" attribute for the "AcademicSession" class is given in Table 6.1.2.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | type |
| Data Type | [SessionTypeEnumExt](#Union_SessionTypeEnumExt) |
| Value Space | Container \[ Union \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The type of academic session. This is based upon an enumerated vocabulary. |

Table 6.1.2.4 Description of the "type" attribute for the "AcademicSession" class. {.attributeDescriptionTable summary="The description of the type attribute for the AcademicSession class." title="type Attribute Description"}

#### 6.1.2.5 "parent" Attribute Description

The description of the "parent" attribute for the "AcademicSession" class is given in Table 6.1.2.5.

[TABLE]

Table 6.1.2.5 Description of the "parent" attribute for the "AcademicSession" class. {.attributeDescriptionTable summary="The description of the parent attribute for the AcademicSession class." title="parent Attribute Description"}

#### 6.1.2.6 "children" Attribute Description

The description of the "children" attribute for the "AcademicSession" class is given in Table 6.1.2.6.

[TABLE]

Table 6.1.2.6 Description of the "children" attribute for the "AcademicSession" class. {.attributeDescriptionTable summary="The description of the children attribute for the AcademicSession class." title="children Attribute Description"}

#### 6.1.2.7 "schoolYear" Attribute Description

The description of the "schoolYear" attribute for the "AcademicSession" class is given in Table 6.1.2.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | schoolYear |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The school year for the academic session. This year should include the school year end e.g. 2014. This is in the [\[ISO 8601\]](#Ref_ISO8601) format of 'YYYY'. |

Table 6.1.2.7 Description of the "schoolYear" attribute for the "AcademicSession" class. {.attributeDescriptionTable summary="The description of the schoolYear attribute for the AcademicSession class." title="schoolYear Attribute Description"}

### 6.1.3 AcademicSessionSet Class Description

The data model for the "AcademicSessionSet" class is shown in Figure 6.1.3 and the accompanying definition in Table 6.1.3.

![UML diagram of the AcademicSessionSet class.](files/figures/FigDataClass_DataModel_AcademicSessionSet.svg)

Figure 6.1.3 - AcademicSessionSet class definitions.

[TABLE]

Table 6.1.3 Description of the "AcademicSessionSet" class. {.classDescriptionTable summary="The description of the AcademicSessionSet class." title="AcademicSessionSet Class Description"}

#### 6.1.3.1 "academicSessions" Attribute Description

The description of the "academicSessions" attribute for the "AcademicSessionSet" class is given in Table 6.1.3.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | academicSessions |
| Data Type | [AcademicSession](#Data_AcademicSession) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of academicSession instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 6.1.3.1 Description of the "academicSessions" attribute for the "AcademicSessionSet" class. {.attributeDescriptionTable summary="The description of the academicSessions attribute for the AcademicSessionSet class." title="academicSessions Attribute Description"}

### 6.1.4 Base Class Description

The data model for the "Base" class is shown in Figure 6.1.4 and the accompanying definition in Table 6.1.4.

![UML diagram of the Base class.](files/figures/FigDataClass_DataModel_Base.svg)

Figure 6.1.4 - Base class definitions.

[TABLE]

Table 6.1.4 Description of the "Base" class. {.classDescriptionTable summary="The description of the Base class." title="Base Class Description"}

#### 6.1.4.1 "sourcedId" Attribute Description

The description of the "sourcedId" attribute for the "Base" class is given in Table 6.1.4.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | sourcedId |
| Data Type | [GUID](#Derived_GUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The sourcedId of the object. All objects MUST be identified by a Source Identifier. This is a GUID System ID for an object. This is the GUID that SYSTEMS will refer to when making API calls, or when needing to identify an object. It is RECOMMENDED that systems are able to map whichever local ids (e.g. database key fields) they use to SourcedId. The sourcedId of an object is considered an addressable property of an entity and as such will not be treated as Personally Identifiable Information (PII) by certified products. Therefore, as a part of certification, vendors will be required to declare that they will notify customers via documentation or other formal and documented agreement that sourcedIds should never contain PII in general, but particularly users. This means that if a customer includes a student name in an enrollment.sourcedId, it will not fall to any certified product to protect the enrollment.sourcedId as PII, or even the userSourcedId field in the enrollment record. |

Table 6.1.4.1 Description of the "sourcedId" attribute for the "Base" class. {.attributeDescriptionTable summary="The description of the sourcedId attribute for the Base class." title="sourcedId Attribute Description"}

#### 6.1.4.2 "status" Attribute Description

The description of the "status" attribute for the "Base" class is given in Table 6.1.4.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | status |
| Data Type | [BaseStatusEnum](#Enumerated_BaseStatusEnum) |
| Value Space | Enumerated value set of: { active \| tobedeleted } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | All objects MUST BE either 'active' or 'tobedeleted'. Something which is flagged 'tobedeleted' is to be considered safe to delete. Systems can delete records that are flagged as such if they wish, but they are not under any compulsion to do so. In v1.1 the enumeration value of 'inactive' was removed and so for backwards compatibility all such marked objects should be interpreted as 'tobedeleted'. |

Table 6.1.4.2 Description of the "status" attribute for the "Base" class. {.attributeDescriptionTable summary="The description of the status attribute for the Base class." title="status Attribute Description"}

#### 6.1.4.3 "dateLastModified" Attribute Description

The description of the "dateLastModified" attribute for the "Base" class is given in Table 6.1.4.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | dateLastModified |
| Data Type | DateTime (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | All objects MUST be annotated with the dateTime upon which they were last modified. This enables requesters to query for just the latest objects. DateTimes MUST be expressed in W3C profile of [\[ISO 8601\]](#Ref_ISO8601) and MUST contain the UTC timezone. |

Table 6.1.4.3 Description of the "dateLastModified" attribute for the "Base" class. {.attributeDescriptionTable summary="The description of the dateLastModified attribute for the Base class." title="dateLastModified Attribute Description"}

#### 6.1.4.4 "metadata" Attribute Description

The description of the "metadata" attribute for the "Base" class is given in Table 6.1.4.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | metadata |
| Data Type | [Metadata](#Data_Metadata) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | All objects CAN be extended using the Metadata class. This specification is silent on what implementers may consider to be appropriate extensions. The form of the extension is dependent on the binding technology being used. |

Table 6.1.4.4 Description of the "metadata" attribute for the "Base" class. {.attributeDescriptionTable summary="The description of the metadata attribute for the Base class." title="metadata Attribute Description"}

### 6.1.5 Class Class Description

The data model for the "Class" class is shown in Figure 6.1.5 and the accompanying definition in Table 6.1.5.

![UML diagram of the Class class.](files/figures/FigDataClass_DataModel_Class.svg)

Figure 6.1.5 - Class class definitions.

[TABLE]

Table 6.1.5 Description of the "Class" class. {.classDescriptionTable summary="The description of the Class class." title="Class Class Description"}

#### 6.1.5.1 "title" Attribute Description

The description of the "title" attribute for the "Class" class is given in Table 6.1.5.1.

| Descriptor     | Definition                        |
|----------------|-----------------------------------|
| Attribute Name | title                             |
| Data Type      | NormalizedString (Primitive-type) |
| Value Space    | See [Appendix A3.3](#AppA3.3).    |
| Scope          | Local ("-")                       |
| Multiplicity   | \[1\]                             |
| Description    | The tile/label for the class.     |

Table 6.1.5.1 Description of the "title" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the title attribute for the Class class." title="title Attribute Description"}

#### 6.1.5.2 "classCode" Attribute Description

The description of the "classCode" attribute for the "Class" class is given in Table 6.1.5.2.

| Descriptor     | Definition                        |
|----------------|-----------------------------------|
| Attribute Name | classCode                         |
| Data Type      | NormalizedString (Primitive-type) |
| Value Space    | See [Appendix A3.3](#AppA3.3).    |
| Scope          | Local ("-")                       |
| Multiplicity   | \[0..1\]                          |
| Description    | The class code.                   |

Table 6.1.5.2 Description of the "classCode" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the classCode attribute for the Class class." title="classCode Attribute Description"}

#### 6.1.5.3 "classType" Attribute Description

The description of the "classType" attribute for the "Class" class is given in Table 6.1.5.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | classType |
| Data Type | [ClassTypeEnumExt](#Union_ClassTypeEnumExt) |
| Value Space | Container \[ Union \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The type of class. This is based upon an enumerated vocabulary. |

Table 6.1.5.3 Description of the "classType" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the classType attribute for the Class class." title="classType Attribute Description"}

#### 6.1.5.4 "location" Attribute Description

The description of the "location" attribute for the "Class" class is given in Table 6.1.5.4.

| Descriptor     | Definition                                 |
|----------------|--------------------------------------------|
| Attribute Name | location                                   |
| Data Type      | NormalizedString (Primitive-type)          |
| Value Space    | See [Appendix A3.3](#AppA3.3).             |
| Scope          | Local ("-")                                |
| Multiplicity   | \[0..1\]                                   |
| Description    | The location for the class e.g. 'Room 19'. |

Table 6.1.5.4 Description of the "location" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the location attribute for the Class class." title="location Attribute Description"}

#### 6.1.5.5 "grades" Attribute Description

The description of the "grades" attribute for the "Class" class is given in Table 6.1.5.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | grades |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The grade(s) who attend the class. The permitted vocabulary should be defined as part of the adoption and deployment process. See the Implementation Guide [\[OR-IMPL-12\]](#Ref_OR-IMPL-12) for more details on how to define/use such a vocabulary. |

Table 6.1.5.5 Description of the "grades" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the grades attribute for the Class class." title="grades Attribute Description"}

#### 6.1.5.6 "subjects" Attribute Description

The description of the "subjects" attribute for the "Class" class is given in Table 6.1.5.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | subjects |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The set of subjects addressed by this class e.g. 'chemistry'. |

Table 6.1.5.6 Description of the "subjects" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the subjects attribute for the Class class." title="subjects Attribute Description"}

#### 6.1.5.7 "course" Attribute Description

The description of the "course" attribute for the "Class" class is given in Table 6.1.5.7.

[TABLE]

Table 6.1.5.7 Description of the "course" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the course attribute for the Class class." title="course Attribute Description"}

#### 6.1.5.8 "school" Attribute Description

The description of the "school" attribute for the "Class" class is given in Table 6.1.5.8.

[TABLE]

Table 6.1.5.8 Description of the "school" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the school attribute for the Class class." title="school Attribute Description"}

#### 6.1.5.9 "terms" Attribute Description

The description of the "terms" attribute for the "Class" class is given in Table 6.1.5.9.

[TABLE]

Table 6.1.5.9 Description of the "terms" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the terms attribute for the Class class." title="terms Attribute Description"}

#### 6.1.5.10 "subjectCodes" Attribute Description

The description of the "subjectCodes" attribute for the "Class" class is given in Table 6.1.5.10.

| Descriptor | Definition |
|----|----|
| Attribute Name | subjectCodes |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | This is a machine readable set of codes and the number should match the associated 'subjects' attribute. The vocabulary for this characteristic should be defined as part of the local addition of this specification (see the Implementation Guide [\[OR-IMPL-12\]](#Ref_OR-IMPL-12) for more details). |

Table 6.1.5.10 Description of the "subjectCodes" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the subjectCodes attribute for the Class class." title="subjectCodes Attribute Description"}

#### 6.1.5.11 "periods" Attribute Description

The description of the "periods" attribute for the "Class" class is given in Table 6.1.5.11.

| Descriptor | Definition |
|----|----|
| Attribute Name | periods |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The time slots in the day that the class will be given. Examples are 1 or a list of 1, 3, 5, etc. |

Table 6.1.5.11 Description of the "periods" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the periods attribute for the Class class." title="periods Attribute Description"}

#### 6.1.5.12 "resources" Attribute Description

The description of the "resources" attribute for the "Class" class is given in Table 6.1.5.12.

[TABLE]

Table 6.1.5.12 Description of the "resources" attribute for the "Class" class. {.attributeDescriptionTable summary="The description of the resources attribute for the Class class." title="resources Attribute Description"}

### 6.1.6 ClassGUIDRef Class Description

The data model for the "ClassGUIDRef" class is shown in Figure 6.1.6 and the accompanying definition in Table 6.1.6.

![UML diagram of the ClassGUIDRef class.](files/figures/FigDataClass_DataModel_ClassGUIDRef.svg)

Figure 6.1.6 - ClassGUIDRef class definitions.

[TABLE]

Table 6.1.6 Description of the "ClassGUIDRef" class. {.classDescriptionTable summary="The description of the ClassGUIDRef class." title="ClassGUIDRef Class Description"}

#### 6.1.6.1 "type" Attribute Description

The description of the "type" attribute for the "ClassGUIDRef" class is given in Table 6.1.6.1.

| Descriptor     | Definition                                               |
|----------------|----------------------------------------------------------|
| Attribute Name | type                                                     |
| Data Type      | [ClassGUIDRefTypeEnum](#Enumerated_ClassGUIDRefTypeEnum) |
| Value Space    | Enumerated value set of: { class }                       |
| Scope          | Local ("-")                                              |
| Multiplicity   | \[1\]                                                    |
| Description    | The type of object being referenced i.e. a 'class'.      |

Table 6.1.6.1 Description of the "type" attribute for the "ClassGUIDRef" class. {.attributeDescriptionTable summary="The description of the type attribute for the ClassGUIDRef class." title="type Attribute Description"}

### 6.1.7 ClassSet Class Description

The data model for the "ClassSet" class is shown in Figure 6.1.7 and the accompanying definition in Table 6.1.7.

![UML diagram of the ClassSet class.](files/figures/FigDataClass_DataModel_ClassSet.svg)

Figure 6.1.7 - ClassSet class definitions.

[TABLE]

Table 6.1.7 Description of the "ClassSet" class. {.classDescriptionTable summary="The description of the ClassSet class." title="ClassSet Class Description"}

#### 6.1.7.1 "classes" Attribute Description

The description of the "classes" attribute for the "ClassSet" class is given in Table 6.1.7.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | classes |
| Data Type | [Class](#Data_Class) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of class instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 6.1.7.1 Description of the "classes" attribute for the "ClassSet" class. {.attributeDescriptionTable summary="The description of the classes attribute for the ClassSet class." title="classes Attribute Description"}

### 6.1.8 Course Class Description

The data model for the "Course" class is shown in Figure 6.1.8 and the accompanying definition in Table 6.1.8.

![UML diagram of the Course class.](files/figures/FigDataClass_DataModel_Course.svg)

Figure 6.1.8 - Course class definitions.

[TABLE]

Table 6.1.8 Description of the "Course" class. {.classDescriptionTable summary="The description of the Course class." title="Course Class Description"}

#### 6.1.8.1 "title" Attribute Description

The description of the "title" attribute for the "Course" class is given in Table 6.1.8.1.

| Descriptor     | Definition                        |
|----------------|-----------------------------------|
| Attribute Name | title                             |
| Data Type      | NormalizedString (Primitive-type) |
| Value Space    | See [Appendix A3.3](#AppA3.3).    |
| Scope          | Local ("-")                       |
| Multiplicity   | \[1\]                             |
| Description    | The title of the course.          |

Table 6.1.8.1 Description of the "title" attribute for the "Course" class. {.attributeDescriptionTable summary="The description of the title attribute for the Course class." title="title Attribute Description"}

#### 6.1.8.2 "schoolYear" Attribute Description

The description of the "schoolYear" attribute for the "Course" class is given in Table 6.1.8.2.

[TABLE]

Table 6.1.8.2 Description of the "schoolYear" attribute for the "Course" class. {.attributeDescriptionTable summary="The description of the schoolYear attribute for the Course class." title="schoolYear Attribute Description"}

#### 6.1.8.3 "courseCode" Attribute Description

The description of the "courseCode" attribute for the "Course" class is given in Table 6.1.8.3.

| Descriptor     | Definition                        |
|----------------|-----------------------------------|
| Attribute Name | courseCode                        |
| Data Type      | NormalizedString (Primitive-type) |
| Value Space    | See [Appendix A3.3](#AppA3.3).    |
| Scope          | Local ("-")                       |
| Multiplicity   | \[1\]                             |
| Description    | The assigned course code.         |

Table 6.1.8.3 Description of the "courseCode" attribute for the "Course" class. {.attributeDescriptionTable summary="The description of the courseCode attribute for the Course class." title="courseCode Attribute Description"}

#### 6.1.8.4 "grades" Attribute Description

The description of the "grades" attribute for the "Course" class is given in Table 6.1.8.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | grades |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | Grade(s) for which the class is attended. The permitted vocabulary should be defined as part of the adoption and deployment process. See the Implementation Guide [\[OR-IMPL-12\]](#Ref_OR-IMPL-12) for more details on how to define/use such a vocabulary. |

Table 6.1.8.4 Description of the "grades" attribute for the "Course" class. {.attributeDescriptionTable summary="The description of the grades attribute for the Course class." title="grades Attribute Description"}

#### 6.1.8.5 "subjects" Attribute Description

The description of the "subjects" attribute for the "Course" class is given in Table 6.1.8.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | subjects |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The set of subjects addresse by this course. This is a set of human readable strings. |

Table 6.1.8.5 Description of the "subjects" attribute for the "Course" class. {.attributeDescriptionTable summary="The description of the subjects attribute for the Course class." title="subjects Attribute Description"}

#### 6.1.8.6 "org" Attribute Description

The description of the "org" attribute for the "Course" class is given in Table 6.1.8.6.

[TABLE]

Table 6.1.8.6 Description of the "org" attribute for the "Course" class. {.attributeDescriptionTable summary="The description of the org attribute for the Course class." title="org Attribute Description"}

#### 6.1.8.7 "subjectCodes" Attribute Description

The description of the "subjectCodes" attribute for the "Course" class is given in Table 6.1.8.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | subjectCodes |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | This is a machine readable set of codes and the number should match the associated 'subjects' attribute. The vocabulary for this characteristic should be defined as part of the local addition of this specification (see the Implementation Guide [\[OR-IMPL-12\]](#Ref_OR-IMPL-12) for more details). |

Table 6.1.8.7 Description of the "subjectCodes" attribute for the "Course" class. {.attributeDescriptionTable summary="The description of the subjectCodes attribute for the Course class." title="subjectCodes Attribute Description"}

#### 6.1.8.8 "resources" Attribute Description

The description of the "resources" attribute for the "Course" class is given in Table 6.1.8.8.

[TABLE]

Table 6.1.8.8 Description of the "resources" attribute for the "Course" class. {.attributeDescriptionTable summary="The description of the resources attribute for the Course class." title="resources Attribute Description"}

### 6.1.9 CourseGUIDRef Class Description

The data model for the "CourseGUIDRef" class is shown in Figure 6.1.9 and the accompanying definition in Table 6.1.9.

![UML diagram of the CourseGUIDRef class.](files/figures/FigDataClass_DataModel_CourseGUIDRef.svg)

Figure 6.1.9 - CourseGUIDRef class definitions.

[TABLE]

Table 6.1.9 Description of the "CourseGUIDRef" class. {.classDescriptionTable summary="The description of the CourseGUIDRef class." title="CourseGUIDRef Class Description"}

#### 6.1.9.1 "type" Attribute Description

The description of the "type" attribute for the "CourseGUIDRef" class is given in Table 6.1.9.1.

| Descriptor     | Definition                                                 |
|----------------|------------------------------------------------------------|
| Attribute Name | type                                                       |
| Data Type      | [CourseGUIDRefTypeEnum](#Enumerated_CourseGUIDRefTypeEnum) |
| Value Space    | Enumerated value set of: { course }                        |
| Scope          | Local ("-")                                                |
| Multiplicity   | \[1\]                                                      |
| Description    | The type of object being referenced i.e. a 'course'.       |

Table 6.1.9.1 Description of the "type" attribute for the "CourseGUIDRef" class. {.attributeDescriptionTable summary="The description of the type attribute for the CourseGUIDRef class." title="type Attribute Description"}

### 6.1.10 CourseSet Class Description

The data model for the "CourseSet" class is shown in Figure 6.1.10 and the accompanying definition in Table 6.1.10.

![UML diagram of the CourseSet class.](files/figures/FigDataClass_DataModel_CourseSet.svg)

Figure 6.1.10 - CourseSet class definitions.

[TABLE]

Table 6.1.10 Description of the "CourseSet" class. {.classDescriptionTable summary="The description of the CourseSet class." title="CourseSet Class Description"}

#### 6.1.10.1 "courses" Attribute Description

The description of the "courses" attribute for the "CourseSet" class is given in Table 6.1.10.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | courses |
| Data Type | [Course](#Data_Course) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of course instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 6.1.10.1 Description of the "courses" attribute for the "CourseSet" class. {.attributeDescriptionTable summary="The description of the courses attribute for the CourseSet class." title="courses Attribute Description"}

### 6.1.11 Credential Class Description

The data model for the "Credential" class is shown in Figure 6.1.11 and the accompanying definition in Table 6.1.11.

![UML diagram of the Credential class.](files/figures/FigDataClass_DataModel_Credential.svg)

Figure 6.1.11 - Credential class definitions.

[TABLE]

Table 6.1.11 Description of the "Credential" class. {.classDescriptionTable summary="The description of the Credential class." title="Credential Class Description"}

#### 6.1.11.1 "type" Attribute Description

The description of the "type" attribute for the "Credential" class is given in Table 6.1.11.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | type |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The type of credentials for the profile. This should be indicative of when this specific credential should be used. |

Table 6.1.11.1 Description of the "type" attribute for the "Credential" class. {.attributeDescriptionTable summary="The description of the type attribute for the Credential class." title="type Attribute Description"}

#### 6.1.11.2 "username" Attribute Description

The description of the "username" attribute for the "Credential" class is given in Table 6.1.11.2.

| Descriptor     | Definition                        |
|----------------|-----------------------------------|
| Attribute Name | username                          |
| Data Type      | NormalizedString (Primitive-type) |
| Value Space    | See [Appendix A3.3](#AppA3.3).    |
| Scope          | Local ("-")                       |
| Multiplicity   | \[1\]                             |
| Description    | The username.                     |

Table 6.1.11.2 Description of the "username" attribute for the "Credential" class. {.attributeDescriptionTable summary="The description of the username attribute for the Credential class." title="username Attribute Description"}

#### 6.1.11.3 "password" Attribute Description

The description of the "password" attribute for the "Credential" class is given in Table 6.1.11.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | password |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The password in this set of credentials. Care should be taken to ensure that no unencrypted value is revealed. |

Table 6.1.11.3 Description of the "password" attribute for the "Credential" class. {.attributeDescriptionTable summary="The description of the password attribute for the Credential class." title="password Attribute Description"}

#### 6.1.11.4 "extensions" Attribute Description

The description of the "extensions" attribute for the "Credential" class is given in Table 6.1.11.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | Namespace (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The set of proprietary extensions to enable other important credential information to be supplied. This information will only be relevant in the context of the corresponding system/app/tool. The form of this information is dependent on the type of binding being used. |

Table 6.1.11.4 Description of the "extensions" attribute for the "Credential" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the Credential class." title="extensions Attribute Description"}

### 6.1.12 Demographics Class Description

The data model for the "Demographics" class is shown in Figure 6.1.12 and the accompanying definition in Table 6.1.12.

![UML diagram of the Demographics class.](files/figures/FigDataClass_DataModel_Demographics.svg)

Figure 6.1.12 - Demographics class definitions.

[TABLE]

Table 6.1.12 Description of the "Demographics" class. {.classDescriptionTable summary="The description of the Demographics class." title="Demographics Class Description"}

#### 6.1.12.1 "birthDate" Attribute Description

The description of the "birthDate" attribute for the "Demographics" class is given in Table 6.1.12.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | birthDate |
| Data Type | Date (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | the date of birth. The format is [\[ISO 8601\]](#Ref_ISO8601) of 'YYYY-MM-DD'. |

Table 6.1.12.1 Description of the "birthDate" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the birthDate attribute for the Demographics class." title="birthDate Attribute Description"}

#### 6.1.12.2 "sex" Attribute Description

The description of the "sex" attribute for the "Demographics" class is given in Table 6.1.12.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | sex |
| Data Type | [GenderEnumExt](#Union_GenderEnumExt) |
| Value Space | Container \[ Union \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The sex of the individual. The permitted values are from an enumerated list. |

Table 6.1.12.2 Description of the "sex" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the sex attribute for the Demographics class." title="sex Attribute Description"}

#### 6.1.12.3 "americanIndianOrAlaskaNative" Attribute Description

The description of the "americanIndianOrAlaskaNative" attribute for the "Demographics" class is given in Table 6.1.12.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | americanIndianOrAlaskaNative |
| Data Type | [TrueFalseEnum](#Enumerated_TrueFalseEnum) |
| Value Space | Enumerated value set of: { true \| false } |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | Identification of whether or not the user is an American Indian or Alaska Native ethnicity. |

Table 6.1.12.3 Description of the "americanIndianOrAlaskaNative" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the americanIndianOrAlaskaNative attribute for the Demographics class." title="americanIndianOrAlaskaNative Attribute Description"}

#### 6.1.12.4 "asian" Attribute Description

The description of the "asian" attribute for the "Demographics" class is given in Table 6.1.12.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | asian |
| Data Type | [TrueFalseEnum](#Enumerated_TrueFalseEnum) |
| Value Space | Enumerated value set of: { true \| false } |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | Identification of whether or not the user is of Asian ethnicity. |

Table 6.1.12.4 Description of the "asian" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the asian attribute for the Demographics class." title="asian Attribute Description"}

#### 6.1.12.5 "blackOrAfricanAmerican" Attribute Description

The description of the "blackOrAfricanAmerican" attribute for the "Demographics" class is given in Table 6.1.12.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | blackOrAfricanAmerican |
| Data Type | [TrueFalseEnum](#Enumerated_TrueFalseEnum) |
| Value Space | Enumerated value set of: { true \| false } |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | Identification of whether or not the user is black or African American ethnicity. |

Table 6.1.12.5 Description of the "blackOrAfricanAmerican" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the blackOrAfricanAmerican attribute for the Demographics class." title="blackOrAfricanAmerican Attribute Description"}

#### 6.1.12.6 "nativeHawaiianOrOtherPacificIslander" Attribute Description

The description of the "nativeHawaiianOrOtherPacificIslander" attribute for the "Demographics" class is given in Table 6.1.12.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | nativeHawaiianOrOtherPacificIslander |
| Data Type | [TrueFalseEnum](#Enumerated_TrueFalseEnum) |
| Value Space | Enumerated value set of: { true \| false } |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | Identification of whether or not the user is Native Hawaiian or Other Pacific Islander ethnicity. |

Table 6.1.12.6 Description of the "nativeHawaiianOrOtherPacificIslander" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the nativeHawaiianOrOtherPacificIslander attribute for the Demographics class." title="nativeHawaiianOrOtherPacificIslander Attribute Description"}

#### 6.1.12.7 "white" Attribute Description

The description of the "white" attribute for the "Demographics" class is given in Table 6.1.12.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | white |
| Data Type | [TrueFalseEnum](#Enumerated_TrueFalseEnum) |
| Value Space | Enumerated value set of: { true \| false } |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | Identification of whether or not the user is of white ethnicity. |

Table 6.1.12.7 Description of the "white" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the white attribute for the Demographics class." title="white Attribute Description"}

#### 6.1.12.8 "demographicRaceTwoOrMoreRaces" Attribute Description

The description of the "demographicRaceTwoOrMoreRaces" attribute for the "Demographics" class is given in Table 6.1.12.8.

| Descriptor | Definition |
|----|----|
| Attribute Name | demographicRaceTwoOrMoreRaces |
| Data Type | [TrueFalseEnum](#Enumerated_TrueFalseEnum) |
| Value Space | Enumerated value set of: { true \| false } |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | Identification of whether or not the user has a demographic of two or more race ethnicities. |

Table 6.1.12.8 Description of the "demographicRaceTwoOrMoreRaces" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the demographicRaceTwoOrMoreRaces attribute for the Demographics class." title="demographicRaceTwoOrMoreRaces Attribute Description"}

#### 6.1.12.9 "hispanicOrLatinoEthnicity" Attribute Description

The description of the "hispanicOrLatinoEthnicity" attribute for the "Demographics" class is given in Table 6.1.12.9.

| Descriptor | Definition |
|----|----|
| Attribute Name | hispanicOrLatinoEthnicity |
| Data Type | [TrueFalseEnum](#Enumerated_TrueFalseEnum) |
| Value Space | Enumerated value set of: { true \| false } |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | Identification of whether or not the user is Hispanic or of Latino ethnicity. |

Table 6.1.12.9 Description of the "hispanicOrLatinoEthnicity" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the hispanicOrLatinoEthnicity attribute for the Demographics class." title="hispanicOrLatinoEthnicity Attribute Description"}

#### 6.1.12.10 "countryOfBirthCode" Attribute Description

The description of the "countryOfBirthCode" attribute for the "Demographics" class is given in Table 6.1.12.10.

| Descriptor | Definition |
|----|----|
| Attribute Name | countryOfBirthCode |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The country of birth code. The permitted vocabulary should be defined as part of the adoption and deployment process. See the Implementation Guide [\[OR-IMPL-12\]](#Ref_OR-IMPL-12) for more details on how to define/use such a vocabulary. |

Table 6.1.12.10 Description of the "countryOfBirthCode" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the countryOfBirthCode attribute for the Demographics class." title="countryOfBirthCode Attribute Description"}

#### 6.1.12.11 "stateOfBirthAbbreviation" Attribute Description

The description of the "stateOfBirthAbbreviation" attribute for the "Demographics" class is given in Table 6.1.12.11.

| Descriptor | Definition |
|----|----|
| Attribute Name | stateOfBirthAbbreviation |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The abbreviation for the name of the state (within the United States) or extra-state jurisdiction in which a person was born. The permitted vocabulary should be defined as part of the adoption and deployment process. See the Implementation Guide [\[OR-IMPL-12\]](#Ref_OR-IMPL-12) for more details on how to define/use such a vocabulary. |

Table 6.1.12.11 Description of the "stateOfBirthAbbreviation" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the stateOfBirthAbbreviation attribute for the Demographics class." title="stateOfBirthAbbreviation Attribute Description"}

#### 6.1.12.12 "cityOfBirth" Attribute Description

The description of the "cityOfBirth" attribute for the "Demographics" class is given in Table 6.1.12.12.

| Descriptor     | Definition                                       |
|----------------|--------------------------------------------------|
| Attribute Name | cityOfBirth                                      |
| Data Type      | NormalizedString (Primitive-type)                |
| Value Space    | See [Appendix A3.3](#AppA3.3).                   |
| Scope          | Local ("-")                                      |
| Multiplicity   | \[0..1\]                                         |
| Description    | The name of the city in which the user was born. |

Table 6.1.12.12 Description of the "cityOfBirth" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the cityOfBirth attribute for the Demographics class." title="cityOfBirth Attribute Description"}

#### 6.1.12.13 "publicSchoolResidenceStatus" Attribute Description

The description of the "publicSchoolResidenceStatus" attribute for the "Demographics" class is given in Table 6.1.12.13.

| Descriptor | Definition |
|----|----|
| Attribute Name | publicSchoolResidenceStatus |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | An indication of the location of a person's legal residence relative to (within or outside) the boundaries of the public school attended and its administrative unit. The permitted vocabulary should be defined as part of the adoption and deployment process. See the Implementation Guide [\[OR-IMPL-12\]](#Ref_OR-IMPL-12) for more details on how to define/use such a vocabulary. |

Table 6.1.12.13 Description of the "publicSchoolResidenceStatus" attribute for the "Demographics" class. {.attributeDescriptionTable summary="The description of the publicSchoolResidenceStatus attribute for the Demographics class." title="publicSchoolResidenceStatus Attribute Description"}

### 6.1.13 DemographicsSet Class Description

The data model for the "DemographicsSet" class is shown in Figure 6.1.13 and the accompanying definition in Table 6.1.13.

![UML diagram of the DemographicsSet class.](files/figures/FigDataClass_DataModel_DemographicsSet.svg)

Figure 6.1.13 - DemographicsSet class definitions.

[TABLE]

Table 6.1.13 Description of the "DemographicsSet" class. {.classDescriptionTable summary="The description of the DemographicsSet class." title="DemographicsSet Class Description"}

#### 6.1.13.1 "demographics" Attribute Description

The description of the "demographics" attribute for the "DemographicsSet" class is given in Table 6.1.13.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | demographics |
| Data Type | [Demographics](#Data_Demographics) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of demographics instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 6.1.13.1 Description of the "demographics" attribute for the "DemographicsSet" class. {.attributeDescriptionTable summary="The description of the demographics attribute for the DemographicsSet class." title="demographics Attribute Description"}

### 6.1.14 Enrollment Class Description

The data model for the "Enrollment" class is shown in Figure 6.1.14 and the accompanying definition in Table 6.1.14.

![UML diagram of the Enrollment class.](files/figures/FigDataClass_DataModel_Enrollment.svg)

Figure 6.1.14 - Enrollment class definitions.

[TABLE]

Table 6.1.14 Description of the "Enrollment" class. {.classDescriptionTable summary="The description of the Enrollment class." title="Enrollment Class Description"}

#### 6.1.14.1 "user" Attribute Description

The description of the "user" attribute for the "Enrollment" class is given in Table 6.1.14.1.

[TABLE]

Table 6.1.14.1 Description of the "user" attribute for the "Enrollment" class. {.attributeDescriptionTable summary="The description of the user attribute for the Enrollment class." title="user Attribute Description"}

#### 6.1.14.2 "class" Attribute Description

The description of the "class" attribute for the "Enrollment" class is given in Table 6.1.14.2.

[TABLE]

Table 6.1.14.2 Description of the "class" attribute for the "Enrollment" class. {.attributeDescriptionTable summary="The description of the class attribute for the Enrollment class." title="class Attribute Description"}

#### 6.1.14.3 "school" Attribute Description

The description of the "school" attribute for the "Enrollment" class is given in Table 6.1.14.3.

[TABLE]

Table 6.1.14.3 Description of the "school" attribute for the "Enrollment" class. {.attributeDescriptionTable summary="The description of the school attribute for the Enrollment class." title="school Attribute Description"}

#### 6.1.14.4 "role" Attribute Description

The description of the "role" attribute for the "Enrollment" class is given in Table 6.1.14.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | role |
| Data Type | [EnrolRoleEnumExt](#Union_EnrolRoleEnumExt) |
| Value Space | Container \[ Union \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The role of the user for this class in the school e.g teacher, student, etc. This is from an enumerated vocabulary. |

Table 6.1.14.4 Description of the "role" attribute for the "Enrollment" class. {.attributeDescriptionTable summary="The description of the role attribute for the Enrollment class." title="role Attribute Description"}

#### 6.1.14.5 "primary" Attribute Description

The description of the "primary" attribute for the "Enrollment" class is given in Table 6.1.14.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | primary |
| Data Type | [TrueFalseEnum](#Enumerated_TrueFalseEnum) |
| Value Space | Enumerated value set of: { true \| false } |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | Applicable only to teachers. Only one teacher should be designated as the primary teacher for a class (this value set as 'true') in the period defined by the begin/end dates. |

Table 6.1.14.5 Description of the "primary" attribute for the "Enrollment" class. {.attributeDescriptionTable summary="The description of the primary attribute for the Enrollment class." title="primary Attribute Description"}

#### 6.1.14.6 "beginDate" Attribute Description

The description of the "beginDate" attribute for the "Enrollment" class is given in Table 6.1.14.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | beginDate |
| Data Type | Date (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The start date for the enrollment (inclusive). This date must be within the period of the associated Academic Session for the class (Term/Semester/SchoolYear). Use the [\[ISO 8601\]](#Ref_ISO8601) format of 'YYYY-MM-DD'. |

Table 6.1.14.6 Description of the "beginDate" attribute for the "Enrollment" class. {.attributeDescriptionTable summary="The description of the beginDate attribute for the Enrollment class." title="beginDate Attribute Description"}

#### 6.1.14.7 "endDate" Attribute Description

The description of the "endDate" attribute for the "Enrollment" class is given in Table 6.1.14.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | endDate |
| Data Type | Date (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The end date for the enrollment (exclusive). This date must be within the period of the associated Academic Session for the class (Term/Semester/SchoolYear). Use the [\[ISO 8601\]](#Ref_ISO8601) format of 'YYYY-MM-DD'. |

Table 6.1.14.7 Description of the "endDate" attribute for the "Enrollment" class. {.attributeDescriptionTable summary="The description of the endDate attribute for the Enrollment class." title="endDate Attribute Description"}

### 6.1.15 EnrollmentSet Class Description

The data model for the "EnrollmentSet" class is shown in Figure 6.1.15 and the accompanying definition in Table 6.1.15.

![UML diagram of the EnrollmentSet class.](files/figures/FigDataClass_DataModel_EnrollmentSet.svg)

Figure 6.1.15 - EnrollmentSet class definitions.

[TABLE]

Table 6.1.15 Description of the "EnrollmentSet" class. {.classDescriptionTable summary="The description of the EnrollmentSet class." title="EnrollmentSet Class Description"}

#### 6.1.15.1 "enrollments" Attribute Description

The description of the "enrollments" attribute for the "EnrollmentSet" class is given in Table 6.1.15.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | enrollments |
| Data Type | [Enrollment](#Data_Enrollment) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of enrollment instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 6.1.15.1 Description of the "enrollments" attribute for the "EnrollmentSet" class. {.attributeDescriptionTable summary="The description of the enrollments attribute for the EnrollmentSet class." title="enrollments Attribute Description"}

### 6.1.16 GUIDRef Class Description

The data model for the "GUIDRef" class is shown in Figure 6.1.16 and the accompanying definition in Table 6.1.16.

![UML diagram of the GUIDRef class.](files/figures/FigDataClass_DataModel_GUIDRef.svg)

Figure 6.1.16 - GUIDRef class definitions.

[TABLE]

Table 6.1.16 Description of the "GUIDRef" class. {.classDescriptionTable summary="The description of the GUIDRef class." title="GUIDRef Class Description"}

#### 6.1.16.1 "href" Attribute Description

The description of the "href" attribute for the "GUIDRef" class is given in Table 6.1.16.1.

| Descriptor     | Definition                                       |
|----------------|--------------------------------------------------|
| Attribute Name | href                                             |
| Data Type      | AnyURI (Primitive-type)                          |
| Value Space    | See [Appendix A3.3](#AppA3.3).                   |
| Scope          | Local ("-")                                      |
| Multiplicity   | \[1\]                                            |
| Description    | The URI for the type of object being referenced. |

Table 6.1.16.1 Description of the "href" attribute for the "GUIDRef" class. {.attributeDescriptionTable summary="The description of the href attribute for the GUIDRef class." title="href Attribute Description"}

#### 6.1.16.2 "sourcedId" Attribute Description

The description of the "sourcedId" attribute for the "GUIDRef" class is given in Table 6.1.16.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | sourcedId |
| Data Type | [GUID](#Derived_GUID) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The globally unique identifier of the object being referenced. |

Table 6.1.16.2 Description of the "sourcedId" attribute for the "GUIDRef" class. {.attributeDescriptionTable summary="The description of the sourcedId attribute for the GUIDRef class." title="sourcedId Attribute Description"}

### 6.1.17 Metadata Class Description

The data model for the "Metadata" class is shown in Figure 6.1.17 and the accompanying definition in Table 6.1.17.

![UML diagram of the Metadata class.](files/figures/FigDataClass_DataModel_Metadata.svg)

Figure 6.1.17 - Metadata class definitions.

[TABLE]

Table 6.1.17 Description of the "Metadata" class. {.classDescriptionTable summary="The description of the Metadata class." title="Metadata Class Description"}

#### 6.1.17.1 "extensions" Attribute Description

The description of the "extensions" attribute for the "Metadata" class is given in Table 6.1.17.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | extensions |
| Data Type | Namespace (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Global ("+") |
| Multiplicity | \[0.. unbounded\] |
| Description | The form of the extension is dependent on the binding technology being used. This specification is silent on what implementers may consider to be appropriate extensions. |

Table 6.1.17.1 Description of the "extensions" attribute for the "Metadata" class. {.attributeDescriptionTable summary="The description of the extensions attribute for the Metadata class." title="extensions Attribute Description"}

### 6.1.18 Org Class Description

The data model for the "Org" class is shown in Figure 6.1.18 and the accompanying definition in Table 6.1.18.

![UML diagram of the Org class.](files/figures/FigDataClass_DataModel_Org.svg)

Figure 6.1.18 - Org class definitions.

[TABLE]

Table 6.1.18 Description of the "Org" class. {.classDescriptionTable summary="The description of the Org class." title="Org Class Description"}

#### 6.1.18.1 "name" Attribute Description

The description of the "name" attribute for the "Org" class is given in Table 6.1.18.1.

| Descriptor     | Definition                        |
|----------------|-----------------------------------|
| Attribute Name | name                              |
| Data Type      | NormalizedString (Primitive-type) |
| Value Space    | See [Appendix A3.3](#AppA3.3).    |
| Scope          | Local ("-")                       |
| Multiplicity   | \[1\]                             |
| Description    | The name of the organization.     |

Table 6.1.18.1 Description of the "name" attribute for the "Org" class. {.attributeDescriptionTable summary="The description of the name attribute for the Org class." title="name Attribute Description"}

#### 6.1.18.2 "type" Attribute Description

The description of the "type" attribute for the "Org" class is given in Table 6.1.18.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | type |
| Data Type | [OrgTypeEnumExt](#Union_OrgTypeEnumExt) |
| Value Space | Container \[ Union \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The type of organization. This uses a predefined vocabulary. |

Table 6.1.18.2 Description of the "type" attribute for the "Org" class. {.attributeDescriptionTable summary="The description of the type attribute for the Org class." title="type Attribute Description"}

#### 6.1.18.3 "identifier" Attribute Description

The description of the "identifier" attribute for the "Org" class is given in Table 6.1.18.3.

| Descriptor     | Definition                                           |
|----------------|------------------------------------------------------|
| Attribute Name | identifier                                           |
| Data Type      | [Identifier](#Derived_Identifier)                    |
| Value Space    | Container \[ DerivedType \]                          |
| Scope          | Local ("-")                                          |
| Multiplicity   | \[1\]                                                |
| Description    | Human readable identifier for this org e.g. NCES ID. |

Table 6.1.18.3 Description of the "identifier" attribute for the "Org" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the Org class." title="identifier Attribute Description"}

#### 6.1.18.4 "parent" Attribute Description

The description of the "parent" attribute for the "Org" class is given in Table 6.1.18.4.

[TABLE]

Table 6.1.18.4 Description of the "parent" attribute for the "Org" class. {.attributeDescriptionTable summary="The description of the parent attribute for the Org class." title="parent Attribute Description"}

#### 6.1.18.5 "children" Attribute Description

The description of the "children" attribute for the "Org" class is given in Table 6.1.18.5.

[TABLE]

Table 6.1.18.5 Description of the "children" attribute for the "Org" class. {.attributeDescriptionTable summary="The description of the children attribute for the Org class." title="children Attribute Description"}

### 6.1.19 OrgGUIDRef Class Description

The data model for the "OrgGUIDRef" class is shown in Figure 6.1.19 and the accompanying definition in Table 6.1.19.

![UML diagram of the OrgGUIDRef class.](files/figures/FigDataClass_DataModel_OrgGUIDRef.svg)

Figure 6.1.19 - OrgGUIDRef class definitions.

[TABLE]

Table 6.1.19 Description of the "OrgGUIDRef" class. {.classDescriptionTable summary="The description of the OrgGUIDRef class." title="OrgGUIDRef Class Description"}

#### 6.1.19.1 "type" Attribute Description

The description of the "type" attribute for the "OrgGUIDRef" class is given in Table 6.1.19.1.

| Descriptor     | Definition                                           |
|----------------|------------------------------------------------------|
| Attribute Name | type                                                 |
| Data Type      | [OrgGUIDRefTypeEnum](#Enumerated_OrgGUIDRefTypeEnum) |
| Value Space    | Enumerated value set of: { org }                     |
| Scope          | Local ("-")                                          |
| Multiplicity   | \[1\]                                                |
| Description    | The type of object being referenced i.e. an 'org'.   |

Table 6.1.19.1 Description of the "type" attribute for the "OrgGUIDRef" class. {.attributeDescriptionTable summary="The description of the type attribute for the OrgGUIDRef class." title="type Attribute Description"}

### 6.1.20 OrgSet Class Description

The data model for the "OrgSet" class is shown in Figure 6.1.20 and the accompanying definition in Table 6.1.20.

![UML diagram of the OrgSet class.](files/figures/FigDataClass_DataModel_OrgSet.svg)

Figure 6.1.20 - OrgSet class definitions.

[TABLE]

Table 6.1.20 Description of the "OrgSet" class. {.classDescriptionTable summary="The description of the OrgSet class." title="OrgSet Class Description"}

#### 6.1.20.1 "orgs" Attribute Description

The description of the "orgs" attribute for the "OrgSet" class is given in Table 6.1.20.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | orgs |
| Data Type | [Org](#Data_Org) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of org instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 6.1.20.1 Description of the "orgs" attribute for the "OrgSet" class. {.attributeDescriptionTable summary="The description of the orgs attribute for the OrgSet class." title="orgs Attribute Description"}

### 6.1.21 ResourceGUIDRef Class Description

The data model for the "ResourceGUIDRef" class is shown in Figure 6.1.21 and the accompanying definition in Table 6.1.21.

![UML diagram of the ResourceGUIDRef class.](files/figures/FigDataClass_DataModel_ResourceGUIDRef.svg)

Figure 6.1.21 - ResourceGUIDRef class definitions.

[TABLE]

Table 6.1.21 Description of the "ResourceGUIDRef" class. {.classDescriptionTable summary="The description of the ResourceGUIDRef class." title="ResourceGUIDRef Class Description"}

#### 6.1.21.1 "type" Attribute Description

The description of the "type" attribute for the "ResourceGUIDRef" class is given in Table 6.1.21.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | type |
| Data Type | [ResourceGUIDRefTypeEnum](#Enumerated_ResourceGUIDRefTypeEnum) |
| Value Space | Enumerated value set of: { resource } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The type of object being referenced i.e. a 'resource'. |

Table 6.1.21.1 Description of the "type" attribute for the "ResourceGUIDRef" class. {.attributeDescriptionTable summary="The description of the type attribute for the ResourceGUIDRef class." title="type Attribute Description"}

### 6.1.22 Role Class Description

The data model for the "Role" class is shown in Figure 6.1.22 and the accompanying definition in Table 6.1.22.

![UML diagram of the Role class.](files/figures/FigDataClass_DataModel_Role.svg)

Figure 6.1.22 - Role class definitions.

[TABLE]

Table 6.1.22 Description of the "Role" class. {.classDescriptionTable summary="The description of the Role class." title="Role Class Description"}

#### 6.1.22.1 "roleType" Attribute Description

The description of the "roleType" attribute for the "Role" class is given in Table 6.1.22.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | roleType |
| Data Type | [RoleTypeEnum](#Enumerated_RoleTypeEnum) |
| Value Space | Enumerated value set of: { primary \| secondary } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | Indicates if this role is the primary or secondary role for that org. There MUST be one, and only one, primary role for each org. |

Table 6.1.22.1 Description of the "roleType" attribute for the "Role" class. {.attributeDescriptionTable summary="The description of the roleType attribute for the Role class." title="roleType Attribute Description"}

#### 6.1.22.2 "role" Attribute Description

The description of the "role" attribute for the "Role" class is given in Table 6.1.22.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | role |
| Data Type | [RoleEnumExt](#Union_RoleEnumExt) |
| Value Space | Container \[ Union \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The role of the user in the org. The permitted values are from an enumerated list. |

Table 6.1.22.2 Description of the "role" attribute for the "Role" class. {.attributeDescriptionTable summary="The description of the role attribute for the Role class." title="role Attribute Description"}

#### 6.1.22.3 "org" Attribute Description

The description of the "org" attribute for the "Role" class is given in Table 6.1.22.3.

[TABLE]

Table 6.1.22.3 Description of the "org" attribute for the "Role" class. {.attributeDescriptionTable summary="The description of the org attribute for the Role class." title="org Attribute Description"}

#### 6.1.22.4 "userProfile" Attribute Description

The description of the "userProfile" attribute for the "Role" class is given in Table 6.1.22.4.

[TABLE]

Table 6.1.22.4 Description of the "userProfile" attribute for the "Role" class. {.attributeDescriptionTable summary="The description of the userProfile attribute for the Role class." title="userProfile Attribute Description"}

#### 6.1.22.5 "beginDate" Attribute Description

The description of the "beginDate" attribute for the "Role" class is given in Table 6.1.22.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | beginDate |
| Data Type | Date (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The start date on which the role becomes active (inclusive). |

Table 6.1.22.5 Description of the "beginDate" attribute for the "Role" class. {.attributeDescriptionTable summary="The description of the beginDate attribute for the Role class." title="beginDate Attribute Description"}

#### 6.1.22.6 "endDate" Attribute Description

The description of the "endDate" attribute for the "Role" class is given in Table 6.1.22.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | endDate |
| Data Type | Date (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The end date on which the role becomes inactive (exclusive). |

Table 6.1.22.6 Description of the "endDate" attribute for the "Role" class. {.attributeDescriptionTable summary="The description of the endDate attribute for the Role class." title="endDate Attribute Description"}

### 6.1.23 SingleAcademicSession Class Description

The data model for the "SingleAcademicSession" class is shown in Figure 6.1.23 and the accompanying definition in Table 6.1.23.

![UML diagram of the SingleAcademicSession class.](files/figures/FigDataClass_DataModel_SingleAcademicSession.svg)

Figure 6.1.23 - SingleAcademicSession class definitions.

[TABLE]

Table 6.1.23 Description of the "SingleAcademicSession" class. {.classDescriptionTable summary="The description of the SingleAcademicSession class." title="SingleAcademicSession Class Description"}

#### 6.1.23.1 "academicSession" Attribute Description

The description of the "academicSession" attribute for the "SingleAcademicSession" class is given in Table 6.1.23.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | academicSession |
| Data Type | [AcademicSession](#Data_AcademicSession) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single academicSession for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 6.1.23.1 Description of the "academicSession" attribute for the "SingleAcademicSession" class. {.attributeDescriptionTable summary="The description of the academicSession attribute for the SingleAcademicSession class." title="academicSession Attribute Description"}

### 6.1.24 SingleClass Class Description

The data model for the "SingleClass" class is shown in Figure 6.1.24 and the accompanying definition in Table 6.1.24.

![UML diagram of the SingleClass class.](files/figures/FigDataClass_DataModel_SingleClass.svg)

Figure 6.1.24 - SingleClass class definitions.

[TABLE]

Table 6.1.24 Description of the "SingleClass" class. {.classDescriptionTable summary="The description of the SingleClass class." title="SingleClass Class Description"}

#### 6.1.24.1 "class" Attribute Description

The description of the "class" attribute for the "SingleClass" class is given in Table 6.1.24.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | class |
| Data Type | [Class](#Data_Class) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single class for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 6.1.24.1 Description of the "class" attribute for the "SingleClass" class. {.attributeDescriptionTable summary="The description of the class attribute for the SingleClass class." title="class Attribute Description"}

### 6.1.25 SingleCourse Class Description

The data model for the "SingleCourse" class is shown in Figure 6.1.25 and the accompanying definition in Table 6.1.25.

![UML diagram of the SingleCourse class.](files/figures/FigDataClass_DataModel_SingleCourse.svg)

Figure 6.1.25 - SingleCourse class definitions.

[TABLE]

Table 6.1.25 Description of the "SingleCourse" class. {.classDescriptionTable summary="The description of the SingleCourse class." title="SingleCourse Class Description"}

#### 6.1.25.1 "course" Attribute Description

The description of the "course" attribute for the "SingleCourse" class is given in Table 6.1.25.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | course |
| Data Type | [Course](#Data_Course) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single course for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 6.1.25.1 Description of the "course" attribute for the "SingleCourse" class. {.attributeDescriptionTable summary="The description of the course attribute for the SingleCourse class." title="course Attribute Description"}

### 6.1.26 SingleDemographics Class Description

The data model for the "SingleDemographics" class is shown in Figure 6.1.26 and the accompanying definition in Table 6.1.26.

![UML diagram of the SingleDemographics class.](files/figures/FigDataClass_DataModel_SingleDemographics.svg)

Figure 6.1.26 - SingleDemographics class definitions.

[TABLE]

Table 6.1.26 Description of the "SingleDemographics" class. {.classDescriptionTable summary="The description of the SingleDemographics class." title="SingleDemographics Class Description"}

#### 6.1.26.1 "demographics" Attribute Description

The description of the "demographics" attribute for the "SingleDemographics" class is given in Table 6.1.26.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | demographics |
| Data Type | [Demographics](#Data_Demographics) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single demographics for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 6.1.26.1 Description of the "demographics" attribute for the "SingleDemographics" class. {.attributeDescriptionTable summary="The description of the demographics attribute for the SingleDemographics class." title="demographics Attribute Description"}

### 6.1.27 SingleEnrollment Class Description

The data model for the "SingleEnrollment" class is shown in Figure 6.1.27 and the accompanying definition in Table 6.1.27.

![UML diagram of the SingleEnrollment class.](files/figures/FigDataClass_DataModel_SingleEnrollment.svg)

Figure 6.1.27 - SingleEnrollment class definitions.

[TABLE]

Table 6.1.27 Description of the "SingleEnrollment" class. {.classDescriptionTable summary="The description of the SingleEnrollment class." title="SingleEnrollment Class Description"}

#### 6.1.27.1 "enrollment" Attribute Description

The description of the "enrollment" attribute for the "SingleEnrollment" class is given in Table 6.1.27.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | enrollment |
| Data Type | [Enrollment](#Data_Enrollment) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single enrollment for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 6.1.27.1 Description of the "enrollment" attribute for the "SingleEnrollment" class. {.attributeDescriptionTable summary="The description of the enrollment attribute for the SingleEnrollment class." title="enrollment Attribute Description"}

### 6.1.28 SingleOrg Class Description

The data model for the "SingleOrg" class is shown in Figure 6.1.28 and the accompanying definition in Table 6.1.28.

![UML diagram of the SingleOrg class.](files/figures/FigDataClass_DataModel_SingleOrg.svg)

Figure 6.1.28 - SingleOrg class definitions.

[TABLE]

Table 6.1.28 Description of the "SingleOrg" class. {.classDescriptionTable summary="The description of the SingleOrg class." title="SingleOrg Class Description"}

#### 6.1.28.1 "org" Attribute Description

The description of the "org" attribute for the "SingleOrg" class is given in Table 6.1.28.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | org |
| Data Type | [Org](#Data_Org) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single org for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 6.1.28.1 Description of the "org" attribute for the "SingleOrg" class. {.attributeDescriptionTable summary="The description of the org attribute for the SingleOrg class." title="org Attribute Description"}

### 6.1.29 SingleUser Class Description

The data model for the "SingleUser" class is shown in Figure 6.1.29 and the accompanying definition in Table 6.1.29.

![UML diagram of the SingleUser class.](files/figures/FigDataClass_DataModel_SingleUser.svg)

Figure 6.1.29 - SingleUser class definitions.

[TABLE]

Table 6.1.29 Description of the "SingleUser" class. {.classDescriptionTable summary="The description of the SingleUser class." title="SingleUser Class Description"}

#### 6.1.29.1 "user" Attribute Description

The description of the "user" attribute for the "SingleUser" class is given in Table 6.1.29.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | user |
| Data Type | [User](#Data_User) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The instance of the single user for a message payload. There must be a data payload otherwise an error report payload for the record not being located should be returned. |

Table 6.1.29.1 Description of the "user" attribute for the "SingleUser" class. {.attributeDescriptionTable summary="The description of the user attribute for the SingleUser class." title="user Attribute Description"}

### 6.1.30 User Class Description

The data model for the "User" class is shown in Figure 6.1.30 and the accompanying definition in Table 6.1.30.

![UML diagram of the User class.](files/figures/FigDataClass_DataModel_User.svg)

Figure 6.1.30 - User class definitions.

[TABLE]

Table 6.1.30 Description of the "User" class. {.classDescriptionTable summary="The description of the User class." title="User Class Description"}

#### 6.1.30.1 "userMasterIdentifier" Attribute Description

The description of the "userMasterIdentifier" attribute for the "User" class is given in Table 6.1.30.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | userMasterIdentifier |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The master unique identifier for this user. This is NOT the same as the user's interoperability 'sourcedId'. This should be used to ensure that all of the system identifiers/accounts etc. can be reconciled to the same user. How this identifier is assigned and its format is beyond the scope of this specification. |

Table 6.1.30.1 Description of the "userMasterIdentifier" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the userMasterIdentifier attribute for the User class." title="userMasterIdentifier Attribute Description"}

#### 6.1.30.2 "username" Attribute Description

The description of the "username" attribute for the "User" class is given in Table 6.1.30.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | username |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The user name assigned to the user. NOTE - This has been kept for backwards compatibility with OneRoster 1.1 and the new 'userProfiles' characteristic SHOULD be used instead. |

Table 6.1.30.2 Description of the "username" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the username attribute for the User class." title="username Attribute Description"}

#### 6.1.30.3 "userIds" Attribute Description

The description of the "userIds" attribute for the "User" class is given in Table 6.1.30.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | userIds |
| Data Type | [UserId](#Data_UserId) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The set of external user identifiers that should be used for this user, if for some reason the sourcedId cannot be used. This might be an active directory id, an LTI id, or some other machine-readable identifier that is used for this person. |

Table 6.1.30.3 Description of the "userIds" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the userIds attribute for the User class." title="userIds Attribute Description"}

#### 6.1.30.4 "enabledUser" Attribute Description

The description of the "enabledUser" attribute for the "User" class is given in Table 6.1.30.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | enabledUser |
| Data Type | [TrueFalseEnum](#Enumerated_TrueFalseEnum) |
| Value Space | Enumerated value set of: { true \| false } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | This is used to determine whether or not the record is active in the local system. 'false' denotes that the record is active but system access is curtailed according to the local administration rules. |

Table 6.1.30.4 Description of the "enabledUser" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the enabledUser attribute for the User class." title="enabledUser Attribute Description"}

#### 6.1.30.5 "givenName" Attribute Description

The description of the "givenName" attribute for the "User" class is given in Table 6.1.30.5.

| Descriptor     | Definition                                     |
|----------------|------------------------------------------------|
| Attribute Name | givenName                                      |
| Data Type      | NormalizedString (Primitive-type)              |
| Value Space    | See [Appendix A3.3](#AppA3.3).                 |
| Scope          | Local ("-")                                    |
| Multiplicity   | \[1\]                                          |
| Description    | The given name. Also, known as the first name. |

Table 6.1.30.5 Description of the "givenName" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the givenName attribute for the User class." title="givenName Attribute Description"}

#### 6.1.30.6 "familyName" Attribute Description

The description of the "familyName" attribute for the "User" class is given in Table 6.1.30.6.

| Descriptor     | Definition                                     |
|----------------|------------------------------------------------|
| Attribute Name | familyName                                     |
| Data Type      | NormalizedString (Primitive-type)              |
| Value Space    | See [Appendix A3.3](#AppA3.3).                 |
| Scope          | Local ("-")                                    |
| Multiplicity   | \[1\]                                          |
| Description    | The family name. Also, known as the last name. |

Table 6.1.30.6 Description of the "familyName" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the familyName attribute for the User class." title="familyName Attribute Description"}

#### 6.1.30.7 "middleName" Attribute Description

The description of the "middleName" attribute for the "User" class is given in Table 6.1.30.7.

| Descriptor | Definition |
|----|----|
| Attribute Name | middleName |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The set of middle names. If more than one middle name is needed separate using a space e.g. 'Wingarde Granville'. |

Table 6.1.30.7 Description of the "middleName" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the middleName attribute for the User class." title="middleName Attribute Description"}

#### 6.1.30.8 "preferredFirstName" Attribute Description

The description of the "preferredFirstName" attribute for the "User" class is given in Table 6.1.30.8.

| Descriptor | Definition |
|----|----|
| Attribute Name | preferredFirstName |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The user's preferred first name. This attribute was added in version 1.2. |

Table 6.1.30.8 Description of the "preferredFirstName" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the preferredFirstName attribute for the User class." title="preferredFirstName Attribute Description"}

#### 6.1.30.9 "preferredMiddleName" Attribute Description

The description of the "preferredMiddleName" attribute for the "User" class is given in Table 6.1.30.9.

| Descriptor | Definition |
|----|----|
| Attribute Name | preferredMiddleName |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The user's preferred middle name(s). This attribute was added in version 1.2. |

Table 6.1.30.9 Description of the "preferredMiddleName" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the preferredMiddleName attribute for the User class." title="preferredMiddleName Attribute Description"}

#### 6.1.30.10 "preferredLastName" Attribute Description

The description of the "preferredLastName" attribute for the "User" class is given in Table 6.1.30.10.

| Descriptor | Definition |
|----|----|
| Attribute Name | preferredLastName |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The user's preferred last name. This attribute was added in version 1.2. |

Table 6.1.30.10 Description of the "preferredLastName" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the preferredLastName attribute for the User class." title="preferredLastName Attribute Description"}

#### 6.1.30.11 "pronouns" Attribute Description

The description of the "pronouns" attribute for the "User" class is given in Table 6.1.30.11.

| Descriptor | Definition |
|----|----|
| Attribute Name | pronouns |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The pronoun(s) by which this person is referenced. Examples (in the case of English) include 'she/her/hers', 'he/him/his', 'they/them/theirs', 'ze/hir/hir', 'xe/xir', or a statement that the person's name should be used instead of any pronoun. |

Table 6.1.30.11 Description of the "pronouns" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the pronouns attribute for the User class." title="pronouns Attribute Description"}

#### 6.1.30.12 "roles" Attribute Description

The description of the "roles" attribute for the "User" class is given in Table 6.1.30.12.

| Descriptor | Definition |
|----|----|
| Attribute Name | roles |
| Data Type | [Role](#Data_Role) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[1.. unbounded\] |
| Description | The set of roles for each of the orgs to which the user is affilliated. This is expressed as a set of role/org tuples. |

Table 6.1.30.12 Description of the "roles" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the roles attribute for the User class." title="roles Attribute Description"}

#### 6.1.30.13 "userProfiles" Attribute Description

The description of the "userProfiles" attribute for the "User" class is given in Table 6.1.30.13.

| Descriptor     | Definition                                        |
|----------------|---------------------------------------------------|
| Attribute Name | userProfiles                                      |
| Data Type      | [UserProfile](#Data_UserProfile)                  |
| Value Space    | Container \[ Unordered \]                         |
| Scope          | Local ("-")                                       |
| Multiplicity   | \[0.. unbounded\]                                 |
| Description    | The set of system/app/tool profiles for the user. |

Table 6.1.30.13 Description of the "userProfiles" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the userProfiles attribute for the User class." title="userProfiles Attribute Description"}

#### 6.1.30.14 "primaryOrg" Attribute Description

The description of the "primaryOrg" attribute for the "User" class is given in Table 6.1.30.14.

[TABLE]

Table 6.1.30.14 Description of the "primaryOrg" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the primaryOrg attribute for the User class." title="primaryOrg Attribute Description"}

#### 6.1.30.15 "identifier" Attribute Description

The description of the "identifier" attribute for the "User" class is given in Table 6.1.30.15.

| Descriptor | Definition |
|----|----|
| Attribute Name | identifier |
| Data Type | [Identifier](#Derived_Identifier) |
| Value Space | Container \[ DerivedType \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | An identifier for the user. NOTE - This characteristic is kept for backwards compatibility with OneRoster 1.1/1.0. The 'userIds' characteristic SHOULD be used instead. |

Table 6.1.30.15 Description of the "identifier" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the User class." title="identifier Attribute Description"}

#### 6.1.30.16 "email" Attribute Description

The description of the "email" attribute for the "User" class is given in Table 6.1.30.16.

| Descriptor     | Definition                        |
|----------------|-----------------------------------|
| Attribute Name | email                             |
| Data Type      | NormalizedString (Primitive-type) |
| Value Space    | See [Appendix A3.3](#AppA3.3).    |
| Scope          | Local ("-")                       |
| Multiplicity   | \[0..1\]                          |
| Description    | The email address for the user.   |

Table 6.1.30.16 Description of the "email" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the email attribute for the User class." title="email Attribute Description"}

#### 6.1.30.17 "sms" Attribute Description

The description of the "sms" attribute for the "User" class is given in Table 6.1.30.17.

| Descriptor     | Definition                        |
|----------------|-----------------------------------|
| Attribute Name | sms                               |
| Data Type      | NormalizedString (Primitive-type) |
| Value Space    | See [Appendix A3.3](#AppA3.3).    |
| Scope          | Local ("-")                       |
| Multiplicity   | \[0..1\]                          |
| Description    | The SMS number for the user.      |

Table 6.1.30.17 Description of the "sms" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the sms attribute for the User class." title="sms Attribute Description"}

#### 6.1.30.18 "phone" Attribute Description

The description of the "phone" attribute for the "User" class is given in Table 6.1.30.18.

| Descriptor     | Definition                        |
|----------------|-----------------------------------|
| Attribute Name | phone                             |
| Data Type      | NormalizedString (Primitive-type) |
| Value Space    | See [Appendix A3.3](#AppA3.3).    |
| Scope          | Local ("-")                       |
| Multiplicity   | \[0..1\]                          |
| Description    | The phone number for the user.    |

Table 6.1.30.18 Description of the "phone" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the phone attribute for the User class." title="phone Attribute Description"}

#### 6.1.30.19 "agents" Attribute Description

The description of the "agents" attribute for the "User" class is given in Table 6.1.30.19.

[TABLE]

Table 6.1.30.19 Description of the "agents" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the agents attribute for the User class." title="agents Attribute Description"}

#### 6.1.30.20 "grades" Attribute Description

The description of the "grades" attribute for the "User" class is given in Table 6.1.30.20.

| Descriptor | Definition |
|----|----|
| Attribute Name | grades |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | Grade(s) for which a user with role 'student' is enrolled. The permitted vocabulary should be defined as part of the adoption and deployment process. See the Implementation Guide [\[OR-IMPL-12\]](#Ref_OR-IMPL-12) for more details on how to define/use such a vocabulary. |

Table 6.1.30.20 Description of the "grades" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the grades attribute for the User class." title="grades Attribute Description"}

#### 6.1.30.21 "password" Attribute Description

The description of the "password" attribute for the "User" class is given in Table 6.1.30.21.

| Descriptor | Definition |
|----|----|
| Attribute Name | password |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | A top-level password for the user. Care should be taken when using this field and the password SHOULD be encrypted. |

Table 6.1.30.21 Description of the "password" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the password attribute for the User class." title="password Attribute Description"}

#### 6.1.30.22 "resources" Attribute Description

The description of the "resources" attribute for the "User" class is given in Table 6.1.30.22.

[TABLE]

Table 6.1.30.22 Description of the "resources" attribute for the "User" class. {.attributeDescriptionTable summary="The description of the resources attribute for the User class." title="resources Attribute Description"}

### 6.1.31 UserGUIDRef Class Description

The data model for the "UserGUIDRef" class is shown in Figure 6.1.31 and the accompanying definition in Table 6.1.31.

![UML diagram of the UserGUIDRef class.](files/figures/FigDataClass_DataModel_UserGUIDRef.svg)

Figure 6.1.31 - UserGUIDRef class definitions.

[TABLE]

Table 6.1.31 Description of the "UserGUIDRef" class. {.classDescriptionTable summary="The description of the UserGUIDRef class." title="UserGUIDRef Class Description"}

#### 6.1.31.1 "type" Attribute Description

The description of the "type" attribute for the "UserGUIDRef" class is given in Table 6.1.31.1.

| Descriptor     | Definition                                             |
|----------------|--------------------------------------------------------|
| Attribute Name | type                                                   |
| Data Type      | [UserGUIDRefTypeEnum](#Enumerated_UserGUIDRefTypeEnum) |
| Value Space    | Enumerated value set of: { user }                      |
| Scope          | Local ("-")                                            |
| Multiplicity   | \[1\]                                                  |
| Description    | The type of object being referenced i.e. a 'user'.     |

Table 6.1.31.1 Description of the "type" attribute for the "UserGUIDRef" class. {.attributeDescriptionTable summary="The description of the type attribute for the UserGUIDRef class." title="type Attribute Description"}

### 6.1.32 UserId Class Description

The data model for the "UserId" class is shown in Figure 6.1.32 and the accompanying definition in Table 6.1.32.

![UML diagram of the UserId class.](files/figures/FigDataClass_DataModel_UserId.svg)

Figure 6.1.32 - UserId class definitions.

[TABLE]

Table 6.1.32 Description of the "UserId" class. {.classDescriptionTable summary="The description of the UserId class." title="UserId Class Description"}

#### 6.1.32.1 "type" Attribute Description

The description of the "type" attribute for the "UserId" class is given in Table 6.1.32.1.

| Descriptor     | Definition                                               |
|----------------|----------------------------------------------------------|
| Attribute Name | type                                                     |
| Data Type      | NormalizedString (Primitive-type)                        |
| Value Space    | See [Appendix A3.3](#AppA3.3).                           |
| Scope          | Local ("-")                                              |
| Multiplicity   | \[1\]                                                    |
| Description    | The type of identifier. This is no predefined vocabuary. |

Table 6.1.32.1 Description of the "type" attribute for the "UserId" class. {.attributeDescriptionTable summary="The description of the type attribute for the UserId class." title="type Attribute Description"}

#### 6.1.32.2 "identifier" Attribute Description

The description of the "identifier" attribute for the "UserId" class is given in Table 6.1.32.2.

| Descriptor     | Definition                        |
|----------------|-----------------------------------|
| Attribute Name | identifier                        |
| Data Type      | [Identifier](#Derived_Identifier) |
| Value Space    | Container \[ DerivedType \]       |
| Scope          | Local ("-")                       |
| Multiplicity   | \[1\]                             |
| Description    | The user identifier.              |

Table 6.1.32.2 Description of the "identifier" attribute for the "UserId" class. {.attributeDescriptionTable summary="The description of the identifier attribute for the UserId class." title="identifier Attribute Description"}

### 6.1.33 UserProfile Class Description

The data model for the "UserProfile" class is shown in Figure 6.1.33 and the accompanying definition in Table 6.1.33.

![UML diagram of the UserProfile class.](files/figures/FigDataClass_DataModel_UserProfile.svg)

Figure 6.1.33 - UserProfile class definitions.

[TABLE]

Table 6.1.33 Description of the "UserProfile" class. {.classDescriptionTable summary="The description of the UserProfile class." title="UserProfile Class Description"}

#### 6.1.33.1 "profileId" Attribute Description

The description of the "profileId" attribute for the "UserProfile" class is given in Table 6.1.33.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | profileId |
| Data Type | AnyURI (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The unique identifier for the profile. This does not need to be a globally unique identifier but it must be unique within the scope of the user. |

Table 6.1.33.1 Description of the "profileId" attribute for the "UserProfile" class. {.attributeDescriptionTable summary="The description of the profileId attribute for the UserProfile class." title="profileId Attribute Description"}

#### 6.1.33.2 "profileType" Attribute Description

The description of the "profileType" attribute for the "UserProfile" class is given in Table 6.1.33.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | profileType |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The type of profile. This should be a human readable label that has some significance in the context of the related system, app, tool, etc. |

Table 6.1.33.2 Description of the "profileType" attribute for the "UserProfile" class. {.attributeDescriptionTable summary="The description of the profileType attribute for the UserProfile class." title="profileType Attribute Description"}

#### 6.1.33.3 "vendorId" Attribute Description

The description of the "vendorId" attribute for the "UserProfile" class is given in Table 6.1.33.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | vendorId |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The unique identifier for the vendor of the system, tool, app, etc. which requires the use of this profile. |

Table 6.1.33.3 Description of the "vendorId" attribute for the "UserProfile" class. {.attributeDescriptionTable summary="The description of the vendorId attribute for the UserProfile class." title="vendorId Attribute Description"}

#### 6.1.33.4 "applicationId" Attribute Description

The description of the "applicationId" attribute for the "UserProfile" class is given in Table 6.1.33.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | applicationId |
| Data Type | NormalizedString (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | Identifier for the application associated with the account. The nature, and how this identifier is assigned is not defined by this specification. This may have a value of 'default' to denote this account should be used for default access to all applications related to this vendor. |

Table 6.1.33.4 Description of the "applicationId" attribute for the "UserProfile" class. {.attributeDescriptionTable summary="The description of the applicationId attribute for the UserProfile class." title="applicationId Attribute Description"}

#### 6.1.33.5 "description" Attribute Description

The description of the "description" attribute for the "UserProfile" class is given in Table 6.1.33.5.

| Descriptor | Definition |
|----|----|
| Attribute Name | description |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | A human readable description of the use of the profile. This should not contain any security information for access to the account. |

Table 6.1.33.5 Description of the "description" attribute for the "UserProfile" class. {.attributeDescriptionTable summary="The description of the description attribute for the UserProfile class." title="description Attribute Description"}

#### 6.1.33.6 "credentials" Attribute Description

The description of the "credentials" attribute for the "UserProfile" class is given in Table 6.1.33.6.

| Descriptor | Definition |
|----|----|
| Attribute Name | credentials |
| Data Type | [Credential](#Data_Credential) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The set of credentials that are available for access to this profile. |

Table 6.1.33.6 Description of the "credentials" attribute for the "UserProfile" class. {.attributeDescriptionTable summary="The description of the credentials attribute for the UserProfile class." title="credentials Attribute Description"}

### 6.1.34 UserSet Class Description

The data model for the "UserSet" class is shown in Figure 6.1.34 and the accompanying definition in Table 6.1.34.

![UML diagram of the UserSet class.](files/figures/FigDataClass_DataModel_UserSet.svg)

Figure 6.1.34 - UserSet class definitions.

[TABLE]

Table 6.1.34 Description of the "UserSet" class. {.classDescriptionTable summary="The description of the UserSet class." title="UserSet Class Description"}

#### 6.1.34.1 "users" Attribute Description

The description of the "users" attribute for the "UserSet" class is given in Table 6.1.34.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | users |
| Data Type | [User](#Data_User) |
| Value Space | Container \[ Unordered \] |
| Scope | Local ("-") |
| Multiplicity | \[0.. unbounded\] |
| Description | The collection of user instances. The order is not significant. The corresponding query constraints may result in no instances being returned. |

Table 6.1.34.1 Description of the "users" attribute for the "UserSet" class. {.attributeDescriptionTable summary="The description of the users attribute for the UserSet class." title="users Attribute Description"}

### 6.1.35 imsx_CodeMinor Class Description

The data model for the "imsx_CodeMinor" class is shown in Figure 6.1.35 and the accompanying definition in Table 6.1.35.

![UML diagram of the imsx_CodeMinor class.](files/figures/FigDataClass_DataModel_imsx_CodeMinor.svg)

Figure 6.1.35 - imsx_CodeMinor class definitions.

[TABLE]

Table 6.1.35 Description of the "imsx_CodeMinor" class. {.classDescriptionTable summary="The description of the imsx_CodeMinor class." title="imsx_CodeMinor Class Description"}

#### 6.1.35.1 "imsx_codeMinorField" Attribute Description

The description of the "imsx_codeMinorField" attribute for the "imsx_CodeMinor" class is given in Table 6.1.35.1.

| Descriptor     | Definition                                       |
|----------------|--------------------------------------------------|
| Attribute Name | imsx_codeMinorField                              |
| Data Type      | [imsx_CodeMinorField](#Data_imsx_CodeMinorField) |
| Value Space    | Container \[ Sequence \]                         |
| Scope          | Local ("-")                                      |
| Multiplicity   | \[1.. unbounded\]                                |
| Description    | Each reported code minor status code.            |

Table 6.1.35.1 Description of the "imsx_codeMinorField" attribute for the "imsx_CodeMinor" class. {.attributeDescriptionTable summary="The description of the imsx_codeMinorField attribute for the imsx_CodeMinor class." title="imsx_codeMinorField Attribute Description"}

### 6.1.36 imsx_CodeMinorField Class Description

The data model for the "imsx_CodeMinorField" class is shown in Figure 6.1.36 and the accompanying definition in Table 6.1.36.

![UML diagram of the imsx_CodeMinorField class.](files/figures/FigDataClass_DataModel_imsx_CodeMinorField.svg)

Figure 6.1.36 - imsx_CodeMinorField class definitions.

[TABLE]

Table 6.1.36 Description of the "imsx_CodeMinorField" class. {.classDescriptionTable summary="The description of the imsx_CodeMinorField class." title="imsx_CodeMinorField Class Description"}

#### 6.1.36.1 "imsx_codeMinorFieldName" Attribute Description

The description of the "imsx_codeMinorFieldName" attribute for the "imsx_CodeMinorField" class is given in Table 6.1.36.1.

[TABLE]

Table 6.1.36.1 Description of the "imsx_codeMinorFieldName" attribute for the "imsx_CodeMinorField" class. {.attributeDescriptionTable summary="The description of the imsx_codeMinorFieldName attribute for the imsx_CodeMinorField class." title="imsx_codeMinorFieldName Attribute Description"}

#### 6.1.36.2 "imsx_codeMinorFieldValue" Attribute Description

The description of the "imsx_codeMinorFieldValue" attribute for the "imsx_CodeMinorField" class is given in Table 6.1.36.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_codeMinorFieldValue |
| Data Type | [imsx_CodeMinorValueEnum](#Enumerated_imsx_CodeMinorValueEnum) |
| Value Space | Enumerated value set of: { fullsuccess \| invalid_filter_field \| invalid_selection_field \| invaliddata \| unauthorisedrequest \| forbidden \| server_busy \| unknownobject \| internal_server_error } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The code minor status code (this is a value from the corresponding enumerated vocabulary). |

Table 6.1.36.2 Description of the "imsx_codeMinorFieldValue" attribute for the "imsx_CodeMinorField" class. {.attributeDescriptionTable summary="The description of the imsx_codeMinorFieldValue attribute for the imsx_CodeMinorField class." title="imsx_codeMinorFieldValue Attribute Description"}

### 6.1.37 imsx_StatusInfo Class Description

The data model for the "imsx_StatusInfo" class is shown in Figure 6.1.37 and the accompanying definition in Table 6.1.37.

![UML diagram of the imsx_StatusInfo class.](files/figures/FigDataClass_DataModel_imsx_StatusInfo.svg)

Figure 6.1.37 - imsx_StatusInfo class definitions.

[TABLE]

Table 6.1.37 Description of the "imsx_StatusInfo" class. {.classDescriptionTable summary="The description of the imsx_StatusInfo class." title="imsx_StatusInfo Class Description"}

#### 6.1.37.1 "imsx_codeMajor" Attribute Description

The description of the "imsx_codeMajor" attribute for the "imsx_StatusInfo" class is given in Table 6.1.37.1.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_codeMajor |
| Data Type | [imsx_CodeMajorEnum](#Enumerated_imsx_CodeMajorEnum) |
| Value Space | Enumerated value set of: { success \| processing \| failure \| unsupported } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The code major value (from the corresponding enumerated vocabulary). See Appendix B for further information on the interpretation of this set of codes. The permitted vocabulary for the values for the CodeMajor field. |

Table 6.1.37.1 Description of the "imsx_codeMajor" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_codeMajor attribute for the imsx_StatusInfo class." title="imsx_codeMajor Attribute Description"}

#### 6.1.37.2 "imsx_severity" Attribute Description

The description of the "imsx_severity" attribute for the "imsx_StatusInfo" class is given in Table 6.1.37.2.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_severity |
| Data Type | [imsx_SeverityEnum](#Enumerated_imsx_SeverityEnum) |
| Value Space | Enumerated value set of: { status \| warning \| error } |
| Scope | Local ("-") |
| Multiplicity | \[1\] |
| Description | The severity value (from the corresponding enumerated vocabulary). See Appendix B for further information on the interpretation of this set of codes. |

Table 6.1.37.2 Description of the "imsx_severity" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_severity attribute for the imsx_StatusInfo class." title="imsx_severity Attribute Description"}

#### 6.1.37.3 "imsx_description" Attribute Description

The description of the "imsx_description" attribute for the "imsx_StatusInfo" class is given in Table 6.1.37.3.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_description |
| Data Type | String (Primitive-type) |
| Value Space | See [Appendix A3.3](#AppA3.3). |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | A human readable description supplied by the entity creating the status code information. |

Table 6.1.37.3 Description of the "imsx_description" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_description attribute for the imsx_StatusInfo class." title="imsx_description Attribute Description"}

#### 6.1.37.4 "imsx_CodeMinor" Attribute Description

The description of the "imsx_CodeMinor" attribute for the "imsx_StatusInfo" class is given in Table 6.1.37.4.

| Descriptor | Definition |
|----|----|
| Attribute Name | imsx_CodeMinor |
| Data Type | [imsx_CodeMinor](#Data_imsx_CodeMinor) |
| Value Space | Container \[ Sequence \] |
| Scope | Local ("-") |
| Multiplicity | \[0..1\] |
| Description | The set of reported code minor status codes. See Appendix B for further information on the interpretation of this set of codes. |

Table 6.1.37.4 Description of the "imsx_CodeMinor" attribute for the "imsx_StatusInfo" class. {.attributeDescriptionTable summary="The description of the imsx_CodeMinor attribute for the imsx_StatusInfo class." title="imsx_CodeMinor Attribute Description"}

## 6.2. Derived Class Descriptions

This Section is NORMATIVE.

All of the derived data classes used within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.2](#AppA3.2).

### 6.2.1 EnumExtString Class Description

The data model for the "EnumExtString" class is shown in Figure 6.2.1 and the accompanying definition in Table 6.2.1.

![UML diagram of the EnumExtString class.](files/figures/FigDerivedClass_DataModel_EnumExtString.svg)

Figure 6.2.1 - EnumExtString class definitions.

[TABLE]

Table 6.2.1 Description of the "EnumExtString" class. {.classDescriptionTable summary="The description of the EnumExtString class." title="EnumExtString Class Description"}

#### 6.2.1.1 "pattern" Attribute Description

The description of the "pattern" attribute for the "EnumExtString" class is given in Table 6.2.1.

[TABLE]

Table 6.2.1 Description of the "pattern" attribute for the "EnumExtString" class. {.attributeDescriptionTable summary="The description of the pattern attribute for the EnumExtString class." title="pattern Attribute Description"}

### 6.2.2 GUID Class Description

The data model for the "GUID" class is shown in Figure 6.2.2 and the accompanying definition in Table 6.2.2.

![UML diagram of the GUID class.](files/figures/FigDerivedClass_DataModel_GUID.svg)

Figure 6.2.2 - GUID class definitions.

[TABLE]

Table 6.2.2 Description of the "GUID" class. {.classDescriptionTable summary="The description of the GUID class." title="GUID Class Description"}

### 6.2.3 Identifier Class Description

The data model for the "Identifier" class is shown in Figure 6.2.3 and the accompanying definition in Table 6.2.3.

![UML diagram of the Identifier class.](files/figures/FigDerivedClass_DataModel_Identifier.svg)

Figure 6.2.3 - Identifier class definitions.

[TABLE]

Table 6.2.3 Description of the "Identifier" class. {.classDescriptionTable summary="The description of the Identifier class." title="Identifier Class Description"}

## 6.3. Enumerated Vocabulary Descriptions

This Section is NORMATIVE.

All of the enumerated vocabularies used within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.4](#AppA3.4).

### 6.3.1 AcadSessionGUIDRefTypeEnum Vocabulary Description

This is the fixed enumeration for a GUIDRef that points to an 'Academic Session'. The data model for the "AcadSessionGUIDRefTypeEnum" enumerated class is shown in Figure 6.3.1 and the accompanying vocabulary definition in Table 6.3.1.

![UML diagram of the AcadSessionGUIDRefTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_AcadSessionGUIDRefTypeEnum.svg)

Figure 6.3.1 - AcadSessionGUIDRefTypeEnum class definitions.

| Term            | Definition                               |
|-----------------|------------------------------------------|
| academicSession | An object that is an 'Academic Session'. |

Table 6.3.1 Description of the "AcadSessionGUIDRefTypeEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the AcadSessionGUIDRefTypeEnum enumerated class." title="AcadSessionGUIDRefTypeEnum Vocabulary Class Description"}

### 6.3.2 BaseStatusEnum Vocabulary Description

The set of permitted values for the type of status of a record. The data model for the "BaseStatusEnum" enumerated class is shown in Figure 6.3.2 and the accompanying vocabulary definition in Table 6.3.2.

![UML diagram of the BaseStatusEnum class.](files/figures/FigEnumeratedClass_DataModel_BaseStatusEnum.svg)

Figure 6.3.2 - BaseStatusEnum class definitions.

| Term        | Definition                                    |
|-------------|-----------------------------------------------|
| active      | An active record.                             |
| tobedeleted | Denotes that it is safe to delete the record. |

Table 6.3.2 Description of the "BaseStatusEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the BaseStatusEnum enumerated class." title="BaseStatusEnum Vocabulary Class Description"}

### 6.3.3 ClassGUIDRefTypeEnum Vocabulary Description

This is the fixed enumeration for a GUIDRef that points to a 'Class'. The data model for the "ClassGUIDRefTypeEnum" enumerated class is shown in Figure 6.3.3 and the accompanying vocabulary definition in Table 6.3.3.

![UML diagram of the ClassGUIDRefTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_ClassGUIDRefTypeEnum.svg)

Figure 6.3.3 - ClassGUIDRefTypeEnum class definitions.

| Term  | Definition                   |
|-------|------------------------------|
| class | An object that is a 'Class'. |

Table 6.3.3 Description of the "ClassGUIDRefTypeEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the ClassGUIDRefTypeEnum enumerated class." title="ClassGUIDRefTypeEnum Vocabulary Class Description"}

### 6.3.4 ClassTypeEnum Vocabulary Description

The set of permitted values for the type of class. The data model for the "ClassTypeEnum" enumerated class is shown in Figure 6.3.4 and the accompanying vocabulary definition in Table 6.3.4.

![UML diagram of the ClassTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_ClassTypeEnum.svg)

Figure 6.3.4 - ClassTypeEnum class definitions.

| Term      | Definition                                 |
|-----------|--------------------------------------------|
| homeroom  | The homeroom (form) assigned to the class. |
| scheduled | The class as assigned in the timetable.    |

Table 6.3.4 Description of the "ClassTypeEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the ClassTypeEnum enumerated class." title="ClassTypeEnum Vocabulary Class Description"}

### 6.3.5 CourseGUIDRefTypeEnum Vocabulary Description

This is the fixed enumeration for a GUIDRef that points to a 'Course'. The data model for the "CourseGUIDRefTypeEnum" enumerated class is shown in Figure 6.3.5 and the accompanying vocabulary definition in Table 6.3.5.

![UML diagram of the CourseGUIDRefTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_CourseGUIDRefTypeEnum.svg)

Figure 6.3.5 - CourseGUIDRefTypeEnum class definitions.

| Term   | Definition                    |
|--------|-------------------------------|
| course | An object that is a 'Course'. |

Table 6.3.5 Description of the "CourseGUIDRefTypeEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the CourseGUIDRefTypeEnum enumerated class." title="CourseGUIDRefTypeEnum Vocabulary Class Description"}

### 6.3.6 EnrolRoleEnum Vocabulary Description

The set of permitted values for the type of role for an enrollment. The data model for the "EnrolRoleEnum" enumerated class is shown in Figure 6.3.6 and the accompanying vocabulary definition in Table 6.3.6.

![UML diagram of the EnrolRoleEnum class.](files/figures/FigEnumeratedClass_DataModel_EnrolRoleEnum.svg)

Figure 6.3.6 - EnrolRoleEnum class definitions.

| Term | Definition |
|----|----|
| administrator | Someone who has administrative responsibility for the Class. |
| proctor | Exam proctor. |
| student | A student at a organization e.g. School. |
| teacher | A Teacher at organization e.g. School. |

Table 6.3.6 Description of the "EnrolRoleEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the EnrolRoleEnum enumerated class." title="EnrolRoleEnum Vocabulary Class Description"}

### 6.3.7 GenderEnum Vocabulary Description

The set of permitted values for the gender of a user. The data model for the "GenderEnum" enumerated class is shown in Figure 6.3.7 and the accompanying vocabulary definition in Table 6.3.7.

![UML diagram of the GenderEnum class.](files/figures/FigEnumeratedClass_DataModel_GenderEnum.svg)

Figure 6.3.7 - GenderEnum class definitions.

| Term | Definition |
|----|----|
| female | Gender of Female. |
| male | Gender of Male. |
| other | A gender that is known but which is not either Male or Female. Value added in OR 1.2. |
| unspecified | Unspecified as no data entry for this field has been made. Value added in OR 1.2. |

Table 6.3.7 Description of the "GenderEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the GenderEnum enumerated class." title="GenderEnum Vocabulary Class Description"}

### 6.3.8 OrgGUIDRefTypeEnum Vocabulary Description

This is the fixed enumeration for a GUIDRef that points to an 'Org'. The data model for the "OrgGUIDRefTypeEnum" enumerated class is shown in Figure 6.3.8 and the accompanying vocabulary definition in Table 6.3.8.

![UML diagram of the OrgGUIDRefTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_OrgGUIDRefTypeEnum.svg)

Figure 6.3.8 - OrgGUIDRefTypeEnum class definitions.

| Term | Definition                  |
|------|-----------------------------|
| org  | An object that is an 'Org'. |

Table 6.3.8 Description of the "OrgGUIDRefTypeEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the OrgGUIDRefTypeEnum enumerated class." title="OrgGUIDRefTypeEnum Vocabulary Class Description"}

### 6.3.9 OrgTypeEnum Vocabulary Description

The set of permitted values for the type of orgs. The data model for the "OrgTypeEnum" enumerated class is shown in Figure 6.3.9 and the accompanying vocabulary definition in Table 6.3.9.

![UML diagram of the OrgTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_OrgTypeEnum.svg)

Figure 6.3.9 - OrgTypeEnum class definitions.

| Term | Definition |
|----|----|
| department | Denotes a department. A department may be a subset in a school or a set of schools. |
| district | Denotes a school district. |
| local | Denotes a local organization. V1.0 instances used this value to identify districts. |
| national | Denotes a national level organization. |
| school | Denotes a school. This is the unit of assignment for classes and enrollments. |
| state | Denotes a state level organization. |

Table 6.3.9 Description of the "OrgTypeEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the OrgTypeEnum enumerated class." title="OrgTypeEnum Vocabulary Class Description"}

### 6.3.10 ResourceGUIDRefTypeEnum Vocabulary Description

This is the fixed enumeration for a GUIDRef that points to a 'Resource'. The data model for the "ResourceGUIDRefTypeEnum" enumerated class is shown in Figure 6.3.10 and the accompanying vocabulary definition in Table 6.3.10.

![UML diagram of the ResourceGUIDRefTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_ResourceGUIDRefTypeEnum.svg)

Figure 6.3.10 - ResourceGUIDRefTypeEnum class definitions.

| Term     | Definition                      |
|----------|---------------------------------|
| resource | An object that is a 'Resource'. |

Table 6.3.10 Description of the "ResourceGUIDRefTypeEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the ResourceGUIDRefTypeEnum enumerated class." title="ResourceGUIDRefTypeEnum Vocabulary Class Description"}

### 6.3.11 RoleEnum Vocabulary Description

The set of permitted values for the type of role for a user. The data model for the "RoleEnum" enumerated class is shown in Figure 6.3.11 and the accompanying vocabulary definition in Table 6.3.11.

![UML diagram of the RoleEnum class.](files/figures/FigEnumeratedClass_DataModel_RoleEnum.svg)

Figure 6.3.11 - RoleEnum class definitions.

| Term | Definition |
|----|----|
| aide | Someone who provides appropriate aid to the user but NOT also one of the other roles. |
| counselor | Someone who has care/pastoral supervision responsibility for one or more people. |
| districtAdministrator | The district administrator will have responsibility for systems within the district sites and/or for system that are accessed by the schools in the district. |
| guardian | Guardian of the user and NOT the Mother or Father. May also be a Relative. |
| parent | Mother or father of the user. |
| principal | The schools' Principal or other very senior academic administrator in the School. The principal will have access to confidential/private data about teachers, etc. |
| proctor | Exam proctor. |
| relative | A relative of the user and NOT the Mother or Father. May also be the Guardian. |
| siteAdministrator | Site administrator in the organization e.g. School. The site administrator will have responsibility for all of the systems at the site. |
| student | A student at a organization e.g. School. |
| systemAdministrator | System administrator in the organization e.g. School. The system administrator will have responsibility for one of more systems at the site. |
| teacher | A Teacher at organization e.g. School. |

Table 6.3.11 Description of the "RoleEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the RoleEnum enumerated class." title="RoleEnum Vocabulary Class Description"}

### 6.3.12 RoleTypeEnum Vocabulary Description

The type of role for the role-org mappings. Each mapping must have a role type of which only one must have a roleType of 'primary' and the others must be 'secondary'. The data model for the "RoleTypeEnum" enumerated class is shown in Figure 6.3.12 and the accompanying vocabulary definition in Table 6.3.12.

![UML diagram of the RoleTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_RoleTypeEnum.svg)

Figure 6.3.12 - RoleTypeEnum class definitions.

| Term | Definition |
|----|----|
| primary | Denotes that this is the primary role within the associated org. Only one role can be primary for each org. |
| secondary | Denotes this is a secondary role within the associated org i.e. some other role is the primary. |

Table 6.3.12 Description of the "RoleTypeEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the RoleTypeEnum enumerated class." title="RoleTypeEnum Vocabulary Class Description"}

### 6.3.13 SessionTypeEnum Vocabulary Description

The set of permitted values for the academic session of a user. The data model for the "SessionTypeEnum" enumerated class is shown in Figure 6.3.13 and the accompanying vocabulary definition in Table 6.3.13.

![UML diagram of the SessionTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_SessionTypeEnum.svg)

Figure 6.3.13 - SessionTypeEnum class definitions.

| Term | Definition |
|----|----|
| gradingPeriod | Denotes a period over which some grade/result is to be awarded. |
| schoolYear | Denotes the school year. |
| semester | Denotes a semester period. Typically there a two semesters per schoolYear. |
| term | Denotes a term period. Typically there are three terms per schoolYear. |

Table 6.3.13 Description of the "SessionTypeEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the SessionTypeEnum enumerated class." title="SessionTypeEnum Vocabulary Class Description"}

### 6.3.14 TrueFalseEnum Vocabulary Description

This enumeration is used to limit the permitted tokens for a Boolean data-type to values of 'true' or 'false' ONLY. The data model for the "TrueFalseEnum" enumerated class is shown in Figure 6.3.14 and the accompanying vocabulary definition in Table 6.3.14.

![UML diagram of the TrueFalseEnum class.](files/figures/FigEnumeratedClass_DataModel_TrueFalseEnum.svg)

Figure 6.3.14 - TrueFalseEnum class definitions.

| Term  | Definition                                         |
|-------|----------------------------------------------------|
| false | Requires the boolean value to be given as 'false'. |
| true  | Requires the boolean value to be given as 'true'.  |

Table 6.3.14 Description of the "TrueFalseEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the TrueFalseEnum enumerated class." title="TrueFalseEnum Vocabulary Class Description"}

### 6.3.15 UserGUIDRefTypeEnum Vocabulary Description

This is the fixed enumeration for a GUIDRef that points to a 'User. The data model for the "UserGUIDRefTypeEnum" enumerated class is shown in Figure 6.3.15 and the accompanying vocabulary definition in Table 6.3.15.

![UML diagram of the UserGUIDRefTypeEnum class.](files/figures/FigEnumeratedClass_DataModel_UserGUIDRefTypeEnum.svg)

Figure 6.3.15 - UserGUIDRefTypeEnum class definitions.

| Term | Definition                  |
|------|-----------------------------|
| user | An object that is a 'User'. |

Table 6.3.15 Description of the "UserGUIDRefTypeEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the UserGUIDRefTypeEnum enumerated class." title="UserGUIDRefTypeEnum Vocabulary Class Description"}

### 6.3.16 imsx_CodeMajorEnum Vocabulary Description

The permitted vocabulary for the values for the CodeMajor field. The data model for the "imsx_CodeMajorEnum" enumerated class is shown in Figure 6.3.16 and the accompanying vocabulary definition in Table 6.3.16.

![UML diagram of the imsx_CodeMajorEnum class.](files/figures/FigEnumeratedClass_DataModel_imsx_CodeMajorEnum.svg)

Figure 6.3.16 - imsx_CodeMajorEnum class definitions.

| Term | Definition |
|----|----|
| failure | Denotes that the transaction request has failed. The detailed reason will be reported in the accompanying 'codeMinor' fields. |
| processing | Denotes that the request is being processed at the destination or there has been a local transmission failure. This value is used in asynchronous services. |
| success | Denotes that the request has been successfully completed. If the associated 'severity' value is 'warning' then the request has been partially successful i.e. best effort by the service provider. Other parts of the status information may provide more insight into a partial success response. |
| unsupported | Denotes that the service provider does not support the requested operation. This is the required default response for an unsupported operation by an implementation. |

Table 6.3.16 Description of the "imsx_CodeMajorEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the imsx_CodeMajorEnum enumerated class." title="imsx_CodeMajorEnum Vocabulary Class Description"}

### 6.3.17 imsx_CodeMinorValueEnum Vocabulary Description

The permitted vocabulary for the values for the CodeMinorValue field. The data model for the "imsx_CodeMinorValueEnum" enumerated class is shown in Figure 6.3.17 and the accompanying vocabulary definition in Table 6.3.17.

![UML diagram of the imsx_CodeMinorValueEnum class.](files/figures/FigEnumeratedClass_DataModel_imsx_CodeMinorValueEnum.svg)

Figure 6.3.17 - imsx_CodeMinorValueEnum class definitions.

| Term | Definition |
|----|----|
| forbidden | This is used to indicate that the server can be reached and process the request but refuses to take any further action. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '403'. |
| fullsuccess | The request has been fully and successfully implemented by the Service Provider. For a REST binding this will have an HTTP code of '200' for a successful 'GET' request; '201' for a successful 'PUT' request; '204' for a successful 'DELETE' request. |
| internal_server_error | This should be used only if there is catastrophic error and there is not a more appropriate code. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '500'. |
| invalid_filter_field | An invalid filter field was supplied and so the sorting was not possible. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '400'. |
| invalid_selection_field | An invalid selection field was supplied and data filtering on the selection criteria was not possible. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '400'. |
| invaliddata | This error condition may occur if a JSON request/response body contains well-formed (i.e. syntactically correct), but semantically erroneous, JSON instructions. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and a HTTP code of '422'. |
| server_busy | The server is receiving too many requests. Retry at a later time. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '429'. |
| unauthorisedrequest | The request was not correctly authorised. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '401'. |
| unknownobject | The supplied identifier is unknown in the Service Provider and so the object could not be changed. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '404'. |

Table 6.3.17 Description of the "imsx_CodeMinorValueEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the imsx_CodeMinorValueEnum enumerated class." title="imsx_CodeMinorValueEnum Vocabulary Class Description"}

### 6.3.18 imsx_SeverityEnum Vocabulary Description

The permitted vocabulary for the values for the Severity field. The data model for the "imsx_SeverityEnum" enumerated class is shown in Figure 6.3.18 and the accompanying vocabulary definition in Table 6.3.18.

![UML diagram of the imsx_SeverityEnum class.](files/figures/FigEnumeratedClass_DataModel_imsx_SeverityEnum.svg)

Figure 6.3.18 - imsx_SeverityEnum class definitions.

| Term | Definition |
|----|----|
| error | A significant error has occurred in processing the request and so the request was not completed (the Service Provider may not even have received the request). |
| status | The request has been completed and a response was received from the Service Provider. |
| warning | The request has only been partially completed. For an asynchronous service a further response should be expected. |

Table 6.3.18 Description of the "imsx_SeverityEnum" enumerated vocabulary terms. {.enumerationDescriptionTable summary="The description of the imsx_SeverityEnum enumerated class." title="imsx_SeverityEnum Vocabulary Class Description"}

## 6.4. Union Class Descriptions

The set of union classes used within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.2](#AppA3.2).

### 6.4.1 ClassTypeEnumExt Class Description

The data model for the "ClassTypeEnumExt" class is shown in Figure 6.4.1 and the accompanying definition in Table 6.4.1.

![UML diagram of the ClassTypeEnumExt class.](files/figures/FigUnionClass_DataModel_ClassTypeEnumExt.svg)

Figure 6.4.1 - ClassTypeEnumExt class definitions.

[TABLE]

Table 6.4.1 Description of the "ClassTypeEnumExt" class. {.classDescriptionTable summary="The description of the ClassTypeEnumExt class." title="ClassTypeEnumExt Class Description"}

### 6.4.2 EnrolRoleEnumExt Class Description

The data model for the "EnrolRoleEnumExt" class is shown in Figure 6.4.2 and the accompanying definition in Table 6.4.2.

![UML diagram of the EnrolRoleEnumExt class.](files/figures/FigUnionClass_DataModel_EnrolRoleEnumExt.svg)

Figure 6.4.2 - EnrolRoleEnumExt class definitions.

[TABLE]

Table 6.4.2 Description of the "EnrolRoleEnumExt" class. {.classDescriptionTable summary="The description of the EnrolRoleEnumExt class." title="EnrolRoleEnumExt Class Description"}

### 6.4.3 GenderEnumExt Class Description

The data model for the "GenderEnumExt" class is shown in Figure 6.4.3 and the accompanying definition in Table 6.4.3.

![UML diagram of the GenderEnumExt class.](files/figures/FigUnionClass_DataModel_GenderEnumExt.svg)

Figure 6.4.3 - GenderEnumExt class definitions.

[TABLE]

Table 6.4.3 Description of the "GenderEnumExt" class. {.classDescriptionTable summary="The description of the GenderEnumExt class." title="GenderEnumExt Class Description"}

### 6.4.4 OrgTypeEnumExt Class Description

The data model for the "OrgTypeEnumExt" class is shown in Figure 6.4.4 and the accompanying definition in Table 6.4.4.

![UML diagram of the OrgTypeEnumExt class.](files/figures/FigUnionClass_DataModel_OrgTypeEnumExt.svg)

Figure 6.4.4 - OrgTypeEnumExt class definitions.

[TABLE]

Table 6.4.4 Description of the "OrgTypeEnumExt" class. {.classDescriptionTable summary="The description of the OrgTypeEnumExt class." title="OrgTypeEnumExt Class Description"}

### 6.4.5 RoleEnumExt Class Description

The data model for the "RoleEnumExt" class is shown in Figure 6.4.5 and the accompanying definition in Table 6.4.5.

![UML diagram of the RoleEnumExt class.](files/figures/FigUnionClass_DataModel_RoleEnumExt.svg)

Figure 6.4.5 - RoleEnumExt class definitions.

[TABLE]

Table 6.4.5 Description of the "RoleEnumExt" class. {.classDescriptionTable summary="The description of the RoleEnumExt class." title="RoleEnumExt Class Description"}

### 6.4.6 SessionTypeEnumExt Class Description

The data model for the "SessionTypeEnumExt" class is shown in Figure 6.4.6 and the accompanying definition in Table 6.4.6.

![UML diagram of the SessionTypeEnumExt class.](files/figures/FigUnionClass_DataModel_SessionTypeEnumExt.svg)

Figure 6.4.6 - SessionTypeEnumExt class definitions.

[TABLE]

Table 6.4.6 Description of the "SessionTypeEnumExt" class. {.classDescriptionTable summary="The description of the SessionTypeEnumExt class." title="SessionTypeEnumExt Class Description"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 7. Link Data Definitions

This Section is NORMATIVE.

All of the link data for the relationships used within this Information Model are described in this Section. The syntax and semantics for this representation is described in [Appendix A3.7](#AppA3.7).

## 7.1 AcademicSession Link Data Description

The description for the "AcademicSession" link data class is shown in Figure 7.1 and defined in Table 7.1.

![UML diagram of the AcademicSession link data definition.](files/figures/FigLinkDataClass_AcademicSession.svg)

Figure 7.1 - AcademicSession link data definition.

[TABLE]

Table 7.1 Description of the "AcademicSession" link data class. {.classDescriptionTable summary="The description of the AcademicSession link data class." title="AcademicSession Link Data Description"}

## 7.2 Class Link Data Description

The description for the "Class" link data class is shown in Figure 7.2 and defined in Table 7.2.

![UML diagram of the Class link data definition.](files/figures/FigLinkDataClass_Class.svg)

Figure 7.2 - Class link data definition.

[TABLE]

Table 7.2 Description of the "Class" link data class. {.classDescriptionTable summary="The description of the Class link data class." title="Class Link Data Description"}

## 7.3 Course Link Data Description

The description for the "Course" link data class is shown in Figure 7.3 and defined in Table 7.3.

![UML diagram of the Course link data definition.](files/figures/FigLinkDataClass_Course.svg)

Figure 7.3 - Course link data definition.

[TABLE]

Table 7.3 Description of the "Course" link data class. {.classDescriptionTable summary="The description of the Course link data class." title="Course Link Data Description"}

## 7.4 Org Link Data Description

The description for the "Org" link data class is shown in Figure 7.4 and defined in Table 7.4.

![UML diagram of the Org link data definition.](files/figures/FigLinkDataClass_Org.svg)

Figure 7.4 - Org link data definition.

[TABLE]

Table 7.4 Description of the "Org" link data class. {.classDescriptionTable summary="The description of the Org link data class." title="Org Link Data Description"}

## 7.5 Resource Link Data Description

The description for the "Resource" link data class is shown in Figure 7.5 and defined in Table 7.5.

![UML diagram of the Resource link data definition.](files/figures/FigLinkDataClass_Resource.svg)

Figure 7.5 - Resource link data definition.

[TABLE]

Table 7.5 Description of the "Resource" link data class. {.classDescriptionTable summary="The description of the Resource link data class." title="Resource Link Data Description"}

## 7.6 User Link Data Description

The description for the "User" link data class is shown in Figure 7.6 and defined in Table 7.6.

![UML diagram of the User link data definition.](files/figures/FigLinkDataClass_User.svg)

Figure 7.6 - User link data definition.

[TABLE]

Table 7.6 Description of the "User" link data class. {.classDescriptionTable summary="The description of the User link data class." title="User Link Data Description"}

## 7.7 UserProfile Link Data Description

The description for the "UserProfile" link data class is shown in Figure 7.7 and defined in Table 7.7.

![UML diagram of the UserProfile link data definition.](files/figures/FigLinkDataClass_UserProfile.svg)

Figure 7.7 - UserProfile link data definition.

[TABLE]

Table 7.7 Description of the "UserProfile" link data class. {.classDescriptionTable summary="The description of the UserProfile link data class." title="UserProfile Link Data Description"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# 8. Extending and Profiling the Service

This Section is NON-NORMATIVE.

## 8.1. Extending the Specification

Proprietary extensions of the service are based upon two approaches:

- The extension of the data models being manipulated by the current set of operations;
- The inclusion of new operations to support new proprietary functionality.

It is NOT permitted to change the behavior of the current set of operations. Such changes MUST be supported by the creation of new operations.

### 8.1.1. Proprietary Operations

The definition of new operations should follow the same format as adopted herein. The new operations should be defined using a new interface type. Every operation must result in the return of a status code that describes the final state of the request on the target end system.

An example of creating such an extension is given in the accompanying Best Practices document [\[OR-IMPL-12\]](#Ref_OR-IMPL-12).

### 8.1.2. Proprietary Data Elements

It is recognized that implementers may wish to extend the specification. The preferred mechanism for doing this is for implementers to use an extension space within the OneRoster data model, and then set their parsers to read those extension attributes. Extensions are ONLY permitted using the 'metadata' attribute within the 'Base' class (see Sub-section 5.1.1 for more details).

### 8.1.3. Proprietary Vocabulary Terms

In this version the ability to extend some of the enumerated vocabularies has been added: currently, ONLY the 'ClassTypeEnum', 'GenderEnum', 'OrgTypeEnum', 'RoleEnum' and 'SessionTypeEnum' vocabularies MAY be extended. Each proprietary term must start with the characters 'ext:'.

## 8.2. Profiling the Specification

This Service can be profiled. In general, Profiling is used to:

- Refine which Interfaces are used and which operations are supported for each Interface;
- Refine the data models by increasing the constraints on the base definitions.

Valid Profiles must be restrictive i.e. optional features can be removed or constraints increased but new features must not be added. A Profile of this service is made by annotating the UML supplied with the documentation for the specification.

It is strongly recommended that a profile of this specification is undertaken either by, or with the close support, of 1EdTech. However, no matter who is responsible for creating the profile artefacts (documents, XSDs, etc.), it is strongly recommended that the 1EdTech specification tools are used. This will ensure that the artefacts are consistent with the base specifications and that useful support documentation is automatically produced e.g. creation of a document that summarises the differences between the base specification and the profile. Organizations wishing to produce a profile of this specification should contact the 1EdTech VP of Operations at: <operations@1edtech.org>.

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# References

|  |  |
|----|----|
| \[I-BAT, 06\] | IMS Binding Auto-generation Toolkit (I-BAT), C.Smythe, IMS Global Learning Consortium Inc., July 2006. |
| \[ISO 8601\] | ISO8601:2004 Data elements and interchange formats - Information interchange - Representation of dates and times, ISO, International Standards Organization (ISO), 2000. |
| \[OR-CERT-12\] | IMS OneRoster 1.2 Conformance and Certification Final Release 1.0, C.Smythe, J.McGhee and M.Richards, IMS Global Learning Consortium Inc., June 2022, <https://www.imsglobal.org/spec/oneroster/v1p2/cert>. |
| \[OR-GBK-SM-12\] | IMS OneRoster 1.2 Gradebook Services Final Release 1.0, C.Smythe, J.McGhee and M.Richards, IMS Global Learning Consortium Inc., June 2022, <https://www.imsglobal.org/spec/oneroster/v1p2/gradebook/info>. |
| \[OR-IMPL-12\] | IMS OneRoster 1.2 Implementation Guide Final Release 1.0, M.Richards, J.McGhee and C.Smythe, IMS Global Learning Consortium Inc., June 2022, <https://www.imsglobal.org/spec/oneroster/v1p2/impl>. |
| \[OR-RES-SM-12\] | IMS OneRoster 1.2 Resources Services Final Release 1.0, C.Smythe, J.McGhee and M.Richards, IMS Global Learning Consortium Inc., June 2022, <https://www.imsglobal.org/spec/oneroster/v1p2/resource/info>. |
| \[OR-ROS-RJ-12\] | IMS OneRoster 1.2 Rostering Services Final Release 1.0, C.Smythe, J.McGhee and M.Richards, IMS Global Learning Consortium Inc., June 2022, <https://www.imsglobal.org/spec/oneroster/v1p2/rostering/bind/rest>. |
| \[RFC 2119\] | Key words for use in RFCs to Indicate Requirement Levels, S. Bradner, IETF (RFC 2119), March 1997, <https://tools.ietf.org/html/rfc2119>. |
| \[RFC 2617\] | HTTP Authentication: Basic and Digest Access Authentication, J. Franks, P. Hallam-Baker, J. Hostetler, S. Lawrence, P. Leach, A. Luotonen and L. Stewart, IETF (RFC 2167), 1999, <https://tools.ietf.org/pdf/rfc2617.pdf>. |
| \[RFC 3066\] | Tags for the Identification of Languages, H.Alvestrand, IETF (RFC 3066), January 2001, <https://www.ietf.org/rfc/rfc3066.txt>. |
| \[RFC 6749\] | The OAuth 2.0 Authorization Framework, D.Hardt, IETF (RFC 6749), 2012, <https://tools.ietf.org/pdf/rfc6749.pdf>. |
| \[RFC 6750\] | The OAuth 2.0 Authorization Framework: Bearer Token Usage, D.Hardt, IETF (RFC 6750), 2012, <https://tools.ietf.org/pdf/rfc6750.pdf>. |
| \[Security, 21\] | IMS Security Framework 1.1 Final Release, C.Smythe, N.Mills, C.Vervoort and M.Mckell, IMS Global Learning Consortium Inc., July 2021, <https://www.imsglobal.org/spec/security/v1p1/>. |
| \[UNICODE, 16\] | UNICODE Collation Algorithm Version 9.0, M.Davis, K.Whistler and M.Scheer, Unicode Technical Standard \#10, May 2016. |
| \[VDEX, 04\] | IMS Vocabulary Definition Exchange (VDEX) 1.0, A.Cooper, IMS Global Learning Consortium Inc., February 2004, <https://www.imsglobal.org/vdex/vdexv1p0/imsvdex_infov1p0.html>. |

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# Appendix A Modelling Concepts and Terms

This Section is NOT NORMATIVE.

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

## A2 InterfaceDescriptions Explanations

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

## A3 Data Model Descriptions Explanantions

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
| Union Class | This is a class that is identified by the stereotype « Union » under which is the name of the data-type. A union class is one in which the associated instance will consist of a objects that conform to the any of the permitted data-types of the union (the superclasses for the union class). |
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

Table A3.5 provides the key to the descriptions of the external vocabulary classes. These are vocabularies that will be contained in some independent format e.g. using the IMS VDEX [\[VDEX, 04\]](#Ref_VDEX04).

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

### A3.8 Common Data Model Persistent Identifier Descriptions

Table A3.8 provides the key to the descriptions of the common data model persistent identifier definitions.

[TABLE]

Table A3.8 The key to the descriptions of the common data model persistent identifier tables. {.importDescriptionTable summary="The key to the descriptions of the common data model persistent identifier tables." title="The key to the descriptions of the common data model persistent identifier tables"}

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
| internalservererror | This should be used only if there is catastrophic error and there is not a more appropriate code. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '500'. |
| invaliddata | This error condition may occur if a JSON request/response body contains well-formed (i.e. syntactically correct), but semantically erroneous, JSON instructions. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and a HTTP code of '422'. |
| invalidfilterfield | An invalid filter field was supplied and so the filtering was not possible. No data has been reurned. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '400'. |
| invalidselectionfield | An invalid selection field was supplied and data filtering on the selection criteria was not possible. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '400'. |
| invalidsortfield | An invalid sort field was supplied and sorting was not possible. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '400'. |
| readsuccess | The request has been fully and successfully implemented by the Service Provider. For a REST binding this will have an HTTP code of '200' for a successful 'GET' request. |
| replacesuccess | The request has been fully and successfully implemented by the Service Provider. For a REST binding this will have an HTTP code of '201' for a successful 'PUT' request. |
| serverbusy | The server is receiving too many requests. Retry at a later time. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '429'. |
| unauthorisedrequest | The request was not correctly authorised. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '401'. |
| unknownobject | The supplied identifier is unknown in the Service Provider and so the object could not be changed. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '404'. |
| unsupported | Denotes that the service provider does not support the requested operation. This is the required default response for an unsupported operation by an implementation. This would be accompanied by the 'codeMajor/severity' values of 'failure/error' and for a REST binding a HTTP code of '500'. |

Table B1.4 Definition of the "CodeMinor" status code field values. {#TabStatusCodes_CodeMinor .statusCodeTable summary="Details about the status code values for the CodeMinor field." title="Definition of the CodeMinor field values"}

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

# About this Document

[TABLE]

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

## List of Contributors

The following individuals contributed to the development of this document:

|                    |                                       |
|--------------------|---------------------------------------|
| Eric Adams         | Instructure (USA)                     |
| Barry Brahier      | Infinite Campus (USA)                 |
| Tom Clark          | Pearson (USA)                         |
| Linda Feng         | Unicon (USA)                          |
| Viktor Haag        | Desire2Learn (Canada)                 |
| Richard Heim       | LearningMate (USA)                    |
| Tom Ingram         | Escambia County School District (USA) |
| Oxana Jurosevic    | Instructure (USA)                     |
| Jong Kim           | Pearson (USA)                         |
| Andrew Kuritzky    | Edmentum (USA)                        |
| David Mayes        | Gwinnett County Schools (USA)         |
| Joshua McGhee      | 1EdTech (USA)                         |
| Phil Nicholls      | 1EdTech (UK)                          |
| Padraig O'hiceadha | HMH (UK)                              |

|                      |                               |
|----------------------|-------------------------------|
| Upendra Penegalapati | Pearson (USA)                 |
| James Perreault      | FLVS (USA)                    |
| Patrick Porter       | Houston ISD (USA)             |
| Matt Richards        | Infinite Campus (USA)         |
| Wendy Riedy          | Microsoft (USA)               |
| Kurt Rompot          | Pearson (USA)                 |
| Gabrielle Sanderson  | Illuminate Education (USA)    |
| Colin Smythe         | 1EdTech (UK)                  |
| Konrad Stimeling     | K12 Inc (USA)                 |
| Aditya Subramaniam   | Schoology (USA)               |
| Matt Vella           | Schoology (USA)               |
| TJ Vering            | Microsoft (USA)               |
| Mark Walls           | Gwinnett County Schools (USA) |

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

## Revision History

| Version No. | Release Date | Comments |
|----|----|----|
| Final 1.0 / Document 1.0 | 1st July, 2015 | First release of the OneRoster Service specification. |
| Final 1.1 / Document 1.0 | 1st November, 2016 | This second release includes new operations to create and delete single objects, support for the exchange of Result, LineItem, Category and Resource objects. |
| Final 1.2 / Document 1.0 | 19th September, 2022 | This is the first release of the OneRoster 1.2: Rostering Service as a standalone document. A number of data models changes have been made and the use of OAuth 2 has been made mandatory. No changes have been made to the set of service operations. |
|  |  |  |

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------

IMS Global Learning Consortium, Inc. ("IMS Global") is publishing the information contained in this document ("Specification") for purposes of scientific, experimental, and scholarly collaboration only.

IMS Global makes no warranty or representation regarding the accuracy or completeness of the Specification.

This material is provided on an "As Is" and "As Available" basis.

The Specification is at all times subject to change and revision without notice.

It is your sole responsibility to evaluate the usefulness, accuracy, and completeness of the Specification as it relates to you.

IMS Global would appreciate receiving your comments and suggestions.

Please contact IMS Global through our website at <http://www.imsglobal.org>.

Please refer to Document Name: IMS OneRoster Rostering Service v1.2

Date: 19th September 2022

[toc](#toc) \| [top](#top)

------------------------------------------------------------------------
