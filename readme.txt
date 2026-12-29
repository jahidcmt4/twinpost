=== Twinpost - Duplicate CPT, Posts & Pages with Bulk Duplicate ===
Contributors: jahidcse
Tags: duplicate post, duplicate page, duplicate cpt, bulk duplicate, clone
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Duplicate CPT entries, posts and pages in one click. Bulk duplicate posts with a progress bar, or make several copies at once.

== Description ==

Twinpost lets you duplicate posts, pages and any custom post type (CPT) that has an admin screen. Copy one item with a click, bulk duplicate posts from the list, or make several copies of the same page in one go.

Copies are saved as drafts by default, so nothing goes live until you are ready.

= When Twinpost helps =

* **Reuse a layout.** Duplicate a finished landing page and change only the text.
* **Build many similar pages.** Set the number of copies once instead of clicking Duplicate again and again.
* **Rework a live page.** Edit the draft copy while the original stays online.
* **Duplicate CPT content.** Copy portfolio items, events, team members or any other custom post type with its fields and terms.

= Six ways to duplicate a post or page =

* **One click:** a Duplicate link under each item in the post list.
* **Duplicate with Options:** choose the title, the status and the number of copies, and whether to include custom fields, the featured image and terms.
* **Bulk duplicate:** select items and use Bulk actions. Copies are made in small batches with a progress bar, so large selections do not time out.
* **Block editor:** Duplicate buttons in the post sidebar.
* **Classic editor:** Duplicate links in the Publish box.
* **Toolbar:** a Duplicate link in the admin bar while you view or edit a post.

= What gets copied =

* Title, content, excerpt, parent, menu order, comment and ping status, and password
* Custom fields and post meta, including page templates and page builder data
* Featured image
* Categories, tags and custom taxonomy terms
* The original author and date, if you want them

= Duplicate Elementor pages =

Page builder data is stored in post meta, so Twinpost copies it with the page. Elementor's CSS cache is skipped on purpose, and Elementor creates fresh styles for the copy.

= Settings, all free =

* Choose which post types show the Duplicate actions
* Choose which user roles can duplicate
* Set the default status: draft, pending, private or published
* Add a title prefix and suffix, with a live preview
* Keep the original author and date, or use the current ones
* Stay on the list or open the copy after duplicating
* Exclude any meta key from being copied

= Safe by design =

* Users can only copy items they are allowed to edit.
* Only users who can publish can create published copies.
* Every action uses a nonce and a POST request.
* If a copy fails partway, the incomplete copy is removed.

= For developers =

* `twinpost_post_data` (filter): change the data used to create the copy.
* `twinpost_excluded_meta` (filter): add or remove meta keys that are not copied.
* `twinpost_after_copy` (action): runs after a copy is created, with the new ID, the source post and the options.

== Installation ==

1. Go to Plugins > Add New, search for "Twinpost" and click Install Now. You can also upload the `twinpost` folder to `/wp-content/plugins/`.
2. Activate the plugin.
3. Open Posts or Pages and click Duplicate under any item.
4. Optional: set post types, user roles and copy defaults under Settings > Twinpost.

== Frequently Asked Questions ==

= How do I duplicate a post in WordPress? =

Open the Posts screen, hover over the post and click Duplicate. The copy is saved as a draft by default.

= How do I duplicate a page? =

It works the same way. Open the Pages screen, hover over the page and click Duplicate.

= How do I duplicate a CPT entry? =

Turn on the post type under Settings > Twinpost > Post Types. The Duplicate link then appears in that post type's list. Any custom post type with an admin screen is supported.

= How do I bulk duplicate posts? =

Select the posts in the list, choose the duplicate option under Bulk actions and click Apply. A progress bar shows how far it has got.

= Can I make several copies of one page at once? =

Yes. Use Duplicate with Options and enter the number of copies.

= Are custom fields copied? =

Yes. Custom fields and post meta are copied. You can exclude any meta key in the settings, or leave custom fields out of a single copy with Duplicate with Options.

= Does it work with Elementor and other page builders? =

Yes, for page builders that keep their data in post meta. Elementor creates new styles for the copy.

= Is the copy published right away? =

No. Copies are drafts by default. You can change the default status or choose one for each copy.

= Who can duplicate content? =

Administrators and Editors by default. You can change this under Permissions. Users also need permission to edit the original item and to create items of that type.

= I have unsaved changes in the editor. What gets copied? =

The last saved version. The block editor warns you before it duplicates a post with unsaved changes.

= What happens when I delete the plugin? =

Its settings are removed. The copies you made stay.

== Screenshots ==

1. Settings – choose the post types that can be duplicated.
2. Settings – copy defaults with a live title preview.
3. Duplicate with Options.
4. Bulk duplicate with progress.
5. Duplicate buttons in the block editor sidebar.

== Changelog ==

= 1.0.1 =
* Tested with WordPress 7.2.
* Updated the plugin description and FAQ.

= 1.0.0 =
* Initial release.

== Upgrade Notice ==

= 1.0.0 =
Initial release.
