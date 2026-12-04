# Product types

In ERP.net, a **product type** classifies products for automatic posting. Accounting templates can use the type to post amounts to different general ledger accounts and combine amounts from several products of the same type into a single voucher line. For purchase invoices, the product type also determines which custom properties users can fill in on each line for account analysis.

A **product group** organizes the product catalog. It can suggest a default product type for new products, but it does not replace the product type as a posting criterion.

## Posting amounts by product type

Use the **By Product Type** amount source in an accounting template to group net document amounts by the type assigned in the product definition. Amounts for different products of the same type are added together for posting, while amounts for different types can be posted to separate accounts according to the template. This reduces the number of accounting voucher lines without changing the total or losing the original line detail on the invoice.

### Example: Posting goods and installation services

An invoice includes three lines for the fictional Lumira 40 product range:

| Invoice line | Product type | Net amount |
| --- | --- | ---: |
| Lumira 40 aluminium profile | Goods | 600.00 |
| Lumira 40 connector kit | Goods | 150.00 |
| Lumira 40 installation | Services | 250.00 |

With the template configured to post the two types separately, the profile and connector kit are combined into one posting line of **750.00** for **Goods**. Installation is posted on a separate line of **250.00** for **Services**. The invoice still shows all three items. This example shows only the net-amount lines, not the full accounting voucher.

## Account analysis on purchase invoice lines

Configure purchase invoice line custom properties on the product type to match the dimensions of the account used for that type. When a product is selected on a purchase invoice line, its type determines the applicable custom properties. The user selects the dimension values on the invoice line so they can be used on the account in the generated voucher. If a property is marked as required on the product type, ERP.net checks that a value is entered when the purchase invoice is planned.

For example, a supplier invoices **Lumira 40 installation**. The accounting template posts the **Services** type to an external services expense account that uses a **Cost Center** dimension. Configure the corresponding custom property on the product type. The invoice user selects **Production** on the invoice line. The template determines the account; the selected value identifies which cost center incurred the expense.

If you replace a product on an invoice line with one of a different type, review the custom properties before proceeding. Properties that do not apply to the new type can be removed. See [how product changes apply custom properties](https://docs.erp.net/model/business-rules/R31508-27.html) and [how required values are checked](https://docs.erp.net/model/business-rules/R27444.html).

## Configure product types

1. **Start with the chart of accounts.** For a given posting process, start with one product type for each distinct account to which product amounts need to be posted. Reuse a type when products share the same account, required dimensions, and operational settings. This is a configuration guideline, not a required one-to-one mapping across all accounting templates.
2. **Create and assign the types.** In the **Product Types** panel, define each type and assign it to the relevant products. The type can also control whether products can be stocked or shipped. If the type is blank when you select a group for a new product, ERP.net uses the group's default type first, then the general default type if one is set. See the [default product type rule](https://docs.erp.net/model/business-rules/R27477.html).
3. **Set up the accounting template and invoice properties.** Configure the amount source and the destination accounts. For purchase invoices, add the custom properties needed for the accounts. Do not create a separate product type for each dimension value: **Production** and **Administration**, for example, are values of **Cost Center** to select on the invoice line.
4. **Verify with a test invoice.** Include several products of the same type and at least one of another type. Check which amounts are combined, which accounts receive them, and whether the voucher contains the expected dimension values.

## See also

- [Product definition](https://docs.erp.net/tech/modules/crm/sales/definitions/define-products.html)
- [Product types by enterprise company](../product-types-by-enterprise-company.md) — use this setup when one product needs different types in different enterprise companies. It describes the separate **Line Product Type** amount source.
