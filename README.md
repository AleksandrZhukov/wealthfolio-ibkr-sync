# IBKR Sync for Wealthfolio

Syncs Interactive Brokers (IBKR) activity into Wealthfolio through the Flex Query API or CSV activity statements, with one account per currency.

Started as a fork of [CoolONEOfficial/wealthfolio-ibkr-addon](https://github.com/CoolONEOfficial/wealthfolio-ibkr-addon) by Nikolai Trukhin and has been rewritten since. It is not affiliated with Wealthfolio or Interactive Brokers.

## Features

- **CSV Import**: Upload multiple IBKR activity statement CSV files in a single import session
- **Flex Query API**: Automatically fetch transactions via IBKR Flex Query with configurable auto-fetch
- **Multi-Currency Support**: Automatically detects currencies and creates separate accounts per currency
- **ISIN-Based Ticker Resolution**: Matches IBKR instruments to symbols through the market-data providers configured in Wealthfolio
- **FX Conversion Splitting**: Splits foreign exchange transactions into withdrawal/deposit pairs
- **Transaction Types**: Handles trades, dividends, fees, deposits, withdrawals, and transfers
- **Deduplication**: Every activity carries its IBKR TransactionID, so Wealthfolio skips transactions it already has, from CSV or Flex Query
- **Incremental Sync**: After the first sync, a connection fetches only the days since its last sync

## Installation

Requires Wealthfolio 3.13 or newer. Version 1.0.0 targets the pre-sandbox addon runtime and does not load on Wealthfolio 3.6+.

### From GitHub Releases

1. Go to the [Releases](https://github.com/AleksandrZhukov/wealthfolio-ibkr-sync/releases) page
2. Download the latest `.zip` file
3. Open Wealthfolio → Settings → Addons
4. Click "Install from File" and select the downloaded ZIP
5. Enable the addon and grant required permissions

## Usage

### Connections (Flex Query)

1. Open **IBKR** from the sidebar
2. Save your Flex token in the **Flex Token** card
3. Click **Add connection**: name, Query ID, account group, and optionally **Import history from**
4. Click **Sync now**. The first sync fetches the full history (from **Import history from**, or the query's Period) and opens the import wizard for review
5. Later syncs fetch from the last synced day minus 7 days up to yesterday and import directly. The result shows inline, e.g. "12 transactions imported, 340 duplicates skipped"
6. With auto-fetch on, a connection syncs after portfolio updates (at most once per 6 hours), once it has had its first sync

Each activity carries its IBKR TransactionID, so Wealthfolio never imports the same transaction twice.

### CSV Import

1. Open **IBKR** from the sidebar and click **Import CSV**
2. Enter an account group name (e.g., "TFSA", "Trading")
3. Upload one or more IBKR activity statement CSV files
4. Review detected currencies and adjust account names if needed
5. Review the transaction preview with resolved tickers
6. Click "Start Import" to create accounts and import transactions

### Flex Query Setup

To use automatic transaction fetching via IBKR Flex Query API:

#### Step 1: Create Activity Flex Query

1. Log in to [IBKR Account Management](https://www.interactivebrokers.com/sso/Login)
2. Navigate to **Performance & Reports > Flex Queries > Activity Flex Query**
3. Click **Create** or **+** to add a new query

#### Step 2: Configure Required Sections

Add the following sections. In each section, tick **Select All** fields: the addon recognises a section by its columns, so a section with a missing column is skipped. The lists below are the minimum.

<details>
<summary><b>Trades</b> (Required)</summary>

**Options:** Execution only. Symbol Summary, Asset Class, Order and Closed Lots add rows for the same trades, and the addon does not filter them out

**Required Fields:**
- ClientAccountID, CurrencyPrimary, FXRateToBase
- AssetClass, Symbol, Description, ISIN
- TradeID, DateTime, TradeDate, SettleDateTarget
- TransactionType, Exchange, ListingExchange
- Quantity, TradePrice, Proceeds, Taxes, IBCommission, NetCash
- Buy/Sell, TransactionID

</details>

<details>
<summary><b>Cash Transactions</b> (Required)</summary>

**Options:** Dividends, Payment in Lieu of Dividends, Withholding Tax, 871(m) Withholding, Broker Interest Paid, Broker Interest Received, Broker Fees, Other Fees, Deposits & Withdrawals, Detail

**Required Fields:**
- ClientAccountID, CurrencyPrimary, FXRateToBase
- AssetClass, Symbol, Description, ISIN
- Date/Time, SettleDate, Amount, Type
- TransactionID

</details>

<details>
<summary><b>Corporate Actions</b> (Required for stock splits)</summary>

**Required Fields:**
- ClientAccountID, AccountAlias, CurrencyPrimary, AssetClass, Symbol, Description, ISIN
- Date/Time, ReportDate, Type, Quantity, TransactionID

Splits are read from the description ("SPLIT 10 FOR 1") and imported as `SPLIT` activities.

</details>

<details>
<summary><b>Transfers</b> (Needed only for transfers between accounts or brokers)</summary>

**Options:** Transfer

**Required Fields:**
- ClientAccountID, CurrencyPrimary, FXRateToBase
- AssetClass, Symbol, Description, ISIN
- Date, DateTime, SettleDate
- Type, Direction, TransferCompany, CashTransfer, Quantity, TransferPrice
- TransactionID

</details>

<details>
<summary><b>Statement of Funds</b> (Not needed: FX conversions come from the Trades section)</summary>

**Options:** Base Currency Summary

**Required Fields:**
- ClientAccountID, CurrencyPrimary, FXRateToBase
- Symbol, Description, ISIN
- ReportDate, Date, SettleDate
- ActivityCode, ActivityDescription
- Debit, Credit, Amount
- TransactionID

</details>

#### Step 3: Delivery Configuration

| Setting | Value |
|---------|-------|
| **Format** | CSV |
| **Include header and trailer records?** | No |
| **Include column headers?** | Yes |
| **Display single column header row?** | No |
| **Include section code and line descriptor?** | No |
| **Period** | Last 365 Calendar Days |

In **Accounts**, add every IBKR account you want to sync. One query can cover several accounts: each one gets its own Wealthfolio accounts.

#### Step 4: General Configuration

| Setting | Value |
|---------|-------|
| **Date Format** | `yyyy-MM-dd` |
| **Time Format** | `HHmmss` |
| **Date/Time Separator** | `' '` (single-space) |
| **Profit and Loss** | Default |
| **Include Offsetting Trade/Cancel Pairs?** | No |
| **Include Currency Rates?** | No |
| **Include Audit Trail Fields?** | No |
| **Display Account Alias in Place of Account ID?** | No |
| **Breakout by Day?** | No |

#### Step 5: Generate Flex Web Service Token

1. In IBKR Account Management, go to **Performance & Reports > Flex Queries**
2. In the **Flex Web Service Configuration** panel, click the gear icon
3. Click **Generate New Token** and pick the longest expiry. A new token replaces the old one
4. Copy and save the token securely

#### Step 6: Configure in Wealthfolio

1. Open Wealthfolio → **IBKR**
2. Save your **Flex Web Service Token** in the **Flex Token** card
3. Click **Add connection**
4. Enter your **Query ID** (click the info icon next to the query in the Flex Queries list)
5. Give it a name (e.g., "Main Account")
6. Enable **auto-fetch** for automatic syncing, then click **Sync now** for the first sync

## Import Workflow

The wizard opens from **Import CSV**, and for the first sync of a connection (starting at Step 3).

### Steps 1-2: Group & Files
- Enter group name and upload CSV files

### Step 3: Currency Accounts
- Review detected currencies
- Edit account names if needed (default: "{GroupName} - {Currency}")
- See which accounts already exist and will be reused

### Step 4: Transaction Preview
- View ticker resolution progress (ISIN → market symbols)
- Preview transactions grouped by currency account
- Review any failed ticker resolutions

### Step 5: Import Results
- View success/failure counts per account
- Navigate to accounts or activities to verify

## Supported IBKR Data

### Transaction Types
- Stock/ETF trades (BUY, SELL)
- Dividends
- Withholding taxes
- Broker fees and commissions
- Cash deposits and withdrawals
- Internal transfers
- Foreign exchange conversions
- Stock splits

### CSV Format
The addon supports standard IBKR activity statement CSV exports containing:
- Multiple concatenated sections (trades, dividends, transfers)
- Multi-currency transaction data
- ISIN identifiers for securities

## Permissions

This addon requires the following permissions:

| Permission | Purpose |
|------------|---------|
| accounts.getAll, accounts.create | Create and manage multi-currency accounts |
| activities.getAll, activities.import, activities.checkImport | Import transactions and skip already imported ones |
| market-data.searchTicker | Match ISINs and symbols to market tickers through your Wealthfolio market-data providers |
| secrets.get, secrets.set, secrets.delete | Securely store Flex Query credentials |
| events.onUpdateComplete | Trigger automatic Flex Query fetch |
| network.request | Download Flex statements from `ndcdyn.interactivebrokers.com` only |

## Privacy and data

The addon has no server of its own and sends no analytics. Data leaves your device in two cases:

- **Interactive Brokers**: the Flex Query connection sends your Flex Web Service token and Query ID to `ndcdyn.interactivebrokers.com` to download statements. The addon can reach no other host.
- **Your Wealthfolio market-data providers**: to match a security, the addon asks Wealthfolio to search for its ISIN, CUSIP, FIGI, symbol or name. Wealthfolio forwards these searches to the market-data providers you configured (for example Yahoo Finance). Amounts, quantities and account data are not part of these searches.

The token and Query ID stay in Wealthfolio's secret storage. Matched tickers are cached in the browser's local storage.

## Development

### Prerequisites

- Node.js 24
- pnpm

### Setup

```bash
# Clone the repository
git clone https://github.com/AleksandrZhukov/wealthfolio-ibkr-sync.git
cd wealthfolio-ibkr-sync

# Install dependencies
pnpm install

# Build the addon
pnpm build

# Run in watch mode for development
pnpm dev
```

### Testing

```bash
# Run tests
pnpm test

# Run tests in watch mode
pnpm test:watch

# Type checking, lint and format
pnpm type-check
pnpm lint
pnpm format:check
```

### Building for Distribution

```bash
# Build and create distribution ZIP
pnpm bundle
```

The ZIP file will be created in `dist/`.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see [LICENSE](LICENSE) for details.

## Authors

- Oleksandr Zhukov
- Nikolai Trukhin (original addon)

## Links

- [GitHub Repository](https://github.com/AleksandrZhukov/wealthfolio-ibkr-sync)
- [Issue Tracker](https://github.com/AleksandrZhukov/wealthfolio-ibkr-sync/issues)
- [Wealthfolio](https://wealthfolio.app)
