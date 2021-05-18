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

**High level description of the overall approach being taken and why. If the project has dispersed teams then state how the issues around communication scheduling and other "soft" factors will be handled.**

### Interfaces 
- [ ] Not done.

How does the approach tie in with the approaches outside the project. For instance, an iterative project may need to tie-in to a program which is more waterfall based, or the project may contain an outsourced portion of work that is treated like a black box.

### Standards
- [ ] Not done.

State any standards together with versions and dates, that the approach needs to conform to, and indicate, broadly, how this approach conforms. If compliance with the standard is critical, such as for medical equipment, the conformance description may need to be a separate an much more detailed document. Don't describe the standards fully, just the important features, and supply references and links to the standards full description.

### Alternatives considered
- [ ] Not done.

Briefly describe other approaches that were considered and, importantly, why they were not adopted. This will allow people to better understand why the actual approach is being used, and is useful for process improvement.


---

## Rigor
- [ ] Not done.

**Describe expected level of formalism, approach to review deliverables etc. Break down into groups of deliverables if necessary (to distinguish between deliverables that are expected to go trough acceptance review vs. deliverables that only need peers to look over vs. deliverable requiring thorough internal walkthroughs etc.) It is useful to reference any required standards to be clear how the standards are supported.**

---

## Selection of practices
- [ ] Not done.

**List the practices that will constitute the desired way of working for this project. A rationale for the selection should be added. Also list (if any) the tacit practices that this project would make use of.**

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