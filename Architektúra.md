# Architektúra

## Identify the Target of Evaluation

- Definiálni a rendszer határait és a rajtunk kívül álló komponensekkel való kommunikáció jelölése. ![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/system_environment.png)
- Az így kapott ábrán támadhatósági pontokat jelölni és példákat adni arra, hogy hogyan támadható az.
- Ide elég egy use-case szerű diagram ![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/functionality_usecase.png)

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

Itt már csinálni kell egy use-case diagramot.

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

Komponens diagram rajzolása.

## Sequence diagrams

Biztonság kritikus folyamatokat kell csak.

> A diagramokat ezzel a UMLSec-cel kellene megcsinálni.
***
