POS Awesome supports the Bach and Serial numbering features of ERPNext. It also makes it much easier to use.

***
# BATCH
At Point of Sale when you pick a Batch Item POS Awesome automatically expands the item in the shopping cart. This is because it knows you will have to pick the batch number.

![](https://github.com/yrestom/POS-Awesome/blob/master/wiki_images/batch.PNG)

You pick a batch number and continue with the transaction

Note that it is possible to automate the batch picking system. In POS Profile you can check the "Auto set batch" option. If this is checked POS Awesome will automatically chose the batch with the nearest expiry data at check out. This is automated and not within the control of the Cashier

### Batch based Pricing

Retailers sometimes find themselves in a situation where some batches are short dated (about to expire) and they want to push them out as quickly as possible. One of the ways to do this is to reduce the price of the batch compared to other batches of the same item.

POS Awesome allows you to do this using the batch based pricing feature in the batch 

![](https://github.com/yrestom/POS-Awesome/blob/master/wiki_images/batch%20price.PNG)


In the example above the the real item price is 7.5, we have however reduced the batch price to 4.0 because it is short dated.

At point of sale it is possible to have the same item in the same cart but with two different prices because the two batches have different prices.

An example is shown below 

![](https://github.com/yrestom/POS-Awesome/blob/master/wiki_images/batch%20pricing%20show.PNG)

Note that Batch based pricing will not work if the "Auto Set Batch" option is checked in the POS Profile
