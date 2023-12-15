# Account

## Registering for an account

To register for an account, click the profile icon which is located at the very top right, and select `Register`.

Selecting it will open up a modal window as shown below.
![image](https://github.com/jablue-12/crave/assets/59758243/f32bc28a-d886-439e-a235-9c5ea765a3ec)

Provide all the required fields on the modal. Once all the validations are okay, hit the `REGISTER` button and wait for a successful message.

![image](https://github.com/jablue-12/crave/assets/59758243/ac67f69c-219a-4352-ab04-1926b0a65014)

![image](https://github.com/jablue-12/crave/assets/59758243/fc86c03b-bac9-4c1e-bd33-5687e7995955)

Once you see the successful message, you can login with your registered account.

## Logging in as a user

To login as a registered user, click the profile icon which is located at the very top right of the page, and select 'Login'.

Selecting it will open up a modal window, as shown below.

![image](https://github.com/jablue-12/crave/assets/59758243/fb077b79-8aca-48eb-92d0-fc4f0e6b035d)

Enter the `LOGIN` button once you filled the login information. Unless you enter an incorrect email or password, you should be able to login and see a successful message.

![image](https://github.com/jablue-12/crave/assets/59758243/132e2dae-adc4-49ad-95b7-dff197db9af5)

## Updating user information

To update the user information i.e. name, email and password, navigate to the profile page by selecting the profile icon and clicking `Profile`. 

You should be able to see a form for updating your profile as shown below.

![image](https://github.com/jablue-12/crave/assets/59758243/cf0547e7-6aac-4083-986f-cecdb55d3dd7)

Now to update the user information, you must enter the values for all the fields. If you want to keep the a specific field to be the same, then just provide the same value in the field.

For this example, I only want to update the first name and the password.

![image](https://github.com/jablue-12/crave/assets/59758243/717381ee-3b3c-4010-a509-5c034d837adb)

Clicking the `UPDATE PROFILE` button should give me message back if the process has been successful or not. If it is successful, I should be able to see my updated information and be able to login with my updated password.

![image](https://github.com/jablue-12/crave/assets/59758243/aff8f79b-15cb-4233-9195-dbb8a68f66d4)

## Logout

To logout, simply navigate to the profile icon and select `Logout` to logout as a user.

![image](https://github.com/jablue-12/crave/assets/59758243/aeb158b3-bef5-47ac-bd2a-eeb1e34ccb13)


# Dashboards
## Using the toolbar
To filter dishes by tags, select the tags under the "Tags" section. The dishes matching any of the selected tags will be displayed.  
To sort the dishes by rating or price, use the filter option under "Filter."  
To reverse the order of the sorted dishes, click on the "Reverse" checkbox.  
To only display dishes on sale, click on the "On Sale" checkbox.  
![image](https://github.com/jablue-12/crave/assets/113864875/ed7c8ee9-1c56-4933-b96a-17cef89413ca)

## Viewing the menu
To view the featured dishes, use the swiper by click on the left and right arrows  
![image](https://github.com/jablue-12/crave/assets/113864875/03e3b851-dd14-49e5-8f39-d945a65a0444)  

To view the dishes, use the scroll bar to scroll through the dishes  
![image](https://github.com/jablue-12/crave/assets/113864875/5c40b023-13e5-4ff3-947f-ca7d7b57bab4)

## Viewing dish details  
To add the dish to the shopping cart, click on the "Buy" button. The button will turn to "Add" with the quantity next to it. 
![image](https://github.com/jablue-12/crave/assets/113864875/881654bf-cec2-4b10-82e7-266d2bb61c8c)  
To increate the quantity, click on the "Add" button.  
![image](https://github.com/jablue-12/crave/assets/113864875/36994e3c-aff0-4dfa-bcaa-e13c633a7e23)  
To view dish description, mouse over the description button to see it pop up  
![image](https://github.com/jablue-12/crave/assets/113864875/1fc7d839-5dda-41f3-a220-181a3f217f8e)  
To get recommended side dish, click on the "Pair With" button to trigger OpenAI API  
![image](https://github.com/jablue-12/crave/assets/113864875/ef9abc83-8bf3-4d0a-8581-7d23442f1743)  

# Commenting

## Commenting on a dish

To comment on a specific dish, simply select the add icon under the `COMMENTS` section. This should open a modal window that lets you enter your comment.

![image](https://github.com/jablue-12/crave/assets/59758243/3ab3f49e-0159-44bd-bf13-011d92290317)

Hitting the `ADD` button should add the comment to that specific dish as shown below.

![image](https://github.com/jablue-12/crave/assets/59758243/c02cb8d1-fc00-417d-9f0c-0552a0fd2e10)

# Ordering
To place your order, you must be an registered user and have logged in.  
Then click on the shopping bag icon in the nav bar to view you cart  
![image](https://github.com/jablue-12/crave/assets/113864875/3a5ed953-e884-4769-9a53-daa70ed99877)  
You will find the map icon that will display a Google map upon clicking.  
![image](https://github.com/jablue-12/crave/assets/113864875/0cc4c0e3-43e2-4f51-a407-1202fdc0e373)  
The map shows you where you are and the closest branch where you can go pick up your order.  
To place the order, click on the "Pay Order" button  
![image](https://github.com/jablue-12/crave/assets/113864875/afd20617-4e49-42be-a766-0b9bab3e7475)  

You can easily check your order(s) by going to your profile and selecting the `Past Orders` tab.

![image](https://github.com/jablue-12/crave/assets/59758243/86ec3b76-a95d-4523-bf1c-f1fbf92aa955)


# Dish And Ingredient Creation

For this feature, only admin has the ability to create dishes and ingredients. You cannot register as an admin from the frontend since we do not want many `admins` to create random dishes and ingredients. Thus, admin creation is only accessible through the use of backend (endpoint).

## Dish Creation

To create a dish, login as an admin, and select the burger & drink icon beside the name as shown below.

![image](https://github.com/jablue-12/crave/assets/59758243/1eb17301-5655-4bda-8104-142a710f27d7)

Fill out the fields for creating a dish. For this example, I will use Red Velvet Cake as the dish.

![image](https://github.com/jablue-12/crave/assets/59758243/becdf3e5-9eb7-43c5-9ead-3d36e1934e78)

Note that you can select multiple ingredients on the dropdown, as well as provide an image for the specific dish.

Once satisfied with the fields, select `ADD DISH` button to create the dish and wait for a feedback message to see if it created successfully.

![image](https://github.com/jablue-12/crave/assets/59758243/e86e33e3-3d03-4ebb-ad76-b866d4accb1c)

Once done, go back to the dashboards page, and you should be able to see the new dish that you created.

![image](https://github.com/jablue-12/crave/assets/59758243/50431c74-57b4-4c18-a044-68d57f47e9ed)


## Ingredient Creation

Similarly, you can create ingredients for a specific dish i.e. the ingredients are not shown on the select-dropdown when creating a dish.

Simply enter the required fields and you can create the ingredient as shown below.

![image](https://github.com/jablue-12/crave/assets/59758243/7771424d-b5de-4345-9f15-da379a6add00)

Once submitted, you should be able to see a feedback message whether the ingredient has been created successfully or not.

![image](https://github.com/jablue-12/crave/assets/59758243/6143371d-4326-40e3-bd89-366cd9cb34cb)



