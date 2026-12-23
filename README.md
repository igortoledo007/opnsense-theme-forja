# OPNsense theme: Forja

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=igortoledo007_opnsense-theme-forja&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=igortoledo007_opnsense-theme-forja) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/igortoledo007/opnsense-theme-forja/badge)](https://scorecard.dev/viewer/?uri=github.com/igortoledo007/opnsense-theme-forja)

A theme family for the OPNsense web GUI: brushed steel plates, rivets and orange accents, for desktop and mobile, in
three variants: **forja** (light), **forja-dark** and **forja-auto** (follows the light/dark setting of the system).

It changes how the GUI looks and behaves visually, nothing else: no PHP, no configuration changes, no network access.
Besides the stylesheets, a small `theme.js` adds the visual extras listed below.

Made to celebrate 10 years of OPNsense, as a thank-you to the project and its community. Proposed upstream in
[opnsense/plugins#5921](https://github.com/opnsense/plugins/issues/5921).

> Independent project, not affiliated with or supported by the OPNsense project or Deciso B.V.

## Screenshots

| | |
|---|---|
| ![Login](screenshots/01-login.jpg) | ![Dashboard](screenshots/02-dashboard.jpg) |
| ![Firewall rules](screenshots/03-rules.jpg) | ![License page](screenshots/04-license.jpg) |
| ![Saving a form](screenshots/05-form-save.jpg) | ![Reboot](screenshots/06-reboot.jpg) |
| ![3D memory and disk gauges, rule and interface charts](screenshots/07-dashboard-3d-gauges.jpg) | ![Tree navigation down to the third menu level](screenshots/08-menu-tree.jpg) |
| ![Reporting › Traffic with the modern line charts](screenshots/09-traffic.jpg) | ![Plugin filter in System › Firmware › Plugins](screenshots/10-plugins-filter.jpg) |

The radar/map on the dashboard is the separate [Sonar widget](https://github.com/igortoledo007/opnsense-widget-sonar);
the theme works without it. Addresses, host names and rule names in the screenshots are blurred.

## Visual extras (theme.js)

- **3D relief on the dashboard charts**: the pie/doughnut charts (firewall rules, interface statistics) and the
  memory and disk gauges get depth, light and shadow, and the empty part of gauges and bars follows the theme instead
  of a fixed light grey.
- **Tree navigation**: the left menu shows the menu levels as a tree.
- **Modern line charts** in Reporting › Traffic and Reporting › Unbound DNS: smooth thin lines with a gradient area.
- **Readable statistics**: Unbound DNS numbers in scientific notation, times as dates and durations.
- **Grids**: network data in monospace, touch-sized command buttons on mobile, and a filter (all / installed / not
  installed) in System › Firmware › Plugins.

Everything is client side and only touches the page appearance; removing the theme removes all of it.

## Requirements

- OPNsense 26.7 or later (tested on 26.7.9, amd64).

## Installation

**Pre-built package**, on the firewall as root (OPNsense 26.7, amd64), one line:

```sh
fetch -o - https://raw.githubusercontent.com/igortoledo007/opnsense-theme-forja/main/install.sh | sh
```

[install.sh](install.sh) downloads the package from the releases page, checks it against the checksum written in the
script and installs it. The same line ending in `| sh -s -- --remove` removes it. Removal refuses while the theme is selected. The package is not signed and
is not an official OPNsense package.

**Building the package yourself**, on a FreeBSD/OPNsense build host with the official plugins tree:

```sh
git clone https://github.com/opnsense/plugins.git
git clone https://github.com/igortoledo007/opnsense-theme-forja.git
cp -R opnsense-theme-forja/theme-forja plugins/misc/theme-forja
cd plugins/misc/theme-forja
make package        # -> work/pkg/os-theme-forja-<version>.pkg
```

Copy the package to the firewall and install it with `pkg add ./os-theme-forja-<version>.pkg`.

**Manual copy (test boxes):**

```sh
scp -r theme-forja/src/opnsense/www/themes/forja* root@<firewall>:/usr/local/opnsense/www/themes/
```

Then select **forja**, **forja-dark** or **forja-auto** in **System › Settings › General › Theme** and reload the page
(Ctrl+Shift+R).

## Removal

Select another theme first (System › Settings › General › Theme), then `pkg delete os-theme-forja`, or delete
`/usr/local/opnsense/www/themes/forja`, `forja-dark` and `forja-auto` if they were copied by hand.

## Layout

```
theme-forja/                     plugin directory for the opnsense/plugins tree (misc/theme-forja)
  Makefile, pkg-descr
  src/opnsense/www/themes/forja, forja-dark, forja-auto/
    build/css/                   compiled stylesheets used by the GUI
    build/js/theme.js            visual extras
    build/images/                theme images (logo, textures)
source/                          SCSS and JavaScript sources and build.sh (sassc)
screenshots/
```

## Signature

Every release file has a detached Ed25519 signature beside it (`<file>.sig`), made with the key in
[igortoledo-pkg.pub](igortoledo-pkg.pub). SHA-256 of the public key (DER): `f4b8106502ac77152453e15664e876e3e3490d6225cbb8d5ab3df3dc4b52c521`.
The one-line installer checks it before installing. By hand, with the OpenSSL that ships with OPNsense:

```sh
openssl pkeyutl -verify -rawin -pubin -inkey igortoledo-pkg.pub -in <file> -sigfile <file>.sig
```

## AI disclosure

Written with AI assistance: Claude (Anthropic), a mix of the Fable 5.2 and Opus 5.5 models. I reviewed and tested it
on my own firewall and I maintain it.

## License

BSD 2-Clause, see [LICENSE](LICENSE). OPNsense® is a registered trademark of Deciso B.V.
