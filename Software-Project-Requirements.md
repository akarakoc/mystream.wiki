
##  SOFTWARE PROJECT REQUIREMENTS 

###  FUNCTIONAL REQUIREMENTS

|Requirement ID | Requirement Title | Requirement | 
|--------------|--------|---|
|    **FR-1**    |    **Browse**    |    **Users shall be able to browse the application without registering.**    |   
|    **FR-2**    |    **Register**    |    Users shall be able to register to the system via name, surname, email **and password** information.    |    
|    **FR-3**    |    **Login**    |    Registered users shall be able to login to the system via username and password information.    |    
|    **FR-4**    |    **Community-1**    |    Registered users shall be able to create communities via information of Community Name, Explanation, Semantic Tags and Image.    |    
|    **FR-5**    |    **Community-2**    |    Registered users shall be able to join the communities.    |    
|    **FR-6**    |    **Community-3**    |    **Community owners shall be able to modify the community that they created.**    |    
|    **FR-7**    |    **Community-4**    |    **Community owners shall be able to delete the community that they created.**    |    
|    **FR-8**    |    **PostType-1**    |    Authorized users or community owners shall be able to create posttypes via information of Post Type Name, Explanation, Semantic Tags and other fields with types String, Number, Enumeration, Image, Geolocation and Audio.    |    
|    **FR-9**    |    **PostType-2**    |    Authorized users or community owners shall be able to create community specific enumerated fields for communities to provide limited value list for fields in post types.     |    
|    **FR-10**    |    **PostType-3**    |    Authorized users or community owners shall be able to add fields with types String, Number, Enumeration, Image, Geolocation and Audio to post types that they created.      | 
|    **FR-11**    |    **PostType-4**    |    Community owners shall be able to modify the posttypes in their communities.    |   
|    **FR-12**    |    **PostType-5**    |    Authorized users shall be able to modify the posttypes that they created.    |    
|    **FR-13**    |    **PostType-6**    |    **Community owners shall be able to delete the posttypes in their communities.**    |
 |   **FR-14**    |    **PostType-7**    |    **Authorized users shall be able to delete the posttypes that they created.**    |    
|    **FR-15**    |    **PostType-8**    |    Authorized users or community owners shall be able to create enumerated types for communities to provide limited value list for fields in post types.     |    
|    **FR-16**    |    **Post-1**    |    Authorized users or community owners shall be able to create posts with related posttypes.    |    
|    **FR-17**    |    **Post-2**    |    Authorized users or community owners shall be able to modify their own posts.    |    
|    **FR-18**    |    **Post-3**    |    **Authorized users or community owners shall be able to delete their own posts. **   |    
|    **FR-19**    |    **Post-4**    |    Authorized users or community owners shall be able to save value for automatically added fields namely Post Title, Explanation and Semantic Tags on post types.     |    
|    **FR-20**    |    **Post-5**    |    **Authorized users or community owners shall be able to create post for Complaint Post Type supported by system for all communities as default.** |   
|    **FR-21**    |    **Post-6**    |    **Community owners shall be able to modify the status of a reported complaint in their communities by Fixed, Wont Fixed, In Progress.  **   |
|    **FR-22**    |    **Post-7**    |    **Authorized users shall be able to modify the status of their reported complaints by Fixed, Wont Fixed, In Progress.**     |
|    **FR-23**    |    **SemanticTag-1**    |    Authorized users or community owners shall be able to search for semantic tags via keyword while creating posts.    |    
|    **FR-24**    |    **SemanticTag-2**    |    Authorized users or community owners shall be able to add multiple semantic tags while creating posts.    |    
|    **FR-25**    |    **Comment-1**    |   ***1** Authorized users or community owners shall be able to make comments on posts.    |    
|    **FR-26**    |    **Comment-2**    |    **Writer of comment or community owners shall be able to update comments on posts.**    |    
|    **FR-27**    |    **Comment-3**    |    **Writer of comment or community owners shall be able to delete comments on posts.**    |    
|    **FR-28**    |    **Flagging-1**    |    **Authorized users or community owners shall be able to flag inappropriate posts.**    |    
|    **FR-29**    |    **Flagging-2**    |    **Authorized users or community owners shall be able to like posts.**    |    
|    **FR-30**    |    **Search-1**    |    Authorized users or community owners shall be able to make advanced search for each post types in each community by filtering data for each field in post type.     |    
|    **FR-31**    |    **Search-2**    |    Authorized users or community owners shall be able to make search for communities via keyword that will be searched in fields namely Community Name, Explanation and Semantic Tags.     |    
|    **FR-32**    |    **Search-3**    |    Authorized users or community owners shall be able to make search for posts via keyword that will be searched in fields namely Post Name, Explanation and Semantic Tags.     |    
|    **FR-33**    |    **Annotation-1**    |    **Authorized users or community owners shall be able to create audio versions of posts. **   |    
|    **FR-34**    |    **Annotation-2**    |   **Authorized users or community owners shall be able to add related information for tips, hints, people and organizations to posts.**    |    
|    **FR-35**    |    **Annotation-3**    |   **Authorized users or community owners shall be able to list all annotations on the sidebar on Post Details Page.**|
|    **FR-36**    |    **Annotation-4**    |   **Authorized users or community owners shall be able to search between all annotations via keyword on the sidebar on Post Details Page.** |
|    **FR-37**    |    **Stream-1**    |    Authorized users or community owners shall be able to subscribe to post types and get notifications when new post is created for subscribed types.    |    
|    **FR-38**    |    **Stream-2**    |    Authorized users or community owners shall be able to subscribe to posts and get notifications when the post is updated, deleted, commented, liked or flagged.     |    
|    **FR-39**    |    **Report-1**    |    Community owners shall be able to see generate reports containing post information in community.     |    


