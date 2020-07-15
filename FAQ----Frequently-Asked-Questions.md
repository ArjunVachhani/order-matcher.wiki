### Where does order-matcher stores order?
Order matcher stores orders in-memory for best performance.

### How to re-initialize order-matcher after restart?
Again adding open orders will result in same state before restart.

### Does order-matcher maintains/keep track balance?
No order matcher does not maintain/keep track balance or update balance. Proper balance check should be made before adding order to order matcher. On cancel and order match event update balance accordingly.
