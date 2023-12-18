*Original Template curtesy of Michael Haaf: https://github.com/michaelhaaf*

## Part A: Project Requirements

### Introduction and Motivation

Our project's motivation stems from a desire to simplify the often daunting tasks of grocery shopping and meal planning. We would like to alleviate the mental load associated with these activities by giving users the capability to effortlessly generate a list that includes all the ingredients they require for their meals. Gone are the scattered lists and forgotten items!

Through this, we aspire to offer users a simple and user-friendly experience, one that ensures a stress-free trip to the grocery store.

### Business Logic Requirements

#### Home Page:

The home page welcomes users and serves as the entry point. It provides a user-friendly introduction to Mutsu with various images and colors. Positioned at the bottom is a navigation bar, granting users easy access to the various pages of the application. The navigation bar remains visible on every page, ensuring it's always accessible to the user, regardless of their current location within the application.

#### Recipe Collection:

Users can view, edit, or remove previously saved recipes. Recipes are displayed as labels that include the name and, if available, an image. These labels are organized in a scrollable grid, providing easy navigation. By clicking on any label, users can access a recipe's details to edit or remove it completely.

Additionally, they have the ability to create new recipe entries through a user-friendly form, accessible by a dedicated button.

Each recipe entry should contain the following information:
* A unique name.
* A list of ingredients (a minimum of two).
* Portion yield.
* The option to include an image.
* The option to add a web URL for reference.

Each ingredient within a recipe must possess a unique name and a specified quantity. When entering the quantity for a new ingredient, users can conveniently select from a dropdown menu containing standardized measurements, including options like teaspoons, tablespoons, and cups.

#### Meal Plan:

Within this page, users can organize their dining schedule for the upcoming week. Should the user have not added any recipes to their collection, they will be unable to create a meal plan. A scrollable grid showcases their recipe collection. Within each recipe label, users can adjust the number of meals they'd like using plus and minus buttons, with the default set to zero. 

To aid users in tracking their selections, the total number of meals they've chosen is conveniently displayed at the top of the page.

Users must select at least one meal before proceeding. Once completed, they can confirm their selections using a dedicated button at the bottom of the screen. A grocery list is subsequently generated based on the input, and the user is redirected to the following screen.

#### Grocery List:

Following the creation of a meal plan, users can view the automatically generated grocery list. Ingredients are categorized by aisle (e.g., produce, dairy, etc.) to simplify the user's navigation through the grocery store.

A grocery list must include: 
* The date of generation, serving as a title.
* A list of ingredients (a minimum of two) with their respective quantities.
* No duplicate ingredients. If two different recipes require the same ingredient, their quantities should be added together.

Every ingredient quantity must undergo accurate conversion, ensuring it is presented in a easy-to-read format. For instance, it should be displayed as "one cup of flour" rather than "sixteen tablespoons."

Users can modify the grocery list by adding or removing items as necessary, and the list will dynamically update in real-time to reflect these changes.

While at the grocery store, users can check off ingredients from the list by simply clicking the checkbox next to each ingredient's name, providing them with a convenient way to keep track of their shopping progress.

## Part B: Interface Requirements

### Interface Design

