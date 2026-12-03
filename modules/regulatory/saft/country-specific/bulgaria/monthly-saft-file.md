# Месечен SAF-T файл

Месечният SAF-T файл за България съдържа счетоводните записи и първичните документи за отчетния месец, както и номенклатурите, които тези записи използват. Тази справка показва откъде ERP.net взема стойностите на XML таговете и какво записва при липсващи данни. За стъпките за генериране вижте [Експорт на SAF-T](saft-export.md).

## 1. Заглавна част (**AuditFile/Header**)

Отчетният период се взема от SAF-T декларацията, а не от датата на създаване на декларацията или на XML файла.

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Източник или правило</span> |
| --- | --- |
| **AuditFileVersion** | **1.0.3**. |
| **AuditFileCountry** | **BG**. |
| **AuditFileDateCreated** | Дата на създаване на XML файла във формат **YYYY-MM-DD**. |
| **SoftwareCompanyName** | **ERP.BG**. |
| **SoftwareID** | **ERP.net**. |
| **SoftwareVersion** | Версията на ERP.net. |
| **Company/RegistrationNumber** | Регистрационен номер на фирмата, свързана със собствената фирма от декларацията. |
| **Company/Name** | Име на същата фирма. |
| **Company/Address/StreetName** | Адрес по регистрация на фирмата. |
| **Company/Address/City** | Град от регистрационните данни на фирмата. |
| **Company/Address/Country** | **SaftCode** на държавата, а при липса — **IntrastatCode**. Ако и двата кода липсват, тагът се пропуска. |
| **Company/Address/AddressType** | **StreetAddress**. |
| **Company/Contact/ContactPerson/FirstName** | Име на лицето за контакт, избрано в SAF-T профила за собствената фирма. |
| **Company/Contact/ContactPerson/OtherTitles** | Длъжност на лицето за контакт от SAF-T профила. |
| **Company/Contact/Telephone** | Телефон на лицето за контакт от SAF-T профила. |
| **Company/Contact/Email** | Имейл на лицето за контакт от SAF-T профила. |
| **Company/BankAccount/IBANNumber** | Код на банковата сметка на субекта на собствената фирма. |
| **Company/BankAccount/SortCode** | Банков код от същата сметка. |
| **Ownership/IsPartOfGroup** | Настройката „Част от група“ от SAF-T профила за собствената фирма. |
| **Ownership/BeneficialOwnerNameCyrillicBG** | Име на български на физическото лице, посочено като действителен собственик в профила. |
| **Ownership/BeneficialOwnerEGN** | Национален номер на българския действителен собственик. |
| **Ownership/BeneficialOwnerNameLatinForeign** | Име на латиница на чуждестранния действителен собственик. |
| **Ownership/BeneficialCountryForeign** | Код на гражданството на чуждестранния действителен собственик: **SaftCode**, иначе **IntrastatCode**. |
| **Ownership/BeneficialCountryForeignCode** | Същият източник като за **BeneficialCountryForeign**. |
| **Ownership/UltimateOwnerNameCyrillicBG** | Име на българската фирма, посочена като краен собственик. |
| **Ownership/UltimateOwnerUICBG** | Регистрационен номер на българската фирма, посочена като краен собственик. |
| **Ownership/UltimateOwnerNameCyrillicForeign** | Име на кирилица на чуждестранната фирма, посочена като краен собственик. |
| **Ownership/UltimateOwnerNameLatinForeign** | Име на латиница на чуждестранната фирма, посочена като краен собственик. |
| **Ownership/CountryForeign** | При местна или многонационална група: код на държавата на крайния собственик (**SaftCode**, иначе **IntrastatCode**). Ако и двата липсват — празен низ. Извън тези случаи — **00**. |
| **DefaultCurrencyCode** | Код на базовата валута на собствената фирма. |
| **SelectionCriteria/TaxReportingJurisdiction** | **NRA**. |
| **SelectionCriteria/SelectionStartDate** | **PeriodStartDate** от SAF-T декларацията — първият ден на отчетния месец. |
| **SelectionCriteria/SelectionEndDate** | **PeriodEndDate** от SAF-T декларацията — последният ден на отчетния месец. |
| **TaxAccountingBasis** | Стойността за собствената фирма в активния SAF-T профил. |

> [!NOTE]
> Базовата спецификация посочва **Company/Contact/ContactPerson/LastNamePrefix** за фамилията на лицето за контакт. Точното име на тага не е потвърдено с примерен експорт.

