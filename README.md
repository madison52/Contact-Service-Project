# Contact-Service-Project
# CS 320 Portfolio: Software Testing, Automation, and Quality Assurance

This repository holds my work from CS 320 at Southern New Hampshire University. It shows how I write unit tests that uncover errors, how I compare testing approaches against requirements, and how I choose testing strategies that fit a project.

## What's in this repository

- **ContactService/** has the Contact service from Project One: `Contact.java`, `ContactService.java`, `ContactTest.java`, and `ContactServiceTest.java`.
- **CS320_Project_Two_Report.docx** is my summary and reflections report from Project Two.

## About the Contact service

The Contact service is a back end feature written in Java and tested with JUnit 5. It stores contacts in memory with a HashMap, so there's no database and no user interface. A contact has a unique ID (10 characters at most, never null, never changeable), a first name and last name (10 characters at most), a phone number (exactly 10 digits), and an address (30 characters at most). The service can add contacts with a unique ID, delete them by ID, and update the name, phone, and address fields by ID.

Test coverage: [add the percentage from your Codio coverage run]

## Reflection

### How can I ensure that my code, program, or software is functional and secure?

For functionality, I write the tests from the requirements and then try to break my own code. Every rule in the Contact requirements got at least one test, and I focused on boundaries and bad input, like a 30 character address that should pass next to a 31 character one that should fail. I also test that a failed update leaves the stored data alone, and I run a coverage report to check that no requirement went untested. Coverage only proves lines ran, so the tests also have to check the right things.

For security, I treat all input as untrusted. The Contact constructor and setters reject null values, values that are too long, and phone numbers with anything but digits, and they fail right away with an exception. The contact ID has no setter, so nothing can change it after creation. I'd be careful about claiming more than that, though. Unit tests help with input validation, but real security work also needs things like security testing, dependency checks, and code review.

### How do I interpret user needs and incorporate them into a program?

I treat the requirements as the customer's voice. I read each sentence and turn it into something I can test. "Shall not be updatable" became a design choice, no setter for the ID, and a test that proves the ID stays the same after updates. When the wording isn't clear, I say so. The rubric called one updatable field "Number" in one place and `phone` in another, so I picked the name from the class requirements and noted it. On a real project I'd ask the customer before choosing, because a quiet assumption can turn into the wrong feature.

### How do I approach designing software?

I start with the requirements and keep each class focused on one job. In this project, Contact holds and validates its own data, and ContactService manages the collection. I put each rule in one place, so the constructor calls the same setters that updates use, and a rule can't drift out of sync. I pick the simplest structure that works, like a HashMap for fast lookups by ID. I also design for testing from the start. With no UI or database, each test builds a fresh service and runs on its own. What I'd do next is bring in integration testing and security testing, since this project only covered unit tests.
