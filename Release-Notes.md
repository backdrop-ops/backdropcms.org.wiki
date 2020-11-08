Maintenance release for Backdrop CMS. This update contains bug fixes and usability improvements only.

## Notes for updating:
It will be necessary to run the update script (located at /update.php) for this release.
No changes have been made to the .htaccess, robots.txt or default settings.php files in this release. Updating custom versions of those files is not necessary.
## Changes since 1.16.2:
* [#4732](/backdrop/backdrop-issues/issues/4732): Errors when adding a Number (integer) field to a Layout
* [#4727](/backdrop/backdrop-issues/issues/4727): Problems with hidden_path views support (views_handler_filter_node_hidden_path)
* [#4719](/backdrop/backdrop-issues/issues/4719): Trying to sort the content overview via table header ticks (and filters by) new/updated content

* [#4698](/backdrop/backdrop-issues/issues/4698): Fix references to node language fields in Views when updating from Drupal 7
* [#4695](/backdrop/backdrop-issues/issues/4695): Basis pager ellipsis colour
* [#4694](/backdrop/backdrop-issues/issues/4694): Views UI: "Save & exit" button accidentally made primary instead of the "Continue & configure" button
* [#4686](/backdrop/backdrop-issues/issues/4686): Dashboard test looks for hardcoded relative paths so fails in subdirectories
* [#4685](/backdrop/backdrop-issues/issues/4685): Simpletest: Exceptions with htaccess files when tests run with profile caching
* [#4678](/backdrop/backdrop-issues/issues/4678): Layouts: the 'View page' link on the Manage Blocks page should just be the path from the layout
* [#4632](/backdrop/backdrop-issues/issues/4632): Date fields never show in localized display formats, always in default formats
* [#4626](/backdrop/backdrop-issues/issues/4626): Error: Call to a member function init() on null in view->init_localization() on updating core (latest release)
* [#4613](/backdrop/backdrop-issues/issues/4613): Clean up layout.context.admin
* [#4559](/backdrop/backdrop-issues/issues/4559): SQL error when uninstalling Locale module, if a language other than English has been set as the default
* [#4548](/backdrop/backdrop-issues/issues/4548): Remove check for 'php_code' filter
* [#4547](/backdrop/backdrop-issues/issues/4547): Better alignment of 'Add new field' row on 'Manage fields' page
* [#4513](/backdrop/backdrop-issues/issues/4513): Broken views_handler_relationship_translation.inc because of table column name
* [#4383](/backdrop/backdrop-issues/issues/4383): Why do the Default and Admin Default layouts have different paths?
* [#4351](/backdrop/backdrop-issues/issues/4351): Use Tugboat.qa for PR sandboxes
* [#4286](/backdrop/backdrop-issues/issues/4286): Remove 'Spock' from Backdrop.
* [#4238](/backdrop/backdrop-issues/issues/4238): MySQL 8 support
* [#4149](/backdrop/backdrop-issues/issues/4149): Remove duplication in `install.sh
* [#4111](/backdrop/backdrop-issues/issues/4111): PHP warning: Headers already sent on PHP 7.2.+
* [#3930](/backdrop/backdrop-issues/issues/3930): Seven: Fieldset labels overflow container when collapsed
* [#3806](/backdrop/backdrop-issues/issues/3806): Fix inline docs in `user_cancel_user_action()
* [#3484](/backdrop/backdrop-issues/issues/3484): Recoverable fatal error: Argument 1 passed to file_usage_add() must be an instance of File, boolean given
* [#3314](/backdrop/backdrop-issues/issues/3314): [SEO] Bulgarian Transliteration Improvement - bg.php
* [#2637](/backdrop/backdrop-issues/issues/2637): Transliteration doesn't respect site default language
* [#1849](/backdrop/backdrop-issues/issues/1849): [UX] Admin bar: empty `class=""` attribute left behind when the `active-search-item` class is removed.
* [#1695](/backdrop/backdrop-issues/issues/1695): [UX] Reorder the filter widgets of the manage content view to be consistent with the columns.
* [#1604](/backdrop/backdrop-issues/issues/1604): Update core/includes/transliteration/bg.php to follow the up-to-date transliteration standards for Bulgarian
