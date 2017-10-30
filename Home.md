[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/final/Screenshot_5.png|ALT TEXT]]

### What are we doing in our project?
In this project, we are creating an android application that helps people find the best places of entertainment and restaurants with ease, it also allows them to added new ones.

#### How the application works
The application allows users to create their own personal accounts. Authenticated users can see and search all the places of entertainment and restaurants in the application, and they can choose their best option after reading the description of the place(s) or see how near the place is relative to them. The user will get directions to the place by clicking the navigation button, they can also express their personal views on the visited area through liking, commenting, 'rating', or even by bookmarking the area or sharing it with others. Users can also add a newly discovered area and fill the required fields. 

#### Overview of sections completed
###### Version 1.0
So far we have the login, sign up and add area features. The user can create a new account, following our signup flow which will validate username so that each username is unique, then it'll allow the user to create a password if an account doesn't exist for the username. If the username exists, the user will able to log in.

After successful login, the user will be taken to add area screen. The user will be able to upload a picture of a newly discovered area, fill in some details about it and then submit.

###### Version 1.1
Version 1.1 of the application has some added features to make the application more usable. Now a registered user has the option to reset their password should it happen that they've forgotten it or feel like changing it. A registered user now has the ability to update their profile information as well as view profiles of other users by clicking their name. A registered user can now view an area they added or an area(s) added by other users, and they can like an area.

###### Version 1.2
This release of the application has some exciting features that make using the app more engaging. Facebook and Google sign-in have now been added. Registered users can also write comments about an entertainment area, view other users' comments, like comments and delete their own comments. The application now features a simple search to help users locate their favorite areas. With the help of Google APIs, users can now locate their selected entertainment area on a map and get navigation assistance.

###### Version 1.3
This release of the application has some great features that make using the application more exciting and preference favoring to the user! Users can now see a summary of the description of each area in the Main Page together with the average 'rating'. For those who don't want to go to a far distant restaurant or entertainment area, we now provide an option to only view areas within your preferred proximity, this feature also lead to improvements on adding new areas. Users can now share an area via any provided third-party medium(eg. WhatsApp etc) with anyone! A bookmark option to save an area is now also available.


***

## "4 + 1" View Model
Our application will be described in terms of the '4+1' view model, which mainly has five viewpoints but in this document, we are going to describe 4 of the views the rest can be easily understood by looking at code and the application tree itself.

#### Logical View
 
The Socialate platform is divided into layers based on the N-tier architecture. It has three main layers, namely: the Client/Presentation layer, the Business Layer and the Technical Services Layers.

[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/final/Class Diagram(1).png|ALT TEXT]]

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
###### NearbyAreas
This activity launches a query to find all areas with the proximity provided in settings
###### BookmarkActivity
This activity provides the UI for users to save areas to firebase and link them to their profiles that they may view all of them anytime with ease
###### Sentence
This class stores information about each sentence and consists of getters and setters that manage sentences
###### Paragraph
This class stores information about each paragraph and consists of getters and setters that manage paragraph
###### Sentencecomparator
This class compares the score of each sentence object.
###### SentenceComparatorForSummary
This class compares the number of each sentence object.
###### SummaryTool
This class contains the functions that summarize the text.
###### Sum
This class calls all the functions required to summarize the text.



#### Connection Sequence Diagram
The figure above shows how a user is notified whether they're disconnected or connected
[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/final/Connection Sequence Diagram.png|ALT TEXT]]
###### Connection_Service
It is used to track changes to data connection

#### Search Sequence Diagram
The figure below shows how the app would look for a string provided by a user in the database and then display all matching results
[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/final/Search Sequence Diagram.png|ALT TEXT]]

#### Nearby Sequence Diagram 
The figure below shows how areas within a particular proximity are found and then displayed to the user
[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/final/Nearby Sequence Diagram.png|ALT TEXT]]
###### SharedPreferrences
This is a settings class that is responsible for persisting data between any class that calls it and the settings storage 

###### Nearby
Is an activity that launches a GeoFire query to find nearby areas in the database using the radius that is stored in the SharedPreferences object and displays the results with the help of ViewEntertainmentArea

#### Implementation View

The component diagram below shows the interfaces that the firebase server provides to the application and how each class in the application is dependent on them.  

[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/final/ImplementationViewDiagram Final.png|ALT TEXT]]

The application features one main package and other packages are imported with the assistance of Gradle. For more information view the source code and file structure

#### Deployment View

[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/final/Deployment Diagram 2.png|ALT TEXT]]

As seen in the figure our mobile application is deployed on an Android device which then communicates with the server in order access the data.

#### Process View
The figure below shows how to achieve certain activities within the application.
[[https://raw.githubusercontent.com/Socialate/furry-sniffle/master/Diagrams/ActivityDiagram.png|ALT TEXT]]

#### Scenarios
This section is described with the help of our user stories that are listed in our project on taiga.io

#### Description of each viewpoint 
###### Login Page
This view allows users to log in with their registered email and password, or Gmail or Facebook into the application. Users who aren't registered can create an account if they don't have one already, and already registered users who don't remember their password have the option to reset their password.

###### Create Account Page
This view allows new users to register with any of the three provided way, namely Facebook, Gmail, or Email registration

###### Email Registration Page
This view validates the email provided to check if it doesn't already exist. A non-existing email address has to be provided in order for the user to be allowed to create a new account. 

###### Reset Password Page
This view allows the registered user to provide their email address to reset their password. As a result, an email will be sent to them with a link to provide a new password for their account.

###### Main Page
This view displays all the restaurants and entertainment areas that were added. Users have an option to add more areas, and an option to search for a particular area is also available to the user. The added areas are displayed in a list view with each area contained in a view holder, the view holder displays some of the details that were provided when the area was added and allows the user to like and view the number of likes, bookmark and share options are also available. The average 'rating' will also be displayed on the view holder if the area has been rated by one or more users. Lastly, the user can also go to edit their profile or settings or log out.  

###### View-Area Page
This view provides detailed information about the restaurant or entertainment area. All the details provided when the area was added is displayed here. Users have an option to view the profile of the one who added the area and get directions to the area by pressing the navigation button, and they can still like the area from this viewpoint. An option is provided to select/choose how costly the area is for the user, and to comment on the area and be able to view all other comments with their number of likes and the users that uploaded them. Users can like comments and be able to delete their own if they want to. From this viewpoint, users can also view profiles of users who commented.

###### Add Area Page
This view allows the user to upload a picture of a restaurant or entertainment area and provide the details of all the required fields in order to successfully add the area to the application. The physical address editText launches a Google API which enables a user to select the spot they want to add from the map and update the editText based on the selected spot.  

###### Edit Profile Page
This view enables users to edit all their profile details and add more details about themselves. Here, each user is provided with an option to view their own bookmarked areas.

###### BookMark Page
This view displays all the bookmarked areas by the users in a list view.

###### Nearby Areas Page
This view displays all the areas within the distance the user specified in the settings

###### Settings Page
Allows user to set their preferred proximity so that they only see the areas within the specified boundary when they click on View Nearby areas

###### View Profile Page
This view displays the profile details of the user who either authored a comment or added and area. Private information is not displayed here.

###### Search Results Page
This view displays all the areas that match the search string in a list view
