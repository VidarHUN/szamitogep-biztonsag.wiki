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
  - Availability – access to the system (NO IDEA)
  - Authentication
      - each user (including admins) can only use the system after a successful login
      - each user can create a user account
  - Authorization
      - editing user data, deletion of CAFF files can be done by admins
  - Auditing (aka non-repudiation)
      - every user/admin action must be logged
– Security objectives should be
  1. Specific to the target system
  2. Clearly specify which security requirements are affected


Egy listát kellene adni arra, hogy az egyes pontok szerint milyen támadásokat lehet a rendszer ellen csinálni és azok ellen, hogyan lehet védekezni.

## Threat assessment

– Type of assets:
  - physical (equipment),
  - human, and
  - logical (data and information stored and/or processed)
– Document use cases of the system (iteratively)
  - Take a typical scenario
  - What are the physical and human assets involved?
  - Which logical assets exist in the physical assets?
  - Which logical assets are handled by human assets?

Megnevezni, hogy a mi rendszerünkben milyen assetek vannak és azok hogyan érhetőek el.

Itt már csinálni kell egy use-case diagramot.

Itt már csinálni kell a rendszer belső működéséről egy állapotgépet.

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

## Component diagram

Komponens diagram rajzolása.

## Sequence diagrams

Biztonság kritikus folyamatokat kell csak.

> A diagramokat ezzel a UMLSec-cel kellene megcsinálni.