## Document Revision History<br />
Rev. 1.1. `10/29/2021`

## Project Abstraction<br /><br />
**Subroker** is a service which gathers and maintains groups for subscribing OTT service, gives detailed information on the movies, and provides personal content recommendations<br /><br />
 Users can create, edit and join the groups, and manage every group that he or she owns or participates in on the user information page. Monthly subscription fee and payment schedule is organized and easily checked from this page, too.<br /><br />
 Subroker also provides a detailed page on every movie, including movie posters and information. Users can push the ‘Favorite’ button on each movie, write a review, and read other users’ ratings and reviews. It provides a monthly or daily rank of contents based on user data.<br /><br />
 Favorite movies list is available for each user, and a machine learning algorithm recommends new movies according to this list. Users can find their recommended contents list on their MyPage, selected based on their favorite movies checked in the movie detail pages.<br /><br />


## Customer<br />
In general, we are targeting people who are interested in OTT contents. We are targeting those who want to subscribe to OTT services but think that paying 10 bucks alone per month is too much, who want to surf on a well curated movie information service, and who want to get recommendations on movies based on their tastes. With Subroker, people can find and join groups for OTT services that they want to use, and they can even create a new group as a group leader. We also expect people who would like to interact while marking favorites on movie contents, reading and writing reviews on them, and people who want to know which contents would fit for them based on their favorite contents use our service.


## Market Competitors<br />
* **Buts**
  * Similarly people can create and join groups for OTT services 
  * Only for group making and managing
  * Users cannot get information about contents and OTT services.

* **4Flix**
  * OTT service community with subscription group gathering forum.
  * Interface and functionality is not optimized for subscription groups.
  * Only for gathering groups, so it lacks group management features.

* **Carrots/Every Time**
  * People create posts looking for group members.
  * They have to chat through the app.

### Differentiation from competitors.<br />
* With Subroker, people can find which platforms are available for the content that they wish to watch.
* People can search and filter groups easily.
* Every monthly payment of all participating groups are managed and organized in each user’s page.
* Subroker has a content recommendation feature based on user data.
* Subroker provides content curation, including information, rating, reviews on each content.
* Users can communicate on each content information page, giving opinions on movies.
* Subroker provides a list of OTT services which has recommended contents.
* Fancy and attractive user interface based on color gradation theme which is also easy to use.


## User Stories<br />
### Story #1<br />
#### Meta Specs:
* Feature: Log in
* Actor: Those who want to use the ‘Subroker’ service
* Precondition: User has signed up before, but has not logged in yet & is in the Login/Sign up screen.
#### Scenario:
1. When a user enters ‘Subroker’ website or tries to enter some other page of ‘Subroker’, the system displays log-in screen.
2. User inputs email and password
3. System checks inputs for validation.
4. If either id or password is wrong, an error message pops up and the user returns to the log-in page.
5. If id and password are both correct, the user is redirected to the main page.
 
### Story #2<br />
#### Meta Specs:
* Feature: Sign up
* Actor: Those who want to use the ‘Subroker’ service
* Precondition: User does not have an account yet & is in the Login/Sign up screen
#### Scenario:
1. User clicks the ‘sign in’ button on the log-in page.
2. User is redirected to a sign-in form page and asked to fill in a form with email, password and username.
3. When they have provided satisfactory login credentials, the user may click on the ‘create account’ button.
4. If the user types in an email or an username that’s already taken, a pop up will guide the user to type in another email address or another username. If the password the user typed in twice does not match each other, a pop up will guide the user to check the password.
5. If all email, password and username are valid, the user is redirected to the login page, and a new account is created.
#### Exceptions:
* The email or username the user typed in is already taken.
* The two passwords the user typed in doesn’t match.
* User exits without finishing the process
#### Acceptance Test:
* **Given** that the user has provided satisfactory login credentials (i.e. proper email, username and password)
* **When** the user clicks on create account button
* **Then** the system should create a new user entry in the database associated with the login credentials provided<br />
(All features/stories from this point onward require the user to be logged in as a precondition)

### Story #3<br />
#### Meta Specs:
* Feature: Log out
* Actor: Those who want to exit the ‘Subroker’ page
* Precondition: User is in any page of ‘Subroker’
#### Scenario:
1. When a user clicks the logout button from anywhere in the ‘Subroker’ website, the user is redirected to the login page.


