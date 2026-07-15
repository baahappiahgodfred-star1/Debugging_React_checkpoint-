# React Debugging Checkpoint

## Application Used

For this checkpoint, I used my EventHub Algeria React application developed during previous projects.

## Tools Used

* React Developer Tools
* Chrome DevTools
* Visual Studio Code

## Debugging Process

### Issue 1: Registration Error

While testing the registration page, the application returned a 500 Internal Server Error.

Using the browser console and backend logs, I identified that the User model was exported incorrectly. This prevented the User.findOne() method from working.

Solution:

* Corrected the User model export.
* Restarted the server.
* Verified that registration worked correctly.

### Issue 2: Incorrect Component Import

The application failed to compile because some components could not be found.

Error:

Module not found: Can't resolve './pages/Home'

Solution:

* Corrected the import paths.
* Verified that all components rendered correctly.

### Issue 3: Missing API Configuration

The application generated an error because the API configuration file was missing.

Solution:

* Created an Axios API configuration file.
* Configured the backend API URL.
* Verified successful communication between frontend and backend.

### Issue 4: Authentication State Problem

The Add Event button was not displayed after login.

Using React Developer Tools, I inspected the component tree and checked the authentication state.

Solution:

* Fixed authentication state management.
* Verified that authenticated users could access protected features.

## React Developer Tools Usage

The React Developer Tools helped me:

* Inspect component hierarchy.
* Check props and state values.
* Monitor component rendering.
* Verify authentication state.
* Identify component-related issues.

## Verification

After debugging:

* User registration works correctly.
* User login works correctly.
* Components render without errors.
* API requests are successful.
* Protected functionality is accessible to authenticated users.

## Conclusion

This checkpoint helped me understand how React Developer Tools can be used to inspect components, analyze state and props, identify issues, and improve application stability. The debugging process allowed me to fix several frontend and backend integration problems and ensure the application functions correctly.

## Author
**Godfred APPIAH BAAH**