### Пример: експорт за октомври, създаден през ноември

Ако SAF-T декларацията е за октомври 2026 г., а файлът е генериран на 5 ноември 2026 г., заглавната част съдържа следните стойности:

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Стойност</span> |
| --- | --- |
| **SelectionCriteria/SelectionStartDate** | **2026-10-01** |
| **SelectionCriteria/SelectionEndDate** | **2026-10-31** |
| **AuditFileDateCreated** | **2026-11-05** |

Ноемврийската дата показва кога е създаден файлът; тя не измества отчетния период.

## 2. Номенклатури и салда (**AuditFile/MasterFilesMonthly**)

### 2.1. Счетоводни сметки (**GeneralLedgerAccounts/Account**)

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Източник или правило</span> |
| --- | --- |
| **AccountID** | Код на SAF-T сметката от записа за синтетичната сметка в `Saft_Profile_Accounts_Table` на активния SAF-T профил. |
| **AccountDescription** | Описание на счетоводната сметка. |
| **TaxpayerAccountID** | Пълен номер на счетоводната сметка в ERP.net (**AccountFullNumber**). |
| **AccountType** | Вид на сметката от `Saft_Profile_Accounts_Table`: активна, пасивна или активно-пасивна. |
| **OpeningDebitBalance** | Начално дебитно салдо в базова валута от обобщената оборотна ведомост (**OpeningDebitBase**). |
| **OpeningCreditBalance** | Начално кредитно салдо в базова валута от обобщената оборотна ведомост (**OpeningCreditBase**). |
| **ClosingDebitBalance** | Крайно дебитно салдо в базова валута от обобщената оборотна ведомост (**ClosingDebitBase**). |
| **ClosingCreditBalance** | Крайно кредитно салдо в базова валута от обобщената оборотна ведомост (**ClosingCreditBase**). |

Ако SAF-T сметка се използва в други секции, но няма движение в оборотната ведомост, тя се добавя с нулеви салда и се свързва с първата реална сметка от `Saft_Profile_Accounts_Table`. Стойностите по подразбиране при [подготовката на данните](saft-data-preparation.md) предотвратяват записването на **NULL** в задължителни полета; няма посочен универсален заместващ **AccountID**.

### 2.2. Клиенти и доставчици (**Customers/Customer**, **Suppliers/Supplier**)

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Източник или правило</span> |
| --- | --- |
| **CustomerID** / **SupplierID** | Идентификатор на субекта, формиран по правилата по-долу. |
| **CompanyStructure/RegistrationNumber** | Регистрационен номер на фирмата или национален номер на физическото лице; ако липсва — **CustomerID** или **SupplierID**. |
| **CompanyStructure/Name** | Име на български при българска фирма или българско гражданство. |
| **CompanyStructure/NameLatin** | Име на латиница при чуждестранна фирма или чуждо гражданство. |
| **CompanyStructure/Address/StreetName** | Адрес по регистрация на фирмата. Базовата спецификация не задава стойност за физически лица. |
| **CompanyStructure/Address/City** | Град от данните за фирмата или физическото лице. |
| **CompanyStructure/Address/Country** | Код на държавата на фирмата или на гражданството: **SaftCode**, иначе **IntrastatCode**. Ако и двата липсват — **BG** и информационно съобщение. |
| **RelatedParty** | **Y**, ако субектът е отбелязан като свързано лице за собствената фирма в `Regulatory.Saft.ProfileParties`; иначе **N**. |
| **AccountID** | SAF-T сметката, по която се отчита салдото. Базовата спецификация посочва **411** за клиенти и **401** за доставчици, без да установява пълния набор от приложими сметки. |
| **OpeningDebitBalance** | Началното нетно салдо в базова валута, ако е положително. |
| **OpeningCreditBalance** | Абсолютната стойност на отрицателното начално нетно салдо. При нулево салдо се извежда само кредитният таг с **0**. |
| **ClosingDebitBalance** | Крайното нетно салдо в базова валута, ако е положително. |
| **ClosingCreditBalance** | Абсолютната стойност на отрицателното крайно нетно салдо. При нулево салдо се извежда само кредитният таг с **0**. |

Салдата се определят по собствена фирма, сметка и аналитичен ключ на контрагента. Съответствието между счетоводната и SAF-T сметката и значимата позиция на аналитичния ключ се вземат от `Saft_Profile_Accounts_Table`. За доставчиците нетното салдо е **дебит минус кредит в базова валута за всички валути**, а не само за валутата на конкретния ред в аналитичната ведомост.

