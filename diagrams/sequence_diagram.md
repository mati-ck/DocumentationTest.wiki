# Activity diagram

## Summary

_A class diagram is a layer of abstraction that allows you to organize the understanding of dependencies between objects and understand business concepts._

## Detailed Overview

### Benefits of designing a class diagram

* It will help to establish the correct understanding of design concepts
* It will help develop abstractions and design generalities
* It will help to design a good-quality database structure
* It will help to establish a common language and terminology with business.
* It will help to visualize dependencies between classes.

Think of classes as data forms and their behaviors.
This is not a database structure.

## Example

::: mermaid
sequenceDiagram
    actor User
    User->>B2C: Open invitation link
    alt want to create an account
        B2C->>+RegistrationPage: Open registration form
        RegistrationPage-->>User: Verification code sent via email
        User->>RegistrationPage: Enter verification code
        User->>RegistrationPage: Enter user details and password
        User->>RegistrationPage: Confirm form
        RegistrationPage-->>-B2C: User confirmd
    else want to log in via the local account
        User->>+B2C: Enter login
        User->>B2C: Enter password
        B2C-->>-B2C: User confirmed
    else want to log in via SSO
        B2C->>+SSO: Open login form
        User->>SSO: Enter login
        User->>SSO: Enter password
        SSO-->>-B2C: User confirmed
    end
    activate B2C
    B2C->>+API: Get or join tentant
    deactivate B2C
    API->>API: Verify that invitation exist
    API-->>B2C: Get group
    B2C->>API: 
    API-->>B2C: Get members of this group
    B2C->>API: 
    API->>API: Is there a user in the members
    alt User is a member
        API-->>B2C: User data
    else User is not a member
        API-->>B2C: Assig user to group
        B2C->>API: 
        API->>API: Create user profile
        API->>API: Accept all invitations from the organization
        API-->>-B2C: User data
    end
    activate B2C
    B2C-->>User: Success
    deactivate B2C
:::

