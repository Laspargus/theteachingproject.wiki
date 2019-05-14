* **Scenario: Teacher invites students to a class**
    - As a teacher
    - I want to invite students to a class
    - Because I want to choose my future attendees
    - Given I am on show#class
    - When I click on "add students"
    - Then I see a form where I have to enter an email
    - And when I enter an email
    - Then the app sends an invitation through an email
    - Then I am not redirected and I can add several emails in a row
    - And I can click on "Quit" when i am done
    - Then the form disappear.

* **Scenario: Student receive email**
    - As a student
    - I want to be informed that i have been added to a class
    - Because I can't guess it
    - Given I am added to a class
    - Then I receive an email saying that I have been added to the class
    - And when I click on "Join the class"
    - Then I have access to the show#class