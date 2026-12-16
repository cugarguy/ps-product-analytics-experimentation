# FinWise onboarding prototype

Open `index.html` in a browser. The prototype runs locally without installation, an account, or a server. Keep `sample-cash-flow.csv` beside the HTML file for the download link.

1. Choose a financial question and select Continue.
2. Select Use sample business data, or upload a CSV in the supplied format.
3. Confirm the $24,000 sample opening cash balance, or enter your own.
4. Run the forecast, then select Explore this driver and move the slider.

The Cedar & Co. Studio sample is synthetic. With $24,000 starting cash, the forecast closes January at $28,000, February at $12,000, and March at $22,000. An $18,000 annual software and insurance payment causes February's largest increase in spending. Deferring half that payment to April increases February closing cash to $21,000 and March closing cash to $31,000.

CSV imports use month, category, inflow, and outflow columns. Each of January–March 2027 must have at least one row. Amounts are non-negative numeric USD values. Add an optional opening_cash column with the opening balance in the first data row to skip confirmation and run the model directly. Files are processed in the browser and are not uploaded. Reloading resets the demo.

The header reflects Bob's proposed 90-day trial. The original course scenario uses a reverse trial. This prototype demonstrates onboarding and does not validate the effect of either trial design on conversion. The financial model uses planned cash receipts and payments, shows month-end balances, and does not model intra-month liquidity.

Files: `index.html` contains the interface, responsive styles, CSV parser, forecast, and navigation. `sample-cash-flow.csv` contains the example inputs.

Flow and calculation checks passed using `.project/finwise-onboarding-check.cjs` from the PAE folder. Visual rendering, real-browser interactions, and mobile layout remain unverified because the browser tool blocked the local file URL.
