## Feature: Contacts - View - External

### Summary
The "Contacts - View - External" feature provides authenticated users with a contacts grid to efficiently locate and manage contact information.

### Story
**As an** authenticated user with the `industry_user` or `industry_user_admin` role,  
**I want to** view a contacts grid with a filterable and searchable list of contacts,  
**So that** I can easily find and manage contact information.

### Expected Results
- Clicking "Contacts" dashboard tile directs to the [External Contacts grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7763-4553&t=BzpzehtiXCvsBSWE-4).
- The grid includes functionality for filtering and searching through the list.
- The grid has actions: "Add Contact"; "View Details"

## Feature: Contacts - View - Internal

### Summary
The "Contacts - View - Internal" feature provides authenticated users with a contacts grid to efficiently locate and manage contact information.

### Story
**As an** authenticated user with the `cas_admin` or `cas_analyst` role,  
**I want to** view a contacts grid with a filterable and searchable list of contacts,  
**So that** I can easily find contact information.

### Expected Results
- Clicking "Contacts" dashboard tile directs to the [Internal Contacts grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7854-90&t=BzpzehtiXCvsBSWE-4).
- The grid includes functionality for filtering and searching through the list.
- The grid has actions: "View Details"

## Feature: Contacts - Add

### Summary
The "Contacts - Add" feature allows authenticated users to manage contacts for the BCIERS system. The feature includes adding new contacts, pre-populating information for existing BCIERS users, and confirming successful contact additions.

### Story
**As an** authorized user with the `industry_user_admin` role,  
**I want to** add new contacts,  
**So that** I can efficiently manage the contact information associated with the system.

### Expected Results
- Users can add a new contact via the [External Contacts grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-contacts---view---external).
- Clicking "Add Contact" directs to the form in edit-mode for entering data.
- If the contact is a BCIERS user, their information is pre-populated in the form.
- After submitting the form, a confirmation message indicates that the contact has been successfully added.


## Feature: Contacts - View

### Summary
The "Contacts - View" feature allows authenticated users to view existing contact information. 

### Story
**As an** authorized user with the `industry_user` or `industry_user_admin` role,  
**I want to** view the details of an existing contact,  
**So that** I can review the contact information.

### Expected Results
- Users can view a contact via the [External Contacts grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-contacts---view---external).
- Clicking "View Details" directs to the form in read-mode.

## Feature: Contacts - Edit

### Summary
The "Contacts - Edit" feature allows authenticated users to edit existing contact information. This feature includes navigating to a contact's details page, switching to editing mode, and confirming successful updates.

### Story
**As an** authorized user with the `industry_user_admin` role,  
**I want to** edit the details of an existing contact,  
**So that** I can keep the contact information up-to-date.

### Expected Results
- Users can view a contact via the [External Contacts grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-contacts---view---external).
- Clicking "View Details" directs to the form in read-mode.
- Clicking "Edit" makes the form fields editable.
- After making changes, users can submit the updated information.
- A confirmation message is displayed, indicating that the contact has been successfully edited.

## Feature: Facilities - View - External

### Summary
The "Facilities - View - External" feature allows authenticated users to view the facilities associated with an operation. Users can sort and search facilities, and access detailed information for each facility.

### Story
**As an** authorized user with the `industry_user` or `industry_user_admin` role,  
**I want to** view the facilities of an operation,  
**So that** I can access detailed information about each facility and manage them effectively.

### Expected Results
- Users can view facilities via the [External Operations grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-operations---view---external)
- Clicking "View Facilities" directs to the [External Facilities grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7817-186&t=gPlMCffm6dxODiyZ-0).
- The grid includes functionality for filtering and searching through the list.
- The grid has actions: "Add Facility"; "View Details"


## Feature: Facilities - Add

### Summary
The "Facilities - Add" feature enables authenticated users to add new facilities by filling out the required information in the facility form.

### Story
**As an** authorized user with the `industry_user` or `industry_user_admin` role,  
**I want to** fill out and submit registration information for new facilities,  
**So that** I can add new facilities to the system.

