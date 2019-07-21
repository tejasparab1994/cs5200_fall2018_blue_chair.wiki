### Class Diagram
![](https://github.com/sjson421/cs5200_fall2018_blue_chair/blob/master/UML%20Project%20(1).jpeg)

***


#### USER ROLES:
ROLE1: alice/alice => Registered User, ROLE2: bob/bob => Owner User, ROLE3: charlie/charlie => Critic User, ROLE4 => dan/dan => Advertiser User

**ROLE1: Registered User**
Alice is a registered user type who is the primary user of the website. On logging in, the user sees the home page wherein she can search a restaurant or search a user. If Alice decides to search for a restaurant, she can view the restaurant, review the restaurant and add the restaurant to her favorites. If she decides to search for a user, she may follow the user if the user type is critic or registered user, she may also look at their profiles and the reviews given by them. Apart from this, she can access her own profile and check the reviews given by her, the people she follows and the people who follow her. Alice may also choose to update her profile which can be accessed from the header which is common on every page, but she cannot change her user Type, the one that was selected during registration.

***
**ROLE2: OWNER USER**
Bob is a owner user type who is also a user of the website. On logging in, the user sees the home page wherein he can search a restaurant, view the advertisements or search a user. If Bob decides to search for a restaurant, he may view the restaurant and if the restaurant is not claimed by any user and if Bob hasn't claimed any other restaurant he may claim the restaurant. If he decides to search for a user, he may follow the user if the searched user is a critic and endorse the user if the user is an owner. Bob may also create events for the restaurant he owns/claims. Bob may also unclaim the restaurant he owns, update his profile which can be accessed from the header which is common on every page, but he cannot change his user Type, the one that was selected during registration.

***
**ROLE3: CRITIC USER**
Charlie is a critic user type who is also a user of the website. On logging in, the user sees the home page wherein he can search a restaurant, view advertisements or search a user. If Charlie decides to search for a restaurant, he may view the restaurant and on accessing the restaurant page, review the restaurant. If he decides to search for a user, he may look at the user profile and if the user if of type critic, he may also follow the user. In case, that the searched user is of owner type then the critic can endorse the owner. Charlie may update his profile which can be accessed from the header which is common on every page, but he cannot change his user Type, the one that was selected during registration. The critic may not update his company and position since that determines the critics authenticity.

***
**ROLE4: ADVERTISER USER**
Dan is an Advertiser user type who is a ternary user of the website. The advertiser needs to provide his credit card details and company name and his position while registering. On logging in, the user sees the home page wherein he can search a restaurant or search a user.  If Dan decides to search for a restaurant he may view the restaurant page. Similarly, he may view the profile of a user if he decides to search for a user. Dan may create advertisements through his profile page. These advertisements would be listed on the home page of the website. Dan may update his profile which can be accessed from the from the header which is common on every page but he cannot change his user Type, the one that was selected during registration. The advertiser may also not change his company name and position along with his card info to maintain his integrity throughout the website.