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

The purpose of the FridgeToFeast project is to address the common issue of not knowing what to cook with the ingredients available in one's kitchen. This issue often results in food wastage, unhealthy meal choices, or creative frustration. FridgeToFeast was conceived to offer a solution to this problem by providing personalized recipe recommendations based on the user's available ingredients. The project aims to mitigate these issues by fostering healthier eating habits, reducing food waste, and encouraging culinary creativity. FridgeToFeast is designed to assist busy individuals in meal planning, cater to culinary enthusiasts seeking diverse recipes, and support individuals aiming to enhance their dietary habits.

### 1.2 Scope

[//]: # "Describe the scope of the software under consideration by:
a) Identifying the software product(s) to be produced by name (e.g., Host DBMS, Report Generator, etc.);
b) Explaining what the software product(s) will do;
c) Describing the application of the software being specified, including relevant benefits, objectives, and goals;
d) Being consistent with similar statements in higher-level specifications (e.g., the system requirements specification), if they exist."

We will develop a web application named FridgeToFeast, which will serve as a personalized recipe recommendation platform. Users will be able to request customized recipes based on their list of ingredients. The software will allow users to edit their ingredient list as needed. Additionally, the application will include a feature to store and manage favorite recipes created by users.

The primary functions of the software include:

a) Recipe Generation: The software will function as a recipe recommendation system, using generative artificial intelligence to create personalized recipes based on the ingredients provided by the user.

b) Ingredient Management: Users will be able to edit and manage their list of ingredients to tailor recipe suggestions to their preferences and dietary restrictions.

c) Favorite Recipes: The application will enable users to save and manage their favorite recipes for future reference.

d) Report Generator: The software will include a report generator feature. This feature will generate bi-monthly reports detailing the user's activity within the application. Insights provided in these reports will be derived from the analysis of the user's most recent generated recipes.

The application aims to serve as a convenient tool for meal planning, reduce food waste, promote healthier eating habits, and provide users with valuable insights into their culinary preferences and behaviors.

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

**a) System interfaces:** The application relies on modern web browsers to render its interface accurately. It communicates with external APIs, such as OpenAI or Google, to generate recipe recommendations based on user input. These APIs serve as crucial interfaces for retrieving data and processing user requests.

**b) User interfaces:** FridgeToFeast features a responsive design optimized for various devices, including smartphones and desktop computers. User interactions are facilitated through intuitive interfaces, allowing users to easily input ingredients, view recipe recommendations, and manage their favorites.

**c) Hardware interfaces:** The application does not have direct dependencies on hardware interfaces. Instead, it utilizes the capabilities of the devices accessing the web application to display content and facilitate user interactions.

**d) Software interfaces:** FridgeToFeast is developed using the Django web framework, leveraging its built-in features for database management and view rendering. Additionally, the application interfaces with external APIs, utilizing their endpoints and protocols for recipe generation.

**e) Communications interfaces:** The application communicates with external APIs via HTTP requests to send user input data and receive recipe recommendations. These communication channels are essential for retrieving relevant information and providing personalized responses to users.

**f) Memory:** FridgeToFeast operates within the memory constraints typical of web applications. While the application may load data dynamically, it does not require extensive memory resources due to its lightweight nature and minimal use of rich media content.

**g) Operations:** The application's operations are facilitated by the Django web framework, which handles the routing of HTTP requests, data processing, and response generation. Standard web protocols ensure seamless communication between the client and server, facilitating smooth operation of the application.

**h) Site adaptation requirements:** FridgeToFeast is designed to be easily deployable on various hosting environments, requiring minimal site adaptation. It adheres to standard web development practices, making it compatible with common hosting configurations and server environments.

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

The web app will:

1. Keep track of the user's current ingredients.

1. Show a recipe based on those ingredients.

1. Show the history of recipes generated.

1. Report the results of analyzing the most recent recipes.

1. Keep track of the favorites state of each recipe.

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

