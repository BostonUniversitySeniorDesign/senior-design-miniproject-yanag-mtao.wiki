Welcome to the senior-design-miniproject wiki!


# Design decisions

* Backend/REST API - Tao is in charge of this part
  * What cloud/hosting service? AWS, Google Firebase, etc?
    * Firebase, since that's what was recommended in the assignment slides


* Frontend/Mobile Application - Yana is in charge of this part
  * What cross platform mobile framework? Flutter or React Native?
    * React Native, since Yana has some experience with ReactJS before (but not React Native or mobile dev in general)
      * And Expo, since that seems to make it easier


# Tentative Database Structure:

* User: user id, gmail (?)
* Recipe: owner id (User), [{food id, # servings}]
* Food: food id, name, barcode number (?), serving size, calories per serving
 


