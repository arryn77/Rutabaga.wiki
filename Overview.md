# Overview - Main Features

Manage a household inventory, with a focus on grocery items.

Keep a Recipe Book.

Track meals to be prepared.

Generate Shopping Lists.

Use the Daily report to change meals on the fly.

Get alerts about when it's time to prepare a meal, start a defrost, or go to the store.

## Household Inventory
* Track the availability of common foodstuffs and other supermarket items in the home.
* Set min and max stock levels
* Track details like: expiration dates, Food category, store to buy from, minimum usage unit (opening a beer assumes the whole unit is used)
* Set average usage rates (drink one bear a day on average? deduct them automatically)
* On-the-fly per-item updates
* Track actual usage vs. projected usage to improve over time.
* Drill Down Editor
## Recipe Book
* Create recipes telling the system about what ingredients are used.
	* What item from the inventory, and the amount needed.
	* Temporal notes, such as "pull beef out for defrost, 5 hours prior", "pre-heat grill, 30 minutes prior", "cook chicken, 24 hours prior"
* Create Meals telling the system what recipes are used.
	* Classify as Breakfast, Lunch, Dinner, Snack, etc...
## Meal Planner
* Create a daily template:
	* Typical mealtimes and types.
	* Average usage items (.5 Roll toilet paper per day, .25 L Milk)
	* Weekday / Weekend template
* Plan out meals in advance using a calendar interface
* Create a basic-month long plan and put it on repeat
* Set the planned shopping days for each store
## Shopping Assistant
* Generate a shopping list based on the current stock levels and the meal plan projections.
	* Per store.
	* Meet min / max values or alert when out of range
	* Add/remove items to the list
	* "Purchased All" function to add all items to inventory in one press.
	* add partial new data points with prompting to fill out details later.
		* in the store, want to grab a new bag of chips, just enter "Doritos" in a blank spot, not fill out details
		* later, at home, occasional note comes up "Hi, I notice you didn't tell me much about your Doritos? Is now a good time?"
		* much later "Hi, I see you haven't touched your Doritos!? Are they all eaten?"
* Show / edit list on mobile screen, or export to file.
* Emergency Run Create a custom shopping list on the fly with minimal information. 
* Probably other automations
## Daily Report
* previous / next day navigation
* Show / edit the meal plan for the day.
* Confirm that a meal was prepared, consuming the items from inventory
* Confirm a prior step was taken.
* spoiler link to show average usages
* access to Shopping lists for the day.
* warning if some ingredient is missing, or a prior step was missed, other possible problems
## Meal Report
* Show / edit what recipe items are included for a meal event
* recipe spoiler links down to ingredients list
## Alert Services
* upcoming meal reminder
* Prior Step reminder
* Shopping Reminder
* Item low / out of stock / expiration notice
* periodic low-priority data entry prompts 
	* see Doritos, above
	* random stock checks ("Are you near the fridge? Got about 3 sticks of butter? (Yes/No)")