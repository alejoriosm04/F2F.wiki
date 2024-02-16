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

With the FridgeToFeast web application we seek to provide personalized recipes.
We want to help, just to list a few,
busy individuals who need to plan their meals,
cooking enthusiasta with an exploratory desire,
or people who want to change their diets.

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

#### 1.3.3 User characteristics

[//]: # "Describe those general characteristics of the intended groups of users of the product including characteristics that may influence usability, such as educational level, experience, disabilities, and technical expertise."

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

The program connects to OpenAI's API for the ChatGPT Large Lenguage Model.
This “chatbot” generated the recipe from the list of ingredients.
Its output, returned as a JSON, is shown to the user.

### 3.2 Functions

[//]: # "Functional requirements describe the system or system element functions or tasks to be performed. Define the fundamental actions that must take place in the software in accepting and processing the inputs and in processing and generating the outputs.
Each team must define at least 20 functional requirements."

> **Note:** Some of these are not **functional**. We have to sort that out later.

1. If the user wants to add an ingredients to the request then the web app shall provide the user with the ability to write the ingredients if the list of items in their Kitchen is nonempty
1. After the user has added all ingredients the web app should provide the user the ability to write the request  in the text box element
1. If the user wants to manage an ingredient then the web app shall provide the user with the ability to edit their Kitchen
1. When The Kitchen is updated the system should save the timestamp  in the database
1. As soon as the request is sent the web app shall be able to display from OpenAI answer the recipe if the ingredients were actually edible
1. When the user wants a new recipe the web app could provide the user the ability to choose the kind of food want to eat or cook
1. If a new user wants to use the platform the web app shall ask for signing up to the user in the database  and should ask for email and password
1. Upon entering the web application The authentication system should allow the user to login into their account  which needs to be associated with their email
1. If the user wants to see statistics of their behaviour the web app shall provide the user with the ability to get custom reports if the user has data in the statistics section
1. If the user wants to connect on different electronic devices with internet the web app could be able to use a cell phone or computer to access their account   on any brand of modern cell phone or computer
1. When a  user enters the web application on a Monday the web app should remind the user  to update their Kitchen information
1. If a person wants to see the platform either dark theme or light theme The platform Could change to a pre-made front end for dark and light theme
1. If the user wants to see their recipes history the web app should provide the user with the ability to get the recipes if the user has data in their profile
1. When a recipe is generate the web app shall be able to display from OpenAI answer the recipe image
1. When the user wants a new recipe the web app could provide the user the ability to indicate the number of people they want to cook for
1. When the user wants to generate a new report the web app should provide custom reports if the last report was generated at least 15 days before
1. When entering the web application the authentication system should authorize the access of an allowed user    and not letting in those who are not part of it
1. Before sending the request to OpenAI's API the system shall count all daily requests sent by the user
1. When a recipe is generate the web app shall provide the user the ability to mark as favourite the recipe
1. If the user wants to unmark a favourite recipe the web app shall provide the user the ability to unmark as favourite the recipe if the favourites list is not empty
1. When entering the web application the web app shall provide the user the ability to see the favourites list  in the favourites section
1. While the application is loading the web app should display an animation of a food item

### 3.3 Usability requirements

[//]: # "Define usability (quality in use) requirements. Usability requirements and objectives for the software system include measurable effectiveness, efficiency, and satisfaction criteria in specific contexts of use.
Each team must define at least 5 usability requirements."

1. (UR1) The server’s response time must not surpass 300 milliseconds.

1. (UR2) The bandwidth speed must be of at least 3 Mbps.

1. (UR3) CPU usage must be monitored to ensure operation in the range of 70-80%.

1. (UR4) A user account must be temporarily blocked after 3 failed login attempts.

1. (UR5) If a person wants to see the platform either dark theme or light theme The platform Could change to a pre-made front end for dark and light theme

| Code | Requirement                                                                            |Definition|
|------|---------------------------------------------------------------------------------------|---------------------|
| UR1001  | Server Response Time for Enhanced Usability | To ensure a seamless and efficient user experience, the server's response time must not exceed 300 milliseconds. This requirement is crucial for maintaining user engagement and satisfaction by providing immediate feedback to user interactions.|
| UR002  | Minimum Bandwidth Requirement | The platform must support a minimum bandwidth speed of 3 Mbps. This requirement is essential to facilitate fast data transfer rates, ensuring that users can access content and perform actions without experiencing delays.|
| UR003 | Optimal CPU Usage for User Requests | CPU usage must be carefully managed to ensure that the system operates within the range of 70-80%. This operational range is selected to optimize system performance while leaving enough resources available to handle additional demands.|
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

OpenAI limits the requests of its ChatGPT Plus plan to “40 messages every 3 hours.”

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
