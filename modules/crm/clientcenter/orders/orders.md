# Orders

The **Orders** page lists the orders a customer can see in the Client Center.

Users can access the page for a customer with the **[external role](https://docs.erp.net/tech/modules/crm/sales/customers/external-access.html#roles)** **L20 - Orders** or higher.

![pictures](pictures/orders_page_new_new.png)

## Order visibility

Starting with ERP.net v.27, an order is visible before it reaches the **Released** system state only if its distribution channel matches the current Client Center site's distribution channel. This means that orders created outside the Client Center on a different distribution channel are hidden from customers on that site until they reach **Released**. Once an order reaches **Released**, its distribution channel no longer limits its visibility.

Orders started in [New Order](new-order.md) are assigned the current site's distribution channel. This lets customers find their saved orders before they submit them.

The rule applies to the **Orders** list, search results, filtered views, and direct links to order documents. Existing access rules and document type restrictions still apply. No new configuration is required for this rule.

### Example: Orders from two channels

A customer starts order 1001 on the Client Center site for the **Online** channel. As soon as the order is saved, it appears in **Orders**, even before submission, because its channel matches the site's channel.

A sales representative creates order 1002 in ERP.net for the same customer on the **Phone Sales** channel. Because its channel does not match, the order is not visible on the **Online** site until it reaches **Released**. This example assumes both orders meet the existing access and document type requirements.

### Details

You can find the following information about each order in the table:

- **Date** - Date of submission (or registration) of the document.
- **Type name** - Type of the document, e.g. Sales Order.
- **Document No** - The document number.
- **Amount** - The amount of the order. 
- **Status** - Current state of the order (e.g. New, Ordered, Cancelled).
- **Notes** - Optional order notes. The column is not shown by default and can be enabled from the [Column chooser](https://docs.erp.net/tech/modules/crm/clientcenter/grid-control.html#column-chooser).

> [!Important]
>
> Pricing data like **Amount** is visible ONLY to users with an external role **L30 - Orders with Prices** and above.

> [!NOTE]
>
> Orders that are started but not placed are automatically saved and registered with status **New**.

### Document types

By default, there is no document type restriction on the orders shown on this page.

Administrators can optionally configure it to display only orders of a certain type. 

If set, the **[OrderDocumentTypes JSON setting](https://docs.erp.net/tech/modules/crm/clientcenter/reference.html#orderdocumenttypes-setting)** determines which order document type or types can be shown.

## Order document 

If you click the **blue arrow button** on the leftmost portion of a row, you can open an order document.

Inside, you can find customer and enterprise company data, as well as individual lines breakdown.

![pictures](pictures/orders_sele.png)

**Notes**, if present, are displayed in the order document header.

It is possible to **download** an order as a PDF file.

![pictures](pictures/order_details_download.png)
   
If present, files attached to an order will be displayed in a dedicated section, along with their name, extension and size.

**Clicking once** on a file's name will trigger its download.

> [!NOTE]
> File attachments whose **[Access Permission](https://docs.erp.net/webclient/introduction/how-to/access-permission-field.html)** field is not set to **"Internal users + external users"** will not appear in the **Files** section. <br> <br>
> If none of the order’s attachments have this setting configured, the **Files** section will not appear at all.

![pictures](pictures/order_file_downloads_new.png)

You can also **cancel** a submitted order before it is released. This will trigger a notification for confirmation.

![pictures](pictures/order_cancel.png)

> [!NOTE]
> 
> The screenshots taken for this article are from v.26 of the platform.
