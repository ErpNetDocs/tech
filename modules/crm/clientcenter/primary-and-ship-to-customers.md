# Primary and ship-to customers

In [Client Center](index.md), the customer you are working with determines which orders and payments you can see and how a new order is filled in. For example, a retail chain can manage orders and invoices centrally, while each store can review the orders and payments related to deliveries to that store.

- The **primary customer** is the customer the order is placed for. In the order, this is the **Customer** field. Invoices are associated with the primary customer.
- The **ship-to customer** identifies the recipient of the delivery. In the order, this is the **Ship to** field. It lets a store or branch see orders assigned to it for delivery, even when the order is placed for the head office.

> [!NOTE]
> This functionality is available from ERP.net version **27**.

## How the selected customer affects Client Center

If you have access to more than one customer, use the [customer selector](index.md#multi-customer-login) in the upper-right corner. Client Center uses the **Allow Use As Primary Customer** and **Allow Use As Ship To Customer** settings on the [selected customer's record](../sales/definitions/define-customers.md#most-common-fields) to determine how it behaves.

In [New Order](orders/new-order.md), **Customer** and **Ship to** are read-only and filled in automatically. To place an order for delivery to a specific store or branch, select that location in Client Center before opening **New Order**. You cannot choose a different ship-to customer on the order itself.

| Selected customer can be used as | **Customer** in **New Order** | **Ship to** in **New Order** | Order views | Billing views |
| --- | --- | --- | --- | --- |
| Primary only | Selected customer | Blank | **Orders** | **Invoices**, **Due Payments**, **Payment History** |
| Ship-to only | Primary customer linked to the location through its parent party, if found; otherwise the selected customer | Selected customer | **Shipping** | **Shipping Due Payments**, **Shipping Payment History**; no access to invoices |
| Both primary and ship-to | Selected customer | Selected customer | **Orders** and **Shipping** | **Invoices**, **Due Payments**, **Payment History**, **Shipping Due Payments**, **Shipping Payment History** |

[**Orders**](orders/orders.md) shows orders where the selected customer is in **Customer**. **Shipping** shows orders where it is in **Ship to**, regardless of who placed the order. In [**Billing**](billing/index.md), **Shipping Due Payments** shows outstanding payments related to deliveries to the selected customer, and **Shipping Payment History** shows payments made for those deliveries. **Invoices** shows invoices for the selected customer in its capacity as a primary customer, not invoices for deliveries to it as a ship-to customer. The usual [role-based access rules](index.md#role-based-access) still apply.

## Example: A head office and a store

Northwind Retail manages invoices at its head office, but East Store needs to place orders and track deliveries for its own location. Northwind Retail is configured as a primary customer only, and East Store as a ship-to customer only. East Store's party is linked to Northwind Retail's party as its parent, and both customer records belong to the same enterprise company.

1. A user with access to East Store selects it and opens **New Order**. Client Center fills in **Customer** with Northwind Retail and **Ship to** with East Store.
2. East Store can see the order in **Shipping**. With the appropriate billing access, it can also review the related payments in the shipping payment views, but it cannot view Northwind Retail's invoices from the East Store context.
3. A user with access to Northwind Retail can select it to see the same order in **Orders** and review the head office's invoices in **Invoices**, if their access role allows it.

## If both fields show a ship-to-only customer

When no customer enabled for primary use is found for the selected location's parent party in the same enterprise company, Client Center fills both fields with the selected location. If you expect the head office in **Customer**, check the location's parent party, the enterprise company on both customer records, and whether **Allow Use As Primary Customer** is enabled on the head office's record.
