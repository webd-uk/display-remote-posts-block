=== Display Remote Posts Block ===
Contributors: domainsupport
Donate link: https://webd.uk/product/support-us/
Tags: blogger, blog, jetpack, rss, block
Requires at least: 5.0
Tested up to: 7.2
Requires PHP: 5.6.3
Stable tag: 1.1.5
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Block to display recent posts from a WordPress or Blogger blog.

== Description ==
= Display Remote Posts Block =

This plugin adds a block in the Gutenberg editor to allow you to display posts from a third party blog.

Currently this plugin supports the following blog types ...

* WordPress.org
* WordPress (self hosted with Jetpack installed)
* WordPress (self hosted)
* Blogger - An issue with feeds.feedburner.com is currently breaking Blogger compatibility

Contact us in the [Support Forum](https://wordpress.org/support/plugin/display-remote-posts-block/ "Support Forum") if you'd like us to add support for another type of blog.

== Installation ==

Easily use this plugin to add posts from another blog to your website ...

1) Install "Display Remote Posts Block" automatically or by uploading the ZIP file.
2) Activate the plugin through the "Plugins" menu in WordPress.
3) Find the block in the Gutenberg editor when editing a page or post.

== Changelog ==

= 1.1.5 =
* Fetch up to 39 posts from WordPress.com so the block can show 30 posts after skipping up to 9.
* Preserve WordPress.com excerpts without an ellipsis marker and fix error reporting when site details cannot be retrieved.

= 1.1.4 =
* Fixed minor bug when retrieving remote content

= 1.1.3 =
* Fixed a bug with CSS output

= 1.1.2 =
* Fixed a bug with retreiving Blogger blog XML

= 1.1.1 =
* Tightened which URLs are allowed to be processed; thanks to theviper17 for the notification

= 1.1.0 =
* Added "Offset" block setting and tested with WordPress v6.7

= 1.0.9 =
* Wrapped images in wp-block-image figure element

= 1.0.8 =
* Added option to show post dates

= 1.0.7 =
* Added option to open links in a new tab

= 1.0.6 =
* Added support for Block API version 3

= 1.0.5 =
* Added options to open links in a new tab and to set a max width for images (if available)

= 1.0.4 =
* Fixed an issue with translation strings in the block settings

= 1.0.3 =
* Added example attributes to show block preview
* Added translation strings
* Blank blog URL shows posts from the local blog

= 1.0.2 =
* Changed block classes

= 1.0.1 =
* Bug fixes for PHP backwards compatibility and to supress SimpleXML warnings

= 1.0.0 =
* First version of the plugin

== Upgrade Notice ==

= 1.1.5 =
* Fixes WordPress.com post counts, excerpts, and error reporting, and updates admin notices.