It's common for APIs to have an hourly rate limit on requests.
For example, Google's "Gemini" has a rate limit of 60 queries per minute.
If too many users try to use the service at about the same time, it's possible that the request will rejected or it will time out

In addition to the rate limit constraints commonly encountered with APIs, there are several other limitations that need to be considered during the development of FridgeToFeast:

**a) Regulatory policies:** Compliance with regulatory policies regarding data privacy, user information handling, and other legal requirements may restrict certain features or functionalities of the application, necessitating careful consideration and adherence to relevant regulations.

**b) Hardware limitations:** The application's performance may be influenced by hardware limitations, such as signal timing requirements or processing capabilities, which could impact its responsiveness and overall functionality.

**c) Interfaces to other applications:** Integration with external applications or services may be subject to their specific interfaces and limitations, potentially affecting the seamless interaction between FridgeToFeast and these external platforms.

**d) Parallel operation:** FridgeToFeast may face challenges related to parallel operation, particularly when handling a significant number of user requests concurrently. This could impact the application's scalability and ability to effectively manage concurrent user interactions.

**e) Audit functions:** Implementing comprehensive audit functions may be constrained by factors such as the availability of data and the system's ability to track and analyze user interactions effectively, potentially limiting the depth and scope of audit capabilities.

**f) Control functions:** Certain control functions within the application may be subject to limitations, affecting the extent to which the system can manage and optimize its operations efficiently.

**g) Signal handshake protocols:** The application's communication protocols, such as XON-XOFF or ACK-NACK, may impose constraints on data transmission and reception;factors such as network congestion, synchronization issues, or errors in data reception could impact the reliability and efficiency of communication between components.

**h) Quality requirements:** Meeting quality requirements, such as reliability, scalability, and performance, may impose limitations on the design and implementation of FridgeToFeast, requiring careful consideration to ensure the application meets user expectations and standards.

**i) Criticality of the application:** Depending on the criticality of the application, there may be additional constraints or requirements imposed to ensure its reliability, security, and availability, particularly in mission-critical or high-risk environments.

**j) Safety and security considerations:** Compliance with safety and security standards and protocols is essential to protect user data and ensure the integrity and confidentiality of information transmitted and stored within the application.

**k) Physical/mental considerations:** Consideration of physical and mental accessibility requirements is necessary to ensure the application is inclusive and accessible to users with disabilities or special needs, potentially imposing constraints on design and usability.


### 1.4 Definitions

[//]: # "Spell out or define all acronyms and abbreviations used in the documents.
List, in alphabetical order, the definitions of the technical concepts used in the SRS document."

| Term    | Definition                                                                                                                                                                                                               |
|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| API     | Application Programming Interface. Used to interact with an external system via code.                                                                                                                                    |
| AI      | Artificial Intelligence. A branch of computer science focused on creating systems capable of performing tasks that normally require human intelligence, such as understanding natural language and recognizing patterns. |
| Kitchen | A section of the application for managing the user's current ingredients.                                                                                                                                                |
| LLM     | Large Language Model. A program that generates text based on a large corpus of data on which it was trained.                                                                                                             |
| Prompt  | The text sent to the LLM. Analogous to a question or request.                                                                                                                                                            |
| Recipe  | A recipe is a structured set of instructions generated by the application's artificial intelligence, based on input from users regarding available ingredients. It includes a detailed list of ingredients (with specific quantities and units of measure when applicable), step-by-step cooking or preparation directions, and additional information such as cooking time, serving size, and nutritional facts.|
| User  |  A user is defined as an individual who interacts with the application's interface to input ingredients, receive customized recipe suggestions, manage personal profiles, and utilize additional features provided by the application.|
| Ingredient  |  An ingredient is defined as any food item or product that a user has available and can be used as part of a recipe.|

## 2. References

[//]: # "The SRS should contain additional supporting information including:
 a) Sample input/output formats, descriptions of cost analysis studies, or results of user surveys;
b) Supporting or background information that can help the readers of the SRS;
c) A description of the problems to be solved by the software;
d) Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements. The SRS should explicitly state whether or not these information items are to be considered part of the requirements."

