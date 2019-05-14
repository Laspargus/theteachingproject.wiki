* **Scenario: Student wants to complete a step**

  - As a student
  - I want to be able to complete a step anonymously
  - Because I want that the average level of the class can be calculated
  - Given that I am on class#show
  - And that I check a step
  - Then the step is marked as completed
  - And I can uncheck it if I want

* **Scenario: Student can see the progression of the class**
  
  - As a student
  - I want to see the progression of the class
  - Because I want to compare my level with the average level of all students
  - Given I am on class#show
  - Then I can see the progression of the class in next to my own progression (two progression bars in percent or fraction)

* **Scenario: Teacher can see the progression of the class**

  - As a teacher
  - I want to see the progression of the class
  - Because I want to know the average level of my students
  - Given I am on class#show
  - Then I can see the progression of the class (one progression bar in percent or fraction)
