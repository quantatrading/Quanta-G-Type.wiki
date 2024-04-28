# Quanta G-Type Configuration Settings

Quanta G-Type is a versatile quant trading strategy designed for both long-term market range trading and high-frequency market making, with optional hedging capabilities on secondary exchanges. This detailed configuration guide aims to assist users in customizing the algorithm to fit their trading needs effectively.

## Basic Strategy Settings

### Auto Setup (AUTO_SETUP) - Default: true
- **Purpose**: Automatically configures trading parameters based on initial asset holdings, simplifying the setup process for new users.
- **Impact**: Facilitates ease of use by setting up trading parameters that are ideal for the current portfolio, reducing the need for manual configuration.

### Intervals (INTERVALS) - Default: "1%"
- **Purpose**: Defines the percentage above and below the mid-spread price where orders will be placed, affecting how spread out the orders are in the market.
- **Impact**: Controls trading aggressiveness and responsiveness to price changes, allowing for tighter or more spread out order placements to adapt to different market conditions.

### Lower Bound (LOWER_BOUND) - Default: [Empty]
- **Purpose**: Sets a defined lower trading limit for operations, acting as a safeguard against trading below certain price levels.
- **Impact**: Protects the strategy from executing trades in unfavorable market conditions, ensuring operations stay within profitable or safe market ranges.

### Upper Bound (UPPER_BOUND) - Default: [Empty]
- **Purpose**: Establishes an upper limit for trading, preventing transactions above this price point.
- **Impact**: Caps the trading range to avoid overexposure during highly volatile or unprofitably high-priced market conditions.

### Order Depth (ORDER_DEPTH) - Default: "1"
- **Purpose**: Determines the number of limit orders to place at each interval, influencing the liquidity provided by the strategy.
- **Impact**: Enhances market depth and potential order fill rates, allowing for a scalable response based on the trader's risk tolerance and market activity levels.

### Time Frame (PERIOD) - Default: 15
- **Purpose**: Selects the candlestick time frame for display in the GUI, aiding in visual market analysis.
- **Impact**: While the algorithm itself is timeframe agnostic, setting this parameter helps traders visually analyze market trends over preferred intervals.

### Min Volume to Sell (MIN_VOLUME_TO_SELL) - Default: 11
- **Purpose**: Specifies the minimum volume of trades, ensuring compliance with exchange trading minimums.
- **Impact**: Prevents the placement of orders that are too small to be accepted by the exchange, ensuring all trades meet market requirements.

## Trading Mode Settings

### Trading Mode (TRADING_MODE) - Default: auto
- **Purpose**: Allows selection between automatic, accumulation, decumulation, and rebalance trading strategies.
- **Impact**: Adapts the trading approach to either focus on asset accumulation, profit realization in base or quote currency, or maintaining a balance between the two, depending on market conditions and trader goals.

### HODL Mode (HODL_MODE) - Default: false
- **Purpose**: When enabled, this mode prevents selling assets when the market price is below recent highs, promoting asset accumulation.
- **Impact**: Potentially increases long-term profitability by reducing premature selling in downtrend conditions, aligning with a more conservative, long-term growth strategy.

## User Interface Settings

### Autoconfig GUI (GUI_AUTO_CONFIG) - Default: false
- **Purpose**: Automatically optimizes the GUI settings for the best user experience.
- **Impact**: Reduces the need for manual adjustments, providing an optimal visual setup from the start, enhancing user interaction with the trading interface.

### Show Grid Lines (SHOW_GRID_ORDER_LINES) - Default: true
- **Purpose**: Controls the visibility of grid lines on the trading chart, which represent trading intervals and boundaries.
- **Impact**: Aids in visual orientation, helping traders better understand the spatial distribution of orders relative to market prices.

### Show Order Lines (SHOW_ORDER_LINES) - Default: true
- **Purpose**: Toggles the display of order placement lines, providing a visual representation of where orders are positioned relative to the current market price.
- **Impact**: Enhances the user's ability to monitor active trading positions and adjust strategies promptly based on visual feedback.

## Advanced Settings

### Starting Account Value (STARTING_VALUE) - Default: [Empty]
- **Purpose**: Tracks the initial value of the trading account for performance evaluation.
- **Impact**: Offers a baseline for comparing current account performance against initial values, important for assessing the effectiveness of the trading strategy over time.

### Starting Base Balance (STARTING_BASE) - Default: [Empty]
- **Purpose**: Records the starting amount of BASE currency to monitor its performance independently.
- **Impact**: Enables detailed tracking of how the BASE currency's value changes over time, helping in strategic adjustments.

