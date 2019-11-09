### .NET 4.7.x Steps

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