[1] Google AI for Developers, “Gemini API Pricing.” Accessed: Feb. 16, 2024. [Online]. Available: https://ai.google.dev/pricing

[2] OpenAI, “How can I access GPT-4?” Accessed: Feb. 15, 2024. [Online]. Available: https://help.openai.com/en/articles/7102672-how-can-i-access-gpt-4

---

Also, there are some key points regarding food waste in America, presenting a concerning picture of how and why food is wasted. Here's a condensed overview:

- Annually, the U.S. discards about 60 million tons (120 billion pounds) of food, nearly 40% of its food supply, equaling 325 pounds per person.
- A significant reason for this waste is confusion over expiration labels, leading over 80% of Americans to discard still-good food.
- Excessive purchasing habits and not fully using food contribute to the problem.
- Food waste also poses a considerable environmental issue, accounting for 11% of global greenhouse gas emissions.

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

| Interface                  | Ingredient Input Interface    | Recipe Generation API         | User Data Storage             | FridgeToFeast Web Interface   |
|----------------------------|-------------------------------|-------------------------------|-------------------------------|-------------------------------|
| **Name of item**           | Ingredient Input Interface    | Recipe Generation API         | User Data Storage             | FridgeToFeast Web Interface   |
| **Description of purpose** | Allows users to input ingredients they have available. | Generates recipes based on input ingredients. | Stores user profiles, ingredient inputs, and saved recipes. | Main user interface for inputting ingredients, viewing recipes, and managing user profiles. |
| **Source of input or destination of output** | User via web application. | Input from FridgeToFeast; output to FridgeToFeast web application. | Input from web application; output to web application for user profile and recipe retrieval. | User interaction; output displayed on user's device. |
| **Valid range, accuracy, and/or tolerance** | Any valid food ingredient; input validation for spelling and relevance. | Dependent on API capabilities and ingredient database. | Structured data format; validation for data integrity. | Responsive design for various devices; user-friendly and accessible. |
| **Units of measure** | Not applicable (textual input). | JSON format. | Database-specific formats (e.g., SQL, NoSQL). | Pixels for layout; seconds for response times. |
| **Timing** | Real-time as users input their ingredients. | API call made after ingredient submission; response time dependent on API. | Continuous availability for read/write operations. | Real-time user interaction. |
| **Relationships to other inputs/outputs** | Directly relates to recipe outputs. | Inputs are user-provided ingredients; output is recipes. | Interacts with all other interfaces for data storage and retrieval. | Central hub for all inputs and outputs. |
| **Screen formats/organization** | Text input field with autocomplete for ingredient names. | Not applicable. | Not applicable. | Clean, intuitive layout with navigation menu, input fields, and recipe display areas. |
| **Window formats/organization** | Embedded within the main application interface. | Not applicable. | Not applicable. | Modular design for different functions (e.g., ingredient input, recipe display). |
| **Data formats** | Textual, possibly JSON for API submission. | JSON for both request and response. | SQL, NoSQL, or other database formats. | HTML, CSS, JavaScript for dynamic content. |
| **Command formats** | Not applicable. | HTTP request with JSON payload. | Database query languages (e.g., SQL queries). | User actions through clicks, taps, and typing. |
| **Endmessages** | Confirmation message upon submission. | JSON response containing recipes. | Success or error messages for database operations. | User feedback messages for actions (e.g., recipe saved, ingredient added). |


### 3.2 Functions

