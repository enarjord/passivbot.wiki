**Configuration**  

This page expunges on the README.md explanation of each backtesting configuration variable. This may be helpful when determining what settings to use when editing your backtesting_settings file. Each variable is listed in the order that it appears in the settings file.  

***

**"session_name":**

The session name holds the arbitrary name of this particular backtest. This can be whatever you want, without spaces or substituting underscores. When the results of the backtest are saved, they will be saved in a folder with the session name for later reference. Changing the session name between different backtests allows easy specification of what each backtest does.

From the README:  

    "session_name": "unnamed_session",       # arbitrary name.


**"exchange":**

The exchange variable determines where the price data is fetched from and which API keys are used. This can either be "binance" or "bybit". Use no capital letters when specifying the exchange.

From the README:

    "exchange": "binance",


**"symbol":**

The symbol variable determines which coin pair PassivBot will trade on. When specifying the symbol, don't use a slash, space, or other separator. On Binance, an example would be "BTCUSDT", wheras the ByBit Inverse is "BTCUSD".

From the README:  

    "symbol": "XMRUSDT",


**"n_days":**  

The days variable determines how many days of backward price history, starting from the current date, the backtester will download and test. Longer timeframes (100+ days) can take longer to download and process, so set this variable bearing that in mind. More consistent backtests generally take a larger sample size (more days) and more iterations.

From the README:

    "n_days": 41,                            # n days to backtest


**"starting_candidate_preference":**  

The starting candidate preference variable tells the backtester where to begin backtesting. The preference order is from left to right. The options are "best", "random", and "given". If there is a best.json file present in the directory, the backtester will begin it's testing using the parameters in that file, and improve upon it. The "given" option makes the starting candidate whatever settings are specified below, while the "random" option creates a new, random candidate. A candidate is simply the base setting or current iterated setting that the bot is backtesting. Once profitable strategies are found, the bot refines the best standing candidate until it completes it's iterations.

From the README:  

    "starting_candidate_preference": ["best", "random", "given"],
                                     # starting candidate preference from left to right.
                                     # if best is first and there is a best.json file present, will build on best.
                                     # otherwise, starting candidate will be either random or given, depending which is before the other.
                                     # after first iteration, will build on best regardless of starting_candidate_preference


**"starting_k":**

The starting k variable tracks the iterations until starting_k is equal to n_jackrabbit_iterations. This must be defined as an integer.

From the README:

    "starting_k": 0,                         # k is incremented by 1 per iteration until k == n_jackrabbit_iterations


**"n_jackrabbit_iterations"**  

The n_jackrabbit_iterations variable defines how many times Jackrabbit can iterate. This setting is defined as an integer and is related to starting_k.

 Jackrabbit is the name of a simple optimization algorithm. Between every iteration, the backtester will test some settings, and upon iteration those settings will be augmented based on the ranges allowed in the ranges.json file. Setting the ranges allows for a higher or lower degree of specificity within each n_jackrabbit_iterations, where smaller ranges (steps) equal more precise augmentation in the candidates. If a new candidate's results yield a higher percentage gain than the previous candidate, the superior candidate becomes the parent of the other, and the backtesting continues. The mutation range is determined by the mutation coefficient "m". This coeffecient is inversely proportional to "k", which is a simple incrementor.

This equates to a pattern wherin candidates first vary wildly from the base candidate, and slowly become less and less eccentric, "fine tuning" the settings.

From the README:

    "n_jackrabbit_iterations": 200,


**"min_notional":**

The min notional variable determines the smallest entry quantity allowed in the traded asset (min_notional / price must be greater than entry quantity). If the trade does not qualify, it will not be placed. This variable is a double (supports decimals) and is used for Binance only.

From the README:

    "min_notional": 1.0,                     # used with binance: entry qty must be greater than min_notional / price


**"cross_mode":**

The cross mode variable is a boolean value (true/false) that specifies whether the bot uses isolated or cross margin mode. True indicates the bot will use cross margin while false indicates the bot will use isolated margin. Currently the backtester cannot test two currency pairs at the same time within the same instance.

From the README:  

    "cross_mode": true,                      # true for cross mode, false for isolated mode


**"max_leverage":**

The max leverage variable determines the highest leverage setting the backtester will allow. Higher leverage does not necessarily mean a riskier result, as the backtester will adjust all the other variables accordingly. Set this based on the maximum allowed leverage for the coin pair you are trading.

From the README:

    "max_leverage": 75,                      # max allowed leverage for symbol


