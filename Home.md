# Developer Documentation for Consumer App

Here is the developer documentation for Consumer App:

#### What repositories do we have and what are they used for?

- **UI-Consumer**
  
  - This repo make in Vue.js with vuex state management which is used for frontend, UX and send for Axios request.

- **API-Consumer**
  
  - This repo handled the backend request such as validation, verification process, payment process, signup & login via third parties

#### How to setup a local development environment?

Clone the both repositories (UI-Consumer and API-Consumer) in our local machine with development branch.

- **with UI-Consumer**
  
  - install the npm package
    
    ```
    npm install
    ```
  
  - Start the app
    
    ```
    npm run serve
    ```

- **with API-Consumer**
  
  - install the composer
    
    ```
    composer install
    ```
  
  - start the app
    
    ```
    php artisan serve
    ```

#### How to use/work with the Linux Dev Machine, how to work with setup.php?

- Install PuTTY on Ubuntu/windows

- Add the credentials then login

- Open the command prompt of the server

- Give permission using the command
  
  ```
  sudo su -
  ```

- Go into the private directory
  
  ```
  cd /var/www/vhosts/server/private
  ```

- start your server using the setup.php
  
  ```
  php setup.php user_name branch_name //eg php setup.php manpreet CA-661
  ```

#### Where are configurations made, such as database connection?

- **In UI-Consumer**
  
  - we have env files such as .env.production where we have added the api url and any third party uses check

- **In API-Consumer**
  
  - Here we are using one main database which is related to table data such as users table
  
  - And another 10 database which have same structure

- The third party keys and configurations settings are added in .env file

- Generate a new Application Key
  
  ```
  php artisan key:generate
  ```

#### How is the code structured?

The most important things code structured both frontend & backend in Consumer APP

- **For UI-Consumer**
  
  - The function and variables name should be camel case eg. consumerApp
  
  - For the static data we are using constant.js file

- **For API-Consumer**
  
  - Same as UI-Consumer the variable name should be in camelCase eg. `$consumerApp = 'Tax App';`
  
  - Same as UI-Consumer the function name also same as camelCase eg. `public function consumerApp () {}`
  
  - The database column name should be snake_case eg. `consumer_app`
  
  - We are using rules for validations requests
  
  - For making code to abstractions, not concretions, so we are using Repository pattern, please use the same.
  
  - For email service we are using event, listeners and Notifications class with queue job
  
  - Same as email service, we also using Notifications class for payment success
  
  - For the static data or enum values we are using the Utill in consumer app
  
  - All the environment values get from config files
  
  - We are using traits and helper functions for removing the duplicates
  
  - For the language we are using Laravel default lang structured

#### FlowChart: How does the system work (UI → Backend → Database)

```mermaid
classDiagram  
Frontend--> Backend: API request  
Frontend: HTML  
Frontend: CSS  
Frontend: VueJS  
Backend: PHP/Laravel  
Backend-->Database: Query database
Database-->Backend: response  
Database: MySQL  
Backend-->Frontend: Send response  
```

#### Key features shortly explained: What they are good for and where do we find the codes:

1. **Verification Process**
   
   need to update

2. **Payment Process**
   
   need to update

3. **ELSTER Validation & Submission**
   
   need to update

4. **Login with SmartSteuer**
   
   - SmartSteuer is the Single Sign-On(SSO) using this our SmartSteuer Partner login our portal. In this user uses https://grundsteuer-service.stage.smartsteuer.de/navigate-to-fino this url to get logged in to our portal.
   
   - We are using `login.smartsteuer` route to verify user and login to the portal

5. **YES Signup**
   
   - In YES we use YES Identity Service to get users verified data for Signup. Using YES we pre-fill the registeration form. The User Signup using YES are marked as verified. 
   
   - We are using `yes.connect` to signup and `yes.user-info` to fetch the user data using YES.

6. **Skendata Integration**
   
   - We use Skendata to fetch the Property District detail using Skendata API.
   
   - We are using `properties.skendata-fulfillment` and `properties.save-fulfillment` to fetch and save the detail.
