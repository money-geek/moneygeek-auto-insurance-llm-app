# MoneyGeek Auto Insurance Match

Compare US car insurance matches from MoneyGeek's insurance partners without leaving Claude.

Ask Claude for car insurance quotes, a cheaper policy or a comparison of insurers. Claude opens a short MoneyGeek form with the same 5 answers used on moneygeek.com: ZIP code, current insurer, age range, whether you insure more than one vehicle and whether you own your home. Only the ZIP code is required. The other answers start at sensible defaults that you can change. After you confirm, you see up to 3 ranked carriers, each with a link to get a quote on the carrier's own site.

## What's included

- **Connector**: the MoneyGeek Auto Insurance Match MCP server at `https://www.moneygeek.com/api/mcp/auto-insurance-flow/`. It needs no account or API key.
- **Skill**: `compare-auto-insurance`, which tells Claude when to use the connector and how to fill in the answers you already gave.

## Example prompts

- "Find me cheaper car insurance in 43215."
- "I'm 29, I rent and I'm with GEICO. Compare car insurance for ZIP 94110."
- "Which car insurers should I look at in Austin, TX?"

## Data and privacy

The connector receives only the answers in the form. It does not ask for your name, email, phone number or driver's license. The form records anonymous interaction events (such as which field was changed or which button was clicked) and only the first 3 digits of the ZIP code. MoneyGeek may be compensated by the insurers shown.

- Privacy policy: https://www.moneygeek.com/privacy/
- Terms of use: https://www.moneygeek.com/terms-of-use/
- Support: https://www.moneygeek.com/about-us/

## Availability

United States only. Car insurance only. Home, renters, life and health insurance are not covered.
