## Table of Contents <!-- omit from toc -->
- [1. Architecture \& Data](#1-architecture--data)
  - [1.1. Deployment Diagram](#11-deployment-diagram)
  - [1.2. Component Diagram](#12-component-diagram)
  - [1.3. Data Model](#13-data-model)
- [2. Corporate Image](#2-corporate-image)
- [3. Repository](#3-repository)
- [4. Video](#4-video)
- [5. Project management](#5-project-management)
  - [5.1. Backlog](#51-backlog)
  - [5.2. Weekly Meetings](#52-weekly-meetings)
  - [5.3. Retrospective](#53-retrospective)

---
## 1. Architecture & Data

### 1.1. Deployment Diagram

[//]: # "Improve your Deployment Diagram by considering the requirements of this
    sprint. Indicate explicitly (with text or in the diagram itself) what
    changes were made (if any)"

![Deployment diagram](<images/deliverable-3/ftf-deployment-e3.png>)

#### What changed  <!-- omit from toc -->

1. Added the gunicorn and nginx to Programs.
2. Added "dall-e-2" model to API node along gpt-3.5-turbo.
3. Specified the PostgreSQL version.
4. Specified operating version system (was "Ubuntu Jammy", now is "Ubuntu
   22.04.1").
5. Switched from an AWS EC2 instance to an Oracle Cloud instance.
6. Updated libraries:
   1. Removed pandas and pillow.
   2. Specified matplotlib version.
   2. Added dotenv, openai, and django-bootstrap.
7. Changed "ChatGPT 3.5" to "gpt-3.5-turbo".
8. Downgraded to Python 3.10.12 from Python 3.11.1.

### 1.2. Component Diagram

[//]: # "Improve your Component Diagram by considering the requirements of this
    sprint. This diagram depicts the software modules and their dependency
    relationships. Enhance the diagram by including a general architectural
    overview and providing descriptions for each module. Indicate explicitly
    (with text or in the diagram itself) what changes were made (if any)"

![Component diagram](<images/deliverable-3/ftf-component-e3.jpg>)

#### Architectural overview <!-- omit from toc -->

We use an MVC architecture where each component is, for the most part, directly
mapped to a Django "app".

#### Module descriptions <!-- omit from toc -->

1. Authentication: Handles the sign-up, login, logout, and session.
2. Recipes: Generates and displays recipes and their corresponding images.
3. Kitchen: Creates ingredients and reminds user to update it.
4. Statistics: Generates and shows a report.
5. User: Handles editing and deleting accounts.

#### What changed  <!-- omit from toc -->

No changes.

### 1.3. Data Model

[//]: # "Improve your Relational Database Model (RDS). Accompany the model with
a data dictionary in which all elements of the data model are listed and briefly
described. Indicate explicitly (with text or in the diagram itself) what changes
were made (if any)"

<!-- ![Data model diagram](<images/deliverable-3/FridgeToFeast - Data Model.png>
"Designed using dbdiagram.io.") -->

## 2. Corporate Image

[//]: # "Present the elements that determine the identity of your brand
(project). Submit the Logo (it can be an isotype, logotype, logo, etc.), the
Slogan, and screenshots of the main interfaces of the product in which it is
evident that the elements of your brand identity are already integrated"

## 3. Repository

[//]: # "Update the GitHub repository with commits from each team member. Ensure
that each commit includes descriptive and clear comments."

## 4. Video

[//]: # "Add the link to the video, ensuring access (YouTube, Vimeo).  All
members must appear at some point in the video.  Length of the video: 00:04:00
to 00:05:00 minutes."

[//]: # "Video structure: 1. Pitch, presented by ONE of the members [00:01:00
minute].  Team members  Project name  Problem  Solution  Where you are and
where you want to go. 2. Brief explanation (but not reading) of the requirements
addressed for this delivery [00:01:00 minute]. 3. Evidence of compliance with
planned requirements for this iteration [00:02:00 minutes]. 1. Evidence of the
Product Owner's and/or potential users' perceptions [00:01:00 minutes]."

## 5. Project management

### 5.1. Backlog

[//]: # "Requirements in the requested structure and with acceptance criteria,
updated status, tasks and responsible individuals."

### 5.2. Weekly Meetings

[//]: # "Record weekly meetings (each student should answer: What did you do
last week? What are you going to do this week? Are there any obstacles in the
way?). Meetings with the Product Owner must be recorded. Follow-up activities
with project managers should be participated in and recorded"

### 5.3. Retrospective

[//]: # "Record Sprint Retrospective after the Sprint Review. Answer the
questions: What should we continue to do (best practices)? What should we start
doing (process improvements)? What should we stop doing (process problems and
bottlenecks)?"
