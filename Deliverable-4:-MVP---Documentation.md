## Table of Contents <!-- omit from toc -->
- [1. Project requirements](#1-project-requirements)
- [2. Infographic](#2-infographic)
- [3. System design](#3-system-design)
  - [3.1. Deployment View](#31-deployment-view)
  - [3.2. Implementation View](#32-implementation-view)
  - [3.3. Data Model](#33-data-model)
- [4. Usability analysis](#4-usability-analysis)
- [5. Future work](#5-future-work)
- [6. Repository](#6-repository)
- [7. Video](#7-video)
- [8. Project management](#8-project-management)
  - [8.1. Backlog](#81-backlog)
  - [8.2. Weekly Meetings](#82-weekly-meetings)

---

## 1. Project requirements

[//]: # "List all functional requirements from Deliverable 1 and indicate which
were developed and which were not. If new requirements were defined in the
project's development, add them to this table as well. The requirements must be
written in the correct format"

| Requirement identifier | Requirement                                                                                                                                             | Developed |
| :--------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------- |
| FR01                   | If the user wants to add ingredients to the request, the web app shall allow writing the ingredients if the list of items in their Kitchen is nonempty. | Yes       |
| FR02                   | After adding all ingredients, the web app should allow the user to write the request in a text box element.                                             | Yes       |
| FR03                   | If the user wants to manage an ingredient, the web app shall provide the ability to edit their Kitchen.                                                 | Yes       |
| FR04                   | When the Kitchen is updated, the system should save the timestamp in the database.                                                                      | Yes        |
| FR05                   | As soon as the request is sent the web app shall be able to display from the LLM API answer the recipe if the ingredients were actually edible          | Yes       |
| FR06                   | When the user wants a new recipe, the web app could allow choosing the kind of food to eat or cook.                                                     | Yes       |
| FR07                   | If a new user wants to use the platform, the web app shall require signing up with email and password.                                                  | Yes       |
| FR08                   | Upon entering, the authentication system should allow login associated with their email.                                                                | Yes       |
| FR09                   | If the user wants to see statistics, the web app shall provide custom reports if there is data in the statistics section.                               | Yes       |
| FR10                   | If the user wants to connect on different devices, the web app could be accessed on any modern cell phone or computer.                                  | Yes       |
| FR11                   | When a user enters the web application, the web app should remind the user to update their Kitchen information.                                                      | Yes       |
| FR13                   | If the user wants to see their recipes history, the web app should provide access if there is data in their profile.                                    | Yes       |
| FR14                   | When a recipe is generated the web app shall be able to display from the LLM API answer the recipe image                                                | Yes       |
| FR15                   | When the user wants a new recipe, the web app could allow indicating the number of people to cook for.                                                  | Yes       |
| FR16                   | When the user wants to generate a new report, the web app should provide custom reports if the last report was generated at least 15 days before.       | Yes       |
| FR17                   | Upon entering, the authentication system should authorize access for allowed users only.                                                                | Yes       |
| FR18                   | Before sending the request to an LLM API the system shall count all daily requests sent by the user                                                     | No        |
| FR19                   | When a recipe is generated, the web app shall allow the user to mark the recipe as favourite.                                                           | No        |
| FR20                   | If the user wants to unmark a favourite recipe, the web app shall allow this if the favourites list is not empty.                                       | No        |
| FR21                   | Upon entering, the web app shall allow the user to see the favourites list in the favourites section.                                                   | No        |
| FR22                   | While the application is loading, the web app should display an animation of a food item.                                                               | No        |

## 2. Infographic

[//]: # "Make an Infographic of the Product/Service, which should contain the
following parts: 1. Product Name. 2. Authors + University. 3. Problem it
solves. 4. Product description. 5. Innovation, Differentiators, Product
Benefits"

![Infographic](./images/deliverable-4/ftf-infographic.png "Designed by Alejandro Ríos.")

## 3. System design

### 3.1. Deployment View

[//]: # "Make a Deployment Diagram illustrating how the different elements of
the system (physical product, software, hardware, networks) are integrated to
provide the required functionality. The diagram should show the selected
architecture. Include the technologies to be used, including names and, if
applicable, versions of those technologies. This diagram must be made in a CASE
tool and respect the rules of the graphical notation of UML."

![Deployment diagram](images/deliverable-3/ftf-deployment-d3.png)

### 3.2. Implementation View

[//]: # "Make a Component Diagram representing the software modules and their
dependency relationships. The diagram must represent all functional
requirements. This diagram must be made in a CASE tool and respect the rules of
the graphical notation of UML."

![Component diagram](images/deliverable-3/ftf-component-d3.jpg)

### 3.3. Data Model

[//]: # "Present the Data Model of your product. A data model shows the logical
structure of the data, including the relationships between them, how they are
stored and how they are accessed. All this corresponds to the management of
information in a permanent way (persistence). It is suggested to make a
standardized relational model."

![Data diagram](images/deliverable-4/ftf-data-d4.png)

## 4. Usability analysis

[//]: # "Perform a usability analysis of the solution. Capture information of
users interacting with the solution and fill in the following table."

| Comment/Observation                               | Possible improvement actions        | Improvement implementation (Yes/No) |
| :------------------------------------------------ | :---------------------------------- | :---------------------------------- |
| "I can't use the app since I don't speak English" | Add translation strings for Spanish | No                                  |
| "I don't understand what to do when I register. There are no clear instructions on where I am and what is the main thing in the application." | Add clearer instructions at the prompt, add a call to action that invites the user to enter something and add the home page to the top navigation bar. | Yes                                 |
| "I can't add exact quantities of what I have" | Add the possibility to easily manage the quantities of the ingredients | Yes                                  |
| "If I add things that are not food to the kitchen, the system uses them in the recipe, without having any control over whether it is possible to use them as food." | Configure the model to be more accurate with the ingredients and verify that it is food or not. To avoid errors when generating recipes | No                                  |
| "In some cases, it may not be obvious that you need to click on the logo on the page to return to the home page and generate recipes" | Add a "Generate Recipe" section to the main menu for similar redirection, in addition to the option of clicking the logo to be redirected to the home page. | Yes
| "If the ingredient list is already too long, I can't easily see the ingredient I just added to my kitchen because it's at the end" | Sort the ingredients in descending order by time. | Yes

## 5. Future work

[//]: # "Indicate what additional functionalities could be included in the
future in the proposed solution."

- A more optimal pre-trained model of recipe generation can be implemented
  within the application, through more accurate information and reference.
  **Allowing clearer results and avoiding errors in the generation of confusing
  results.**
- Allow users to mark recipes or ingredients as favorites. **Optimizing recipe
  history management and continuous updating of the kitchen.**
- Greatly improve the user experience and user interface **to provide a unique
  and branded experience.** Offering more information before using the
  application on its operation, scope, opinions, history, etc...
- **More advanced and accurate analytics**, allowing to understand behaviors
  that offer future information about the user in a predictive way. Through the
  design of advanced behavioral algorithms.
- **Translation into different languages.** Allowing to make the product more
  scalable at a global level and expanding its image.
- **Use the timestamp of the last time the user modified the kitchen to
  schedule updates** regularly at a fixed interval.

## 6. Repository

[//]: # "Update the GitHub repository with commits from each team member.
Ensure that each commit includes descriptive and clear comments."

[//]: # "In the README file indicate: - The libraries that must be installed
before running the program. The commands (with their respective parameters, if
required) to install the libraries. - The commands (with their respective
parameters, if required) to run the program"

1. [`requirements.txt`](https://github.com/alejoriosm04/F2F/blob/main/requirements.txt).

   Generated with the [`pipreqs`](https://pypi.org/project/pipreqs/) package
   (which only includes packages that have been imported in the project).

2. [`README.md`](https://github.com/alejoriosm04/F2F/blob/main/README.md) with
   installation instructions.

## 7. Video

[//]: # "Add the link to the video, ensuring access (YouTube, Vimeo).  All
members must appear at some point in the video.  Length of the video: 00:04:00
to 00:05:00 minutes."

[//]: # "Video structure: 1. Pitch, presented by ONE of the members [00:01:00
minute].  Team members  Project name  Problem  Solution. 3. Evidence of the
application's operation, highlighting the most important functionalities
[00:03:00 minute]. 4.Evidence of the Product Owner's and/or potential users'
perceptions [00:01:00 minutes]."

<https://www.youtube.com/watch?v=dQw4w9WgXcQ>
<!-- <https://www.youtube.com/watch?v=tCy5E_lSM6E> -->

## 8. Project management

### 8.1. Backlog

[//]: # "Requirements in the requested structure and with acceptance criteria,
updated status, tasks and responsible individuals."

Sprint backlog: <https://github.com/users/alejoriosm04/projects/1/views/3?filterQuery=iteration%3A%22Iteration+4%22>

### 8.2. Weekly Meetings

[//]: # "Record weekly meetings (each student should answer: What did you do
last week? What are you going to do this week? Are there any obstacles in the
way?). Meetings with the Product Owner must be recorded. Follow-up activities
with project managers should be participated in and recorded"

1. [[Weekly 12: 2024‐04‐23]]
2. [[Weekly 13: 2024‐05‐02]]
3. [[Weekly 14: 2024‐05‐07]]
4. [[Weekly 15: 2024‐05‐14]]
