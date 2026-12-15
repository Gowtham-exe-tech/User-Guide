# Forms Module User Guide

## 1. Overview

* The Forms module is used to create and configure forms and response
pages in the application. A form contains sections and fields that
collect information from users. A response page is used to display a
page after a form-related action.

* The module provides a form builder where users can add fields, arrange
sections, configure steps, set the form appearance, add custom header
and footer content, and preview the result before using it.

## 2. Purpose

* The purpose of the Forms module is to let users create forms based on
the information they need to collect, without building each form page
separately.

Users can:

-   Create a form and connect it to an application module.
-   Add fields to sections and arrange them on the page.
-   Configure single-column or two-column section layouts.
-   Group fields into single or repeatable data sections.
-   Split a form into multiple steps.
-   Configure field labels, required status, visibility, validation and
    other field settings.
-   Add custom HTML, CSS and JavaScript to the form header and footer.
-   Change the form theme.
-   Configure actions that run when the form loads or is submitted.
-   Preview the form.
-   Share a form using its available link settings.

## 3. Form Types

The module provides two types.

1. **Form**

Form -> Collects information from the user -> Includes the form body, sections, fields, steps, preview and sharing options -> A linked module is required.

2. **Response page**

Response page -> Displays a response page for a form-related flow -> Does not use a linked module -> The body builder and form sharing options are not displayed in the same way as a normal form.

*Note:* The type is selected when the form is created. It determines which
configuration options are available on the configuration page.

## 4. Current Mode of Operation
This section explains the activities available in the Forms module.

### 4.1 Create a form

When creating a form, enter the basic details:

**Name**             ->       Name used to identify the form.

**Type**             ->       Select Form or Response page.

**Linked module**    ->       Select the application module connected to the form. This field is shown for Form type.

**Status**           ->       Select the form status, such as Draft or Active, from the available status options.

**Description**      ->       Enter a short description of the form. The field allows up to 100 characters.

* The selected type controls which fields and builder options are shown
after the form is created.

### 4.2 Configure the form template

The Template tab is used to build the form page. It contains the header
and body areas.

#### Header

The header appears at the top of the selected form step. A user can add
one header for a step and edit or delete the configured header.

The header configuration contains:

**Header name**   -> Name used to identify the header configuration. This field is required.

**Description**   -> Short description of the header.

**Input type**    -> Identifies the content as a Custom element. This is read-only.

**HTML**          -> HTML content displayed in the header.

**CSS**           -> CSS used to style the header content.

**Script**        -> JavaScript used for header behaviour.

#### Body

The body contains sections. Sections are used to group related fields.

A user can:

-   Add a section.
-   Edit or delete a section.
-   Add a new field to a section.
-   Add a placeholder block to a section.
-   Drag fields to change their order.
-   Move sections up, down or between columns where the layout allows
    it.

#### Section configuration

A section has layout and data settings.

**Section label**           -> Configure the label in the tenant's available languages. This is the name shown for the section.

**Column layout**           -> Choose One column or Two columns. This controls how the section is arranged on the page.

**Column labels**           -> Configure one or two labels depending on the selected column layout. These labels are  displayed for the section columns.

**Data layout type**        -> Choose Single section (`object`) or Repeatable section (`array`). This determines whether the section represents one data object or a collection of entries.

**Expandable section**      -> Turn this on or off for an array section. It controls whether the repeatable section uses the expandable presentation.

**Custom logic**            -> Configure custom JavaScript logic for the section.


#### DataLayout Type

**Single section (`object`)**

* Use this when the user enters one set of values for the section. For
example, a section containing one set of contact details.

**Repeatable section (`array`)**

* Use this when the user may need to enter multiple sets of values. For
example, a section containing several address or item entries.

* For an array section, the expandable setting controls how the repeated
entries are presented. Choose the structure based on how the information
should be entered and displayed.

### 4.3 Add and configure fields

* Fields are added inside a section. Select **Add field** and choose **New
field** to open the field configuration panel. Choose **Placeholder**
when a blank layout block is needed instead of an input field.

