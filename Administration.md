# My Operator

# Operations

# Contacts

A "Contact" is a generic term for a person who works for an operator. They may or may not be a BCIERS user. A contact can be assigned zero-to-many roles within BCIERS across modules. A contact can be soft-deleted from BCIERS (for example, if they no longer work for the operator) but before deletion, they must be unassigned from all places where they have been assigned a role. This could mean that another contact needs to be assigned as their replacement.

## Registration

* Operation Representative - assigned at the operation level. An operation must have at least 1 assigned Operation Representative, but can have multiple assigned at the same time

## Reporting

* Person Responsible for Reporting - assigned for each emissions report (per operation, per reporting year)

## COAM

* Primary Account Representative
* Secondary Account Representative

# User Access Requests

* lists all external users associated with the relevant operator
* users with the app role of "industry_admin" can manage user access levels, including declining an access request (so that the requestor has no permissions for the operator at all), assigning the role of "reporter" (has access to everything except User Access Requests), or the role of "admin" (has access to everything)
* note that the roles assigned to a user are entirely separate from the roles assigned to a contact