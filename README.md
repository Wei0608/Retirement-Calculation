# Retirement-Calculation

自由跑道 (Freedom Runway): a FIRE (Financial Independence, Retire Early) return calculator.

Answer seven questions, or skip them and adjust everything on the results page. The calculator works out the annualized return your portfolio needs before retirement to retire at the age you want.

Live site (once GitHub Pages is enabled): https://wei0608.github.io/Retirement-Calculation/

The interface is in Traditional Chinese.

## Features

- **Seven-question Q&A:** current age, retirement age, cash and invested assets, monthly contribution, monthly spending in retirement, other retirement income, and how long the money must last. Each question shows a live hint, such as the total you will contribute.
- **Live results page:** every input can be changed on the results page. Retirement age, monthly contribution and monthly spending have sliders; the other fields take typed values.
- **Two retirement modes:** "spend down principal" uses the money up exactly at the chosen age; "preserve principal, spend only returns" keeps the portfolio's purchasing power intact.
- **Lifetime asset curve:** hover over the curve to see the balance at each age and its value in today's money. You can also switch to "what if I only get X%" to see the age at which the money runs out.
- **Difficulty check:** places the required return on one scale next to historical returns for bank deposits, a 60/40 portfolio, global stocks, the S&P 500 and Taiwan's 0050 ETF.
- **What to adjust:** at a return you choose, shows the earliest retirement age, the most you could spend each month, the least you need to invest each month and the other income you would need. Each can be applied with one click.
- **Share image:** portrait (Instagram) or landscape (LINE/Facebook), three color themes, an option to hide amounts, plus download and copy.
- **Other:** TWD and USD, undo, and inputs saved in the browser's localStorage (nothing is uploaded).

## How it calculates

- A binary search finds the lowest annualized pre-retirement return that makes the assets last exactly to the chosen age.
- Spending and other retirement income are entered in today's money. They are inflated to the retirement year, then rise with inflation every year after retirement.
- Monthly contributions are made at the end of each month and compound monthly; an optional yearly increase can be set. After retirement, each year's spending is withdrawn once at the start of the year.
- Cash and deposits grow only at the cash rate (1% by default). After retirement, cash and investments are combined using a value-weighted return.
- The post-retirement investment return is the lower of the pre-retirement return and the post-retirement cap (4% by default).
- Returns are fixed: there is no market volatility and no sequence-of-returns risk. Returns are before tax and fees, and exchange rates are not modeled.

## Deployment

The whole tool is a single `index.html` with no build step.

1. Open the repository's Settings → Pages.
2. Under Source, choose "Deploy from a branch", pick `main` and the `/ (root)` folder, then click Save.
3. After about a minute, the site is available at the URL above.

To use it locally, open `index.html` in a browser.

## Disclaimer

This tool is for estimates only. It is not investment advice and does not guarantee any return. Market reference figures are approximate historical annualized returns; their sources are listed at the bottom of the page.
