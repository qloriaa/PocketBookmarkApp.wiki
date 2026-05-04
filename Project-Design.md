# Project Objectives

The main objective of this application is to have user entities and book entities with all CRUD functionalities. Books will be managed as single book entities, or as book arrays which we will refer to as *bookshelves*. The term *library* will be used to refer to the user's entire collections of books, or all the bookshelves cobined. 

With ease of use in mind, the application is designed to follow an easy navigation flow. The Logic design used in the implementation of this project avoids busy menu and navigation bars. GUI components will be added when their fucntion is necessary and/or avaiable, meaning the page layout will change according to the logic design function paths. 

<p align="center">
<img width="556" height="544" alt="Application Sitemap" src="https://github.com/user-attachments/assets/52998399-bd10-4c29-bf7c-e68e48f08c6f" /> 
<p/>


*The following image demonstrates Application Process Flow Diagram of how a user may navigate the application and the processes performed by the application.*

<p align="center">
<img width="700" height="636" alt="Process Flow Diagram" src="https://github.com/user-attachments/assets/7d7e53c3-1726-43e6-869e-8d1392358b43" />
<p/>

# Design and Implementation Approach

Pocket Bookmark was developed as an Andriod mobile application usign React Native as an open-source framework option to build mobile applications. AppWrite was also selected for being an open-source option for BaaS platform that integrates seamlessly with React Native. React Native is for back-end and front-end development. Context and Hook components were used for data management and services, while custom components were created for the application's design and layout. 

<p align="center">
<img width="680" height="192" alt="Applicatio Architecture" src="https://github.com/user-attachments/assets/8c4375af-24ad-4625-a838-32e2d6049096" />
<p/>

React Native is for back-end and front-end development. Context and Hook components were used for data management and services, while custom components were created for the application's design and layout. 

<p align="center">
<img width="484" height="364" alt="High-Level Diagram" src="https://github.com/user-attachments/assets/294cbd0c-9e6f-47ac-a577-5df7fff9ad9b" />
<p/>

# Database Design

The application only tracks users and book entries; therefore, the database design is simplistic and constitutes of two databases for our two entities. To manage storage size required, many functionalities of the application will be performed and stored in sessions. React Context components will be used to create ad hold *library* and *books* list objecst for data manipulation.

<p align="center">
<img width="488" height="688" alt="Database Design and Management" src="https://github.com/user-attachments/assets/f31ef11d-fe0a-46a5-9aa7-453497d33e93" />
<p/>