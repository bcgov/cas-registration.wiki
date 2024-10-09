## Feature: Registration - Access

### Summary
The "Registration- Access" feature allows authorized users to enter the Registration section of the BCIERS application.

### Story
**As an** authenticated user with role `industry_user`, `industry_user_admin`,  
**I want to** access the Registration section via a BCIERS dashboard tile,  
**So that** I can manage registration tasks related to registration of operations.


### Expected Results
- From BCIERS dashboard, clicking the "Registration" tile, or links in the tile, directs to the Registration application.


## Feature: Register Operation - Operation Information

### Summary
The "Register Operation - Operation Information" feature allows authenticated users to manage operation selection, or operation input information for the process of registering an operation.


### Story
**As an** authenticated user with role `industry_user`, `industry_user_admin` on the "Operation Information" page of the registration form,  
**I want to** see a dropdown that displays existing operations that have not yet been registered,  
**So that** I can select an operation for registration.

**As a** user who has selected an operation from the dropdown,  
**I want to** see the operation information for the selected operation,  
**So that** I can review and edit the operation details for the selected operation to be registered.

**As a** user who has NOT selected an operation from the dropdown,
**I want to** enter operation information in the operation information form,  
**So that** I can fill in the operation details for a new operation to be registered.

### Expected Results
- Users can select, or input operation information.
- Operation information form has required fields, distinguished by an appended "*" character.
- Field `The purpose of this registration is to register as a:` conditionally triggers required field `Regulated Product Name(s)*` based on value NOT in: "Electricity Import Operation": "Potential Reporting Operation"
- Clicking "Save and Continue", without completing the required fields, triggers form validation errors.
- Clicking "Save and Continue", with completed required fields, saves information and directs user to feature "Register Operation - Facility Information"


## Feature: Register Operation - Facility Information

### Summary


### Story
**As an** ,  
**I want to** ,  
**So that** .


### Expected Results


## Feature: Register Operation - Operation Representative

### Summary


### Story
**As an** ,  
**I want to** ,  
**So that** .


### Expected Results


## Feature: Register Operation - Submission

### Summary


### Story
**As an** ,  
**I want to** ,  
**So that** .


### Expected Results


TBD:
- Operation Information\Opted-in Operation
- Registration Purpose\Electricity Import Operation
