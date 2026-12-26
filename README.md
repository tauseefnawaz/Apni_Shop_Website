# Apni Shop

A classifieds website where people register, post items for sale and browse what others have listed. Built with ASP.NET Core MVC and SQL Server.

## Features

- Registration and login
- Post a product with a title, description, price, condition, type and photo
- Search products by name and browse by category
- Product pages that show the seller's details

## Built with

ASP.NET Core MVC on .NET 5, Entity Framework Core 5, SQL Server and Razor views.

## Run it

You need the .NET 5 SDK and a local SQL Server instance.

```bash
git clone https://github.com/tauseefnawaz/Apni_Shop_Website.git
cd Apni_Shop_Website/WebApplication1/WebApplication1
dotnet tool install --global dotnet-ef --version 5.0.6
dotnet ef database update
dotnet run
```

The connection string is in `appsettings.json`. It expects a default local instance with Windows authentication and a database named `APNISHOP`.

## Project layout

Inside `WebApplication1/WebApplication1/`:

| Folder | Contents |
| --- | --- |
| `Controllers/` | Home, login, registration and product pages |
| `Models/` | `User` and `Product` |
| `Data/` | Entity Framework database context |
| `Migrations/` | Database schema history |
| `Views/` | Razor pages |

This was a university assignment from 2021. Passwords are stored as entered, so it isn't suitable for real users.
