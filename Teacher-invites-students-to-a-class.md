* **Scenario: Teacher invites students**
    - As a teacher
    - I want to invite students to a class
    - Because I want to choose my future attendees
    - Given I am on show#class
    - When I click on "add students"
    - Then I see a list of existing students
    - Then I can select some of them
    - And when I click on "Invite students to the class"
    - Then all the students are receiving an invitation
    - And all the invitation are set to "pending" status

* **Scenario: Teacher see who he has invited**
    - As a teacher
    - I want to check who I have invited to my class
    - Because I want to see who has accepted my invitation or not (status)
    - Given I am on show#class
    - When I click on "add students"
    - Then I see a list of invited students
    - And I can see who has accepted my invitation

* **Scenario: Teacher can cancel an invitation**
    - As a teacher
    - I want to be able to cancel an invitation
    - Because I may make a mistake and invite the wrong student
    - Given I am on show#class
    - When I click on "add students"
    - Then I see a list of invited students
    - When I click on the delete button
    - Then I see an alert "the invitation was successfully deleted"

* **Scenario: Student receives email**
    - As a student
    - I want to be informed that i have been added to a class
    - Because I can't guess it
    - Given I am added to a class
    - Then I receive an email saying that I have been added to the class
    - And when I click on "Join the class"
    - Then I have access to the show#class


* **Scenario: Student accepts the invitation** *
    - As a student
    - I want to join a class
    - Because I am interested by the subject
    - Given I have received an invitation email
    - When I click on "Join the class"
    - Then I am redirected to the show#class page
    - And I have access to the course