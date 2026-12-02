# AccountManager

A personal finance app built with Blazor WebAssembly, where you can create bank accounts, make deposits, withdrawals and transfers, and browse your transaction history.

## Background

This project is a rewrite of the first bank app I built at the start of my .NET developer program at Newton Yrkeshögskola. About eight months later I went back to the same assignment to see how much I had learned, and rebuilt it from scratch with a cleaner structure: separated models, an interface-based service layer, dependency injection and persistent storage.

## Features

- **Accounts:** create savings or checking accounts and see all accounts with balance and last update
- **Transactions:** deposit, withdraw and transfer between accounts, with validation of amount, balance and account selection
- **History:** view transactions per account, filter by date range and type, and sort by date or amount
- **Overview:** total balance across all accounts at a glance
- **Persistence:** all data is saved in the browser's localStorage, so it survives a page reload

## Tech stack

- C# and .NET 8
- Blazor WebAssembly
- Bootstrap 5 with a custom theme (CSS variables)
- LINQ for filtering, sorting and aggregation
- JavaScript interop for localStorage

## Architecture

```
AccountManager/
├── Models/      BankAccount, Transaction and enums for account, transaction and currency types
├── Services/    IAccountService / AccountService (business logic)
│                IStorageService / LocalStorageService (persistence)
├── Pages/       Overview, Accounts, Transaction and History
└── Layout/      Main layout and navigation
```

The pages only talk to `IAccountService`, which handles all business rules such as balance checks and transaction records. Storage is abstracted behind `IStorageService`, so localStorage could be replaced with an API or database without changing the service or the pages. Both services are registered with dependency injection in `Program.cs`.

## Getting started

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```bash
git clone https://github.com/ehabsoud/AccountManager.git
cd AccountManager
dotnet run --project AccountManager/AccountManager.csproj
```

Then open the URL shown in the terminal (for example `http://localhost:5209`).

## Planned improvements

- Pagination for long account and transaction lists
- Live filtering on the history page