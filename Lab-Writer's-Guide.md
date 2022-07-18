## Guidelines for lab development

## Editing the lab instructions

App Camp uses MkDocs to generate a static web site that contains the labs and other instructions. The labs themselves are written in [MkDocs Markdown](https://www.markdownguide.org/tools/mkdocs/). Whatever markdown files are in the **docs** folder in the **main** branch will be compiled by github and posted at https://microsoft.github.io/app-camp/.

Lab editors should fork the app-camp repo or, if permitted, work within a branch named with the developer's initials such as "BG-SDKv2Update". When your edits are complete, submit a pull request to the **main** branch.

For local testing, you can install mkdocs on your computer and view the pages locally, even as you are working in a branch:

* Follow the instructions to install mkdocs: https://www.mkdocs.org/user-guide/installation/
* Install material for mkdocs: https://squidfunk.github.io/mkdocs-material/getting-started/
* At the root of the app-camp repo, run `mkdocs serve`
* Navigate to http://localhost:8000 to view the instructions; the browser will refresh automatically when you save your file


