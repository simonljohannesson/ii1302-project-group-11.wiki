# Bodycount Project Serverless Backend Component Description

---
    Course: II1302
    Project Group: 11
    Project working name: Body-Count
    Document owner: Simon Johannesson
---

Note: This document is part of the Projects Wiki page on Github. Link to [self](https://github.com/simonljohannesson/ii1302-project-group-11/wiki/Component-Description-Serverless-Backend)

---

## 1 Introduction

This document aims to provide a description of the Serverless Backend of the Body-Count project. Only the functionality connected to the open HTTP API is considered, thus the part of the backend that handles functionality connected to the IoT-device is _not_ in scope.

As the development of the component progresses so should this document.

---

### 1.1  Document Purpose
The purpose of this document is to describe the behavior and interfaces of the Serverless Backend functionality component in order to:

* Enable the implementation and maintenance effort to be sized and managed
* Establish the dependencies that exist with other components
* Support the independent development of this component

---

### Component introduction and definition

The component consists of three sub-components: the HTTP API, the IBM cloud functions and the NoSQL database. The sub-components could by all means potentially be viewed as their own components, but since they are reasonably small and highly intergrated the decision was made to consider them as a single component.

Below is a short bottom-up approach to what the sub-components do and how they are connected.

The NoSQL database holds the data needed for the project, the service is provided by IBM Cloudant which is built on top of Apache CouchDB. CouchDB provides an HTTP API to it's functionality.

The IBM Cloud functions are made up of what IBM calls Actions. The actions are best described as scripts that are run in a runtime enviromment provided by IBM, the user of the cloud can choose one of several different runtime environments. The Actions interact with the database via the database HTTP API. For more practical information see section 7.

The projects HTTP API is implemented using the API service provided by IBM Cloud. The different operations are linked to the Actions mentioned above.

### 1.2    Document Scope
The scope of this document is limited to consideration of:

* The specification of the required behaviors for this component
* The specification of the interfaces that this component must implement
* Listing the required interfaces that this component depends upon
* Optionally specifying the internal structure and design of the component.

The scope of this document does not include consideration of:

* Any unit tests that's required to verify that this component conforms and performs to its specification
* The specification or implementation of any other components that depend upon this component or that this component depends upon.

---

### 1.3    Document Overview

This document contains the following sections:

* Required Behavior – behavior that is required from the component in terms of the responsibilities that it must satisfy and related requirements
* Implementation Constraints – constraints like implementation environment, implementation language and related patterns, guidelines and standards
* Provided Interfaces – the interfaces that the component must provide specified in terms of their signatures and constraints
* Required Interfaces – lists the interfaces that the component depends upon 
* Internal Structure – optionally specifies the internal design structure of the component in terms of its constituent components and their relationships

---

## 2   Required Behavior

This section specifies the behavior that is required from the component in terms of:
* The responsibilities that it must satisfy
* The functions or services it must provide for its clients
* The non-functional requirements that relate to each of these

The component is responsible for giving access to the functionality neccessary for the Body-Count User Interface. The functionality is provided via an HTTP API. The User Interface should be considered a completely separate component, and as such no part of the User Interface will be rendered in the backend.

Functionality currently provided:

* Allow an external caller create a new room.
* Allow an external caller to retreive room count information.
* Allow an external caller to change the room count.

The file [Cloud.md](https://github.com/simonljohannesson/ii1302-project-group-11/blob/master/cloud/cloud.md) in the Cloud directory in the projects Github repository is used to document the database design, so that document may need to be updated if something in this component is changed in a way that also affects the database design.

---

## 3   Implementation Constraints
This section specifies the constraints acting upon the implementation of the component, such as:

* The deployment environments within which it must operate
* What language(s) it must be written in
* The component frameworks it should operate within
* Other architectural standards and structures to which it must conform
* Guidelines that should be followed, including modeling guidelines and coding guidelines and standards
* Environment constraints such as memory footprint and other resource usage constraints.
* How to relate to technical debt during the lifetime of the component and project.
 
### Cloud actions runtime environment
As mentioned in the 'Component introduction and definition' section the Actions run in a runtime environment provided by IBM. The runtime environment chosen is ``Node.js 12``. The runtime provided by IBM does not include the common Node HTTP function ``Fetch`` so instead the ``Axios`` function should be used.

Since the runtime is not shared between the Actions it is possible to implement some Actions with the intention of running them in a different runtime enviromnent, for example Python. That is, however, highly discouraged. Since it would add extra compliexity to the backend solution. The solution should be kept as simple as possible.

Since the Actions behave like scripts there is no persistence in the environment itself, so the scripts cannot and should not try to hold state.

### DevOps
At the start of the project there was an interest to try and use a DevOps CI/CD flow, IBM has a service that is able to provide that. However, the resource it uses is shared with another service that is vital to other components of the project. Unfortunately the Payment Plan that the project is on does not have enough resources to run both of the services, thus the team had to opt out from using the DevOps service.

### API
The API interface and it's related functionality should be implemented with consistency in mind, so there are some requriements.

When an API calls fails the reply content should contain a JSON object of the following format:

```
{
    error: <error message>
}
```

Successful API calls should ideally not contain unexpected information.

### Shared resources

When working on shared resources such as the HTTP interface or the database the developers should refer to the [Project Approach document](https://github.com/simonljohannesson/ii1302-project-group-11/wiki/Project-Approach). 
This to make sure that all developers that rely on the resources have an opportunity to give input regarding any design decisions which may impact them.


### Technical debt

First a short history lesson.

The Actions previously relied on IBM's pre-made Actions which handled the communication with the Cloudant database, the Actions were linked together in what IBM calls a Sequence. Each Actions output is the input of the next action in the sequence, a noble idea which was thought to aid in the goal to not write duplicated code. It turns out however that the workflow was cumbersome for the developers to a point where the was unsustainable. The owner of the component decided that it was for the best to refactor the Actions so that they instead would call the underlaying database directly. 

The refactoring was successful and the Actions are subsequently much simpler and easier to work with. The refactoring main focus was to provide a new better way of working for the developers, but time constraints made the developers focus on the functionality rather than the testability and maintainability.

Some necessary improvements have been identified for the future development in order to be able to build a scalable and maintainable solution, these are:

* Publish/Create a custom runtime environment on IBM Cloud from which the Actions can import any reusable code needed, to comply with the DRY principle and simplify development.
* Refactor the Actions so that they are more easily testable.

In order to implement the functionality needed for the product prototype within the given time frame the team had to sacrifice security. This must certainly be handled in future development. The lack of security pertains to authentication, and authorization of the user which is making changes to the database. Currently the API caller is presumed to be telling the truth regarding it's identity, naturally an assumption like that can not and should not be made with a live product. Furthermore, the API is currently not locked with any kind of API key or token. In order to safeguard against malicious actors it should be in the best interest of the developers and product owner to secure the API with some kind of token or key.

### Future development

To improve the user experience the backend should be refactored to make use of websockets. Similar functionality could in the meantime be simulated by a clever implementation of the webapp that uses the HTTP API of this component. This should not be considered technical debt, but rather a natural effect of working iteratively. There is an appropriate saying: "Don't let perfect get in the way of good." 

The improvement from good to perfect should not be attempted until the result of such an improvement - normalized on development time - has a greater impact than any other augmentation to the product.

---

## 4   Provided Interfaces
This section specifies the interfaces that the component must provide in terms of their signatures and constraints.

The component provides the HTTP API "bodycount" as its only interface towards other components/users.

Base path for the API: /bodycount

### Operations:
#### /room_count

The room_count operation is responsible for fetching information about a specific room. 
The operation will only give the information about the room if:
* the room exists, and
* the room is public or the room is visible to the user by the user being either the room admin or among the users that the room is visible to

Parameters:

```
user_name - callers username
room_name - name of the room to fetch room count from
```

On success returns Json object on the form:

```
{
    room_name: String <room name>, 
    room_count: Integer <count in room at time of request>, 
    last_updated: Serialized Date <date and time the room was last updated>
}
```

On failure returns Json object on the form:

```
{
    error: <error message>
}
```

#### /new_room

The new_room operation is responsible for creating a new room. The user calling the operation will become the admin of the room. If the room name is not available the operation will not succeed.

Parameters:

```
admin - the name of the administrator that is adding a new room
room_name - the name of the room that should be created
```

On success returns Json object on the form:

```
{
    ok: true,
    id: <room_id>
}
```

On failure returns Json object on the form:

```
{
    error: <error message>
}
```

#### /update_room_count

The update_room_count operation is responsible for changing the count associated to a room. It provides a way for the user to reset the room if the count should for some reason not be accurate. In order for the operation to succeed the room must exist and the caller must be the admin of the room.

Parameters:

```
{
    room_name: String <name of room to update>,
    admin: String <name of admin of the room>,
    new_count_value: Integer <new value to set the room count to>
}
```

On success returns Json object on the form:

```
{
    ok: true,
    id: <room_id>
}
```

On failure returns Json object on the form:

```
{
    error: <error message>
}
```

---

## 5   Required Interfaces
This section lists the interfaces that the component depends upon to fulfill its specified behavior.

This component which includes Cloudant and the underlying database implementation Apache CouchDB relies heavily on the API interface that Apache CouchDB opens up for it's users as well as the interface that Cloudant opens up. To put it clearly. Cloudant provides an interface which makes it possible to directly access the CouchDB interface. 

The interfaces are unlikely to change, but the developers should take great care to only use functionality in either which is expressed to have long time support.

---

## 6   Internal Structure

The internal structure of the component is fairly easily grasped, it consists of a database, a set of functions and an API. See the below image for reference.

![Cloud-Conceptual-Architecture](https://raw.githubusercontent.com/wiki/simonljohannesson/ii1302-project-group-11/cloud-conceptual-architecture.png)

In a zoomed in perspective the structure is slightly more complicated. See the image below. There are is no longer three discrete units, more like two main sub-components. The cloud functions and the database. 

The database consists of a Cloudant service which provides database functionality via an underlying Apache CouchDB database. Cloudant provides a way to communicate with the underlying database directly, and this has proved to be the simplest and cleanest way to use it since the CouchDB documentation is significantly better than the IBM Cloudant documentation.

The cloud functions consist of the HTTP API and the actions that have been mentioned before. They are very much integrated. In the IBM solution an API operation can only exist if it is connected to an action, and that action will determine what happens. Once an API operation is called a new instance of the action is spun up and the associated script is run.

The communication between these two sub-components have been covered earlier in this document, see 'Required Interfaces' and parts of 'Implementation Constraints' for more in deep information.

![Component-Architecture](https://raw.githubusercontent.com/wiki/simonljohannesson/ii1302-project-group-11/component-architecture.png)

---

## 7   Practical project information

The code base is located in the projects [GitHub repository](https://github.com/simonljohannesson/ii1302-project-group-11). Since CI (continous integration) is not implemented it is necessary to manually publish the changes that is required. The changes are made in [IBM Cloud](https://cloud.ibm.com/), anyone trying to access the project should first assert that they have a login with the correct permissions and access. In order to get the correct access and permissions please contact Simon Johannesson or Victor Pettersson.

### Manually publishing new code in the component

1. Go to [IBM Cloud](https://cloud.ibm.com/) and log in.
2. Navigate to [Actions in Functions](https://cloud.ibm.com/functions/actions), make sure that the namespace 'vpetters@kth.se_project' is available and selected.
3. Press the 'Create new' button, select the appropriate entity to create. Likely the entity named Action is what is needed, so that is what will be used in this instruction. An Action is a snippet of code that can be run independently or run several in a chain by creating what is called a Sequence.
4. Name the Action and select the 'Runtime' as per the 'Project Approach'.
5. Press Create.
6. The Action is created and it is now possible to add the code in the textbox that appears under the tab 'Code'.
7. Any default parameters can be added under the tab 'Parameters', it is especially helpful for storing API tokens (for example for the CouchDb instance that is used for persistent data) which should not be stored on Github.
9. Navigate to [API in Functions](https://cloud.ibm.com/functions/apimanagement) and select 'bodycount' API.
10. Go to tab 'Define and Secure' and press 'Create operation'.
11. Configure the Endpoint as required and press 'Create', when the modal closes don't forget to press 'Save' at the bottom of the page.
12. The new endpoint is now set up and listening for requests.

### Manually publishing changes to existing code in the component

1. Perform step 1-2 from the instruction above.
2. Press the action that should be changed.
3. Make the necessary changes and press 'Save'.
4. The changes are saved and applied immediately.

### Manually publishing changes to existing endpoint in the component

1. Perform step 1 from the instruction 'Manually publishing new code in the component'.
2. Perform step 9 from the instruction 'Manually publishing new code in the component'.
3. Go to tap 'Define and Secure'.
4. On the operation that should be changed, press the three small dots on the right hand side. Select 'Edit operation' or 'Delete operation'.
5. Make that necessary changes and press 'Save', when the modal closes don't forget to press 'Save' at the bottom of the page.