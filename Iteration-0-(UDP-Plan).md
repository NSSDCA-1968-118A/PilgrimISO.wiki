The UDP plan is a reference for all involved parties, providing essential information about work organization in the project. It includes key components like functional requirements, architecture, use cases, and estimations, serving as a guide throughout the development period.



## Application Architecture:

The application consists of two main components, namely the frontend and the backend. The frontend is the user-facing part of the system, primarily responsible for the User Interface (UI). On the other hand, the backend contains the business logic of the application. When a user performs an action on the frontend, it is transmitted to the backend, where specific business rules determine how to update the system's state. After processing the action, the frontend is updated based on the response received from the backend.


## Design

When interacting with the database, it is crucial to handle user input carefully to prevent SQL injections. Although JDBC provides mechanisms for sanitizing inputs, they can be cumbersome to use.


## The development team
The development team consists of one contributor:
* Furkan Kalaycioglu




##  Descriptions of functional requirements
By specifying individual functionalities, we can effectively assess their significance and determine the effort required for their implementation. This information will allow us to prioritize tasks, allocate resources efficiently, and establish a realistic timeline for the project.

* FR.1 - Login and Register functionality
* FR.2 - Implementation of a blog post creation functionality.
* FR.3 - Inclusion of business details and the ability to create a business profile.
* FR.4 - Introduction of an event stage feature.
* FR.5 - Addition of an image entry capability.
* FR.6 - Implementation of comment functionality, allowing users to leave comments.
* FR.7 - Inclusion of the ability to view detailed information about a business.
* FR.8 - Visitor Management system.
* FR.9 - Travel Route Optimization
* FR.10 - Offer Management system.


The application needs to have the capability to add, delete, update, and retrieve important information about a business. To accomplish this, the data should be stored in a database following the relational model. I have chosen PostgreSQL as preferred database due to its open-source nature and permissive software license, which aligns with the program's licensing requirements. PostgreSQL will handle the persistence of information required by the application.


## Definition of Use Cases and Iterations



FR # | UC # | Iteration | Priority | Description
-- | -- | -- | -- | --
FR.1 | UC.1 | Iteration 1 | 1 | Login & Register functinolatiy
FR.2, FR.3, FR.4, FR.5, FR.6, FR.7 | UC.2, UC.3, UC.4, UC.5, UC.6, UC.7 | Iteration 2 | 2 | Creating posts, business profiles, event stages, image entries, comments feature, and a business details feature.
FR.8, FR.9, FR.10 | UC.8, UC.9, UC.10 | Iteration 3 | 3 | Travel route, offer management, and visitor management features.


 We assign the iterations as follows to the phases:

* > Inception -> It.0
* > Elaboration -> It.1
* > Construction -> It.2, It.3
* > Transition -> It.4

## Time estimation

We will estimate the working time in hours for each functional requirement by assessing their efforts within their respective components. Then, we will summarize the workload based on a functional grouping to facilitate concrete planning in the calendar.


FR # | UC # | Description | Priority | R | A | D | I | T | Total
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
FR.1 | UC.1 | Login & Register | 1 | 2 | 3 | 6 | 10 | 1 | 23
FR.2, FR.3, FR.4, FR.5, FR.6, FR.7 | UC.2, UC.3, UC.4, UC.5, UC.6, UC.7 |Creating posts, business profiles, event stages, image entries, comments feature, and a business details feature. |2 | 8 | 6 | 14 | 30 | 14 | 72
FR.8, FR.9, FR.10 | UC.8, UC.9, UC.10 | Travel route, offer management, and visitor management features. | 3 | 4 | 4 | 8 | 12 | 6 | 34


> * Requirements
> * Analysis
> * Design
> * Implementation
> * Testing


## Cost estimation

Iteration | Total Number of work hours | Cost
-- | -- | --
1 | 23 | 690€
2 | 72 | 2.160€
3 | 34 | 1.020€

It's considered that each hour of work time costs 30€.

Also, we need to consider the costs for the first iteration (Iteration 0), as well as the last phase (Iteration 8). For this project, we make this following assumption:

Iteration 0 : 1.000€
Iteration 4 : 1.000€

The total cost of the project amounts to 5.870€.



