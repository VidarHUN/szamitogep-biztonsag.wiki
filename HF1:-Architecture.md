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
| UC09            | Users should only be able to download CAFF files after a successful payment. |

### Use case diagram
 
![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/usecase.png)  
`Fig. 2. Use case diagram depicting the two user types`

## Security requirements & objectives  

| Category | Security requirement | Security objective |
|--|:--|:--|
| Confidentiality | Protection of personal data from external/internal attackers. | encryption, access control |
| Integrity | Users should be able to edit their own comments only. | access control |
| Integrity | Only admins should be able to modify/delete data. | access control |
| Availability | The system should be available for admins at any time. | protection against DoS, UPS |
| Authentication | Users (including admins) can only use the system after a successful login attempt. | user authentication |
| Authorization | Only admin users should have access to admin view/tools/options. | user management, access control |
| Auditing | Sign in attempts, data modification/deletion must be recorded. | logging |

# Threat, risk, vulnerability assessment

## Assets

– Types of assets:
  - physical (equipment):
    - Servers, network hardware
  - human
    - users
    - admins
  - logical (data and information stored and/or processed):
    - sensitive user data
    - CAFF files
    - payment records (feuture supported in later releases)  

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/threat_assessment.png)  
`Fig. 3. Data flow diagram of the system after the analysis of each use case`  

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

- User tries to upload other file formats.
- User uploads file disguised as CAFF (but created with wrong encoding).
- Admin abuses priviliged access to the system.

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

### User uploads CAFF file

![caffupload](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/user_caffupload.png)  
`Fig. 9. Process of uploading a CAFF file`

### User downloads CAFF file

![caffdownload](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/user_caffdownload.png)  
`Fig. 10. Process of downloading a CAFF file`

### User searches CAFF file

![caffsearch](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/user_caffsearch.png)  
`Fig. 11. Process of searching for a CAFF file`

### User buys CAFF file

![buy](https://user-images.githubusercontent.com/61846206/196489810-8343b50a-7116-44e1-8a5d-18ae53be491a.png)  
`Fig. 12. Process of buying a CAFF file`

### User comments under CAFF file

![comment](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/diagrams/user_comment.png)  
`Fig. 13. Process of commenting on a CAFF file`

# Security Testing

For the functional testing we are planning to do the following tests:
* Component tests, where we will test the components seperatly. 
* Integration test to see how the system as a whole works.
	
The functional tests will be performed as Black box tests and aim to check the dynamic behavior of the components.

We are going to use Python as our main language, and we chose [PEP-8](https://peps.python.org/pep-0008/) as our coding standard. We will use the tool [Flake8](https://flake8.pycqa.org/en/latest/) to check the adherence of the chosen coding standard.
However, Flake8 does not ckeck the code from a security point of view. As a solution, the tool [Bandit](https://bandit.readthedocs.io/en/latest/start.html) will also be used during development.

For the dynamic testing of the CAFF parser we will use [Valgrind](https://valgrind.org/), a tool that helps finding memory leaks. As a part of our dynamic testing we will also use the fuzzing method with the help of another tool, namely [AFL](https://github.com/google/AFL).
