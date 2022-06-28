## Validates
To validate that in the application, when creating a user, an email and a password are required; and when creating a task, a title is requested, I used validates, in the corresponding model.

![image](https://user-images.githubusercontent.com/86500891/176322628-e4d39a13-643e-4f20-ae54-6901086f57b2.png)

![image](https://user-images.githubusercontent.com/86500891/176322141-a4938c77-eac3-4777-ada7-9712518c0dc1.png)

## Devise Gem

To build the users in the application, I made use of the devise gem. This gem automatically generated the views and documents needed for its implementation. 

## One user can have many items

In the User model, I specified that a user can have many items. 

In the item model, I specified that the items belong to one user.

This allows the application to not display the tasks of a user other than the one logged in. 
