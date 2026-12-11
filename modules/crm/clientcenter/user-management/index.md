# User Management

The **User Management** page lets you grant registered users access to a customer's data in **Client Center**, change their access settings, or revoke their access.

The page is only visible to Client Center users with **[external access role](https://docs.erp.net/tech/modules/crm/sales/customers/external-access.html#roles)** **L80 - Admin** and above.

![pictures](pictures/user_management_page_new.png)

> [!NOTE]
> User-to-customer relationships are sourced from the **[@@name External Access table](https://docs.erp.net/tech/modules/crm/sales/customers/external-access.html)**.

### Details

You can find the following information about each user in the table:

* **User** -  Name of the user in the format {Name} <{Login}> [{UserType:DB}] as defined in **[Systems.Security.Users](https://docs.erp.net/model/entities/Systems.Security.Users.html)**.
* **Role** - **[External access role](../index.md#role-based-access)** of the user. Each superior role includes the rights granted by roles with fewer permissions.
* **Access Back (days)** - The maximum number of past days the user is allowed to view data to which their role grants them access.
* **Notes** - Optional notes for the user.

## Protected Owner role

Starting with ERP.net version 27, **L90 - Owner** is protected in Client Center. The restriction applies to everyone, including users who already have the Owner role.

In **User Management**, you cannot:

- Add a user with the **L90 - Owner** role.
- Assign **L90 - Owner** to an existing user.
- Edit the access settings of a user who already has the **L90 - Owner** role, including changing their role or days back access.
- Remove the Client Center access of a user who already has the **L90 - Owner** role.

This restriction applies only within Client Center. If you need to manage Owner access, do so outside Client Center with the appropriate ERP.net permissions.

### Example: Change access for an Admin and an Owner

A customer has two users: Alex has **L90 - Owner** and Jordan has **L80 - Admin**. Alex can use **User Management** to set Jordan's days back access to 30 days without changing Jordan's role. Alex cannot promote Jordan to **L90 - Owner** or change their own days back access in Client Center: assigning the Owner role and editing existing Owner access are both blocked.

## Add user

Admins and Owners can add **already registered** users to Client Center. Starting with version 27, they cannot assign **L90 - Owner** when adding a user.

To learn how a new user account is registered and defined for a Client Center, read the **[following guide](https://docs.erp.net/tech/modules/crm/clientcenter/how-to/setup-a-new-user-account-v26.html)**.

1. Click **Add User**.

   ![pictures](pictures/user_management_adduser.png)

2. This will trigger a window where you need to provide the user's exact **email address**.

   ![pictures](pictures/user_add.png)

   If no email record is found, you will get an **error**.

   ![pictures](pictures/user_management_error.png)

3. Proceed to fill out necessary **Days Back Access** and **Role** fields. The name will be filled out automatically.

   When done, click **Save**.

   ![pictures](pictures/user_fields.png)

   The new user will be added for the respective customer.

> [!TIP]
> 
> To expand a user's access to **more** customers within the same Client Center, a user should have Admin role for **at least one more** customer. Then, they only need to switch to that customer and follow the same steps as described above. <br>
> This will essentially enable a **[multi-customer login](https://docs.erp.net/tech/modules/crm/clientcenter/index.html#multi-customer-login)** for the user's account.

### Actions

Use **Edit** to change a user's access settings, such as their external access role or days back access. To revoke a user's access to the selected customer, use the **trash bin**. This removes the access for that customer; it does not delete the user account.

Starting with version 27, these actions are subject to the [protected Owner role restrictions](#protected-owner-role).

![pictures](pictures/user_actions.png)

![pictures](pictures/user_delete_warning.png)

> [!NOTE]
> The screenshots are from version 26 and do not show the Owner role restrictions introduced in version 27.
