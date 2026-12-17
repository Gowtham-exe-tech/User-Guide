# Base-tenant
 
# Forms user guide
 
**Application:** Base-tenant
 
**Module:** Form
 
**Last Updated:** 14.12.2026
 
**Document version:** 1.0
 
---
# Forms module user guide

## 1. Introduction

The Forms module allows users to create forms and response pages inside the application. A form is made up of sections and fields that collect information from a person who opens it. Instead of creating a separate form page for every business process, users can configure the form they need by choosing its fields, arranging its sections and deciding how the form should look and behave.

The module provides a visual form builder. Users can create a form, connect it to an application module, add and configure fields, arrange the form layout, customize the header and footer, select a theme, define rules, preview the result and share the form through the available link settings.

The Forms module supports two form types:

- **Form** – used to collect information from a user. A Form is connected to an application module.
- **Response page** – used to display a response page as part of a form-related process. A linked module is not required for this type.

The options displayed on the configuration page depend on the type selected during form creation.

## 2. Purpose of the Forms module

The purpose of the Forms module is to give application users a way to create and maintain forms that match their information-collection requirements.

For example, an organization may need to collect equipment requests, customer details, order information or other business data. The user can create a form for that purpose, add the information fields, group related fields into sections and connect the form to the relevant application module.

The module helps users to:

- Create forms for different business processes.
- Connect a form to the application module that it belongs to.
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
- Share a form using the link options available in the application.

The Forms module is intended to make form creation configurable through the application interface. Users should still make sure that the fields, rules and custom scripts they configure match the business process and have been tested before the form is used.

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

1. Open the application login page.
2. Enter your work email address.
3. Enter your password.
4. Select **Login** to access the application.
5. After the application opens, look at the navigation bar on the left side.
6. Go to the **Settings** icon at the bottom of the left navigation bar.
7. Select **Forms** from the settings options.
8. The Forms landing page opens.

> **Note:** Use your organization-provided work email address and password. If you cannot log in, contact your application administrator or follow your organization's account-access process.

## 5. Understanding the Forms landing page

The Forms landing page displays the forms available to you in a table. It is the starting point for creating a form or opening an existing one.

![Forms landing page](images/forms-landing-page.webp)

### 5.1 Landing page controls

- **Search** – enter a search term to find a form in the listing.
- **Filter** – open the filter panel and narrow the listing using the available filter fields.
- **Add Form** – open the form creation window.
- **Table columns** – display information such as serial number, form ID, name, status and description. The available columns can depend on the table configuration.
- **Column sorting** – use the sorting controls in a column heading to change the order of the records.
- **Row actions** – use the action menu at the end of a row to access the available actions, such as editing or deleting a form.
- **Form ID** – select a form ID to open that form's configuration page.
- **Pagination** – move between result pages and change the number of rows displayed per page.

The landing page in the screenshot shows the form ID, name, status and description. Your table may show additional columns depending on its configuration.

## 6. Creating a form

### 6.1 Open the Add Form window

1. On the Forms landing page, select **Add Form**.
2. The Add Form modal window appears.
3. Enter the required details.

![Add Form modal](images/add-form-modal.webp)

### 6.2 Complete the form details

The Add Form window contains the following fields:

| Field | Description | Required |
|---|---|---|
| Name | Enter a meaningful name to identify the form. | Yes |
| Type | Select **Form** or **Response page**. | Yes |
| Linked module | Select the application module associated with the form. This field is displayed for a Form. | Yes for Form |
| Status | Select the available status. The initial value shown in the creation window is Draft. | Yes |
| Description | Enter a short description explaining the purpose of the form. The field allows up to 100 characters. | No |

### 6.3 Understand the form type

**Form**

Choose **Form** when you need to collect information from users. Select the relevant linked module, such as the module associated with the business process. The linked module is required for this type.

**Response page**

Choose **Response page** when you need a page to display as a response in a form-related process. The Linked module field is not required for this type. The configuration options shown after creation differ from those of a regular Form.

Choose the type carefully. It determines which configuration options are available later.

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

![Form configuration page](images/form-configuration-page.webp)

The page is organized into the following areas.

### 7.1 Form details panel

The left panel contains the basic form details:

