## TasteBuds
![Logo with Blue](https://raw.githubusercontent.com/lindaqtran/Team11/main/logo/logo_with_blue.png)

## Table of Contents
1. [Introduction](#introduction)
2. [Full-Stack Diagram](#fullstack)
3. [App Screens](#App-screens)
4. [Frontend](#front-end)
5. [Backend](#backend)
6. [Authentication](#authentication)
7. [Database](#database)
8. [Cloud Functions](#cloud-functions)
9. [FAQ](#faq)

## Introduction
In the dynamic world of culinary exploration and sharing, challenges such as disconnected experiences and a lack of interactive platforms often hinder food enthusiasts from truly engaging with like-minded individuals. TasteBuds is an innovative app designed to bridge this gap by fostering a connected and interactive culinary community. It provides a robust platform where users can not only share and discover recipes but also connect directly with other food lovers, offering feedback and exchanging culinary tips.

TasteBuds was conceptualized to transform how people interact with food and each other digitally. Launched by a team passionate about food and community, the app quickly evolved into a comprehensive culinary platform. It combines user-generated content with advanced search functionality to cater to diverse dietary preferences and culinary skills, from amateur cooks to professional chefs. Today, TasteBuds stands as a testament to culinary innovation, enabling millions of users to share their love for food and cooking, contributing to a richer, more connected global food culture. The platform's growth and evolution continue to be driven by its community, making it a staple for culinary enthusiasts around the world.

## Full-Stack Diagram
![Screenshot 7](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/Backend.png?raw=true)

## App Screens
Login/Sign-up Page
![Screenshot 8](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/Pic1.png?raw=true)

Recipe Finder Based on Preferences or Find Random 
![Screenshot 9](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/Pic2.png?raw=true)

Setting User Preferences
![Screenshot 10](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/Pic3.png?raw=true)

Display Screen
![Screenshot 11](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/Pic4.png?raw=true)

Profile Screen
![Screenshot 12](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/Pic5.png?raw=true)

Sign Out Screen
![Screenshot 13](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/Pic6.png?raw=true)

## Frontend
In the development of the TasteBuds app, Thunkable serves as the primary tool for designing and building the frontend interface. Thunkable is a powerful drag-and-drop app builder that allows developers and designers to create fully functional mobile applications for both Android and iOS without writing traditional code. This platform was chosen for its versatility, ease of use, and the ability to rapidly prototype and iterate on design ideas within a short timeframe. 

Our web version of the app: https://lindaqtran.github.io/Team11/

## Backend

![Screenshot 1](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/1.png?raw=true)

![Screenshot 2](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/2.png?raw=true)

![Screenshot 3](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/3.png?raw=true)

![Screenshot 4](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/4.png?raw=true)

![Screenshot 5](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/5.png?raw=true)

![Screenshot 6](https://github.com/lindaqtran/Team11/blob/main/ImageFolder/6.png?raw=true)


## Authentication

Firebase Authentication provides a complete identity solution for the TasteBuds app, supporting user authentication and account management. This service was chosen for its robustness, ease of integration, and the comprehensive set of identity solutions it offers, including email and password authentication. Users can create an account using their email addresses. Firebase Authentication handles all aspects of user management, including password storage, account verification emails, and secure authentication.

## API 
For our app, we have a Google Spreadsheet that acts as a placeholder for our API which is our backend recipe database. The Link to Our API is: [API](https://docs.google.com/spreadsheets/d/133gcqRnmCzuB_xEfhkDVuUE73sGHSK37wRT3wz8RO9A/edit#gid=0). Our API contains: 'Title', 'Cuisine', 'Diet Type', 'Ingredients', 'Instructions', 'Meal', 'Picture', and 'Time'. 

- **Title:** This column contains the name of each recipe. It’s used to identify the dish and is usually the first thing users will look for when browsing recipes.
Cuisine: This column specifies the cultural or regional origin of the recipe, such as Italian, Mexican, Chinese, etc. It helps users find recipes based on their cultural preferences or culinary curiosity.
- **Diet Type:** This field indicates if the recipe caters to any specific dietary restrictions or preferences, such as vegetarian, vegan, gluten-free, keto, etc. This information is crucial for users with dietary needs.
- **Ingredients:** This column lists all the necessary ingredients used in the recipe. It’s typically detailed, including quantities and sometimes alternatives for certain ingredients.
- **Instructions:** This includes step-by-step directions on how to prepare the recipe. The instructions are detailed to guide someone through the cooking process, ensuring clarity and ease of cooking.
- **Meal:** This category specifies the type of meal the recipe is suited for, such as breakfast, lunch, dinner, or snack. It helps users plan their meals appropriately.
- **Picture:** This column likely contains links to images of the finished dish. Visuals are important in cooking as they provide a reference for what the final product should look like and can be very appealing to users.
- **Time:** This column states the total time required to prepare and cook the recipe, which is essential for users to know when planning their cooking activities.

## Cloud Functions
These functions are critical for providing dynamic, serverless backend capabilities that enhance the app's performance and user experience by handling operations related to ratings and recipe management.These serverless functions enhance the app's performance by handling data operations externally.

### a. calculateAverageRating Function

The calculateAverageRating function is responsible for calculating the average user rating from data stored in Firebase Realtime Database. The function retrieves all user data, calculates the average rating if any are found, and returns this value in a JSON response.

### b. getTopRecipes Function

The getTopRecipes function fetches the top three recipes that match the specified criteria provided through query parameters (cuisine, dietary, and meal type). This function checks that at least one parameter is supplied and queries the Firebase database to filter and return up to three recipes that meet the criteria.

### c. getRandomRecipes Function

The getRandomRecipes function is designed to offer users three randomly chosen recipes, contributing to a diverse culinary exploration experience. It accesses the recipe data stored in Firebase, uses a helper function called getRandomItems to select three random recipes, and returns these in a JSON format.

These cloud functions are integral to the operational efficiency of the TasteBuds app, handling key tasks that enhance user interaction and satisfaction by providing timely and relevant data. They ensure that the app remains scalable and responsive, by offloading data processing to the serverless environment of Firebase Functions.


## FAQ
 

