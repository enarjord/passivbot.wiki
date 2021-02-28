**To-Do List**

This page briefly explains unrealized improvement suggestions for Passivbot_futures. We encourage members of the community to develop solutions to these problems and submit them to @enarjord for approval, at which point they may or may not be merged into the repository. There is no reward for assisting in development, although this project is community run. If you can donate your experience to the project, please do!

***

1. Backtesting Resource Management
> Currently, the backtester is only capable of running on the CPU, and uses exorbitant amounts of RAM. This has prevented more extensive testing over longer timeframes, as most machines max out their resources on high volume backtests. Remedying this problem would allow the backtester to operate faster, more efficiently, and produce more results. The current suggestion is to utilize GPU power to solve this problem.  

2. Implementing more indicators
> This addition is of debatable value, as many indicators can have an adverse effect on grid trading. Still, more testing is required to definitively articulate which indicators are useful to the bot. 

3. pip3 Packaging
> Integrating Passivbot_futures with a setup.py to allow for complete command line operation, updating, and setup. This will require the development of a CLI.  

4. ByBit Testnet Support
> Integrating Passivbot_futures with the ByBit testnet for ease of usage.

5. Additional Exchange Support
> Integrating additional exchanges to work with Passivbot_futures. Current contenders are Binance.US, Kraken, ShapeShift, Coinbase Pro, and FTX.

6. Isolated Margin (Binance)
> Implementing a reliable method for utilizing isolated margin on Binance instead of cross margin. This would allow multiple instances of a bot to reliably run on different coin pairs using the same account, as well as allow designated funds for the bot.

7. Custom Hedge Mode
> Using isolated margin to reliably long and short a given coin pair to hedge volatile markets.

8. Streamline Backtesting
> Develop a method of more easily setting up new backtests, re-running old backtests, and add additional Jupyter-Lab trade analysis methods.

9. Tick Qty
> Including a tick's quantity in the backtester's logic

10. Multi-Account Management
> Develop a method of reliably monitoring multiple exchange accounts from a single GUI / CLI. Ideally, such a tool would also display information about running bots, although this may be difficult to accomplish.

11. Android / IOS app
> Mobile native dashboard for viewing and managing running instances. If you choose to develop this alongside multi-account management, using a webapplication with "super progressive webapp" integration may be the easiest route.

12. Porting Backtester
> Port the backtester to a faster, more resource friendly language, and integrate it with the existing framework.
