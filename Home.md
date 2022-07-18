Teams App Camp aims to provide the skills ISVs need to plan, design, and develop applications for the Teams App Store. App Camp provides an on-demand virtual workshop tuned to the needs of professional developers with solutions that serve many customers. The workshop is comprised of videos, hands-on labs, and written content. The approach is based on input from ISV participants in several live workshops and one-on-one consultations.

* The [lab prerequisites are here in this wiki](https://github.com/microsoft/app-camp/wiki/Prerequisites)
* If you want to write a lab, check [here in this wiki](https://github.com/microsoft/app-camp/wiki/Lab-Writer's-Guide)

App Camp is for experienced developers who are new to Microsoft and may have never used Microsoft Teams. Imagine a Slack developer who uses a Mac and Google Workspace and has never touched a Microsoft product; that developer should be able to consume this content with minimal confusion.

We should assume that students already have an application and don’t want to start all over again. We should respect that our ISV’s may already have an established business model and are likely to continue to serve non-Microsoft 365 customers. We should also recognize that ISV’s usually already have their own development toolchain, devops, build process, etc. and not prescribe these things. The strategy is to teach the development tasks that are specific to building a monetized Teams app, and help students understand these tasks well enough to adapt them to their own application and process.

To accommodate a wide range of developers, the labs should not assume the knowledge of any particular framework or UI library such as React or Angular. The lab code is written in vanilla (but modern!) JavaScript that runs natively in the [web browsers supported by Microsoft Teams](https://docs.microsoft.com/en-us/microsoftteams/limits-specifications-teams#browsers) and uses the most popular and widely known server framework (Express). Lab writers should avoid taking dependencies on any framework or library that is not itself a best practice for Teams applications. Dependencies we should take are the Teams JavaScript SDK, MSAL, Bot Framework SDK, Microsoft Graph SDK and Adaptive Card template SDK because using them is a best practice when developing Teams apps. Other libraries and modules may make the code more concise, but they require students to learn them; we should only assume they know JavaScript, Express, and standard web browser features.

### IMPORTANT NOTES
* The premise of these labs is that the student is extending an existing application into Microsoft Teams **without breaking it!** Therefore, the original simple web application should continue to work as each lab is completed.

* Unless otherwise noted, the "Extended" labs all build on Lab A03, which is the basic personal tab application.

* Please add a folder containing the completed solution for your lab in the [extend with capabilities](https://github.com/microsoft/app-camp/tree/main/src/extend-with-capabilities) folder.

* Please apply your new lab extension to the "All" solution folder as well. The "All" folder is great for demonstrations as all the labs have been completed. If your lab has some conflict with another lab such that they can't be combined in the "All" folder, please try to mitigate this and make it possible for the labs to work together!

* App Camp labs and documentation should follow the [Microsoft Writing Style Guide](https://docs.microsoft.com/en-us/style-guide/welcome/).