* The field configuration is stored as part of the form schema and is used
by the form renderer.

* The field settings available in the current implementation include:

**Field name**             -> Identifies the field in the form data.

**Display type**           -> Determines the field control displayed to the user. Select from the options available in the field configuration panel.

**Label**                  -> Text displayed for the field. Labels can be configured for the languages enabled for the tenant.

**Required**               -> Marks the field as mandatory.

**Show**                   -> Controls whether the field is configured to be shown.

**Read-only**              -> Prevents the user from editing the field value.

**Tooltip**                -> Adds help information to the field. Tooltip content can be configured by language.

**Reference settings**     -> Allows a field to use reference-based configuration instead of only manual configuration.

**Lookup settings**        -> Configures lookup behaviour, including the source module or instance, search limits, URL and data remapping options.

**Visibility rule**        -> Configures conditions that determine whether the field should be shown or hidden.

**Validation rule**        -> Enables field validation settings and a validation message.

**User role**              -> Allows field configuration to be associated with selected user roles.

**Label position**         -> Controls the field label position.

*note:* the exact display-type choices depend on the options shown in the field
configuration panel. Select the display type that matches the kind of
information the user must enter.

#### How field settings work together

-   The field name identifies the value in the form data.
-   The display type controls how the field is presented.
-   The label tells the user what information to enter.
-   Required and validation settings control whether the entered value
    is acceptable.
-   Visibility rules control when the field is displayed.
-   Read-only controls whether the user can change the value.
-   Tooltip content provides additional instructions.

A field's settings should match the information being collected. For
example, a mandatory field should have a clear label so the user knows
what must be entered.

### 4.4 Arrange fields

Fields can be moved within their section using the drag handle. The
builder maintains the field order for the selected layout.

A field can also be edited or removed from the section. A placeholder
block can be used when spacing or a blank content area is required.

### 4.5 Configure steps

A form can be divided into multiple steps. Step configuration is opened
using the settings icon beside the step selector.

Users can:

-   Add a step.
-   Change a step name.
-   Reorder steps by dragging them.
-   Delete a step, provided at least one step remains.

The selected step is used to configure that step's header and body
sections. During form use, the user moves through the configured steps.

Each step should contain the sections and fields needed for that part of
the process. Before saving, check that every configured step has a valid
section layout.

### 4.6 Configure the theme

The Theme tab controls the main colours used by the rendered form.

**Primary colour** -> Main colour used by the form controls and primary elements.
**Secondary colour** -> Supporting colour used by the form theme.
**Hover colour** -> Colour used for hover styling.

The selected theme is applied by the form renderer when the form is
loaded.

### 4.7 Configure rules

The Rules tab provides two script areas.

**Onload** -> Runs when the form is initialized or loaded. It executes the configured logic during form loading.
**Onsubmit** -> Runs when the form is submitted after validation passes. It executes the configured logic during submission.

These areas are intended for users who need custom behaviour. Only enter
JavaScript that has been reviewed and tested. Incorrect script can
affect the form's operation.

### 4.8 Configure the footer

The footer appears at the bottom of the selected form step. A user can
add, edit or delete the footer configuration.

The footer uses the same configuration fields as the header:

-   Name
-   Description
-   Input type
-   HTML
-   CSS
-   Script

The configured HTML is rendered in the footer. CSS is applied to style
it, and the script is executed by the renderer.

### 4.9 Preview the form

Select **Preview** to view the form as it will appear to the user.

The preview provides a way to check:

-   Field labels and field order.
-   Section arrangement.
-   Step navigation.
-   Header and footer content.
-   Theme colours.
-   Overall page layout.

The preview can be switched between the available device layouts. Review
the form before saving or sharing it.

### 4.10 Share and configure the form link

The Share option is available for Form type. It opens the form link
window.

The current link configuration includes:

**Link type**           -> Choose Static link or Dynamic link.

**Set expiry**          -> Enables an expiry period for the link.

**Expiration period**   -> Number of days before the link expires.

**Expiry form**         -> Form selected for the expiry flow.