- **Name** – identifies the form.
- **Type** – shows whether the item is a Form or Response page.
- **Linked module** – identifies the application module connected to the Form.
- **Status** – controls the form status using the available status options.
- **Description** – provides a short description of the form.

Some form details may be read-only depending on the form's state or the current configuration.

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

The Rules tab provides form-level script areas:

- **Onload** – runs when the form is initialized or loaded.
- **Onsubmit** – runs during the submission flow after validation passes.

These are form-level rules. They are different from the Custom logic tab available while configuring an individual field.

Only users who understand the required JavaScript behaviour should add scripts. Incorrect scripts may affect form loading or submission. Test the form in Preview before using it.

### 7.5 Step selector and step settings

The step selector allows you to choose which form step you are configuring. The settings icon beside the selector opens step configuration.

You can:

- Add a step.
- Change a step name.
- Reorder steps.
- Delete a step, provided at least one step remains.

The header, body sections and footer are configured for the selected step. Select the correct step before making changes.

### 7.6 Preview, Share, Cancel and Save

- **Preview** – opens a preview of the configured form. The preview includes a device-layout selector so you can inspect the form using the available display sizes. Preview is useful for checking field placement, labels, spacing, header, footer and theme before saving or sharing.
- **Share** – opens the sharing options for a Form. Use the available settings to configure the link. The options shown may include Static or Dynamic link type, link expiry and submission limits. Dynamic-link availability may depend on the current configuration; the interface may instruct you to switch to Static when a dynamic link is unavailable.
- **Cancel** – leaves the configuration page without saving the current changes. If there are unsaved changes, the application may ask you to confirm whether to discard them.
- **Save** – saves the form configuration. Save your changes after completing the required configuration.

The Share option is not displayed in the same way for a Response page. The normal form-sharing workflow described here applies to a Form.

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

### 8.5 Header script

The Script field is for JavaScript behaviour that is required by the custom header. A static title and description do not need JavaScript, so leave the Script field empty when no interactive behaviour is required.

If a script is necessary, make sure it is compatible with the form environment and test it in Preview. Do not add code that depends on undocumented global variables or application internals.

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

The section configuration includes layout and data settings.

| Setting | Description |
|---|---|
| Section label | Name displayed for the section. Labels can be configured for the languages enabled for the tenant. |
| Column layout | Select One column or Two columns to control how fields are arranged. |
| Column labels | Configure the label for each column. The available labels depend on the selected column layout. |
| Data layout type | Select `object` for one set of values or `array` for repeatable entries. |
| Expandable section | For an array section, choose whether repeated entries use an expandable presentation. |
| Custom logic | Configure custom JavaScript logic for the section, if required. |

### 9.3 Choose a one-column or two-column layout

**One column**

Choose One column when fields should be displayed vertically in a single column. This is useful for forms with longer fields or when a simple top-to-bottom layout is preferred.

**Two columns**

Choose Two columns when related fields can be displayed side by side. Configure the column labels as required. The section configuration also provides an option to use a single header for both columns.

Check the layout in Preview, especially when the form will be used on smaller screens.

### 9.4 Choose the data layout type

**Object**

Choose `object` when the section contains one set of information.

Example: A requester details section containing one name, one email address and one phone number.

**Array**

Choose `array` when the user may need to enter more than one set of information.

Example: An order items section where the user may add multiple items.

For an array section, configure whether the repeated entries should be expandable.

- **Array with expandable enabled** – each repeated entry is displayed in an expandable section.
- **Array with expandable disabled** – repeated entries are displayed without the expandable section presentation.

Do not select an array only for visual reasons. Use it when the data represents a list of repeated records.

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

![Add field configuration panel](images/add-field-configuration.webp)

The available settings can vary according to the selected input type. Configure the field name and input type first, then complete the settings relevant to that field.

### 10.1 Configuration tab

The Configuration tab contains the basic details and presentation settings for a field.

| Setting | Description |
|---|---|
| Field name | Required identifier for the field. It is used to identify the field in the form data. Use a clear, unique name. |
| Source | Identifies the source associated with the field when a source is applicable. |
| Label name | Text displayed to the user. The panel can provide separate labels for the languages enabled for the tenant. |
| Description | Additional information describing the field. |
| Input type | Required selection that determines the type of control displayed to the user. |
| Hide field | Controls whether the field is hidden from the form display. |
| Show placeholder as label | Uses the placeholder as the field's label presentation. |
| Read only | Displays the field without allowing the user to edit its value. |
| Tooltip description | Adds help information that the user can view for the field. |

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

