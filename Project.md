## Problem Statement:
This project is a MEAN stack Web application to provide platform to philanthropic people to help non-profit organizations with online donations. A donor can search, bookmark, add to wishlist and comment on project. Also, they can follow each other to see their favorite projects. A donor can donate to any project he cares about. A representative of non-profit organization can create volunteer opportunity for his organization project in which donor can choose to participate.

The donors can search for active projects according to keywords, country, and causes and also by organization. A donor can support any organization by giving donations to the active project of his choice and causes he care about. Also, he can search for opportunities created by the representatives of non-profit organization and can participate to volunteer. A donor can add any projects to favorites and wishlist. The donors can follow each other to see their favorite projects and can also give comment on projects.



## Domain objects:
1.	Non-profit organization
2.	Donation
3.	Projects
4.	Comments on projects
5.      Volunteer Opportunities
6.      Favorites
7.      Wishlist     

## Human Users:
1.	Philanthropist
2.	Non-profit Organization Representative
3.	Admin

## Goals:
1.	Philanthropist:
•	Gets a platform to help the one in need.
•	Can support the causes for which he cares about.
•	Can discover volunteer opportunities.	
•	Can review/comment the project from his experience with it.

2.	Non-profit Organization
•	Gets an online platform to raise funds for the organization.
•	Can help raising poor people/animals/birds.
•	Can post the volunteer opportunities to let interested people know about it and helps them in fundraising.

## Relationship:

### User to User
1.	Philanthropist:
•	One Philanthropist can donate in many organizations or projects.
•	One Philanthropist can follow another donor and view his followers, following and favorites.
•	One Philanthropist can view another Philanthropist.
•	One Philanthropist can review/comment many organizations.

2.	Non-profit Organization Representative
•	One organization can have many donors.
•	One organization can have many volunteers.


### User to Domain Objects:
1.	Philanthropist:
•	One Philanthropist can support many causes.
•	One Philanthropist can add any number of projects to wishlist.
•	One Philanthropist can add any number of projects to his favorites list.
•	One Philanthropist can donate any time to any project.
•	One Philanthropist can search for categories of causes, events and organization to support them.

2.	Non-profit Organization Representative
•	One organization can organize many volunteer opportunities.
•	One organization can support many causes.


### Domain Objects to Domain Objects:
1.	Non-profit Projects
•	Can be categorized into many causes.
•	Can have many reviews/comments.
•	Can be added to favorites.
•	Can be added to wishlist.

2.	Categories
•	Has many projects .
•	Has many causes.

3.      Favorites
•	Many projects can be added in favorites .

4.     Wishlist
•	Many projects can be added to wishlist .

5.    Donation
•	Donation can be made to any number of projects.

6.	Reviews/Comments of projects
•	Can have many comments. 
•	Many reviews/comments can be given to one organization.