### Starting Quote Balance (STARTING_QUOTE) - Default: [Empty]
- **Purpose**: Notes the initial amount of QUOTE currency, used for performance analysis.
- **Impact**: Assists in detailed performance tracking and strategic decisions by monitoring the initial and ongoing value of QUOTE currency.

### Entry Price (ENTRY_PRICE) - Default: [Empty]
- **Purpose**: Establishes the market entry price at the start of the trading strategy to benchmark future performance.
- **Impact**: Critical for assessing how well the trading strategy performs compared to the market conditions at the start.

### Rebalance Hysteresis (HYSTERESIS) - Default: "2"
- **Purpose**: Sets a threshold for rebalancing the portfolio, preventing too frequent or unnecessary rebalancing.
- **Impact**: Ensures that rebalancing only occurs when significant deviations in value are observed, minimizing transaction costs and potential disruption to the asset allocation.

### Ignore Trades Before (IGNORE_TRADES_BEFORE) - Default: [Empty]
- **Purpose**: Excludes all trading data before a specified timestamp to focus analysis on relevant trading data.
- **Impact**: Enhances strategy effectiveness by disregarding outdated or irrelevant market data, focusing on current conditions for decision-making.

### Verbose Mode (VERBOSE) - Default: true
- **Purpose**: Enables detailed logging of trading activities, providing in-depth information for analysis.
- **Impact**: Useful for troubleshooting and refining strategies, offering insights into the algorithm's decision-making process.

### Store Indicators (STORE_INDICATORS) - Default: false
- **Purpose**: Allows for the storage of selected trading indicators for later analysis or external use.
- **Impact**: Provides valuable data for further analysis, helping to refine strategies or develop new ones based on past performance.

### Store Break Even Price (STORE_UNIT) - Default: false
- **Purpose**: Keeps a record of the break-even price after each trade, offering a reference for evaluating the efficiency of trades.
- **Impact**: Important for understanding at what price levels trades become profitable, guiding future trading decisions.

### Store Trade Profit (STORE_TP) - Default: false
- **Purpose**: Logs the profit or loss from each trade, providing a clear financial outcome for each transaction.
- **Impact**: Essential for performance evaluation, helping to identify which trades are contributing most to overall profitability.

### Store Inventory Unrealized PNL (STORE_INV) - Default: false
- **Purpose**: Tracks unrealized profit and loss of inventory for external analysis.
- **Impact**: Critical for ongoing assessment of open positions' profitability, offering insights into potential future gains or losses.

### Balance Output (BALANCE_OUTPUT) - Default: false
- **Purpose**: Enables real-time tracking of account balances, recording changes per trading tick.
- **Impact**: Facilitates thorough financial monitoring and analysis, enhancing transparency and control over account assets.

### Reset Orders (RESET_ORDERS) - Default: false
- **Purpose**: Forces a refresh of all current orders to realign with updated strategy parameters.
- **Impact**: Ensures orders remain relevant to current market conditions, avoiding stale or ineffective orders that could affect trading performance.

### Recreate Price Grid (RECREATE_GRID) - Default: false
- **Purpose**: Clears and rebuilds the price grid based on the latest market data and strategy settings.
- **Impact**: Adjusts order placements to align with new trading parameters, essential for maintaining effectiveness in dynamic markets.

### Kill Switch Active (KILL_SWITCH) - Default: false
- **Purpose**: Activates a safeguard that halts all trading if market prices move beyond predefined thresholds.
- **Impact**: Protects against extreme market volatility, ensuring that trades do not occur under potentially harmful conditions.

### Reset Kill Switch (KILL_SWITCH_RESET) - Default: false
- **Purpose**: Resets the kill switch mechanism after it has been triggered to resume trading.
- **Impact**: Allows trading to continue after extreme market conditions have stabilized, ensuring the strategy can capitalize on new opportunities.

### Reset Support Resistance Candles (RESET_SUPRES) - Default: false
- **Purpose**: Refreshes the candle data used to calculate support and resistance levels in Market Maker mode.
- **Impact**: Ensures technical analysis is based on the most current data, improving the accuracy of support and resistance determinations.

### Buy Enabled (BUY_ENABLED) - Default: true
- **Purpose**: Allows the user to enable or disable the initiation of buy orders.
- **Impact**: Provides control over when the strategy can enter new positions, essential for managing investment exposure.

### Sell Enabled (SELL_ENABLED) - Default: true
- **Purpose**: Allows the user to enable or disable the initiation of sell orders.
- **Impact**: Grants the ability to halt or continue selling assets based on strategic needs or market conditions.

### Watch Mode (WATCH_MODE) - Default: false
- **Purpose**: Enables a non-interactive mode where the strategy can be observed without executing actual trades.
- **Impact**: Useful for testing and monitoring the strategy's decisions without financial risk, ideal for tweaking settings before going live.