#### Формиране на **CustomerID** и **SupplierID**

| <span style="font-size: 1.1em;">Условие</span> | <span style="font-size: 1.1em;">Стойност</span> |
| --- | --- |
| Попълнена е характеристиката **@Saft_PartyId** на субекта | Въведената стойност има предимство пред генерирането на идентификатор. |
| Българска фирма с валиден регистрационен номер | **10** + регистрационен номер. |
| Фирма от ЕС извън България | **11** + код на държавата + регистрационен номер. |
| Фирма извън ЕС | **12** + код на държавата + регистрационен номер. |
| Физическо лице с валиден национален номер | **13** + национален номер. |
| Физическо лице без валиден национален номер, с известно гражданство | **14** + код на държавата + **PartyCode**. |
| Българска фирма без валиден БУЛСТАТ, с въведена държава | **14BG** + **PartyCode**. |
| Няма валиден идентификационен номер и няма държава или гражданство | **15** + **PartyCode**. |

Кодът на държавата **в самия идентификатор** се определя чрез **IntrastatCode**. Приоритетът на **SaftCode** в описаните XML тагове за държава не променя формирането на идентификатора.

### 2.3. Продукти (**Products/Product**)

Включват се уникалните продукти от редовете на включените продажни и покупни фактури.

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Източник или правило</span> |
| --- | --- |
| **ProductCode** | **Product.PartNumber**. |
| **Description** | **Product.ProductName**. |
| **ProductCommodityCode** | **Product.IntrastatCommodityCode**; за услуги — **00000000**. |
| **UOMBase** | SAF-T кодът от `Saft_Profile_Measurement_Units_Table` за мерната единица по подразбиране в базовата измерителна категория на продукта. |
| **UOMStandard** | SAF-T кодът от `Saft_Profile_Measurement_Units_Table` за стандартната мерна единица на продукта. |
| **UOMToUOMBaseConversionFactor** | **ConvertToBaseDivisor / ConvertToBaseMultiplier** от преобразуването между стандартната и базовата мерна единица. |

### 2.4. Мерни единици (**UOMTable**)

| <span style="font-size: 1.1em;">XML таг или стойност</span> | <span style="font-size: 1.1em;">Източник или правило</span> |
| --- | --- |
| Код на мерната единица в **UOMTableEntry** | Уникалните кодове от **UOMBase** и **UOMStandard** на включените продукти. Кодът идва от номенклатурния запис, посочен в `Saft_Profile_Measurement_Units_Table`. |
| **UOMTableEntry/Description** | **Name** от номенклатурния запис, посочен в `Saft_Profile_Measurement_Units_Table`. |

Името на дъщерния XML таг за кода на мерната единица не е потвърдено.

### 2.5. Данъчни кодове (**TaxTable/TaxTableEntry**)

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Източник или правило</span> |
| --- | --- |
| **TaxType** | Типът данък от **TaxInformation** на включените счетоводни редове и редове на продажни и покупни фактури. |
| **Description** | **Data3** от първия съответстващ запис за типа данък в номенклатурата **Saft_Tax_Codes**. |
| **TaxCodeDetails/TaxCode** | Кодът от **TaxInformation** на същите редове. |
| **TaxCodeDetails/Country** | **BG**, независимо от държавата на контрагента. |

## 3. Счетоводни записи (**AuditFile/GeneralLedgerEntries**)

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Източник или правило</span> |
| --- | --- |
| **NumberOfEntries** | Брой включени счетоводни транзакции. |
| **TotalDebit** | Сума на дебитите на включените редове в базова валута. |
| **TotalCredit** | Сума на кредитите на включените редове в базова валута. |
| **Journal/JournalID** | **GL**. |
| **Journal/Description** | **Счетоводни записи**. |
| **Journal/Type** | **GLEntry**. |
| **Journal/Transaction/TransactionID** | Идентификатор на счетоводната статия. |
| **Journal/Transaction/Period** | Месецът от **DocumentDate** на статията. |
| **Journal/Transaction/PeriodYear** | Годината от **DocumentDate** на статията. |
| **Journal/Transaction/TransactionDate** | **ReferenceDate** от секция „Документ“ на статията; при липса — **DocumentDate**. |
| **Journal/Transaction/Description** | Бележките към статията (**DocumentNotes**). |
| **Journal/Transaction/SystemEntryDate** | Датата от **ReleaseTime** на статията. |
| **Journal/Transaction/GLPostingDate** | **DocumentDate** на статията. |
| **Journal/Transaction/CustomerID** и **Journal/Transaction/SupplierID** | Ако има свързан контрагент, съответният таг съдържа неговия идентификатор от **MasterFilesMonthly**, а другият — **0**. При липса на контрагент и двата съдържат идентификатора на подателя. |

