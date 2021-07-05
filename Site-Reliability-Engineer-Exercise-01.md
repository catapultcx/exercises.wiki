## Are you a Site Reliability Engineer? Do you like practical challenges? If you complete this exercise we'd love to interview you!

Hi there. 

We are Catapult a UK based software engineering consultancy that has clients in various sectors including the [UK Government](https://www.gov.uk). When developing services for GOV.UK we must follow their standards and styles and you can learn more about these in their [service manual](https://www.gov.uk/service-manual). When building services we use two main technologies on the governments approved list namely [ExpressJS](https://expressjs.com) and [Spring Boot](https://spring.io/projects/spring-boot).

At Catapult we like to assess candidates by giving them a practical scenario similar to what some real work might look like. We prefer this over exams and we don't believe in asking complex hypothetical questions that only google knows the answer to :-).

Any new developer joining the Catapult team is required to follow these standards when building software. This is an exercise that aims to test the your capability to follow these standards, along with your general development capabilities. You will be tested on your abilities to develop within an existing codebase by writing code to deliver features and tests to fulfil a set of requirements documented below. 

At Catapult we follow agile working practices and key to this is defining requirements as user stories. For these exercises we have made up the "Department for Acme" and the requirements are written with them as the customer, we expect you to develop your solution as if it were for a real customer. We follow TDD so at the end your code should be production ready.

## Exercise Overview - Fictitious Department for Acme 

The Department for Acme is a (fictitious :-)) GOV.UK department that have engaged Catapult as their digital partner. Catapult have been been transforming what they do into a set of online services that customers can use directly. We have already created an alpha of "Animals Service" that allows users to register their pets online. User feedback has identified some additional requirements for this service that will need to be implemented by the product team. 

There are two existing codebases that you should extend to complete the exercise that can be found on GitHub here:

* https://github.com/catapultcx/animals-ui - is a NodeJS express UI using the GOV.UK design system
* https://github.com/catapultcx/animals-api - is a Java Spring Boot API for managing animals data that the UI calls

The UI and the API work together to deliver a service that users can use. Currently the animals service has a "cats" capability which allows users to add and view a list of cats. The UI has some screens to view and create cats, and the API has endpoints to save and retrieve this data.

## Instructions 
You are expected to have a basic programming skills and should able to work with an existing codebase that is documented and has tests even if you are not familiar with the language. 

You should start by [forking](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) these two repositories and getting them running on the dev machine. Further instructions can be found in the README files in each repository. Read the requirements in the next section and then write code to deliver them. Following these guidelines:

Extend the existing UI and API codebases to deliver the requirements, create any new repos if necessary
The projects have tests which will need to be updated for any new new screens or endpoints. Ensure the coverage remains at ~100% and add new tests for new features that you develop
Review what's in place for the "cats" feature and if appropriate copy this pattern to implement the requirements
Keep the README updated with any new details or commands so another developer has all the info they need to work on the project 
Commit and push your code as you go not one big commit at the end - commit regularly we expect to see multiple commits
When finished send [pull requests](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) with your completed work.

## Requirements 
The "Animals" Service is used for citizens to register their animals and currently supports "cats". It's going to be be extended by the product team to store other animals but before that we need to understand how reliable the service is.

### 1 - Run services together with docker-compose

As an SRE for animals, I want to be able to run the UI and API together, so that I can run and test the service.

Acceptance criteria:

1. Must use docker-compose 
2. Must include the API and UI
3. Must read in environment variables

### 2 - Profile service performance

As an SRE for animals, I want to profile service performance based upon key SLIs, so that I can identify areas for improvement and provide a reliable service. 

Service metrics:

|SLI            | SLO     | SLA     |
|---------------|---------|----------
|TPS	        |  50	  | 20      |
|Error rate	|  0.01%  | 0.1%    |
|Response time	|  100 ms | 1000 ms |


Acceptance criteria:

1. Must create profile tests using a tool such as Gatling or JMeter
2. Must profile against the defined service metrics
3. Must profile the API
4. Must profile the UI
5. Must profile all endpoints relating to /cats 
