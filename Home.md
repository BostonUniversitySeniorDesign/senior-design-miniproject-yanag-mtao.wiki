Welcome to the senior-design-miniproject wiki!


# Design decisions

* Backend/REST API - Tao is in charge of this part
  * What cloud/hosting service? AWS, Google Firebase, etc?
    * _**Firebase**_, since that's what was recommended in the assignment slides


* Frontend/Mobile Application - Yana is in charge of this part
  * What cross platform mobile framework? Flutter or React Native?
    * _**React Native**_, since Yana has some experience with ReactJS before (but not React Native or mobile dev in general)
      * And _**Expo**_, since that seems to make it easier


# Database Structure:

* Users: Google accounts, handled by Firebase
* Recipe: userId, name, [0: {name, # servings, calories per serving}, 1: {name, # servings, calories per serving}, ...]


