# Product types by enterprise company

Use product types by enterprise company to classify the same [product](index.md) differently across companies without creating separate product records.

## Business need

ERP.net supports multiple enterprise companies in a single database. These companies can share a product catalog, document workflows, and accounting templates.

Enterprise companies that share a product catalog may use the same product in different ways. One company may manufacture it as a finished product, another may buy and resell it as merchandise, and a third may use it as a material in production. Each company can use the product type that reflects its operations while keeping the same product record and code.

## Use cases

- Classify a product as a finished product for the company that manufactures it and as merchandise for the company that resells it.
- Classify the same product as a material for a company that uses it in production.
- Set company-specific types only where needed. Companies without an override use the default type from the product record.

### Example: Lumira 40 aluminum profile

**Lumira 40** is a fictional aluminum profile with a default product type of **Merchandise**. Two companies need a different classification; the trading company uses the default.

| Enterprise company | Company-specific product type | Line Product Type after saving a document with an empty field |
| --- | --- | --- |
| Manufacturer | Finished product | Finished product |
| Assembly company | Material | Material |
| Trading company | Not set | Merchandise |

With the feature enabled, all three companies select the same product. The document's enterprise company determines which type is copied to the line. The trading company gets **Merchandise** because it has no company-specific type.

## Who uses this feature

- **Administrators** enable the feature.
- **Product data managers** maintain the default product type and company-specific overrides.
- **Accountants** configure accounting templates and verify the results of posting and SAF-T exports.
- **Document users** continue to select the same product regardless of the enterprise company.

## How it works

1. **Enable the feature.** Set the `/Documents/UseLineProductType` configuration key to `1`. If the key is missing or set to `0`, the system does not populate the line field automatically.
2. **Set company-specific types.** On the product record, use the **Product Types by Enterprise Company** panel to select a product type for each enterprise company that needs an override.
3. **Copy the type to the document line.** With the feature enabled, saving a document populates an empty **Line Product Type** field based on the enterprise company on the document and the product on the line. If there is no company-specific type, the system copies the default product type. It does not overwrite a value that is already present.
4. **Use the line type in accounting.** With the feature enabled, accounting postings can use the stored line product type when the accounting template is configured to use it. Enabling the feature does not modify existing templates.
5. **Select the new amount source.** The new amount source in accounting templates groups net amounts by line product type. If **Line Product Type** is empty, the amount source uses the default product type from the product record.
6. **Use the line type in SAF-T.** When determining the account, the SAF-T export uses the stored **Line Product Type** if the feature is enabled and the field is populated. If the feature is disabled or the field is empty, the export uses the default product type. The export does not populate or recalculate the field.

## How to use it

1. Enable `/Documents/UseLineProductType` and check the product's default type.
2. In **Product Types by Enterprise Company**, add overrides only for companies that need a different type.
3. Save a test document for a company with an override and verify **Line Product Type**. Repeat for a company without an override to verify the default type is used.
4. In each accounting template that should use the line type, select the new amount source and verify the resulting posting. If you use SAF-T, verify the account selected in a test export as well.

> [!NOTE]
> Enabling the feature does not populate existing document lines in bulk.