[//]: # "Functional requirements describe the system or system element functions or tasks to be performed. Define the fundamental actions that must take place in the software in accepting and processing the inputs and in processing and generating the outputs.
Each team must define at least 20 functional requirements."

| Code  | Requirement                                                                                                                                             |
|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| FR01 | If the user wants to add ingredients to the request, the web app shall allow writing the ingredients if the list of items in their Kitchen is nonempty. |
| FR02 | After adding all ingredients, the web app should allow the user to write the request in a text box element.                                             |
| FR03 | If the user wants to manage an ingredient, the web app shall provide the ability to edit their Kitchen.                                                 |
| FR04 | When the Kitchen is updated, the system should save the timestamp in the database.                                                                      |
| FR05 | As soon as the request is sent the web app shall be able to display from the LLM API answer the recipe if the ingredients were actually edible          |
| FR06 | When the user wants a new recipe, the web app could allow choosing the kind of food to eat or cook.                                                     |
| FR07 | If a new user wants to use the platform, the web app shall require signing up with email and password.                                                  |
| FR08 | Upon entering, the authentication system should allow login associated with their email.                                                                |
| FR09 | If the user wants to see statistics, the web app shall provide custom reports if there is data in the statistics section.                               |
| FR10 | If the user wants to connect on different devices, the web app could be accessed on any modern cell phone or computer.                                  |
| FR11 | When entering on a Monday, the web app should remind the user to update their Kitchen information.                                                      |
| FR13 | If the user wants to see their recipes history, the web app should provide access if there is data in their profile.                                    |
| FR14 | When a recipe is generated the web app shall be able to display from the LLM API answer the recipe image                                                |
| FR15 | When the user wants a new recipe, the web app could allow indicating the number of people to cook for.                                                  |
| FR16 | When the user wants to generate a new report, the web app should provide custom reports if the last report was generated at least 15 days before.       |
| FR17 | Upon entering, the authentication system should authorize access for allowed users only.                                                                |
| FR18 | Before sending the request to an LLM API the system shall count all daily requests sent by the user                                                     |
| FR19 | When a recipe is generated, the web app shall allow the user to mark the recipe as favourite.                                                           |
| FR20 | If the user wants to unmark a favourite recipe, the web app shall allow this if the favourites list is not empty.                                       |
| FR21 | Upon entering, the web app shall allow the user to see the favourites list in the favourites section.                                                   |
| FR22 | While the application is loading, the web app should display an animation of a food item.                                                               |


### 3.3 Usability requirements

[//]: # "Define usability (quality in use) requirements. Usability requirements and objectives for the software system include measurable effectiveness, efficiency, and satisfaction criteria in specific contexts of use.
Each team must define at least 5 usability requirements."

| Code  | Requirement                                       | Definition                                                                                                                                                                                                                                              |
|-------|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| UR001 | Accessibility: Color                              | The web app design should use colors which contrast enough  to make it easily readable by users with colorblindness.                                                                                                                                    |
| UR002 | Simple Layout                                     | The various sections of the web app should be visible, rather than hidden behind several menus.                                                                                                                                                         |
| UR003 | Descriptive Error Messages                        | When the web app fails it should display an error message as descriptive as the system can diagnose. No technical information, just a general reason for failure.                                                                                       |
| UR004 | Account Security Through Login Attempt Limitation | To enhance user account security and prevent unauthorized access, the system must implement a mechanism that temporarily blocks a user account after 3 consecutive failed login attempts.                                                               |
| UR005 | Theme Customization for User Preference           | The platform should offer users the ability to switch between a pre-defined dark theme and light theme according to their preference. This feature aims to accommodate diverse user needs and lighting conditions, improving accessibility and comfort. |

### 3.4 Performance requirements

[//]: # "A requirement that defines the extent or how well, and under what conditions, a function or task is to be performed. These are quantitative requirements of system performance and are verifiable individually. Note that there may be more than one performance requirement associated with a single function, functional requirement, or task. Specify both the static and the dynamic numerical requirements placed on the software or on human interaction with the software as a whole. Static numerical requirements may include the following:
a) The number of terminals to be supported;
b) The number of simultaneous users to be supported;
c) Amount and type of information to be handled
Dynamic numerical requirements may include, for example, the numbers of transactions and tasks and the amount of data to be processed within certain time periods for both normal and peak workload conditions.
Each team must define at least 5 performance requirements."

