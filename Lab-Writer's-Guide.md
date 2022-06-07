Teams App Camp aims to provide the skills ISVs need to plan, design, and develop applications for the Teams App Store. Based on input from ISV participants in several live workshops and one-on-one consultations, App Camp provides an on-demand virtual workshop comprised of videos, hands-on labs, and written content.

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

Lab writers should be aware of this and ensure labs meet these criteria.

## Guidelines for lab development

App Camp is for experienced developers who are new to Microsoft and may have never used Microsoft Teams. Imagine a Slack developer who uses a Mac and Google Workspace and has never touched a Microsoft product; that developer should be able to consume this content with minimal confusion.

We should assume that students already have an application and don’t want to start all over again. We should respect that our ISV’s may already have an established business model and are likely to continue to serve non-Microsoft 365 customers. We should also recognize that ISV’s usually already have their own development toolchain, devops, build process, etc. and not prescribe these things. The strategy is to teach the development tasks that are specific to building a monetized Teams app, and help students understand these tasks well enough to adapt them to their own application and process.
To accommodate a wide range of developers, the labs should not assume the knowledge of any particular framework or UI library such as React or Angular. The lab code is written in vanilla (but modern!) JavaScript that runs natively in the [web browsers supported by Microsoft Teams](https://docs.microsoft.com/en-us/microsoftteams/limits-specifications-teams#browsers) and uses the most popular and widely known server framework (Express). Lab writers should avoid taking dependencies on any framework or library that is not itself a best practice for Teams applications such as the Teams JavaScript SDK, MSAL, Bot Framework SDK, and Adaptive Card template SDK. Other libraries and modules may make the code more concise, but they require students to learn them; we should only assume they know JavaScript, Express, and standard web browser features.

Labs should follow the [Microsoft Writing Style Guide](https://docs.microsoft.com/en-us/style-guide/welcome/)

## Lab structure

As a foundation, students will begin with a few core labs:

* In the first lab, students set up a simple web application, which is provided. This app is “zero Microsoft” written in vanilla (but modern!) JavaScript; it should be understandable by almost any web developer. Two starting options are available, one for apps that already use Azure AD and one for apps that use some other identity system.
* Students port the starting web application to a Teams app with tabs that implement Azure AD SSO, even if they started with no Azure AD at all.
* Students style the app based on the Microsoft Teams UI Kit Figma guidance

Students are then invited to “choose your own adventure” and extend the app in several ways:

* Add app store licensing using an App Source simulator and sample licensing service
* Add a messaging extension with adaptive cards
* Add a task module
* Add deep linking into a Teams application
* Add a configuration page so the tabs work in Teams channels and group conversations
* Use Proactive Bots or the Activity Feed API to notify users in Teams 
* Add a Meeting app
* Add a conversational bot 
* Use the Microsoft Graph in Teams apps  
* (Experimental; sample only) – Run the personal tab and messaging extension in Microsoft Outlook

Short, scenario-based labs (like the [Bot Builder samples](https://github.com/microsoft/BotBuilder-Samples/tree/main/samples/javascript_nodejs)) will allow students to focus on the features they need without completing a long sequence of labs.

## Lab scenario

The labs guide students through the creation of a Northwind Orders application which assists employees in managing orders, products, and inventory. The labs make use of the venerable Northwind database to convey the idea of a “real” application with some business logic. 
There are nine employees in the Northwind database. Employees are associated with customer orders using a simple foreign-key relationship. Each application user logs in as an employee (though the Northwind employee name and Azure AD user name will vary) and can view “their” orders and drill into details about them. 
Although the Northwind database isn’t structured for multitenancy (it would need to maintain different employees, orders, products, etc. for each SaaS customer), for development purposes it shows patterns that might be used in an order management SaaS service.

## Editing the lab instructions

App Camp uses mkdocs to generate a static web site that contains the labs and other instructions. Whatever markup is in the **main** branch will be compiled by github and posted at https://microsoft.github.io/app-camp/.

For local testing, you can install mkdocs on your computer and view the pages locally:

* Follow the instructions to install mkdocs: https://www.mkdocs.org/user-guide/installation/
* Install material for mkdocs: https://squidfunk.github.io/mkdocs-material/getting-started/
* At the root of the app-camp repo, run `mkdocs serve`
