## Feature: Contacts - View

### Summary
The "Contacts - View - Internal" feature provides authenticated users with a contacts grid to efficiently locate contact information.

### Story
**As an** authenticated user with the `cas_admin` or `cas_analyst` role,  
**I want to** view a contacts grid with a filterable and searchable list of contacts,  
**So that** I can easily find contact information.

### Expected Results
- Clicking "Contacts" dashboard tile directs to the [Internal Contacts grid](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7854-90&t=BzpzehtiXCvsBSWE-4).
- The grid includes functionality for filtering and searching through the list.
- The grid has actions: "View Details"

## Feature: Contacts - View

### Summary
The "Contacts - View" feature allows authenticated users to view existing contact information. 

### Story
**As an** authorized user with the `cas_admin` or `cas_analyst` role,  
**I want to** view the details of an existing contact,  
**So that** I can review the contact information.

### Expected Results
- Users can view a contact via the [Contacts grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-contacts---view---external).
- Clicking "View Details" directs to the form in read-mode.
- The form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7817-6&t=i4vDacOUQzX8ejvl-4).

## Feature: Facilities - View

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


## Feature: Facilities - Facility - View

### Summary
The "Facilities - Facility - View" feature allows industry users to view detailed information about a specific facility.

### Story
**As an** authorized user with the `industry_user` or `industry_user_admin` role,  
**I want to** view detailed information about a specific facility,  
**So that** I can review the facility information.

### Expected Results
- Users can view a facility via the [External Facilities grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-facilities---view---external).
- Clicking "View Details" directs to the form in read-mode.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7817-494&t=i4vDacOUQzX8ejvl-4)

## Feature: Operations - View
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
**So that** I can review operation information.

### Expected Results
- Users can view an operation via the [External Operations grid](https://github.com/bcgov/cas-registration/wiki/Administration#feature-operations---view---external)
- Clicking "View Details" directs to the form in read-mode.
- Form displays as [designed](https://www.figma.com/design/LsDmLDCdnJqI8UahyqvOD8/BCIERS-Designs?node-id=7763-4336&t=i4vDacOUQzX8ejvl-4)
