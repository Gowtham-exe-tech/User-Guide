# Halleyx BSS platform
 
# Forms user guide
 
**Platform:** Base-tenant
 
**Module:** Forms
 
**Last Updated:** 18.12.2026
 
**Document version:** 1.0
 
---
## Table of contents

1. [Introduction](#1-introduction)
2. [Purpose of the Forms module](#2-purpose-of-the-forms-module)
3. [Form capabilities](#3-form-capabilities)
4. [Accessing the Forms module](#4-accessing-the-forms-module)
5. [Understanding the Forms landing page](#5-understanding-the-forms-landing-page)
6. [Creating a form](#6-creating-a-form)
7. [Understanding the form configuration page](#7-understanding-the-form-configuration-page)
8. [Configuring the form header](#8-configuring-the-form-header)
9. [Configuring the form body](#9-configuring-the-form-body)
10. [Configuring form fields](#10-configuring-form-fields)
11. [Configuring the form footer](#11-configuring-the-form-footer)
12. [Previewing the form](#12-previewing-the-form)
13. [Sharing the form](#13-sharing-the-form)
    - [Share window](#131-share-window)
    - [Static and dynamic links](#132-static-and-dynamic-links)
    - [Link settings](#133-link-settings)
    - [Link expiry](#134-link-expiry)
    - [Submission limit](#135-submission-limit)
    - [Attach a Response page to a Form](#136-attach-a-response-page-to-a-form)
14. [Saving and maintaining a form](#14-saving-and-maintaining-a-form)
15. [Practical example: equipment order form](#15-practical-example-equipment-order-form)
16. [Important usage notes](#16-important-usage-notes)

# Forms module user guide

## 1. Introduction

The Forms module allows users to create forms and response pages inside the platform. A form is made up of sections and fields that collect information from a person who opens it. Instead of creating a separate form page for every business process, users can configure the form they need by choosing its fields, arranging its sections and deciding how the form should look and behave.

The module provides a visual form builder. Users can create a form, connect it to a platform module, add and configure fields, arrange the form layout, customize the header and footer, select a theme, define rules, preview the result and share the form through the available link settings.

The Forms module supports two form types:

- **Form** – used to collect information from a user. A Form is connected to a platform module.
- **Response page** – used to display a response page as part of a form-related process. A linked module is not required for this type.

The options displayed on the configuration page depend on the type selected during form creation.

## 2. Purpose of the Forms module

The purpose of the Forms module is to give platform users a way to create and maintain forms that match their information-collection requirements.

**For example:** An organization may need to collect equipment requests, customer details, order information or other business data. The user can create a form for that purpose, add the information fields, group related fields into sections and connect the form to the relevant platform module.

The module helps users to:

- Create forms for different business processes.
- Connect a form to the platform module that it belongs to.
- Collect information using suitable field types.
- Group related fields into sections so that the form is easier to understand.
- Arrange fields in one-column or two-column layouts.
- Collect one set of information or allow multiple entries in a repeatable section.
- Divide a long form into steps.
- Configure field labels, required settings, visibility and validation.
- Add custom content to the form header and footer.
- Customize the form's primary, secondary and hover colours.
- Configure actions that run when the form loads or is submitted.
- Preview the form before making it available to users.
- Share a form using the link options available in the platform.

The Forms module is intended to make form creation configurable through the platform interface. Users should still make sure that the fields, rules and custom scripts they configure match the business process and have been tested before the form is used.

## 3. Form capabilities

### 3.1 Form creation and management

Users can create a Form or a Response page by entering its basic details. Created items appear in the Forms table, where users can find and open a form for configuration. The landing page also provides search, filters, table sorting, pagination and row-level actions.

### 3.2 Configurable form structure

A form can contain a header, a body and a footer. The body is organized into sections, and each section can contain fields. Users can add, edit, remove and rearrange sections and fields.

### 3.3 Section layouts and repeatable data

Sections can use a one-column or two-column layout. A section can also be configured to hold either one set of values or multiple entries:

- **Object** – use this when the section represents one set of information, such as one set of contact details.
- **Array** – use this when the user may need to enter multiple sets of information, such as several items or addresses.
- **Expandable array** – use this when repeated entries should be presented in an expandable section.
- **Non-expandable array** – use this when repeated entries should be displayed without the expandable section presentation.

The expandable option applies to array sections. Choose the data layout according to the information the form needs to collect.

### 3.4 Field configuration

Each field has settings that determine how it is identified, displayed and used. Depending on the selected input type, users can configure its field name, label, description, required status, visibility, read-only behaviour, tooltip and other type-specific options.

The field configuration panel also provides separate tabs for Visibility rule, Field validation and Custom logic.

### 3.5 Form steps

A form can be divided into multiple steps. Users can add steps, change their names, reorder them and delete steps, provided at least one step remains. The selected step is used while configuring that step's header and body.

### 3.6 Header and footer customization

Users can add custom HTML, CSS and JavaScript to the header and footer. This allows additional content and styling to appear around the form body. The header and footer are configured separately.

### 3.7 Theme and rules

The Theme tab provides controls for the form's primary, secondary and hover colours. The Rules tab provides Onload and Onsubmit script areas for form-level behaviour.

### 3.8 Preview and sharing

Users can preview the form and inspect its appearance using the available device layouts. The Share option opens the sharing configuration for a Form. Available link settings include link type and, where enabled, expiry and submission-limit settings.

## 4. Accessing the Forms module

Follow these steps to open the Forms module.

1. Open the platform login page.
2. Enter your work email address.
3. Enter your password.
4. Select **Login** to access the platform.
5. After the platform opens, look at the navigation bar on the left side.
6. Go to the **Settings** icon at the bottom of the left navigation bar.
7. Select **Forms** from the settings options.
8. The Forms landing page opens.

> **Note:** Use your organization-provided work email address and password. If you cannot log in, contact your platform administrator or follow your organization's account-access process.

## 5. Understanding the Forms landing page

The Forms landing page displays the forms available to you in a table. It is the starting point for creating a form or opening an existing one.

![Forms landing page](images/forms-landing-page.png)

### 5.1 Landing page controls

- **Search** – enter a search term to find a form in the listing.
- **Filter** – open the filter panel and narrow the listing using the available filter fields, such as creator, created date, last updated date, linked module, status and type, where available.

![Forms filter panel](images/form-filter-window.png)
- **Add Form** – open the form creation window.
- **Table columns** – display information such as serial number, form ID, name, status and description. The available columns can depend on the table configuration.
- **Column sorting** – use the sorting controls in a column heading to change the order of the records.
- **Row actions** – use the action menu at the end of a row to access the available actions, such as editing or deleting a form.
- **Form ID** – select a form ID to open that form's configuration page.
- **Pagination** – move between result pages and change the number of rows displayed per page.

## 6. Creating a form

### 6.1 Open the Add Form window

1. On the Forms landing page, select **Add Form**.
2. The Add Form modal window appears.
3. Enter the required details.

![Add Form modal-form](images/addForm-form-type.png)  ![Add Form modal-response page](images/addForm-modal-window.png) 

### 6.2 Complete the form details

The Add Form window contains the following fields:

| Field | Description | Required |
|---|---|---|
| Name | Enter a meaningful name to identify the form. | Yes |
| Type | Select **Form** or **Response page**. | Yes |
| Linked module | Select the platform module associated with the form. This field is displayed for a Form. | Yes for Form |
| Status | Select the available status. The initial value shown in the creation window is Draft. | Yes |
| Description | Enter a short description explaining the purpose of the form. The field allows up to 100 characters. | No |

### 6.3 Understand the form type

**Form**

Choose **Form** when you need to collect information from users. Select the relevant linked module, such as the module associated with the business process. The linked module is required for this type.

**Response page**

Choose **Response page** when you need a page to display as a response in a form-related process. The Linked module field is not required for this type. The configuration options shown after creation differ from those of a regular Form.

*Note:* Choose the type carefully. It determines which configuration options are available later and cannot be changed later once created.

### 6.4 Add the form

1. Check that the name and type are correct.
2. If you selected Form, make sure that a linked module is selected.
3. Check the status and description.
4. Select **Add**.
5. The modal closes and the new item is added to the Forms table.
6. Find the newly created item and select its **Form ID** to open the configuration page.

If the Add button is unavailable, check the required fields and any validation messages displayed in the modal.

## 7. Understanding the form configuration page

After selecting the Form ID in the landing page, the form configuration page opens. This is where you design the form and configure its behaviour.

![Form configuration page](images/form-configuration-page.png)

The page is organized into the following areas.

### 7.1 Form details panel

The left panel contains the basic form details:

- **Name** – identifies the form.
- **Type** – shows whether the item is a Form or Response page.
- **Linked module** – identifies the platform module connected to the Form.
- **Status** – controls the form status using the available status options.
- **Description** – provides a short description of the form.

The form status affects whether the configuration can be changed:

- **Draft** – the form can be configured and designed. Use this status while building and testing the form.
- **Active** – the form configuration settings are disabled. Complete and review the configuration before changing the status to Active.

Some form details may also be read-only depending on the form's state or the current configuration.

### 7.2 Template tab

The Template tab is used to build the form structure. It contains the Header, Body and Footer areas.

- **Header** – content displayed at the top of the selected form step.
- **Body** – the main area that contains sections and fields.
- **Footer** – content displayed at the bottom of the selected form step.

### 7.3 Theme tab

The Theme tab is used to customize the form's main colours.

- **Primary colour** – the main colour used by form controls and primary elements.
- **Secondary colour** – a supporting colour used by the form theme.
- **Hover colour** – the colour used for hover styling.

Review the selected colours in Preview to make sure that the form remains easy to read.

### 7.4 Rules tab

The Rules tab contains form-level script areas. These rules apply to the form as a whole, rather than to one individual field.

- **Onload** – runs when the form is initialized or loaded. Use it for actions that should happen when the form opens.
- **Onsubmit** – runs during the submission flow after validation passes. Use it for actions that should happen as the form is being submitted.

**Example: Onload**

For example, you may want to write a message to the browser console when an Equipment order form loads.

```javascript
console.log("Equipment order form loaded");
```

**Example: Onsubmit**

You may want to record a message when the user submits the form and the validation flow has passed.

```javascript
console.log("Equipment order form submission started");
```

These examples demonstrate when each rule runs. They do not change form data or display a message to the end user.

These are form-level rules. They are different from the Custom logic tab available while configuring an individual field or section.

Only users who understand the required JavaScript behaviour should add scripts. Incorrect scripts may affect form loading or submission. Use the platform-supported objects and functions only, and test the form in Preview before using it.

### 7.5 Step selector and step settings

The step selector and its settings are visible only in the **Template** tab. Use them to choose and manage the step whose Header, Body and Footer you are configuring.

You can:

- Add a step.
- Change a step name.
- Reorder steps.
- Delete a step, provided at least one step remains.

The header, body sections and footer are configured for the selected step. Select the correct step before making changes.

### 7.6 Preview, Share, Cancel and Save

The main actions are positioned in different areas of the configuration page:

- **Back** – appears in the top-left corner. Use it to navigate away from the configuration page and return to the previous page.
- **Share** – appears in the top-right corner. It opens the sharing options for a Form.
- **Preview** – appears in the top-right corner, beside Share. It opens a preview of the configured form. Use the available device-layout selector to inspect field placement, labels, spacing, header, footer and theme.
- **Cancel** – appears in the bottom-right area, beside Save. It clears or discards the recent unsaved changes made during the current configuration session. It does not navigate away from the configuration page.
- **Save** – appears in the bottom-right corner. It saves the form configuration.

The Share option is not displayed in the same way for a Response page. The normal form-sharing workflow described here applies to a Form.

**Important:** Use **Cancel** when you want to discard the recent changes without leaving the page. Use **Back** when you want to navigate away from the configuration page. Save the configuration before navigating away if you want to keep your changes.

## 8. Configuring the form header

The header appears at the top of the selected form step. Use it for content that should be displayed before the form body, such as a form title, a short instruction or other introductory information.

### 8.1 Add a header

1. Open the **Template** tab.
2. Locate the **Header** area.
3. Select **Add header**.
4. The header configuration panel opens.
5. Enter the header details and add the required HTML, CSS and JavaScript.
6. Save the header configuration.

A header can be edited or deleted after it has been added. The builder supports one header for a step.

### 8.2 Header configuration fields

| Field | Purpose |
|---|---|
| Header name | Required name used to identify the header configuration. |
| Description | Short explanation of the header. |
| Input type | Identifies the content as a Custom element. This field is read-only. |
| HTML | Defines the content that appears in the header. |
| CSS | Defines the visual styling of the header content. |
| Script | Defines JavaScript behaviour for the header. |

### 8.3 Example header HTML

The following is a simple example. You can change the text to match your form.

```html
<div class="form-header">
  <h2>Equipment order form</h2>
  <p>Complete the details below to submit your equipment request.</p>
</div>
```

### 8.4 Example header CSS

```css
.form-header {
  padding: 16px 20px;
  background: #f4f8f7;
  border-bottom: 1px solid #dce7e4;
}

.form-header h2 {
  margin: 0 0 8px;
  font-size: 22px;
  color: #183b36;
}

.form-header p {
  margin: 0;
  font-size: 14px;
  color: #52635f;
}
```

**Styling caution:** Be careful when using broad CSS selectors. For example:

```css
* {
  margin: 0;
  padding: 0;
}
```

The `*` selector applies to every element in the rendered form, not only the header. It can change the spacing of all sections and field components, which may affect the form layout. Prefer styling a specific class such as `.form-header` so that your CSS affects only the intended header content.

### 8.5 Header script

The Script field is for JavaScript behaviour required by the custom header. A static title and description do not need JavaScript, so leave the Script field empty when no interactive behaviour is required.

**Example: language selection control**

A header may contain a language selection dropdown with options such as English, Spanish and French. The following example reads the selected option and writes it to the browser console.

HTML:

```html
<div class="form-language">
  <label for="formLanguage">Choose language</label>
  <select id="formLanguage">
    <option value="en">English</option>
    <option value="es">Spanish</option>
    <option value="fr">French</option>
  </select>
</div>
```

Script:

```javascript
const languageSelect = document.getElementById("formLanguage");

if (languageSelect) {
  languageSelect.addEventListener("change", function () {
    console.log("Selected language:", this.value);
  });
}
```

This example demonstrates how a header dropdown can respond to a selection. It does not automatically translate the form. Actual form translation must use the language options and translation behaviour supported by the platform.

Make sure custom scripts are compatible with the form environment and test them in Preview. Do not add code that depends on undocumented global variables or platform internals.

## 9. Configuring the form body

The Body is the main area of the form. It contains sections, and each section contains the fields that collect information.

### 9.1 Add a section

1. Open the **Template** tab.
2. Locate the **Body** area.
3. Select **Add section**.
4. The section configuration drawer opens.
5. Choose the configuration option and enter the section details.
6. Select **Add** to place the section in the form.

You can edit or delete a section after it has been created. Sections can also be moved to change their order where the layout allows it.

### 9.2 Configure a section

When you add or edit a section, the Configuration tab contains the layout and data settings. The fields displayed depend on whether you choose a one-column or two-column layout.

![One-column section configuration](images/Addsection-1col-configuration.png)

![Two-column section configuration](images/AddSection-2col-configuration-window.png)

| Setting | Description |
|---|---|
| Select section layout | Choose **One Column** or **Two Column** to decide how fields will be arranged. |
| Column name | Enter a name for each column. Separate labels can be entered for the languages enabled for the tenant. |
| Data layout | Choose **Single section** when the section stores one set of information, or **Array** when it stores repeated entries. |
| Show as expandable section | When enabled for an Array section, repeated entries are displayed in an expandable section. |
| Use single header for both columns | Available for a two-column layout. Enable it when both columns should share one header. |

The section drawer also contains a **Custom logic** tab. Use it only when the section requires additional logic beyond the standard layout and data settings.

![Section custom logic](images/addSection-customLogic.png)

Complete the required column names for the languages configured in your tenant. For a two-column layout, enter the names for both columns. Select **Add** to create the section.

**Example: section-level custom logic**

Imagine an Order items section that stores repeated item entries. A section-level custom logic requirement might be to prepare or adjust the section's data before it is used by the form. The exact JavaScript variables and functions available for this operation depend on the platform's supported section-logic interface. Use the editor only when you have the correct platform-specific logic; do not paste a generic JavaScript example into it.

### 9.3 Choose a one-column or two-column layout

**One column**

Choose One column when fields should be displayed vertically in a single column. This is useful for forms with longer fields or when a simple top-to-bottom layout is preferred.

**Two columns**

Choose Two columns when related fields can be displayed side by side. Configure the column labels as required. The section configuration also provides an option to use a single header for both columns.

Check the layout in Preview, especially when the form will be used on smaller screens.

### 9.4 Choose the data layout type

The **Data layout** setting determines whether a section stores one set of information or multiple entries. Choose the layout based on the data the form needs to collect.

**Single section**

Choose **Single section** when the user needs to enter one set of information in that section.

Example: A Requester details section that collects one name, one email address and one phone number.

**Array**

Choose **Array** when the user may need to add more than one record of the same kind.

Example: An Order items section where the user can add several items, each with its own item name, quantity and description.

When you choose Array, you can also decide whether to display the repeated entries as expandable sections:

- **Show as expandable section enabled** – each repeated entry is presented in an expandable area. This is useful when a form may contain several records and you want to keep the page compact.
- **Show as expandable section disabled** – repeated entries are displayed without the expandable presentation.

Use Array only when the information represents multiple records. Do not choose it simply to change the visual appearance of a section.

For a two-column section, the **Use single header for both columns** option controls whether the columns share one header. This setting is separate from the data layout.

### 9.5 Add fields to a section

1. Find the section in the Body area.
2. Select **Add field** inside that section.
3. Choose the option to create a new field.
4. The Add field panel opens.
5. Configure the field using the available tabs.
6. Complete the required settings and select **Add**.
7. The field appears inside the selected section.

Use the edit control on an existing field when you need to change its configuration. Use the available delete control when a field is no longer required.

A Placeholder can be added when a blank layout block is needed instead of an input field.

## 10. Configuring a field

The Add field panel contains four tabs:

1. Configuration
2. Visibility rule
3. Field validation
4. Custom logic

![Add field configuration panel](images/editField-fieldValidation.png)

The available settings can vary according to the selected input type. Configure the field name and input type first, then complete the settings relevant to that field.

### 10.1 Configuration tab

The Configuration tab contains the field's identity, display and behaviour settings. Some settings are shown only for particular input types.

| Setting | Description |
|---|---|
| Field name | Required identifier used to identify the field in the form data. Use a clear, unique name. |
| Source | Optional source reference used by the field when applicable. |
| Label name | Text displayed to the person filling out the form. Separate labels can be provided for the languages enabled for the tenant. |
| Description | Additional information that explains the purpose of the field. |
| Input type | Required selection that determines which field component is displayed. |
| Mandatory | Makes the field required when the selected input type supports this setting. |
| Hide field | Hides the field from the form display. |
| Show placeholder as label | Uses the placeholder as the field's label presentation where supported. |
| Read only | Displays the field value without allowing the user to edit it. |
| Tooltip description | Adds guidance that users can view for the field. Tooltip content can be configured using the available tooltip modes. |

#### Field name

Enter a meaningful name that identifies the information being collected.

Example: `requesterName`, `deliveryAddress` or `itemQuantity`.

Avoid using the same field name for different fields in the same data structure. A clear field name also makes it easier to understand the form configuration later.

#### Source

Use Source when the field needs a source reference as part of its configuration. The exact source behaviour depends on the selected input type and the options available in the panel.

#### Label name

Enter the label that the person filling out the form should see. If multiple tenant languages are enabled, provide a label for each language that the form must support.

For example:

- English: Requester name
- French: Nom du demandeur
- Spanish: Nombre del solicitante

Use a label that clearly tells the user what information is expected.

#### Description

Enter additional information when the label alone is not enough to explain the field. Keep the description short and relevant.

#### Input type

Select the input type that matches the information the user needs to provide. The available input types are grouped by purpose in the next section.

#### Mandatory

Enable Mandatory when the user must provide a value before the form can proceed. This option is not displayed for every input type. For example, the field builder does not show it for Header, Button, Switch, Suite run and the upload field types.

#### Hide field

Enable this when the field should not be displayed in the form. Use a Visibility rule instead when the field should appear or disappear depending on another field's value.

#### Show placeholder as label

Enable this when the placeholder should also be used as the label presentation. This setting is not available for every input type. Make sure the field remains understandable to the person completing the form.

#### Read only

Enable Read only when the user should be able to see the field value but should not change it.

For example, a value populated by the platform may need to be displayed without allowing manual changes.

#### Tooltip description

Enable **Tooltip description** when users need additional guidance about a field. The tooltip configuration provides the following choices, depending on the selected mode:

- **Static value** – enter tooltip text. Separate tooltip text can be provided for each configured language. The text field has a 250-character limit.
- **Dynamic values** – choose how the tooltip content is obtained:
  - **Custom logic** – provide the logic used to determine the tooltip content.
  - **Field history** – display previous values from the field history. The maximum number of values can be configured from 1 to 7.
  - **Field data** – select the fields whose data should be used in the tooltip.

Keep tooltip content short and focused. It should help the user understand what to enter without repeating the field label.

### 10.2 Available input types

The Input type dropdown provides different field components for collecting, displaying or working with information. Choose a type based on the kind of information required in the form.

#### Text and content fields

| Field type | Purpose |
|---|---|
| Single line text | Collects short text, such as names, titles, or brief information. |
| Single Border text | Collects short text using a single-border input field. |
| Multi line text | Collects longer text, such as comments, feedback, or descriptions. |
| Text editor | Allows users to enter and format rich text. |
| Header | Displays headings or titles to organize form sections. |

#### Contact information fields

| Field type | Purpose |
|---|---|
| Email | Collects email addresses. |
| Phone number | Collects contact phone numbers. |
| URL | Collects website links or web addresses. |
| Address | Collects address information, such as street, city, state, and postal code. |

#### Numeric and financial fields

| Field type | Purpose |
|---|---|
| Number | Collects numerical values, such as quantities or measurements. |
| Currency | Collects monetary values, such as prices, fees, or expenses. |
| Formula | Displays calculated values based on a formula and other field values. |

#### Date and time fields

| Field type | Purpose |
|---|---|
| Date | Allows users to select a date using a date picker. |

#### Selection fields

| Field type | Purpose |
|---|---|
| Dropdown | Allows users to select one option from a predefined list. |
| Radio select | Displays multiple options and allows users to select one. |
| Checkbox | Allows users to select options using checkboxes. |
| Multiselect | Allows users to select multiple options from a list. |
| Switch | Allows users to enable or disable an option. |
| Status | Displays or collects a status value, such as Pending, Active, or Completed. |

#### Lookup and user fields

| Field type | Purpose |
|---|---|
| Lookup | Allows users to search for and select an existing record from a data source. |
| Multi lookup | Allows users to select multiple existing records from a data source. |
| User | Allows users to select an existing application user. |

#### File upload fields

| Field type | Purpose |
|---|---|
| Upload - Profile picture | Allows users to upload a profile image. |
| Upload - Regular | Allows users to upload a single file, such as a document or image. |
| Upload - Multiple | Allows users to upload multiple files in one field. |

#### Structured data fields

| Field type | Purpose |
|---|---|
| Collection | Groups related information into a structured collection of data. |
| Table | Displays information in rows and columns for working with tabular data. |

#### Display and document fields

| Field type | Purpose |
|---|---|
| Cards | Presents information in a card-based layout for easier viewing and selection. |
| Document template | Provides a document-template-based component for working with structured document content. |

#### Action fields

| Field type | Purpose |
|---|---|
| Button | Provides a clickable button for triggering an available form action. |
| Suite run | Provides a specialized component for Suite run-related functionality. |

#### Additional settings for selected input types

Some input types display extra settings after you select them. The following are available in the field configuration panel:

| Input type | Additional settings |
|---|---|
| Button | Button type, position and colour code. |
| Upload - Regular | Supported document types and maximum file size. |
| Upload - Multiple | Supported document types and maximum file size. |
| Checkbox | Label position. |
| Radio select | Label position. |
| User | User roles that can be selected. |
| Number | Minimum and maximum limits. |
| Lookup | A **Multi type** option that changes the lookup to allow multiple selections. |
| Table | Table column labels, column input type and data mapping for each column. |

For Upload - Regular and Upload - Multiple, the available file type and maximum-size choices are controlled by the platform. The current configuration panel includes JPG, JPEG, PNG, XLSX, PDF and TXT file types, and maximum-size choices of 1 MB, 5 MB, 10 MB, 15 MB and 20 MB.

The Multi lookup option is configured through the Lookup input type by enabling **Multi type**. It is not a separate lookup configuration panel.

Not every field type has the same settings. After selecting an input type, review the options displayed in the Configuration tab and complete the settings that apply to that field.

### 10.3 Visibility rule tab

The Visibility rule tab controls whether a field is shown or hidden based on the value or state of another field. This is useful when some questions are relevant only after the user makes a particular selection.

![Field visibility rule configuration](images/editFiled-visibilityRule.png)

The tab includes the following controls:

- **Visibility rule switch** – enables or disables the visibility rule for the field.
- **Field name and Input type** – identifies the field whose visibility is being configured.
- **When** – determines how multiple conditions are evaluated:
  - **All** – every configured condition must match.
  - **Any** – at least one configured condition must match.
- **Rule** – select the field or value that the condition should check, then select the comparison condition available for it.
- **Add condition** – adds another condition to the rule.
- **Then** – choose the action to perform when the condition or conditions match:
  - **Show field** – display the field.
  - **Hide field** – hide the field.

**Example: show equipment details only when needed**

Imagine the form contains these fields:

- Equipment required? – a field where the user chooses Yes or No.
- Equipment details – a field where the user enters the required equipment information.

Configure a visibility rule for **Equipment details** so that it is shown when **Equipment required?** matches Yes. Choose **Hide field** as the action when the condition does not match, if that is the intended behaviour.

**How to configure a visibility rule**

1. Open the field configuration panel for the field whose visibility you want to control.
2. Select **Visibility rule**.
3. Enable the Visibility rule switch.
4. Under **When**, choose **All** if every condition must be true, or **Any** if at least one condition is enough.
5. Configure the first rule by selecting the relevant field and comparison condition.
6. Select **Add condition** if another condition is required.
7. Under **Then**, choose **Show field** or **Hide field**.
8. Save the field configuration.
9. Open Preview and test the rule with values that make the condition true and false.

Use **All** for combined requirements. For example, show a delivery instruction field only when the delivery option is selected and the delivery method is not empty. Use **Any** when either of multiple conditions should cause the field to appear.

The available fields and comparison conditions depend on the selected input type and the values configured in the form. Use the options shown in the panel. Always test both outcomes in Preview so that a field does not remain visible when it should be hidden.

### 10.4 Field validation tab

The Field validation tab defines checks for an individual field. Validation helps ensure that the information entered by the user meets the form's requirements.

![Field validation configuration](images/editField-fieldValidation.png)

The tab includes:

- **Field validation switch** – enables or disables validation for the field.
- **Field name and Input type** – identifies the field being validated.
- **Rule** – select a validation condition that matches the selected input type.
- **Validation message** – enter the message that should be shown when the value does not satisfy the rule. The message can be configured for the languages available in the tenant.
- **Add condition** – add another validation condition when required.

The available validation conditions depend on the field type. For example, the Date field may provide conditions such as:

- Is empty
- Is selected date
- Is null
- Is not null
- Is before
- Is after
- Is greater than or equal to a specific date

Other input types may provide different conditions. Select a condition that matches the value the field is expected to collect.

**Example**

For a Required delivery date field, you may configure a rule to check whether the date is empty and provide a message such as “Select a delivery date.”

When configuring field validation:

1. Open the field configuration panel.
2. Select **Field validation**.
3. Enable the Field validation switch.
4. Select the validation condition from the Rule dropdown.
5. Add another condition if required.
6. Enter a clear validation message for the relevant language or languages.
7. Save the field configuration.
8. Open Preview and test values that should pass and fail the validation.

Good validation messages explain what the user should correct. For example:

- Enter a valid quantity.
- Select a delivery date.
- Provide a valid email address.

Avoid messages such as “Invalid input” when a more useful explanation can be provided. Do not assume that every input type supports the same validation conditions; use the options displayed for the selected field type.

### 10.5 Custom logic tab

The Custom logic tab provides additional field-level behaviour for supported fields. The controls shown depend on the selected input type.

For lookup fields, the tab provides a **Data mapping** switch and an editor area. Data mapping can be enabled when the values returned by the lookup source need to be mapped into the form's expected data structure.

![Field custom logic and data mapping](images/editField-customlogic-tab.png)

**Example: lookup field data mapping**

Imagine a lookup field that retrieves an employee record. The source record may contain several properties, while the form needs only the employee name and employee ID. Data mapping can be used to map the source data to the values expected by the form.

The exact mapping syntax depends on the data returned by the connected source and the format expected by the platform. Use the mapping format required by your integration; do not copy a generic JavaScript example unless it matches that format.

When using Custom logic:

1. Open the field configuration panel.
2. Select **Custom logic**.
3. Review the controls displayed for the selected input type.
4. For a supported lookup field, enable **Data mapping** if mapping is required.
5. Enter the mapping in the editor using the expected format.
6. Save the field configuration.
7. Test the lookup and confirm that the expected values are populated.

Custom logic can affect how a field behaves. Incorrect mapping or code may cause unexpected behaviour or errors. Use only the syntax and data structure supported by the platform.

### 10.6 How the four field tabs work together

The four tabs have different responsibilities:

| Tab | Main responsibility |
|---|---|
| Configuration | Defines the field identity, label, input type and basic behaviour. |
| Visibility rule | Defines when the field should appear or be hidden. |
| Field validation | Defines checks that determine whether the entered value is acceptable. |
| Custom logic | Provides additional field-level configuration for supported fields, such as lookup data mapping. |

For example, an Equipment details field may be configured as follows:

- Configuration – field name `equipmentDetails`, label “Equipment details”, and a suitable input type.
- Visibility rule – show the field only when “Equipment required?” is Yes.
- Field validation – require the user to provide the necessary details when the field is visible.
- Custom logic – use it when a supported field, such as a lookup, requires additional data mapping.

Always test the complete behaviour after configuring the tabs. A field may be configured correctly in one tab but still behave incorrectly if its conditions conflict with another setting.

## 11. Configuring the form footer

The footer appears at the bottom of the selected form step. Use it for supporting content that should appear after the body, such as instructions, contact information or other form-related content.

### 11.1 Add a footer

1. Open the **Template** tab.
2. Locate the **Footer** area.
3. Select **Add footer**.
4. Enter the footer details.
5. Add the required HTML, CSS and JavaScript.
6. Save the footer configuration.

A footer can be edited or deleted after it has been added.

### 11.2 Footer configuration fields

The footer uses the same configuration fields as the header:

| Field | Purpose |
|---|---|
| Footer name | Required name used to identify the footer configuration. |
| Description | Short explanation of the footer. |
| Input type | Identifies the content as a Custom element. This field is read-only. |
| HTML | Defines the content displayed in the footer. |
| CSS | Defines the visual styling of the footer content. |
| Script | Defines JavaScript behaviour for the footer. |

### 11.3 Example footer HTML

```html
<div class="form-footer-content">
  <p>Please review your information before submitting the form.</p>
  <p>For assistance, contact your platform administrator.</p>
</div>
```

### 11.4 Example footer CSS

```css
.form-footer-content {
  padding: 16px 20px;
  border-top: 1px solid #dce7e4;
  color: #52635f;
  font-size: 13px;
  text-align: center;
}

.form-footer-content p {
  margin: 4px 0;
}
```

### 11.5 Footer script

Use the Script field only when the footer needs JavaScript behaviour. A static footer does not need a script. Test any custom script in Preview before using the form.

## 12. Previewing the form

Preview allows you to inspect the form as it will appear when used.

1. Select **Preview** from the configuration page.
2. The preview page opens.
3. Use the device selector to switch between the available preview layouts.
4. Review the header, sections, fields, footer and theme.
5. Test visibility rules and field validation.
6. Return to the configuration page if changes are required.
7. Save the configuration after making changes.

Before sharing a form, check that:

- All required fields are present.
- Field labels are clear.
- The sections and columns are arranged correctly.
- Repeatable sections behave as expected.
- Visibility rules show and hide the correct fields.
- Validation messages are understandable.
- Header and footer content is displayed correctly.
- The form is readable in the available device layouts.

Preview is a testing view. It should not be treated as proof that every live-link access condition has been satisfied.

## 13. Sharing the form

The Share option is available for a regular Form from the form configuration page. It opens a window where you can obtain a form link and configure the available link settings.

To open the Share window:

1. Open the required Form from the Forms landing page.
2. On the configuration page, select **Share** in the top-right corner.
3. Review the link information displayed in the Share window.
4. Select **Link settings** when you need to change the link type, expiry or submission-limit settings.

### 13.1 Share window

The content of the Share window depends on the selected link type and whether that link is available.

**When a dynamic link is unavailable**

![Dynamic link unavailable message](images/share-dynamic-link-unavailable.webp)

If Dynamic link is unavailable, the Share window displays the message:

> Dynamic links are not available. Switch to Static to get the link.

In this state, the window does not display a URL to copy. Select **Link settings**, change the Link type to **Static link**, and save the setting. Return to the Share window to view the available static URL.

**When a static link is available**

![Static link with Copy option](images/share-static-link.webp)

When a static link is available, the Share window displays the URL in a text field and provides a **Copy** button.

1. Check that the displayed link belongs to the required Form.
2. Select **Copy** to copy the URL.
3. Share the copied link only with the intended recipients and according to your organization's process.

The example URL in the screenshot uses a local development address. The actual URL displayed in your environment may be different.

### 13.2 Static and dynamic links

The Link settings screen provides two link types:

- **Static link** – when selected and available, the Share window displays a URL with a **Copy** button.
- **Dynamic link** – can be selected in Link settings, but it may not be available for the current configuration. If unavailable, the Share window displays the message asking you to switch to Static.

Do not assume that a Dynamic link will always be generated. Check the message in the Share window. If the platform reports that Dynamic links are unavailable, select Static link to obtain a copyable URL.

### 13.3 Link settings

Select **Link settings** in the Share window to open the settings panel.

![Share link settings](images/share-link-settings.webp)

The Link settings panel contains the following controls:

| Setting | Description |
|---|---|
| Link type | Choose **Static link** or **Dynamic link**. |
| Set expiry | Enable this option when the link should have an expiry period. |
| Expiration Period | Enter the number of days for which the link should remain valid. This field is shown when Set expiry is enabled. |
| Form selection dropdown | Select the form or response page associated with the expiry setting, as applicable to the available configuration. |
| Set submission limit | Enable this option when submissions should be limited. |
| Specify Limit | Enter the permitted number of submissions. The screenshot shows the limit expressed **Per day**. |
| Form selection dropdown | Select the form or response page associated with the submission-limit setting, as applicable to the available configuration. |
| Cancel | Close the settings without applying the changes. |
| Save | Save the configured link settings. |

The **Expiration Period** and **Specify Limit** fields are marked as required when their corresponding settings are enabled. Complete the required values before selecting **Save**.

The form-selection dropdowns display **Choose form** before a selection is made. Choose the appropriate available item for the setting you are configuring. The available options may depend on the forms and response pages configured in your platform.

### 13.4 Link expiry

Enable **Set expiry** when the link should be available only for a defined period.

1. Open **Link settings**.
2. Enable **Set expiry**.
3. Enter the required number of days in **Expiration Period**.
4. Select the appropriate item from the form-selection dropdown, if required.
5. Select **Save**.

For example, entering `7` sets the configured expiry period to seven days. Confirm the intended validity period before sharing the link.

### 13.5 Submission limit

Enable **Set submission limit** when the number of submissions should be restricted.

1. Open **Link settings**.
2. Enable **Set submission limit**.
3. Enter the permitted number in **Specify Limit**.
4. Note the displayed unit, such as **Per day**.
5. Select the appropriate item from the form-selection dropdown, if required.
6. Select **Save**.

For example, entering `1` with the unit **Per day** configures a limit of one submission per day. Set the value according to the business requirement.

### 13.6 Attach a Response page to a Form

A Response page created in the Forms module can be selected through the form-selection dropdown available with the sharing settings.

To attach a Response page:

1. Open the Form to which you want to attach the Response page.
2. Select **Share** in the top-right corner.
3. Select **Link settings**.
4. Enable **Set expiry** or **Set submission limit** to display the related selection control.
5. Open the **Choose form** dropdown.
6. Select the required Response page from the available options.
7. Complete the required settings and select **Save**.

Choose the Response page that matches the response you want to use in the form flow. Review the selected item and the other link settings before sharing the Form.

## 14. Saving and maintaining a form

Save the form after completing or updating its configuration.

Before leaving the configuration page:

1. Check the form details.
2. Review the Template, Theme and Rules tabs.
3. Check each step.
4. Preview the form.
5. Correct any missing or incorrect configuration.
6. Select **Save**.
7. Use **Cancel** to clear the recent unsaved changes without navigating away. Use **Back** in the top-left corner when you want to leave the configuration page. Save first if you want to keep the changes.

Use the Forms landing page to return to the form later. Select its Form ID to open the configuration page again.

## 15. Practical example: equipment order form

This example brings the main Forms features together by creating an Equipment order form. Use it as a reference when building a form for a similar business process.

### 15.1 Create the form

From the Forms landing page:

1. Select **Add Form**.
2. Enter **Equipment order form** as the Name.
3. Select **Form** as the Type.
4. Select the relevant order-related option in Linked module.
5. Keep the status as **Draft** while designing the form.
6. Enter **Collect equipment order details** as the Description.
7. Select **Add**.
8. From the Forms table, select the new Form ID.

### 15.2 Configure the form structure

Open the **Template** tab. The page contains Header, Body and Footer areas.

Add a header with:

- Title: Equipment order form
- Instruction: Complete the details below to submit your equipment request.

In the Body, add these sections:

| Section | Suggested layout | Data layout |
|---|---|---|
| Requester details | Two columns | Single section |
| Equipment details | One column | Array, if the requester can add multiple items |
| Delivery details | One column | Single section |

For the Requester details section, use the two-column layout to place related information side by side. For Equipment details, use Array only if the user needs to enter more than one equipment item. Enable the expandable option if you want each item to appear in an expandable area.

### 15.3 Add and configure fields

Add fields to the sections using **Add field**.

| Section | Example fields | Suggested input types |
|---|---|---|
| Requester details | Requester name, email address, phone number, department | Single line text, Email, Phone number, Dropdown |
| Equipment details | Equipment name, quantity, item description | Single line text, Number, Multi line text |
| Delivery details | Delivery address, required delivery date | Address, Date |

For each field:

1. Enter a clear Field name.
2. Enter the label that should be displayed to the user.
3. Select the appropriate Input type.
4. Configure any type-specific settings.
5. Enable Mandatory for information that must be provided.
6. Add a tooltip if the user needs additional guidance.
7. Configure visibility or validation rules only when required.
8. Select **Add** to place the field in the section.

### 15.4 Configure a visibility rule and validation

If the form includes an **Equipment required?** field, you can use a visibility rule to show the Equipment details field only when the user selects Yes.

For the Required delivery date field, configure validation so that the user receives a clear message if the date is missing or does not meet the selected date condition.

Test both the visible and hidden outcomes, and test values that should pass and fail validation.

### 15.5 Add a footer and choose a theme

Add a footer with a short instruction, such as:

“Please review your equipment and delivery details before submitting the request.”

Open the Theme tab and choose the primary, secondary and hover colours. Check that the form remains readable.

### 15.6 Preview, save and activate

1. Select **Preview** from the top-right corner.
2. Review the form using the available device layouts.
3. Check the sections, fields, labels, header, footer and theme.
4. Test the visibility and validation rules.
5. Return to the configuration page and make any required corrections.
6. Select **Save** in the bottom-right corner.
7. When the form is ready for use, change its status from Draft to Active.

Remember: a Draft form can be configured. Once its status is Active, the form configuration settings are disabled. Complete the design and testing before activating it.

## 16. Important usage notes

- A Form requires a linked module. A Response page does not use the linked-module field.
- The form type is selected during creation and determines the configuration options available later.
- The field options can vary according to the selected input type.
- Use `object` for one set of section data and `array` for repeatable entries.
- The expandable-section setting applies to Array sections.
- Visibility rules and validation should be tested using Preview.
- Header and footer scripts should be added only when custom behaviour is required.
- Form-level Onload and Onsubmit rules are different from field-level Custom logic.
- Use Cancel to discard recent unsaved changes without navigating away; use Back to navigate away from the configuration page.
- Complete the form design while its status is Draft. Active forms have disabled configuration settings.
- Check link expiry and submission-limit settings before distributing a form link.
- The exact options available can depend on the platform configuration and the permissions assigned to your account.
