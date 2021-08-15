**Business Process Understanding**

Product pricing is one of the most crucial elements to success of any product. It impacts companies finance, brand perception, customer loyalty and so on. You price a product too low and you leave money on the table. You price it too high and you risk losing on customer. 

In traditional economics, impact of pricing on a product is measured by its price elasticity curve. A price elasticity curve provides the relationship of demand for a product and its price. For a normal good demand increases as price decreases. Below is a typical price elasticity curve. 

![image](https://user-images.githubusercontent.com/37473989/127761263-9aa393a2-4d93-4cef-8582-06fdac68e80f.png)

Firms need to have as much information as possible about how consumers will respond to price changes. For example, costs may rise as a result of an unforeseen change in import prices, or through a change in the exchange rate, and firms need to make a judgment about whether to raise (or lower) price.

**Usage of Price Elasticity Modelling**

Retail stores use Price Elasticity models across various dimensions like product pricing, High-Low pricing/promotions, waste optimization, markdown optimization etc. Companies may need to adjust product prices due to multiple push and pull factors like market competition, changes in product cost impacting profitability, product sales trends, changes in market share of key products, wastage etc. 

Each of these factors would impact product pricing differently. For eg pricing to counter competitor prices has lower dependence on profitability and higher dependence on customer preference towards the product. Budget constraints also play a big role in this. Consideration also is to be given to price wars which is more of a game theory problem. On the other hand, wastage is a profitability maximization problem wherein we need to price the products so that profit is maximized. This is very common for food product wherein products are priced based on quality and days to expiry. 75-90% discounts are not uncommon among such products to drive last mile consumption.

**Pricing as a Science**

Product price elasticity depicts the relationship between volume of the product and its price. Lets start with a basic price elasticity model. We will use the Electronic products prices dataset for the analysis [not using the original dataset due to data privacy rules but the concepts remain the same] 

Link - https://www.kaggle.com/datafiniti/electronic-products-prices

The dataset is a timeseries data spanning two years for multiple products for one retail chain. Generally a time horizon of 2-3 years is ideal so that one does not overfit the data on older trade patterns. COVID has created new challenges in data handling as for most products pre-COVID trends do not necessarily hold true.

Price Elasticity Model
Link to Jupyter notebook - 
