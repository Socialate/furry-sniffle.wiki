# Welcome to the furry-sniffle wiki!
## Project Document

### What are we doing in our project?
In this project we are creating an android application that helps people find the best places of entertainment and restaurants, especially when they're new to the place.

#### How the application works
Allows users to create their own personal accounts. Users can see and search all the places of entertainment and restaurants in the area they're in, and they can choose their best option after reading the description of the place(s). The user will be given directions to the place. Users can also add a newly discovered area and upload a photo of the place with some description.

#### Overview of sections completed
So far we have the login, sign up and add area features are working. The user can create a new account, following our signup flow which will validate username so that each username is unique, then it'll allow the user to create a password if an account doesn't exist for the username. If the username exists, the user will have to login.

After successful login, the user will be taken to add area screen. The user will be able to upload a picture of a newly discovered area, fill in some details about it and then submit.

Version 2 of the application has some added features to make the application more usable. Now a registered user has the option to reset their password should they happen to forget it or feel like changing it. A registered user now has the ability to update their profile information as well as view profiles of other users by clicking their name. A registered user can now view an area they added or an area(s) added by other users, and they can like or comment on an area.

#### "4 + 1" View Model
Our application will be described in terms of the '4+1' view model, which mainly has five viewpoints but in this document, we are going to describe 3 of the views the rest can be easily understood by looking at code and the application tree itself.

##Logical View
