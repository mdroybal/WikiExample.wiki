Requirements Template
[FURPS+ Requirements Template (functionality, usability, reliability, performance, scalability)]
PROJECT TITLE: Grocery Getter
PROJECT DESCRIPTION (NARRATIVE)
A web based application that helps users create, read, update, and delete shopping lists. The application keeps track of a collection of items and their respective cost. A user assembles a shopping list by selecting items from the item collection. The application should display the items in a shopping list as well as the total cost of all its items. Users should be able to save shopping lists for reuse with the ability to slighty modify its items. Items can be created, read, updated and deleted from the item collection. The cost of each item in the collection can be associated with multiple stores. For example, coffee at a Walgreens costs $5 while coffee at Whole Foods costs $10. Given an item collection, the program should allow users to load or create a shopping list. The application should provide an optimized shopping trip. An optimized shopping trip identifies the lowest total cost for all items in a list then informs the user which store(s) to visit for specific items.


FUNCTIONAL REQUIREMENTS (what the program should do?)
User’s List
Create
Update
Add/Remove
Groceries List
Item Sort (Store/Name/Type/Price)
USABILITY REQUIREMENTS (what the program should look like?)

Home Directory
            (List Name)
Groceries List
Dental List
Electronic Lists
Whoisit?’s List

Home Directory
            (Special Functions)
Store List
Price Search (Item)
StoresNearYou
Users can create multiple files with different focus or categories.
Should the user desire a list of every item from a certain store, the directory can grab all items FROM their pre-made lists and sort items by store and not by named file directory.
On the second home directory, users can find all prices on a specific item from a nearby store OR a group of preferred store based on stores in file lists.
With the StoersNearYou, Users can search for stores in a specified distance of a given address and look at their descriptions with the use of dropdown. Perferably, it can sort by the type of store.

List Name
Store
Hidden Item Name
Hidden Description/Image
List is organized by the file name.
Users can decide on going to multiple stores or a single one for their supplies.
With a drop-down list function, users can click on the store to find the list of items user is willing to buy from the store
Under a drop-down list function, users can create a personal description of the product and add an image to help speed up the search on the product.

Special Functions(Store Lists)
Sort by Stores
Sort Items placed under the store with its own catergories.

RELIABILITY REQUIREMENTS (how reliable the system should be?)
The system should never be down and should have mobile app to support limited functionality in case of limited internet access

PERFORMANCE REQUIREMENTS (how efficient should the system be?)
The system should scale to support 10,000 concurrent users


SUPPORTABILITY REQUIREMENTS (how easy should the system be to support?)
Users 

DESIGN REQUIREMENTS (design constraints?)
IMPLEMENTATION REQUIREMENTS (contraints on the way the software is built)
INTERFACE REQUIREMENTS (interfaces with other systems?)
Django 2.0
Python 3
PostgreSQL

PHYSICAL REQUIREMENTS (hardware requirements?)

BASIC USE CASES (identify specific interactions with the system):
use case title: a label
actor: what user or system component is performing the action
goal/task: what is the goal/task the actor is performing
USER STORIES (identify use of the system from user's point of view):
role and action

