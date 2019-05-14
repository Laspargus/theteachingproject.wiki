* **Scenario: Teacher creates a class**
    - As a teacher
    - I want to create a new class
    - Because I want to do a class
    - Given I am on the dashboard
    - When I click on "Create new class"
    - Then I'm redirected to the new#class form
    - And I can create a class with a title and a description
    - When I click on "Create the product"
    - Then I am redirected on the class_show
    - And I see "The class was successfully created" notice.

* **Scenario: Teacher edits a class**
    - As a teacher
    - I want to edit a class
    - Because I have to edit the infos
    - Given I am on the show#class
    - When I click on "Edit the class"
    - Then I'm redirected to the edit#class form
    - And I can edit the title and the description
    - When I click on "Confirm modifications"
    - Then I am redirected on the class_show
    - And I see "The class was successfully edited" notice.

* **Scenario: Teacher deletes a class**
    - As a teacher
    - I want to delete a class
    - Because the class is finished
    - Given I am on the edit#class
    - When I click on "Delete the class"
    - Then I'm redirected to the index#class
    - And I see "The class was successfully deleted" notice.
    - And the steps of the class are deleted
    - And the corresponding relations