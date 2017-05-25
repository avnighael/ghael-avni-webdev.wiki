## Problem Statement:
This project is a MEAN stack Web application to provide platform to philanthropic people to help non-profit organizations with online donations. The people can support any organization and causes they care about and can raise needful. Any individual can add join and raise the fund for themselves or for charity or build/connect to a non-profit organization. The users can also find the charity or non-profit events happening near them if he is interested in personally attending the event.

## Domain objects:
1.	Non-profit organization
2.	Categories
3.	Causes and events
4.	Reviews of Organization

## Human Users:
1.	Philanthropist
2.	Non-profit Organization
3.	Needful Individual

## Goals:
1.	Philanthropist:
•	Gets a platform help the one in need.
•	Can support the causes for which he cares about.
•	Can discover such non-profit events near him.
•	Can join the no-profit organization to help others.
•	Can review the organization from his experience with it.

2.	Non-profit Organization
•	Gets an online platform to raise fund for the organization.
•	Can help raising poor people/animals/birds.
•	Can post the non-profit events to let interested people know about it and helps them in fundraise.

3.	Needful Individual
•	Can create a fundraiser.
•	Connect to nonprofit organization to ask for help.
•	Can join the no-profit organization to help others.

## Relationship:

### User to User
1.	Philanthropist:
•	One Philanthropist can donate in many organizations or to individuals.
•	One Philanthropist can join many organizations.
•	One Philanthropist can review many organizations.

2.	Non-profit Organization
•	One organization can have many donors
•	One organization can support many needy individuals

3.	Needful Individual
•	One individual can Connect to many nonprofit organization to ask for help.
•	One individual Can join many no-profit organization to help others.

### User to Domain Objects:
1.	Philanthropist:
•	One Philanthropist can support many causes.
•	One Philanthropist can search for categories of causes, events and organization to join and support.

2.	Non-profit Organization
•	One organization can organize many events.
•	One organization can support many causes.

3.	Needful Individual
•	One individual can create many fundraisers.
•	One individual can search for categories of causes, events and organization to join or ask for help.


### Domain Objects to Domain Objects:
1.	Non-profit organization
•	Can organize many causes and events.
•	Can be categorized into many causes.
•	Can have many reviews.

2.	Categories
•	Has many organizations
•	Has many causes and events

3.	Causes and events
•	One event can be organized by one or more organizations.
•	One Cause and events fits in one category.

4.	Reviews of Organization
•	Can have many comments. 
•	Many reviews can be given to one organization.