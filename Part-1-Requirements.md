# Multiple React components ( at least three reusable React components, excluding the top-level App component).

1. Mealpicker.jsx: renders photo-selection
2. Mealpreview.jsx: displays selected image and caption
3. CompanionSelector.jsx: renders casual, strict, and pro choices
4. SampleResults.jsx: displays sample food, calories, and suggestions
5. Navbar.jsx
6. Footer.jsx


# Component composition

App.jsx (start line 54) arranges MealPicker and MealPreview in the left Bootstrap column, and CompanionSelector and SampleResults in the right column. 

MealPicker → App → MealPreview
App passes its selectPhoto function to MealPicker through the onSelectPhoto prop. When the user selects a photo, that function updates App’s mealImage state. App then passes mealImage to MealPreview through its image prop, updating the preview.

CompanionSelector → App → SampleResults
App passes companion and setCompanion to CompanionSelector. Selecting a style updates the shared state. SampleResults receives that same companion value and displays the corresponding suggestion.

App’s button → SampleResults
Clicking Show sample results sets App’s showResults state to true. App passes that value through SampleResults’ visible prop, revealing the results.

SignIn.jsx(start line 49) combines LoginForm and CreateAccountForm by composing both their inputs with the shared FormField component.

# State Management

In App.jsx (line 13), we define three state values

SignIn.jsx (line 11), stores login/password and when Enter is clicked, updates the stored credentials. Because the original inputs receive their values from React state, they automatically display the new login and password.



# Routing/navigation within the SPA (if appropriate) NA
# Responsive layout using Bootstrap