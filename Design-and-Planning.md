## Document Revision History
- Rev 1.0 2021-10-30 - Initial submission
- Rev 1.1 2021-11-08 - Update API docs, add system architecture Image, and change DB model
- Rev 1.2 2021-11-18 - Update Implement plan until today


## Design Details
### System Architecture
<img width = "700" alt="system architecture" src="https://user-images.githubusercontent.com/58943910/140736188-85c41812-7b7c-42e3-9f7a-a9d37983acfe.png"><br />
### Data flow along with contents recommendation
<img width = "700" alt="data flow" src="https://user-images.githubusercontent.com/58943910/139523073-48654a98-ddf0-404b-adc9-d0e8f720a745.png"><br />
When User selects favorite contents, backend sends those contents labels to ML feature, and saves those favorite infos to DB.
ML Algorithm returns similar contents to the contents to backend, and backend wraps up the data as recommendation for User.
On the other hand, backend gets ranking infos from DB, and wraps the data as trending for User. In some cases, for example a content is new, backend saves it to the DB.

### E-R Diagram
<img width="848" alt="Screen Shot 2021-11-13 at 2 25 54 PM" src="https://user-images.githubusercontent.com/77218372/141607000-7ad252d4-27de-41d3-942a-0b4658b2a8b9.png"><br />
Rectangles represent entity set and diamonds represent relationship set. Double lines represent total participation (eg. An review entity cannot exist unless it is related to a user entity, but not vice versa.). Numbers next to the line indicate mapping cardinality and underlined attributes indicate primary key.

#### Model Relations
<img width="629" alt="Screen Shot 2021-11-13 at 2 29 55 PM" src="https://user-images.githubusercontent.com/77218372/141607003-439c2674-6632-4757-8866-bbc0fb174b2a.png"><br />
Each rectangle is a schema, consisting of attributes for the model. Underlined attributes indicate primary key. Data type for each field is specified in the bracket. (M2M refers to ManyToMany, FK refers to Foreign Key). Bidirectional arrow means many to many relations.

#### Model column descriptions
- User: Column ‘favorites’ contains a many to many relation table connecting User and Movie instances. Column ‘mem_group’ contains a many to many relation table connecting User and Group instances where the user is a member of the group. Column ‘leader_group’ contains a many to many relation table connecting User and Group instances where the user is a leader of the group. 
- Group : Column 'leader' is a foreign key indicating the id of a group leader user. Column ‘members’ contains a many-to-many relation table connecting User and Group instances. Column 'membership' contains a one-to-one relation with Ott table.
- Movie: 'user_id’' contains a many-to-many relation table connecting User and Movie instance. The id of users who liked this movie will be contained here. 

### View
<img width="859" alt="Screen Shot 2021-10-29 at 6 17 52 PM" src="https://user-images.githubusercontent.com/77218372/139429775-9e30117b-ed78-4c22-9e2d-15a35899d662.png">

### Url for each views

- LogIn Page: /login
- SignUp Page: /signup
- Main Page: /main
- My Page: /mypage
- Group create page: /group/create
- Group detail page: /group/:id
- Group edit page: /group/:id/edit
- Content detail page: /content/:id

### Component List

