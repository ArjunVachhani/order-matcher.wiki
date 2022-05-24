### Where does order-matcher stores order?
Order matcher stores orders in-memory for best performance.

### How to re-initialize order-matcher after restart?
Again adding open orders will result in same state before restart.

### Does order-matcher maintains/keep track balance?
No order matcher does not maintain/keep track balance or update balance. Proper balance check should be made before adding order to order matcher. On cancel and order match event update balance accordingly.

### Is order-matcher multi-threaded?
No order-matcher is not multi threaded, MatchinEngine is not thread safe(single threaded). For better performance IO can be handled by separate thread and order-matching can be handled by separate thread.

### How to have multiple markets
One instance of MatchingEngine will handle one market, Create one instance of MatchineEngine for each market. suppose you have 25 markets then you need to create 25 instances.