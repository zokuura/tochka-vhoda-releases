# Tochka Vhoda

**Copy Telegram trade signals and manage crypto positions from one Windows desktop.**

[Download the latest Windows installer](https://github.com/zokuura/tochka-vhoda-releases/releases/latest) · [All releases](https://github.com/zokuura/tochka-vhoda-releases/releases) · [Telegram channel](https://t.me/entrysystem)

Choose the **Setup.exe** file under **Assets**. Each release includes the full application for Windows x64. You can install it on a new PC without an earlier version.

![Tochka Vhoda with Telegram channels, exchange connections and open positions](media/overview.png)

The application is currently in Russian. These screenshots show the 1.22.6 interface translated into English for this overview. All accounts, prices and trades shown are examples.

## Copy trades from Telegram

Choose the channels and topics you follow. Test a post in the channel settings to see how Tochka Vhoda reads the symbol, direction, entry, stop loss, targets and leverage. The test sends no orders.

For live copying, choose manual confirmation or automatic entry per channel. When you review a pending entry, the terminal checks the original Telegram post and cancellation replies. If the plan has changed, it asks you to review the updated risk before you proceed.

![A sample BTCUSDT signal with an entry price, stop loss, two targets and a choice to review or skip](media/copy.png)

## Set risk for each channel

Use a percentage of the available balance or a fixed USDT base. Set leverage, position limits and rules for signals without a stop. When sizing by loss at stop, the initial entry and planned additions share one risk budget. Fees and slippage can change the actual loss.

![Channel settings with risk presets, a fixed base and position sizing by stop distance](media/risk.png)

## Follow your positions

View open positions across **Bybit, Binance USDⓈ-M, BingX, OKX, Bitunix and CoinW**. Compare your entry, stop and target with a candlestick chart, trend, RSI and volatility. Order types and stop verification depend on the exchange and account mode.

![BTCUSDT chart with volume, trend, RSI, volatility and a sample position](media/analysis.png)

## Explore Signals in beta

Compare momentum and break-of-structure setups in simulation. The scanner can track both strategies. It does not place live orders on its own.

![Beta signal scanner with momentum and break-of-structure filters](media/signals.png)

## Install and update

1. Open the [latest release](https://github.com/zokuura/tochka-vhoda-releases/releases/latest) and download the file ending in `-Setup.exe`. The two JSON-related files are for the built-in updater.
2. On a first installation, start with **Paper** mode. Test how your channels are parsed and review risk settings before enabling live orders. The terminal must stay running to process new messages.
3. For an upgrade, pause trading, check positions and open orders directly on each exchange, back up your data and exit the terminal from the Windows system tray. Users on 1.21.4 or earlier need a manual installation to switch to GitHub updates.

The built-in updater checks the Ed25519 signature of the release manifest, the installer version, file size and SHA-256 digest. The installer itself does not have a Windows publisher certificate. Windows may show an unknown publisher warning.

**Trading involves risk.** A copied order can fill at a different price or fail to execute. Check orders and protective stops on your exchange. Simulations do not predict live results.

This repository contains public releases and product previews. Application source code is maintained separately.
