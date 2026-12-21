# WEB Client 

The @@webclientfull is the web-based user interface of the ERP.net business-management platform. It is one of the primary ways to access and interact with all the modules inside the ERP.net system—such as CRM, financials, inventory, production and more.

### ⭐ 1. A new way to set Default values

We have added a new table and entity, [Entity Attribute Default Values](https://docs.erp.net/model/entities/Systems.Core.EntityAttributeDefaultValues.html), for storing default values for fields. This is now the **preferred approach** for creating default values. Values configured through the new approach can be applied in both the **Desktop Client** and the **Web Client**.

<img width="433" height="216" alt="image" src="https://github.com/user-attachments/assets/a23b95ed-4190-41fd-a6e0-4b58d81f115e" /><br>


➡️**Who can configure defaults?**

The **Set** and **Manage** options are available to users with **Global Layout Manager permissions**. Other users do not see these options.

➡️**Set a value for the right context**

As in the Desktop Client, saving a default value in the Web Client lets you choose the conditions under which it applies.

Open a field’s context menu and select **Default attribute value → Set as default attribute value**.

<img width="1405" height="905" alt="image" src="https://github.com/user-attachments/assets/aa4eae52-75fb-4adc-9856-0e5d2ed9aa26" /><br>

The dialog shows the value you are saving and lets you select any applicable conditions:

- current user
- current role
- enterprise company
- company location
- language
- entity category

<img width="803" height="698" alt="image" src="https://github.com/user-attachments/assets/816f6a8b-87ac-4e1d-bf5f-0f8cd6d7dcc8" /><br>

You can also select "For all cases". In that case, the saved value is applied immediately when a new record is created. 

**OK** button creates a record in the new table that will be applied in the new objects.

<img width="1382" height="498" alt="image" src="https://github.com/user-attachments/assets/9a7aec0a-bd95-4d5b-ba23-4dbe49dfdf55" /><br>


When conditions are selected, the default applies in a matching context. If more than one saved default is applicable, the value matching the **most conditions** is used.

Default attribute values are *context-sensitive*. If the relevant context changes—for example, the user switches role, enterprise company, company location, language, or record category—the applicable defaults are evaluated for the new context.

➡️ **Review and manage saved values**

Use option "Manage default attribute value" to open the navigator and review or edit saved settings.

The existing "Default Values" records and the new "Entity Attribute Default Values" records are separate but they work in both the Desktop Client and the Web Client. **Before creating or changing a default, check both sets of records for settings that could apply to the same field in the same context.** This is recommended to avoid conflicting defaults.

> [!IMPORTANT]
> Administrators should carefully review saved settings — records in both the existing DataEntryDefaultValues table and the new EntityAttributeDefaultValues table — and avoid configurations that could apply to the same field in the same context. Although tests of the feature show that Desktop client "prefers" values from the old table, administrators need not rely on the order in which matching values are found to select a particular default.

Learn how to use the new entity from [HERE](https://docs.erp.net/webclient/introduction/how-to/create-default-value.html).

Learn more technical information [HERE](https://docs.erp.net/tech/advanced/concepts/default-value.html)

### 2. Search box for all list fields

Finding values in dropdown lists is now easier. Whenever you open a dropdown list using the **chevron**, a search box is now immediately available and ready for typing. Whether you need to find a Customer, a Responsible person, or a Product, just insert some key symbols into the Search box and the results will be filtered. This improvement is available consistently throughout the Web Client, helping you find and select values faster—regardless of the list size.

![picture](./pictures/searchbox.png)

### 3. Upload images directly to records in WEB Client

Users can now upload images directly to dedicated image fields in the ERP.net Web Client. For example, users will be able to add a product photo, a product group image, or a brand logo from the corresponding record, without switching to the desktop client for that upload.

**Tables and image fields**

| No| Record or image type | SQL table | SQL column(s) |
|---|---|---|---|
|1| Product photos | `Gen_Product_Pictures` | [`Picture`](https://docs.erp.net/model/tables/Gen_Product_Pictures.html) |
|2| Product group image | `Gen_Product_Groups` | [`Picture`](https://docs.erp.net/model/entities/General.Products.ProductGroups.html#picture) |
|3| Brand logo | `Gen_Brands` | [`Logo`](https://docs.erp.net/model/tables/Gen_Brands.html) |
|4| Product catalog logo and background | `Gen_Product_Catalogs` | [`Logo`, `Background_Image`](https://docs.erp.net/model/tables/Gen_Product_Catalogs.html) |
|5| Party photos and logos | `Gen_Party_Pictures` | [`Picture`](https://docs.erp.net/model/tables/Gen_Party_Pictures.html) |
|6| Image stored as a custom property value | `Gen_Property_Values` | [`Picture`](https://docs.erp.net/model/tables/Gen_Property_Values.html) |
|7| Image for an allowed custom property value | `Gen_Property_Allowed_Values` | [`Picture`](https://docs.erp.net/model/tables/Gen_Property_Allowed_Values.html) |
|8| Personal data processing consent image | `Pdm_Processing_Consents` | [`Consent_Image`](https://docs.erp.net/model/tables/Pdm_Processing_Consents.html) |
|9| User-defined business rule icon | `Sys_User_Business_Rules` | [`Icon`](https://docs.erp.net/model/tables/Sys_User_Business_Rules.html) |
|10| Business process diagram thumbnail | `Wf_Processes` | [`Thumbnail`](https://docs.erp.net/model/tables/Wf_Processes.html) |

**Quick guide on how to upload an image**

To upload an image, open the record in the ERP.net Web Client, choose **Edit**, select a file in the image field, and save. For product photos, use the product’s **Pictures** panel to add a photo or replace one on an existing row.

| Where | How it would work |
|---|---|
| **Record form** | Open the record, choose **Edit**, select a file in the image field, and **Save**. This is the clearest route for a product group image or a brand logo. |
| **Row panel** | For product photos, open the product’s **Pictures** panel, add or edit a photo row, select the file in its `Picture` field, and save. The photo belongs to that row, not to a single image field on the product itself. |
| **Navigator** | Upload from the image cell without opening the record, **if** that column has an upload control. 

### ⭐ 4. Edit documents even when their parent is restricted

The following system modification refers to users with restricted access to entities and or documents that are Parent documents of the current object.

Previously, a parent document you didn’t have permission to view could prevent you from saving changes or changing the state of a document you were authorized to update—even if you hadn’t changed the parent link.

Now, you can save changes and change the document’s state without removing the parent link or gaining access to the parent.

In the **Document Flow** panel, a **padlock icon** and the label **“Inaccessible document”** let you know that a linked document exists but you don’t have permission to view it. Its details remain hidden, and the rest of the document flow is still available.

The Parent documents appear as a system message _"#Error: You don't have access to entity ..."_ in the dedicated field, and in the navigator lines.

<img width="1912" height="989" alt="image" src="https://github.com/user-attachments/assets/d942ef62-56d6-4e25-8b35-5153f9021950" />


