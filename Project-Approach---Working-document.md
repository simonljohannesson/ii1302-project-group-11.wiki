# Project Approach - Working document 
```
Course: II1302
Project Group: 11
Project working name: Body-Count
Document owner: Simon Johannesson
```

---

## Abstract
- [x] Done, but may need to be revisited based on the turnout of the document.

This document describes the environment in which the project Body-Count will operate. It covers how the team will operate, the artifacts, the expected standards and level of rigor required.

---

## Document purpose
- [x] Done, but may need to be revisited based on the turnout of the document.

This document describes the environment in which the project will operate by identifying the practices to be followed and the tools to be used. This document: 
* Describes the way of working.
* Summarizes the use of practices, tools and associated guidelines.
* Indicates the level of rigor required for internal and external deliverables.
* Describes the procedures put in place to control the production of artifacts.

---

## Document scope
- [x] Done, but may need to be revisited based on the turnout of the document.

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

## Document overview
- [ ] Not done.

**This document contains the following sections ...**

---

## Objectives
- [ ] Not done.

**State the aims of the approach being taken. Are there specific risks or previously identified weaknesses that are being addressed? Is the approach trialing something new?**

The objective of the approach is to provide a good opportunity for the team to adopt a uniform and defined development process that promotes efficient development of qualitative, well-tested and safe software.

---

## Summary of approach
- [ ] Not done.

_High level description of the overall approach being taken and why. If the project has dispersed teams then state how the issues around communication scheduling and other "soft" factors will be handled._


### Interfaces 
- [x] Done.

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
- [ ] Not done.

_State any standards together with versions and dates, that the approach needs to conform to, and indicate, broadly, how this approach conforms. If compliance with the standard is critical, such as for medical equipment, the conformance description may need to be a separate an much more detailed document. Don't describe the standards fully, just the important features, and supply references and links to the standards full description._

The scope of the project is to create a working prototype, not a product that can be deployed to a customer. So any standards that would otherwise apply, for example GDPR, CCPA and any Cybersecurity standards, are not applicable at this stage. The developers should however keep in mind that the system will have to conform to this type of standards in the future and should do their best to build a system that is ready for change.

### Alternatives considered
- [ ] Not done.

_Briefly describe other approaches that were considered and, importantly, why they were not adopted. This will allow people to better understand why the actual approach is being used, and is useful for process improvement._



---

## Rigor
- [ ] Not done.

_Describe expected level of formalism, approach to review deliverables etc. Break down into groups of deliverables if necessary (to distinguish between deliverables that are expected to go trough acceptance review vs. deliverables that only need peers to look over vs. deliverable requiring thorough internal walkthroughs etc.) It is useful to reference any required standards to be clear how the standards are supported._

---

## Selection of practices
- [ ] Not done.

_List the practices that will constitute the desired way of working for this project. A rationale for the selection should be added. Also list (if any) the tacit practices that this project would make use of._

### Software specifications
- [ ] Not done.

All public ``classes`` and ``functions`` should have software specifications that contain the following:
    * A short description of what it does.
    * Function specifications should also provide:
         * Any side effects.
         * Expected argument specification when the language is dynamically typed.
         * Output specification when the language is dynamically typed.

### Software development guidelines
- [ ] Not done.

Software development best practices should be followed during the development of the project. Notable practices are:
    * The Don't Repeat Yourself principle, reusing code will increase the development speed, facilitate more manageable maintenance and help prevent introduction of difficult to find bugs.
    * A code section is considered done only when:
        * **Meaningful** unit tests are done.
        * The software specification requirement is fulfilled.
    * Error conditions should be handled with exceptions in Javascript.
    * Functions should not return ``null`` unless specified.

---

* Writing software specifications
    * Where and how they are written/modeled.
    * Interface specifications, could be important considering an api will be opened.

* Working with Git/Github
    * Testing requirements
    * Extent of unit tests (all code except UI)
    * Failing tests and merging to master etc
    * API & database mocking.
    * Cloud testing requirements
* Working with scrum & incremental development
* Decision making, speed of development over maintainability and application scaling? -> Technical debt high.

---

## Selection of tools
- [ ] Not done.

**Describe the tools to use for which area and reference any assets to use with the tools (if relevant). Reference the appropriate tool guides.**

* Scrum
* Git
* Github
* Vue version ?
* Node version ?
* Jest version ?
* Mirage version ?
* Cloud
    * IBMCloud
    * Cloudant (CouchDB) - NoSQL database
    * Cloud functions

--- 

## Improvement strategies
- [ ] Not done.

**Describe the main approach to process improvement (anything from "Run periodic reviews of team performance and applicability of the way teams work..." to referencing a commercial process improvement framework.**

Example: Make use of the scrum retrospectives to find if any part of the process has hindered or been suboptimal for the purpose of this project.

---

## Evaluation criteria
- [ ] Not done.

**This section specifies how to measure the actual effectiveness of the way of working.**