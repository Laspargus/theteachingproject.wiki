* **Scenario: Team can pilot heroku from slack**

    - As a Developper 
    - I want to be able to deploy & promote from Slack to Heroku  
    - Because I want to keep footprints of my commands
    - And I want to collect all of them in one place
    - Given I enter my command starting with "/h" (heroku) from a dedicated channel 
    - Then I can connect CI and other pipeline events to the channel
    - So I add a route between my pipeline and my channel using "/h route"
    - Then I receive a notification for any changes