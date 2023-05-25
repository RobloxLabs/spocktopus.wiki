Platform objects are objects containing information regarding a specific topic/entity. These objects are outlined in the platform-domain's `Core` assembly in the form of interfaces. For example, `Platform.Membership.IUser` in the `Platform.Membership.Core` assembly would contain info related to a user on the website. This information would include the user's screen-name, description/bio, Account ID, display-name, Account status, birthdate, and gender.

Typically, the way a platform-object is devised is based off of a combination of related pre-existing entities. The implementation of `IUser` for example has its data pulled from the `User` and `Account` entities.

The following are further examples of platform-object interfaces:
```
Platform.Membership.IUser
Platform.Email.IEmailAddress
Platform.Email.IUserEmail
Platform.Roles.IRoleSet
```