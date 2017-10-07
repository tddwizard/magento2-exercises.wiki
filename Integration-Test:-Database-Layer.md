## You will learn

- writing tests for the database layer
- writing testable abstractions

# Exercise 1: Custom Repository

For this exercise we continue working on the contacts module from [[Exercise 2|Integration Test: Controllers]]. If you did not complete that, you can also start with the module skeleton by cloning https://github.com/tddwizard/magento2-exercise-contact.git into app/code/TddWizard/ExerciseContact.

The generated code from [Mage2Gen](https://mage2gen.com/) already contains a repository for the `Inquiry` model and we don't usually want to write tests for generated code. In this case, the generated code had some issues and I already wrote a basic test for the repository while fixing these. The **fixture** for this test is just one inquiry model, created in `setUp()` and deleted in `tearDown()`.

For further development, the module will need a new method in the repository, `getByEmail($email)`, which returns an array of inquiries with the given email address.

Add a test to `InquiryRepositoryTest`, then implement `getByEmail()` as described.

When you are done, compare the test with the existing `testGetList()` test, which also tests filtering inquiries  by email. Which one is simpler? What does this mean for production code?

