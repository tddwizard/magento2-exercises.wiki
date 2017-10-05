These exercises cover tests on a controller level, that test a whole request/response cycle. They simulate a request and inspect the response and/or side effects.

## You will learn

- use the base controller test case
- use annotations for application state
- use data fixtures
- test ACL for backend controllers

# Excercise 1: Inspect Response Body

Check out the `2-1-contact` branch. It contains a module skeleton with one custom model `Inquiry`. We will write a custom contact form that saves the input in the `inquiry` table.

First, we need to display the form.

Write a custom controller `TddWizard\ExerciseContact\Controller\Form`. Start with a test case that extends `Magento\TestFramework\TestCase\AbstractController` and use `dispatch()` to call your controller (`exercise_contact/form`). Write at least one assertion to test if a form is displayed with `exercise_contact/save` as action.

# Excercise 2: Test Redirect Response

Now write the controller that handles the form, `TddWizard\ExerciseContact\Controller\Save`.

- Start by testing that the response is a redirect back to the form. 
- Then test if a success message "We received your inquiry and will contact you shortly" is saved in the session.

Take a look at the `assert...` methods from the `AbstractController` test base class, they will be useful.

Do not actually save anything yet, that's part of the next exercise.

# Excercise 3: Test DB Side Effects

# Excercise 4: Customer Session

# Exercise 5: Admin Controller and ACL