**"do_long":**

This is a boolean value (true/false) that indicates whether the bot will be allowed to take any long positions. If you choose to only allow longs, shorts will only be used as close position orders.

From the README:

    "do_long": true,


**"do_shrt":**


This is a boolean value (true/false) that indicates whether the bot will be allowed to take any short positions. If you choose to only allow shorts, longs will only be used as close position orders.

From the README:

    "do_shrt": true,


**"break_on":**

These settings specify different triggers that will stop the backtester from continuing with a given candidate. If a candidate's results fit any of the criteria listed here, the backtest will break and prematurely return an empty list of trades. These conditions may be edited between "ON" and "OFF". If a condition is "OFF", it will be ignored. When editing the condition itself, refer to the code as a syntax guide, as a bad condition could false trigger a break or offset results.

From the README:

    "break_on": [
    ["OFF: break on first soft stop",
    "lambda trade, tick: trade['type'] == 'stop_loss'"],
    ["ON: neg pnl sum",
    "lambda trade, tick: trade['pnl_sum'] < 0.0 and trade['progress'] > 0.4"],
    ["ON: liq diff too small",
    "lambda trade, tick: trade['liq_diff'] < 0.02"],
    ["ON: time between consec trades",
    "lambda trade, tick: tick['timestamp'] - trade['timestamp'] > 1000 * 60 * 60 * 24"],
    ["ON: pos price last price diff",
    "lambda trade, tick: calc_diff(trade['price'], tick['price']) > 1.05"]
    ],


**"inverse":**

The inverse variable is a boolean value (true/false) that tells the bot whether or not the backtest is running on ByBit Inverse Futures. If you're using ByBit API keys, set this value to true. If you're using Binance, set this to false.

From the README:

    "inverse": false,                        # inverse is true for bybit, false for binance


**"maker_fee":**

The maker fee variable is a double used to determine the fee per transaction for each trade. By default, this is 0.00018 for Binance, assuming you have a BNB discount and 0.00025 for ByBit. Set this variable according to your account status.

From the README:  

    "maker_fee": 0.00018,                    # 0.00018 for binance (with bnb discount), -0.00025 for bybit

**"starting_balance":**

This variable is a double used to set the backtest's starting account balance. If you specity "10", and the configuration's "balance" setting is "-0.9", the backtest would use $9 initially, compounding the profits as it goes. The backtest balance never goes below this level, simulating a manual "bail out" if the bot goes below the starting balance. Generally, unless no better candidates are available, the yielded configuration will not require this action.

From the README:

    "starting_balance": 10.0,                # backtest starting balance
                                     # backtest balance never goes lower than starting balance,
                                     # as if topping up wallet back to starting balance each time balance goes below starting balance


**"min_qty":**

The min_qty variable determines the minimum allowed contract quantity. This is a double allowing you to explicitly set the smallest amount of traded asset purchasable in a single order. For example, if "min_qty": 0.001, and the "symbol": ETHUSDT, the smallest allowable opening contract size will be 0.001 ETH.

From the README:

    "min_qty": 0.001,                        # minimum allowed contract qty


**"price_step":**

The price_step variable determines the smallest allowable price step for the given coin pair. For example, if your exchange supports trading Chainlink (LINKUSDT) with up to four decimal places, set "price_step" to 0.0001. Most assets will trade with one cent steps, meaning this wont usually need to be changed.

From the README:

    "price_step": 0.01,


**"qty_step":**

The qty_step variable determines the smallest allowable quantity increase. For some more expensive assets (BTC for example), you may need to set the qty step lower based on capital needs. Generally, 0.001 is sufficient for most coin pairs.

From the README:

    "qty_step": 0.001,


**"taker_fee":**

The taker fee variable is a double set to determine the fee per transaction for backtest trades. By default, this is 0.00036 for Binance (with BNB discount), and 0.00075 for ByBit.

From the README:

    "taker_fee": 0.00036,                    # 0.00036 for binance (with bnb discount), 0.00075 for bybit


**"min_close_qty_multiplier":**

The minimum close quantity multiplier variable is a factor in determining what the minimum closing order size for the bot is. If your initial entry on an ETHUSDT long was 2 ETH, and the min_close_qty_multiplier was set to "0.5", the minimum closing order size will be 1 ETH. This helps determine how much each closing order will be for (in ETH) based on the maximum allowable close position orders.

From the README:

    "min_close_qty_multiplier": 0.5,         # min_close_qty = initial_entry_qty * min_close_qty_multiplier
