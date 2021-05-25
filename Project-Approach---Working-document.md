# Project Approach - Working document 

    Course: II1302
    Project Group: 11
    Project working name: Body-Count
    Document owner: Simon Johannesson

---

## Abstract
_Done, but may need to be revisited based on the turnout of the document._

This document describes the environment in which the project Body-Count will operate. It covers how the team will operate, the artifacts, the expected standards and level of rigor required.

---

## Document purpose
_Done, but may need to be revisited based on the turnout of the document._

On an abstract level the document should be a _tool_ which can help the persons with the "Development Competency" assist the other team members with the points outlined in the Essence framework. [p.47, [Essence](https://www.omg.org/spec/Essence/1.2/PDF)]

On a more specific level, this document describes working procedures and the environment in which the project will operate by identifying the practices to be followed and the tools to be used. This document: 
* Describes the way of working.
* Summarizes the use of practices, tools and associated guidelines.
* Indicates the level of rigor required for internal and external deliverables.
* Describes the procedures put in place to control the production of artifacts.

---

## Document scope
_Done, but may need to be revisited based on the turnout of the document._

The scope of this document is limited to consideration of:
* The environment for the software development in the project.

The scope of this document does not include consideration of:
* Project and program management.
* Integration testing.
* Hardware development.
* Development of project architecture.

---

## Project background

The project consists of mainly two parts, during the course of the project they have been referred to as the Cloud part, and the Hardware part. The Cloud part provides the backend functionality needed as well as a web app that is open for users. Meanwhile the Hardware part provides the necessary information to the backend via the Internet. 

---

## **Document overview**


**This document contains the following sections ...**

---

## Objectives

_State the aims of the approach being taken. Are there specific risks or previously identified weaknesses that are being addressed? Is the approach trialing something new?_

The objective of the approach is to provide a good opportunity for the team to adopt a uniform and defined development process that promotes efficient development of qualitative, well-tested and safe software.

---

## **Summary of approach**

_High level description of the overall approach being taken and why. If the project has dispersed teams then state how the issues around communication scheduling and other "soft" factors will be handled._


### Interfaces 
_Proof read me_

_How does the approach tie in with the approaches outside the project. For instance, an iterative project may need to tie-in to a program which is more waterfall based, or the project may contain an outsourced portion of work that is treated like a black box._

The relevant interfaces identified are:

 * Hardware & Cloud integration
 * Backend & Webapp integration
 * Server/Server functionality & Database integration

#### Hardware & Cloud integration
As mentioned in the Project Background section there are two main parts of the project, Cloud and Hardware. The project is being carried out by a team of five members. Two of the members work with the Hardware part and three members work with the Cloud part. The work with Hardware inherently makes it difficult apply agile working methods, so there is a slight disconnect from how work is carried out in the Cloud and the Hardware. Furthermore the Hardware is out of scope in this document. 

The interface in question is the messages that are being sent from the IoT-devices to the backend functionality that handle them. To minimize the risk of building a bridge that doesn't meet at the middle **the following precautions should be taken by the Hardware team and the Cloud team**:

 * The **specifications of the interface shall be agreed upon and documented** by 
   the teams, as soon as any of the parties need to make any  type of decision based on the specification. The specification shall include at least the protocol being used and the format and content of the payload if applicable.
 
 Since the Hardware team may run the risk of not being able to conform to the specifications due to circumstances out of their control **the Cloud team should additionally take the following precautions**:

  * Build the backend connected to the interface in a way that the interface itself
    can be easliy replaced by another protocol.

#### Backend & Webapp integration
In order to allow the backend and Webapp development to be able to occur in parallell it is important that the HTTP API that is opened up by the backend is well defined and does not change once a part of the specification has been established.

To conform with these requirements the Cloud team should:
 * If at any point either of the Webapp or Backend should need the specification of a part of the interface, it shall be agreed upon and documented.
 * During refactoring the documentation should be reviewed in order to assert that the specificatios are followed.


#### Server/Server functionality & Database integration
Since the database is being accessed by two cloud services the entire database can be viewed as an interface. Thus, it's important that the database design is not changed without an agreement between the owners of the two services.

In order to minimize risks with the database the following actions should be taken:

* The developers should do research on the specific database early on.
* The developers should put effort into undersanding how they want to use the database early on, and design and document the database accordingly.
* The database should be designed in a way that it is ready for change.
* If at any time the database needs to change the owners of the two cloud services should agree upon the changes and document them.

### Standards

_State any standards together with versions and dates, that the approach needs to conform to, and indicate, broadly, how this approach conforms. If compliance with the standard is critical, such as for medical equipment, the conformance description may need to be a separate an much more detailed document. Don't describe the standards fully, just the important features, and supply references and links to the standards full description._

The scope of the project is to create a working prototype, not a product that can be deployed to a customer. So any standards that would otherwise apply, for example GDPR, CCPA and any Cybersecurity standards, are not applicable at this stage. The developers should however keep in mind that the system will have to conform to this type of standards in the future and should do their best to build a system that is ready for change.

---

## Rigor
_Describe expected level of formalism, approach to review deliverables etc. Break down into groups of deliverables if necessary (to distinguish between deliverables that are expected to go trough acceptance review vs. deliverables that only need peers to look over vs. deliverable requiring thorough internal walkthroughs etc.) It is useful to reference any required standards to be clear how the standards are supported._

The team members should strive to follow the outlined processes and guidelines in the document, if they have not been followed the code resulting from them should not be allowed to be merged with the production branch without the proper amendments and/or reviews.


---

## Selection of practices

_List the practices that will constitute the desired way of working for this project. A rationale for the selection should be added. Also list (if any) the tacit practices that this project would make use of._

The following sections outline the practices that the team should follow for the duration of the project.

### Software specifications

All interfaces, public ``classes`` and public ``functions`` should have software specifications that contain the following:

* A short description of what it does.
* Function specifications should also provide:
    * Any side effects.
    * Expected argument specification when the language is dynamically typed.
    * Output specification when the language is dynamically typed.

Any software that cannot contain it's own software specification, such as the database, the IBM API and interfaces, should still have software specifications. The documentation should be placed in the respective folder in the GitHub repository and be clear with examples if applicable.

### Software development guidelines

_Description of this section? Seems to by my own added section._


#### Leveraging team members with Development Competency
To make sure that the team members can be as productive as possible, the people in the team with the "Development Competency" should lend themselves towards the other team members to assist with troubleshooting and resolution of coding problems as necessary.

#### Working within the designed architecture
When new functionality is implemented should be so within the bounds of the current [architecture](https://lucid.app/lucidchart/ae22f52a-3dd9-40cf-acc5-8bf036a64b0f/edit?page=ZfeB8VbHESR7#). If any team member is unable to see a solution implemented within the current architecture, then it is important that the team member raises the issue with someone with the "Development Competency". Once the issue has been raised, it should be the responsibility of the persons in the team with the "Development Competency" to assist the other team members to eihter find a solution within the architecture or augment the architecture in a way so that a viable solution can be created within it.

#### General guidelines
Software development best practices should be followed during the development of the project. Notable practices include:

* The Don't Repeat Yourself principle, reusing code will increase the development speed, facilitate more manageable maintenance and help prevent introduction of difficult to find bugs.
* A code section is considered done only when:
    * _Meaningful_ unit tests are written, where applicable.
    * The software specification requirement is fulfilled.
* When designing functions the developer should take care to not return ``null`` or magic numbers as a way to describe error conditions.

#### Working with Git and Github
The production branch in the Github repository should be set up in a way that it is impossible to push to it directly. If anyone wants to add their code to the production branch they shuould submit a Pull Request for the branch, which should have already merged in the production branch in order to assert that any merge conflicts already have been dealt with.

The team has a collective responsibility for reviewing the Pull Requests, and if in doubt the team members should request assistance from the one of the team members with the Development Competency.

Before submitting a Pull Request the team members should assert that the requirements in this guide have been met, and that all unit tests are showing green and that code that cannot be tested any other way has been acceptance tested.

Before merging a Pull Request the reviewer should assert that the unit tests are succeeding, as well as review the code that was submitted.

#### API resource management
Since the IBM API has limited resources available in the plan that the project is on it is important to avoid sending unecessary API calls during the development of the components that rely on the API. In order to let the development of functionality proceed separately from the API that it relies on the team has decided to use the framework Mirage which is able to "catch" the API calls and reply to them without calling the actual API.

#### Technical debt
The purpose of the project is to build a prototype and the time constraint is fairly imposing. The team has decided to favor speed of decision making and development over the maintainability and scalability of the application. So the team members should consider that severe technical debt might impede the development at the later stages of the project, but at the same time remember that some technical debt is acceptable in order to speed up the development pace.


---

## Selection of tools

_Describe the tools to use for which area and reference any assets to use with the tools (if relevant). Reference the appropriate tool guides._

Project wide: 
* Scrum, agile working method that is built on the Essence framework. Scrum usage is based on the publication 'Scrum and XP from the trenches - How we do Scrum' by Henrik Kniberg at InfoQ. The publication can be found [here](https://www.infoq.com/minibooks/scrum-xp-from-the-trenches-2/).

* Git, version control software. Git has extensive documentation available and a large community of users. Information about and how to work with Git can be found on the official [website](https://git-scm.com/) which also include the notable [GitPro book](https://git-scm.com/book/en/v2).

* Github, provider of cloud hosting of software using Git. Used to allow the team to use version control in a distributed way. [Official website](https://github.com/). The projects repository is available [here](https://github.com/simonljohannesson/ii1302-project-group-11) and any team member that is expected to contribute to the repository should be granted access by the repository owner.

Web app:
*  Node.js, the Javascript runtime environment that the frontend is designed to run on. Version 14 is used. 
* Vue, frontend framework used to build the web app. Version 3. [Documentation](https://v3.vuejs.org/guide/introduction.html).
* Mirage, API stubbing framework. 

Backend:
* Node.js, the Javascript runtime environment that the code runs on in the backend. Version 12 is used.
* Vue Jest, unit testing framework. Version 26. [Documentation](https://jestjs.io/docs/getting-started).
* IBM Cloud, is the cloud service provider chosen for the project. The backend functionality is built using a combination of services provided by [IBM Cloud](https://cloud.ibm.com/) and code that runs within actions that are triggered by for example requests to the open API. Documentation is scattered on the IBM website.
* Cloudant, a NoSQL database that IBM provides as a cloud service. Documentation can be found [here](https://cloud.ibm.com/docs/Cloudant?topic=Cloudant-getting-started-with-cloudant&_ga=2.42518757.1165320250.1604321683-1614077795.1594908456) at the time of writing, but IBM links have not proven to be stable so the link may break. The Cloudant database is built on top of the database [CouchDB](https://docs.couchdb.org/en/3.1.1/) that is currently running version 3.1.1 which can still be accessed via the [CouchDB API](https://docs.couchdb.org/en/3.1.1/api/index.html)


--- 

## Improvement strategies
_Describe the main approach to process improvement (anything from "Run periodic reviews of team performance and applicability of the way teams work..." to referencing a commercial process improvement framework._

Among the available tools the Scrum retrospective has been identified as the most impactful and workable approach for process improvement. The retrospective is carried out by the team at the end of each sprint and lets every team member give input on the positives and negatives of the sprint as well as give improvement suggestions. 

The retrospective will during the duration of the project also let the team members raise any concernes over any process that has hindered or been suboptimal for the purpose of the project and any raised concern should be discussed by the team.

The retrospective is also a venue for analyzing whether a previously changed process has had the desired effect or if it needs to be reevaluated further.

An implication of letting the retrospectives include the handling of improvement strategies is that the team is not encumbered by a new meeting or bureaucratic process that would take time away from the development of the product.

Since there are no external teams or managers that are expected to give input regarding process improvement there is no strategy in place to handle that. 

---

## Evaluation criteria

_This section specifies how to measure the actual effectiveness of the way of working._

When learning how to work with Scrum a first impression might be that the story points could be a good KPI for evaluating the effectiveness of the teams working procedures. However, the team is inexperienced with estimating time consumption of tasks, especially when it comes to tasks that require technologies they lack experience in. Even in general does the new technologies mean that the team members lack a solid baseline from where to draw conclusions on the effectiveness of the work procedures.

With the above paragraph in mind the conclusion is that the evaluation criterion will lack a strong definition. The team members will evaluate the work processes continuously and the evaluation will rely on the gut feeling. If a team member finds that a process feels bad, cumbersome, restrictive or unecessary the member should raise the issues. Likewise if a member feels that a process works well this can also be raised in the same manner. Either way the process should be discussed and analyzed by the members - typically during the next retrospective but perhaps earlier if necessary - with the following in mind: 

* What goal does the process set out to achieve?
* Is the process successful at achieving the goal?
* Is the process the absolute minimum required to achieve the goal?
* Can the process be improved?

Changes to the process should be implemented according to the outcome of the discussion. 

---