## Document Revision History
- Rev 1.0 2021-10-30 - Initial submission





## Design Details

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
[Container Image]

#### Components
[Component Image]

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
|**User**|/api/user|get user’s login status|create a new user|X|X|
||/api/user/login|X|user login|X|X|
||/api/user/logout|user logout|X|X|X|
|**Group**|/api/group|get array of groups|create a new group|X|X|
||/api/group/:id|get info of the group|X|edit the group|delete the group|
||/api/group/:id/user/:user-id|X|add a new user to group|X|delete a user from a group|
|**Content**|/api/content|get list of contents for search|X|X|X|
||/api/content/:content_id|get a detail info of content|X|X|X|
||/api/content/:user-id/recommendation|get recommended contents for the user|X|X|X|
||/api/content/:user-id/favorite|get favorite contents for the user|X|X|X|
||/api/content/trending|get trending contents|X|X|X|
||/api/content/:user-id/favorite/:content-id|X|add favorite content to user|X|delete favorite content from user|
||/api/content/:content_id/review|Get reviews for following content|X|X|X|
|**Review**|/api/review|X|create a new review|X|X|
||/api/review/review_id|X|X|edit the review|delete the review|

## Planning

### Implementation Plan
|**Page**|**Task**|**Priority**|**Time(days)**|**Sprint**|**Assignees**|**Finished**|
|---|---|---|---|---|---|---|
|**Login**|	Log in user|	Low|	1|	3|	허주영| X|	
|	|Log out user|	Low|	1|	3|	허주영| X|
|**SignUp**|	Create new user	|Low|	1|	3|	허주영| X|	
|	|Redirection login on error|	Low|	2|	3|	허주영| X|
|**MainPage**|	Component interface design (Content tab)|	Low|	1|	3|	나혜주| X|	
|	|Component interface design (Group tab|)	Low|	1|	3|	나혜주| X|	
|	|Get GroupList data|	High|	2|	3|	나혜주| X|	
|	|Implement GroupSearch|	Low|	2|	3|	나혜주| X|	
|	|Get recommendation contents|	High|	4|	3,4|	최치원, 허주영, 나혜주| X|	
|	|Get trending contents|	Mid|	1|	4|	최치원| X|	
|	|Implement Content Search|	Low|	2|	4|	최치원| X|
|**MyPage**|	Component interface design|	Low|	2|	3|	최치원| X|
|	|Show user info (id, user name) on top|	Low|	1|	3|	최치원| X|
|	|Mark payday on calendar|	Low|	3|	5|	최치원| X|
|	|Show favorite contents list|	Low|	1|	3|	최치원| X|
|	|Show my group list|	Mid|	1|	3|	최치원| X|	
|**GroupDetail**|	Component interface design|	Low|	1|	3|	최치원| X|
|	|Get selected group data|	Mid|	1|	3|	최치원| X|
|	|Join Group|	High|	2|	3|	최치원| X|
|	|Quit Group|	Mid|	1|	3|	최치원| X|	
|**Group Edit**|	Edit Group mode interface (same as create group)|	Low|	1|	3|	나혜주| X|
|	|Edit Group info for current group|	Mid|	2|	3|	나혜주| X|
|**Group Create**|	Create a new group|	High|	1|	3|	나혜주| X|
|	|Component interface design|	Low|	1|	3|	나혜주| X|
|**Group Delete**|	Implement group deletion(pop up, etc)| 	Mid|	2|	3|	나혜주| X|
|	|delete group at its payday|	Mid|	2|	3|	나혜주| X|
|**ContentDetailPage**|	Component interface design|	Low|	1|	4	|허주영| X|
|	|Get selected content information|	Mid|	1|	4|	허주영| X|
|	|Implement favorite button| 	Mid|	1|	4|	허주영| X|
|	|Get user review list|	Low|	1|	5|	허주영| X|
|	|add a new review|	Low|	1|	5|	허주영| X|
|	|edit review|	Low|	1|	5|	허주영| X|
|	|delete review|	Low|	1|	5|	허주영| X|
|**Header**|	Component interface design|	Low|	2|	3	|허주영| X|
|	|Show current group status|	Low|	1|	3|	허주영| X|
|	|Add main page, my page, log out buttons|	Low|	1|	3|	허주영| X|

### Testing Plan

#### Unit Testing
Front-end (React) unit testing will be conducted through Jest and Enzyme. Back-end (Django) will be tested with the default python unit test module. We aim for code coverage to be >80% in all occasions.

#### Functional Testing
API functionalities will be tested through the same frameworks (Jest, Enzyme, Python Unit Test), also utilizing mock data to emulate database behavior

#### Integration Testing
We will use Travis CI for integration testing.

### Deployment
We will use Microsoft Azure for deployment.



