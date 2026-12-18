# Body Shape Calculator Widget for WordPress

Body shape calculator: enter bust, waist, high hip and hip measurements to find your body type (hourglass, triangle, rectangle and more) and waist-to-hip ratio.

**What you enter:** Bust, Waist, High Hip, Hip.

**What you get:** Body Type, Body Shape, Waist-Hip Ratio.

![Body Shape Calculator Input Form](/assets/images/screenshot-1.png "Body Shape Calculator Input Form")
![Body Shape Calculator Calculation Results](/assets/images/screenshot-2.png "Body Shape Calculator Calculation Results")

## Installation

1. [Download](https://github.com/pub-calculator-io/body-type-calculator/archive/refs/heads/master.zip) the ZIP file of this repository.
2. Upload the /body-type-calculator-master/ folder to the /wp-content/plugins/ directory.
3. Activate the [Body Shape Calculator](https://www.calculator.io/body-type-calculator/ "Body Shape Calculator Homepage") plugin through the "Plugins" menu in WordPress.

## Usage
* Add the shortcode `[ci_body_type_calculator]` to your page, post or sidebar.
* Or add the following code: `<?php echo do_shortcode( '[ci_body_type_calculator]' ); ?>` to your template where you would like the Body Shape Calculator to appear.

### Attributes

All attributes are optional; invalid values are ignored and the default is used.

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `title` | `1` or `0` | `1` | Show or hide the heading with the calculator's icon. |
| `theme` | `light`, `dark`, `auto` | `light` | `auto` follows the visitor's light/dark system setting. |
| `accent` | hex color, e.g. `#2563eb` | calculator.io orange | Accent color of buttons and highlights. |
| `max_width` | number + `px`, `%` or `rem`, e.g. `720px` | none | Maximum width; the calculator is centered when narrower than its column. |

Example: `[ci_body_type_calculator title="0" theme="auto" accent="#2563eb" max_width="720px"]`

## FAQ

**Does it send data anywhere?** No. The calculation runs in the visitor's browser; the plugin makes no external requests, sets no cookies and loads no ads or trackers.

**How do I get a dark calculator?** Use `theme="dark"`, or `theme="auto"` to follow the visitor's system setting.

**How do I hide the heading?** Use `title="0"`.

## Source code and libraries

The plugin's own JavaScript and CSS are shipped unminified and human-readable: `assets/js/*.js` (except `assets/js/lib/`), `assets/css/main.css`, `assets/css/ci-widget.css` and `assets/css/ci-embed.css`. `main.css` is the compiled, unminified stylesheet of calculator.io.

Third-party libraries bundled in `assets/js/lib/` (minified builds have their readable source upstream):

* [math.js](https://github.com/josdejong/mathjs) 3.37.1 - Apache-2.0 - `assets/js/lib/math.min.js`, minified build
* [marked](https://github.com/markedjs/marked) 15.0.12 - MIT - `assets/js/lib/marked.min.js`, minified build
* [Inputmask](https://github.com/RobinHerbots/Inputmask) 5.0.9-beta.70 - MIT - `assets/js/lib/input-mask.min.js`, minified build
* [lazysizes](https://github.com/aFarkas/lazysizes) 5.3.2 - MIT - `assets/js/lib/lazysizes.js`
* [Air Datepicker](https://github.com/t1m0n/air-datepicker) 3.3.0 - MIT - `assets/js/lib/air-datepicker.js`
* [Inter font](https://github.com/rsms/inter) - SIL Open Font License 1.1 - `assets/fonts/inter-v20-latin.woff2`
