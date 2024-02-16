## Table of Contents
- [1. Introduction](#1-introduction)
  * [1.1 Purpose](#11-purpose)
  * [1.2 Scope](#12-scope)
  * [1.3 Product overview](#13-product-overview)
      * [1.3.1 Product perspective](#131-product-perspective)
      * [1.3.2 Product functions](#132-product-functions)
      * [1.3.3 User characteristics](#133-user-characteristics)
      * [1.3.4 Limitations](#134-limitations)
  * [1.4 Definitions](#14-definitions)
- [2. References](#2-references)
- [3. Specific requirements](#3-specific-requirements)
  * [3.1 External interfaces](#31-external-interfaces)
  * [3.2 Functions](#32-functions)
  * [3.3 Usability requirements](#33-usability-requirements)
  * [3.4 Performance requirements](#34-performance-requirements)
  * [3.5 Logical database requirements](#35-logical-database-requirements)
  * [3.6 Design constraints](#36-design-constraints)
- [4. Video](#4-video)
- [5. Project management](#5-project-management)

---

## 1. Introduction

### 1.1 Purpose

[//]: # "Delineate the purpose of the software to be specified. Define the reason(s) for which the software is being developed or modified."

We noticed it's common to not know what to cook out of what one has in the kitchen.
The indecision can result in food going to waste, ordering probably less healthy food, or just being creatively frustrated.

With the help of generative artificial intelligence, the FridgeToFeast web application will generate personalized recipes from a list of ingredients.

It will help busy individuals who need to plan their meals, cooking enthusiasts with an exploratory desire, or people who want to change their diets.

### 1.2 Scope

[//]: # "Describe the scope of the software under consideration by:
a) Identifying the software product(s) to be produced by name (e.g., Host DBMS, Report Generator, etc.);
b) Explaining what the software product(s) will do;
c) Describing the application of the software being specified, including relevant benefits, objectives, and goals;
d) Being consistent with similar statements in higher-level specifications (e.g., the system requirements specification), if they exist."

We are going to develop a web application that prompts the user for a list of ingredients (the ones in their kitchen).
It will then provide the user with a recipe that uses the ingredients listed before.
This proposed recipe will be stored in a database, so that we can perform data analytics later on.
That history will also be used to show the user a bimonthly report of his recipes.

### 1.3 Product overview

[//]: # "The Product Overview subsection presents the software system context and design, and discusses the project's background. A general product overview should not be provided, only subsubsections should be developed."

#### 1.3.1 Product perspective

[//]: # "Define the system's relationship to other related products. If the product is an element of a larger system, then relate the requirements of that larger system to the functionality of the product covered by the SRS."

[//]: # "If the product is an element of a larger system, then identify the interfaces between the product covered by the SRS and the larger system of which the product is an element. A block diagram showing the major elements of the larger system, interconnections, and external interfaces can be helpful. Describe how the software operates within the following constraints:
a) System interfaces;
b) User interfaces;
c) Hardware interfaces;
d) Software interfaces;
e) Communications interfaces;
f) Memory;
g) Operations;
h) Site adaptation requirements."


#### 1.3.2 Product functions

[//]: # "Provide a summary of the major functions that the software will perform. For example, an SRS for an
accounting program may use this part to address customer account maintenance, customer statement, and
invoice preparation without mentioning the vast amount of detail that each of those functions requires.
Sometimes the function summary that is necessary for this part can be taken directly from the section of the
higher-level specification (if one exists) that allocates particular functions to the software product.
Note that for the sake of clarity
a)
The product functions should be organized in a way that makes the list of functions understandable to the
acquirer or to anyone else reading the document for the first time.
b)
Textual or graphical methods can be used to show the different functions and their relationships. Such a
diagram is not intended to show a design of a product, but simply shows the logical relationships among
variables."

#### 1.3.3 User characteristics

[//]: # "Describe those general characteristics of the intended groups of users of the product including characteristics that may influence usability, such as educational level, experience, disabilities, and technical expertise."

Our target users are:

1. People with few things to cook with

1. Couples or families who have little time to cook

1. Cooking enthusiasts with a wide-range of experience

1. Technology enthusiasts, who might be more comfortable with a desktop computer

We don't expect the users to have technical expertise.
A responsive web application allows for an intuitive user experience. It also has the advantage of readily accommodating those who prefer a desktop version.

#### 1.3.4 Limitations

[//]: # "Provide a general description of any other items that will limit the supplier's options, including:
a) Regulatory policies;
b) Hardware limitations (e.g., signal timing requirements);
c) Interfaces to other applications;
d) Parallel operation;
e) Audit functions;
f) Control functions;
g) Signal handshake protocols (e.g., XON-XOFF, ACK-NACK);
h) Quality requirements (e.g., reliability);
i) Criticality of the application;
j) Safety and security considerations;
k) Physical/mental considerations."

### 1.4 Definitions

[//]: # "Spell out or define all acronyms and abbreviations used in the documents.
List, in alphabetical order, the definitions of the technical concepts used in the SRS document."

| Term | Definition                                                                            |
|------|---------------------------------------------------------------------------------------|
| API  | Application Programming Interface. Used to interact with an external system via code. |
| AI  | Artificial Intelligence. A branch of computer science focused on creating systems capable of performing tasks that normally require human intelligence, such as understanding natural language and recognizing patterns. |
| Kitchen | A section of the application for managing the user's current ingredients. |

## 2. References

[//]: # "The SRS should contain additional supporting information including:
 a) Sample input/output formats, descriptions of cost analysis studies, or results of user surveys;
b) Supporting or background information that can help the readers of the SRS;
c) A description of the problems to be solved by the software;
d) Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements. The SRS should explicitly state whether or not these information items are to be considered part of the requirements."

