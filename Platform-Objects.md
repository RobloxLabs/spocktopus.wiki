Platform objects are objects containing information regarding a specific topic/entity.

These objects are outlined in the platform domain's `Core` (ex: `Platform.Membership.Core`) assembly in the form of interfaces. This allows for easy and weightless portability of platform objects between actual business-logic platform assemblies (such as the usage of IUser in Platform.Roles). This portability can allow for the easy implementation of extension methods as well as allow for usage of these interfaces in .NET Standard environments. For example, `Platform.Membership.IUser` in the `Platform.Membership.Core` assembly would contain info related to a user on the website. This information would include the user's screen-name, description/bio, Account ID, display name, Account status, birthdate, and gender.

Typically, the way a platform object is devised is based off of a combination of related pre-existing entities. The implementation of `IUser` for example has its data pulled from the `User` and `Account` entities.

The following are further examples of platform-object interfaces:
```
Platform.Membership.IUser
Platform.Email.IEmailAddress
Platform.Email.IUserEmail
Platform.Roles.IRoleSet
```