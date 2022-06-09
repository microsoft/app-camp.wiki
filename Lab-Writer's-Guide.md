Teams App Camp aims to provide the skills ISVs need to plan, design, and develop applications for the Teams App Store. App Camp provides an on-demand virtual workshop tuned to the needs of professional developers with solutions that serve many customers. The workshop is comprised of videos, hands-on labs, and written content. The approach is based on input from ISV participants in several live workshops and one-on-one consultations.

## Guidelines for lab development

App Camp is for experienced developers who are new to Microsoft and may have never used Microsoft Teams. Imagine a Slack developer who uses a Mac and Google Workspace and has never touched a Microsoft product; that developer should be able to consume this content with minimal confusion.

We should assume that students already have an application and don’t want to start all over again. We should respect that our ISV’s may already have an established business model and are likely to continue to serve non-Microsoft 365 customers. We should also recognize that ISV’s usually already have their own development toolchain, devops, build process, etc. and not prescribe these things. The strategy is to teach the development tasks that are specific to building a monetized Teams app, and help students understand these tasks well enough to adapt them to their own application and process.

To accommodate a wide range of developers, the labs should not assume the knowledge of any particular framework or UI library such as React or Angular. The lab code is written in vanilla (but modern!) JavaScript that runs natively in the [web browsers supported by Microsoft Teams](https://docs.microsoft.com/en-us/microsoftteams/limits-specifications-teams#browsers) and uses the most popular and widely known server framework (Express). Lab writers should avoid taking dependencies on any framework or library that is not itself a best practice for Teams applications. Dependencies we should take are the Teams JavaScript SDK, MSAL, Bot Framework SDK, Microsoft Graph SDK and Adaptive Card template SDK because using them is a best practice when developing Teams apps. Other libraries and modules may make the code more concise, but they require students to learn them; we should only assume they know JavaScript, Express, and standard web browser features.

### IMPORTANT NOTES
* The premise of these labs is that the student is extending an existing application into Microsoft Teams **without breaking it!** Therefore, the original simple web application should continue to work as each lab is completed.

* Unless otherwise noted, the "Extended" labs all build on Lab A03, which is the basic personal tab application.

* Please add a folder containing the completed solution for your lab in the [extend with capabilities](https://github.com/microsoft/app-camp/tree/main/src/extend-with-capabilities) folder.

* Please apply your new lab extension to the "All" solution folder as well. The "All" folder is great for demonstrations as all the labs have been completed. If your lab has some conflict with another lab such that they can't be combined in the "All" folder, please try to mitigate this and make it possible for the labs to work together!

* App Camp labs and documentation should follow the [Microsoft Writing Style Guide](https://docs.microsoft.com/en-us/style-guide/welcome/).

## Editing the lab instructions

App Camp uses MkDocs to generate a static web site that contains the labs and other instructions. The labs themselves are written in [MkDocs Markdown](https://www.markdownguide.org/tools/mkdocs/). Whatever markdown files are in the **docs** folder in the **main** branch will be compiled by github and posted at https://microsoft.github.io/app-camp/.

Lab editors should fork the app-camp repo or, if permitted, work within a branch named with the developer's initials such as "BG-SDKv2Update". When your edits are complete, submit a pull request to the **main** branch.

For local testing, you can install mkdocs on your computer and view the pages locally, even as you are working in a branch:

* Follow the instructions to install mkdocs: https://www.mkdocs.org/user-guide/installation/
* Install material for mkdocs: https://squidfunk.github.io/mkdocs-material/getting-started/
* At the root of the app-camp repo, run `mkdocs serve`
* Navigate to http://localhost:8000 to view the instructions; the browser will refresh automatically when you save your file

## Understanding ISVs

The needs of Independent Software Vendors (ISVs) are diverse. These organizations vary widely in both their familiarity and business alignment with Microsoft. Our content should be useful across these spectrums, addressing the needs of Microsoft 365 newcomers and loyalists alike.
ISV needs are different from those of enterprise developers and systems integrators. Here are a few of the key differences:

|   | Enterprise / Systems Integrators | Independent Software Vendors |
|---|---|---|
| 1 | Apps are written to solve specific problems in an organization. Developers benefit from the structure our tools generate (Teams Toolkit, SPFx, etc.) | Apps are targeted at broader markets. They are often already in production, serving users outside of Microsoft 365. Rewriting with our tools is not practical. |
| 2 | Solutions are deployed in one or a few tenants | Solutions are deployed at scale to thousands of tenants |
| 3 | Mix of low-code, pro-code developers, and IT pros | Professional developers, designers, product marketing, support engineers |
| 4 | Azure AD is a “given” in Microsoft shops | Identity schemes vary widely; popular choices are Auth0, Ping Federate, Okta, Identity Server, Google Identity Platform, Azure AD B2C, and Azure AD |
| 5 | Captive audience will cope with a few rough edges | Market-driven audience will reward usability and business impact |
| 6 | Service level expectations may be informal and often vary by application and organization. | Service levels are mission critical. ISVs are more likely to invest in devops, CI/CD, geo-redundancy, scalable microservices, etc. |

With these factors in mind, most of Microsoft’s existing developer documentation and training is targeted towards enterprise developers and systems integrators. Teams App Camp aims to complement this with content that:

* Doesn’t assume any prior familiarity with Microsoft products
* Teaches how to extend existing applications to Microsoft Teams and Microsoft 365, and how to build Microsoft Teams apps with any development platform
* Teaches how to build applications that provide Azure AD Single Sign-On to satisfy requirements of the Commercial Marketplace and Microsoft 365 App Compliance program – even if the application is already using another identity provider
* Shows techniques and best practices that are applicable in multi-tenant solutions where dozens or thousands of customers consume the application from a shared hosting environment
* Assumes a professional developer audience


