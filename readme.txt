=== CI Body Shape Calculator ===
Contributors: calculatorio
Tags: body type calculator, body shape calculator, what is my body shape, find my body type, body type calculator female
Requires at least: 5.0
Requires PHP: 7.4
Tested up to: 7.2
Stable tag: 1.1.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Body shape calculator: enter bust, waist, high hip and hip measurements to find your body type (hourglass, triangle, rectangle and more) and...

== Description ==

Body shape calculator: enter bust, waist, high hip and hip measurements to find your body type (hourglass, triangle, rectangle and more) and waist-to-hip ratio.

Add the calculator to any page, post or widget area with the shortcode `[ci_body_type_calculator]`.

**What you enter:** Bust, Waist, High Hip, Hip.

**What you get:** Body Type, Body Shape, Waist-Hip Ratio.

Features:

* Works as soon as it is activated: no account, no API key and no settings page.
* Calculates in your visitor's browser. Nothing they type is sent to calculator.io or anywhere else, and the plugin loads no ads, trackers or external scripts.
* Responsive: the form and the results sit side by side on wide pages and stack on narrow ones. The frame resizes itself to fit the calculator.
* Optional light, dark or automatic (follows the visitor's system setting) theme, a custom accent color and a maximum width, all set in the shortcode.
* The calculator runs in an iframe, so your theme's styles cannot break it and it cannot break your theme.

More about this calculator: [https://www.calculator.io/body-type-calculator/](https://www.calculator.io/body-type-calculator/)

== Usage ==

Add the Body Shape Calculator shortcode to your page, post or sidebar:

`[ci_body_type_calculator]`

Or add the following code to your template where you would like the Body Shape Calculator to appear:

`<?php echo do_shortcode( '[ci_body_type_calculator]' ); ?>`

All attributes are optional:

* `title` - `1` (default) shows the calculator heading with its icon, `0` hides it. Example: `[ci_body_type_calculator title="0"]`
* `theme` - `light` (default), `dark`, or `auto` to follow the visitor's light/dark system setting. Example: `[ci_body_type_calculator theme="auto"]`
* `accent` - an accent color for buttons and highlights, as a hex value. Example: `[ci_body_type_calculator accent="#2563eb"]`
* `max_width` - the widest the calculator may be: a number followed by `px`, `%` or `rem`. The calculator is centered when it is narrower than its column. Example: `[ci_body_type_calculator max_width="720px"]`

Attributes can be combined: `[ci_body_type_calculator title="0" theme="auto" accent="#2563eb" max_width="720px"]`

== Frequently Asked Questions ==

= How do I add the calculator to a page? =

Add the shortcode `[ci_body_type_calculator]` to a page or post. In the block editor use a Shortcode block. In a theme template use `<?php echo do_shortcode( '[ci_body_type_calculator]' ); ?>`.

= Which shortcode attributes are available? =

`title` (1 or 0), `theme` (light, dark or auto), `accent` (a hex color such as #2563eb) and `max_width` (for example 720px, 80% or 40rem). See the Usage section for examples. Invalid values are ignored and the default is used instead.

= How do I get a dark calculator? =

Use `theme="dark"` for always dark, or `theme="auto"` to follow the visitor's light/dark system setting. The default, `theme="light"`, keeps the calculator light on any background.

= Can I hide the heading? =

Yes. Use `title="0"` and the heading with the calculator's icon is not printed, so you can write your own.

= Does the plugin send data anywhere? =

No. The calculation happens in the visitor's browser, nothing they enter leaves the page, and the plugin makes no requests to calculator.io or any other external service. It sets no cookies and loads no ads or trackers.

= The calculator is the wrong height or has a scrollbar. =

The frame adjusts its height automatically while the page is open. If your theme or a caching or optimization plugin removes scripts from the page, the frame keeps a default height; exclude the plugin's `ci-embed.js` file from script optimization.

== Screenshots ==

1. The Body Shape Calculator input form: Bust, Waist, High Hip, Hip.
2. The Body Shape Calculator results: Body Type, Body Shape, Waist-Hip Ratio.

== Installation ==

1. Upload the /ci-body-type-calculator/ folder to the /wp-content/plugins/ directory, or install the plugin from the Plugins screen.
2. Activate the Body Shape Calculator plugin through the "Plugins" menu in WordPress.
3. Add the `[ci_body_type_calculator]` shortcode to a page or post.

== Source code and libraries ==

The plugin's own JavaScript and CSS are shipped unminified and human-readable: `assets/js/*.js` (except `assets/js/lib/`), `assets/css/main.css`, `assets/css/ci-widget.css`, `assets/css/ci-embed.css` and the PHP file. `main.css` is the compiled, unminified stylesheet of calculator.io. The calculator is also published on the calculator.io website: https://www.calculator.io/body-type-calculator/

Third-party libraries bundled in `assets/js/lib/`. Where a file is minified, the readable source is available at the upstream address:

* math.js 3.37.1 (Apache-2.0) - `assets/js/lib/math.min.js`, minified build. Source: https://github.com/josdejong/mathjs
* marked 15.0.12 (MIT) - `assets/js/lib/marked.min.js`, minified build. Source: https://github.com/markedjs/marked
* Inputmask 5.0.9-beta.70 (MIT) - `assets/js/lib/input-mask.min.js`, minified build. Source: https://github.com/RobinHerbots/Inputmask
* lazysizes 5.3.2 (MIT) - `assets/js/lib/lazysizes.js`. Source: https://github.com/aFarkas/lazysizes
* Air Datepicker 3.3.0 (MIT) - `assets/js/lib/air-datepicker.js`. Source: https://github.com/t1m0n/air-datepicker
* Inter font (SIL Open Font License 1.1) - `assets/fonts/inter-v20-latin.woff2`. Source: https://github.com/rsms/inter

== Changelog ==

= 1.1.1 =
* Tested up to WordPress 7.2
* Faster result updates and a more responsive on-screen number pad on phones
* Calculation and wording fixes carried over from calculator.io

= 1.1.0 =
* New shortcode attributes: `title`, `theme` (light, dark, auto), `accent` and `max_width`
* Responsive layout: form and results wrap into one column on narrow pages, wide tables scroll inside their own box
* The frame now follows the calculator's height when it changes or the window is resized
* Fixed the missing heading icon
* The plugin's JavaScript and CSS are now shipped unminified
* The WordPress-side script and styles load only on pages that use the shortcode

= 1.0.1 =
* Removed leftover files of earlier plugin versions
* Tested up to WordPress 7.1

= 1.0.0 =
* Initial release of Body Shape Calculator
