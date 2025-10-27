# Multi-Token Parser Macro for LibreOffice Calc

This macro parses Ethereum transaction data for specific ERC-20 tokens and computes the running balance of a given Ethereum address (EOA). The macro reads data from a spreadsheet and filters transactions related to a list of tokens, then computes the balance by summarizing incoming and outgoing transactions.

## Features

- Filters transactions by specific ERC-20 tokens.
- Computes running balance for a target Ethereum address.
- Highlights inbound transactions (green) and outbound transactions (red).
- Allows the user to choose the token and Ethereum address for analysis.

## Supported Tokens

The macro currently supports the following tokens (~Top 10 by market cap):
- USDT
- USDC
- LINK
- SHIB
- WBTC
- DAI
- LDO
- UNI
- AAVE
- WETH
- MKR

These tokens are identified by their respective contract addresses.

## Requirements

- OpenOffice Calc or LibreOffice Calc with macro support.
- Ethereum transaction data with columns for "From", "To", "TokenSymbol", "TokenValue", and "ContractAddress".
- You may need to install a Java Runtime Environment

## Testing

- This macro has been verified to work in LibreOffice Calc V.25.8.2.2

## How to Use

1. Obtain Etherscan.io CSV of target address token transfers by navigating to the target address page, selecting "Token Transfers (ERC-20), and generating the entire timeline of transfers
2. Etherscan limits this export feature to 5,000 transactions, which is sufficent for most investigative purpouses. Ensure your have the timeline correct, if you miss early transfers the running balance will be incorrect
3. Load your CSV export into LibreOffice Calc
4. Open the macro editor and paste the provided macro code. (Tools > Macros > Edit Macrs > Module 1). You can also create a seperate module for the macro (recommended) 
5. Run the `Multi_Token_Parser` macro. (Tools > Macros > Run Macro > Multi_Token_Parser) 
6. You will be prompted to:
   - Choose a token by entering its number from the provided list.
   - Paste the target Ethereum address (EOA) for which you want to compute the balance.
7. The macro will filter the transactions by the selected token and compute the running balance for the target address.
8. The sheet will display the running balance and highlight inbound (green) and outbound (red) transactions.

## How It Works

1. The macro starts by prompting the user to select a token and input a target Ethereum address (EOA).
2. It scans the sheet to find the required columns ("From", "To", "TokenValue", "ContractAddress", "TokenSymbol").
3. It filters the rows based on the selected token and its contract address.
4. The macro computes a running balance based on the filtered transactions.
5. The results are displayed in the sheet, with inbound transactions highlighted in green and outbound transactions in red.

## License

Pleae view license file in Repo.