###   NON-FUNCTIONAL REQUIREMENTS

|Requirement ID | Requirement Title | Requirement | 
|--------------|--------|---|
| **NR-01** | **GUI** | The application shall have a User interface that shows all of the interactions. |
| **NR-02** | **Software-1** | Database and application server shall be separated. |
| **NR-03** | **Software-2** | **Credentials shall be protected via encryption.** |
| **NR-04** | **Software-3** | Communities, datatypes and posts shall be saved identically. |
| **NR-05** | **Software-4** | Posts shall be able to support typical web types (json-ld etc.) |
| **NR-06** | **Software-5** | Annotations  and activity streams shall be stored in a database in W3C format. |
| **NR-07** | **Communication** | Users shall be able to communicate with the application over HTTP/HTTPS ports. Also application and database shall connect via corresponding DB (localhost or remote) port. |
| **NR-08** | **Hardware** | **Application shall be hosted on a web server which may be on premise or cloud IaaS.** |
| **NR-09** | **Performance** | **The server shall handle multiple connections and multiple user interactions with minimum latency and performance issues.** |
| **NR-10** | **Profile page** | There shall be profile pages for users. |
| **NR-11** | **Wikidata** | In order to recommend tags, Wikidata connection shall be established. |


### Questions

***1** Shall all logged in users be able to comment all posts belonging to all communities or just users attended to the community ?


***2** How does the system behave in delete operations ?

1- Community deletion

When community is deleted, 
alternative operations:

a -  community might be flagged as inactive and related posts and post types are not deleted but they can be seen in the system, however system does not allow users to make any operation.

b - community, related post types and posts could be flagged as deleted on the system and they could not be visible on the system.

2 - Post type deletion
  system would flag the post type as inactive and does not allow users to create new post with this type, however old posts could be seen by users. 
 
3 - Post type update 
  new post type is created as version 2 and previous posts could be seen with the template of version 1 and new posts are created with version 2 template.

4 - Post deletion

 post and its comments  are flagged as deleted on the system and could be seen by users.

5 - Comment deletion

  comment is flagged as deleted on the system and could not be seen by users. 


***3** Does the system support unlike operation for comments and posts ?