| Code  | Requirement                 | Definition                                                                                                                                                                                                                                                                                                          |
|-------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PR001 | Server Response Time        | The project shall ensure that the server response time does not exceed 300 milliseconds under normal operating conditions. This requirement aims to provide users with quick feedback and a smooth interaction experience with the platform.                                                                        |
| PR002 | Data Transfer Rate          | The system must support a minimum data transfer rate of 3 Mbps to ensure efficient data exchange and a satisfactory user experience. This rate is crucial for supporting timely data delivery for user actions and content loading.                                                                                 |
| PR003 | System Resource Utilization | The system's CPU usage should not exceed 70-80% for processing a user request, ensuring that sufficient resources are available for handling concurrent requests and maintaining overall system performance.                                                                                                        |
| PR004 | Maintainability Index       | The project shall aim for a maintainability index above 70, considering factors such as code complexity and inter-component dependencies. This index reflects the ease with which the software can be understood, repaired, and enhanced.                                                                           |
| PR005 | Data Synchronization        | Upon updating their Kitchen inventory or settings, users must see these changes reflected immediately in the recipe generation section, enabling them to select updated options in real-time. Additionally, the system must ensure that these updates are synchronized across all of the user's devices seamlessly. |


### 3.5 Logical database requirements
[//]: # "Specify the logical requirements for any information that is to be placed into a database, including:
a) Types of information used by various functions;
b) Frequency of use;
c) Accessing capabilities;
d) Data entities and their relationships;
e) Integrity constraints;
f) Data retention requirements.
Each team must define at least 5 logical database requirements."

| ID   | Complete Requirement | Types of Information Used | Frequency of Use | Access Capabilities | Data Entities and Relationships | Integrity Constraints |
|------|----------------------|---------------------------|------------------|---------------------|---------------------------------|-----------------------|
| LDR01 | If a user wants to access their account, then the web app shall provide the user with the ability to authenticate using their email address and password. | Name, Email, Password (String data types) | High for reads during login; medium for writes during profile updates | Users can access and update their information; administrators have full access | User (Entity) | Email must be unique; Password stored securely |
| LDR02 | If a user wants to view or update their kitchen inventory, then the web app shall allow the user to add, update, or delete ingredients. | Ingredient Name (String), Quantity (Float, Nullable), Unit (Integer, Nullable), Date Entered (Date) | High for both reads and writes (frequent updates, queries for recipe suggestions) | Users can manage their inventory; system processes it for recipe suggestions | Ingredient (Entity) related to User | Quantity and Unit can be null if not applicable; validation for ingredient names |
| LDR03 | If the application makes a request to the LLM API for generating recipe suggestions, then it shall log each request including user ID and timestamp for later monitoring and analysis. | Log ID (Integer), User ID (Integer or String), Timestamp of Request (Timestamp) | High for writes (logging each API request); moderate to high for reads (analysis) | Automated system for logging; restricted access for analysis | Recipe Suggestion  related to User | Log ID and Timestamp must be unique and not null |
| LDR04 | If a user finds a suggested recipe they like, then the web app shall provide the ability to mark that recipe as a favorite for future reference, provided the user is authenticated. | Recipe Name (String), Favorite Status (Boolean) | High for reads (reviewing favorites); medium for writes (adding or removing favorites) | Users can mark recipes as favorites; view their favorite recipes | Recipe (Entity) many-to-many relationship with User (Favorites) | Proper handling of favorite status; association between users and recipes must maintain integrity |
| LDR05 | If a user wants to receive recipe suggestions based on available ingredients in their kitchen, then the web app shall be capable of filtering and suggesting recipes that use those ingredients. | Ingredient List (String or relation to Ingredients entity), Request Parameters (Text or various data types) | High for reads (each recipe request) | Users input ingredients; system generates suggestions based on inventory | Recipe Suggestion involves User and Ingredient entities | Accurate matching of ingredients to recipes; user input validation |

