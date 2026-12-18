# Client Center

The Client Center (CC) allows @@name clients to assist their **[customers](https://docs.erp.net/tech/modules/crm/sales/customers/index.html)** by allowing them to see and create sales orders, review due payments, as well as access and download invoices. It’s best used to provide faster support and increased speed of new orders.

You can **[create your own Client Center](how-to/define-a-new-cc.md)** by defining a new **Web Site** with the appropriate **[settings](https://docs.erp.net/tech/modules/crm/clientcenter/reference.html)** and **[user access levels](https://docs.erp.net/tech/modules/crm/clientcenter/index.html#role-based-access)**.

![picture](pictures/new_home.png)

## Structure

The Client Center has a hierarchical menu structure consisting of several **sections** and **pages**. Each works with accurate and simplified data to implement a seamless platform experience, allowing customers to look at documents important to them **on-demand**.

> [!Important]
>
> User access to the Client Center is determined through **external access roles**. You can learn more about them **[below](index.md#role-based-access)**.


### Home

This is the default landing page of the Client Center, offering quick access to all **orders**, **invoices**, and **due payments** based on predefined role access. It also keeps a real-time metric of how many orders and invoices were produced for the current month.

![picture](pictures/home_v26.png)

> [!Warning]
> 
> As of v.26, the Chat integration is **no longer available**.


### Orders

This section is responsible for storing existing orders and facilitating the creation of new ones.

It is comprised of two pages:

* **[Orders](orders/orders.md)**
* **[New Order](orders/new-order.md)**

> [!NOTE]
> 
> The New Order page offers a built-in interactive module for creating new orders. It is **disabled** by default for security reasons. <br>
> For more information on how to enable it, please refer to the **[Settings and error reference](https://docs.erp.net/tech/modules/crm/clientcenter/reference.html#isneworderenabled-setting)** manual.


### Billing

This section keeps a log of billing-related documents and allows for their close inspection.

It is comprised of three pages:

* **[Invoices](billing/invoices.md)**
* **[DuePayments](billing/due-payments.md)**
* **[Payment History](billing/payment-history.md)**

### User Management

The **[User Management](user-management/index.md)** page manages a customer's existing users by adding them or removing them from the Client Center.

It also determines the level of access they have.

![picture](pictures/user_management.png)

### Customer Profile

In **Customer Profile**, users can view information about their registered company, including UIN and VAT number.

Users with external role **L40 - Billing** and above can also access a dedicated **Files** panel for customer-related company documents.

The panel shows files attached to the customer record that are available to both internal and external users, such as contracts, annexes, agreements, catalogs, and other company-related documents. Customers can:

* view and download available files;
* upload new files directly from Client Center.

Uploaded files are saved to the customer record and made available to both internal and external users.

If there are no accessible documents, the panel displays the message **"No documents available."**

![Client Center – Files panel in Customer Profile](pictures/cc-documents-customer-profile.png)

> [!Tip]
>
> Depending on your business' size and reach, you can create and manage **multiple** Client Centers. <br> <br> This could be useful for departments dealing with unique sets of tasks and issues, as their customized version of the Client Center will remain completely tailored to the users they’re serving.


## Role-based access

Individual access to the Client Center is determined based on the **[external access role](../sales/customers/external-access.md#roles)** a user is assigned.

Each subsequent role in the table below also includes the rights granted by the previous:

| Role                      | Home | Orders | Billing | User Management | Customer Information | Notes                                                                                                                     |
| ------------------------- | ---- | ------ | ------- | --------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **L10 - Basic**           | ✅    | ❌      | ❌       | ❌               | ✅                    | Basic access to the **Home** and **Customer Profile** pages.                                                              |
| **L20 - Orders**          | ✅    | ✅      | ❌       | ❌               | ✅                    | Access to **[Orders](orders/index.md)** and **[New Order](orders/new-order.md)**, excluding Price, Discount and Amount.   |
| **L30 - Orders + Prices** | ✅    | ✅      | ❌       | ❌               | ✅                    | Like **L20 Orders**, but including Price, Discount and Amount.                                                            |
| **L40 - Billing**         | ✅    | ✅      | ✅       | ❌               | ✅                    | Adds access to **[Invoices](billing/invoices.md)**, **[Due Payments](billing/due-payments.md)**, and **Payment History**. |
| **L80 - Admin**           | ✅    | ✅      | ✅       | ✅               | ✅                    | Full access, including to **[User Management](user-management/index.md)**.                                                |
| **L90 - Owner**           | ✅    | ✅      | ✅       | ✅               | ✅                    | Same as Admin, but Owner access **cannot** be revoked by anyone, including Admins.                                        |

> [!NOTE]
> 
> Any registered user can be added to a Client Center by another user with external access role **Admin** and above. <br>
> To see how users are defined for a Client Center, please read the following **[step-by-step guide](https://docs.erp.net/tech/modules/crm/clientcenter/how-to/setup-a-new-user-account-v26.html)**.


## Multi-customer login

The Client Center offers **multi-customer support**, which allows users to have easy access to specific data for more than one customer.

The relationship between users and customers is derived from the @@name **[External Access table](https://docs.erp.net/tech/modules/crm/sales/customers/external-access.html)**, which is used as a point of reference for establishing the type of access a user has to a particular customer.

Users can also be granted access for customer data through the **[User Management page](https://docs.erp.net/tech/modules/crm/clientcenter/user-management/index.html)**, provided there is already one Admin or Owner who can directly **[add them](https://docs.erp.net/tech/modules/crm/clientcenter/user-management/index.html#add-user)**.

**Example:**

| User | Customer     | Role                      | Notes                           |
| ---- | ------------ | ------------------------- | ------------------------------- |
| John | Nimero Ltd   | **L40 - Billing**         | Access to billing-related data. |
| John | Olivia-Green | **L30 - Orders + Prices** | Full access to Orders.          |

The **quick-switch** mechanism of the Client Center allows for an easy back-and-forth navigation between customers.

Located at the upper-right corner of the platform, it dynamically fetches the latest information from the **External Access** table.

![picture](pictures/multi_customer.png)

If multiple customers are detected for the same user, upon first-time login, the user will be **asked** to select a customer they wish to log into.

This choice will be **stored** as a cookie in the browser, allowing for future sign-ins to be **automated** and not requiring the selection again.

![picture](pictures/popup_select.png)

If the user has access only to a single customer, this pop-up will not appear and the login will complete at once.

> [!IMPORTANT]
>
> Users can perform a couple of handy actions in the Client Center: <br>
> - **Customize** a page's layout with **[Grid Control](grid-control.md)** capabilities <br>
> - **Cancel** already issued sales orders before they're finalized. <br>
> - **Download** orders and invoices as PDF files. 


## Primary and ship-to customers

Starting with ERP.net version 27, the type of customer selected in Client Center determines which order and billing views are available and how [New Order](orders/new-order.md) is filled in.

* The **primary customer** is the customer the order is placed for. It appears in the **Customer** field and is the customer associated with the invoice.
* The **ship-to customer** is the recipient of the delivery. It appears in the **Ship to** field.

The **Allow Use As Primary Customer** and **Allow Use As Ship To Customer** settings on the [customer record](../sales/definitions/define-customers.md#most-common-fields) determine which roles the selected customer can serve.

| Selected customer   | Views under Orders          | Views under Billing                                                                                          |
| ------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Primary only        | **Orders**                  | **Invoices**, **Due Payments**, **Payment History**                                                          |
| Ship-to only        | **Shipping**                | **Shipping Due Payments**, **Shipping Payment History**; **Invoices** is visible but disabled                |
| Primary and ship-to | **Orders** and **Shipping** | **Invoices**, **Due Payments**, **Payment History**, **Shipping Due Payments**, **Shipping Payment History** |

The table shows how the customer configuration affects the views. [Role-based access](#role-based-access) and [website settings](reference.md) still apply.

### Example: A head office and a delivery location

Lumira Trade manages orders and invoices centrally. Its Sofia location is configured as a ship-to customer only. With the appropriate access, a user logged in as **Lumira Trade, Sofia Location** can review orders for delivery to that location in **Shipping** and review related payments in the shipping payment views. **Invoices** remains visible in the menu but cannot be opened from that customer context. A user with billing access to the head office can select the primary customer to review its invoices.

> **Screenshot to add before publishing:** `pictures/cc-ship-to-location-menu.png` — show **Lumira Trade, Sofia Location** selected, with **Shipping** and the disabled **Invoices** item visible in the menu. Replace this reminder with the screenshot.

### Why New Order shows the delivery location in both fields

When you select a ship-to-only location, Client Center looks for a customer record for the location's **Parent Party** in the same enterprise company. The record must have **Allow Use As Primary Customer** enabled. If no matching record is found, [New Order](orders/new-order.md) fills both **Customer** and **Ship to** with the selected location.

If you expect the head office in **Customer**, check that the location's **Parent Party** is the head office's party, that both customer records belong to the same enterprise company, and that **Allow Use As Primary Customer** is enabled on the head office's customer record.

## Explore the Client Center

* **[Orders](https://docs.erp.net/tech/modules/crm/clientcenter/orders/index.html)**
* **[Billing](https://docs.erp.net/tech/modules/crm/clientcenter/billing/index.html)**
* **[User Management](https://docs.erp.net/tech/modules/crm/clientcenter/user-management/index.html)**
* **[Settings and errors](https://docs.erp.net/tech/modules/crm/clientcenter/reference.html)**
* **[Grid control](https://docs.erp.net/tech/modules/crm/clientcenter/grid-control.html)**
* **[Step-by-step guides](https://docs.erp.net/tech/modules/crm/clientcenter/how-to/index.html)**

> [!NOTE]
> 
> The screenshots outside the Primary and ship-to customers section are from v.26 of the platform.
