# CRM

## 1. Bonus programs - Sum quantities regardless of measurement unit

The new **Sum Quantities Regardless Of Measurement Unit** checkbox in the bonus program definition allows products with different base measurement units to contribute to a shared quantity threshold. This supports bonus programs based on the combined numeric quantity of products selected through the **Products** panel or **Condition Product Group**, including its subgroups.

When the checkbox is selected, ERP.net sums the numeric base quantities of matching products regardless of their base measurement units, then compares the total with **Condition Min Quantity** and/or **Condition Max Quantity**. No conversion between measurement units is performed: for example, **60 pcs** of one product and **40 hours** of another contribute a numeric total of **100**, satisfying a minimum quantity threshold of **100**.

The checkbox is **disabled by default**, preserving existing behavior: quantities from products with different base measurement units are not added together, and products matched only through **Condition Product Group** do not contribute to the quantity total.

For configuration details and examples, see [Configuring bonus programs](../../../modules/crm/pricing/bonus-programs/configuration.md#sum-quantities-regardless-of-measurement-unit).

## 2. Compare competitor prices against your own products

With **Competitor Product Prices** in ERP.net Marketing, you can link each observed competitor price to the corresponding product in your own catalog, even when the competitor uses a different name or SKU. That gives marketing and pricing teams a shared reference for price reviews, rather than having to piece together old spreadsheets, screenshots, and notes.

- **Make fairer comparisons.** Record the currency, quantity, and unit alongside the price. If a competitor advertises a pack of 12 and you sell by the unit, you can see what the advertised price actually covers before comparing it with yours.
- **See how prices change over time.** Keep dated observations for the same product so you can see whether a price was observed once or appeared repeatedly.
- **Check the evidence before acting.** Record the source and add notes so colleagues can revisit the original offer and understand any conditions you captured, such as a limited-time promotion.

<img width="1902" height="485" alt="image" src="https://github.com/user-attachments/assets/9d9d412d-80cb-43e2-9770-ebb060493f93" />

## 3. Add products by distribution channel to sales orders

The new **Products by Distribution Channel** functional panel in the ERP.net Web Client lets you add products to a sales order directly from the assortment assigned to its distribution channel.

Open a sales order, select a **Distribution Channel** in the header, then choose **Form → Functional panels → Products by Distribution Channel**. The panel lists active products per distribution channel and refreshes when you change the channel.

Like the other three functional panels, users can click **+** to add a sales oredr line and product or increase its quantity, and **−** to decrease it. When the quantity reaches zero, the order line is removed.

The panel shows which products are assigned to the channel, not how many are in stock.

Learn how to use it [HERE](https://docs.erp.net/webclient/introduction/how-to/functional-panels/products-distribution-channel.html)

![picture](distribchannel.png)

## 4. Organize your products by "Brands"

ERP.net now has a dedicated **Brands** directory, giving teams one place to maintain the brand information they use across their product portfolio.

A product group tells you what a product is. A brand tells you the name it’s sold under. The new Brands directory lets you maintain each brand’s multilingual name, **logo**, and main manufacturer in one place. The optional Brand field in Products links each product to a shared brand record, so you don’t have to enter the same details separately for every product.

This makes it easier to:
- Find, filter, and select products by brand, even when they belong to different product groups.
- Analyze sales and review your product portfolio by brand, alongside your existing product categories.
- Reuse consistent brand information in product catalogs, reports, and integrations.

<img width="1576" height="662" alt="image" src="https://github.com/user-attachments/assets/00370ff6-1162-47d1-990b-76ae28c8f14a" />