### Story #4<br />
#### Meta Specs:
* Feature: Group Creation
* Actor: Those who want to be a group leader and create a new group.
#### Scenario:
1. User clicks a ‘Create a Group’’ button on the group list page.
2. User is redirected to a group creation page and selects a OTT service from a list of icons to make a group with
3. User selects a membership plan (deactivated until the user selects an OTT service) from a drop-down menu, which is determined from the previously selected OTT service.
4. User selects the number of group members from a drop-down menu, and types in a monthly payment fee. The maximum group member in the list is determined from the previously selected membership plan. Also, he or she selects the subscription period of the group from the date selection field.
5. User selects whether the group is public or private from a checkbox. If he or she selects a private, group password field and group password check field appears. User types in a password twice, and if two passwords are not identical, an “Invalid” message is displayed.
6. User types in a group name and a group description in each field.
7. User clicks the “Confirm” button. a pop-up displays “Group creation succeeded” or “Group creation failed”. If group creation is successful, the group information that the user provided is saved in DB and the group is shown on the group list page.
#### Exceptions:
* The two group passwords the user typed in doesn’t match.
* User clicks “Cancel” button”
#### Acceptance Test:
* **Given** a logged in user selects and types in the group information (OTT service, membership plan, number of group members, subscription period, price, public/private, and optionally group password)
* **When** the user clicks “Confirm” button
* **Then** the system creates an entry in DB with the information the user provided, and displays whether the creation process is successful or not.
 
### Story #5<br />
#### Meta Specs:
* Feature: Group Edit
* Actor: Those who want to modify the group information.
* Precondition: A User is the leader of the group to edit.
#### Scenario:
1. User clicks a ‘Edit a Group’ button on the group detail page. This button is only shown to the group leader.
2. User is redirected to a group edit page, which already contains every information about the group in the drop-down menus and text fields.
3. User modifies the information on each field, except for the OTT service and the membership plan. Aslo, user cannot decrease the maximum number of group members below current number of group members.
4. If there is any difference from original data, a confirm button is activated. Otherwise, the confirm button is deactivated and only a cancel button is activated.
5. User clicks the “Confirm” button. a pop-up displays “Group edit succeeded” or “Group edit failed”. If group edit is successful, the group information that the user modified is saved in DB and the changed group information is shown on the group list and group detail page.
#### Exceptions:
* The two group passwords the user typed in doesn’t match.
* User clicks “Cancel” button”
* If a modified maximum number of group members is less than the current number of group members due to a new member joining during the modification, an error message is displayed and returned to the edit page.
#### Acceptance Test:
* **Given** a logged in user is in the group detail page of a group which the user is a group leader.
* **When** the user clicks “Edit a Group” button
* **Then** the user is redirected to the group edit page, which is the same form with group creation page, but all the fields are filled with the group information  (OTT service, membership plan, number of group members, subscription period, price, public/private, and optionally group password)

* **Given** a logged in, group leader user modifies the group information in a group edit page
* **When** the user clicks “Confirm” button
* **Then** the system modifies an entry in DB with the information the user provided, and displays whether the edit process is successful or not.
 
### Story #6<br />
#### Meta Specs:
* Feature: Group Deletion 1
* Actor: Those who want to delete a group
* Precondition:  A User is the leader of the group to delete.
#### Scenario:
1. User clicks a ‘Delete a Group’’ button on the group detail page. This button is only shown to the group leader.
2. Confirmation pop-up with confirm and cancel button shows up. 
3. If the user clicks the cancel button, the pop-up goes down and gets back to the group detail page.
4. if the user clicks the “Confirm” button. a pop-up displays “Group delete succeeded”. 
5. Even if group delete is successful, The group is not deleted immediately.
6. When the payday comes, the group is deleted.

#### Exceptions:
*The user exits the page during the process

#### Acceptance Test:
* **Given** a logged in user in the group detail page where the user is a leader of.
* **When** the user clicks “Delete a Group” - “Confirm” button
* **Then** the system puts the ‘will_be_deleted’ field of the group information to be true in the groups table of the DB.
* **Given** a group of which the ‘will_be_deleted’ field is true
* **When** the payday comes, 
* **Then** the system deletes an entry of the group in DB, and displays whether the delete process is successful or not.

### Story #7<br />
#### Meta Specs:
* Feature: Group Deletion 2
* Actor: Those who are members of the will-be-deleted group.
* Precondition: A User is a member of a group, and the group leader confirmed deletion of the group, and the group is not yet deleted.

#### Scenario:
1. When user logs in,
2. The number icon on the navigation bar informs the user the number of not will-be-deleted-groups and will-be-deleted-groups where the user belongs.
3. When user redirects to myPage, 
4. The user can check the change of the color of will-be-deleted groups, different from normal groups.
5. When the payday of a given will-be-deleted group comes, the group icon is deleted, and the number icon decreases.

#### Acceptance Test:
* **Given** a logged in user who is a member of a group whose ‘will_be_deleted’ field is set true.
* **When** the user logs in and redirects to any page,
* **Then** the system gets the number of groups of which the ‘will_be_deleted’ field is set true, and of which the user is a member, from the DB.

