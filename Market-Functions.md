**[Offical Documentation](https://huobiaustralia.readme.io/docs/rest-api-reference#section-market-api)**

### History Candlestick Data
- [`historyKline(symbol: string, period: MarketHistoryKlineType, size?: number): Promise<MarketHistoryKline>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-get-market-history-kline-get-candlestick-data)

### Ticker
- [`detailMerged(symbol: string): Promise<MarketDetailMerged>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-get-market-detail-merged-get-ticker)

### Order Book
- [`depth(symbol: string, type: MarketDepthType): Promise<MarketDepth>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-get-market-depth-market-depth)

### Previous Trade
- [`trade(symbol: string): Promise<MarketTrade>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-get-market-trade-trade-detail)

### Recent Trades
- [`historyTrade(symbol: string, size?: number): Promise<MarketHistoryTrades>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-get-market-history-trade-orderbook)

### Daily History
- [`detail(symbol: string): Promise<MarketDetail>`](https://huobiaustralia.readme.io/docs/rest-api-reference#section-get-market-history-trade-orderbook)
