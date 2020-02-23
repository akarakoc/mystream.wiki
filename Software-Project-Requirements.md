
##  SOFTWARE PROJECT REQUIREMENTS 

###  FUNCTIONAL REQUIREMENTS

|Requirement ID | Requirement Title | Requirement | 
|--------------|--------|---|
|    **FR-1**    |    **Browse**    |    Users shall be able to browse the application without registering.    |    
|    **FR-2**    |    **Register**    |    Users shall be able to register to the system via name, surname and email information.    |    
|    **FR-3**    |    **Login**    |    Registered users shall be able to login to the system via username and password information.    |    
|    **FR-4**    |    **Community-1**    |    Registered users shall be able to create communities via information of Community Name, Explanation, Semantic Tags and Image.    |    
|    **FR-5**    |    **Community-2**    |    Registered users shall be able to join the communities.    |    
|    **FR-6**    |    **Community-3**    |    Community owners shall be able to modify the community that they created.    |    
|    **FR-7**    |    **Community-4**    |    Community owners shall be able to delete the community that they created.    |    
|    **FR-8**    |    **PostType-1**    |    Authorized users or community owners shall be able to create posttypes via information of Post Type Name, Explanation, Semantic Tags and other fields with types String, Number, Enumeration, Image, Geolocation and Audio.    |    
|    **FR-9**    |    **PostType-2**    |    Authorized users or community owners shall be able to create enumerated types for communities to provide limited value list for fields in post types.     |    
|    **FR-10**    |    **PostType-3**    |    Authorized users or community owners shall be able to add fields to post types with types String, Number, Enumeration, Image, Geolocation and Audio.    |    
|    **FR-11**    |    **PostType-4**    |    Authorized users or community owners shall be able to modify the related posttypes.    |    
|    **FR-12**    |    **PostType-5**    |    Authorized users or community owners shall be able to delete the related posttypes.    |    
|    **FR-13**    |    **PostType-6**    |    Authorized users or community owners shall be able to create enumerated types for communities to provide limited value list for fields in post types.     |    
|    **FR-14**    |    **Post-1**    |    Authorized users or community owners shall be able to create posts with related posttypes.    |    
|    **FR-15**    |    **Post-2**    |    Authorized users or community owners shall be able to modify their own posts.    |    
|    **FR-16**    |    **Post-3**    |    Authorized users or community owners shall be able to delete their own posts.    |    
|    **FR-17**    |    **Post-4**    |    Authorized users or community owners shall be able to save value for automatically added fields namely Post Title, Explanation and Semantic Tags on post types.     |    
|    **FR-18**    |    **Post-5**    |    Authorized users or community owners shall be able to create post for Complaint Post Type supported by system for all communities as default.    |    
|    **FR-19**    |    **Post-6**    |    Authorized users or community owners shall be able to modify the status of a reported complaint by Fixed, Wont Fixed, In Progress.     |    
|    **FR-20**    |    **SemanticTag-1**    |    Authorized users or community owners shall be able to search for semantic tags via keyword while creating posts.    |    
|    **FR-21**    |    **SemanticTag-2**    |    Authorized users or community owners shall be able to add multiple semantic tags while creating posts.    |    
|    **FR-22**    |    **Comment-1**    |    Authorized users or community owners shall be able to make comments on posts.    |    
|    **FR-23**    |    **Comment-2**    |    Writer of comment or community owners shall be able to update comments on posts.    |    
|    **FR-24**    |    **Comment-3**    |    Writer of comment or community owners shall be able to delete comments on posts.    |    
|    **FR-25**    |    **Flagging-1**    |    Authorized users or community owners shall be able to flag inappropriate posts.    |    
|    **FR-26**    |    **Flagging-2**    |    Authorized users or community owners shall be able to like posts.    |    
|    **FR-27**    |    **Search-1**    |    Authorized users or community owners shall be able to make advanced search for each post types in each community by filtering data for each field in post type.     |    
|    **FR-28**    |    **Search-2**    |    Authorized users or community owners shall be able to make search for communities via keyword that will be searched in fields namely Community Name, Explanation and Semantic Tags.     |    
|    **FR-29**    |    **Search-3**    |    Authorized users or community owners shall be able to make search for posts via keyword that will be searched in fields namely Post Name, Explanation and Semantic Tags.     |    
|    **FR-30**    |    **Annotation-1**    |    Authorized users or community owners shall be able to create audio versions of posts.    |    
|    **FR-31**    |    **Annotation-2**    |    Authorized users or community owners shall be able to add related information for tips, hints, people and organizations to posts.    |    
|    **FR-32**    |    **Stream-1**    |    Authorized users or community owners shall be able to subscribe to post types and get notifications when new post is created for subscribed types.    |    
|    **FR-33**    |    **Stream-2**    |    Authorized users or community owners shall be able to subscribe to posts and get notifications when the post is updated, deleted, commented, liked or flagged.     |    
|    **FR-34**    |    **Report-1**    |    Community owners shall be able to see generate reports containing post information in community.     |    


###   NON-FUNCTIONAL REQUIREMENTS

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