### Story #8<br />
#### Meta Specs:
* Feature: Group Search
* Actor: Those who want to search for groups
#### Scenario:
1. User wants to search for some groups in the group list page.
2. User types some keywords in the search engine, or types nothing
3. User also can click the Filter button.
4. If the user clicks the filter button, a filter list opens in the group list page.
5. The filter list has several categories in a row, and each category has several keywords, or ranges.
6. User can click the checkbox in some categories(ex: OTT, membership, public/private, etc), or set a range in other categories(ex: fee, time span, # members). the user can click multiple keywords in a category.
7. User can click the ‘Search’ button with search keyword and filters.
8. If the user clicks the Search button, groups satisfying the condition are listed in the group list page.
9. If there is no group for the condition, ‘No group’ message appears on the list.
#### Acceptance Test:
* **Given** that the user has set some filters,
* **When** the user clicks on Search button, 
* **Then** the system should show the filtered group list from the database

### Story #9 <br />
#### Meta Specs:
* Feature: Group Join
* Actor: Those who want to join a new subscription group
* Precondition: User is not a member of the target group
#### Scenario:
1. User watches the group list page and chooses a group that the user wants to join.
2. User clicks the group on the group list page.
3. If the group is ‘private’, a prompt comes up and the user should type the right password in it.
4. User is redirected to the group detail page and reads details of the group.
5. Since the user has not joined the group, there is a ‘Join’ button rather than an ‘Exit’ button.
6. If the group is full, the ‘Join’ button is not activated.
7. User can click the ‘Join’ button If the user is satisfied with the condition of the group.
8. If the user clicks the button, the user joins the group. The user is still in the group detail page.
#### Exceptions:
* The password user typed in is wrong
* Another user joins before the user clicks the join button
#### Acceptance Test:
* **Given** the user is satisfied with the condition,
* **When** the user clicks on Join button, 
* **Then** The system updates the participant list of the target group, and the group list of the user in the database, and the user may view the target group in his/her myPage, and view the updated participant list, exit button in the group detail page
 
 
### Story #10 <br />
#### Meta Specs:
* Feature: Manage groups that users are currently joining
* Actor: Those who want to manage groups and check payment date
* Precondition: User is on “My Page”, and user should be already joining at least 1 group.
#### Scenario:
1. User enters “My page”.
2. User can see personal infos like email and username.
3. Underneath personal infos, the user can see a list of groups that he/she is currently joining on the left side of the page.
4. System provides a list of groups with group name, OTT type, group maintenance period and price.
5. If the user is a group leader, there is a crown icon on the left side of the component.
6. When the user clicks one of the groups, the user is redirected to the “Group detail page” page.
7. On the Right side of the page, there is a calendar which provides the user with next payment infos.

### Story #11<br />
#### Meta Specs:
* Feature: Quit group
* Actor: Those who want to leave group
* Precondition: User is currently joining a group, and is not a group leader.
* Trigger: click “Leave Group” button on “Group detail Page”
#### Scenario:
1. User that is one of group members(not group leader) can see red “Leave Group” button on “Group detail page”
2. When the user clicks the button, a new modal pops up and asks the user to leave the group for sure.
3. If the user clicks “yes”, user can leave the group.
4. if the user clicks “no”, the modal would be just closed.
#### Acceptance Test:
* **Given** that the user that is one of group members(not leader) is on the “group detail page” 
* **When** the user clicks on the “leave group” button and clicks “yes” on the modal
* **Then** the user’s info is deleted from the group database, and that group can recruit a new member.

### Story #12<br />
#### Meta Specs:
* Feature: Content recommendation
* Actor: Those who want to get content recommendation
* Precondition: A User is in “Main Page Content tab”
#### Scenario:
1. Users click the content tab button in “Main Page”, then Main Page will be shifted to Content.
2. According to user's favorite content info, system will recommend about 5 movies to user
3. when user clicks one of recommended content, then user will be redirected to content detail. 
#### Exceptions:
* There is no such movie that matches the user input.
* There is no user’s favorite content info

### Story #13<br />
#### Meta Specs:
* Feature: Check user’s favorite contents
* Actor: Those who want to manage their favorite contents
* Precondition: User is on “My Page”, and user should have at least one favorite contents

#### Scenario:
1. User enters “My page”.
2. Underneath personal infos, groups lists and calendar, users can see contents that they have marked as favorites.
3. When users click one of favorite contents, they will be redirected to content’s detail page.

### Story #14 <br />
#### Meta Specs:
* Feature: Content Detail
* Actor: Those who want to get detailed information about a content.
#### Scenario:
1. User clicks a content in any page,
2. Then the user redirects to the detail page of the selected content.
3. The page contains content title, content poster, content description, supporting platforms information, Favorite button, Favorite count, user reviews, user review input, back button, so the user can read all the information on the page.
4. If User has clicked the Favorite button odd times before, the button Icon is filled.
5. If User has clicked the Favorite button even times(including zero time) before, the button Icon is not filled.
6. If User clicks a back button, then the user redirects to the previous page.

#### Exceptions:
* DB has the content information partially

### Story #15 <br />
#### Meta Specs:
* Feature: Content Favorite Check
* Actor: Those who want to set Favorite on a content.
* Precondition: a user is at a content detail page, and has not set favorite(or canceled favorite) on the content.

#### Scenario:
1. The Favorite button icon is not filled.
2. User clicks the Favorite button in the content detail page
3. Then the icon is filled, and the favorite count gets +1.
#### Acceptance Test:
* **Given** the user has not set favorite to the content
* **When** the user clicks the button
* **Then** the system updates the content favorite count field, and user-content relation. 

### Story #16 <br />
#### Meta Specs:
* Feature: Content Favorite Uncheck
* Actor: Those who want to reset Favorite on a content.
* Precondition: a user is at a content detail page, and has set ‘favorite’ on the content.
#### Scenario:
1. The Favorite button icon is filled.
2. User clicks the Favorite button in the content detail page
3. Then the icon is set not to be filled, and the favorite count gets -1.
#### Acceptance Test:
* **Given** the user has set favorite to the content
* **When** the user clicks the button
* **Then** the system updates the content favorite count field, and user-content relation. 

### Story #17 <br />
#### Meta Specs:
* Feature: Write Review
* Actor: Those who want to write a review for a movie.
* Precondition: A user is at the movie detail page.

#### Scenario:
1. Below movie detail, the user can write a movie review in the blank space.
2. User clicks the Write button.
3. User’s review is shown on the page with the user’s name.

#### Acceptance Test:
* **Given** the user has entered a movie detail page
* **When** the user writes review and clicks write button
* **Then** the system creates a new review in DB with the user info related.

### Story #18 <br />
#### Meta Specs:
* Feature: Edit Review
* Actor: Those who want to edit a review that they wrote for a movie.
* Precondition: A user wrote a review for a movie and is on that movie’s detail page.
#### Scenario:
1. User clicks the Edit button next to the review the user wants to edit.
2. User edits the content of the review in the input space, filled with the user's previous written review.
3. When the user is done editing, the user clicks the write button.
4. User’s edited review is shown on the page.
#### Acceptance Test:
* **Given** the user has written a review for a movie and entered that movie’s detail page
* **When** the user clicks edit, the input space filled with the user's previously written review appears. 
* **When** user edits review and clicks write button
* **Then** the system updates the review’s content in DB and immediately shows the modified review on the page.

### Story #19 <br />
#### Meta Specs:
* Feature: Delete Review
* Actor: Those who want to delete a review that they wrote for a movie.
* Precondition: A user wrote a review for a movie and is on that movie’s detail page .
#### Scenario:
1. User clicks the Delete button next to the review the user wants to delete.
2. The review is removed from the page right away.
#### Acceptance Test:
* **Given** the user has written a review for a movie and entered that movie’s detail page
* **When** the user clicks delete
* **Then** the system deletes the review from DB and immediately removes it from the page.<br /><br />


## User Interface Requirements<br />
**Interface overview (built with Figma) : [link](https://www.figma.com/proto/p2QpjLgPHn0shFwRTQITSk/소개원실?page-id=0%3A1&node-id=2%3A2&viewport=241%2C48%2C0.06&scaling=min-zoom&starting-point-node-id=2%3A2)**
### Information & Interactions for major views
![UI Specification_1](https://github.com/swsnu/swpp2021-team8/blob/master/UI/Screen%20Shot%202021-10-14%20at%2010.01.18%20PM.png)
![UI Specification_2](https://github.com/swsnu/swpp2021-team8/blob/master/UI/Screen%20Shot%202021-10-14%20at%201.28.47%20PM.png)
![UI Specification_3](https://github.com/swsnu/swpp2021-team8/blob/master/UI/Screen%20Shot%202021-10-14%20at%201.28.56%20PM.png)
### User Flows for major Tasks
* **Story#4** Create a new group
![UI Specification_4](https://github.com/swsnu/swpp2021-team8/blob/master/UI/Create%20Group.png)
* **Story#5** Edit a group
![UI Specification_5](https://github.com/swsnu/swpp2021-team8/blob/master/UI/Edit%20Group.png)
* **Story#8** Join a group
![UI Specification_6](https://github.com/swsnu/swpp2021-team8/blob/master/UI/Join%20Group.png)
* **Story#10** Quit my group
![UI Specification_7](https://github.com/swsnu/swpp2021-team8/blob/master/UI/Quit%20Group.png)
* **Story#11** Get contents recommendation
![UI Specification_8](https://github.com/swsnu/swpp2021-team8/blob/master/UI/Get%20contents%20recommendation.png)


