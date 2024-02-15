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

## 2. References

[//]: # "The SRS should contain additional supporting information including:
 a) Sample input/output formats, descriptions of cost analysis studies, or results of user surveys;
b) Supporting or background information that can help the readers of the SRS;
c) A description of the problems to be solved by the software;
d) Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements. The SRS should explicitly state whether or not these information items are to be considered part of the requirements."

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

### 3.3 Usability requirements

[//]: # "Define usability (quality in use) requirements. Usability requirements and objectives for the software system include measurable effectiveness, efficiency, and satisfaction criteria in specific contexts of use.
Each team must define at least 5 usability requirements."

1. The server’s response time must not surpass 300 milliseconds.

2. The bandwidth speed must be of at least 3 Mbps.

3. CPU usage must be monitored to ensure operation in the range of 70-80%.

4. A user account must be temporarily blocked after 3 failed login attempts.

### 3.4 Performance requirements

[//]: # "A requirement that defines the extent or how well, and under what conditions, a function or task is to be performed. These are quantitative requirements of system performance and are verifiable individually. Note that there may be more than one performance requirement associated with a single function, functional requirement, or task. Specify both the static and the dynamic numerical requirements placed on the software or on human interaction with the software as a whole. Static numerical requirements may include the following:
a) The number of terminals to be supported;
b) The number of simultaneous users to be supported;
c) Amount and type of information to be handled
Dynamic numerical requirements may include, for example, the numbers of transactions and tasks and the amount of data to be processed within certain time periods for both normal and peak workload conditions.
Each team must define at least 5 performance requirements."

### 3.5 Logical database requirements
[//]: # "Specify the logical requirements for any information that is to be placed into a database, including:
a) Types of information used by various functions;
b) Frequency of use;
c) Accessing capabilities;
d) Data entities and their relationships;
e) Integrity constraints;
f) Data retention requirements.
Each team must define at least 5 logical database requirements."

1. Every request to OpenAI's API must be logged. That includes the timestamp and user id.

### 3.6 Design constraints

[//]: # "A requirement that limits the options open to a designer of a solution by imposing immovable boundaries and limits (e.g., the system shall incorporate a legacy or provided system element, or certain data shall be maintained in an on-line repository). Specify constraints on the system design imposed by external standards, regulatory requirements, or project limitations."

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
