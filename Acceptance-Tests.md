# User Profile Feature
## Before each scenario:
- Open Crave application
- Log in with valid credentials
- Navigate to the user profile page

## Scenario 1: Display the past orders for logged in user
> As a user, I want to see my order history in my account so I can keep track of my past orders. [User Story - Account](https://github.com/jablue-12/crave/issues/9)

- Fetch the past orders for the user
- Verify the order entries on the page match the fetched results

## Scenario 2: Update user details
> As a user, I want to be able to edit my account information such as my name, address, and phone number. [User Story - Account](https://github.com/jablue-12/crave/issues/3)

- Fetch the user details
- Verify the user details on the page match the fetched results
- Enter valid new values into input fields for first name, last name, email, and password and save changes
- Fetch the user details
- Verify the updated user details on the page match the fetched results