🌟 Welcome to the Browser-Based Crypto Trend Scanner!
Hello and welcome! If you are looking for a fast, reliable, and completely client-side cryptocurrency market scanner, you are in the right place.

Traditionally, crypto scanners and algorithmic analysis tools require complex backend setups, Python environments, pip package installations, and server hosting. This project changes that. We have built a fully functional, real-time market scanner that lives entirely inside a single HTML file. No installations, no server costs, and no complex terminal commands.

This guide will walk you through what this tool does, how the underlying logic works, and how you can get the most out of it.

🧠 The Philosophy: Zero Setup, Maximum Efficiency
The main goal of this project is accessibility. Traders and developers often waste hours setting up environments just to test a simple indicator strategy. By porting complex mathematical formulas (like RSI and EMA) from Python's Pandas-TA library directly into native JavaScript, this tool leverages your browser's computational power to analyze the market.

Where does the data come from?
The tool fetches real-time market data using a public cryptocurrency exchange API. It is completely brand-agnostic on the front end, utilizing public endpoints strictly for data retrieval. (Note: This project is an independent community tool and is not officially affiliated with or endorsed by any specific exchange platform.)

📈 The Trading Logic: What Are We Scanning For?
This scanner doesn't just list random coins; it filters the USDT-margined perpetual swap markets based on a specific, multi-timeframe momentum strategy.

A coin will only appear on your dashboard if it meets both of the following conditions simultaneously:

Macro Momentum (1-Hour Chart):

The algorithm calculates the 14-period RSI (Relative Strength Index) on the 1-Hour timeframe.

The coin must have an RSI value between 50 and 70. This indicates that the asset is gaining bullish momentum but is not yet heavily overbought.

Micro Entry Trigger (5-Minute Chart):

If the RSI condition is met, the tool dives into the 5-minute timeframe.

It calculates the 10 EMA and 20 EMA (Exponential Moving Averages).

It looks for a fresh Bullish Crossover (The 10 EMA was below or equal to the 20 EMA in the previous candle, but has just crossed above it in the current candle).

If a coin passes this strict filter, it is immediately pushed to your screen as a potential opportunity!

🛠️ Step-by-Step Usage Guide
Using the scanner is as easy as browsing a website. Follow these simple steps:

1. Download & Launch
Go to the Code section of this repository and download the source code, or simply download the scanner.html file.

You do not need a local server (like XAMPP or Node.js). Just double-click the HTML file, and it will open directly in your default web browser (Chrome, Edge, Brave, Safari, etc. are fully supported).

2. The First Scan
Once the page loads, the system will automatically initiate its first scan.

You will notice a Progress Bar. Since scanning hundreds of coins simultaneously can trigger API Rate Limits (getting your IP temporarily blocked), the scanner intelligently groups the coins into "chunks" (e.g., 15 coins at a time) and waits a fraction of a second between requests.

3. Understanding the Dashboard
When the scan is complete, the dashboard will display the matching coins. Here is what the columns mean:

Coin: The ticker symbol of the asset (e.g., BTC, ETH, SOL).

Price (USDT): The current real-time price of the asset.

1H RSI: The exact Relative Strength Index value on the 1-hour chart (color-coded for better visibility).

Detection Time: The exact local time the crossover was detected.

News / X Search: A highly useful quick-link. Clicking this will open a new tab on X (Twitter) searching for the coin's cashtag (e.g., $BTC). This allows you to quickly check if the technical breakout is backed by fundamental news.

4. Auto-Refresh Feature
By default, the Auto-Refresh toggle at the top right is enabled.

The tool will wait for 30 seconds after a scan is completed, and then automatically trigger a new scan to catch fresh crossovers.

If you want to analyze the current results without the table refreshing, simply click the toggle to turn off Auto-Refresh. You can manually scan anytime using the "Scan Now" button.

🛡️ Technical Highlights & Troubleshooting
No CORS Errors: Browsers naturally block direct API calls to third-party servers due to CORS (Cross-Origin Resource Sharing) policies. This tool includes a smart fallback mechanism. If a direct API call is blocked, it seamlessly routes the request through a public raw proxy to ensure your data keeps flowing without manual browser configurations.

Why does the scan take a few seconds? To protect your IP from being banned by the public API providers. The built-in "chunking" method processes coins in small batches. It's a marathon, not a sprint!

Empty Table? If the scan finishes and the table is empty, it means the market is currently quiet and no coins match the strict RSI and EMA crossover criteria at this exact moment. Let the auto-refresh do its job!

⚠️ Final Disclaimer
Not Financial Advice: This tool provides technical market data based on mathematical formulas. It does not predict the future, and its results should not be considered financial or trading advice. Always do your own research (DYOR) and practice proper risk management.

Independent Tool: This software is provided "as is", without warranty of any kind. It is an unofficial open-source project and utilizes public exchange APIs purely for data acquisition.
