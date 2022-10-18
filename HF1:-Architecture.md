# Target of Evaluation

High-level overview of the system, including communication with external components:  

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/system_environment.png)  
`Fig. 1. System environment`

# Requirements
## Use cases  

### User management requirements

| **Use case ID** | **Description**                                             |
|-----------------|:------------------------------------------------------------|
| UC01            | Users should be able to sign up to the site.                |
| UC02            | Users with an account should be able to log in to the site. |
| UC03            | Administrators should be able to delete other users' data.  |
| UC04            | Administrators should be able to modify other users' data.  |

### Requirements regarding CAFF files

| **Use case ID** | **Description**                                             |
|-----------------|:------------------------------------------------------------|
| UC05            | Users should be able to upload CAFF files to the site.      |
| UC06            | Users should be able to download CAFF files from the site.  |
| UC07            | User should be able to search between uploaded CAFF files.  |
| UC08            | Users should be able to comment on uploaded CAFF files.     |

### Use case diagram
 
![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/usecase.png)  
`Fig. 2. Use case diagram depicting the two user types`

## Security requirements and objectives
### Security requirements (CIA + 3A)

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

### Security requirements & objectives  

| Category | Security requirement | Security objective |
|--|:--|:--|
| Confidentiality | Protection of personal data from external/internal attackers. | encryption, access control |
| Integrity | Users should be able to edit their own comments only. | access control |
| Availability | The system should be available for admins at any time. | protection against DoS, UPS |
| Authentication | Users can only use the system after a successful login attempt. | user authentication |
| Authorization | Only admin users should have access to admin view/tools. | user management, access control |
| Auditing | Sign in attempts, data modification must be recorded. | logging |

# Threat, risk, vulnerability assessment

## Assets

– Types of assets:
  - physical (equipment):
    - Servers, network hardware
  - human
    - u
  - logical (data and information stored and/or processed):
    - lol asd

----- ez törölhető sztem ----
– Document use cases of the system (iteratively)
  - Take a typical scenario
  - What are the physical and human assets involved?
  - Which logical assets exist in the physical assets?
  - Which logical assets are handled by human assets?
----------------------eddig-----------------

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/threat_assessment.png)  
`Fig. 3. Data flow diagram of the system after the analysis of each use case`  

-------töröl---------
- Identify weaknesses – potential points of attack
– Identify possible attack interfaces
– Identify attack methods – threat agents
  - Script kiddie
  - Hacktivist group
  - Disgruntled employee
  - Cyber crime organization
  - State sponsored attacker group
– Abuse cases: how the system should not be used
------eddig----------

## STRIDE

- Spoofing:
  - User tries to delete a CAFF file
  - User tries to add a file to their list of paid files without paying for it
  - User tries to view another user's personal data

- Tampering:
  - Attacker tampers with any of the databases
  - CAFF files database: modifies, deletes or adds CAFF files
  - Comments database: deletes comments, or adds comments under a different user's name
  - User database: attacker tampers with the list of CAFF files the user paid for

- Repudiation:
  - user tries to upload a CAFF file under a different name

- Information disclosure:
  - attacker tries to extract data by SQL injection through the login interface

- Denial of service:
  - attacker restricts an authorized user from accessing resources that they should be able to access

- Elevation of privilege:
  - an attacker gains admin access to Webshop by exploiting the fact that Webshop admin uses weak username and password combination

### Abuse cases

- the list
- goes
- on

# System architecture
## Component diagram 