Select the input type that matches the information the user needs to provide. The available choices depend on the field configuration options.

Examples of common field purposes include:

- Text input for short text.
- Text area for longer text.
- Number input for numeric values.
- Date input for dates.
- Dropdown or radio options when the user must choose from a list.
- Checkbox when the user must select an option.
- Lookup when the value must be selected from available application data.

The exact options shown in the application should be used as the source of truth. Some input types provide additional settings after they are selected.

#### Hide field

Enable this when the field should not be displayed in the form. Do not use this as a replacement for a visibility rule when the field must appear only under certain conditions.

#### Show placeholder as label

Enable this when the placeholder should also be used as the label presentation. Make sure the field remains understandable and accessible to the person completing the form.

#### Read only

Enable Read only when the user should be able to see the field value but should not change it.

For example, a value populated by the application may need to be displayed without allowing manual changes.

#### Tooltip description

Enable the tooltip option when users need extra guidance. Provide a short explanation that helps them understand what to enter.

### 10.2 Input-type-specific settings

After selecting an input type, additional configuration options may be displayed. These options depend on the selected type.

For example, a selection field may require its available options to be configured, while a lookup field may require source or lookup settings. A field that supports reference configuration may expose reference-related options.

Review all options that appear after selecting the input type. Do not assume that every input type has the same settings.

### 10.3 Visibility rule tab

The Visibility rule tab is used to control when a field should be displayed or hidden based on conditions.

A visibility rule is useful when a field is relevant only after a user makes a particular selection.

**Example**

Imagine a form that asks:

- Is equipment required? – Yes or No.
- Equipment details – additional information about the required equipment.

The Equipment details field is relevant only when the user selects Yes. A visibility rule can be configured so that the field is shown when the condition is satisfied.

When configuring a visibility rule:

1. Open the field configuration panel.
2. Select **Visibility rule**.
3. Configure the condition using the controls available in the panel.
4. Select the field or value that the condition depends on, where the panel provides that option.
5. Configure the required comparison or condition.
6. Save the field configuration.
7. Test both outcomes in Preview.

Check the behaviour when the condition is true and when it is false. A field should not remain visible when the condition says it should be hidden.

The exact condition operators and controls depend on the options provided by the application. Configure only the options displayed in the panel.

### 10.4 Field validation tab

The Field validation tab is used to define validation behaviour for an individual field. Validation helps ensure that the information entered by the user meets the form's requirements.

For example, a field may need to meet a particular condition before the user can continue or submit the form.

A field can have validation enabled and a validation message that explains the problem to the user. The validation rule is evaluated as part of the form's validation flow.

When configuring field validation:

1. Open the field configuration panel.
2. Select **Field validation**.
3. Configure the validation using the options available in the panel.
4. Enable the validation rule when the field requires it.
5. Provide a clear validation message if the panel asks for one.
6. Save the field configuration.
7. Open Preview and test valid and invalid values.

**Good validation messages** explain what the user should correct.

For example:

- Enter a valid quantity.
- Select a delivery date.
- Provide a valid email address.

Avoid messages such as “Invalid input” when a more useful explanation can be provided.

Do not assume that every input type supports the same validation options. The available validation controls depend on the selected field type and the current panel configuration.

### 10.5 Custom logic tab

The Custom logic tab is intended for field-specific behaviour that cannot be handled using the standard field configuration alone.

Use it only when the required behaviour needs custom logic. Standard settings such as labels, required status, visibility and read-only should be configured through their respective controls whenever possible.

When using Custom logic:

1. Open the field configuration panel.
2. Select **Custom logic**.
3. Review the available controls or editor.
4. Add the required logic using the expected format.
5. Save the field configuration.
6. Test the field in Preview, including the conditions under which the logic should run.

Custom logic can affect how a field behaves. Incorrect code may cause unexpected behaviour or errors. Use scripts that have been reviewed and tested, and do not assume undocumented variables or application functions are available.

The exact editor fields and execution options should be followed as displayed in the application.

### 10.6 How the four field tabs work together

