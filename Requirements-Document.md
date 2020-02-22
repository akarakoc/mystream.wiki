***
# FUNCTIONAL REQUIREMENTS
***

|Requirement ID | Requirement Title | Requirement | 
|--------------|--------|---|
| **FR-01** | **Browse** | Users shall be able to browse the application without registering. |
| **FR-02** | **Register** | Users shall be able to register to the system. |
| **FR-03** | **Login** | Registered users shall be able to login to the system. |
| **FR-04** | **Community-1** | Registered users shall be able to create communities. | 
| **FR-05** | **Community-2** | Registered users shall be able to join the communities. |
| **FR-06** | **Community-3** | Community owners shall be able to modify the community that they created. |
| **FR-07** | **Community-4** | Community owners shall be able to delete the community that they created. |
| **FR-08** | **Posttype-1** | Authorized users or community owners shall be able to create posttypes. |
| **FR-09** | **Posttype-2** | Authorized users or community owners shall be able to modify the related posttypes. |
| **FR-10** | **Posttype-3** | Authorized users or community owners shall be able to delete the related posttypes. |
| **FR-11** | **Posts-1** | Authorized users or community owners shall be able to add posts with related posttypes. |
| **FR-12** | **Posts-2** | Authorized users or community owners shall be able to delete their own posts with related posttype. |
| **FR-13** | **Posts-3** | Authorized users or community owners shall be able to modify the status of a reported complaint. |
| **FR-14** | **Posts-4** | Authorized users or community owners shall be able to make advanced search with semantic data. |
| **FR-15** | **Posts-5** | Authorized users or community owners shall be able to make comments on posts. |
| **FR-16** | **Posts-6** | Authorized users or community owners shall be able to make advanced search with semantic data. |
| **FR-17** | **Posts-7** | Authorized users or community owners shall be able to flag inappropriate posts. |
| **FR-18**| **Posts-8** | Authorized users or community owners shall be able to create audio versions of posts. |
| **FR-19** | **Posts-9** | Authorized users or community owners shall be able to add related information for tips, hints, people and organizations to posts. |
| **FR-20** | **Semantic Tag** | Authorized users or community owners shall be able to make semantic tag for Communities, Posttypes and Posts. |
| **FR-21**| **Subscriptions** | Authorized users or community owners shall be able to subscribe to posts, types of posts and get notifications. |

***
# NON-FUNCTIONAL REQUIREMENTS
***

|Requirement ID | Requirement Title | Requirement | 
|--------------|--------|---|
| **NR-01** | **GUI** | The application shall have a User interface that shows all of the interactions. |
| **NR-02** | **Software-1** | Database and application server shall be separated. |
| **NR-03** | **Software-2** | Credentials shall be protected via encryption. |
| **NR-04** | **Software-3** | Communities, datatypes and posts shall be saved identically. |
| **NR-05** | **Software-4** | Posts shall be able to support typical web types (json-ld etc.) |
| **NR-06** | **Software-5** | Annotations  and activity streams shall be stored in a database in W3C format. |
| **NR-07** | **Communication** | Users shall be able to communicate with the application over HTTP/HTTPS ports. Also application and database shall connect via corresponding DB (localhost or remote) port. |
| **NR-08** | **Hardware** | Application shall be hosted on a web server which may be on premise or cloud IaaS. |
| **NR-09** | **Performance** | The server shall handle multiple connections and multiple user interactions with minimum latency and performance issues. |
| **NR-10** | **Profile page** | There shall be profile pages for users. |
| **NR-11** | **Wikidata** | In order to recommend tags, Wikidata connection shall be established. |
