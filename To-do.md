**To-Do List**

This page briefly explains unrealized improvement suggestions for Passivbot_futures. We encourage members of the community to develop solutions to these problems and submit them to @enarjord for approval, at which point they may or may not be merged into the repository. There is no explicit reward for assisting in development, although this project is community driven and more development equates to better reliability over time. If you can donate your experience to the project, please do!

***

1. Backtesting Resource Management
> Currently, the backtester is somewhat slow. Though recent progress has been made to economize runtime speed and efficiency, troubleshooting, and additional development is still needed. Check the "branches" tab for optional development and testing versions.

2. Implementing more indicators
> Implementing additional indicators may help the bot more accurately anticipate and profit from market movements. Currently, only a single EMA is available for use. If you find a well-yielding indicator, and you can implement it; send us a version!

3. pip3 Packaging
> Integrating Passivbot_futures with a setup.py to allow for complete command line operation, updating, and setup. This will require the development of a CLI or GUI.  

4. ByBit Testnet Support
> Integrating Passivbot_futures with the ByBit testnet for ease of usage.

5. Additional Exchange Support
> Integrating additional exchanges to work with Passivbot_futures. Current contenders are Binance.US, Kraken, ShapeShift, Coinbase Pro, and FTX. Dex exchange support may be integrated as appropriate exchanges go live (ex. Injective Protocol).

6. Isolated Margin (Binance)
> Implementing a reliable method for utilizing isolated margin on Binance instead of cross margin. This would allow multiple instances of a bot to reliably run on different coin pairs using the same account, as well as allow designated funds for the bot.

7. Custom Hedge Mode
> Using isolated margin to reliably long and short a given coin pair to hedge volatile markets.

8. Streamline Backtesting
> Develop a method of more easily setting up new backtests, re-running old backtests, and add additional Jupyter-Lab trade analysis methods.

9. Tick Qty
> Including a tick's quantity in the backtester's logic. Without this, the backtester always assumes that an order is filled when the limit price is met or crossed. In reality, this is not always the case, so implementing a tick quantity would allow the backtester to more accurately identify  if an order would *actually* be filled or not.

10. Multi-Account Management
> Develop a method of reliably monitoring multiple exchange accounts from a single GUI / CLI. Ideally, such a tool would also display information about running bots as well.

11. Android / IOS app
> Mobile native dashboard for viewing and managing running instances. If you choose to develop this alongside multi-account management, using a webapplication with "super progressive webapp" integration may be the easiest route for cross compatible mobile applications.

12. Porting Backtester
> Port the backtester to a faster, more resource friendly language, and integrate it with the existing framework.  

13. Backtesting Data Analysis
> Add new methods of visualizing and processing available data in the backtesting_notes.ipynb (or associated jupyter-lab script). Pattern recognition and analysis is the key to finding profitable configurations over longer testing timeframes.  

14. Arbitrary Configuration Switching
> Add a function to allow PassivBot to select the best of multiple configurations during runtime, and set that as the active configuration until the next trade. Compare backtesting data, performance, and risk ratio of each available configuration against current price action to determine the best configuration for a given timeframe or situation.
