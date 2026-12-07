# Ailos Coding Exercises

Five exercises covering C#, HTTP API consumption, Git, SQL, and ASP.NET Core. The [Visual Studio solution](Exercicio.sln) contains two console applications, one Web API, and the written exercises.

| Exercise | What it covers |
| --- | --- |
| [Questao1](Questao1) | Interactive bank account simulation with an optional opening deposit, deposits, and withdrawals. Each withdrawal applies a fixed fee of 3.50. |
| [Questao2](Questao2) | Fetches paginated football match data from HackerRank and totals a team's home and away goals for a given year. |
| [Questao3](Questao3) | Written Git exercise on staging, commits, and switching branches. |
| [Questao4](Questao4) | Written SQL exercise on grouping records by subject and year, filtering groups by count, and sorting the results. |
| [Questao5](Questao5) | ASP.NET Core API for bank account balances and credit/debit movements, using MediatR, Dapper, and SQLite. |

## Run locally

Install the **.NET 6 SDK**, then run these commands from the repository root:

```sh
dotnet restore Exercicio.sln
dotnet build Exercicio.sln
dotnet run --project Questao1/Questao1.csproj
dotnet run --project Questao2/Questao2.csproj
```

The football exercise requires internet access to reach the HackerRank endpoint. Its console output uses Paris Saint-Germain (2013) and Chelsea (2014) as examples.

## Bank account API

```sh
dotnet dev-certs https --trust
dotnet run --project Questao5/Questao5.csproj --launch-profile Questao5
```

Open [Swagger UI](https://localhost:7140/swagger) using the included development launch profile. The `DatabaseName` setting is the SQLite connection string and defaults to `Data Source=database.sqlite`. The startup bootstrap creates the schema and inserts sample accounts when initializing a fresh database.

| Method | Route | Behavior |
| --- | --- | --- |
| GET | `/BankAccount?accountId={id}` | Looks up an active account and calculates its balance as total credits minus total debits. |
| POST | `/Withdraw` | Accepts `accountId`, a positive `value`, and a movement `type` (`C` for credit or `D` for debit). |

For a read-only request against a sample account:

```sh
curl "https://localhost:7140/BankAccount?accountId=FA99D033-7067-ED11-96C6-7C5DFA4A16C9"
```

The API separates balance queries from movement commands through MediatR handlers. Dapper repositories handle SQLite access. The current movement insert passes the full command object as the SQL parameter for the movement type, so the write endpoint may fail at runtime. The idempotency middleware records request and response data without replaying previous results or preventing duplicate writes.

## License

[MIT](LICENSE)
