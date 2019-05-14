**Scenario: Create question**

* As a student
* Given I am on a show#class
* I want to be able to create a question anonymously
* Because there is something I don't understand and I am ashamed
* Then I write my question in a text field
* And I click on the submit button
* And I see my question on the list of questions


**Scenario: Update question**

* As a student
* Given I am on a show#class
* And I have created a question
* I want to be able to update that question
* Because there is something I miswrote
* Then I click on the icon edit on my question card
* And the card become a text field
* Then I change the text
* And I click on the submit button
* And I see my question updated on the list of questions


**Scenario: Delete question as a student**

* As a student
* Given I am on a show#class
* And I have created a question
* I want to be able to delete that question
* Because of multiple reasons (already exist, already answered...)
* Then I click on the icon delete on my question card
* And I see my question deleted from the list of questions


**Scenario: Delete question as a teacher**

* As a teacher
* Given I am on a show#class
* I want to be able to delete question
* Because of multiple reasons (irrelevant, answered...)
* Then I click on the icon delete of the question card
* And I see the question deleted from the list of questions
