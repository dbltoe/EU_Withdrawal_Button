# Changelog

## [1.2.2] - 2026-12-20

- Tested on Zen Cart 2.0.2, 2.1.1 and 2.2.3, which are now in the manifest's list of supported versions.
- The manifest now carries the plugin's Plugins Library ID, so Plugin Manager can show when a newer version is available.

Upgrading: put the v1.2.2 folder beside the old one and click **Upgrade** in Admin > Modules > Plugin Manager. Your settings and every withdrawal statement are kept.

## [1.2.1] - 2026-12-15

- **Fixed: the customer's note on their order said "true".** With *Show the Customer a Note on Their Order?* on, the line added to the order's history, which the customer sees on their order page, read "true" instead of "Withdrawal received on" and the date. The setting and the note's wording had the same name, and the setting's value won. The wording is now `EU_WITHDRAWAL_CUSTOMER_NOTE_TEXT`; if you translated the language file, rename that line in your copy.
- Nothing changes in the settings or the database. Notes already written stay as they are.

Upgrading: put the v1.2.1 folder beside the old one and click **Upgrade** in Admin > Modules > Plugin Manager. Your settings and every withdrawal statement are kept.

## [1.2.0] - 2026-12-09

- **New: the button in a place of your own.** Your template can fire `NOTIFY_EU_WITHDRAWAL_BUTTON` with a label to show the button wherever you want it. By default it takes the footer button's place; add `'shown' => false` to keep the footer button as well. See "The button somewhere else" in `docs/CUSTOMIZING.md`.
- **Fixed: valid HTML.** The footer button and the withdrawal page each printed a `style` element inside the page body, which an HTML validator reports as an error. The rules now go in the page's `head`. A template that doesn't fire `NOTIFY_HTML_HEAD_END` gets them where they were.
- **Fixed: the items box on the withdrawal form was centered** on templates that center every text area, such as responsive_classic on Zen Cart 3.0.0. It now lines up with the other fields.
- Nothing changes in the settings or the database.

Upgrading: put the v1.2.0 folder beside the old one and click **Upgrade** in Admin > Modules > Plugin Manager. Your settings and every withdrawal statement are kept.

## [1.1.3] - 2026-12-02

- **readme.html is replaced by README.md.** The ReadMe button in Plugin Manager opens it inside the admin, for superusers only, in its own window (`index.php?cmd=eu_withdrawal_button_readme`); it is no longer a public file under `zc_plugins/`. The same README.md is at the root of the download.
- Nothing changes on the storefront or in the settings.
- The author is listed as myZenCartZone.com (dbltoe).

Upgrading: put the v1.1.3 folder beside the old one and click **Upgrade** in Admin > Modules > Plugin Manager. Your settings and every withdrawal statement are kept.

## [1.1.2] - 2026-10-27

- Plugin Manager only: once the plugin is installed, its panel has a Settings button that opens Configuration > EU Withdrawal Button. It isn't shown before Install or after Uninstall. The installer saves the panel again at Install, Upgrade and Uninstall, because Zen Cart 1.5.8, 2.0 and 2.1 otherwise keep the panel they saw first.
- The buttons are one row: ReadMe | Settings | Forum Thread | GitHub. "Read Me" is now "ReadMe" and "Forum Support Thread" is now "Forum Thread", and the buttons are a little narrower (8px side padding, 4px gaps) so all four fit on one line from a 1366px-wide window up. Nothing changes on the storefront or in the settings.

## [1.1.1] - 2026-10-06

- Documentation only: EU Withdrawal Button Pro is out, so the readme's Pro section and README.md now say what it does and where to get it instead of calling it planned. No code or setting changes.

## [1.1.0] - 2026-10-05

- The order confirmation email carries a "Withdraw From Contract Here" link to the withdrawal page, above the store's disclaimer (through `NOTIFY_ORDER_INVOICE_CONTENT_READY_TO_SEND`, same arguments 1.5.8 to 3.0.0). New setting Withdrawal Link in Order E-Mail?, on by default; under Selected Countries it follows the order's delivery (else billing) country, and an unknown country gets the link.
- Notifiers for add-ons (EU Withdrawal Button Pro) and stores' own observers, listed in `docs/CUSTOMIZING.md`: the page (`FORM_READ`, `SAVED`), each email's compose step, four template points and five on the admin page. With nothing listening the plugin works exactly as 1.0.0 did. An add-on's item lines become part of the statement, so the acknowledgment carries them.
- Preview Email builds both emails through the same method that sends them, so an add-on's additions show in the preview.
- A copy of `tpl_eu_withdrawal_default.php` made before 1.1.0 keeps working but lacks the template notifiers.

## [1.0.0] - 2026-10-05

First release.

- A "Withdraw From Contract Here" button in the footer of every page, with no template edits: inside the footer through `NOTIFY_FOOTER_AFTER_NAVSUPP` (2.1.0+, ZCA Bootstrap 3.8.0), else just before `</body>` through `NOTIFY_FOOTER_END` and moved up under the footer links.
- The withdrawal page (`main_page=eu_withdrawal`): name, order and email, an optional list of items, then a review screen with Confirm Withdrawal. No account needed; a logged-in customer's details and recent orders are filled in. One Page Checkout's guest placeholder is never treated as a customer.
- The acknowledgment of receipt (Article 11a(4)) with the statement and its date and time in the Store Time Zone, and the store's notice, reply-to the customer. Both saved after the statement, so a mail failure loses nothing; a failure is recorded and can be resent.
- Order matching: a customer's own order by number, anyone else's by number and email. Unmatched statements are saved and flagged, never refused.
- The spam trap holds a statement: saved, the store told, but nothing emailed to the address given and nothing written to the order until staff send the acknowledgment.
- A matched order's history note is hidden from the customer; an optional customer-visible line and status change.
- Customers > Withdrawals: list, filters, search, detail, status, staff note, Send Acknowledgment.
- Show Withdrawal Button To: All Visitors, or Selected Countries (EU 27 + IS, LI, NO by default) by the order's country, the customer's default address or a server variable (Cloudflare's by default). Unknown shows the button; the page always answers.
- The two legal labels, verbatim from the directive, for English, Dutch, Finnish, French, German, Italian and Spanish, chosen by language code. Other text falls back to English for a store language with no translation.
- Preview Email definitions for both emails.

[1.2.2]: https://github.com/dbltoe/EU_Withdrawal_Button/releases/tag/v1.2.2
[1.2.1]: https://github.com/dbltoe/EU_Withdrawal_Button/releases/tag/v1.2.1
[1.2.0]: https://github.com/dbltoe/EU_Withdrawal_Button/releases/tag/v1.2.0
[1.1.3]: https://github.com/dbltoe/EU_Withdrawal_Button/releases/tag/v1.1.3
[1.1.2]: https://github.com/dbltoe/EU_Withdrawal_Button/releases/tag/v1.1.2
[1.1.1]: https://github.com/dbltoe/EU_Withdrawal_Button/releases/tag/v1.1.1
[1.1.0]: https://github.com/dbltoe/EU_Withdrawal_Button/releases/tag/v1.1.0
[1.0.0]: https://github.com/dbltoe/EU_Withdrawal_Button/releases/tag/v1.0.0
