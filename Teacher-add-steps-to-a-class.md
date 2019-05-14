* **Scenario: Teacher add a step when he creates a class**
    - As a teacher
    - I want to add steps to my class
    - Because I want to split the class in chapters
    - Given I am creating a class
    - When I give a title and a description and I click on "Create the class"
    - Then I am redirected to "/class/1/steps/new"
    - And I see a form with a text_field
    - When I enter a step name
    - And I click on "add this step"
    - Then I see an alert "The step was successfully added"
    - And I can repeat the process
    - When I click on "Confirm"
    - Then I am redirected to the show#class

* **Scenario: Teacher add a step when the class is already created** *
    - As a teacher
    - I want to add a step after creating my class
    - Because I may want to add new steps
    - Given I am on shpw#class
    - When I click on "Edit"
    - Then I see the edit view with the steps list
    - And I see a form with one text_field at the bottom of this list
    - When I enter a step name
    - And I click on "Add this step"
    - Then I see "The step was successfully created" notice.


* **Scenario: Teacher edit a step** *
* **Scenario: Teacher delete a step** *