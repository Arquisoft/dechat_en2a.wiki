# Attendees

* Yeray Galán López

* Luis Pastrana García

* Enrique José Rodríguez Martín

* Jose Manuel Estrada-Nora Muñoz

# Talking points

Current state of the application, latest work on setting up all the test frameworks and the finishing of the core functionality as well as some improvements to the style side of things.

# Resolutions

With one week left until the [Third review](https://github.com/Arquisoft/dechat_en2a/milestone/2) we have a few things to do, mainly:

* Acceptance Testing: in the form of cucumber e2e tests executed by protractor.

* Documentation: we need to bring the documentation up to date.



Both points develop as follows

## Acceptance testing

We should start by testing the UI aspects of the page since the behavior aspects (involving the services) needs a lot of thought into setting up a fake pod and forcing the login to have a controlled environment. Some ideas:
* Setting up our own POD server.
* Catching and faking the response to HTTP petitions

## Documentation

Each one of us has to fix/upgrade/extend his part of the documentation somehow:

* Introduction (Jose): update to match the new README

* Introduction and Goals (Álvaro & Luis): 

* Architecture constraints (Jose): Expand the conventions section with the code style and linting

* Context and Scope (Yeray & Enrique José): Deal with the "technical context" section (either complete or delete) and fix the diagrams (with legend) according to whatever labra tells us about splitting the system in two "boxes".

* Solution Strategy (Thomas): could be extended with the strategies adopted for the notifications and persistence structure of the messages.

* Building Block View (Álvaro): 

* Runtime View (Yeray): A few changes should be made to the diagram showing the final implementation, this was talked in person today so I'm not going to go into more detail.

* Deployment view (Luis): Even if for now we don't have the deployment system ready we should at least write a bit about Docker and its images while we work towards the third review.

* Crosscutting Concepts (Ángel): Some formatting errors found on the page with "===", probably an easy fix. Also there is indeed session handling (in the form of the login information stored in local storage), persistence is primary (probably the most important part of the project) and now that the testing frameworks are configured you can add that information to the "Testing" section as well as finishing the "Building" one.

* Architecture Decisions (Thomas & Jose): after discussing it today the table in this page probably would fit better in a section about "technologies used" so we should update some info and delete other to make it better fit the theme.

* Quality Requirements (Thomas): We went over the quality requirements in class and we concluded that our application meets all of them except for the "Availability" part. We should discuss further in the group chat if the best course of action is to drop that branch or acknowledge that we won't be able to implement it in the time we have left without breaking a lot of things.

* Risks and Technical Debt (Enrique José): There are formatting errors in the bullet points of the list. Also the introduction paragraph states that we are working with experimental technology/unfinished projects while the only one that meets that criteria is SOLID so that could be better placed in SOLIDs paragraph.

* Glossary (Everyone): Ángel started the original glossary but it is now everyone's responsibility to add here weird/new terms you come across while assembling the documentation or coding tests.



As a reminder the command to build the documentation is `ng run docs:prepare` and then `ng run docs:build`, remember to build it before merging to master and therefore avoid the situation next monday of not having the latest commits show up in the page.
This information will be added to individual issues so everyone can assign his own and follow up in there.