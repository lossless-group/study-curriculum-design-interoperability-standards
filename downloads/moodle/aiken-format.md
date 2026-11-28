---
title: "Aiken format"
source_url: https://docs.moodle.org/en/Aiken_format
fetched: 2026-11-28
fetched_with: firecrawl
publisher: Moodle HQ (MoodleDocs)
license_terms: "GNU General Public License (MoodleDocs: 'Content is available under GNU General Public License unless otherwise noted')"
---

> Resolved URL: https://docs.moodle.org/503/en/Aiken_format (Moodle 5.3 docs). Permanent link: https://docs.moodle.org/503/en/index.php?title=Aiken_format&oldid=143065. Page last edited 17 March 2022. Site navigation chrome removed.

# Aiken format

From MoodleDocs

[Main page](https://docs.moodle.org/503/en/Main_page "Main page") ► [Managing a Moodle course](https://docs.moodle.org/503/en/Managing_a_Moodle_course "Managing a Moodle course") ► [Questions](https://docs.moodle.org/503/en/Questions "Questions") ► [Managing questions](https://docs.moodle.org/503/en/Managing_questions "Managing questions") ► [Export questions](https://docs.moodle.org/503/en/Export_questions "Export questions") ► Aiken format

[Export questions](https://docs.moodle.org/503/en/Export_questions "Export questions")

- Aiken format
- [GIFT format](https://docs.moodle.org/503/en/GIFT_format "GIFT format")
- [Moodle XML format](https://docs.moodle.org/503/en/Moodle_XML_format "Moodle XML format")
- [XHTML format](https://docs.moodle.org/503/en/XHTML_format "XHTML format")

## Contents

- [1 About Aiken format](https://docs.moodle.org/503/en/Aiken_format#About_Aiken_format)
- [2 Importing](https://docs.moodle.org/503/en/Aiken_format#Importing)
- [3 Hints and Tips](https://docs.moodle.org/503/en/Aiken_format#Hints_and_Tips)
- [4 See also](https://docs.moodle.org/503/en/Aiken_format#See_also)

## About Aiken format

The **Aiken format** is a very simple way of creating multiple choice questions using a clear human-readable format in a text file. (The [GIFT format](https://docs.moodle.org/503/en/GIFT_format "GIFT format") has many more options and perhaps is less prone to errors, but doesn't look as straightforward as AIKEN. ) The question must be all on one line. Each answer must start with a single uppercase letter, followed by a period '.' or a bracket ')', then a space. The answer line must immediately follow, starting with "ANSWER: " (NOTE the space after the colon) and then giving the appropriate letter.

IMPORTANT NOTES:

- You have to save the file in a **text format**. Don't save it as a Word document or anything like that.
- Non-ASCII characters like 'quotes' can cause import errors. To avoid this always save your text file in [UTF-8 format](https://docs.moodle.org/503/en/UTF-8 "UTF-8") (most text editors, even Word, will ask you).
- The answer letters (A,B,C etc.) and the word "ANSWER" **must** be capitalised as shown below, otherwise the import will fail.

Here is an example of the format:

```
What is the correct answer to this question?
A. Is it this one?
B. Maybe this answer?
C. Possibly this one?
D. Must be this one!
ANSWER: D

Which LMS has the most quiz import formats?
A) Moodle
B) ATutor
C) Claroline
D) Blackboard
E) WebCT
F) Ilias
ANSWER: A
```

Both these examples imported into Moodle gave questions looking like:

Which LMS has the most quiz import formats?
Choose one answer.

- a. Blackboard
- b. WebCT
- c. ATutor
- d. Moodle
- e. Claroline
- f. Ilias

## Importing

When importing there are many options, but these do not influence Aiken Format import:

- Get category from file \[\_\]
- Get context from file \[\_\]
- Match grades \[Error if grade not listed/Nearest grade if not listed\]
- Stop on error \[Yes/No\]

## Hints and Tips

- Use a text editor, like PSPad, (Windows "notepad" may not save with right encoding) to write the file with questions and save as a TXT file in [UTF-8 format](https://docs.moodle.org/503/en/UTF-8 "UTF-8"). Use only simple ' not slant ones ´ \` ! Avoid other exotic characters like ... HORIZONTAL ELLIPSIS ( [http://www.fileformat.info/info/unicode/char/2026/index.htm](http://www.fileformat.info/info/unicode/char/2026/index.htm), three dots as a single character).

- [Moodle XML Converter](https://moodle.heroku.com/) \- more extensive version of AIKEN format. Supports almost all Moodle questions types - multichoice, shortanswer, cloze, essay, order, matching, numeric, truefalse

## See also

- [Import questions](https://docs.moodle.org/503/en/Import_questions "Import questions")
- [GIFT](https://docs.moodle.org/503/en/GIFT "GIFT")

Retrieved from "[https://docs.moodle.org/503/en/index.php?title=Aiken\_format&oldid=143065](https://docs.moodle.org/503/en/index.php?title=Aiken_format&oldid=143065)"

Categories: [Questions](https://docs.moodle.org/503/en/Category:Questions "Category:Questions"), [Quiz](https://docs.moodle.org/503/en/Category:Quiz "Category:Quiz")

This page was last edited on 17 March 2022, at 13:00.

Content is available under [GNU General Public License](https://docs.moodle.org/dev/License) unless otherwise noted.
