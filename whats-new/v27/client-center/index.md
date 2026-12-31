# Client Center

This page summarizes the Client Center changes in ERP.net v.27.

## Notable features

### 1. Support for Primary and Ship-to Customers

Managing orders and payments can be challenging for businesses operating across multiple locations, especially when some users work at company level and others at individual store or branch level.

In v.27, Client Center introduces support for primary and ship-to customers, making it easier to manage orders, deliveries, and related payments within the appropriate customer context.

The available views and order creation behavior automatically adapt to whether the customer selected in Client Center can be used as a primary customer, a ship-to customer, or both.

**Key capabilities:**

- A new **Ship to** field in **New Order**. Both **Customer** and **Ship to** are read-only fields, automatically populated based on the current customer context. To place an order for delivery to a specific location, the user must be working in the context of that location.

  <p><img src="pictures/ship-to-new-order.png" alt="New Order with Customer and Ship to filled in automatically" style="max-width: 100%; height: auto; box-sizing: border-box; border: 1px solid #d9dee5; box-shadow: 0 2px 5px rgba(0, 0, 0, 0.08);"></p>

- Separate **Orders** and **Shipping** views, allowing customers to review orders placed for them or orders assigned to them for delivery.

  <p><img src="pictures/ship-to-orders-shipping.png" alt="The Shipping view for the selected customer in Client Center" style="max-width: 100%; height: auto; box-sizing: border-box; border: 1px solid #d9dee5; box-shadow: 0 2px 5px rgba(0, 0, 0, 0.08);"></p>

- A new **Shipping Due Payments** view for outstanding payments related to deliveries to the selected customer.

- A new **Shipping Payment History** view for reviewing payments related to those deliveries.

  <p><img src="pictures/ship-to-billing-views.png" alt="Billing showing Shipping Due Payments and Shipping Payment History" style="max-width: 100%; height: auto; box-sizing: border-box; border: 1px solid #d9dee5; box-shadow: 0 2px 5px rgba(0, 0, 0, 0.08);"></p>

Invoices remain associated with the primary customer and are not accessible to customers configured exclusively as ship-to customers.

For example, a retail chain can manage its orders and payments at company level, while individual stores can place orders and review delivery-related information for their own location.

For configuration details and an example, see [Primary and ship-to customers](../../../modules/crm/clientcenter/index.md#primary-and-ship-to-customers).

### 2. Create a New Order from an Existing Order

In v.27, customers can use an existing order as a starting point for a repeat order. Open the [order details](../../../modules/crm/clientcenter/orders/orders.md#order-document) and select **Actions** > **Create copy**. This creates a separate draft that customers can review and edit in [New Order](../../../modules/crm/clientcenter/orders/new-order.md) before placing it. The original order is unchanged.

<p><img src="pictures/create-copy-order-action.png" alt="The Create copy option in the Actions menu of an order in Client Center" style="max-width: 100%; height: auto; box-sizing: border-box; border: 1px solid #d9dee5; box-shadow: 0 2px 5px rgba(0, 0, 0, 0.08);"></p>

If another draft already exists for the same customer and Client Center distribution channel, the **Unfinished order found** dialog offers three choices:

- **Open order** opens the existing draft for review and editing.
- **Create copy** creates a separate draft from the order being viewed and leaves the existing draft unchanged.
- **Cancel** closes the dialog without making changes.

For example, a restaurant that orders 12 cases of sparkling water each week can copy last week's order, change the quantity to 15 for a busy weekend, and place the new order without re-entering the product.

## Other features

### 1. Order visibility before release

Customers can see [orders](../../../modules/crm/clientcenter/orders/orders.md) once they reach the **Released** system state. Before release, an order is visible only if its distribution channel matches the current Client Center site's channel. Orders started in [New Order](../../../modules/crm/clientcenter/orders/new-order.md) are assigned that channel, so customers can still see them before submitting them.

For example, if a customer starts an order in **New Order**, it is visible as soon as it is saved. An order for the same customer that staff prepare in ERP.net on a different channel stays hidden until it reaches **Released**, assuming the existing access rules allow the customer to see both orders.

The same rule applies to the **Orders** list, search, filters, and direct links. Existing access rules still apply, and no new configuration is required.

### 2. Protected Owner role in Client Center

In version 27, **L90 – Owner**, the highest access role in Client Center, can no longer be managed from within Client Center. This restriction applies to everyone, including users who already have the Owner role, and helps prevent accidental changes to Owner access.

In **User Management**, users can no longer:

- Add a user with the **L90 – Owner** role.
- Assign **L90 – Owner** to an existing user.
- Edit an existing Owner’s access settings, including changing their role.
- Remove an existing Owner’s access.

For example, when an existing Owner hands over responsibility to a colleague with the **L80 – Admin** role, the Owner cannot promote the colleague or remove their own Owner access in Client Center. Both changes must be made outside Client Center.

### 3. Edit Submitted Orders Before Release

Need to correct an order after placing it? In v27, customers can edit a submitted order from the order details in Client Center while it is still **Firm Planned**. For example, if they ordered 12 units but only need 10, they can update the original order instead of canceling it and placing a new one.

<p><img src="pictures/edit-submitted-order-action.png" alt="The Edit action in the order details in Client Center" style="max-width: 100%; height: auto; box-sizing: border-box; border: 1px solid #d9dee5; box-shadow: 0 2px 5px rgba(0, 0, 0, 0.08);"></p>

**Key capabilities:**

- Change quantities or remove lines from an existing order.
- Replace a product on an existing line by entering the new product code.
- Save changes without changing the order’s status. Editing is no longer available once the order is **Released**.

<p><img src="pictures/edit-submitted-order.png" alt="A submitted order in edit mode in Client Center, showing an editable quantity" style="max-width: 100%; height: auto; box-sizing: border-box; border: 1px solid #d9dee5; box-shadow: 0 2px 5px rgba(0, 0, 0, 0.08);"></p>
