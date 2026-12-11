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
