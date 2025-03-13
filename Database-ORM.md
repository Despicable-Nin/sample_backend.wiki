
# EF Core Approaches: Code-First vs. Database-First

This document provides an overview of two primary approaches for working with Entity Framework Core (EF Core) in your projects: **Code-First** and **Database-First**. It also includes instructions for running SQL Server via Docker.

---

## Running SQL Server with Docker

Before you begin, ensure that you have Docker installed on your machine. You can pull and run a SQL Server container with the following commands:

1. **Pull the SQL Server Docker image:**

   ```bash
   docker pull mcr.microsoft.com/mssql/server:2019-latest
   ```

2. **Run the SQL Server container:**

   ```bash
   docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=YourStrong@Passw0rd" -p 1433:1433 --name sqlserver -d mcr.microsoft.com/mssql/server:2019-latest
   ```

   - This command starts SQL Server on port 1433.
   - Make sure to replace `YourStrong@Passw0rd` with a strong password that meets SQL Server's complexity requirements.

---

## Code-First Approach

### Overview

In the **Code-First** approach, you define your model classes (entities) and the DbContext in code. EF Core then uses these definitions to generate the database schema via migrations. This approach is ideal when:
- You’re starting a new project.
- You want full control over your domain model.
- You prefer managing schema changes through code.

### Steps

1. **Define Your Entity Classes**  
   Create your model classes. For example:
   ```csharp
   public class Product
   {
       public int Id { get; set; }
       public string Name { get; set; } = string.Empty;
       public decimal Price { get; set; }
   }
   ```

2. **Create the DbContext**  
   Create a class that inherits from `DbContext` and define your DbSet properties:
   ```csharp
   using Microsoft.EntityFrameworkCore;

   public class ApplicationDbContext : DbContext
   {
       public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
           : base(options) { }

       public DbSet<Product> Products { get; set; }
   }
   ```

3. **Configure Your DbContext**  
   In your startup (Program.cs), register your DbContext with the dependency injection container:
   ```csharp
   builder.Services.AddDbContext<ApplicationDbContext>(options =>
       options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
   ```

4. **Create Migrations**  
   Open the Package Manager Console in Visual Studio and run:
   ```powershell
   Add-Migration InitialCreate
   ```
   This creates a migration file that represents the changes to your model.

5. **Update the Database**  
   Apply the migration to create/update your database:
   ```powershell
   Update-Database
   ```

6. **Managing Schema Changes**  
   As your model evolves, create additional migrations:
   ```powershell
   Add-Migration YourMigrationName
   Update-Database
   ```

---

## Database-First Approach

### Overview

The **Database-First** approach is used when you already have an existing database. EF Core can scaffold a DbContext and entity classes based on the existing database schema. This approach is ideal when:
- You have a legacy database.
- You want to integrate with an existing database without rewriting the schema in code.

### Steps

1. **Prepare Your Existing Database**  
   Ensure your SQL Server instance is running (for example, via Docker as shown above) and your database is accessible.

2. **Scaffold the DbContext and Entities**  
   Open the Package Manager Console in Visual Studio and run the following command (adjust parameters as needed):
   ```powershell
   Scaffold-DbContext "Server=localhost,1433;Database=MyDatabase;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -Context ApplicationDbContext -DataAnnotations
   ```
   - **Connection String:** Replace with your actual connection string.
   - **Provider:** `Microsoft.EntityFrameworkCore.SqlServer` (for SQL Server).
   - **OutputDir:** The folder where the generated entity classes will be placed.
   - **Context:** Name for your generated DbContext.
   - **-DataAnnotations:** Optionally include data annotations on the generated classes.

3. **Review the Generated Code**  
   The scaffolded code will include:
   - A DbContext class (e.g., `ApplicationDbContext`).
   - Entity classes for each table in your database.

4. **Update the Database (Optional)**  
   If you make changes to the model classes later, you may update the database using migrations (although typically, database-first scenarios are less about migrations and more about synchronization).

---

## When to Choose Which Approach

- **Code-First:**
  - Ideal for greenfield projects.
  - When you prefer to evolve your model via code and migrations.
  - When you want version control over your schema changes.

- **Database-First:**
  - Best for existing databases or legacy systems.
  - When the database schema is managed by a separate team.
  - When you need to integrate quickly with a pre-existing database.

---

## Additional Resources

- [[EF Core Documentation](https://docs.microsoft.com/en-us/ef/core/)](https://docs.microsoft.com/en-us/ef/core/)
- [[EF Core Migrations](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/)](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/)
- [[Scaffold-DbContext Command](https://docs.microsoft.com/en-us/ef/core/cli/dotnet)](https://docs.microsoft.com/en-us/ef/core/cli/dotnet)
- [[Docker SQL Server Documentation](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker)](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker)

---

This document provides a quick start guide for both EF Core approaches. Use the Docker commands to run SQL Server locally, then choose the approach (code-first or database-first) that best fits your project's needs.
```

---

You can save this content in a file (e.g., `EFCoreApproaches.md`) and include it in your repository as part of your documentation. This wiki explains how to create the SQL Server Docker container, and then covers both code-first and database-first methods for EF Core.