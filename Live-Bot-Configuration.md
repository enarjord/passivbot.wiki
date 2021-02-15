**Configuration**  

This page provides more detailed explanations of each parameter in the live settings.

***

**config_name**

Arbitrary name given to settings.

**symbol**

Market symbol.  Note for Bybit, symbols are BTCUSD, ETHUSD, EOSUSD etc, while for Binance they are BTCUSDT, ETHUSDT, EOSUSDT etc.

**logging_level**

Logs of bot's actions are stored in directory logs/{exchange}/{config_name}.log
If logging_level == 0: no logging.
If logging_level > 0: will log positions, open orders, order creations, order cancellations.

**cross_mode**

Set to true for cross mode, false for isolated mode.
Note: isoalted mode brings higher risk of accidental liquidations.

**balance_pct**

Percentage of total balance available to bot.
1.0 == 100%, 0.33 == 33%.
Note:  If using cross mode, setting a lower balance_pct will not prevent risk of liquidation.

**entry_qty_pct**

The smallest allowed entry qty is determined by the following formula:

`minimum_entry_qty = balance * balance_pct * leverage * entry_qty_pct`


**ddown_factor**

Passivbot works by adding to its position when the market moves against it.

`reentry_qty = max(minimum_entry_qty, pos_size * ddown_factor)`

Setting `ddown_factor` to 0.0 makes the bot enter `minimum_entry_qty` each reentry.

Setting 'ddown_factor' to 1.0 makes the bot double its position size each reentry.


**min_close_qty_multiplier**

Quantity of closing orders may be lower than `minimum_close_qty`.

`minimum_close_qty = minimum_entry_qty * min_close_qty_multiplier`

**leverage**

Bot will attempt to set leverage upon startup.  If it fails to set leverage for any reason, it will ignore and start anyway.

In Binance user may set leverage in both cross and isolated modes.

In Bybit cross mode, leverage is always max leverage for given symbol.

**n_entry_orders**

Maximum number of open limit orders per side.

If set to 1, bot will keep on the order book only one bid and one ask at any time.

If any order's price is more than 5% away from last price, the order is not made.

**n_close_orders**

The bot will divide its position in up to `n_close_orders` reduce-only orders.

**grid_coefficient**

Used in formula to determine next reentry price.

`grid_spacing_modifier = (1 + (pos_margin / (balance * balance_pct)) * grid_coefficient))`

**grid_spacing**

Percentage distance between position price and next reentry price.

`next_entry_price = pos_price * (1 +- grid_spacing * grid_spacing_modifier)`

**min_markup/max_markup**

When there's a position, the bot makes up to n_close_orders reduce-only orders whose prices are evenly distributed between min and max markup, and whose quantities are `max(minimum_close_qty, pos_size // n_close_orders)`.

**More details to come...**