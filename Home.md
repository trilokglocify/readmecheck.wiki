# Developer Documentation for Consumer App

Here is the developer documentation for Consumer App:

### Requirements

    *  PHP : "^7.4"
    *  Laravel : "^8"
    *  Node : "14.15"
    *  Vue : "^3.2.22"
    *  MySQL
    *  Composer

### What repositories do we have and what are they used for?

- **UI-Consumer**
  
  This repo is in Vue.js (version 3) with vuex state management which is used for frontend, UX, and for sending Axios requests.

- **API-Consumer**
  
  This repo is in Laravel (version 8) which handles the backend requests such as validation, verification process, payment process, signup & login via third parties.

### How to set up a local development environment?

Clone both repositories (UI-Consumer and API-Consumer) in your local machine with the development branch.

- **With UI-Consumer**
  
  install the npm package
  
  ```
  npm install
  ```
  
  Start the app
  
  ```
  npm run serve
  ```

- **With API-Consumer**
  
  install the composer
  
  ```
  composer install
  ```
  
  start the app
  
  ```
  php artisan serve
  ```

### How to use/work with the Linux Dev Machine, how to work with setup.php?

- Install PuTTY on Ubuntu/windows

- Add server credentials, then login

- Give permission by using the below command
  
  ```
  sudo su -
  ```

- Go inside the private directory
  
  ```
  cd /var/www/vhosts/server/private
  ```

- Start deploying your server using the  **setup.php**  script
  
  ```
  php setup.php user_name branch_name //eg php setup.php manpreet CA-661
  ```

### Where are configurations made, such as database connection?

- **In UI-Consumer**
  
  - we have env files such as .env.production where we have stored the API URL and any third-party user checks

- **In API-Consumer**
  
  - Here we are using one main database which is used for storing basic data such as users, countries, verification and notifications.
  - We have another 10 databases which are used for storing property details.
    Database name's are like consumer_app_{0-10}, Here {0-10} are the last digit of prim_uid of accounts table.

- Create or duplicate .env.example file to generate .env file.

- The third-party keys and configurations settings are added in the .env file

- Generate a new Application Key
  
  ```
  php artisan key:generate
  ```

### How is the code structured?

The most important things about code structure in both frontend & backend in Consumer APP

- **For UI-Consumer**
  
  - The function and variables name should be camel case eg. consumerApp
  
  - For the static data we are using the constant.js file

- **For API-Consumer**
  
  - Same as UI-Consumer the variable name should be in camelCase eg. `$consumerApp = 'Tax App';`
  
  - Same as UI-Consumer the function name also same as camelCase eg. `public function consumerApp () {}`
  
  - The database column name should be snake_case eg. `consumer_app`
  
  - We are using rules for validations requests
  
  - For making code to abstractions, not concretions, we are using Repository pattern, please use the same
  
  - For email service, we are using event, listeners, and Notifications class with queue job
  
  - Same as email service, we also use the Notifications class for payment success.
  
  - For the static data or enum values we are using the Utill in the consumer app.
  
  - All the environment values are coming from config files
  
  - We are using traits and helper functions for removing the duplicates
  
  - For the language we are using Laravel default lang structured

### FlowChart: How does the system work (UI → Backend → Database)

```mermaid
classDiagram  
Frontend--> Backend: API request  
Frontend: HTML  
Frontend: CSS  
Frontend: Vue.js  
Backend: Laravel  
Backend-->Database: Query database
Database-->Backend: response  
Database: MySQL  
Backend-->Frontend: return response  
```

### Key features shortly explained: What they are good for and where do we find the codes:

1. **Verification Process**
   
   The verification process is used to verify the user account. We are verifying the account using two methods: 
   
   - By documents
     
     We are using `verifications.by-documents.send-sms` route to send sms and `verifications.by-documents.store` route to verify the account.
   
   - By bank
     
     We are using `verifications.by-bank.verify` route to initialize the process and redirect the user to the bank list page and the `verifications.by-bank.user` route to verify the account using the bank response.

2. **Payment Process**
   
   Users can use 3 payment gateways to add credits to their accounts:
   
   - Sofort
     
     We are using the `payment` route for redicting the payment screen and `payment.execute` route to credit the payment.
   
   - PayPal
     
     For Paypal payment, we are using the same routes as Sofort.
   
   - Stripe
     
     Pending...
   
   And for fino-free credit, we are using `payment.fino` route.

3. **ELSTER Validation & Submission**
   
   - ELSTER is the German Federal API to submit Tax. Validation is a call to that API to ask "Is my record valid for submission?" And submission is sending the tax file to the government.
   
   - We are using `properties.elster.validate` route to validate and `properties.elster.submit` route to submit the ELSTER.

4. **Login with SmartSteuer**
   
   - SmartSteuer is the Single Sign-On(SSO) using this our SmartSteuer Partner login our portal. This user uses https://grundsteuer-service.stage.smartsteuer.de/navigate-to-fino this URL to get logged in to our portal.
   
   - We are using `login.smartsteuer` route to verify the user and login into the portal

5. **YES Signup**
   
   - In YES we use YES Identity Service to get users verified data for Signup. Using YES we pre-fill the registration form. The User Signup using YES is marked as verified. 
   
   - We are using `yes.connect` to signup and `yes.user-info` routes to fetch the user data using YES.

6. **Skendata Integration**
   
   - We use Skendata to fetch the Property District detail using Skendata API.
   
   - We are using `properties.skendata-fulfillment` and `properties.save-fulfillment` routes to fetch and save the detail.

### Database Schema and Open API

- We have Database Schema in DBML Format ([dbml.org]([DBML - Database Markup Language | DBML](https://www.dbml.org/home/))) in api-consumer-repository under "docs/db-schema.dbml"

- The OpenAPI Documentation of the Backend in api-consumer-repository under "docs/backend-openapi.yml"