#### Container
![Container Image](https://github.com/swsnu/swpp2021-team8/blob/master/UI/Container.drawio.png)

#### Components
![Component Image](https://github.com/swsnu/swpp2021-team8/blob/master/UI/Components.drawio.png)

### Services

#### State
- AuthReducer
  - isLoggedIn: boolean
  - loginError: login error message
  - signUpError: signup error message
- GroupReducer
  - groups: Array of groups in database
  - selectedGroup
- ContentReducer
  - searchContents: Array of contents that user search
  - favoriteContents: Array of contents that i like in datatbase
  - recommendationContents: result of ML API
  - trendingContents: a list of now trending contents
  - selectedContent
- ReviewReducer
  - reviews: reviews for content 

#### Actions

|**Reducer**|**Action**|**Function**|
|------|---|---|
|**Auth**|logIn(userInfo)|Send login information|
||logOut()|Logout current user(delete cookie)|
||signUp(userInfo)|Send sign-up information|
||getLoginStatus()|Get login status of current user|
||setLoginErrorMessage(message)|Set login error message|
||setSignUpMessage(message)|Set sign-up error message|
|**Group**|getGroups(query)|Get a list of filtered groups|
||getGroupDetail(groupId)|Get a detail info of a group|
||createGroup(groupInfo)|Create a new group with group info|
||editGroup(group id, group info)|Edit a specific group info|
||deleteGroup(group id)|Delete a specific group|
||addUserToGroup(group id, user id)|Add a user to a group|
||deleteUserFromGroup(group id, user id)|Delete a user from a group|
|**Content**|getSearchContents(query)|Get list of contents that are searched|
||getRecommendationContents(user id)|Get list of recommended contents for specific user|
||getFavoriteContents(user id)|Get list of user’s favorite contents|
||addFavoriteContent(user id, content id)|Add a favorite content for user|
||deleteFavoriteContent(user id, content id)|Delete a favorite content for user|
||getTrendingContents()|Get list of contents received most favorites|
||getContentDetail(content id)|Get a specific content detail|
|**Review**|getReviews(content id)|Get list of reviews for contents|
||createReview(review)|Create a new review|
||editReview(review id, review content)|Edit the review|
||deleteReview(review id)|Delete the review|

### APIs
|**Model**|**API**|**GET**|**POST**|**PUT**|**DELETE**|
|------|------|------|------|------|------|
|**User**|/api/user/|get user’s login status|X|X|X|
||/api/login/|X|user log|X|X|
||/api/logout/|user logout|X|X|X|
||/api/signup/|X|user sign up|X|X|
||/api/token/|Get token|X|X|X|
|**Group**|/api/group/|get array of groups|create a new group|X|X|
||/api/group/:group_id/|get info of the group|X|edit the group|delete the group|
||/api/group/:group_id/user/|X|X|add a new user to group|delete a user from a group|
|**Content**|/api/content/|get list of contents for search|X|X|X|
||/api/content/:content_id/|get a detail info of content|X|X|X|
||/api/content/:user-id/recommendation/|get recommended contents for the user|X|X|X|
||/api/content/:user-id/favorite/|get favorite contents for the user|X|X|X|
||/api/content/:user-id/favorite/:content-id/|X|X|add favorite content to user|delete favorite content from user|
||/api/content/trending/|get trending contents|X|X|X|
|**Review**|/api/content/:content_id/review/|Get reviews for following content|create a new review|X|X|
||/api/review/review_id/|Get specified review info|X|edit the review|delete the review|

## Planning

### Implementation Plan
|**Page**|**Task**|**Priority**|**Time(days)**|**Sprint**|**Assignees**|**Finished**|
|---|---|---|---|---|---|---|
|**Login**|	Log in user|	Low|	1|	3|	허주영| O|	
|	|Log out user|	Low|	1|	3|	허주영| O|
|**SignUp**|	Create new user	|Low|	1|	3|	허주영| O|	
|	|Redirection login on error|	Low|	2|	3|	허주영| O|
|**MainPage**|	Component interface design (Content tab)|	Low|	1|	3|허주영| O|	
|	|Component interface design (Group tab)|	Low|	1|	3|	허주영| O|	
|	|Get GroupList data|	High|	2|	3|	허주영| O|	
|	|Implement GroupSearch|	Low|	2|	3|	허주영| O|	
|	|Get recommendation contents|	High|	4|	3,4|	최치원, 허주영, 나혜주| X|	
|	|Get trending contents|	Mid|	1|	4|	나혜주| X|	
|	|Implement Content Search|	Low|	2|	4|	나혜주| Y|
|**MyPage**|	Component interface design|	Low|	2|	3|	최치원| O|
|	|Show user info (id, user name) on top|	Low|	1|	3|	최치원| O|
|	|Mark payday on calendar|	Low|	3|	5|	최치원| O|
|	|Show favorite contents list|	Low|	1|	3|	최치원| X|
|	|Show my group list|	Mid|	1|	3|	최치원| Y|	
|**GroupDetail**|	Component interface design|	Low|	1|	3|	최치원| O|
|	|Get selected group data|	Mid|	1|	3|	최치원| O|
|	|Join Group|	High|	2|	3|	최치원| X|
|	|Quit Group|	Mid|	1|	3|	최치원| X|	
|**Group Edit**|	Edit Group mode interface (same as create group)|	Low|	1|	3|	최치원| X|
|	|Edit Group info for current group|	Mid|	2|	3|최치원| X|
|**Group Create**|	Create a new group|	High|	1|	3|	최치원| Y|
|	|Component interface design|	Low|	1|	3|최치원| Y|
|**Group Delete**|	Implement group deletion(pop up, etc)| 	Mid|	2|	3|최치원| X|
|	|delete group at its payday|	Mid|	2|	3|최치원| X|
|**ContentDetailPage**|	Component interface design|	Low|	1|	4	|나혜주| O|
|	|Get selected content information|	Mid|	1|	4|	나혜주| Y|
|	|Implement favorite button| 	Mid|	1|	4|	나혜주| O|
|	|Get user review list|	Low|	1|	5|	나혜주| Y|
|	|add a new review|	Low|	1|	5|	나혜주| Y|
|	|edit review|	Low|	1|	5|	나혜주| Y|
|	|delete review|	Low|	1|	5|	나혜주| Y|
|**Header**|	Component interface design|	Low|	2|	3	|허주영| O|
|	|Show current group status|	Low|	1|	3|	허주영| X|
|	|Add main page, my page, log out buttons|	Low|	1|	3|	허주영| O|

### Testing Plan

#### Unit Testing
Front-end (React) unit testing will be conducted through Jest and Enzyme. Back-end (Django) will be tested with the default python unit test module. We aim for code coverage to be >80% in all occasions.

#### Functional Testing
API functionalities will be tested through the same frameworks (Jest, Enzyme, Python Unit Test), also utilizing mock data to emulate database behavior

#### Integration Testing
We will use Travis CI for integration testing.

### Deployment
We will use Microsoft Azure for deployment.



