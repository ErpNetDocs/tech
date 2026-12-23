# Products

Products are the goods and services a company buys, sells, or otherwise uses in its business. A product can be tangible, such as a building, a vehicle, a device, or an item of clothing. Services are examples of intangible products.

In @@name, the product definition brings together the information needed to identify and classify a product and use it in business processes. It includes:

- Product name and part number
- Product group and product type
- Measurement unit
- Brand
- Costing currency

The product definition can display additional panels for [product dimensions](product-dimensions/index.md), current stock, serial numbers, lots, and product prices. See [Product definition](../../crm/sales/definitions/define-products.md) for instructions on creating a product and configuring its settings.

## Part numbers, product codes, serial numbers, and lots

A **part number** identifies the product record. It is required and must be unique across the database. The product name does not have to be unique: two products can have the same name as long as their part numbers are different.

A **product code** is an alternative way to find and select the same product. You can register a barcode, a supplier's item code, or a customer's item code without changing the part number. A product can have different codes in different coding systems. See [Product codes](product-codes.md) and [Coding systems](coding-systems.md).

A **serial number** identifies an individual unit rather than the product record. It lets you track which unit was sold to a customer or is covered by a warranty. When a product is marked **Serialized**, specify the serial number of the unit when processing it in logistics documents that require serial tracking. See [Serial numbers](serial-numbers/index.md).

A **lot** identifies a batch of units of the same product. A product can have multiple lots, for example to distinguish units with different expiry dates or units received or produced under different orders. See [Lots](../../logistics/inventory/concepts/lots.md).

The product definition can specify:

- Whether lots are prohibited, optional, or required.
- The automatic issue order: first in, first out (FIFO); last in, first out (LIFO); or first expired, first out (FEFO). See [Lots issue](../../logistics/concepts/lots-issue.md).
- The standard cost per lot, the standard price per lot, and the standard lot size.

The example below shows two products with the same name but different part numbers. The first product has a code in each of two coding systems. Its three units have distinct serial numbers and are split between two lots.

| Part number | Product name | Supplier code | Customer code | Serial number | Lot number (expiry date) |
| --- | --- | --- | --- | --- | --- |
| P-100 | Filter | SUP-42 | CUST-81 | SN-001 | LOT-A (2027-06-30) |
| P-100 | Filter | SUP-42 | CUST-81 | SN-002 | LOT-A (2027-06-30) |
| P-100 | Filter | SUP-42 | CUST-81 | SN-003 | LOT-B (2027-09-30) |
| P-200 | Filter | SUP-73 | CUST-92 | — | — |

## Product groups and product types

Every product belongs to a user-defined [product group](product-groups/index.md). Groups organize the catalog by criteria that suit the company, such as goods, materials, or services. A group can also supply defaults when a product is created, including the next part number, the default measurement unit, a mask for the product name, and the default product type.

A [product type](product-types/index.md) controls how a product is handled in business processes, for example whether it can be stocked, shipped, or serviced. Use groups to organize the catalog and types to configure product behavior. For company-specific settings, see [Product types by enterprise company](product-types-by-enterprise-company.md).

## Measurement units

A product can be recorded in different units for stock, sales, and purchasing:

- The **base measurement category** determines the base unit used for stock quantities and reporting.
- The **measurement unit** is the default unit when the product is added to a document.
- The **purchase measurement unit** can provide a different default for purchasing documents.

Use [Product dimensions](product-dimensions/index.md) to define how quantities convert between the product's measurement categories. For background, see [Measurement categories](https://docs.erp.net/model/entities/General.Products.MeasurementCategories.html) and [Measurement units](https://docs.erp.net/model/entities/General.Products.MeasurementUnits.html).

| Part number | Product name | Base measurement category | Default measurement unit | Purchase measurement unit | Product dimensions |
| --- | --- | --- | --- | --- | --- |
| P-100 | Filter | Pieces (PCS) | Kilogram (kg) | Pallet | 1 PCS = 5 kg; 1 pallet = 10 PCS |

In this example, the purchase document can use pallets, while the quantity in stock is recorded in pieces. Receiving two pallets adds 20 pieces at the configured ratio.

If the actual quantity differs from the standard conversion, enable **Allow variable measurement ratios** to adjust the base quantity manually on receiving order and transaction lines where supported. See [Variable (dynamic) measurement ratios](variable-dynamic-measurement-rations.md).

## Other settings

### Costing and production

- **Costing currency** determines the currency in which the product cost is calculated. If no currency is specified for the product, the base currency of the enterprise company is used.
- **Costing method** can be set on the product. If it is not set there, the enterprise company's costing method applies.
- **Flushing method** controls how materials are issued from stock for production: manually through consumption documents, automatically when the work order is released, or automatically when it is finished.

### Availability, catalogs, and pictures

- **Active** lets you activate or deactivate an item as it enters or leaves the company's sales or procurement assortment.
- Catalog settings determine whether the product is shown in catalogs related to its product group. **Is featured** marks the product for prominent placement in promotional materials and on web pages.
- You can attach one or more product pictures. Depending on the view or layout, pictures can appear in product searches, reports, or printed documents.

### Intrastat and additional product settings

For products reported in Intrastat, configure the **Intrastat commodity code**, **Intrastat supplementary unit**, and **origin country** as applicable.

The product definition also includes settings for:

| Setting | Purpose |
| --- | --- |
| Short name | Provides a compact label for devices or layouts with limited space, such as mobile screens and fiscal printers. |
| Expiry period | Sets the default shelf life in days from the production date. |
| Guarantee period | Specifies the warranty period in days for a product type that allows servicing. |
| Cargo type | Classifies the product for transport, for example as container or liquid cargo. |
| Minimum sales quantity and minimum sales price | Record the minimum sales quantity in the base unit and the minimum selling price. |
| Planning demand time fence | Sets the demand planning time fence in days. |
| Scrap rate | Records expected loss when the product is a production ingredient. |
| ABC class | Ranks products by importance, from A to C, with A representing the highest-priority products, typically those with the highest turnover or value. |
| Valuation group | Groups products for offsetting shortages and surpluses in inventory reconciliations. |
| Excise settings | Record the excise product code and, for applicable alcoholic products, the alcoholic strength used in excise reporting. |

## Related articles

- [Coding systems](coding-systems.md)
- [Product codes](product-codes.md)
- [Product definition](../../crm/sales/definitions/define-products.md)
- [Product dimensions](product-dimensions/index.md)
- Product pictures
- [Products - business rules](https://docs.erp.net/model/entities/General.Products.Products.html#business-rules)
- [Product types](product-types/index.md)
- [Product types by enterprise company](product-types-by-enterprise-company.md)
- [Serial numbers](serial-numbers/index.md)
- [Variable (dynamic) measurement ratios](variable-dynamic-measurement-rations.md)
- [Product relations](product-relations/index.md)
