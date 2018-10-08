**[Offical Documentation](https://huobiaustralia.readme.io/docs/rest-api-reference#section-trade-api)**

### Make an Order
- [`ordersPlace(symbol: string, type: TradeOrdersPlaceTypeType, accountId: string, amount: string, price?: string, source?: TradeOrdersPlaceSourceType): Promise<TradeOrdersPlace>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-post-v1-order-orders-place-make-an-order-in-huobi-com-au)

### Cancel Order
- [`ordersSubmitCancel(orderId: string): Promise<TradeOrdersPlace>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-post-v1-order-orders-order-id-submitcancel-request-for-cancelling-an-order)

### Batch Cancel Orders
- [`ordersBatchCancel(orderIds: string[]): Promise<TradeOrdersBatchCancel>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-post-v1-order-orders-batchcancel-batch-cancel)

### Get Order Information
- [`order(orderId: string): Promise<TradeOrder>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-get-v1-order-orders-order-id-get-order-info)

### Get Order Match Results
- [`orderMatchResults(orderId: string): Promise<TradeOrderMatchResults>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-get-v1-order-orders-order-id-matchresults-get-order-matchresult)

### Get Orders List
- [`orders(symbol: string, states: TradeOrderStatesType[], accountId?: string, types?: TradeOrderTypesType[], startDate?: string, endDate?: string, from?: string, direct?: TradeOrderDirectType, size?: string): Promise<TradeOrders>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-get-v1-order-orders-get-order-list)

  


