The following is the proposed style guide for converting from the draft GBFS spec to Markdown. Normal structures should use Github-flavored markdown syntax directly. 

* The entire document should be in one file called `gbfs.md`
* Versioning will be done via git tags
* Spaces should be used instead of tabs
* JSON and code blocks should use 2 spaces for indentation
* Markdown should use 4 spaces for indentation (for lists, etc)

Original | Markdown
---------|----------
Title | `#`
Section Header | `##`
Subsection Header | `###`
JSON examples | Github-flavored markdown has the ability to include a language formatter, so include the “json” string to ensure that the code samples are highlighted properly. Code blocks will still need to be indented as they are in the document (2 spaces).
Tables (API parameters) | Use the simple table formatting as described here (without the outer pipes): https://help.github.com/articles/github-flavored-markdown/#tables
Page Numbers | These can be ignored as there is no notion of “page” in the markdown file