Следващите пътища са относителни спрямо **Journal/Transaction/Line**:

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Източник или правило</span> |
| --- | --- |
| **RecordID** | Идентификатор на реда на счетоводната статия. |
| **AccountID** | SAF-T кодът, към който е съпоставена счетоводната сметка на реда в `Saft_Profile_Accounts_Table`. |
| **TaxpayerAccountID** | Номер на счетоводната сметка на реда в ERP.net. |
| **CustomerID** / **SupplierID** | Контрагентът се определя от значимата позиция на аналитичния ключ, зададена за сметката в `Saft_Profile_Accounts_Table`. Правилото за **0** и за идентификатора на подателя се прилага според контрагента **на реда**. |
| **Description** | Сметка + аналитичен ключ + рефериран документ. |
| **DebitAmount/Amount** | Дебит в базова валута (**DebitBC**). |
| **DebitAmount/CurrencyCode** | Код на валутата на реда. |
| **DebitAmount/CurrencyAmount** | Дебит във валутата на реда (**Debit**). |
| **CreditAmount/Amount** | Кредит в базова валута (**CreditBC**). |
| **CreditAmount/CurrencyCode** | Код на валутата на реда. |
| **CreditAmount/CurrencyAmount** | Кредит във валутата на реда (**Credit**). |
| **TaxInformation/TaxType** | **TaxCodeEntry.Data1** от `Saft_Profile_Tax_Code_By_Accounts_Table` по сметка, аналитичност и тип документ; без съответствие — **000**. |
| **TaxInformation/TaxCode** | **TaxCodeEntry.Code** от същия запис в `Saft_Profile_Tax_Code_By_Accounts_Table`; без съответствие — **000000**. |
| **TaxInformation/TaxAmount/Amount** | **0** за код **000000**; иначе сумата в базова валута от приложимия дебитен или кредитен блок. |
| **TaxInformation/TaxAmount/CurrencyCode** | Базовата валута на собствената фирма за код **000000**; иначе валутата от приложимия дебитен или кредитен блок. |
| **TaxInformation/TaxAmount/CurrencyAmount** | **0** за код **000000**; иначе сумата във валутата от приложимия дебитен или кредитен блок. |

Дебитният или кредитният блок се пропуска, когато сумата по съответната страна е нула и в базова, и в оригинална валута. Настройката **AmountType** в `Saft_Profile_Tax_Code_By_Accounts_Table` може да е **Base** или **Tax** (по подразбиране **Tax**). Самата настройка не потвърждава отделно правило за запис на данъчната основа в XML.

## 4. Първични документи (**AuditFile/SourceDocumentsMonthly**)

### 4.1. Продажни и покупни фактури (**SalesInvoices**, **PurchaseInvoices**)

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Продажни фактури</span> | <span style="font-size: 1.1em;">Покупни фактури</span> |
| --- | --- | --- |
| **NumberOfEntries** | Брой включени продажни фактури. | Брой включени покупни фактури. |
| **TotalDebit** | Сума на **InvoiceLineAmount** за редовете с индикатор **D**. | Сума на **InvoiceLineAmount** за редовете с индикатор **D**. |
| **TotalCredit** | Сума на **InvoiceLineAmount** за редовете с индикатор **C**. | Сума на **InvoiceLineAmount** за редовете с индикатор **C**. |
| **Invoice/InvoiceNo** | **DocumentNo**. | **ReferenceDocumentNo**; при липса — **DocumentNo**. |
| **Invoice/AccountID** | **411**; за свързано лице — **415**. | **401**; за свързано лице — **405**. |
| **Invoice/InvoiceDate** | **DocumentDate**. | **DocumentDate**. |
| **Invoice/InvoiceType** | ДДС кодът за типа документ от `Finance.Vat.BGVATDocumentTypeVATCodes`. | ДДС кодът за типа документ от `Finance.Vat.BGVATDocumentTypeVATCodes`. |
| **Invoice/SelfBillingIndicator** | **N**. | **N**. |
| **Invoice/TransactionID** | Идентификатор на първата намерена счетоводна статия, за която фактурата е родителски документ. | Същото правило за покупната фактура. |
| **Invoice/CustomerInfo/CustomerID** | Идентификаторът на клиента от **MasterFilesMonthly**. | — |
| **Invoice/CustomerInfo/Name** | Име на субекта на клиента. | — |
| **Invoice/CustomerInfo/BillingAddress/City** | Град от данните за клиента. | — |
| **Invoice/CustomerInfo/BillingAddress/Country** | Код на държавата или гражданството: **SaftCode**, иначе **IntrastatCode**, иначе **BG**. | — |
| **Invoice/SupplierInfo/SupplierID** | — | Идентификаторът на доставчика от **MasterFilesMonthly**. |
| **Invoice/SupplierInfo/Name** | — | Име на субекта на доставчика. |
| **Invoice/SupplierInfo/BillingAddress/City** | — | Град от данните за доставчика. |
| **Invoice/SupplierInfo/BillingAddress/Country** | — | Код на държавата или гражданството: **SaftCode**, иначе **IntrastatCode**, иначе **BG**. |

