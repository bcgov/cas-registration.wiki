## Feature: Add Contact

### Summary
The "Add Contact" feature allows authenticated users with the `industry-user-admin` role to manage contacts for an operator. The feature includes adding new contacts, pre-populating information for existing BCIERS users, and confirming successful contact additions.

### Story
**As an** authenticated user with the `industry-user-admin` role,  
**I want to** manage and add new contacts for my operator,  
**So that** I can efficiently handle and update the contact information associated with my operations.


### Expected Results
- The user can add a new contact via the "Contacts" table.
- Upon clicking "add a new contact," a form opens for entering the contact details.
- If the operation representative is a BCIERS user, their information is pre-populated in the form.
- After submitting the form, a confirmation message indicates that the contact has been successfully added.


## Feature: Select an Operator

### Summary
The "Select an Operator" feature guides new users through the process of selecting an operator within the administration dashboard. This ensures that users have correctly identified their operator so they can request access or proceed with other manage operator-related tasks.

### Story
**As a** user without access to my operator,  
**I want** to select my operator,  
**So that** I can proceed with requesting access or admin rights to manage operator-related tasks.

### Expected Results
  
- **Selecting an Operator Link:**
  - The user is successfully redirected to the operator selection page and can choose an operator from the dropdown.

- **Confirmation Process:**
  - The user receives a prompt to confirm their selected operator.
  - If the operator is confirmed, the user is redirected to the access request page.

- **Requesting Access:**
  - The user can request access or admin rights.
  - Upon submitting the request, the user sees a confirmation message, verifying that the request has been processed.

## Feature: My Operator

### Summary
The "My Operator" feature allows authenticated external users with the roles of `industry-user` or `industry-user-admin` to view and update their operator information. This includes the ability to edit existing details and provide new information as required during the registration process.

### Story
**As an** authenticated user with the `industry-user` or `industry-user-admin` role,  
**I want to** view and update my operator's information,  
**So that** I can ensure that all operator details are accurate and complete.

### Expected Results
- **My Operator Page Access:**
  - The user with approved access to operator is successfully navigated to the "My Operator" page upon clicking the "My Operator" tile.

- **Editing Mode:**
  - The user can enter editing mode by clicking the "Edit" button, enabling them to update operator details.

- **Dynamic Form Fields:**
  - Relevant form fields appear based on the user's selections:
    - Partnership-related fields appear when a partnership type is selected.
    - Parent company fields appear when the user indicates the operator has parent companies.
    - The appropriate field for CRA Business Number or Tax ID Number appears based on the parent company's registration status.

