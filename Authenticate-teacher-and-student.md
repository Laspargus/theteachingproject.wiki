Feature: Sign up, Sign in, Sign out

  In order to use theteachingproject,
  As a teacher / student,
  I want to be able to register
  
* **Scenario: Sign up from any page**

  - Given I am not currently logged in
  - Wherever I am
  - Then I should see "Sign Up" (button in the navbar)
  - And I press "Sign up"
  - Then I should be on the Sign up page

* **Scenario: Sign up from sign in page**
  - Given I am not currently logged in
  - When I am on the sign in page
  - Then I should see "Sign Up" (button/link)
  - And I press "Sign up"
  - Then I should be on the Sign up page

* **Scenario: Sign up from sign up page**

  - Given I am not currently logged in
  - When I am on the signup page
  - Then I should see "Sign Up"(title)
  - And I fill in "Email (required)" with "mickey@monkees.com"
  - And I fill in "Password (required)" with "password"
  - And I fill in "Password confirmation (required)" with "password"
  - And I press "Register"
  - Then I should be on the index page
  - And I should see "Welcome to thebikerproject" (or not)

* **Scenario: Wrong email**
 ...
  - And I fill in "Email (required)" with Wrong email
  - And I fill in "Password (required)" with "password"
  - And I fill in "Password confirmation (required)" with "password"
  - And I press "Register"
  - Then I should be render on the same page with password and confirmation password fields empty
  - And I should see a message error "email not valid"
  - And I fill in "Email (required)" with "mickey@monkees.com"
   ...

* **Scenario: Email already taken**
...
  - And I fill in "Email (required)" with Wrong email
  - And I fill in "Password (required)" with "password"
  - And I fill in "Password confirmation (required)" with "password"
  - And I press "Register"
  - Then I should be render on the same page with password and confirmation password fields empty
  - And I should see a message error "email already taken"
  - And I fill in "Email (required)" with "mickey@monkees.com"
 ...

* **Scenario: Wrong password (format)**
 ...
  - And I fill in "Password (required)" with wrong password format
  - And I fill in "Password confirmation (required)" with "password"
  - And I press "Register"
  - Then I should be render on the same page with password and confirmation password fields empty
  - And I should see a message error "password must have at least 6 character" or "..."
  - And I fill in "Password (required)" with "password"
 ...

* **Scenario: Wrong password confirmation**
 ...
  - And I fill in "Password confirmation (required)" with Wrong password confirmation
  - And I press "Register"
  - Then I should be render on the same page with password and confirmation password fields empty
  - And I should see a message error "Wrong password confirmation"
  - And I fill in "Password (required)" with "password"
 ...


 * **Scenario: User/Admin Login**  

   - As a User/Administrator   
   - I want to log in  
   - Because I want to access the dashboard  
   - Given I know my username/password  
   - When I go on sign-in page  
  - And enter my email and password  
  - And click on "Login"  
  - Then I'm logged in  
  - And I see "You are now logged in." notice  
  - And I now have acces to the "Log out" button  

* **Scenario: User/Admin Forgot password**  

  - As a registered user/admin  
  - I want to log in  
  - Because I want to access content  
  - Given I forgot my username/password  
  - When I go on sign-in page  
  - And click on "Forgot password"  
  - And enter my email  
  - And click on "Yes I have forgotten my password"  
  - Then I should receive an email with a link to reset my password  

* **Scenario: User/Admin Logout**  

  - As a logged in User/Administrator  
  - I do not have acces to the "Log in" button  
  - And I want to log out  
  - Because I want to close my session  
  - Given I click on a "Log out" button on the navbar  
  - And I see "You are now logged out." notice  
  - Then i'm redirected to the items index as a random visitor  

 * **Scenario: User did not Sign up** 
 
   - As a visitor  
   - I cannot Log in  
  - Because I did not Sign up  
  - I want to be redirected to the Sign up page  