Следващите пътища са относителни спрямо **Invoice/Line**:

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Продажни фактури</span> | <span style="font-size: 1.1em;">Покупни фактури</span> |
| --- | --- | --- |
| **AccountID** | SAF-T сметка от `Saft_Profile_Account_By_Products_Table` по тип продукт и тип документ. | SAF-T сметка от `Saft_Profile_Account_By_Products_Table` по тип продукт и тип документ; за протокол за ВОП вижте по-долу. |
| **ProductCode** | **Product.PartNumber**. | **Product.PartNumber**. |
| **Quantity** | Количество от реда. | Количество от реда. |
| **UnitPrice** | **LineAmount / Quantity**. | **LineAmount / Quantity**. |
| **TaxPointDate** | **DeliveryDate** на фактурата. | **ReferenceDate**; при липса — **DocumentDate**. |
| **Description** | Описание на продукта от реда (**ProductDescription**). | Име на продукта от реда (**ProductName**). |
| **InvoiceLineAmount** | **LineAmount** по базовата спецификация. | **LineAmount** по базовата спецификация; за специални редове — сумата по правилата по-долу. |
| **DebitCreditIndicator** | Базовата спецификация посочва **D**, а за тип **03** или **13** — **C**. Окончателният индикатор и правилото за знака не са потвърдени за всички видове продажни редове. | **DebitCreditIndicator** от записа за сметката на реда в `Saft_Profile_Account_By_Products_Table`. |
| **TaxInformation/TaxType** | **TaxCodeEntry.Data1** от `Saft_Profile_Tax_Code_By_Deal_Types_Table` по тип сделка и тип документ. | **TaxCodeEntry.Data1** от `Saft_Profile_Tax_Code_By_Deal_Types_Table` по тип сделка и тип документ. |
| **TaxInformation/TaxCode** | **TaxCodeEntry.Code** от същия запис в `Saft_Profile_Tax_Code_By_Deal_Types_Table`. | **TaxCodeEntry.Code** от същия запис в `Saft_Profile_Tax_Code_By_Deal_Types_Table`. |
| **TaxInformation/TaxAmount/Amount** | Разпределеният ДДС за реда, превалутиран в базова валута. | Същото правило; за специални редове се използва изчисленият ДДС. |
| **TaxInformation/TaxAmount/CurrencyCode** | Код на валутата на фактурата. | Код на валутата на фактурата. |
| **TaxInformation/TaxAmount/CurrencyAmount** | Разпределеният ДДС за реда във валутата на фактурата. | Същото правило; за специални редове се използва изчисленият ДДС. |

При търсенето в `Saft_Profile_Tax_Code_By_Deal_Types_Table` се използва типът сделка на реда, а при липса — типът сделка на фактурата. ДДС за обикновен ред се взема от разпределените суми за конкретния ред и типа сума за ДДС на собствената фирма.

#### Специални редове при покупни фактури

**Протокол за вътреобщностно придобиване (ВОП), InvoiceType = 09.** Ако протоколът няма собствени редове, се използват редовете от референтните покупни фактури, свързани чрез разпределената допълнителна сума **за ДДС**. Други допълнителни суми не са източник на референтни редове. **Line/AccountID** се определя чрез `Saft_Profile_Account_By_Products_Table` по типа продукт и типа документ на оригиналната покупна фактура, посочена като референтен документ на протокола.

