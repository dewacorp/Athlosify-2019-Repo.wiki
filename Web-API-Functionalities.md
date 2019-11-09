## .NET 4.7.x Steps

Install the EntityFramework in the Nuget packages

Rename the DefaultConnection to application database name in web.config

Create IBaseEntity class with DateCreated and DateModified

Create the class and inherit the IBaseEntity

> **Note:**
>
> Id used the int instead GUID as we can implement security around. 
>
> Many to Many in EF
>
> https://stackoverflow.com/questions/7050404/create-code-first-many-to-many-with-additional-fields-in-association-table
> https://www.entityframeworktutorial.net/code-first/configure-many-to-many-relationship-in-code-first.aspx

Extend the ApplicationUser identity in IdentityModels.cs

Run a build

In Package Manager console, run: _enable-migrations_ 

`Under review:

Added a custom script under /Migrations/configurations.cs for handling the DateCreated and DateModified default value.

internal class CustomSqlServerMigrationSqlGenerator : SqlServerMigrationSqlGenerator
	{
		protected override void Generate(AddColumnOperation addColumnOperation)
		{
			SetCreatedUtcColumn(addColumnOperation.Column);

	base.Generate(addColumnOperation);
	}

	protected override void Generate(CreateTableOperation createTableOperation)
	{
		SetCreatedUtcColumn(createTableOperation.Columns);

	base.Generate(createTableOperation);
	}

	private static void SetCreatedUtcColumn(IEnumerable<ColumnModel> columns)
	{
		foreach (var columnModel in columns)
		{
			SetCreatedUtcColumn(columnModel);
		}
	}

	private static void SetCreatedUtcColumn(PropertyModel column)
	{
		if (column.Name == "DateCreated")
		{
			column.DefaultValueSql = "GETUTCDATE()";
		}

	if (column.Name == "DateModified")
	{
		column.DefaultValueSql = "GETUTCDATE()";
	}
	}
	}
`

In the Package Manager, run: add-migration InitialCreate

Review the cascadeDelete: True in the database on Contraint. To make it simple, keep away from the cascadeDelete

To avoid this error:

Errors:

Introducing FOREIGN KEY constraint 'FK_dbo.Categories_dbo.AspNetUsers_UserId' on table 'Categories' may cause cycles or multiple cascade paths. Specify ON DELETE NO ACTION or ON UPDATE NO ACTION, or modify other FOREIGN KEY constraints.
Could not create constraint or index. See previous errors.


>>> Edit: _InitialCreate.cs

.ForeignKey("dbo.AspNetUsers", t => t.UserId, cascadeDelete: false)

OR make the Required Off for the Foreqien Key and this will stop the creating cascadeDelete:True


In the Package Manager console, run: _update-database _

> Note:
> This run will create database link in App_Data as well as Migrations folder
> This process can be redo (add-migration InitialCreate and update-database) once this database deleted AND migrations ?  deleted (xxxx_InitialCreate.cs)


Once all the database tables created ie. ASPNetxxx, create a controller for specific model by using Web API 2 Controller with actions using EntityFramework

> Note: 
>
> This will created an entry for in the IdentityModels.cs
> public System.Data.Entity.DbSet<Athlosify.Models.Activity> Activities { get; set; }

## SaveChanges

Best way to override SaveChanges: https://stackoverflow.com/questions/26908301/best-way-to-override-savechanges/26908556

How to set created date and Modified Date to enitites in DB first approach

From <https://stackoverflow.com/questions/37285948/how-to-set-created-date-and-modified-date-to-enitites-in-db-first-approach> 

## Cache

Get a Nuget package for Strathweb.CacheOutput.WebApi2 version 0.11.0

Apply in to each controller that need to have a cache: [CacheOutput(ClientTimeSpan = 60, ServerTimeSpan = 60)]

## User Authentication and Access Token

In the Postman, 

To authenticate:

Type: Post
URL: localhost:7898/Token
Body: x-www-form-urlencoded
Key:
	• username
	• Password
	• Grant_type = password

Returned with:
	• Access token
	• Token_type: bearer

To use:

Type: Get
URL: localhost:7898/api/Activities
Headers: 
	• Authorization: bearer [enter the access token] 

## Sort Handling

Source: https://www.itorian.com/2015/12/sorting-in-webapi-generic-way-to-apply.html

## Web API Standard

Source - https://github.com/WhiteHouse/api-standards

## Data Transfer Objects (DTO)



Large project: see AutoMapper - https://www.youtube.com/watch?v=fXvPmxrrnQY

Simplifying the DTO: https://stackoverflow.com/questions/40562496/how-to-work-with-dtos-in-controller-of-webapi

