---
title: "LTI standard overview (1edtech.org)"
source_url: https://www.1edtech.org/standards/lti
fetched: 2026-11-28
fetched_with: curl
publisher: 1EdTech Consortium
license_terms: "© 2026 1EdTech Consortium, Inc."
---

 

# **LTI**^(®)

## Learning Tools Interoperability (LTI)^(®)

 

[Technical Overview](#TechOverview)   \|   [Get Started](#Started)   \|  [ Get Involved](#Involved)   \|   [Support](#Support)

 

 

1EdTech's LTI standard is a technical standard (not a product) used to connect learning tools with an institution's learning environment without logging into each tool. LTI supports a high level of security for passing data about the users, their institutional enrollment, and roles.

 

![Open Badges icon](/sites/default/files/resize/content/logos/Learning%20Tools%20Interoperability%20Standard%20icon-195x195.png)

The Benefits of LTI and LTI Advantage

- Reduces the time and development cost to connect your learning platform with your learning tools.
- Provides seamless and secure access for students and teachers to the learning tools they regularly utilize.
- Provides a streamlined way to create user accounts and grant access.
- Reduces teacher workload by providing a way for tools to pass assignments and grades back to the teacher’s centralized gradebook.

 

 

------------------------------------------------------------------------

 

## Technical Overview

The Learning Tools Interoperability (LTI)^(®) specification allows learning management systems (LMS) or platforms to integrate remote tools and content in a standard way. LTI 1.3 builds on previous versions by improving the authentication security model.

The current version, LTI 1.3, addresses education security requirements and provides a structure for additional services. Here is a quick look at what's new in LTI 1.3:

- The 1EdTech Security Framework specification is introduced, based on OAuth2 and JSON Web Tokens.
- Improved documentation and migration guidance to move to the LTI Advantage suite, which provides new, valuable services.
- Alignment between LTI Advantage services and other 1EdTech Standards to support a cohesive digital ecosystem.

[LTI Advantage](https://www.imsglobal.org/lti-advantage-overview) leverages the security of LTI 1.3 and provides the ability to implement features that support key teaching and learning activities.

- [Assignment and Grade Services](https://www.imsglobal.org/spec/lti-ags/v2p0/) (AGS) provides a way to create a gradebook column and post grades associated with a resource link.
- [Names and Role Provisioning Services 2.0](https://www.imsglobal.org/spec/lti-nrps/v2p0) (NRPS) provides access to data about users and their roles within organizations; a school, platform (LMS), or course are examples of an organization. 
- [Deep Linking 2.0](https://www.imsglobal.org/spec/lti-dl/v2p0) (DL) allows a teacher or platform (LMS) user to integrate content gathered from an external tool. Using this service, platform users can launch a URI specified by the digital curriculum supplier (external tool), select specific content, and then receive a URI that other users can use to launch directly to that content.

 

------------------------------------------------------------------------

 

 

 

## Get Started

Start implementing LTI Advantage using the materials below.

Public Specifications

------------------------------------------------------------------------

**Specification Documents**

- [LTI 1.3](https://www.imsglobal.org/spec/lti/v1p3/)
- [Assignment and Grade Services 2.0 ](https://www.imsglobal.org/spec/lti-ags/v2p0/)(AGS)
  - [AGS OpenAPI view](https://www.imsglobal.org/spec/lti-ags/v2p0/openapi/)
- [Names and Role Provisioning Services 2.0](https://www.imsglobal.org/spec/lti-nrps/v2p0) (NRPS)
- [Deep Linking 2.0](https://www.imsglobal.org/spec/lti-dl/v2p0) (DL)

**LTI Optional Services: **

- [Dynamic Registration](https://www.imsglobal.org/spec/lti-dr/v1p0) 1.0 Public Candidate Final 
- [Submission Review](https://www.imsglobal.org/spec/lti-sr/v1p0) 1.0 Public Candidate Final 
- [Course Group Service](https://www.imsglobal.org/spec/lti-gs/v1p0) 1.0 Public Candidate Final 
- [Proctoring Service](https://www.imsglobal.org/spec/proctoring/v1p0) 1.0 Public Candidate Final *(Learn more here: [LTI Proctoring Service](https://www.imsglobal.org/proctoring-services))*
- Cookie Problems: 
  - [OIDC Login with LTI Client Site PostMessages (start here)](https://www.imsglobal.org/spec/lti-cs-oidc/v0p1)
  - [LTI Client Side postMessages](https://www.imsglobal.org/spec/lti-cs-pm/v0p1)
  - [LTI postMessage Storage](https://www.imsglobal.org/spec/lti-pm-s/v0p1)

Public Documents

------------------------------------------------------------------------

**Guides** (Implementers start here)

- [LTI Advantage Implementation Guide](https://www.imsglobal.org/spec/lti/v1p3/impl/)
- [LTI Migration Guide](https://www.imsglobal.org/spec/lti/v1p3/migr)

**Learning Resources**

- [LTI Member Roundtable](https://www.imsglobal.org/forum/learning-tools-interoperability/181286): meeting recordings and resources.
- [1EdTech Member contributed documents and implementations](https://github.com/IMSGlobal/ltibootcamp)
- [Best Practices for LTI Assessment Tools](https://www.imsglobal.org/spec/lti/v1p3/impl-assess)

**RFP Language**

[Suggested LTI Advantage Requirements for Institutional RFP & Procurement Agreements](https://www.imsglobal.org/suggested-lti-advantage-requirements-rfps)

Diagnostic & Certification (login Required)

------------------------------------------------------------------------

**NEW Diagnostic & Certification Suite:**

- [BUILD.1EDTECH.ORG ](http://build.1edtech.org)
- [BUILD.1EDTECH.ORG User Guide](https://www.1edtech.org/sites/default/files/media/docs/2025/BUILD%20User%20Guide.pdf)
- [LTI Diagnostics & Certification User Guide](https://www.1edtech.org/sites/default/files/media/docs/2025/LTI%20Diagnostics%20%26amp%3B%20Certification%20User%20Guide.pdf)

**LEGACY Reference Implementation & Certification Suite:**\
Reference Implementation:

- [Reference Implementation (RI)](https://lti-ri.imsglobal.org/): 

Certification:

- [LTI Advantage Certification Suite](https://ltiadvantagevalidator.imsglobal.org/ltiadv/certification.html)
- [LTI Advantage Conformance Certification Guide](https://www.imsglobal.org/spec/lti/v1p3/cert/)
  - [LTI Advantage Certification FAQ](https://www.imsglobal.org/lti-advantage-adoption)

Member Resources (Login Required)

------------------------------------------------------------------------

**LTI 1.3 optional services**:

- [Caliper Analytics Connector](https://www.imsglobal.org/spec/lti-cac/v1p0) 1.0 Candidate Final
- [Data Privacy Launch](https://www.imsglobal.org/spec/lti-priv/v1p0/) 1.0 Base Document
- [Link and Content Service](https://www.imsglobal.org/spec/lti-lcs/v1p0/main/) 1.0 Candidate Final
- [Platform Notification Service](https://www.imsglobal.org/spec/lti-pns/v1p0/main/) 1.0 Candidate Final
- [Access For All Personal Needs and Preferences Connector Service](https://www.imsglobal.org/sites/default/files/spec/afa/3p0/connector_service/1edtech-ltipnp-servicev1.html) 1.0 Candidate Final

 

Have Questions?

For additional information, our experts are here to help. 1EdTech members can contact **<support@1edtech.org>**.

 

 

 

 

 

 

------------------------------------------------------------------------

 

 

## Get Involved with 1EdTech

Institutions and edtech suppliers collaborate in [1EdTech Leadership](https://site.imsglobal.org/about/groups) groups to advance education technology innovation, promote interoperability, and support learner achievement and outcomes.

------------------------------------------------------------------------

Connect with other 1EdTech members and find more resources at the [1EdTech Community](https://community.1edtech.org/home).

Project Groups

------------------------------------------------------------------------

1EdTech Contributing members institutions and edtech suppliers, including product managers, developers, architects, and institutional staff, are invited.

[Learn more](https://site.imsglobal.org/about/groups#:~:text=1EdTech%20Project%20Groups)

Innovation Leadership Network

------------------------------------------------------------------------

Involves current 1EdTech institutional members to help build community-focused solutions in higher education.

[Learn more](https://site.imsglobal.org/about/groups#:~:text=QTI%20and%20APIP.-,K%2D12%20Innovation%20Leadership%20Networks%20(ILN),-The%20K%2D12)

Roundtable

------------------------------------------------------------------------

Monthly open forum for K-12 and higher education institutional leaders for collaborative discussions, knowledge sharing, and networking.

[Learn more](https://site.imsglobal.org/about/groups)

In-Person Events

------------------------------------------------------------------------

Join us for the Learning Impact Conference, Digital Credentials Summit, and 1EdTech Technical Meetings throughout the year.

[Learn more](https://www.1edtech.org/events)

Product Steering Committee

------------------------------------------------------------------------

Composed of 1EdTech Contributing members who have demonstrated leadership in advancing the adoption of 1EdTech standards, promoting certifications, and providing market-based information.

[Learn more](https://site.imsglobal.org/about/groups#:~:text=documents%20and%20specifications.-,1EdTech%20Committees,-Assessment%20Product%20Steering)

 

**See All 1EdTech Events**\
[Calendar](https://www.imsglobal.org/calendar)

 

 

## Wait. You're Not a 1EdTech Member?

When you [join 1EdTech](https://www.1edtech.org/about/membership), you’ll work collaboratively with the brightest minds in education and technology. Whether as a Contributing, Affiliate, or Alliance member, our spirit fuels our determination to improve education.

**It's Time to Add Your Voice and Leadership**\
[Start Here](https://www.imsglobal.org/imsmembership.html)

 

------------------------------------------------------------------------

 

## We're Always Happy to Help

The [1EdTech Knowledge Base](https://community.1edtech.org/support-request) is an excellent hub of information and resources\
to help you build an open, trusted, and innovative digital learning ecosystem.

**Have Questions? We Have Answers.**\
[Contact Us](mailto:support@1edtech.org)

 
