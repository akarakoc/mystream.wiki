## User Scenarios

### Scenarios Related To Web Annotation

***

| Scenario Title      | Adding new web annotation to post | 
|---------------------|-----------------------------------|
| Scenario Id         | SC-ANNO-1                         |
| User                | melikeateskarayol                 |
| Role                | Community Member                  |
| Precondition/s      | 1. Community, post and post type has created before..  |
|                     | 2. User has subscribed to the community. |
|                     | 2. User has logged in. |
| Actions             | 1. User opens Home page. |
|                     | 1.1. User scrolls to the post s/he wants to annotate. |
|                     | 1.2. User selects and highlight the text s/he wants to indicate as annotation label.  |
|                     | 2. Create Annotation Popup is showed on page.  |
|                     | 2.1. User selects the Annotation Type from list of Text, Image, Audio.   |
|                     | 2.2. User enters annotation target URI as a link for Text, Image or Audio or types a text for explanation of highlighted text.  |
|                     | 2.3. User clicks on Confirm Button. |
|                     | 2.4. Popup is closed and highlighted text as showed underlined. |
|                     | 3. User clicks on the highlighted text on the post. |
|                     | 3.1. If the text is annotated with a string explanation a popup representing it is showed. |
|                     | 3.2. If the text is annotated with a link, related link opens in a new tab on browser. |
| Acceptance Criteria | 1. Annotated text should be showed as underlined to indicate that the is an annotation actually. |
|                     | 2. When user clicks on the annotated text, related link should be opened on a new tab on browser successfully. |


***

### Scenarios Related To Activity Streams

| Scenario Title      | Showing activities on homepage    | 
|---------------------|-----------------------------------|
|   Scenario Id       |   SC-ACTV-1                     |
| User                | melikeateskarayol                 |
| Role                | Community Member                  |
| Precondition/s      | 1. Community, post and post type has created before..  |
|                     | 2. User has subscribed to one or multiple communities. |
|                     | 2. User has logged in. |
| Actions             | 1. User opens Home page. |
|                     | 1.1. Last actions (new subscriptions, new posts, comments on posts, updates on posts and comments ) on communities user has subscribed before in timely descending order. |
|                     | 2. If user does not scroll on home page in certain time, homepage will be refreshed to show new actions occured at this time period. |
| Acceptance Criteria | 1. When user opens the homepage, only actions on subscribed communities should be shown not all communities. |
|                     | 2. When user does not take any action on homepage incertain time, homepage should be refreshed. |



***



| Scenario Title      | Showing activities on user page   | 
|---------------------|-----------------------------------|
|   Scenario Id       | SC-ACTV-2                         |
| User                | melikeateskarayol                 |
| Role                | Community Member                  |
| Precondition/s      | 1. Community, post and post type has created before..  |
|                     | 2. User has subscribed to one or multiple communities. |
|                     | 2. User has logged in. |
| Actions             | 1. User opens Home page. |
|                     | 2. Last actions by user's herself/himself (new subscriptions, new posts, comments on posts, updates on posts and comments ) on communities has subscribed before in timely descending order. |
| Acceptance Criteria | 1. When user opens his/her page, only actions taken by the user should be shown. |


***


| Scenario Title      | Receiving notification for related actions on related items   | 
|---------------------|---------------------------------------------------------------|
|   Scenario Id       | SC-ACTV-3                         |
| User                | melikeateskarayol                 |
| Role                | Community Member                  |
| Precondition/s      | 1. Community, post and post type has created before..  |
|                     | 2. User has subscribed to one or multiple communities. |
|                     | 2. User has logged in. |
| Actions             | 1. User creates a post on a community. |
|                     | 2. Another user updates / comments / likes / flags as inappropriate on the community / post type / post / comment user created.  |
|                     | 2.1. A notification message is received and number of received notification messages is hown left side of profile message.  |
|                     | 3. User clicks the number on left side of profile image. |
|                     | 3.1. A popup opens and displays last 30 notification messages with continue link |
|                     | User clicks on continue link and user page is opened to show all activities related to user. |
| Acceptance Criteria | 1. In case of activities (update, comment, like, inappropriate flagging ) on items (community, post type, post, comment) created by user, a notification is send to the user. |

***

### Scenarios Related To Wikidata

| Scenario Title      | Creating post type with semantic tags    | 
|---------------------|-----------------------------------|
|   Scenario Id       |   SC-WKDT-1                     |
| User                | sevgitutkubayri                 |
| Role                | Community Member                  |
| Precondition/s      | 1. Community has created before.  |
|                     | 2. User has owned the community or subscribed to the community. |
|                     | 3. User has logged in. |
| Actions             | 1. User opens Home page. |
|                     | 2. User opens the community page. |
|                     | 3. User opens the post type creation pop up. |
|                     | 3.1. User fill the post type template. |
|                     | 3.2. User can select the primitive type and requirement of the feature of the post type. |
|                     | 3.3. If user clicks "Add primitives" button, an area will be added to the template. |
|                     | 3.4. If user selects "Enumaration" check box, the area that will be added to the template will be an enumaration. |
|                     | 4. User saves the post type by clicking "Confirm" button. |
| Acceptance Criteria | 1. The areas of the template should be filled with appropriate inputs. |


***

| Scenario Title      | Searching community, post type and posts    | 
|---------------------|-----------------------------------|
|   Scenario Id       |   SC-SRCH-1                     |
| User                | sevgitutkubayri                 |
| Role                | Community Member                  |
| Precondition/s      | 1. One or more communities, one or more post types and one or more posts have created before.  |
|                     | 2. User has logged in. |
| Actions             | 1. User opens Home page. |
|                     | 2. User clicks "Search" button. |
|                     | 2.1. If user wants to search among communities or posts, user will enter a keyword to search among them.  |
|                     | 2.2. If user wants to search among post types, user will filter data for each field in post type.|
| Acceptance Criteria | 1. The areas of the searching should be filled with appropriate inputs. |
