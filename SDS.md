# SDS - Software Design Specification

## Introduction
SDS - Software Design Specification, is a document that will provide a little "peek" in to our system. It will demonstrate the functionality of our app, how the app meets the customer's requirements and how the app deals with the various edge cases that were derived from the SRS Document.

## Document Goals
* Help us plan the system correctly and efficiently.
* To provide an orderly structure presenting clear goals in order to help minimize errors. 
* Split the implementation between team members, forming sub-teams to more efficiently complete tasks.
* Setting of a basic standard that we need to follow.

## Main Product Features & Capabilities
|Main ability|Description|Risk|
|---|---|---|
|Distribution|We are using the database platform "Xampp", it is a local server that provides us all the needed features of SQL server.| High |
|Management|Administrator will be able to monitor the activities of all the participants in an event and provide/remove different levels of permissions for users if needed|High| 
|Sign/Log in|Users can sign in and Log in, all their activities will be saved and stored in the database for a better performance of "Master"|High|
|Display co-ordinates| This is the main feature of the app. We will be able to see live on a map the location of searchers by their phone's GPS co-ordinates|High|
|Database|The database will store the searcher's information and co-ordinates|High|
|Inter-app communication|The app will allow push messages and sending of media files (photos) to the admin|High|
|Sign in|This feature will allow the admin to generate an event and invite searchers to join|Low|
|Future analysis|Administrator will be able to recover all the information of existing events for a future analysis of mistakes and making the ground teams more efficient in the future|Low| 
|Continuation|We will provide the ability to continue clients operation when a connection is lost and later retrieval of all the missing coordinates when the connection is restored. If client lost his smartphone or from some reason logged out, if the event is still active when he logs in again he will be able to continue the participation in the event|Medium|

## Related Documentation
- [[User Manual]]
- [[SRS]]
- [[Team]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

### Deployment Diagram
![Deployment Diagram](https://drive.google.com/uc?export=view&id=0BxtVn82hv2oUeHhqTGd5OVpzUkk)

### CRC Cards & Class Diagrams
![Class Diagram](https://drive.google.com/uc?export=view&id=0BxtVn82hv2oUX2lYMGlzUXZaNWs)

### Behaviour : Sequence Diagrams
![General Sequence Diagram](http://i.imgur.com/59A6oRv.jpg)

### Persistence
All the data will be saved on mysql DataBase. Data store structure:

### Non-functional Requirements
* The application will (in a future version) display a different icon for each type of searcher: medic, climbing specialist, 
  etc...
* The application will save navigational data after each event for analysis or police investigation.
* The application will save for each volunteer's personal information including name and phone number.
* The administrator will have a separate user name and password allowing access to all high level features.
* The user interface will be as simple and user friendly as possible.

## Risk Management
| # | Risk | Severity | Probability | Response |
|---|------|----------|----------|----------|
| 1 | A tight schedule | 3| 3| Well defined goals and timetables for each iteration   |
| 2 | Change of customer demands | 3|  1| Communication with the customer in order to maintain updated with customer demands |
| 3 | Cross platform ability (Android , iOS , Windows) | 3| 3| The app will be developed as a web based app, to try and avoid the issue  |
| 4 | Lack of programmer experience | 3| 2| Consulting with the course staff as well as outside sources |
| 5 | Security issues | 2| 3| The app will be secured with a login process|
| 6 | Lacking team member communication | 1| 3| Weekly iteration meetings and discussion as well as constant communication through social media and other means. |
| 7 | Programmer unavailability | 1| 1| Division into groups of at least two programmers per assignment |
| 8 | Limited resources | 2| 2| Request of funds from the relevant factors and notifying the customer of probable additional cost |

### Initial Test Plan
We will need to test each of the three sub-components (client , server and database) seperatly. That is- the ablility of the client to send GPS co-ordinates, the ability of the server to display on the map and the ability of the database to store data. 

The first stage test will consist of marking locations by Tal Rofeh's phone in his home area and displaying the GPS co-ordinates on th map. These co-ordinates will also be saved in the database.

Following stages of testing in further itarations will require displaying multiple persons co-ordinates and saving the data. 