![Home](https://i.imgur.com/duYSLYD.png)<br>
**Home**: Page that welcomes non-authenticated users - entry point. 

Contains our logo and a brief introduction paragraph to the application. Under the static information, there is a login button and signup button. At the bottom of the application, the navigation bar will always be present.

![Recipe Collection](https://i.imgur.com/Zas3N0Y.png)<br>
**Recipe Collection**: Page displaying an authenticated user's recipe collection - accessible through the navigation bar. 

At the very top, there is the name of the page and a button to add a new recipe. Underneath, there is a grid of cards displaying the recipe name and, if present, the image.

All the cards are clickable and redirect the user to the recipe's information.

![Recipe Information](https://i.imgur.com/O6eUhpe.png)<br>
**Recipe Information**: Page displaying an existing recipe's information - accessible through the recipe collection.

At the very top, there are two buttons: edit and delete. The page's main content is a form with all the fields filled out with the recipe's information. The form contains the following fields: 
- Name
- Ingredients
- Web URL
- Image

![Meal Plan](https://i.imgur.com/dOHyXAa.png)<br>
**Meal Plan**: Page allowing users to create a meal plan - accessible through the navigation bar.

The page's main content is a grid of cards containing:
- Recipe name
- Number of meals selected
- Plus and minus buttons

Underneath it, there is a counter displaying the current amount of meals selected and a button to confirm the selection. When the button is clicked, a pop up appears with a list of all the meals selected. 

Once confirmed, a grocery list is generated using the input, and the user is redirected to the grocery list page.

![Grocery List](https://i.imgur.com/MgYKisn.png)<br>
**Grocery List**: Page displaying generated grocery list - accessible through the meal plan.

Displays the page title and the timestamp at the very top. The page's main content is a list of ingredients (with their quantities) separated by food categories. Each ingredients on the list is surrounded by a checkbox and a delete button. Underneath the list, there is a dropdown to add an ingredient to the list. Next to it, there is an add button.

### Application Features

#### **Must-Have:**

* **Meal Plan:** Users can easily add and subtract meals from their meal plan.

* **Grocery List:** Users can efficiently generate a grocery list based on their meal plan and customize it by adding or subtracting ingredients.

* **Recipe Collection:** Users can manage their recipe collection by viewing, editing and removing previously entered recipes. They can enter new recipes via a user-friendly form.

* **Multi-device:** Users can access their recipes and grocery lists across multiple mobile devices by registering and logging in.

#### **Nice to Have:**

* **Recipe Search:** Users can effortlessly navigate through their recipe collection using a search bar.

* **Recipe Categories:** Users can organize their recipe collection by creating, editing, or removing recipe categories (e.g., baking, breakfast, snack, lunch, etc.)

* **Grocery List History:** Users can access, edit, and remove previously generated grocery lists for reference.

* **Pantry:** The application keeps track of previously purchased items and their usage in recipes, improving the accuracy of grocery list generation.

* **Weekly Add-Ons:** Users can create and edit a list of common ingredients that are automatically added to every grocery list, such as milk, eggs, and bread.

* **One-time Add-Ons:** Users have the option to create and edit one-time ingredient add-ons to the next generated grocery list.

* **Measurements Standard Switch:** Users can switch between the US customary system and the metric system for displaying ingredient quantities.

* **Checklist:** Users benefit from a convenient checklist feature for marking off grocery list items while shopping.

### Coding Techniques/technologies: 

We are planning on using Kotlin and Jetpack Compose as it is what we are most familiar with for mobile development and have practiced in class.

For our database, we are looking into using either MongoDB or JSON serialization. MongoDB saves on space since the data is stored elsewhere, but requires a data connection. On the other hand, JSON serialization works offline, but would require more space. 

We are leaning towards using MongoDB as we are more familiar with it and it fits wells with our plans to implement users authentication and registration, but we will see as development continues.

UPDATE: We ended up using local storage with Proto DataStore. This is used for the recipes and the ingredients. User authentication and storage uses Firebase, which is a service provided by Google that we learned about in class.

As well, we'd like to use the MVC architectural pattern:  
- Our view will consist of Jetpack composables.
- Our backend will be organized into distinct models to ensure a more modular and loosely coupled codebase. For instance, we will create a validation logic model responsible for managing user input validation, along with separate models for each database collection. 

## Part C: Project Planning

Create a development plan for successfully completing the project. The plan must include a timeline, a tasking plan and a coordination plan

### Timeline

#### October 6
By October 6, we should have the bones of our app created. The recipe collection, meal plan, and grocery list screens should all be created with minimal functionality to them. There should also be a navigation bar that shows up for each screen and allows proper navigation through all the screens.

We were able to get all of this done on time.

#### October 27
By October 27, there should be two new screens added to our application: the Home screen and the About Us screen. These screens are just informational and provide no functionality to the app. There should also be proper navigation to and from both of these screens.

This, unfortunately ended up taking a little longer than we expected, so it was not completed on time. We were able to get nearly everything done for the November 3rd milestone, although the About Us page only had proper information added to it for the December 17th milestone.

#### November 3
By November 3, the three main screens (Recipe Collection, Meal Plan, and Grocery List) should have more functionality. The CRUD elements for the recipes, the meal plan, and the grocery list should be fully working and implemented. 
In the meal plan screen, there should also be a new button to confirm the selected meals. When the meals are confirmed, a grocery list should be automatically generated.

We were able to implement most of the CRUD operations that we wanted to get done, but it took a little longer to finish all of the recipe CRUD operations. Those were completed before the December 1st milestone. As for the meal confirmation, it was only completed for the December 17th milestone.

#### November 15:
By November 15, another screen should be added to the application. This would be the login and registration screen. There should also be proper navigation to and from this new screen.

Navigation ended up taking longer to do than we expected, so this part was completed for the November 23rd milestone.

#### November 17:
By November 17, all the login and registration logic and functionality should be done. A user should be able to login or register, which would unlock the functionality of the recipe collection, meal plan, and grocery list screens. The user should also be able to log out after they have logged in.

As stated for the November 15th goal, navigation took longer to do so this was only completed for the December 1st milestone.

#### November 20
By November 20, there should be more logic surrounding logging in and out. When the user is logged in, they should not be able to log in again. When the user isn't logged in, they shouldn't have the ability to log out.

This was all completed by December 1st.

#### December 1
By December 1, certain aspects about the app should be improved. Ingredient quantities should be converted to their simplest value. The user should be able to plan out when they will eat each meal. The meal plan should also be improved to only let a user make one if at least one meal has been selected. It would be an added bonus if the grocery lists could be displayed in categories so it is easier to find them.

Since navigation and the addition of figuring out storage took so much time and effort, we had shifted our goals for this milestone to instead complete things we were behind on. Everything that we wanted to complete by this milestone was pushed to the December 17th milestone.

#### December 7
By December 7, all of our mandatory elements of our app should be completed. This is now the time to add any nice to have elements.

Since there are strikes going on with the teacher's union, this milestone was pushed to be December 17th. Since we fell behind throughout the semester, our goals for this milestone changed to be completing all the mandatory elements of our app. We unfortunately did not have enough time to complete the majority of our nice to have elements.

### Tasking plan

Here are all the tasks we will have to complete to finish our app. They are all separated into categories: 
* tasks related to the Home Page
* tasks related to the Recipe Collection
* tasks related to Meal Plan
* tasks related to the Grocery List
* tasks related to the About Us page
* tasks related to logging in and registering an account
* tasks related to navigating through the app

#### Home Page

Create the Home page and add relevant information to it
* Importance: Mandatory
* Assigned to: Diana
* Deadline: October 27

#### Recipe Collection

Create the page that holds the recipe collection functionality
* Importance: Mandatory
* Assigned to: Diana
* Deadline: October 6

Add the ability to create a new recipe
* Importance: Mandatory
* Assigned to: Diana
* Deadline: November 3

Display the available recipes
* Importance: Mandatory
* Assigned to: Diana
* Deadline: October 6

Add the ability to edit recipes
* Importance: Mandatory
* Assigned to: Diana
* Deadline: November 3

Add the ability to remove recipes
* Importance: Mandatory
* Assigned to: Diana
* Deadline: November 3

Add the ability to search through the recipes
* Importance: Nice to have
* Assigned to: Diana
* Deadline: December 7

Add the ability to categorize the recipes
* Importance: Nice to have
* Assigned to: Diana
* Deadline: December 7

#### Meal Plan

Create the screen that holds the functionality of the meal plan
* Importance: Mandatory
* Assigned to: Mel
* Deadline: October 6

Add the ability to plan out when they will have each of the recipes currently in their collection
* Importance: Mandatory
* Assigned to: Mel
* Deadline: December 1

Add the ability to edit the amount of each recipe the user will have throughout the week
* Importance: Mandatory
* Assigned to: Mel
* Deadline: October 6

Display the current meal plan and recipe statistics to facilitate the process for the user
* Importance: Mandatory
* Assigned to: Mel
* Deadline: November 3

Limit the functionality of this page to only working once at least one recipe has been added to a user's collection
* Importance: Mandatory
* Assigned to: Mel
* Deadline: December 1

Add the ability to confirm the meal plan
* Importance: Mandatory
* Assigned to: Mel
* Deadline: November 3

Generate a grocery list once the meal plan has been confirmed
* Importance: Mandatory
* Assigned to: Mel
* Deadline: November 3

#### Grocery List

Create the page to hold the grocery list functionality
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: October 6

Display the ingredients in their proper categories
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: December 1

Allow addition of ingredients to the grocery list
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: October 6

Allow removal of ingredients from the grocery list
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: October 6

Convert the ingredient quantities to easy to the simplest measurements
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: December 1

Allow ingredients to be checked off once they are bought by the user
* Importance: Nice to have
* Assigned to: Breanna
* Deadline: December 7

Allow user to access and modify past grocery lists
* Importance: Nice to have
* Assigned to: Breanna
* Deadline: December 7

Keep track of possible ingredients already in the user's pantry from past grocery lists and meal plans
* Importance: Nice to have
* Assigned to: Mel
* Deadline: December 7

Allow users to set up weekly add-ons that are ingredients that should be added to the grocery list automatically every week
* Importance: Nice to have
* Assigned to: Breanna
* Deadline: December 7

Allow users to create one time add-ons of ingredients to add to the next grocery list
* Importance: Nice to have
* Assigned to: Mel
* Deadline: December 7

Allow users to switch from metric system to US customary system for all ingredient quantities
* Importance: Nice to have
* Assigned to: Diana
* Deadline: December 7

#### About Us page

Add an About us screen with relevant information
* Importance: Mandatory
* Assigned to: Diana
* Deadline: October 27

#### Login/Register Page

Create a screen to either log in or create a new account
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: November 15

Add the ability to log in to an existing account
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: November 17

Add the ability to register a new account
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: November 17

Disable the ability to log in or register once the user is signed in
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: November 20

Enable the ability to log out once the user is logged in
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: November 17

Disable the ability to log out when the user isn't signed in
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: November 20

#### Navigation

Add a navigation bar that is shows up on every screen
* Importance: Mandatory
* Assigned to: Mel
* Deadline: October 6

Add navigation to the recipe collection screen
* Importance: Mandatory
* Assigned to: Mel
* Deadline: October 6

Add navigation to the meal plan screen
* Importance: Mandatory
* Assigned to: Mel
* Deadline: October 6

Add navigation to the grocery list screen
* Importance: Mandatory
* Assigned to: Mel
* Deadline: October 6

Add navigation to the login/register screen
* Importance: Mandatory
* Assigned to: Breanna
* Deadline: November 15

Add navigation to the about us screen
* Importance: Mandatory
* Assigned to: Diana
* Deadline: October 27

Add navigation to the home screen
* Importance: Mandatory
* Assigned to: Diana
* Deadline: October 27

Disable navigation to whatever screen the user is currently at
* Importance: Nice to have
* Assigned to: Mel
* Deadline: December 7

Enable navigation to the screen the user was previously at
* Importance: Nice to have
* Assigned to: Mel
* Deadline: December 7

### Coordination plan

#### Coding Coordination
All our coordination regarding our code is going to be through our shared GitHub repository. Each of us has Android Studio on our personal machines (to varying degrees of functioning) to allow for better working on the move as well. Mel has AS on both Windows and Linux.

#### Document Coordination
Our primary tools are from Google Drive, using Docs and Slides to share and work on work together. Our secondary document coordination is Discord, given our use of pinning important information while talking.

#### Communication Coordination
Our primary communication comes from Discord, where we each spend most our time when talking about this project. Our secondary communication is through Instagram. Finally, in last-case scenarios, Mel has contact information for both Breanna and Diana should Discord and Instagram not work, and we always have classes and other school time to talk in person.

Schedule wise, we're working on an as-needed basis. We've talked about possible schedule conflicts, and it shows that outside of class time, we can plan for meetings on Mondays, Wednesdays, Thursdays after class, Saturday nights, and all day Sunday. Our goal is usually async working, however, to avoid any merge conflicts or stepping on each other's toes.
