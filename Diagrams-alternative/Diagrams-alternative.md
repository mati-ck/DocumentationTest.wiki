# Diagrams

## Summary

_This section contains some examples of diagrams that can be used in project documentation._

## Diagrams

| Diagram type | Description |
 --- | ---
| [Activity diagram](#activity-diagram) | An activity diagram visually presents a series of actions or flow of control in a system similar to a flowchart or a data flow diagram |
| [Sequence diagram](#sequence-diagram) | A sequence diagram shows process interactions arranged in time sequence in the field of software engineering |
| [Class diagram](#class-diagram) | Class diagram is a graphical notation used to construct and visualize object oriented systems |
| [State machine diagram](#machine-state-diagram) | A state machine diagram models the behavior of a single object, specifying the sequence of events that an object goes through during its lifetime in response to events. |

## Class diagram

### Summary

_A class diagram is a layer of abstraction that allows you to organize the understanding of dependencies between objects and understand business concepts._

### Detailed Overview

#### Benefits of designing a class diagram

* It will help to establish the correct understanding of design concepts
* It will help develop abstractions and design generalities
* It will help to design a good-quality database structure
* It will help to establish a common language and terminology with business.
* It will help to visualize dependencies between classes.

Think of classes as data forms and their behaviors. 
This is not a database structure.

### Example

_This section presents an example of a class diagram. Diagram prepared in draw io._

![diagram](files/class_diagram.drawio.png)

[draw.io file](files/class_diagram.drawio)

## Activity diagram

### Summary

_A class diagram is a layer of abstraction that allows you to organize the understanding of dependencies between objects and understand business concepts._

### Detailed Overview

#### Benefits of designing a class diagram

* It will help to establish the correct understanding of design concepts
* It will help develop abstractions and design generalities
* It will help to design a good-quality database structure
* It will help to establish a common language and terminology with business.
* It will help to visualize dependencies between classes.

Think of classes as data forms and their behaviors.
This is not a database structure.

### Example

_This section presents an example of a class diagram. Diagram prepared in draw io._

![diagram](files/class_diagram.drawio.png)

[draw.io file](files/class_diagram.drawio)

## Sequence diagram

### Summary

_A sequence diagram or system sequence diagram (SSD) shows process interactions arranged in time sequence in the field of software engineering. It depicts the processes involved and the equence of messages exchanged between the processes needed to carry out the functionality._

### Detailed Overview

Sequence diagrams are typically associated with use case realizations in the 4+1 architectural view model of the system under development. Sequence diagrams are sometimes called event diagrams or event scenarios.

For a particular scenario of a use case, the diagrams show the events that external actors generate, their order, and possible inter-system events.[1] All systems are treated as a black box; the diagram places emphasis on events that cross the system boundary from actors to systems. A system sequence diagram should be done for the main success scenario of the use case, and frequent or complex alternative scenarios.

### Example

```mermaid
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
    
```

## Machine-state diagram

### Summary

_In this section provide a brief summary of the conceptual information you plan to provide. This should allow the users to understand what they will find on this page._

### Detailed Overview

_In this section provide the details related to your conceptual information. This should allow the users to deep dive into understanding the concept. Use appropriate graphic or video files to explain the details._

### Example

_In this section provide an example of the conceptual information you plan to provide. A specific example often helps your users better understand a concept._
