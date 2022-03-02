# Deployment
Both the frontend and the backend are automatically deployed from the `main` branch to their corresponding Heroku apps (`use-zoomie-roomies` for frontend and `zoomie-roomies` for backend). This is done via Travis CI (see the `.travis.yml` file at https://github.com/cs130-w22/Group-B1/blob/main/.travis.yml)

You can use the frontend at https://use-zoomie-roomies.herokuapp.com/. You can interact with the backend at https://zoomie-roomies.herokuapp.com/.

For running the apps locally, please refer to the README's inside the `backend` and the `frontend/react` folders. The instructions generally just involve `npm install` followed by `npm run start`. 

# Usage Guide

From the home page (https://use-zoomie-roomies.herokuapp.com/), you are given the option to either login or signup.

<img width="1792" alt="Screen Shot 2022-03-02 at 12 20 19 PM" src="https://user-images.githubusercontent.com/39173193/156443079-a846c8e7-3271-4cc5-8331-b4c67a40685e.png">

At the signup page (https://use-zoomie-roomies.herokuapp.com/signup), you will be prompted for your username, password, first name, last name, email, and area. When you sign up, the fields for your bio and additional info will be pre-populated for you with placeholder values. You can edit this later.

<img width="1792" alt="Screen Shot 2022-03-02 at 12 14 40 PM" src="https://user-images.githubusercontent.com/39173193/156442305-6afb5bf8-9d02-48ca-819b-af5de92fe679.png">

Once you finish signing up, you will directed to the login page (https://use-zoomie-roomies.herokuapp.com/login), where you will be prompted for your username and password.

<img width="1792" alt="Screen Shot 2022-03-02 at 12 15 28 PM" src="https://user-images.githubusercontent.com/39173193/156442371-58b03662-aa88-4eb7-b9be-0cc0a808fc0a.png">

Once you login, you will be directed to the roommate search page (https://use-zoomie-roomies.herokuapp.com/search). Here, you will see three tabs: "Recommendations," "List," and "All Roommates." 

<img width="1792" alt="Screen Shot 2022-03-02 at 12 15 59 PM" src="https://user-images.githubusercontent.com/39173193/156442451-d1baf805-1779-4e55-8e00-1415c6388801.png">

The "Recommendations" tab will show profiles that have been recommended to you by our backend recommendation system. You can click the "Add" button to add roommates to your list. You can see the name, area, email, bio, personalities, hobbies, and additional info for each profile.

<img width="1792" alt="Screen Shot 2022-03-02 at 12 16 58 PM" src="https://user-images.githubusercontent.com/39173193/156442616-e56735f8-d982-4f2a-964d-26064693d474.png">

The "List" tab will show profiles that you have added to save for later. You can use the "Delete" button to remove roommates from your list.

<img width="1792" alt="Screen Shot 2022-03-02 at 12 17 33 PM" src="https://user-images.githubusercontent.com/39173193/156442713-760a8b02-1f5b-4b65-94d4-b275317f0da3.png">

The "All Roommates" tab will show all the roommate profiles in the entire app, along with a form that you can use to filter down the search. You can search based on first name, last name, email, and area. 

<img width="1792" alt="Screen Shot 2022-03-02 at 12 18 23 PM" src="https://user-images.githubusercontent.com/39173193/156442820-36e5cc99-5558-4f42-bb42-99c0a39132c5.png">

Inside the search page, you can also click the settings icon at the top right which will open a modal. 

<img width="1792" alt="Screen Shot 2022-03-02 at 12 19 10 PM" src="https://user-images.githubusercontent.com/39173193/156442905-bec78624-4089-48ea-a85d-1f6bb32d17f9.png">

From there, you can edit your first name, last name, email, area, bio, additional info, personality tags, and hobby tags. 

<img width="1789" alt="Screen Shot 2022-03-02 at 12 19 27 PM" src="https://user-images.githubusercontent.com/39173193/156442950-46a8a4b7-f1b5-4414-af5f-a45691d74234.png">

For the personality and hobby tags, only certain values are accepted, and you will see those values as suggestions when you begin to type in values. Once you click "Save," you will be able to see your profile changes reflected after you refresh the search page. 

<img width="1792" alt="Screen Shot 2022-03-02 at 12 19 46 PM" src="https://user-images.githubusercontent.com/39173193/156442983-ce2445dc-c812-4a62-8f6f-8c950543a842.png">

