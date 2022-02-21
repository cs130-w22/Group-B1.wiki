# Deployment
Both the frontend and the backend are automatically deployed from the `main` branch to their corresponding Heroku apps (`use-zoomie-roomies` for frontend and `zoomie-roomies` for backend). This is done via Travis CI (see the `.travis.yml` file at https://github.com/cs130-w22/Group-B1/blob/main/.travis.yml)

You can use the frontend at https://use-zoomie-roomies.herokuapp.com/. You can interact with the backend at https://zoomie-roomies.herokuapp.com/.

For running the apps locally, please refer to the README's inside the `backend` and the `frontend/react` folders. The instructions generally just involve `npm install` followed by `npm run start`. 

# Usage Guide

From the home page (https://use-zoomie-roomies.herokuapp.com/), you are given the option to either login and signup.

At the signup page (https://use-zoomie-roomies.herokuapp.com/signup), you will be prompted for your username, password, first name, last name, email, and area. When you sign up, the fields for your bio and additional info will be pre-populated for you with placeholder values. You can edit this later.

Once you finish signing up, you will directed to the login page (https://use-zoomie-roomies.herokuapp.com/login), where you will be prompted for your username and password.

Once you login, you will be directed to the roommate search page (https://use-zoomie-roomies.herokuapp.com/search). Here, you will see three tabs: "Recommended," "List," and "All Roommates." The "Recommended" tab will show profiles that have been recommended to you by our backend recommendation system. The "List" tab will show profiles that you have added to save for later. The "All Roommates" tab will show all the roommate profiles in the entire app, along with a form that you can use to filter down the search. You can search based on first name, last name, email, and area. 

Inside the search page, you can also click "Edit Profile" which will open a modal. From there, you can edit your first name, last name, email, area, bio, additional info, personality tags, and hobby tags. For the personality and hobby tags, only certain values are accepted, and you will see those values as suggestions when you begin to type in values. Once you click "Save," you will be able to see your profile changes reflected after you refresh the search page. 
