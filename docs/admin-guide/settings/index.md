# Settings

System-wide configuration for WitFoo Analytics.

## Access

Open **Settings** (the gear icon in the page header) > **General Settings**. The settings pages are listed down the left side: **System Settings**, **Incident Naming**, **Authentication**, **Notifications**, **Notification Rules**, **Certificates**, **Branding**, **Business Metrics**, **Frameworks**, **AI Setup** and **Onboarding Wizard**.

The API behind these pages needs `settings:read` to read a setting and `settings:manage` to change it. Some pages check more: **AI Setup** needs `ai:manage`, and changing which frameworks are enabled needs `frameworks:write`.

## Settings Pages

### [Business Metrics](business-metrics.md)

Configure financial and operational metrics used by the Reporter module. Saving changes only the figures you send: per-product costs and the language of AI responses are kept.

### [Frameworks](frameworks.md)

Enable compliance frameworks and set the primary framework.

### [Authentication](authentication.md)

Configure LDAP, SAML, and local authentication settings. SAML and LDAP settings are saved only on this page.

### [SAML SSO](authentication.md)

Step-by-step guide for enabling SAML 2.0 SSO with Okta, Azure AD, Google Workspace, and other IdPs.

### [Notifications](notifications.md)

Set up email, Slack, and webhook notification channels.

### [Notification Rules](notifications.md#notification-rules)

Choose which events send a notification, and to which channels. Before 1.2.1 no rule-driven notification was sent; from 1.2.1 enabled rules are evaluated. Review your rules right after upgrading: rules "deleted" before 1.2.1 still exist and, if enabled, can send.

### Incident Naming

Manage the words used to name new incidents.

- From 1.2.1, adding a word no longer overwrites another word, whether after a delete or when two words are added at the same moment. An add that keeps colliding with other adds is refused with a message to try again.
- A list you empty stays empty: it is no longer refilled with the standard words when the incident engine restarts. While either list has no enabled word, new incidents are named "Incident" followed by a short id.
- On upgrade to 1.2.1 the words you hold are kept. A list that is empty at the first 1.2.1 start is filled with the standard words once.

### Branding

Set logos, icons, the theme, the font family and custom CSS for a white-label look.

- From 1.2.1, logos, custom CSS and the font family are validated more strictly. An SVG logo that no longer passes is not shown until it is uploaded again. A saved font family that no longer passes must be corrected before the theme is saved again. Saved custom CSS that no longer passes is not applied, and shows empty on this page.
- **Reset to Defaults** restores the default theme and keeps uploaded logos and icons. Remove each one with its **Remove** button under **Logos & Assets**.
- A logo is shown at most 100 px wide in the header; a wider logo is scaled down and keeps its shape. If your logo looks small, upload a version about three times as wide as it is tall.

### [Certificates](certificates.md)

Manage TLS certificates for HTTPS and internal service communication.

### AI Setup

Configure AI providers, routing, the AI profile and response automation, and MCP. The MCP sections of this page (**MCP Authentication**, **MCP Server Settings** and the relay card) are described in [MCP Configuration](../../ai/mcp/configuration.md).

## How the settings pages behave

- **Read failures are shown.** When a page cannot read its settings, it shows an error, a dash or a notice instead of default values or zeros. **System Settings** and **AI Setup** offer **Retry** and keep **Save** disabled until a retry succeeds. **Business Metrics** shows an error with **Retry**, and no **Save**, until the figures can be read.
- **Confirmation dialogs do not run on Enter.** A dialog with a red confirm button (Delete, Disable, Remove, Reset, Reboot Now and similar) does not submit on Enter, even while **Cancel** has focus. Click the confirm button to run the action.
