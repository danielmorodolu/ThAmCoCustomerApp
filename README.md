# ThAmCo Customer App

Customer-facing web app for the ThAmCo coursework project at Teesside University (ASP.NET Core Razor Pages, .NET 9, Entity Framework Core with Azure SQL).

**Status:** early scaffold. It has the page layout and the database context, but no customer features yet. The working services from the same project are [ThamcoProducts](https://github.com/danielmorodolu/ThamcoProducts) and [ThamcoProfiles](https://github.com/danielmorodolu/ThamcoProfiles).

## Running locally

```bash
git clone https://github.com/danielmorodolu/ThAmCoCustomerApp.git
cd ThAmCoCustomerApp
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your SQL Server connection string>"
dotnet run
```

## Configuration

The database connection string is not stored in the repo. Set it with .NET user secrets (above) when running locally, or as the App Service setting `ConnectionStrings__DefaultConnection` on Azure.