### 3.6 Design constraints

[//]: # "A requirement that limits the options open to a designer of a solution by imposing immovable boundaries and limits (e.g., the system shall incorporate a legacy or provided system element, or certain data shall be maintained in an on-line repository). Specify constraints on the system design imposed by external standards, regulatory requirements, or project limitations."

| Code  | Requirement                                    | Definition                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|-------|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DC001 | Maximum Message Requests for LLM API tools | The system must impose a strict limitation on the number of message requests that can be sent to any Large Language Model (LLM) APIs, setting a cap at a maximum of 24 requests per user per day. This constraint is designed to ensure fair usage policies, manage system load, and prevent abuse.|
| DC002 | Web Accessibility Standards                    | The system's design and user interface must adhere to Web Content Accessibility Guidelines (WCAG) 2.0 AA or higher to ensure accessibility for users with disabilities.                                                                                                                                                                                                                                                                                                                                                         |
| DC003 | Mobile Responsiveness                          | The system's design must be responsive, adapting seamlessly to different screen sizes and orientations, including mobile devices, tablets, and desktops.                                                                                                                                                                                                                                                                                                                                                                        |
| DC004 | Data Security and Privacy Compliance           | The system design must adhere to data security and privacy regulations, such as GDPR or any local data protection laws, to ensure the protection of user information and data.                                                                                                                                                                                                                                                                                                                                                  |
| DC005 | Technology Stack Specification          | The development of the system must exclusively utilize Django as the main web framework and Python as the primary programming language. This constraint mandates that all server-side logic, data handling, and web interface development adhere to the capabilities and standards provided by Django and Python. While this requirement specifies the core technologies for the project, it leaves flexibility regarding the choice of design frameworks and database platforms.                                                                                                                                                                                                                                                                                                                                                  |
| DC006 | Database Structure Standardization | The system's database structure must adhere to a standardized schema that supports scalability, efficiency, and data integrity. This constraint encompasses the use of specific data types, indexing strategies, naming conventions, and relationships among tables.                                                                                                                                                                                                                                                                                                                                                  |
| DC007 | Cloud-Based Hosting and Database Constraint | The system must exclusively utilize cloud-based services for both hosting its application and managing its database. This constraint mandates that all operational and data storage solutions be implemented using cloud infrastructure to ensure scalability, reliability, and accessibility. The selection of specific cloud providers (e.g., AWS, Google Cloud Platform, Microsoft Azure) is flexible, provided they can meet the system's performance, security, and compliance requirements.|


## 4. Video

> [!WARNING]
> Pending!
>
[//]: # "Add the link to the video, ensuring access: YouTube, Vimeo.
All members must appear in the video.
 Video length: minimum 5 minutes - maximum 10 minutes.
Content of the video:
    •  Name of project or team.
    • Problem / opportunity / need.
    • Team members.
    • Top 12 functional requirements (prioritization activity must be done first)."

## 5. Project management

1. Weekly meetings and Retrospective.
    1. [Weekly 1: 2024-01-30](https://github.com/alejoriosm04/F2F/wiki/Weekly-1:-2024%E2%80%9001%E2%80%9030)
    1. [Weekly 2: 2024-02-07](https://github.com/alejoriosm04/F2F/wiki/Weekly-2:-2024%E2%80%9002%E2%80%9007)
    1. [Weekly 3: 2024-02-12](https://github.com/alejoriosm04/F2F/wiki/Weekly-3:-2024%E2%80%9002%E2%80%9012)
1. See [Backlog](https://github.com/users/alejoriosm04/projects/1)

[//]: # "Create the project in GitHub and record top 20 requirements.
Record weekly meetings (each student should answer: What did you do last week? What are you going to do this week? Are there any obstacles in the way?).
Report retrospective (the team must answer: What should we continue to do (best practices)? What should we start doing (process improvements)? What should we stop doing (process problems and bottlenecks)?).
Develop class assignments and add them to the wiki."
