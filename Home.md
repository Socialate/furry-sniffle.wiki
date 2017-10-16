[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/Screenshot_3.png|ALT TEXT]]

## Software Design and Architecture Document

### What are we doing in our project?
In this project, we are creating an android application that helps people find the best places of entertainment and restaurants, especially when they're new to the place.

#### How the application works
Allows users to create their own personal accounts. Users can see and search all the places of entertainment and restaurants in the area they're in, and they can choose their best option after reading the description of the place(s). The user will be given directions to the place. Users can also add a newly discovered area and upload a photo of the place with some description.

#### Overview of sections completed
###### Version 1.0
So far we have the login, sign up and add area features. The user can create a new account, following our signup flow which will validate username so that each username is unique, then it'll allow the user to create a password if an account doesn't exist for the username. If the username exists, the user will able to login.

After successful login, the user will be taken to add area screen. The user will be able to upload a picture of a newly discovered area, fill in some details about it and then submit.

###### Version 1.1
Version 1.1 of the application has some added features to make the application more usable. Now a registered user has the option to reset their password should it happen that they've forgotten it or feel like changing it. A registered user now has the ability to update their profile information as well as view profiles of other users by clicking their name. A registered user can now view an area they added or an area(s) added by other users, and they can like an area.

###### Version 1.2
This release of the application has some exciting features that make using the app more engaging. Facebook and Google sign-in have now been added. Registered users can also write comments about an entertainment area, view other users' comments, like comments and delete their own comments. The application now features a simple search to help users locate their favorite areas. With the help of Google APIs, users can now locate their selected entertainment area on a map and get navigation assistance.



***

## "4 + 1" View Model
Our application will be described in terms of the '4+1' view model, which mainly has five viewpoints but in this document, we are going to describe 4 of the views the rest can be easily understood by looking at code and the application tree itself.

#### Logical View
 
The Socialate platform is divided into layers based on the N-tier architecture. It has three main layers, namely: the Client/Presentation layer, the Business Layer and the Technical Services Layers.

[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/ClassDiagram2.png|ALT TEXT]]

###### CheckEmailActivity
Checks if the entered email matches the known Email pattern
###### RegisterEmailActivity
Allows users to register using the three methods: Facebook, Google, and Email sign up.
###### LoginActivity
provides a UI that enables the user to sign into the system through various methods.
###### CreateProfileActivity
Provides a UI for the user to create their profile, by filling in the necessary fields and then pushes these changes to the database.
###### AddEntertainmentActivity
Provides a UI interface for users to enter the details of an entertainment area and pushes this Entertainment object to the database.
###### Entertainment
Provides getters and setters required to make up an entertainment area object.
###### ResetPassword
Provides a UI for users to reset their password, by filling in an email field, it then sends a password reset request to the server, which in turn, triggers a reset password email to be sent to the user.
###### ViewEditProfile
Provides a UI for users to view profiles and/or edit it if it's theirs.
###### ViewOtherUserProfile
This class enables the user to see profiles of other users.
###### Socialate
This class handles some initialization for the application.
###### Comments
Contains get and set methods for manager comments.
###### SearchableActivity
This activity launches a query to search for the area described by the provided string.
###### PreferenceFrag
This fragment provides a user interface and a back-end to manage the proximity setting for users.
###### SeekBarPref
Is used to track changes to the bar, so that the sharedPreferences key-value store can be updated.
#### Implementation View
[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/ComponentDiagram3.png|ALT TEXT]]

The application features one main package and other packages are imported with the assistance of Gradle. For more information view the source code and file structure

#### Deployment View

[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/DeploymentDiagram2.png|ALT TEXT]]

As seen in the figure our mobile application is deployed on an Android device which then communicates with the server in order access the data.

#### Process View
The figure below shows how to achieve certain activities within the application.
[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/ActivityDiagram.png|ALT TEXT]]

#### Scenarios
This section is described with the help of our user stories that are listed in our project on taiga.io



     