[1] OpenAI, “How can I access GPT-4?” Accessed: Feb. 15, 2024. [Online]. Available: https://help.openai.com/en/articles/7102672-how-can-i-access-gpt-4

## 3. Specific requirements

### 3.1 External interfaces

[//]: # "Define all inputs into and outputs from the software system. Each interface defined should include the following content:
a) Name of item;
b) Description of purpose;
c) Source of input or destination of output;
d) Valid range, accuracy, and/or tolerance;
e) Units of measure;
f) Timing;
g) Relationships to other inputs/outputs;
h) Screen formats/organization;
i) Window formats/organization;
j) Data formats;
k) Command formats;
l) Endmessages."

The program connects to OpenAI's API for the ChatGPT Large Language Model.
This “chatbot” generated the recipe from the list of ingredients.
Its output, returned as a JSON, is shown to the user.

### 3.2 Functions

[//]: # "Functional requirements describe the system or system element functions or tasks to be performed. Define the fundamental actions that must take place in the software in accepting and processing the inputs and in processing and generating the outputs.
Each team must define at least 20 functional requirements."

| Code | Requirement |
|-----------|--------------------------------------------|
| FR001| If the user wants to add ingredients to the request, the web app shall allow writing the ingredients if the list of items in their Kitchen is nonempty.|
| FR002 | After adding all ingredients, the web app should allow the user to write the request in a text box element.|
| FR003 | If the user wants to manage an ingredient, the web app shall provide the ability to edit their Kitchen.|
| FR004             | When the Kitchen is updated, the system should save the timestamp in the database.                                                                           |
| FR005             | As soon as the request is sent, the web app shall display the recipe from OpenAI if the ingredients are edible.                                              |
| FR006             | When the user wants a new recipe, the web app could allow choosing the kind of food to eat or cook.                                                          |
| FR007             | If a new user wants to use the platform, the web app shall require signing up with email and password.                                                       |
| FR008             | Upon entering, the authentication system should allow login associated with their email.                                                                     |
| FR009             | If the user wants to see statistics, the web app shall provide custom reports if there is data in the statistics section.                                     |
| FR010            | If the user wants to connect on different devices, the web app could be accessed on any modern cell phone or computer.                                        |
| FR011            | When entering on a Monday, the web app should remind the user to update their Kitchen information.                                                           |
| FR013            | If the user wants to see their recipes history, the web app should provide access if there is data in their profile.                                         |
| FR014            | When a recipe is generated, the web app shall display the recipe image from OpenAI.                                                                          |
| FR015            | When the user wants a new recipe, the web app could allow indicating the number of people to cook for.                                                       |
| FR016            | When the user wants to generate a new report, the web app should provide custom reports if the last report was generated at least 15 days before.            |
| FR017            | Upon entering, the authentication system should authorize access for allowed users only.                                                                     |
| FR018            | Before sending the request to OpenAI's API, the system shall count all daily requests sent by the user.                                                      |
| FR019            | When a recipe is generated, the web app shall allow the user to mark the recipe as favourite.                                                                |
| FR020            | If the user wants to unmark a favourite recipe, the web app shall allow this if the favourites list is not empty.                                            |
| FR021            | Upon entering, the web app shall allow the user to see the favourites list in the favourites section.                                                        |
| FR022            | While the application is loading, the web app should display an animation of a food item.                                                                    |


### 3.3 Usability requirements

[//]: # "Define usability (quality in use) requirements. Usability requirements and objectives for the software system include measurable effectiveness, efficiency, and satisfaction criteria in specific contexts of use.
Each team must define at least 5 usability requirements."

| Code | Requirement                                                                            |Definition|
|------|---------------------------------------------------------------------------------------|---------------------|
| UR004 | Account Security Through Login Attempt Limitation | To enhance user account security and prevent unauthorized access, the system must implement a mechanism that temporarily blocks a user account after 3 consecutive failed login attempts.|
| UR005 | Theme Customization for User Preference | The platform should offer users the ability to switch between a pre-defined dark theme and light theme according to their preference. This feature aims to accommodate diverse user needs and lighting conditions, improving accessibility and comfort.|

### 3.4 Performance requirements

[//]: # "A requirement that defines the extent or how well, and under what conditions, a function or task is to be performed. These are quantitative requirements of system performance and are verifiable individually. Note that there may be more than one performance requirement associated with a single function, functional requirement, or task. Specify both the static and the dynamic numerical requirements placed on the software or on human interaction with the software as a whole. Static numerical requirements may include the following:
a) The number of terminals to be supported;
b) The number of simultaneous users to be supported;
c) Amount and type of information to be handled
Dynamic numerical requirements may include, for example, the numbers of transactions and tasks and the amount of data to be processed within certain time periods for both normal and peak workload conditions.
Each team must define at least 5 performance requirements."

