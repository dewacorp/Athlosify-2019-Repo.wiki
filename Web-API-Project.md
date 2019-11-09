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

## Attach Database Issue

Cannot attach the file *.mdf as database

**Solution**

Remove InitialCatalog property from the Web.Config.
https://stackoverflow.com/questions/17012839/cannot-attach-the-file-mdf-as-database/17031891
