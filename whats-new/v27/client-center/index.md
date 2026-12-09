# Client Center

This page summarizes the Client Center changes in ERP.net v.27.

## Other features

### 1. Order visibility before release

Customers can see [orders](../../../modules/crm/clientcenter/orders/orders.md) once they reach the **Released** system state. Before release, an order is visible only if its distribution channel matches the current Client Center site's channel. Orders started in [New Order](../../../modules/crm/clientcenter/orders/new-order.md) are assigned that channel, so customers can still see them before submitting them.

For example, if a customer starts an order in **New Order**, it is visible as soon as it is saved. An order for the same customer that staff prepare in ERP.net on a different channel stays hidden until it reaches **Released**, assuming the existing access rules allow the customer to see both orders.

The same rule applies to the **Orders** list, search, filters, and direct links. Existing access rules still apply, and no new configuration is required.
