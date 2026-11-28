# Curriculum Design & Interoperability Standards — Study

## The question

> How do existing standards, platforms and plain-text projects model
> **curriculum** (outcomes, objectives and competencies; sequencing and
> prerequisites; learning objects; sessions; assessment; credentials;
> packaging and interchange), so we can design **curricula-v**: an open,
> plain-text standard for authoring curriculum as files, with rich
> relationships between files and heavy **remixability**?

curricula-v starts as files with no database. Its draft vocabulary is
Focus Block, **Lode** (Learning Object Delivery) with its parts (Prereqs,
Prework, Sessions, Checkpoints, Assessments, Procedures, Deliverables,
Collaborations), Pathway, Arc, Routine, Journal, Objective, and
Standard/Publisher. The working definitions live in ai-labs at
`context-v/explorations/curricula-v/Lode-Vocabulary--Draft-Definitions.md`.
A second consumer is [flave](https://github.com/lossless-group/flave), which
will author and render it.

Three questions stay in scope:

1. **What is the unit?** Item, block, episode, node, module, assignable
   unit, skill. Which unit do mature systems settle on, and can it be
   reused without being copied?
2. **Where do relationships live?** Inside the object (a prerequisite list),
   in a separate structure file (a manifest, a collection, a superblock), or
   as typed associations between addressable items (CASE, CTDL)?
3. **What does the text-first version cost?** Which standards are already
   files an author can edit, which are XML or zip packages, and which are
   databases with an export?

## Pin criterion

- **(a) It models part of a curriculum** in a form we can read: a spec, a
  schema, a reference implementation, or a real curriculum kept as files.
- **(b) It is open.** Public source or public spec text. Member-only
  documents are listed, not fetched.
- **(c) It answers a curricula-v question.** Every pin below says which one.

## Pins, as of 2026-11-28

All 48 repos were pinned on 2026-11-28 at the head of their default branch.
Fourteen large ones are shallow clones (`shallow = true` in `.gitmodules`,
cloned with `--depth 1`); the rest are full clones. Nothing failed to clone.
Two upstreams are archived on GitHub (Metacademy and the SCORM 2004 Sample
RTE) and are pinned for their models.

| Repo | Theme | Pinned commit | Nearest tag | Clone |
|---|---|---|---|---|
| [OpenCASE](./opencase) | A | `92a49ea5` (2026-11-23) | none | full |
| [OpenSALT](./opensalt) | A | `f719f240` (2026-11-02) | ky | full |
| [CTDL (Credential Engine Schema Development)](./credential-engine-schema) | A | `d3cd6fb7` (2026-11-23) | none | full |
| [OSMT (Open Skills Management Tool)](./osmt) | A | `7fd31dbf` (2026-07-08) | 3.0.0 | full |
| [CEDS Elements](./ceds-elements) | A | `67faa385` (2026-11-02) | none | full |
| [Ed-Fi Data Standard](./ed-fi-data-standard) | A | `0c6977b9` (2026-11-25) | v6.1.0 | full |
| [Metacademy](./metacademy) | A | `2f1508e0` (2022-09-03) | none | full |
| [Oppia](./oppia) | A | `33eb2a2c` (2026-11-28) | none | shallow |
| [Carpentries Workbench template (Markdown)](./carpentries-workbench-template-md) | A | `78349709` (2026-11-24) | none | full |
| [sandpaper (Carpentries Workbench engine)](./carpentries-sandpaper) | A | `25ca30a7` (2026-11-16) | 0.21.2 | full |
| [The Odin Project curriculum](./odin-project-curriculum) | A | `f5d02c63` (2026-11-28) | none | shallow |
| [freeCodeCamp](./freecodecamp) | A | `0ecad898` (2026-11-27) | none | shallow |
| [PathMX Paths](./pathmx-paths) | A | `0dca7bff` (2026-08-11) | none | full |
| [Common Cartridge Viewer](./common-cartridge-viewer) | B | `3a4e1da4` (2026-06-08) | none | full |
| [multi_version_common_cartridge](./multi-version-common-cartridge) | B | `c91a860c` (2026-11-05) | 1.0.6 | full |
| [cc2olx](./cc2olx) | B | `48285a3e` (2026-11-02) | 0.4.0 | full |
| [Saylor Academy course backups](./saylor-course-backups) | B | `56309a17` (2020-09-01) | none | shallow |
| [Open edX demo course](./openedx-demo-course) | B | `494507ef` (2026-07-27) | none | shallow |
| [openedx-core (formerly Learning Core)](./openedx-core) | B | `1d2b46cf` (2026-11-26) | none | shallow |
| [SCORM 2004 4th Edition Sample RTE](./scorm-2004-4ed-sample-rte) | B | `d22df2c4` (2016-06-03) | none | full |
| [cmi5 specification](./cmi5-spec) | B | `0ff5b305` (2024-09-06) | Quartz | full |
| [CATAPULT](./catapult) | B | `806c0baa` (2026-01-20) | v1.0.8 | shallow |
| [QTI examples](./qti-examples) | C | `7cde716e` (2026-11-25) | none | full |
| [Citolab qti-components](./citolab-qti-components) | C | `c345a78b` (2026-10-30) | @citolab/qti-components@9.6.2 | full |
| [QTI 3 Item Player](./qti3-item-player) | C | `2e304fd0` (2025-06-21) | none | full |
| [Open Badges specification](./openbadges-specification) | D | `0dc514ef` (2026-11-03) | v2.0-errata.01 | full |
| [LRMI](./lrmi) | E | `a061e2b1` (2024-08-07) | none | full |
| [schema.org](./schemaorg) | E | `b997b3ea` (2026-11-27) | none | shallow |
| [xAPI specification](./xapi-spec) | E | `ca782a11` (2025-07-03) | xAPI-1.0.3 | full |
| [xAPI Profiles](./xapi-profiles) | E | `287386e4` (2024-12-16) | 1.0.1 | full |
| [Caliper Analytics specification](./caliper-spec) | E | `1849e118` (2019-05-06) | 1.1-errata.01 | full |
| [LiaScript](./liascript) | F | `12f01d4a` (2026-11-22) | 2.6.2 | full |
| [PreTeXt](./pretext) | F | `799363b7` (2026-11-26) | none | shallow |
| [Runestone (rs monorepo)](./runestone-rs) | F | `a33a8c0f` (2026-11-25) | 8.4.4 | full |
| [Quarto](./quarto-cli) | F | `15ca804d` (2026-11-27) | none | shallow |
| [CNXML](./openstax-cnxml) | F | `0eb1f576` (2022-07-06) | v3.1.8 | full |
| [OpenStax Biology bundle](./openstax-osbooks-biology-bundle) | F | `bc1be223` (2026-11-24) | none | shallow |
| [H5P PHP library](./h5p-php-library) | F | `9ddc44af` (2026-11-20) | 1.28.0 | full |
| [ricecooker](./ricecooker) | G | `654b8266` (2026-11-18) | v0.8.0 | full |
| [Kolibri Studio](./kolibri-studio) | G | `b296b456` (2026-11-25) | none | shallow |
| [le-utils](./le-utils) | G | `b5b05428` (2026-11-18) | v0.2.20 | full |
| [OCW Studio](./ocw-studio) | G | `d927fe1d` (2026-11-27) | 2026.11.18.1 | full |
| [OCW Hugo themes](./ocw-hugo-themes) | G | `76bb1bc8` (2026-11-26) | 2026.11.23.1 | full |
| [LibreTexts integrations](./libretexts) | G | `54f6adce` (2026-10-19) | none | shallow |
| [Obsidian Dataview](./obsidian-dataview) | H | `5ad0994f` (2025-04-08) | 0.5.70 | full |
| [MarkdownDB](./markdowndb) | H | `f53cfef4` (2026-05-21) | v0.9.5 | full |
| [zk](./zk) | H | `20fc5403` (2026-11-18) | v0.15.7 | full |
| [LinkML](./linkml) | H | `eff06809` (2026-11-25) | none | shallow |

## What we are looking at, repo by repo

Working checklist for each entry:

- **Unit.** What is the smallest thing an author makes, and does it have
  its own address (file path, URI, ID)?
- **Structure.** How are units ordered and grouped, and where does that
  ordering live?
- **Prerequisites and alignment.** How does a unit say what it needs and
  which objective or standard it serves?
- **Reuse.** Can one unit appear in two courses without a copy? Is the
  source tracked when it does?
- **Text-first cost.** Could an author or an agent edit it as plain text,
  and what would validate it?

Each pin has a profile in [`context-v/profiles/`](context-v/profiles/)
with its pinned commit, license, the curricula-v question it answers, and
the paths to start reading.


### A. Curriculum structure

| Entry | Bet | What it answers for curricula-v | License |
|---|---|---|---|
| [OpenCASE](./opencase) | Reference CASE server and editor: competency frameworks as published, linkable items | Shows CASE's three-part model (a framework document, its items, and typed associations between items) running as a real server. The model for publishing Objectives and Standards as addressable items that any Lode can align to by URI. [Profile](context-v/profiles/Profile__OpenCASE.md) | Apache-2.0 |
| [OpenSALT](./opensalt) | Standards alignment tool built on CASE, with crosswalks between frameworks | The most complete open implementation of CASE entities (`LsDoc`, `LsItem`, `LsAssociation`, `CfRubric`). Answers how a Standard/Publisher and its Objectives are stored, versioned and crosswalked, and how one framework's items get associated with another's. [Profile](context-v/profiles/Profile__OpenSALT.md) | MIT |
| [CTDL (Credential Engine Schema Development)](./credential-engine-schema) | CTDL and CTDL-ASN vocabularies for credentials, courses, competencies and pathways, in JSON-LD | The richest open vocabulary for Pathways (with conditions and constraints), courses inside programs, competency frameworks and prerequisites as linked data. The closest prior art for curricula-v's Pathway and Prereq relationships across publishers. [Profile](context-v/profiles/Profile__CTDL.md) | No license file |
| [OSMT (Open Skills Management Tool)](./osmt) | Rich Skill Descriptors: skills as standalone, shareable records with alignments | Treats a skill as a small, standalone, publishable record (a Rich Skill Descriptor) that collections reference rather than own. A worked example of remix-over-ownership for Objectives. [Profile](context-v/profiles/Profile__OSMT.md) | Custom (see LICENSE) |
| [CEDS Elements](./ceds-elements) | National dictionary of education data elements, shipped as a spreadsheet | The canonical US data dictionary: what a course, section, learning resource, competency and assessment are called and which option sets they carry. A vocabulary check for curricula-v's field names, not a structure to copy. [Profile](context-v/profiles/Profile__CEDS-Elements.md) | Apache-2.0 |
| [Ed-Fi Data Standard](./ed-fi-data-standard) | K-12 operational data model, with entity diagrams per domain and XSD/OpenAPI bindings | How an institution models course catalogs, sections, bell schedules, learning standards, graduation plans and paths. Useful for where curricula-v's authoring model has to meet a school's operational one (Focus Block vs. class period, Arc vs. section). [Profile](context-v/profiles/Profile__Ed-Fi-Data-Standard.md) | Apache-2.0 |
| [Metacademy](./metacademy) (archived) | Concept dependency graph: learn a target concept by walking its prerequisites | The cleanest prerequisite-graph model in the study: concepts, goals and dependencies, with a learning plan computed by walking back from a target. Archived, but the data model is small enough to read in one sitting. [Profile](context-v/profiles/Profile__Metacademy.md) | GPL-3.0 |
| [Oppia](./oppia) | Topics, skills, stories and explorations, with prerequisite and acquired skills per story node | A production learning platform whose domain layer encodes skills with prerequisites, stories made of nodes that acquire skills, topics that group them, and a question bank keyed to skills. Directly comparable to Lode, Checkpoint and Objective. [Profile](context-v/profiles/Profile__Oppia.md) | Apache-2.0 |
| [Carpentries Workbench template (Markdown)](./carpentries-workbench-template-md) | A lesson as a folder of Markdown episodes plus a config.yaml that orders them | The leanest real-world lesson-as-files layout: `config.yaml` lists episodes, learner and instructor pages in order, and each episode carries objectives, questions and keypoints. A direct template for a Lode's Sessions. [Profile](context-v/profiles/Profile__Carpentries-Workbench-template.md) | Custom (see LICENSE) |
| [sandpaper (Carpentries Workbench engine)](./carpentries-sandpaper) | The R package that validates and builds Workbench lessons | Shows how a plain-file lesson format is validated and built: what `config.yaml` keys mean, how episode fenced divs (objectives, questions, keypoints, challenge, solution) are parsed. The tooling half of the template above. [Profile](context-v/profiles/Profile__sandpaper.md) | Custom (see LICENSE) |
| [The Odin Project curriculum](./odin-project-curriculum) | An open bootcamp curriculum as folders of Markdown lessons with a fixed section template | A large, heavily used curriculum kept as plain Markdown, where every lesson follows one section template (introduction, lesson overview, assignment, knowledge check, additional resources). Ordering lives in the separate site repo, which is itself a finding. [Profile](context-v/profiles/Profile__The-Odin-Project-curriculum.md) | Custom (see LICENSE) |
| [freeCodeCamp](./freecodecamp) | Curriculum as superblock, chapter, module and block JSON over Markdown challenges | Structure files (`curriculum/structure/superblocks/*.json`) reference blocks by name, and blocks reference challenges written in Markdown. Blocks are named once and listed from wherever they are used: a large-scale working example of reference-not-copy composition. [Profile](context-v/profiles/Profile__freeCodeCamp.md) | BSD-3-Clause |
| [PathMX Paths](./pathmx-paths) | Learning paths as type-hinted Markdown files (`*.path.md`, `*.lesson.md`) connected by plain links | The closest living sibling to curricula-v: Markdown files whose type is in the filename, front matter kept minimal, relationships as ordinary hyperlinks, and agent skills shipped alongside. Also hosts the PathMX paper (`paths/assets/pathmx-paper.pdf`). [Profile](context-v/profiles/Profile__PathMX-Paths.md) | No license file |

### B. Packaging and interchange

| Entry | Bet | What it answers for curricula-v | License |
|---|---|---|---|
| [Common Cartridge Viewer](./common-cartridge-viewer) | Browser viewer that unzips and renders a Common Cartridge | Reads `imsmanifest.xml` and renders organizations, resources, QTI quizzes and discussions. The quickest way to see what a cartridge actually contains and which parts a viewer must understand. [Profile](context-v/profiles/Profile__Common-Cartridge-Viewer.md) | MIT |
| [multi_version_common_cartridge](./multi-version-common-cartridge) | Ruby library that writes Common Cartridge 1.0 through 1.3 from one object model | Shows the cartridge object model (manifest, organization, items, resources) and how it changes across CC versions. Useful for deciding whether curricula-v exports CC, and which version. [Profile](context-v/profiles/Profile__multi-version-common-cartridge.md) | GPL-3.0 |
| [cc2olx](./cc2olx) | Converts Common Cartridge courses to Open edX OLX | A mapping table in code between two packaging models (CC organizations and resources to OLX chapters, sequentials, verticals and blocks). Shows what is lost in translation, which curricula-v must survive if it exports to either. [Profile](context-v/profiles/Profile__cc2olx.md) | AGPL-3.0 |
| [Saylor Academy course backups](./saylor-course-backups) | Real courses exported as Moodle .mbz and Common Cartridge files | Real, complete course exports rather than examples: the test corpus for any curricula-v importer, and a look at what full courses contain once packaged. [Profile](context-v/profiles/Profile__Saylor-Academy-course-backups.md) | No license file |
| [Open edX demo course](./openedx-demo-course) | A full course in OLX: the course tree as XML files on disk | OLX is course-as-files already: chapters, sequentials, verticals and components as XML files, with policy JSON beside them. Compare its folder-per-type layout with curricula-v's file-per-object idea. Also has a content library, Open edX's reuse mechanism. [Profile](context-v/profiles/Profile__Open-edX-demo-course.md) | AGPL-3.0 |
| [openedx-core (formerly Learning Core)](./openedx-core) | Open edX's new content and catalog models: versioned components, units and publishing | The models behind Open edX content libraries: components, versions, containers and a publishing log. The most current thinking in the study on reusable, versioned learning content stored apart from any one course. [Profile](context-v/profiles/Profile__openedx-core.md) | AGPL-3.0 |
| [SCORM 2004 4th Edition Sample RTE](./scorm-2004-4ed-sample-rte) (archived) | ADL's reference runtime: content packaging, sequencing and navigation | SCORM's sequencing and navigation rules are the most worked-out machine-readable prerequisite and flow logic in e-learning. Read it to see what curricula-v should not try to encode, and the parts worth keeping. [Profile](context-v/profiles/Profile__SCORM-2004-4th-Edition-Sample-RTE.md) | No license file |
| [cmi5 specification](./cmi5-spec) | cmi5: course structure plus xAPI launch and reporting rules, as one Markdown spec | cmi5's course structure (course, blocks, assignable units with objectives and move-on criteria) is a small, modern, packaging-level take on Lode and Checkpoint, written as a single Markdown file. [Profile](context-v/profiles/Profile__cmi5-specification.md) | Apache-2.0 |
| [CATAPULT](./catapult) | cmi5 test suite, player and course examples | Real cmi5 course structures (`course_examples/`) and the conformance tests that define what a valid package is. Shows how a structure spec gets a test suite. [Profile](context-v/profiles/Profile__CATAPULT.md) | Apache-2.0 |

### C. Assessment

| Entry | Bet | What it answers for curricula-v | License |
|---|---|---|---|
| [QTI examples](./qti-examples) | Official QTI 2.2 and 3.0 sample items, tests and packages | Canonical item and test XML for every QTI interaction type, plus manifests. The reference for mapping curricula-v Assessments and Checkpoints to QTI, and for judging how much of QTI a text format can express. [Profile](context-v/profiles/Profile__QTI-examples.md) | No license file |
| [Citolab qti-components](./citolab-qti-components) | QTI 3 items rendered as web components | Shows QTI 3 as a component tree in the browser (`qti-item`, `qti-test`, interactions, response processing). The rendering-side answer for flave: how an assessment format becomes live UI. [Profile](context-v/profiles/Profile__Citolab-qti-components.md) | GPL-3.0 |
| [QTI 3 Item Player](./qti3-item-player) | A pure-JavaScript QTI 3 item player | A second, independent QTI 3 renderer to compare with Citolab: which parts of QTI two implementers both found necessary. [Profile](context-v/profiles/Profile__QTI-3-Item-Player.md) | MIT |

### D. Credentials

| Entry | Bet | What it answers for curricula-v | License |
|---|---|---|---|
| [Open Badges specification](./openbadges-specification) | Open Badges 2.0 to 3.0, with 3.0 built on W3C Verifiable Credentials | How an achievement, its criteria and its alignment to a competency are described and issued. Where a curricula-v Deliverable or Assessment turns into a credential someone can carry. [Profile](context-v/profiles/Profile__Open-Badges-specification.md) | No license file |

### E. Metadata and activity

| Entry | Bet | What it answers for curricula-v | License |
|---|---|---|---|
| [LRMI](./lrmi) | Learning Resource Metadata Initiative terms and vocabularies in RDF | The metadata terms (educational use, audience, alignment type, learning resource type) that schema.org adopted. The likely field vocabulary for a Lode's front matter. [Profile](context-v/profiles/Profile__LRMI.md) | No license file |
| [schema.org](./schemaorg) | The schema.org vocabulary source, including LearningResource, Course, CourseInstance and Syllabus | The vocabulary search engines read. Mapping curricula-v objects to `Course`, `CourseInstance`, `Syllabus`, `LearningResource`, `DefinedTerm` and `AlignmentObject` is what makes a published curriculum findable. [Profile](context-v/profiles/Profile__schema-org.md) | Apache-2.0 |
| [xAPI specification](./xapi-spec) | xAPI 1.0.3 as Markdown: actor, verb, object statements about learning | How learning activity is recorded after the fact as statements. The model for a curricula-v Journal if it ever becomes machine-readable. [Profile](context-v/profiles/Profile__xAPI-specification.md) | Apache-2.0 |
| [xAPI Profiles](./xapi-profiles) | JSON-LD profiles that define verbs, activity types, templates and patterns | Profiles declare reusable concepts and the patterns (sequences, alternates, optionals) statements must follow. A precedent for publishing a shared vocabulary of Procedures and Checkpoints that many curricula reuse. [Profile](context-v/profiles/Profile__xAPI-Profiles.md) | Apache-2.0 |
| [Caliper Analytics specification](./caliper-spec) | Caliper 1.2: metric profiles of typed learning events | 1EdTech's alternative to xAPI, with fixed event and entity types per profile (assessment, reading, session, tool use). Compare with xAPI before choosing an activity model for Journals. [Profile](context-v/profiles/Profile__Caliper-Analytics-specification.md) | Custom (see LICENSE) |

### F. Text-first authoring

| Entry | Bet | What it answers for curricula-v | License |
|---|---|---|---|
| [LiaScript](./liascript) | Interactive courses written in extended Markdown, interpreted in the browser | Quizzes, surveys, executable code and macros inside plain Markdown, with no build step. The strongest text-first answer to how Checkpoints and Assessments can live inline in a Session file. Exports to SCORM. [Profile](context-v/profiles/Profile__LiaScript.md) | BSD-3-Clause |
| [PreTeXt](./pretext) | Semantic XML for textbooks, published to web, PDF, EPUB and braille | A RelaxNG-validated schema for textbook structure, exercises and cross-references. The rigorous end of text-first authoring: what a validated schema buys, and what it costs authors. [Profile](context-v/profiles/Profile__PreTeXt.md) | Custom (see LICENSE) |
| [Runestone (rs monorepo)](./runestone-rs) | Interactive textbook servers and components, with assignments and gradebook | How text-authored books (PreTeXt or reStructuredText) become courses with assignments, timed exams and per-student progress. The bridge between a text format and a course runtime. [Profile](context-v/profiles/Profile__Runestone.md) | Custom (see LICENSE) |
| [Quarto](./quarto-cli) | Pandoc-based publishing with projects, includes, embeds and YAML schemas | Quarto's project files, `{{< include >}}` and `{{< embed >}}` shortcodes, and YAML schemas for front matter are a proven toolset for building many outputs from shared Markdown parts, which is the remix problem. [Profile](context-v/profiles/Profile__Quarto.md) | Custom (see LICENSE) |
| [CNXML](./openstax-cnxml) | The CNXML module schema behind OpenStax books | OpenStax content is modules (CNXML) assembled into books by separate collection files, so one module can sit in several books. A decade of remix-by-reference in production. [Profile](context-v/profiles/Profile__CNXML.md) | AGPL-3.0 |
| [OpenStax Biology bundle](./openstax-osbooks-biology-bundle) | Real OpenStax books as CNXML modules plus collection files | A real bundle in the format above: modules and the collection files that order them into Biology 2e and its siblings. Count how many modules the books share. [Profile](context-v/profiles/Profile__OpenStax-Biology-bundle.md) | Custom (see LICENSE) |
| [H5P PHP library](./h5p-php-library) | H5P core: content types as JSON packages with semantics files | Each H5P content type declares its fields in `semantics.json`, and content is plain JSON against it. A worked model for typed, reusable interactive objects that many platforms can host. [Profile](context-v/profiles/Profile__H5P-PHP-library.md) | GPL-3.0 |

### G. OER platforms

| Entry | Bet | What it answers for curricula-v | License |
|---|---|---|---|
| [ricecooker](./ricecooker) | Python framework for building Kolibri channels: topic trees of content nodes | A channel is a topic tree of typed content nodes (video, exercise, document, HTML5), each with license and metadata. Its `curriculum_courses` example shows the newer course, unit and lesson structure with learning objectives. [Profile](context-v/profiles/Profile__ricecooker.md) | MIT |
| [Kolibri Studio](./kolibri-studio) | Content curation server where channels are imported, remixed and published | Studio lets curators import nodes from other channels into their own while tracking the original source. The most explicit remix-with-provenance model among the OER platforms. [Profile](context-v/profiles/Profile__Kolibri-Studio.md) | MIT |
| [le-utils](./le-utils) | Shared constants and JSON Schemas for Kolibri content | JSON Schemas for learning objectives, mastery criteria and completion criteria, plus controlled lists (content kinds, licenses, modalities). Small, versioned and directly reusable as a starting vocabulary. [Profile](context-v/profiles/Profile__le-utils.md) | MIT |
| [OCW Studio](./ocw-studio) | MIT OpenCourseWare's authoring tool, driven by YAML site-config schemas | Content types (page, resource, video gallery, course metadata) are declared in YAML site configs, and content is stored as Markdown with front matter in Git. A declared-type model close to what curricula-v wants. [Profile](context-v/profiles/Profile__OCW-Studio.md) | BSD-3-Clause |
| [OCW Hugo themes](./ocw-hugo-themes) | Hugo themes that render OCW courses from Markdown | The render side of OCW Studio: how course Markdown and its front matter become a static course site, online and offline. [Profile](context-v/profiles/Profile__OCW-Hugo-themes.md) | BSD-3-Clause |
| [LibreTexts integrations](./libretexts) | LibreTexts' JavaScript integrations, including the Remixer | Home of the LibreTexts Remixer, the tool instructors use to assemble a new book from pages across the library. The study's clearest user-facing remix workflow. [Profile](context-v/profiles/Profile__LibreTexts-integrations.md) | GPL-3.0 |

### H. Relationships without a database

| Entry | Bet | What it answers for curricula-v | License |
|---|---|---|---|
| [Obsidian Dataview](./obsidian-dataview) | A query language over Markdown front matter, inline fields and links | Treats a folder of Markdown files as a queryable database with no database: front matter and `key:: value` inline fields become fields, links become relations. The model for relationships without a database in a vault. [Profile](context-v/profiles/Profile__Obsidian-Dataview.md) | MIT |
| [MarkdownDB](./markdowndb) | Indexes Markdown files, front matter, tags and links into SQLite or JSON | Builds an index from files while the files stay the truth: files, tags and links tables, with schema validation on front matter. A ready pattern for curricula-v's later index without making a database the source. [Profile](context-v/profiles/Profile__MarkdownDB.md) | MIT |
| [zk](./zk) | Plain-text Zettelkasten CLI with a link graph, templates and an LSP server | Notes and links as plain files, a SQLite index rebuilt from them, note templates per directory and an LSP for editors. Shows how templates per object type and a language server can make plain files feel structured. [Profile](context-v/profiles/Profile__zk.md) | GPL-3.0 |
| [LinkML](./linkml) | Schema language in YAML that generates JSON Schema, SHACL, OWL and Python | Write a data model once in YAML and generate JSON Schema, JSON-LD contexts, SHACL and code from it. A candidate for how curricula-v defines its own object types once and validates plain files against them. [Profile](context-v/profiles/Profile__LinkML.md) | Apache-2.0 |

## Referenced from other studies (not re-pinned)

These sit in [`studies/content-authoring-tools`](../content-authoring-tools)
and answer curricula-v questions too. Read them there.

- **mystmd** (`content-authoring-tools/mystmd`): typed directives, a
  published AST, numbered cross-references and citations from plain
  Markdown. The model for curricula-v's inline directives.
- **Logseq** (`content-authoring-tools/logseq`): block references and
  embeds, and what happened when the graph moved from Markdown files to
  SQLite.
- **SilverBullet** (`content-authoring-tools/silverbullet`): Markdown pages
  with queries and templates over front matter, kept as plain files.

## Downloads

[`downloads/`](downloads/) holds the public spec text, fetched on
2026-11-28. HTML pages were converted to Markdown; PDFs are kept as-is.
Every Markdown file opens with a header giving `source_url`, `fetched`,
`fetched_with`, `publisher` and the `license_terms` the source states; each
PDF has a `.source.md` sidecar with the same fields. The text belongs to its
publishers under the terms in each header. Some 1EdTech pages reference
images by relative path, so those images don't show locally.

### Fetched

| Folder | Documents | Terms (as stated) |
|---|---|---|
| `1edtech/` | Common Cartridge 1.3 (overview, implementation guide with profiles, conformance), CC index and standard overview; Thin CC implementation guide for CC 1.2 and 1.3; LTI 1.3 Core, LTI Advantage overview, LTI standard overview; QTI 3.0 overview, information model, implementation guide; CASE 1.0 (spec, information model, REST binding) and CASE 1.1 (spec, information model); CLR 2.0; Open Badges 3.0; Caliper 1.2; OneRoster 1.2 (overview, rostering information model, rostering REST binding) | © 1EdTech Consortium, under the 1EdTech specification license and IPR policy linked in each header |
| `moodle/` | GIFT format, Aiken format, Backup 2.0 general architecture, Backup API, Restore API | MoodleDocs: GNU GPL. moodledev.io: © Moodle Pty Ltd, no license stated |
| `metadata/` | DCMI Metadata Terms (complete); LRMI specification and concept schemes; schema.org LearningResource, Course, CourseInstance, DefinedTerm, AlignmentObject, EducationalOccupationalCredential | DCMI: CC BY 4.0. schema.org: CC BY-SA 3.0 |
| `xapi-cmi5/` | xAPI 2.0 public source text from the IEEE working group (front matter, overview, for content, for LRSs), cmi5 spec | Apache 2.0 (the xAPI text carries a draft "as is" disclaimer) |
| `papers/` | PathMX paper (the authors' copy from `pathmx-paths`) | © 2026 CCSC; non-commercial copying with notice |

### Not fetched

| Document | URL | Why |
|---|---|---|
| Common Cartridge 1.4 | https://www.imsglobal.org/spec/cc/v1p4/ | Member-only (403 Access Denied) |
| CC 1.0 to 1.3 PDF and schema packages | https://www.imsglobal.org/specificationdownload.cfm | No direct public file; the link redirects to a listing page |
| Thin CC 1.3 as its own document | https://www.imsglobal.org/cc/index.html | Superseded by the Thin CC implementation guide for CC 1.2 and 1.3, which is fetched |
| IEEE 9274.1.1-2023 (xAPI 2.0, published standard) | https://standards.ieee.org/ieee/9274.1.1/7321/ | Paywalled; the working group's public source text stands in |
| Moodle `.mbz` format specification | https://docs.moodle.org/dev/Backup_2.0_general_architecture | None is published; the architecture page is the closest public description |
| Courseware as Code (IEEE S&P paper) | https://ieeexplore.ieee.org/document/9247629 | Paywalled, no open copy found; citation in `downloads/papers/courseware-as-code.citation.md` |

### Papers

- Mark Johnson and Chris Alvin, "Toward True Differentiated Instruction with
  PathMX and Curriculum as Code," *Journal of Computing Sciences in
  Colleges* 41(8), 2026, pp. 46-60. DOI
  [10.5555/3820586.3820601](https://dl.acm.org/doi/10.5555/3820586.3820601).
  Fetched: `downloads/papers/pathmx-paper.pdf`.
- Julianna M. Rodriguez, Benjamin J. Allison, Christopher W. Apsey and Todd
  M. Boudreau, "Courseware as Code: Instituting Agile Courseware
  Collaboration," *IEEE Security & Privacy* 18(6), 2020, pp. 59-62. DOI
  [10.1109/MSEC.2020.3004960](https://doi.org/10.1109/MSEC.2020.3004960).
  Not fetched (paywalled).

## context-v

- [`context-v/profiles/`](context-v/profiles/): one profile per pin.
- [`context-v/vault-notes/`](context-v/vault-notes/): copies of the two
  vault notes that prompted this study, "Courseware as Code" and "Common
  Cartridge", copied on 2026-11-28 from Michael's Obsidian vault. Each copy
  says where it came from; the vault keeps the originals.

## Reading checklist

- [ ] **Objective and Standard/Publisher.** Compare CASE (OpenSALT
      `LsItem`/`LsAssociation`), CTDL-ASN, OSMT's Rich Skill Descriptors and
      Kolibri's learning-objectives schema. Which gives an objective its own
      address that any Lode can cite?
- [ ] **Prerequisites.** Metacademy dependencies, Oppia's
      `prerequisite_skill_ids`, CTDL pathway conditions, cmi5 move-on
      criteria and SCORM sequencing. Where on the spectrum from "list of
      links" to "rule engine" should Prereqs sit?
- [ ] **Lode and Session as files.** Carpentries episodes, Odin lessons,
      PathMX `*.lesson.md`, OLX verticals, cmi5 assignable units. What do the
      text-first ones put in front matter, and what in the body?
- [ ] **Pathway and Arc.** freeCodeCamp superblocks, OpenStax collections,
      PathMX `*.path.md`, CTDL pathways, Ed-Fi graduation plans. Is ordering
      a separate file that references units, or a property of each unit?
- [ ] **Remix.** OpenStax modules shared across books, freeCodeCamp blocks
      shared across superblocks, Kolibri Studio imports with source
      tracking, the LibreTexts Remixer, Open edX content libraries
      (`openedx-core`), Quarto includes. Which keep provenance when a part is
      reused?
- [ ] **Checkpoints and Assessments.** GIFT and Aiken (downloads),
      LiaScript inline quizzes, QTI 3.0 items (`qti-examples`) and their
      renderers. How much of QTI can a plain-text syntax express?
- [ ] **Deliverables to credentials.** Open Badges 3.0 achievements and
      criteria, CLR 2.0, CTDL credentials.
- [ ] **Journal.** xAPI statements and profiles vs. Caliper events.
- [ ] **Relationships without a database.** Dataview, MarkdownDB, zk and
      LinkML. Pick the index and validation approach for curricula-v files.
- [ ] **Interchange.** Which exports matter first: Common Cartridge
      (`cc2olx`, the CC viewer, the Ruby writer), OLX, cmi5, or schema.org
      metadata for publishing? Use the Saylor backups as the import test
      corpus.