**Set submission limit** -> Enables a daily submission limit.

**Specify limit**        -> Maximum number of submissions allowed per day.

**Submission-limit form** -> Form selected for the submission-limit flow.


* When the link type is Static, the share window displays the link and
provides a Copy action.

* The current share window displays a message that dynamic links are not
available and asks the user to switch to Static to get a link.

* The renderer checks the form status, configured daily submission limit
and link expiry before allowing the form flow to continue. If a check
fails, the configured follow-up form is used when one has been selected.

## 5. Workflow: Creating and Configuring a Form

Follow these steps to create a form.

1.  Open the Forms module.
2.  Select the option to create a new form.
3.  Enter the form name.
4.  Select **Form** as the type.
5.  Select the linked module.
6.  Choose the required status and enter a description.
7.  Create the form and open its configuration page.
8.  Open the **Template** tab.
9.  Configure the header if the form needs one.
10. Add sections to the body.
11. Select the column layout for each section.
12. Choose whether each section is a single section or a repeatable
    section.
13. Add fields to the sections.
14. Configure each field's name, display type, label and other required
    settings.
15. Arrange the fields and sections in the required order.
16. Configure the steps if the form needs more than one page.
17. Open the **Theme** tab and set the form colours.
18. Open the **Rules** tab and add onload or onsubmit logic if required.
19. Configure the footer if the form needs one.
20. Select **Preview** and check the form on the available device
    layouts.
21. Save the configuration.
22. Open **Share** and configure the link settings if the form needs to
    be shared.

## 6. How the Configuration Works Together
The form is built from a set of connected configuration parts.

**Form details**       -> Controls the form name, type, linked module, status and description. These details identify the form and determine which configuration options are available.

**Schema**             -> Controls field definitions and field settings. It stores the fields that can be rendered and the values they collect.

**Layout configuration** -> Controls sections, columns and field placement. It determines where the fields appear on the page.

**Data layout type**    -> Defines an `object` or `array` structure. It determines whether a section holds one set of values or repeated entries.

**Step options**        -> Controls step names and order. It determines how the form is divided into pages.

**Header and footer**   -> Contains HTML, CSS and JavaScript. It adds custom content around the form body for each step.

**Theme**               -> Controls primary, secondary and hover colours. It determines the appearance of the rendered form.

**Rules**               -> Contains onload and onsubmit scripts. It adds custom behaviour at the relevant point in the form flow.

**Link configuration**   -> Controls link type, expiry and submission limit. It determines how a user accesses the form through its link.

* The schema defines the fields. The layout configuration places those fields into sections and columns. Step options determine which page contains each section. The renderer reads these configurations and displays the form. Theme, header, footer and rules are applied as part of the rendering process.

## 7. Using the Form

When a user opens a form:

1.  The form renderer loads the form configuration.
2.  The configured theme is applied.
3.  The form schema is used to prepare the field data.
4.  The first configured step is displayed.
5.  The header, sections, fields and footer for that step are rendered.
6.  The user enters information and moves between steps.
7.  The configured validation is checked when the user moves to the next
    step or submits the form.
8.  After validation passes, the onsubmit rule runs if one is
    configured.
9.  Outside preview mode, the submission flow records a form log.

The form renderer also checks the form status, daily submission limit and link expiry when the form is opened through its normal link.

## 8. Important Notes

-   A Form requires a linked module. A Response page does not use the
    linked-module field.
-   The form type determines which builder and sharing options are
    available.
-   At least one step must remain in the step configuration.
-   Each step should have a valid section layout before the form is
    saved.
-   Field display types and their detailed options are selected from the
    field configuration panel.
-   Active forms are placed in read-only mode in the configuration page
    by the current implementation.
-   Preview is for checking the form layout and behaviour. Form
    submission logging is skipped in preview mode.
-   Dynamic link sharing is shown as unavailable in the current share
    window. Use a Static link when a shareable link is required.
-   Custom JavaScript in field, section, header, footer or form rules
    should be tested before the form is made available to users.
