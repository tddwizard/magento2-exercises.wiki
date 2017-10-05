## You will learn

- writing tests for the database layer (repositories, collections)
- writing testable abstractions

# Exercise 1: Repository

For this exercise we continue working on the contacts module from [[Exercise 2|Integration Test: Controllers]]. If you did not complete that, you can also start with the module skeleton by cloning https://github.com/tddwizard/magento2-exercise-contact.git into app/code/TddWizard/ExerciseContact.

The generated code from [Mage2Gen](https://mage2gen.com/) already contains a repository for the `Inquiry` model and we don't usually want to write tests for generated code. But for further development, the module will need a new method in the repository, `getByEmail`