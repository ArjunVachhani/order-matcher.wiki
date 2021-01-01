## Terminology

### Order
Order is an intent to buy or sell a specific quantity of stock. The order includes information such as OrderId, Price, Quantity, Side(buy/sell), etc.


### PriceLevel
PriceLevel or DepthLevel is a collection of orders at the same price. One PriceLevel can contain one or multiple orders at the same price. PriceLevels are maintained for Open orders as well as Stop Orders.

### OrderBook
OrderBook maintains a list of open orders. One OrderBook contains 4 List of PriceLevels. each PriceLevel can have one or more orders. 

 1. Bid Side Price Levels
 2. Ask Side Price Levels
 3. Stop Bid Price Levels
 4. Stop Ask Price Levels

### MatchingEngine
MatchingEngine is responsible for order execution. Each MatchingEngine Instance internally maintains OrderBook. it exposes method to add new order and cancel the order. it also triggers events when order is matched, moved out of stop side(stop bid,stop ask) and placed to open order(bid, ask) side and when order is canceled.

### TradeListener