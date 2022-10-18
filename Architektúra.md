# Architektúra

## Identify the Target of Evaluation

High-level overview of the system, including communication with external components:  

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/system_environment.png)  

Vulnerable points: red broken lines. Possible attacks:  
    - DoS attack from user side  
    - Uploading malicious content  
    - Administrators abusing their privilidged access  

The following picture shows us a simple use case diagram. There are 2 actors who interract with the system. One of them is the User who can buy, upload, download and search for the CAFF files and they can comment the files. The other actor is the Administrator, it has limited options like delete CAFF files. They both can modify data.![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/functionality_usecase.png)

## Identify security requirements and objectives

– Security requirements: CIA (+3A for software security)
  - Confidentiality
      - read access: each user its **own** personal data, admin anything
  - Integrity
      - write access: each user can modify their **own** personal data, admin anything
      - editing comments: each user can edit/delete only their own comments
      - deleting CAFF: only admin can delete CAFF files
  - Availability
      - users should be able to create accounts at any time
      - admins should be able to log in at any time
  - Authentication
      - each user (including admins) can only use the system after a successful login
      - each user can create a user account
  - Authorization
      - editing user data, deletion of CAFF files can be done by admins
  - Auditing (aka non-repudiation)
      - every user/admin action must be logged

– Security requirements & objectives:
  1. Confidentiality:
      - Protection of personal data from external and internal attackers
      - Objective: encryption, access control
  2. Integrity:
      - users should be able to edit their own comments only
      - Objective: access control
  3. Availability:
      - the system should be available for admins at any time
      - Objective: protection against DoS
  4. Authentication:
      - users can modify their password only if they have the current password
      - Objective: user authentication
  5. Authorization:
      - only admin users should have access to admin view/tools
      - Objective: user management, access control
  6. Auditing:
      - sign in attempts, data modification must be recorded
      - logging

Egy listát kellene adni arra, hogy az egyes pontok szerint milyen támadásokat lehet a rendszer ellen csinálni és azok ellen, hogyan lehet védekezni.

## Threat assessment

– Type of assets:
  - physical (equipment):
    - Servers, network hardware
  - human
    - u
  - logical (data and information stored and/or processed):
    - 
– Document use cases of the system (iteratively)
  - Take a typical scenario
  - What are the physical and human assets involved?
  - Which logical assets exist in the physical assets?
  - Which logical assets are handled by human assets?

Megnevezni, hogy a mi rendszerünkben milyen assetek vannak és azok hogyan érhetőek el.

Itt már csinálni kell egy use-case diagramot.![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/threat_usecase.png)

Itt már csinálni kell a rendszer belső működéséről egy állapotgépet.

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/threat_assessment.png)

- Identify weaknesses – potential points of attack
– Identify possible attack interfaces
– Identify attack methods – threat agents
  - Script kiddie
  - Hacktivist group
  - Disgruntled employee
  - Cyber crime organization
  - State sponsored attacker group
– Abuse cases: how the system should not be used

Ennél a pontnál használni kell a STRIDE-ot. (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege).

- spoofing:
  - Customer tries to delete a CAFF file
  - Customer tries to add a file to their list of paid files without paying for it
  - Customer tries to view another customer's personal data


- tampering:
  - Attacker tampers with any of the databases
  - CAFF files database: modifies, deletes or adds CAFF files
  - Comments database: deletes comments, or adds comments under a different user's name
  - User database: attacker tampers with the list of CAFF files the user paid for

- Repudiation:
  - customer tries to upload a CAFF file under a different name

- Information disclosure:
  - attacker tries to extract data by SQL injection through the login interface

- Denial of service:
  - attacker restricts an authorized user from accessing resources that they should be able to access

- Elevation of privilege:
  - an attacker gains admin access to Webshop by exploiting the fact that Webshop admin uses weak username and password combination

## Component diagram

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/component.png)

The system consists of several components, which are shown in the figure above. The system provides
a total of nine interfaces for users.

- **CAFF payment**: Users can "buy" CAFF files through this interface.
- **CAFF upload**: Through this interface, users can upload CAFF files.
- **CAFF download**: Users can download CAFF files through this interface.
- **Search for CAFF**: Through this interface, users can search for CAFF files.
- **Create a user account**: Users can create a user account for themselves.
- **Sign in**: Users can sign in to the system through this interface.
- **Change user data**: Through this interface, the user or the administrator can change the user's data.
- **Delete user**: The user can delete his account, as well as the administrator.
- **CAFF Comment**: Users can add comments to CAFF files.

User, personal, and payment data are stored in the user database. There is a separate logical component
for user data management. Comments and CAFF files will be stored using similar logic. Because you need to know 
who the CAFF files belong to, therefore, to obtain the user's ID, an interface must be defined
between the CAFF manager and the User data handler. For the same reason, an interface is also needed
between the Comment handler component and the User data handler component and between the Payment handler
and the User data handler. Besides all four logic components log their activities.

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/sec_component.png)

The databases and the log are critical resources from the point of view of the system, which is why
we labeled them with the `<<critical>>` stereotype. Critically important databases such as the CAFF
database, User database, and Comment database have been labeled as critical. In addition, we provide
the dependencies between all logical components and databases with stereotypes that indicate during
the operation safety requirements to be ensured.

## Sequence diagrams

Biztonság kritikus folyamatokat kell csak.

> A diagramokat ezzel a UMLSec-cel kellene megcsinálni.
***
