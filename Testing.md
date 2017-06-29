**Use Case 1 - DETAILED Instructions to test user to user relation use case**

User follows/subscribe another user -> A donor can follow another user by first clicking on "Give" from menu bar, searching for project as described in Use Case 4 and 5, click on the donor's name which opens his page displaying his details and can click on "Follow" button to follow that user which toggles to "Unfollow" and can click on this button to unfollow that user.

**Use Case 2 - DETAILED Instructions to test user to domain object use case**

1. User comments on a project ->
i.  As described in Use Case 4 and 5 for donors users, user donor reaches till project page. On this page, in the comment section at the bottom the donor can post comments, view other user's comments and delete his own comments.

ii. As described in Use Case 4 and 5 for non-profits representatives users, they can reach till project details page. On this page, in the comment section at the bottom the donor can post comments, view other user's comments and delete his own comments.

 2. User participates to volunteer in opportunities -> After donor logins, user donor reaches till project page as describes in Use Case 4 and 5. On this page, if there is volunteer opportunity created for that project, it displays "I want to help" button, upon clicking donor is added to that opportunity volunteer list which he can view in his opportunities list. He can remove himself from volunteer list by clicking on "I don't want to continue to volunteer anymore" button on the opportunity page which he is volunteering for.

**Use Case 3 - DETAILED Instructions to test domain object to domain object use case**

1. Add a project to favorites -> After donor logins, after reaching to project page as described in User case 4 and 5, a registered donor can click on "Add to favorites" to add that project to his favorites list which then toggles the button and can remove from favorites by clicking on "Remove from Favorites" button.

2. Add a project to Wishlist -> After  donor logins, after reaching to project page as described in User case 4 and 5, a registered donor can click on "Add to Wishlist" to add that project to the wishlist bucket which then toggles the button and can remove from wishlist by clicking on "Remove from Wishlist" button.

3. Create a volunteer opportunity for project -> After  non-profit representative logins, after reaching to project page as described in User case 4 and 5, a registered non-profit representative can click on "Want Volunteers" and fill the details about the opportunities and can create a volunteer opportunity.

4. Edit/Delete volunteer opportunities -> After  non-profit representative logins, clicks on "Opportunities" from top menu bar, which renders the list of all created opportunities of that organization. On clicking on cog, opens the edit page where he can update the details of the opportunities. On clicking remove icon, deletes that opportunity from the project and organization.

**Use Case 4 - DETAILED Instructions to test searching a third party API and display summary results use case**

For Donors Users:
1. Search for project by keyword -> After donor logins, click on "Give" on menu bar and type keyword example "flood" and it will render the list of project related to the search query. OR can type query in input field "I care about" and hit search button to query project by keywords.

2. Search for project by country -> After donor logins, click on "Give" on menu bar and type iso country code example "IN" for India or "ZW" for Zimbabwe and it will render the list of project related to the search query.  Accepted ISO country codes are, 
AD, AE, AF, AG, AI, AL, AM, AN, AO, AR, AS, AT, AU, AW, AZ, BA, BB, BD, BE, BF, BG, BH, BI, BJ, BM, BN, BO, BR, BS, BT, BW, BY, BZ, CA, CD, CF, CG, CH, CI, CL, CM, CN, CO, CR, CS, CU, CV, CY, CZ, DE, DJ, DK, DM, DO, DZ, EC, EE, EG, EH, ER, ES, ET, FI, FJ, FM, FR, GA, GB, GD, GE, GF, GH, GI, GL, GM, GN, GP, GQ, GR, GT, GU, GW, GY, HK, HN, HR, HT, HU, ID, IE, IL, IN, IQ, IR, IS, IT, JM, JO, JP, KE, KG, KH, KI, KM, KN, KP, KR, KW, KY, KZ, LA, LB, LC, LI, LK, LR, LS, LT, LU, LV, LY, MA, MC, MD, MG, MH, MK, ML, MM, MN, MO, MP, MQ, MR, MS, MT, MU, MV, MW, MX, MY, MZ, NA, NC, NE, NG, NI, NL, NO, NP, NR, NZ, OM, PA, PE, PF, PG, PH, PK, PL, PN, PR, PS, PT, PW, PY, QA, RO, RU, RW, SA, SB, SC, SD, SE, SG, SI, SK, SL, SM, SN, SO, SR, ST, SV, SY, SZ, TC, TD, TG, TH, TJ, TL, TM, TN, TO, TR, TT, TV, TW, TZ, UA, UG, US, UY, UZ, VC, VE, VG, VI, VN, VU, WS, YE, ZA, ZM, ZW

3. Search for project by causes -> After donor logins, click on "Give" on menu bar and type cause name example "education" and it will render the list pf project related to the search query. Accepted cause names are,
Animals
Children
Climate Change
Democracy and Governance
Disaster Recovery
Economic Development
Education
Environment
Microfinance
Women and Girls
Health
Humanitarian Assistance
Human Rights
Sport
Technology
Hunger
Arts and Culture
LGBTQ

3. Organization -> User can view organizations retrieved from API and view its details.

For Non Profit Representative Users:
After representative logins, he can click on "Project" on top menu bar and it displays the list of projects under her organization.

The local data includes the donation amount. The goal is fetched from API and as the users donates through website, updates the funding and remaining amount of project.

**Use Case 5 - DETAILED Instructions to test detail view of a search result**

After searching for project as described in Use Case 4, a user can then click on any project from the list which will render the page displaying the details of the project including its goal, funding and remaining and comment section to express its views about that project.

**Use Case 6 - DETAILED Instructions to test profile view providing access to user information and access to all data related to the user**

A Donor's profile -> A registered user if he is following another user,
 can view the followers, following,  and his favorites project list otherwise he can only view his follower and following list.

An anonymous cannot view donor's profile.

A Non-profit representative profile -> A registered user/anonymous can view the opportunities created by him.

Anonymous user can only search for project and view all organizations and opportunities in the system.

**Admin roles**
1. Admin can perform CRUD operations on all the users(types: Donor, Non-profit representative)
2. Admin can view, create and delete the donor's favorites list.
3. Admin can view, create and delete the donor's wishlist list.
4. Admin can view, create and delete the donor's followers list.
5. Admin can view, create and delete the donor's following list.
6. Admin can view, create and delete the donor's favorites list.
7. Admin can view and delete the comments from both types of users.
8. Admin can view, create and delete the volunteer opportunities list.
9. Admin can view the donation transaction list.