The four tabs have different responsibilities:

| Tab | Main responsibility |
|---|---|
| Configuration | Defines the field identity, label, input type and basic behaviour. |
| Visibility rule | Defines when the field should appear or be hidden. |
| Field validation | Defines checks that determine whether the entered value is acceptable. |
| Custom logic | Adds field-specific behaviour when standard settings are not sufficient. |

For example, an Equipment details field may be configured as follows:

- Configuration – field name `equipmentDetails`, label “Equipment details”, and a suitable input type.
- Visibility rule – show the field only when “Equipment required?” is Yes.
- Field validation – require the user to provide the necessary details when the field is visible.
- Custom logic – use only if an additional field-specific behaviour is required.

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
  <p>For assistance, contact your application administrator.</p>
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

The Share option is available for a regular Form.

1. Open the form configuration page.
2. Select **Share**.
3. Review the sharing options.
4. Select the link type available for your use case.
5. Configure expiry or submission-limit settings if required and available.
6. Save or apply the link settings using the controls shown in the application.
7. Use the generated link as permitted by your organization's process.

### 13.1 Link types

The sharing interface provides Static and Dynamic link options.

- **Static link** – the interface can display a link that can be copied and shared.
- **Dynamic link** – availability depends on the current configuration. If it is unavailable, the interface may display a message asking you to switch to Static to obtain a link.

Follow the message shown in the sharing window rather than assuming that both link types are available for every form.

### 13.2 Link expiry

When link expiry is enabled, the form link is accepted only within the configured expiry period. After the expiry period has passed, the normal form link may no longer open the original form.

### 13.3 Submission limit

When a submission limit is enabled, the form checks the number of submissions against the configured limit. If the limit has been reached, the configured submission-limit response behaviour may be used.

Make sure that the expiry and submission-limit settings match the business requirement before sharing the link.

## 14. Saving and maintaining a form

Save the form after completing or updating its configuration.

Before leaving the configuration page:

1. Check the form details.
2. Review the Template, Theme and Rules tabs.
3. Check each step.
4. Preview the form.
5. Correct any missing or incorrect configuration.
6. Select **Save**.
7. If you choose to leave without saving, read the discard confirmation carefully before confirming.

Use the Forms landing page to return to the form later. Select its Form ID to open the configuration page again.

## 15. Practical example: equipment order form

The following example shows how the Forms module can be used to create a simple equipment order form.

### 15.1 Create the form

- Name: Equipment order form
- Type: Form
- Linked module: Select the relevant order-related module available in your application.
- Status: Draft
- Description: Collect equipment order details.

### 15.2 Configure the header

Add a header with the title “Equipment order form” and a short instruction explaining that the user should provide the required order details.

### 15.3 Add body sections

Create sections such as:

- Requester details
- Equipment details
- Delivery details

Choose a one-column or two-column layout based on the information in each section.

### 15.4 Add fields

Example fields may include:

| Section | Example fields |
|---|---|
| Requester details | Requester name, email address, department |
| Equipment details | Equipment name, quantity, item description |
| Delivery details | Delivery address, required delivery date |

Select an appropriate input type for each field and configure its label and other required settings.

### 15.5 Configure conditional behaviour

If additional equipment details are required only when a user selects a particular option, configure a visibility rule for the dependent field. Add validation where the user must provide the required information.

### 15.6 Configure the footer and theme

Add a footer with any supporting instructions. Select the theme colours that match the intended form appearance.

### 15.7 Preview and save

Preview the form using the available device layouts. Check the fields, layout, visibility and validation. Save the form after confirming that it behaves as expected.

## 16. Important usage notes

- A Form requires a linked module. A Response page does not use the linked-module field.
- The form type is selected during creation and determines the configuration options available later.
- The field options can vary according to the selected input type.
- Use `object` for one set of section data and `array` for repeatable entries.
- The expandable-section setting applies to array sections.
- Visibility rules and validation should be tested using Preview.
- Header and footer scripts should be added only when custom behaviour is required.
- Form-level Onload and Onsubmit rules are different from field-level Custom logic.
- Save changes before leaving the configuration page.
- Check link expiry and submission-limit settings before distributing a form link.
- The exact options available can depend on the application configuration and the permissions assigned to your account.