**Митническа декларация, InvoiceType = 07.** Редовете се генерират за стоките от внос и, ако има мито, за митото. Те не се копират от референтни документи.

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Източник или правило</span> |
| --- | --- |
| **Line/ProductCode** | **IMPORTED_PRODUCTS** за стоките от внос; **CUSTOMS_AMOUNT** за митото. |
| **Line/Description** | **Стоки внос** или **Мито**. |
| **Line/AccountID** | **4531** и за двата вида редове. |
| **Line/Quantity** | **1** за всеки генериран ред. |
| **Line/UnitPrice** и **Line/InvoiceLineAmount** | За стоките: данъчната основа от допълнителната сума за ДДС минус сумата от **CUSTOM_DUTY**. За митото: сумата от **CUSTOM_DUTY**. |
| **Line/TaxPointDate** | **ReferenceDate** на митническата декларация; при липса — **DocumentDate**. |
| **Line/DebitCreditIndicator** | **D**. |
| **Line/TaxInformation/TaxType** и **Line/TaxInformation/TaxCode** | От `Saft_Profile_Tax_Code_By_Deal_Types_Table` по типа сделка на самата митническа декларация. |
| **Line/TaxInformation/TaxAmount/CurrencyAmount** | Пропорционален ДДС: **общ ДДС × сума на реда / обща данъчна основа**. |
| **Line/TaxInformation/TaxAmount/Amount** | Пропорционалният ДДС за реда, превалутиран в базова валута. |
| **Line/TaxInformation/TaxAmount/CurrencyCode** | Код на валутата на документа. |

**Фактура без редове и без ДДС, разпределен към друг документ.** Ако има подходяща допълнителна сума, се създава ред според съответствието в `Saft_Profile_Account_By_Additional_Amount_Table`. Данъкът е **TotalDistributedAmount** от допълнителната сума с типа за ДДС на собствената фирма.

### 4.2. Плащания (**Payments**)

| <span style="font-size: 1.1em;">XML таг</span> | <span style="font-size: 1.1em;">Източник или правило</span> |
| --- | --- |
| **NumberOfEntries** | Брой включени плащания. |
| **TotalDebit** | Сума на дебитните редове в секцията. |
| **TotalCredit** | Сума на кредитните редове в секцията. |
| **Payment/PaymentRefNo** | Идентификатор на плащането (**PaymentID**). |
| **Payment/TransactionID** | Идентификатор на първата намерена счетоводна статия, за която плащането е родителски документ. |
| **Payment/TransactionDate** | Дата на пускане на плащането (**ReleaseDate** в спецификацията). |
| **Payment/PaymentMethod** | SAF-T код на платежния механизъм от `Saft_Profile_Payment_Type_Table` по тип плащане. |
| **Payment/Description** | Име на типа документ + номер на плащането + дата на документа. |
| **Payment/Line/AccountID** | SAF-T сметка от `Saft_Profile_Payments_Table` по платежна сметка, тип документ, посока и основание за плащане. |
| **Payment/Line/CustomerID** | При тип контрагент **C** в `Saft_Profile_Payments_Table` — SAF-T идентификаторът на клиента; при **N** — идентификаторът на собствената фирма; иначе **0**. |
| **Payment/Line/SupplierID** | При тип контрагент **S** в `Saft_Profile_Payments_Table` — SAF-T идентификаторът на доставчика; при **N** — идентификаторът на собствената фирма; иначе **0**. |
| **Payment/Line/DebitCreditIndicator** | От същия запис в `Saft_Profile_Payments_Table` за посоката на плащането: приход — **D**, разход — **C**. |
| **Payment/Line/PaymentLineAmount** | **Amount** от реда на платежната транзакция. Ако плащането няма редове, се извежда един ред с **TotalAmount** от плащането. |

> [!NOTE]
> Обръщането на знака на **PaymentLineAmount** при противоположни посоки на плащането и на платежното искане в реда е предвидена промяна, а не част от описаното базово правило. Предвидената промяна не засяга **DebitCreditIndicator**.

## Вижте също

- [Експорт на SAF-T](saft-export.md)
- [Подготовка на данните за SAF-T](saft-data-preparation.md)
- [Номенклатури на НАП](nra-nomenclatures.md)
