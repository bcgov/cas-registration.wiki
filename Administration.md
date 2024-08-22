## Feature: Contacts - Add

### Summary
The "Contacts - Add" feature allows authenticated users with to manage contacts for an operator. The feature includes adding new contacts, pre-populating information for existing BCIERS users, and confirming successful contact additions.

### Story
**As an** authorized user with the `industry_user_admin` role,  
**I want to** manage and add new contacts for my operator,  
**So that** I can efficiently handle and update the contact information associated with my operations.


### Expected Results
- The user can add a new contact via the "Contacts" table.
- Upon clicking "add a new contact," a form opens for entering the contact details.
- If the operation representative is a BCIERS user, their information is pre-populated in the form.
- After submitting the form, a confirmation message indicates that the contact has been successfully added.

## Feature: Contacts - Edit

### Summary
The "Contacts - Edit" feature allows authenticated users to edit existing contact information associated with their operator. This feature includes navigating to a contact's details page, switching to editing mode, and confirming successful updates.

### Story
**As an** authorized user with the `industry_user_admin` role,  
**I want to** edit the details of an existing contact,  
**So that** I can keep the contact information up-to-date for my operator.

### Expected Results
- The user can view contact details by clicking on a contact row in the "Contacts" table.
- The user can click "edit" on the contact's details page, which makes the fields editable.
- After making changes, the user can submit the updated information.
- A confirmation message is displayed, indicating that the contact has been successfully edited.

## Feature: Contacts - View - External

### Summary
The "Contacts - View - External" feature provides authenticated users with a contacts grid to efficiently locate and manage contact information.

### Story
**As a** authenticated user with the `industry_user` or `industry_user_admin` role,  
**I want to** view a contacts page with a filterable and searchable list of contacts,  
**So that** I can easily find and manage contact information.

### Expected Results
- After clicking on the contacts tile, the user is directed to the [External Contacts grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7763-4553&t=BzpzehtiXCvsBSWE-4)
- The grid includes functionality for filtering and searching through the list.

## Feature: Contacts - View - Internal

### Summary
The "Contacts - View - External" feature provides authenticated users with a contacts grid to efficiently locate and manage contact information.

### Story
**As a** authenticated user with the `cas_admin` or `cas_analyst` role,  
**I want to** view a contacts page with a filterable and searchable list of contacts,  
**So that** I can easily find and manage contact information.

### Expected Results
- After clicking on the contacts tile, the user is directed to the 
[Internal Contacts grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7854-90&t=BzpzehtiXCvsBSWE-4).
- The grid includes functionality for filtering and searching through the list.

## Feature: Facilities - Add

### Summary
The "Facilities - Add" feature enables authenticated users to add new facilities by filling out the required information in the facility form.

### Story
**As an** authorized user with the `industry_user`or `industry_user_admin` role,   
**I want to** fill out and submit registration information for new facilities,  
**So that** I can add new facilities to the system.

### Expected Results
- When on the facilities grid, clicking the "Add Facility" button directs the user to the form for adding a new facility.
- The form presented to the user will follow the design specifications as shown in the provided Figma links:
  - [SFO Facility Form](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/OBPS-App-Designs?node-id=8471-1763&t=M2WIeqIxVnQwNDxr-4)
  - [LFO Facility Form](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/OBPS-App-Designs?node-id=9731-1223&t=M2WIeqIxVnQwNDxr-4)

## Feature: Facilities - Edit

### Summary
The "Facilities - Edit" feature allows authenticated users to modify details of their facilities. Users can navigate to a facility's details page, enter edit mode, and save their changes.

### Story
**As an** authorized user with the `industry_user`or `industry_user_admin` role, 
**I want to** edit the details of my facility,  
**So that** I can update facility information as needed.

### Expected Results
- When on the facility page, users can click "View Details" for each facility row to navigate to the facility's details page.
- On the facility details page, clicking "Edit" will enable editing mode, making fields editable.
- After making changes in editing mode, clicking "Submit" will save the changes and display a confirmation message that the edits have been successfully made.


## Feature: Facilities - View - External

### Summary
The "Facilities - View - External" feature allows authenticated users to view the facilities associated with an operation. Users can sort and search facilities, and access detailed information for each facility.

### Story
**As an** authorized user with the `industry_user`or `industry_user_admin` role,    
**I want to** view the facilities of an operation,  
**So that** I can access detailed information about each facility and manage them effectively.

### Expected Results
- When clicking on the Facilities link from the [Operations grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-operations---view---external), the user is directed to the [External Facilities grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7817-186&t=gPlMCffm6dxODiyZ-0)
- The grid includes functionality for filtering and searching through the list.

## Feature: Facilities - Facility - Details

### Summary
The "Facilities - Facility - Details" feature allows industry users to view detailed information about a specific facility by clicking on the "View Details" link from the Facilities grid.

### Story
**As an** authenticated industry user,    
**I want to** view detailed information about a specific facility,  
**So that** I can review and manage the facility's information.

### Expected Results
- When the user clicks on the "View Details" link of a facility in the Facilities grid:
  - The user is redirected to the Facility Information page.
  - The Facility Information page displays detailed information about the selected facility as per the design specifications.


## Feature: Operations - View - External

### Summary
The "Operations - View - External" feature allows authenticated users to view the operations associated with an industry. 

### Story
**As an** authorized user with the `industry_user` or `industry_user_admin` role,    
**I want to** view the operations associated with my operator,  
**So that** I can access detailed information about each operation and manage them effectively.

### Expected Results
- When clicking on the Operations tile from the dashboard, the user is directed to the [External Operations grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7861-688&t=CVbIoidgkkfqc1l0-0)
- The grid includes functionality for filtering and searching through the list.
- The grid has action columns: "View Facilities" and "View Operation Information"

## Feature: Operations - Operation Information - View

### Summary
The "Operations - Operation Information - View" feature allows industry users to view detailed information about a specific operation by clicking on the "View Details" link from the Operations grid.

### Story
**As an** authenticated industry user,  
**I want to** view detailed information about a specific operation,  
**So that** I can review and manage the operation's information effectively.

### Expected Results
- When the user clicks on the "View Details" link of an operation in the Operations grid:
  - The user is redirected to the Operation Details page.
  - The Operation Details page displays detailed information about the selected operation as shown in the prototype.


## Feature: Operations - View - Internal

### Summary
The "Operations - View - Internal" feature allows authenticated users to view the operations associated with an industry.

### Story
**As an** authorized user with the `cas_admin` or `cas_analyst` role,    
**I want to** view the operations,  
**So that** I can access detailed information about each operation.

### Expected Results
- When clicking on the Operations tile from the dashboard, the user is directed to the [Internal Operations grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7861-688&t=K2rDFmdmWLK3cRx2-0)
- The grid includes functionality for filtering and searching through the list.
- The grid has action columns: "View Facilities" and "View Operation Information"


## Feature: Operator - Select an Operator

### Summary
The "Operator - Select an Operator" feature guides authenticated users through the process of selecting an operator within the administration dashboard. This ensures that users have correctly identified their operator so they can request access or proceed with other manage operator-related tasks.

### Story
**As a** authenticated user with the `industry_user` without access to my operator,  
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

## Feature: Operator - My Operator

### Summary
The "Operator - My Operator" feature allows authenticated external users with the roles of `industry_user` or `industry_user_admin` to view and update their operator information. This includes the ability to edit existing details and provide new information as required during the registration process.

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

