# CS_360_MobileArichtect_Programming
# Project Overview

For my project, I created an Inventory Management App that is meant to help employees keep track of products and their quantities. Since I work at Walmart, inventory is something I deal with regularly. I know how important it is for employees to be able to find products and keep track of what is in stock. I wanted to make an app that could help with some of those everyday tasks and make it easier to manage inventory.

The app allows users to create an account, log in, view products, search for items by name or ID, add new products, change product information, and delete items. I also included a low-stock feature so users can see which products are getting low. The information is saved in a SQLite database, which means users do not have to start over every time they close the app.

# User Interface and Features

The main screens in my app are the login screen, inventory dashboard, add product screen, and notification settings screen. I wanted each screen to have a clear purpose instead of putting too much information in one place.

I kept the same purple color scheme throughout the app so the screens would look consistent. The dashboard is probably the most important screen because that is where users spend most of their time working with inventory. I wanted the search field, product information, and main buttons to be easy to find. The add product screen gives users a place to enter the details for new items, while the notification screen lets them set up low-stock text alerts.

I tried to keep the design simple because someone using the app at work probably does not want to spend extra time figuring out where everything is. I think keeping the screens consistent and putting the important features where users can find them makes the app easier to use.

# Coding Approach

I worked on the app one section at a time instead of trying to put everything together at once. I used Java in Android Studio and connected the different screens to a SQLite database. I created a separate database helper class to handle things like creating accounts and saving, finding, updating, and deleting products.

One thing that helped was keeping the activities separate based on what they were responsible for. The login screen handles signing in and creating accounts, while the dashboard handles the inventory. This made it easier to figure out where changes needed to be made when something was not working. I would use the same approach in future projects because trying to put too much code into one place can make it harder to keep track of everything.

# Testing and Functionality

I tested the app by running it in the Android emulator and going through the different features myself. I checked account creation, logging in, and what happened when I entered the wrong password. I also tested adding products, changing their information, deleting them, and checking whether the information stayed saved after closing and reopening the app.

The SMS notifications took some extra testing because Android requires permission before an app can send text messages. I needed to check what happened when permission was allowed and what happened when it was denied. I wanted to make sure the app would still work normally even if someone did not want to use text notifications.

Testing was important because something can look like it works on the screen but still have problems once you actually start using it. It helped me catch issues and understand which parts of the app needed more attention.

# Challenges and Problem Solving

One of the harder parts of this project was getting everything connected. Designing the screens was one thing, but getting the buttons, database, and other features to work together was a different challenge. I had to make sure that when a user added or changed a product, the database was updated and the dashboard showed the correct information.

I also had to work through issues with the inventory display and search functionality. There were times when something looked correct in the layout but did not behave the way I expected once I ran the app. I learned that it is better to test things as I go instead of waiting until the end to find out something is not working. That is something I would keep in mind with future development projects.

# Skills Demonstrated

I think the area where I did my best work was connecting the app to the SQLite database. I was able to take the screens I designed and make them do more than just display information. Users can create accounts and work with saved inventory records instead of everything being just an example on the screen.

This project also gave me more experience with Java, Android Studio, and how mobile applications are put together. Before this project, I had a better understanding of the coding side than the full process of designing and building an app. Now I have a better idea of how much planning, testing, and troubleshooting goes into getting everything to work together.
