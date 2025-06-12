# Project Plan: CitadelCloud

**Description:** A simplified web hosting platform designed for developers, offering domain management and basic hosting features.


## Development Goals

- [ ] Configure tailwindcss-rails and apply basic styling to the application layout.
- [ ] Add validations to the Domain model: name (presence, uniqueness), plan (inclusion in a predefined list - e.g., 'basic', 'premium', 'enterprise').
- [ ] Customize the Domain views (index, show, new, edit) using Tailwind CSS classes for improved aesthetics and usability.
- [ ] In the DomainsController, ensure that only the logged-in user can create, edit, or delete domains associated with their account. Before actions will be necessary.
- [ ] Modify the Domain model and controller to include a 'deploy' action. This action will simulate deploying static files to the server (for demo purposes, just log a message).
- [ ] Add a 'user_id' foreign key to the Domain model and associate domains with users using Devise's current_user helper.
- [ ] Implement a dashboard view (accessible after login) that displays the user's domains and provides quick actions (e.g., deploy, view details).
- [ ] Implement role-based access control for administrative functions, (e.g., viewing all domains or creating different types of hosting plans). This part can be simplified by adding an `admin` boolean to the User model and checking for this flag in before_actions.
- [ ] Add a simple form for users to update their profile information (e.g., email, password) using Devise helpers and Tailwind CSS for styling.
