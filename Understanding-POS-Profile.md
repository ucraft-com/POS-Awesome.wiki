The POS Profile is the document that determines what a cashier can and cannot do at the point of sale.

A retail organisation can create multiple profiles based on the following 
* **No of Companies** - In a multi company retail organsiation, each company will need to have at least one profile as profiles determine which company and cost center the transactions will default to.
* **No of retail Locations** - each retail location will have a different profile as profiles determine which warehouse will be the source warehouse for items sold.
* **User rights allocation** - The profile governs the rights of the user, this rights cover things like ability to give discounts, credit sales, allow returns etc
* **Currency** - If a retail business is located in different countries with different currencies, the profile will determine the operational currency when the cashier logs in.

**Note the following**
* A user can be assigned to one or more PoS Profiles, if the user has the rights she can change the PoS profile when she opens the PoS page.
* Multiple users can be assigned to one profile
* POS Awesome uses the default ERPNext PoS Profile

**Creating a POS Profile**

To access the POS Profile list, go to: Home > POS Awesome > POS Profile

Click on "Add POS Profile".

**First Section of the POS Profile Page**

![](https://github.com/yrestom/POS-Awesome/blob/master/wiki_images/profile1.PNG)

Choose a name, default source warehouse, company and country for the profile. You can also choose a default customer (this comes up automatically at PoS and is usually the walk-in customer or guest customer)

**Second Section**

![](https://github.com/yrestom/POS-Awesome/blob/master/wiki_images/profile2.PNG)

* Allow User to Edit Item Discount - Check this box if you want users assigned this profile to be able to give discounts on an item by item basis
* Display Items in Stock - Check this box if you only want items with available quantity in the chosen warehouse to be displayed and available for sales. If checked any item with zero or negative on hand quantity will not show up in the item list, it will also not come up when scanned.
* Allow Partial Payment - If this box is checked Cashiers will be able to receive part payment from customers. If not checked the cashier will need to receive the complete invoice amount before she can submit the transaction.
* Allow Return - If checked the cashier will be able to do a return transaction
* Apply Customer Discount - POS Awesome makes it possible for you to give individual customers discounts. Go to the Customer master and key in the customer discount in the "Discount %" field. To ensure that this discount is applied at point of sale, the "Apply Customer Discount" must be checked in the cashiers' POS Profile. If not checked the discount will not be applied.
* Use Cashback - 