### Expected Results
- Users can add a facility via the [External Facilities grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-facilities---view---external).
- Clicking "Add Facility" directs to the form in edit-mode for entering data.
- The form disp,ays as designed:
  - [SFO Facility Form](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/OBPS-App-Designs?node-id=8471-1763&t=M2WIeqIxVnQwNDxr-4)
  - [LFO Facility Form](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/OBPS-App-Designs?node-id=9731-1223&t=M2WIeqIxVnQwNDxr-4)


## Feature: Facilities - Facility - View

### Summary
The "Facilities - Facility - View" feature allows industry users to view detailed information about a specific facility by clicking on the "View Details" link from the Facilities grid.

### Story
**As an** authorized user with the `industry_user` or `industry_user_admin` role, 
**I want to** view detailed information about a specific facility,  
**So that** I can review the facility's information.

### Expected Results
- Users can view a facility via the [External Facilities grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-facilities---view---external).
- Clicking "View Details" directs to the form in read-mode.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7817-494&t=i4vDacOUQzX8ejvl-4)


## Feature: Facilities - Edit

### Summary
The "Facilities - Edit" feature allows authenticated users to modify details of their facilities. Users can navigate to a facility's details page, enter edit mode, and save their changes.

### Story
**As an** authorized user with the `industry_user` or `industry_user_admin` role,  
**I want to** edit the details of my facility,  
**So that** I can update facility information as needed.

### Expected Results
- Users can view a facility via the [External Facilities grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-facilities---view---external).
- Clicking "View Details" directs to the form in read-mode.
- Clicking "Edit" enables editing mode, making fields editable.
- Clicking "Submit" saves the changes and displays a confirmation message that the edits have been successfully made.

## Feature: Operations - View - External

### Summary
The "Operations - View - External" feature allows authenticated users to view the operations associated with an industry.

### Story
**As an** authorized user with the `industry_user` or `industry_user_admin` role,  
**I want to** view the operations associated with my operator,  
**So that** I can access detailed information about each operation and manage them effectively.

### Expected Results
- Clicking on the Operations tile from the dashboard directs users to the [External Operations grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7861-688&t=CVbIoidgkkfqc1l0-0).
- The grid includes functionality for filtering and searching through the list.
- The grid has action columns: "View Facilities" and "View Operation Information."

## Feature: Operations - View - Internal

### Summary
The "Operations - View - Internal" feature allows authenticated users to view the operations associated with an industry.

### Story
**As an** authorized user with the `cas_admin` or `cas_analyst` role,  
**I want to** view the operations,  
**So that** I can access detailed information about each operation.

### Expected Results
- Clicking on the "Operations" dashboard tile directs to the [Internal Operations grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7861-688&t=K2rDFmdmWLK3cRx2-0).
- The grid includes functionality for filtering and searching through the list.
- The grid has action columns: "View Facilities" and "View Operation Information."

## Feature: Operations - Operation - View

### Summary
The "Operations - Operation - View" feature allows industry users to view detailed information about a specific operation by clicking on the "View Details" link from the Operations grid.

### Story
**As an** authorized user with the `industry_user` or `industry_user_admin` role,  
**I want to** view detailed information about a specific operation,  
**So that** I can review and manage the operation's information effectively.

### Expected Results
- Users can view an operation via the [External Operations grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-operations---view---external)
- Clicking "View Details" directs to the form in read-mode.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7763-4336&t=i4vDacOUQzX8ejvl-4)

## Feature: Operator - Select

### Summary
The "Operator - Select an Operator" feature guides authenticated users through the process of selecting an operator within the system. This is a prerequisite to accessing and managing contact information for the operator.

### Story
**As an** authenticated user with the `industry_user_admin` role,  
**I want to** select an operator within the system,  
**So that** I can proceed to manage contacts and operations for the selected operator.

### Expected Results
- After clicking on the "Select Operator" button:
  - Users are guided through the process of selecting an operator.
  - The system updates to reflect the selected operator.
  - Users can now manage contacts and operations for the selected operator.


## Feature: Operator - View

### Summary
The "Operator - View" feature allows authenticated users to view and update their operator information. This includes the ability to edit existing details and provide new information as required during the registration process.

### Story
**As an** authorized user with the `industry_user` or `industry_user_admin` role,  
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