| Code | Requirement                                                                            |Definition|
|------|---------------------------------------------------------------------------------------|---------------------|
| PR001  | Server Response Time | The project shall ensure that the server response time does not exceed 300 milliseconds under normal operating conditions. This requirement aims to provide users with quick feedback and a smooth interaction experience with the platform.|
| PR002  | Data Transfer Rate | The system must support a minimum data transfer rate of 3 Mbps to ensure efficient data exchange and a satisfactory user experience. This rate is crucial for supporting timely data delivery for user actions and content loading.|
| PR003 | System Resource Utilization | The system's CPU usage should not exceed 70-80% for processing a user request, ensuring that sufficient resources are available for handling concurrent requests and maintaining overall system performance.|
| PR004 | Maintainability Index | The project shall aim for a maintainability index above 70, considering factors such as code complexity and inter-component dependencies. This index reflects the ease with which the software can be understood, repaired, and enhanced.|
| PR005 | Data Synchronization | Upon updating their Kitchen inventory or settings, users must see these changes reflected immediately in the recipe generation section, enabling them to select updated options in real-time. Additionally, the system must ensure that these updates are synchronized across all of the user's devices seamlessly.|


### 3.5 Logical database requirements
[//]: # "Specify the logical requirements for any information that is to be placed into a database, including:
a) Types of information used by various functions;
b) Frequency of use;
c) Accessing capabilities;
d) Data entities and their relationships;
e) Integrity constraints;
f) Data retention requirements.
Each team must define at least 5 logical database requirements."

1. Every request to OpenAI's API must be logged. That includes the timestamp and
   user id. The number of queries in the past 24 hours will be queried each time
   the user sends a request for a new recipe.

### 3.6 Design constraints

[//]: # "A requirement that limits the options open to a designer of a solution by imposing immovable boundaries and limits (e.g., the system shall incorporate a legacy or provided system element, or certain data shall be maintained in an on-line repository). Specify constraints on the system design imposed by external standards, regulatory requirements, or project limitations."

| Code | Requirement                                                                            |Definition|
|------|---------------------------------------------------------------------------------------|---------------------|
| DC001  | Maximum Message Requests for ChatGPT Plus Plan | The system must include functionality to limit users subscribed to the ChatGPT Plus plan to no more than 40 message requests within a rolling 3-hour window. This entails the implementation of a tracking mechanism that accurately counts the number of requests made by each Plus plan user. Upon reaching the limit of 40 requests, the system should automatically restrict the user from making additional requests until the start of the next 3-hour period in which they are again eligible to make up to 40 requests.|
| DC002  | Web Accessibility Standards | The system's design and user interface must adhere to Web Content Accessibility Guidelines (WCAG) 2.0 AA or higher to ensure accessibility for users with disabilities.|
| DC003 | Mobile Responsiveness | The system's design must be responsive, adapting seamlessly to different screen sizes and orientations, including mobile devices, tablets, and desktops.|
| DC004 | Data Security and Privacy Compliance | The system design must adhere to data security and privacy regulations, such as GDPR or any local data protection laws, to ensure the protection of user information and data.|


## 4. Video

[//]: # "Add the link to the video, ensuring access: YouTube, Vimeo.
All members must appear in the video.
 Video length: minimum 5 minutes - maximum 10 minutes.
Content of the video:
    •  Name of project or team.
    • Problem / opportunity / need.
    • Team members.
    • Top 12 functional requirements (prioritization activity must be done first)."

## 5. Project management

[//]: # "Create the project in GitHub and record top 20 requirements.
Record weekly meetings (each student should answer: What did you do last week? What are you going to do this week? Are there any obstacles in the way?).
Report retrospective (the team must answer: What should we continue to do (best practices)? What should we start doing (process improvements)? What should we stop doing (process problems and bottlenecks)?).
Develop class assignments and add them to the wiki."