Fig. 4. depicts the system components. The system provides
a total of nine interfaces for users, in parallel with the use cases listed [above](https://github.com/VidarHUN/szamitogep-biztonsag/wiki/HF1:-Architecture#use-cases).  

- **CAFF payment**: Users can "buy" CAFF files through this interface.
- **CAFF upload**: Through this interface, users can upload CAFF files.
- **CAFF download**: Users can download CAFF files through this interface.
- **Search for CAFF**: Through this interface, users can search for CAFF files.
- **Create a user account**: Users can create a user account for themselves.
- **Sign in**: Users can sign in to the system through this interface.
- **Change user data**: Through this interface, the user or the administrator can change the user's data.
- **Delete user**: The user can delete his account, as well as the administrator.
- **CAFF Comment**: Users can add comments to CAFF files.

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/sec_component.png)  
`Fig. 4. Component diagram with UMLSec profiles` 

User, personal, and payment data are stored in the user database. There is a separate logical component
for user data management. Comments and CAFF files will be stored using similar logic. Because you need to know 
who the CAFF files belong to, therefore, to obtain the user's ID, an interface must be defined
between the CAFF manager and the User data handler. For the same reason, an interface is also needed
between the Comment handler component and the User data handler component and between the Payment handler
and the User data handler. Besides all four logic components log their activities.

The databases and the log are critical resources from the point of view of the system, which is why
we labeled them with the `<<critical>>` stereotype. Critically important databases such as the CAFF
database, User database, and Comment database have been labeled as critical. In addition, we provide
the dependencies between all logical components and databases with stereotypes that indicate during
the operation safety requirements to be ensured.

## Sequence diagrams

The use cases' correct and incorrect versions are always represented on the same sequence diagram with the help of alt (alternative) blocks. Each use case has their own sequence diagram.

###  Sign up  

![signup](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/user_signup.png)  
`Fig. 5. Sign up process`

### Sign in

![signin](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/user_signin.png)  
`Fig. 6. Sign in process`

### Admin deletes user  

![admindelete](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/admin_delete.png)  
`Fig. 7. Process of deleting a user`

### Admin manages data

![adminmanagedata](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/admin_managedata.png)  
`Fig. 8. Process of managing user data`

---------biztos kell?------------------------------------
### User modifies their data

![modify](https://user-images.githubusercontent.com/61846206/196489934-1cbc4f92-31d3-4ae8-8c29-cb65abe21edd.png)
-------------eddig--------------------------------------------------------------------------------  

### User uploads CAFF file

![caffupload](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/user_caffupload.png)  
`Fig. 9. Process of uploading a CAFF file`

### User downloads CAFF file

![caffdownload](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/user_download.png)  
`Fig. 10. Process of downloading a CAFF file`

### User searches CAFF file

![caffsearch](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/user_caffsearch.png)  
`Fig. 11. Process of searching for a CAFF file`

----- biztos kell?---------------------------------------------------------------------------------
### User buys CAFF file

![buy](https://user-images.githubusercontent.com/61846206/196489810-8343b50a-7116-44e1-8a5d-18ae53be491a.png)  
-------eddig----------------------------------------------------------------------------------------  

### User comments under CAFF file

![comment](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/user_comment.png)  
`Fig. 12. Process of commenting on a CAFF file`

# Security Testing

For the functional testing we are planning to do the following tests:
* **Unit tests For all/the important methods. ???akarunk ilyent???**
* Component tests, where we will test the components seperatly. 
* Integration test to see how the system as a whole works.
	
The functional tests will be performed as **Black/White box melyik legyen ???** tests and aim to check the dynamic behavior of the components.

We are going to use Python as our main language we choosed PEP-8 [FYI](https://peps.python.org/pep-0008/) as our coding standard. We will 
use the tool Flake8 [FYI](https://flake8.pycqa.org/en/latest/) which will check the code according to PEP-8 rules.
However Flake8 does not ckeck the code from security point,  thus we will use [Bandit](https://bandit.readthedocs.io/en/latest/start.html)??[Semgrep](https://semgrep.dev/docs/)??[Pychecker](https://pychecker.sourceforge.net/)???

For the dynamic testing of the CAFF parser we will use Valgrind, a tool that helps find memory leaks. Another tool
that we will also use for dynamic testing is fuzzing method, and the program for this will be AFL.
