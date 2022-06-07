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

## Editing the lab instructions

App Camp uses mkdocs to generate a static web site that contains the labs and other instructions. Whatever markup is in the **main** branch will be compiled by github and posted at https://microsoft.github.io/app-camp/.

For local testing, you can install mkdocs on your computer and view the pages locally:

* Follow the instructions to install mkdocs: https://www.mkdocs.org/user-guide/installation/
* Install material for mkdocs: https://squidfunk.github.io/mkdocs-material/getting-started/
* At the root of the app-camp repo, run `mkdocs serve`
