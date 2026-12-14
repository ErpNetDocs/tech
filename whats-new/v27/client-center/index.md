# Client Center

This page summarizes the Client Center changes in ERP.net v.27.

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
