# Select

Displays a list of options for the user to pick from, triggered by a button.

Key: `select`

## Align item

_variant: align-item_

```html
<div style="display:flex;width:320px;min-width:min-content;">
  <button type="button" tabindex="0" id="base-ui-_r_3_" role="combobox" aria-expanded="false" aria-haspopup="listbox" data-slot="select-trigger" data-size="default" class="flex w-fit items-center justify-between gap-1.5 rounded-lg border border-input bg-transparent py-2 pr-2 pl-2.5 text-sm whitespace-nowrap transition-colors outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 disabled:cursor-not-allowed disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 data-placeholder:text-muted-foreground data-[size=default]:h-8 data-[size=sm]:h-7 data-[size=sm]:rounded-[min(var(--radius-md),10px)] *:data-[slot=select-value]:line-clamp-1 *:data-[slot=select-value]:flex *:data-[slot=select-value]:items-center *:data-[slot=select-value]:gap-1.5 dark:bg-input/30 dark:hover:bg-input/50 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4"><span data-slot="select-value" class="flex flex-1 text-left">Banana</span><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down pointer-events-none size-4 text-muted-foreground" aria-hidden="true"><path d="m6 9 6 6 6-6"></path>▼</svg></button>
</div>
```

```css
:root {
  --background: #0d0d0d;
  --foreground: #f5f5f5;
  --card: #171717;
  --card-foreground: #f5f5f5;
  --popover: #171717;
  --popover-foreground: #f5f5f5;
  --primary: #2e6b5e;
  --primary-foreground: #ffffff;
  --secondary: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --secondary-foreground: #f5f5f5;
  --muted: #262626;
  --muted-foreground: #a1a1a1;
  --accent: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --accent-foreground: #f5f5f5;
  --destructive: var(--color-semantic-destructive, #b94642);
  --border: #303030;
  --input: #303030;
  --ring: #2e6b5e;
  --chart-1: var(--color-neutral-300, #d4d4d4);
  --chart-2: #737373;
  --chart-3: var(--color-neutral-600, #525252);
  --chart-4: var(--color-neutral-700, #404040);
  --chart-5: var(--color-semantic-muted, #262626);
  --radius: var(--radius-lg, 16px);
  --sidebar: var(--color-neutral-50, #fafafa);
  --sidebar-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-primary: var(--color-semantic-primary, #2e6b5e);
  --sidebar-primary-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-accent: var(--color-neutral-100, #f3f3f3);
  --sidebar-accent-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-border: var(--color-semantic-border, #303030);
  --sidebar-ring: var(--color-semantic-primary, #2e6b5e);
  --font-sans: "Archivo", ui-sans-serif, system-ui, sans-serif;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+460-52F, U+1C80-1C8A, U+20B4, U+2DE0-2DFF, U+A640-A69F, U+FE2E-FE2F;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-wght-normal.woff2") format("woff2-variations"); unicode-range: U+301, U+400-45F, U+490-491, U+4B0-4B1, U+2116;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-vietnamese-wght-normal.woff2") format("woff2-variations"); unicode-range: U+102-103, U+110-111, U+128-129, U+168-169, U+1A0-1A1, U+1AF-1B0, U+300-301, U+303-304, U+308-309, U+323, U+329, U+1EA0-1EF9, U+20AB;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+100-2BA, U+2BD-2C5, U+2C7-2CC, U+2CE-2D7, U+2DD-2FF, U+304, U+308, U+329, U+1D00-1DBF, U+1E00-1E9F, U+1EF2-1EFF, U+2020, U+20A0-20AB, U+20AD-20C0, U+2113, U+2C60-2C7F, U+A720-A7FF;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-wght-normal.woff2") format("woff2-variations"); unicode-range: U+0-FF, U+131, U+152-153, U+2BB-2BC, U+2C6, U+2DA, U+2DC, U+304, U+308, U+329, U+2000-206F, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+FEFF, U+FFFD;
}

:root,
:host {
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  --color-red-50: oklch(97.1% .013 17.38);
  --color-red-300: oklch(80.8% .114 19.571);
  --color-red-500: oklch(63.7% .237 25.331);
  --color-red-700: oklch(50.5% .213 27.518);
  --color-red-950: oklch(25.8% .092 26.042);
  --color-orange-100: oklch(95.4% .038 75.164);
  --color-orange-700: oklch(55.3% .195 38.402);
  --color-orange-800: oklch(47% .157 37.304);
  --color-amber-50: oklch(98.7% .022 95.277);
  --color-amber-200: oklch(92.4% .12 95.746);
  --color-amber-900: oklch(41.4% .112 45.904);
  --color-amber-950: oklch(27.9% .077 45.635);
  --color-green-50: oklch(98.2% .018 155.826);
  --color-green-300: oklch(87.1% .15 154.449);
  --color-green-500: oklch(72.3% .219 149.579);
  --color-green-600: oklch(62.7% .194 149.214);
  --color-green-700: oklch(52.7% .154 150.069);
  --color-green-800: oklch(44.8% .119 151.328);
  --color-green-950: oklch(26.6% .065 152.934);
  --color-sky-50: oklch(97.7% .013 236.62);
  --color-sky-300: oklch(82.8% .111 230.318);
  --color-sky-700: oklch(50% .134 242.749);
  --color-sky-950: oklch(29.3% .066 243.157);
  --color-blue-50: oklch(97% .014 254.604);
  --color-blue-300: oklch(80.9% .105 251.813);
  --color-blue-500: oklch(62.3% .214 259.815);
  --color-blue-600: oklch(54.6% .245 262.881);
  --color-blue-700: oklch(48.8% .243 264.376);
  --color-blue-950: oklch(28.2% .091 267.935);
  --color-purple-50: oklch(97.7% .014 308.299);
  --color-purple-300: oklch(82.7% .119 306.383);
  --color-purple-700: oklch(49.6% .265 301.924);
  --color-purple-950: oklch(29.1% .149 302.717);
  --color-black: #000;
  --color-white: #fff;
  --spacing: .25rem;
  --container-xs: 20rem;
  --container-sm: 24rem;
  --container-md: 28rem;
  --container-lg: 32rem;
  --container-xl: 36rem;
  --text-xs: .75rem;
  --text-xs--line-height: calc(1 / .75);
  --text-sm: .875rem;
  --text-sm--line-height: calc(1.25 / .875);
  --text-base: 1rem;
  --text-base--line-height: calc(1.5 / 1);
  --text-lg: 1.125rem;
  --text-lg--line-height: calc(1.75 / 1.125);
  --text-xl: 1.25rem;
  --text-xl--line-height: calc(1.75 / 1.25);
  --text-2xl: 1.5rem;
  --text-2xl--line-height: calc(2 / 1.5);
  --text-3xl: 1.875rem;
  --text-3xl--line-height: calc(2.25 / 1.875);
  --text-4xl: 2.25rem;
  --text-4xl--line-height: calc(2.5 / 2.25);
  --font-weight-light: 300;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-weight-extrabold: 800;
  --tracking-tight: -.025em;
  --tracking-widest: .1em;
  --leading-tight: 1.25;
  --leading-snug: 1.375;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
  --ease-in-out: cubic-bezier(.4, 0, .2, 1);
  --animate-spin: spin 1s linear infinite;
  --animate-pulse: pulse 2s cubic-bezier(.4, 0, .6, 1) infinite;
  --blur-xs: 4px;
  --aspect-video: 16 / 9;
  --default-transition-duration: .15s;
  --default-transition-timing-function: cubic-bezier(.4, 0, .2, 1);
  --default-font-family: var(--font-sans);
  --default-mono-font-family: var(--font-mono);
  --color-border: var(--border);
  --color-popover: var(--popover);
}

@property --tw-animation-delay {
  syntax: "*"; inherits: false; initial-value: 0s;
}

@property --tw-animation-direction {
  syntax: "*"; inherits: false; initial-value: normal;
}

@property --tw-animation-duration {
  syntax: "*"; inherits: false;
}

@property --tw-animation-fill-mode {
  syntax: "*"; inherits: false; initial-value: none;
}

@property --tw-animation-iteration-count {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --scroll-fade-t {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-b {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-s {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-e {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-mask {
  syntax: "*"; inherits: false;
}

@property --shimmer-angle {
  syntax: "<angle>"; inherits: true; initial-value: 20deg;
}

@property --shimmer-image {
  syntax: "*"; inherits: false;
}

@property --shimmer-text-fill {
  syntax: "*"; inherits: false;
}

@property --tw-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-z {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-scale-x {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-y {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-z {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-rotate-x {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-y {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-z {
  syntax: "*"; inherits: false;
}

@property --tw-skew-x {
  syntax: "*"; inherits: false;
}

@property --tw-skew-y {
  syntax: "*"; inherits: false;
}

@property --tw-scroll-snap-strictness {
  syntax: "*"; inherits: false; initial-value: proximity;
}

@property --tw-space-y-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-space-x-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-border-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-leading {
  syntax: "*"; inherits: false;
}

@property --tw-font-weight {
  syntax: "*"; inherits: false;
}

@property --tw-tracking {
  syntax: "*"; inherits: false;
}

@property --tw-ordinal {
  syntax: "*"; inherits: false;
}

@property --tw-slashed-zero {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-figure {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-spacing {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-fraction {
  syntax: "*"; inherits: false;
}

@property --tw-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-inset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-ring-inset {
  syntax: "*"; inherits: false;
}

@property --tw-ring-offset-width {
  syntax: "<length>"; inherits: false; initial-value: 0;
}

@property --tw-ring-offset-color {
  syntax: "*"; inherits: false; initial-value: #fff;
}

@property --tw-ring-offset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-outline-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-blur {
  syntax: "*"; inherits: false;
}

@property --tw-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-invert {
  syntax: "*"; inherits: false;
}

@property --tw-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-sepia {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-drop-shadow-size {
  syntax: "*"; inherits: false;
}

@property --tw-duration {
  syntax: "*"; inherits: false;
}

@property --tw-ease {
  syntax: "*"; inherits: false;
}

@property --tw-content {
  syntax: "*"; inherits: false; initial-value: "";
}

@property --tw-scrollbar-thumb {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-scrollbar-track {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-backdrop-blur {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-invert {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-sepia {
  syntax: "*"; inherits: false;
}

*,
::after,
::before,
::backdrop {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

::file-selector-button {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

html,
:host {
  text-size-adjust: 100%;
  tab-size: 4;
  line-height: 1.5;
  font-family: var(--default-font-family, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", "Noto Sans", Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji");
  font-feature-settings: var(--default-font-feature-settings, normal);
  font-variation-settings: var(--default-font-variation-settings, normal);
  -webkit-tap-highlight-color: transparent;
}

hr {
  height: 0px;
  color: inherit;
  border-top-width: 1px;
}

abbr:where([title]) {
  text-decoration: underline dotted;
}

h1,
h2,
h3,
h4,
h5,
h6 {
  font-size: inherit;
  font-weight: inherit;
}

a {
  color: inherit;
  text-decoration: inherit;
}

b,
strong {
  font-weight: bolder;
}

code,
kbd,
samp,
pre {
  font-family: var(--default-mono-font-family, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace);
  font-feature-settings: var(--default-mono-font-feature-settings, normal);
  font-variation-settings: var(--default-mono-font-variation-settings, normal);
  font-size: 1em;
}

small {
  font-size: 80%;
}

sub,
sup {
  vertical-align: baseline;
  font-size: 75%;
  line-height: 0;
  position: relative;
}

sub {
  bottom: -0.25em;
}

sup {
  top: -0.5em;
}

table {
  text-indent: 0px;
  border-color: inherit;
  border-collapse: collapse;
}

progress {
  vertical-align: baseline;
}

summary {
  display: list-item;
}

ol,
ul,
menu {
  list-style: none;
}

img,
svg,
video,
canvas,
audio,
iframe,
embed,
object {
  vertical-align: middle;
  display: block;
}

img,
video {
  max-width: 100%;
  height: auto;
}

button,
input,
select,
optgroup,
textarea {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

::file-selector-button {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

:where(select:is([multiple], [size])) optgroup {
  font-weight: bolder;
}

:where(select:is([multiple], [size])) optgroup option {
  padding-inline-start: 20px;
}

::file-selector-button {
  margin-inline-end: 4px;
}

::placeholder {
  opacity: 1;
}

@supports (not ((-webkit-appearance: -apple-pay-button))) or (contain-intrinsic-size: 1px) {
  ::placeholder {
    color: currentcolor;
  }

  @supports (color: color-mix(in lab, red, red)) {
    ::placeholder {
      color: color-mix(currentcolor, transparent);
    }
  }
}

textarea {
  resize: vertical;
}

::-webkit-search-decoration {
  appearance: none;
}

::-webkit-date-and-time-value {
  min-height: 1lh;
  text-align: inherit;
}

::-webkit-datetime-edit {
  display: inline-flex;
}

::-webkit-datetime-edit-fields-wrapper {
  padding: 0px;
}

::-webkit-datetime-edit {
  padding-block: 0px;
}

::-webkit-datetime-edit-year-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-month-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-day-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-hour-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-minute-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-second-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-millisecond-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-meridiem-field {
  padding-block: 0px;
}

::-webkit-calendar-picker-indicator {
  line-height: 1;
}

button,
input:where([type="button"], [type="reset"], [type="submit"]) {
  appearance: button;
}

::file-selector-button {
  appearance: button;
}

::-webkit-inner-spin-button {
  height: auto;
}

::-webkit-outer-spin-button {
  height: auto;
}

[hidden]:where(:not([hidden="until-found"])) {
  display: none !important;
}

* {
  border-color: var(--border);
  outline-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  * {
    outline-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

body {
  color: var(--foreground);
}

html {
  font-family: var(--font-sans);
}

body {
  font-family: var(--font-sans);
}

:root {
  --spacing: 0.25rem;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --starter-shadow: 0 0 #0000;
  --text-xs: 0.774rem;
  --text-sm: 0.903rem;
  --text-base: 1.032rem;
  --st-brand: #2e6b5e;
  --st-brand-fg: #ffffff;
  --st-stroke: 0px;
}

[data-slot="button"]:is([class~="bg-primary"], [class~="bg-secondary"], [class~="border-border"]),
[data-slot="input"][data-slot],
[data-slot="textarea"][data-slot],
[data-slot="select-trigger"][data-slot] {
  --tw-shadow: var(--starter-shadow);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is([data-slot="button"], [data-slot="input"], [data-slot="select-trigger"], [data-slot="native-select"], [data-slot="badge"], [data-slot="input-group"], [data-slot="toggle"], [data-slot="toggle-group"], [data-slot="toggle-group-item"], [data-slot="tabs-list"], [data-slot="tabs-trigger"], [data-slot="pagination-link"], [data-slot="menubar"], [data-slot="kbd"]):not([data-slot="button-group"] > *):not([data-slot="input-group"] *) {
  border-radius: 999px;
}

[data-slot="card"] {
  border-radius: 24px !important;
  background: color-mix(in oklab, var(--foreground) 3%, var(--background)) !important;
  box-shadow: none !important;
}

@keyframes enter {
  0% { opacity: var(--tw-enter-opacity, 1); transform: translate3d(var(--tw-enter-translate-x, 0),var(--tw-enter-translate-y, 0),0)scale3d(var(--tw-enter-scale, 1),var(--tw-enter-scale, 1),var(--tw-enter-scale, 1))rotate(var(--tw-enter-rotate, 0)); filter: blur(var(--tw-enter-blur, 0)); }
}

.base-ui-disable-scrollbar {
  scrollbar-width: none;
}

.base-ui-disable-scrollbar::-webkit-scrollbar {
  display: none;
}

.pointer-events-none {
  pointer-events: none;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.right-2 {
  right: calc(var(--spacing) * 2);
}

.bottom-0 {
  bottom: 0px;
}

.isolate {
  isolation: isolate;
}

.z-10 {
  z-index: 10;
}

.z-50 {
  z-index: 50;
}

.-mx-1 {
  margin-inline: calc(var(--spacing) * -1);
}

.my-1 {
  margin-block: var(--spacing);
}

.flex {
  display: flex;
}

.size-4 {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

.w-fit {
  width: fit-content;
}

.h-px {
  height: 1px;
}

.max-h-\(--available-height\) {
  max-height: var(--available-height);
}

.min-h-72 {
  min-height: calc(var(--spacing) * 72);
}

.w-\(--anchor-width\) {
  width: var(--anchor-width);
}

.w-\[768px\] {
  width: 768px;
}

.w-full {
  width: 100%;
}

.max-w-48 {
  max-width: calc(var(--spacing) * 48);
}

.max-w-64 {
  max-width: calc(var(--spacing) * 64);
}

.min-w-36 {
  min-width: calc(var(--spacing) * 36);
}

.flex-1 {
  flex: 1 1 0%;
}

.shrink-0 {
  flex-shrink: 0;
}

.origin-\(--transform-origin\) {
  transform-origin: var(--transform-origin);
}

.cursor-default {
  cursor: default;
}

.scroll-my-1 {
  scroll-margin-block: var(--spacing);
}

.items-center {
  align-items: center;
}

.justify-between {
  justify-content: space-between;
}

.justify-center {
  justify-content: center;
}

.gap-1\.5 {
  gap: calc(var(--spacing) * 1.5);
}

.gap-2 {
  gap: calc(var(--spacing) * 2);
}

.overflow-x-hidden {
  overflow-x: hidden;
}

.overflow-y-auto {
  overflow-y: auto;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-input {
  border-color: var(--input);
}

.bg-border {
  background-color: var(--border);
}

.bg-popover {
  background-color: var(--popover);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-1 {
  padding: var(--spacing);
}

.p-10 {
  padding: calc(var(--spacing) * 10);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-1 {
  padding-block: var(--spacing);
}

.py-2 {
  padding-block: calc(var(--spacing) * 2);
}

.pr-2 {
  padding-right: calc(var(--spacing) * 2);
}

.pr-8 {
  padding-right: calc(var(--spacing) * 8);
}

.pl-1\.5 {
  padding-left: calc(var(--spacing) * 1.5);
}

.pl-2\.5 {
  padding-left: calc(var(--spacing) * 2.5);
}

.text-left {
  text-align: left;
}

.text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.text-xs {
  font-size: var(--text-xs);
  line-height: var(--tw-leading, var(--text-xs--line-height));
}

.whitespace-nowrap {
  white-space: nowrap;
}

.text-muted-foreground {
  color: var(--muted-foreground);
}

.text-popover-foreground {
  color: var(--popover-foreground);
}

.shadow-md {
  --tw-shadow: 0 4px 6px -1px var(--tw-shadow-color, #0000001a), 0 2px 4px -2px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-1 {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-foreground\/10 {
  --tw-ring-color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .ring-foreground\/10 {
    --tw-ring-color: color-mix(in oklab, var(--foreground) 10%, transparent);
  }
}

.outline-hidden {
  --tw-outline-style: none;
  outline-style: none;
}

@media (forced-colors: active) {
  .outline-hidden {
    outline-offset: 2px;
    outline: rgba(0, 0, 0, 0) solid 2px;
  }
}

.transition-colors {
  transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.duration-100 {
  --tw-duration: .1s;
  transition-duration: 0.1s;
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.select-none {
  user-select: none;
}

.focus\:bg-accent:focus {
  background-color: var(--accent);
}

.focus\:text-accent-foreground:focus,
:is(.not-data-\[variant\=destructive\]\:focus\:\*\*\:text-accent-foreground:not([data-variant="destructive"]):focus *) {
  color: var(--accent-foreground);
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

.focus-visible\:ring-3:focus-visible {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.focus-visible\:ring-ring\/50:focus-visible {
  --tw-ring-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  .focus-visible\:ring-ring\/50:focus-visible {
    --tw-ring-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

.disabled\:cursor-not-allowed:disabled {
  cursor: not-allowed;
}

.disabled\:opacity-50:disabled {
  opacity: 0.5;
}

.aria-invalid\:border-destructive[aria-invalid="true"] {
  border-color: var(--destructive);
}

.aria-invalid\:ring-3[aria-invalid="true"] {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
  --tw-ring-color: var(--destructive);
}

@supports (color: color-mix(in lab, red, red)) {
  .aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
    --tw-ring-color: color-mix(in oklab, var(--destructive) 20%, transparent);
  }
}

.data-placeholder\:text-muted-foreground[data-placeholder] {
  color: var(--muted-foreground);
}

.data-\[align-trigger\=true\]\:animate-none[data-align-trigger="true"] {
  animation: auto ease 0s 1 normal none running none;
}

.data-\[size\=default\]\:h-8[data-size="default"] {
  height: calc(var(--spacing) * 8);
}

:is(.\*\:data-\[slot\=select-value\]\:line-clamp-1 > *)[data-slot="select-value"] {
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  display: -webkit-box;
  overflow: hidden;
}

:is(.\*\:data-\[slot\=select-value\]\:flex > *)[data-slot="select-value"] {
  display: flex;
}

:is(.\*\:data-\[slot\=select-value\]\:items-center > *)[data-slot="select-value"] {
  align-items: center;
}

:is(.\*\:data-\[slot\=select-value\]\:gap-1\.5 > *)[data-slot="select-value"] {
  gap: calc(var(--spacing) * 1.5);
}

.data-open\:animate-in:where([data-open]:not([data-open="false"])) {
  animation: enter var(--tw-animation-duration, var(--tw-duration, .15s))var(--tw-ease, ease)var(--tw-animation-delay, 0s)var(--tw-animation-iteration-count, 1)var(--tw-animation-direction, normal)var(--tw-animation-fill-mode, none);
}

.data-open\:fade-in-0:where([data-open]:not([data-open="false"])) {
  --tw-enter-opacity: 0;
}

.data-open\:zoom-in-95:where([data-open]:not([data-open="false"])) {
  --tw-enter-scale: .95;
}

.\[\&_svg\]\:pointer-events-none svg {
  pointer-events: none;
}

.\[\&_svg\]\:shrink-0 svg {
  flex-shrink: 0;
}

.\[\&_svg\:not\(\[class\*\=\'size-\'\]\)\]\:size-4 svg:not([class*="size-"]) {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

:is(.\*\:\[span\]\:last\:flex > *):is(span):last-child {
  display: flex;
}

:is(.\*\:\[span\]\:last\:items-center > *):is(span):last-child {
  align-items: center;
}

:is(.\*\:\[span\]\:last\:gap-2 > *):is(span):last-child {
  gap: calc(var(--spacing) * 2);
}
```

> **Broken references:** `--anchor-width`, `--available-height`, `--transform-origin`, `--tw-border-style`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
"use client"

import * as React from "react"

import {
  Field,
  FieldContent,
  FieldDescription,
  FieldGroup,
  FieldLabel,
} from "@/components/ui/field"
import { Label } from "@/components/ui/label"
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select"
import { Switch } from "@/components/ui/switch"

const items = [
  { label: "Select a fruit", value: null },
  { label: "Apple", value: "apple" },
  { label: "Banana", value: "banana" },
  { label: "Blueberry", value: "blueberry" },
  { label: "Grapes", value: "grapes" },
  { label: "Pineapple", value: "pineapple" },
]

export function SelectAlignItem() {
  const [alignItemWithTrigger, setAlignItemWithTrigger] = React.useState(true)

  return (
    <FieldGroup className="w-full max-w-xs">
      <Field orientation="horizontal">
        <FieldContent>
          <FieldLabel htmlFor="align-item">Align Item</FieldLabel>
          <FieldDescription>
            Toggle to align the item with the trigger.
          </FieldDescription>
        </FieldContent>
        <Switch
          id="align-item"
          checked={alignItemWithTrigger}
          onCheckedChange={setAlignItemWithTrigger}
        />
      </Field>
      <Field>
        <Select items={items} defaultValue="banana">
          <SelectTrigger>
            <SelectValue />
          </SelectTrigger>
          <SelectContent alignItemWithTrigger={alignItemWithTrigger}>
            <SelectGroup>
              {items.map((item) => (
                <SelectItem key={item.value} value={item.value}>
                  {item.label}
                </SelectItem>
              ))}
            </SelectGroup>
          </SelectContent>
        </Select>
      </Field>
    </FieldGroup>
  )
}
```

## Default

_variant: default · state: closed_

```html
<div style="display:flex;width:192px;min-width:min-content;">
  <button type="button" data-placeholder tabindex="0" id="base-ui-_r_0_" role="combobox" aria-expanded="false" aria-haspopup="listbox" data-slot="select-trigger" data-size="default" class="flex items-center justify-between gap-1.5 rounded-lg border border-input bg-transparent py-2 pr-2 pl-2.5 text-sm whitespace-nowrap transition-colors outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 disabled:cursor-not-allowed disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 data-placeholder:text-muted-foreground data-[size=default]:h-8 data-[size=sm]:h-7 data-[size=sm]:rounded-[min(var(--radius-md),10px)] *:data-[slot=select-value]:line-clamp-1 *:data-[slot=select-value]:flex *:data-[slot=select-value]:items-center *:data-[slot=select-value]:gap-1.5 dark:bg-input/30 dark:hover:bg-input/50 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 w-full max-w-48"><span data-placeholder data-slot="select-value" class="flex flex-1 text-left">Select a fruit</span><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down pointer-events-none size-4 text-muted-foreground" aria-hidden="true"><path d="m6 9 6 6 6-6"></path>▼</svg></button>
</div>
```

```css
:root {
  --background: #0d0d0d;
  --foreground: #f5f5f5;
  --card: #171717;
  --card-foreground: #f5f5f5;
  --popover: #171717;
  --popover-foreground: #f5f5f5;
  --primary: #2e6b5e;
  --primary-foreground: #ffffff;
  --secondary: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --secondary-foreground: #f5f5f5;
  --muted: #262626;
  --muted-foreground: #a1a1a1;
  --accent: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --accent-foreground: #f5f5f5;
  --destructive: var(--color-semantic-destructive, #b94642);
  --border: #303030;
  --input: #303030;
  --ring: #2e6b5e;
  --chart-1: var(--color-neutral-300, #d4d4d4);
  --chart-2: #737373;
  --chart-3: var(--color-neutral-600, #525252);
  --chart-4: var(--color-neutral-700, #404040);
  --chart-5: var(--color-semantic-muted, #262626);
  --radius: var(--radius-lg, 16px);
  --sidebar: var(--color-neutral-50, #fafafa);
  --sidebar-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-primary: var(--color-semantic-primary, #2e6b5e);
  --sidebar-primary-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-accent: var(--color-neutral-100, #f3f3f3);
  --sidebar-accent-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-border: var(--color-semantic-border, #303030);
  --sidebar-ring: var(--color-semantic-primary, #2e6b5e);
  --font-sans: "Archivo", ui-sans-serif, system-ui, sans-serif;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+460-52F, U+1C80-1C8A, U+20B4, U+2DE0-2DFF, U+A640-A69F, U+FE2E-FE2F;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-wght-normal.woff2") format("woff2-variations"); unicode-range: U+301, U+400-45F, U+490-491, U+4B0-4B1, U+2116;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-vietnamese-wght-normal.woff2") format("woff2-variations"); unicode-range: U+102-103, U+110-111, U+128-129, U+168-169, U+1A0-1A1, U+1AF-1B0, U+300-301, U+303-304, U+308-309, U+323, U+329, U+1EA0-1EF9, U+20AB;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+100-2BA, U+2BD-2C5, U+2C7-2CC, U+2CE-2D7, U+2DD-2FF, U+304, U+308, U+329, U+1D00-1DBF, U+1E00-1E9F, U+1EF2-1EFF, U+2020, U+20A0-20AB, U+20AD-20C0, U+2113, U+2C60-2C7F, U+A720-A7FF;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-wght-normal.woff2") format("woff2-variations"); unicode-range: U+0-FF, U+131, U+152-153, U+2BB-2BC, U+2C6, U+2DA, U+2DC, U+304, U+308, U+329, U+2000-206F, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+FEFF, U+FFFD;
}

:root,
:host {
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  --color-red-50: oklch(97.1% .013 17.38);
  --color-red-300: oklch(80.8% .114 19.571);
  --color-red-500: oklch(63.7% .237 25.331);
  --color-red-700: oklch(50.5% .213 27.518);
  --color-red-950: oklch(25.8% .092 26.042);
  --color-orange-100: oklch(95.4% .038 75.164);
  --color-orange-700: oklch(55.3% .195 38.402);
  --color-orange-800: oklch(47% .157 37.304);
  --color-amber-50: oklch(98.7% .022 95.277);
  --color-amber-200: oklch(92.4% .12 95.746);
  --color-amber-900: oklch(41.4% .112 45.904);
  --color-amber-950: oklch(27.9% .077 45.635);
  --color-green-50: oklch(98.2% .018 155.826);
  --color-green-300: oklch(87.1% .15 154.449);
  --color-green-500: oklch(72.3% .219 149.579);
  --color-green-600: oklch(62.7% .194 149.214);
  --color-green-700: oklch(52.7% .154 150.069);
  --color-green-800: oklch(44.8% .119 151.328);
  --color-green-950: oklch(26.6% .065 152.934);
  --color-sky-50: oklch(97.7% .013 236.62);
  --color-sky-300: oklch(82.8% .111 230.318);
  --color-sky-700: oklch(50% .134 242.749);
  --color-sky-950: oklch(29.3% .066 243.157);
  --color-blue-50: oklch(97% .014 254.604);
  --color-blue-300: oklch(80.9% .105 251.813);
  --color-blue-500: oklch(62.3% .214 259.815);
  --color-blue-600: oklch(54.6% .245 262.881);
  --color-blue-700: oklch(48.8% .243 264.376);
  --color-blue-950: oklch(28.2% .091 267.935);
  --color-purple-50: oklch(97.7% .014 308.299);
  --color-purple-300: oklch(82.7% .119 306.383);
  --color-purple-700: oklch(49.6% .265 301.924);
  --color-purple-950: oklch(29.1% .149 302.717);
  --color-black: #000;
  --color-white: #fff;
  --spacing: .25rem;
  --container-xs: 20rem;
  --container-sm: 24rem;
  --container-md: 28rem;
  --container-lg: 32rem;
  --container-xl: 36rem;
  --text-xs: .75rem;
  --text-xs--line-height: calc(1 / .75);
  --text-sm: .875rem;
  --text-sm--line-height: calc(1.25 / .875);
  --text-base: 1rem;
  --text-base--line-height: calc(1.5 / 1);
  --text-lg: 1.125rem;
  --text-lg--line-height: calc(1.75 / 1.125);
  --text-xl: 1.25rem;
  --text-xl--line-height: calc(1.75 / 1.25);
  --text-2xl: 1.5rem;
  --text-2xl--line-height: calc(2 / 1.5);
  --text-3xl: 1.875rem;
  --text-3xl--line-height: calc(2.25 / 1.875);
  --text-4xl: 2.25rem;
  --text-4xl--line-height: calc(2.5 / 2.25);
  --font-weight-light: 300;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-weight-extrabold: 800;
  --tracking-tight: -.025em;
  --tracking-widest: .1em;
  --leading-tight: 1.25;
  --leading-snug: 1.375;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
  --ease-in-out: cubic-bezier(.4, 0, .2, 1);
  --animate-spin: spin 1s linear infinite;
  --animate-pulse: pulse 2s cubic-bezier(.4, 0, .6, 1) infinite;
  --blur-xs: 4px;
  --aspect-video: 16 / 9;
  --default-transition-duration: .15s;
  --default-transition-timing-function: cubic-bezier(.4, 0, .2, 1);
  --default-font-family: var(--font-sans);
  --default-mono-font-family: var(--font-mono);
  --color-border: var(--border);
  --color-popover: var(--popover);
}

@property --tw-animation-delay {
  syntax: "*"; inherits: false; initial-value: 0s;
}

@property --tw-animation-direction {
  syntax: "*"; inherits: false; initial-value: normal;
}

@property --tw-animation-duration {
  syntax: "*"; inherits: false;
}

@property --tw-animation-fill-mode {
  syntax: "*"; inherits: false; initial-value: none;
}

@property --tw-animation-iteration-count {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --scroll-fade-t {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-b {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-s {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-e {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-mask {
  syntax: "*"; inherits: false;
}

@property --shimmer-angle {
  syntax: "<angle>"; inherits: true; initial-value: 20deg;
}

@property --shimmer-image {
  syntax: "*"; inherits: false;
}

@property --shimmer-text-fill {
  syntax: "*"; inherits: false;
}

@property --tw-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-z {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-scale-x {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-y {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-z {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-rotate-x {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-y {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-z {
  syntax: "*"; inherits: false;
}

@property --tw-skew-x {
  syntax: "*"; inherits: false;
}

@property --tw-skew-y {
  syntax: "*"; inherits: false;
}

@property --tw-scroll-snap-strictness {
  syntax: "*"; inherits: false; initial-value: proximity;
}

@property --tw-space-y-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-space-x-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-border-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-leading {
  syntax: "*"; inherits: false;
}

@property --tw-font-weight {
  syntax: "*"; inherits: false;
}

@property --tw-tracking {
  syntax: "*"; inherits: false;
}

@property --tw-ordinal {
  syntax: "*"; inherits: false;
}

@property --tw-slashed-zero {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-figure {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-spacing {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-fraction {
  syntax: "*"; inherits: false;
}

@property --tw-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-inset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-ring-inset {
  syntax: "*"; inherits: false;
}

@property --tw-ring-offset-width {
  syntax: "<length>"; inherits: false; initial-value: 0;
}

@property --tw-ring-offset-color {
  syntax: "*"; inherits: false; initial-value: #fff;
}

@property --tw-ring-offset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-outline-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-blur {
  syntax: "*"; inherits: false;
}

@property --tw-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-invert {
  syntax: "*"; inherits: false;
}

@property --tw-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-sepia {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-drop-shadow-size {
  syntax: "*"; inherits: false;
}

@property --tw-duration {
  syntax: "*"; inherits: false;
}

@property --tw-ease {
  syntax: "*"; inherits: false;
}

@property --tw-content {
  syntax: "*"; inherits: false; initial-value: "";
}

@property --tw-scrollbar-thumb {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-scrollbar-track {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-backdrop-blur {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-invert {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-sepia {
  syntax: "*"; inherits: false;
}

*,
::after,
::before,
::backdrop {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

::file-selector-button {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

html,
:host {
  text-size-adjust: 100%;
  tab-size: 4;
  line-height: 1.5;
  font-family: var(--default-font-family, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", "Noto Sans", Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji");
  font-feature-settings: var(--default-font-feature-settings, normal);
  font-variation-settings: var(--default-font-variation-settings, normal);
  -webkit-tap-highlight-color: transparent;
}

hr {
  height: 0px;
  color: inherit;
  border-top-width: 1px;
}

abbr:where([title]) {
  text-decoration: underline dotted;
}

h1,
h2,
h3,
h4,
h5,
h6 {
  font-size: inherit;
  font-weight: inherit;
}

a {
  color: inherit;
  text-decoration: inherit;
}

b,
strong {
  font-weight: bolder;
}

code,
kbd,
samp,
pre {
  font-family: var(--default-mono-font-family, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace);
  font-feature-settings: var(--default-mono-font-feature-settings, normal);
  font-variation-settings: var(--default-mono-font-variation-settings, normal);
  font-size: 1em;
}

small {
  font-size: 80%;
}

sub,
sup {
  vertical-align: baseline;
  font-size: 75%;
  line-height: 0;
  position: relative;
}

sub {
  bottom: -0.25em;
}

sup {
  top: -0.5em;
}

table {
  text-indent: 0px;
  border-color: inherit;
  border-collapse: collapse;
}

progress {
  vertical-align: baseline;
}

summary {
  display: list-item;
}

ol,
ul,
menu {
  list-style: none;
}

img,
svg,
video,
canvas,
audio,
iframe,
embed,
object {
  vertical-align: middle;
  display: block;
}

img,
video {
  max-width: 100%;
  height: auto;
}

button,
input,
select,
optgroup,
textarea {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

::file-selector-button {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

:where(select:is([multiple], [size])) optgroup {
  font-weight: bolder;
}

:where(select:is([multiple], [size])) optgroup option {
  padding-inline-start: 20px;
}

::file-selector-button {
  margin-inline-end: 4px;
}

::placeholder {
  opacity: 1;
}

@supports (not ((-webkit-appearance: -apple-pay-button))) or (contain-intrinsic-size: 1px) {
  ::placeholder {
    color: currentcolor;
  }

  @supports (color: color-mix(in lab, red, red)) {
    ::placeholder {
      color: color-mix(currentcolor, transparent);
    }
  }
}

textarea {
  resize: vertical;
}

::-webkit-search-decoration {
  appearance: none;
}

::-webkit-date-and-time-value {
  min-height: 1lh;
  text-align: inherit;
}

::-webkit-datetime-edit {
  display: inline-flex;
}

::-webkit-datetime-edit-fields-wrapper {
  padding: 0px;
}

::-webkit-datetime-edit {
  padding-block: 0px;
}

::-webkit-datetime-edit-year-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-month-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-day-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-hour-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-minute-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-second-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-millisecond-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-meridiem-field {
  padding-block: 0px;
}

::-webkit-calendar-picker-indicator {
  line-height: 1;
}

button,
input:where([type="button"], [type="reset"], [type="submit"]) {
  appearance: button;
}

::file-selector-button {
  appearance: button;
}

::-webkit-inner-spin-button {
  height: auto;
}

::-webkit-outer-spin-button {
  height: auto;
}

[hidden]:where(:not([hidden="until-found"])) {
  display: none !important;
}

* {
  border-color: var(--border);
  outline-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  * {
    outline-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

body {
  color: var(--foreground);
}

html {
  font-family: var(--font-sans);
}

body {
  font-family: var(--font-sans);
}

:root {
  --spacing: 0.25rem;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --starter-shadow: 0 0 #0000;
  --text-xs: 0.774rem;
  --text-sm: 0.903rem;
  --text-base: 1.032rem;
  --st-brand: #2e6b5e;
  --st-brand-fg: #ffffff;
  --st-stroke: 0px;
}

[data-slot="button"]:is([class~="bg-primary"], [class~="bg-secondary"], [class~="border-border"]),
[data-slot="input"][data-slot],
[data-slot="textarea"][data-slot],
[data-slot="select-trigger"][data-slot] {
  --tw-shadow: var(--starter-shadow);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is([data-slot="button"], [data-slot="input"], [data-slot="select-trigger"], [data-slot="native-select"], [data-slot="badge"], [data-slot="input-group"], [data-slot="toggle"], [data-slot="toggle-group"], [data-slot="toggle-group-item"], [data-slot="tabs-list"], [data-slot="tabs-trigger"], [data-slot="pagination-link"], [data-slot="menubar"], [data-slot="kbd"]):not([data-slot="button-group"] > *):not([data-slot="input-group"] *) {
  border-radius: 999px;
}

[data-slot="card"] {
  border-radius: 24px !important;
  background: color-mix(in oklab, var(--foreground) 3%, var(--background)) !important;
  box-shadow: none !important;
}

@keyframes enter {
  0% { opacity: var(--tw-enter-opacity, 1); transform: translate3d(var(--tw-enter-translate-x, 0),var(--tw-enter-translate-y, 0),0)scale3d(var(--tw-enter-scale, 1),var(--tw-enter-scale, 1),var(--tw-enter-scale, 1))rotate(var(--tw-enter-rotate, 0)); filter: blur(var(--tw-enter-blur, 0)); }
}

.base-ui-disable-scrollbar {
  scrollbar-width: none;
}

.base-ui-disable-scrollbar::-webkit-scrollbar {
  display: none;
}

.pointer-events-none {
  pointer-events: none;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.right-2 {
  right: calc(var(--spacing) * 2);
}

.bottom-0 {
  bottom: 0px;
}

.isolate {
  isolation: isolate;
}

.z-10 {
  z-index: 10;
}

.z-50 {
  z-index: 50;
}

.-mx-1 {
  margin-inline: calc(var(--spacing) * -1);
}

.my-1 {
  margin-block: var(--spacing);
}

.flex {
  display: flex;
}

.size-4 {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

.w-fit {
  width: fit-content;
}

.h-px {
  height: 1px;
}

.max-h-\(--available-height\) {
  max-height: var(--available-height);
}

.min-h-72 {
  min-height: calc(var(--spacing) * 72);
}

.w-\(--anchor-width\) {
  width: var(--anchor-width);
}

.w-\[768px\] {
  width: 768px;
}

.w-full {
  width: 100%;
}

.max-w-48 {
  max-width: calc(var(--spacing) * 48);
}

.max-w-64 {
  max-width: calc(var(--spacing) * 64);
}

.min-w-36 {
  min-width: calc(var(--spacing) * 36);
}

.flex-1 {
  flex: 1 1 0%;
}

.shrink-0 {
  flex-shrink: 0;
}

.origin-\(--transform-origin\) {
  transform-origin: var(--transform-origin);
}

.cursor-default {
  cursor: default;
}

.scroll-my-1 {
  scroll-margin-block: var(--spacing);
}

.items-center {
  align-items: center;
}

.justify-between {
  justify-content: space-between;
}

.justify-center {
  justify-content: center;
}

.gap-1\.5 {
  gap: calc(var(--spacing) * 1.5);
}

.gap-2 {
  gap: calc(var(--spacing) * 2);
}

.overflow-x-hidden {
  overflow-x: hidden;
}

.overflow-y-auto {
  overflow-y: auto;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-input {
  border-color: var(--input);
}

.bg-border {
  background-color: var(--border);
}

.bg-popover {
  background-color: var(--popover);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-1 {
  padding: var(--spacing);
}

.p-10 {
  padding: calc(var(--spacing) * 10);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-1 {
  padding-block: var(--spacing);
}

.py-2 {
  padding-block: calc(var(--spacing) * 2);
}

.pr-2 {
  padding-right: calc(var(--spacing) * 2);
}

.pr-8 {
  padding-right: calc(var(--spacing) * 8);
}

.pl-1\.5 {
  padding-left: calc(var(--spacing) * 1.5);
}

.pl-2\.5 {
  padding-left: calc(var(--spacing) * 2.5);
}

.text-left {
  text-align: left;
}

.text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.text-xs {
  font-size: var(--text-xs);
  line-height: var(--tw-leading, var(--text-xs--line-height));
}

.whitespace-nowrap {
  white-space: nowrap;
}

.text-muted-foreground {
  color: var(--muted-foreground);
}

.text-popover-foreground {
  color: var(--popover-foreground);
}

.shadow-md {
  --tw-shadow: 0 4px 6px -1px var(--tw-shadow-color, #0000001a), 0 2px 4px -2px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-1 {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-foreground\/10 {
  --tw-ring-color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .ring-foreground\/10 {
    --tw-ring-color: color-mix(in oklab, var(--foreground) 10%, transparent);
  }
}

.outline-hidden {
  --tw-outline-style: none;
  outline-style: none;
}

@media (forced-colors: active) {
  .outline-hidden {
    outline-offset: 2px;
    outline: rgba(0, 0, 0, 0) solid 2px;
  }
}

.transition-colors {
  transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.duration-100 {
  --tw-duration: .1s;
  transition-duration: 0.1s;
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.select-none {
  user-select: none;
}

.focus\:bg-accent:focus {
  background-color: var(--accent);
}

.focus\:text-accent-foreground:focus,
:is(.not-data-\[variant\=destructive\]\:focus\:\*\*\:text-accent-foreground:not([data-variant="destructive"]):focus *) {
  color: var(--accent-foreground);
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

.focus-visible\:ring-3:focus-visible {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.focus-visible\:ring-ring\/50:focus-visible {
  --tw-ring-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  .focus-visible\:ring-ring\/50:focus-visible {
    --tw-ring-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

.disabled\:cursor-not-allowed:disabled {
  cursor: not-allowed;
}

.disabled\:opacity-50:disabled {
  opacity: 0.5;
}

.aria-invalid\:border-destructive[aria-invalid="true"] {
  border-color: var(--destructive);
}

.aria-invalid\:ring-3[aria-invalid="true"] {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
  --tw-ring-color: var(--destructive);
}

@supports (color: color-mix(in lab, red, red)) {
  .aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
    --tw-ring-color: color-mix(in oklab, var(--destructive) 20%, transparent);
  }
}

.data-placeholder\:text-muted-foreground[data-placeholder] {
  color: var(--muted-foreground);
}

.data-\[align-trigger\=true\]\:animate-none[data-align-trigger="true"] {
  animation: auto ease 0s 1 normal none running none;
}

.data-\[size\=default\]\:h-8[data-size="default"] {
  height: calc(var(--spacing) * 8);
}

:is(.\*\:data-\[slot\=select-value\]\:line-clamp-1 > *)[data-slot="select-value"] {
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  display: -webkit-box;
  overflow: hidden;
}

:is(.\*\:data-\[slot\=select-value\]\:flex > *)[data-slot="select-value"] {
  display: flex;
}

:is(.\*\:data-\[slot\=select-value\]\:items-center > *)[data-slot="select-value"] {
  align-items: center;
}

:is(.\*\:data-\[slot\=select-value\]\:gap-1\.5 > *)[data-slot="select-value"] {
  gap: calc(var(--spacing) * 1.5);
}

.data-open\:animate-in:where([data-open]:not([data-open="false"])) {
  animation: enter var(--tw-animation-duration, var(--tw-duration, .15s))var(--tw-ease, ease)var(--tw-animation-delay, 0s)var(--tw-animation-iteration-count, 1)var(--tw-animation-direction, normal)var(--tw-animation-fill-mode, none);
}

.data-open\:fade-in-0:where([data-open]:not([data-open="false"])) {
  --tw-enter-opacity: 0;
}

.data-open\:zoom-in-95:where([data-open]:not([data-open="false"])) {
  --tw-enter-scale: .95;
}

.\[\&_svg\]\:pointer-events-none svg {
  pointer-events: none;
}

.\[\&_svg\]\:shrink-0 svg {
  flex-shrink: 0;
}

.\[\&_svg\:not\(\[class\*\=\'size-\'\]\)\]\:size-4 svg:not([class*="size-"]) {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

:is(.\*\:\[span\]\:last\:flex > *):is(span):last-child {
  display: flex;
}

:is(.\*\:\[span\]\:last\:items-center > *):is(span):last-child {
  align-items: center;
}

:is(.\*\:\[span\]\:last\:gap-2 > *):is(span):last-child {
  gap: calc(var(--spacing) * 2);
}
```

> **Broken references:** `--anchor-width`, `--available-height`, `--transform-origin`, `--tw-border-style`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectLabel,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select"

const items = [
  { label: "Select a fruit", value: null },
  { label: "Apple", value: "apple" },
  { label: "Banana", value: "banana" },
  { label: "Blueberry", value: "blueberry" },
  { label: "Grapes", value: "grapes" },
  { label: "Pineapple", value: "pineapple" },
]

export function SelectDemo() {
  return (
    <Select items={items}>
      <SelectTrigger className="w-full max-w-48">
        <SelectValue />
      </SelectTrigger>
      <SelectContent>
        <SelectGroup>
          <SelectLabel>Fruits</SelectLabel>
          {items.map((item) => (
            <SelectItem key={item.value} value={item.value}>
              {item.label}
            </SelectItem>
          ))}
        </SelectGroup>
      </SelectContent>
    </Select>
  )
}
```

## Open

_variant: default · state: open_

```html
<div data-scene style="position:relative;width:497px;height:318px;overflow:hidden;transform:translateZ(0)">
  <div style="position:absolute;left:0px;top:0px;width:1280px;height:720px;transform:translateZ(0)"><div data-slot="preview" class="preview relative flex min-h-72 w-[768px] justify-center p-10 items-center"><button type="button" data-placeholder tabindex="0" id="base-ui-_r_0_" role="combobox" aria-expanded="true" aria-haspopup="listbox" data-slot="select-trigger" data-size="default" class="flex items-center justify-between gap-1.5 rounded-lg border border-input bg-transparent py-2 pr-2 pl-2.5 text-sm whitespace-nowrap transition-colors outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 disabled:cursor-not-allowed disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 data-placeholder:text-muted-foreground data-[size=default]:h-8 data-[size=sm]:h-7 data-[size=sm]:rounded-[min(var(--radius-md),10px)] *:data-[slot=select-value]:line-clamp-1 *:data-[slot=select-value]:flex *:data-[slot=select-value]:items-center *:data-[slot=select-value]:gap-1.5 dark:bg-input/30 dark:hover:bg-input/50 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 w-full max-w-48" data-popup-open data-pressed data-popup-side="bottom" aria-controls="base-ui-_r_0_-list"><span data-placeholder data-slot="select-value" class="flex flex-1 text-left">Select a fruit</span><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down pointer-events-none size-4 text-muted-foreground" aria-hidden="true" data-popup-open><path d="m6 9 6 6 6-6"></path>▼</svg></button><span aria-owns="_r_4_" style="clip-path: inset(50%); position: fixed; top: 0px; left: 0px;"></span><input id="base-ui-_r_0_-hidden-input" tabindex="-1" aria-hidden="true" value style="clip-path: inset(50%); overflow: hidden; white-space: nowrap; border: 0px; padding: 0px; width: 1px; height: 1px; margin: -1px; position: fixed; top: 0px; left: 0px;" /></div><div id="_r_4_" data-base-ui-portal><div role="presentation" style="position: fixed; inset: 0px; user-select: none; clip-path: polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%, 0% 0%, 288px 128px, 288px 160px, 480px 160px, 480px 128px, 288px 128px);"></div><div data-open data-side="none" data-align="center" role="presentation" class="isolate z-50" style="position: fixed; --available-width: 1270px; --available-height: 551px; --anchor-width: 192px; --anchor-height: 32px; --transform-origin: 96px -4px; left: 289px; height: 200px; max-height: none; margin-top: 10px; margin-bottom: 10px; top: 92px;"><div data-open data-side="none" data-align="center" tabindex="-1" data-base-ui-focusable role="presentation" class="relative isolate z-50 max-h-(--available-height) w-(--anchor-width) min-w-36 origin-(--transform-origin) overflow-x-hidden overflow-y-auto rounded-lg bg-popover text-popover-foreground shadow-md ring-1 ring-foreground/10 duration-100 data-[align-trigger=true]:animate-none data-[side=bottom]:slide-in-from-top-2 data-[side=inline-end]:slide-in-from-left-2 data-[side=inline-start]:slide-in-from-right-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 data-open:animate-in data-open:fade-in-0 data-open:zoom-in-95 data-closed:animate-out data-closed:fade-out-0 data-closed:zoom-out-95" data-slot="select-content" data-align-trigger="true" style="height: 100%; --transform-origin: 50% 21%;"><div id="base-ui-_r_0_-list" role="listbox" class="base-ui-disable-scrollbar" style="position: relative; max-height: 100%; overflow: hidden auto;"><div role="group" data-slot="select-group" class="scroll-my-1 p-1" aria-labelledby="base-ui-_r_5_"><div id="base-ui-_r_5_" aria-hidden="true" data-slot="select-label" class="px-1.5 py-1 text-xs text-muted-foreground">Fruits</div><div data-selected role="option" aria-selected="true" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Select a fruit</div><span class="pointer-events-none absolute right-2 flex size-4 items-center justify-center" data-selected aria-hidden="true"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-check pointer-events-none" aria-hidden="true"><path d="M20 6 9 17l-5-5"></path></svg></span></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Apple</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Banana</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Blueberry</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Grapes</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Pineapple</div></div></div></div></div></div></div></div>
</div>
```

```css
:root {
  --background: #0d0d0d;
  --foreground: #f5f5f5;
  --card: #171717;
  --card-foreground: #f5f5f5;
  --popover: #171717;
  --popover-foreground: #f5f5f5;
  --primary: #2e6b5e;
  --primary-foreground: #ffffff;
  --secondary: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --secondary-foreground: #f5f5f5;
  --muted: #262626;
  --muted-foreground: #a1a1a1;
  --accent: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --accent-foreground: #f5f5f5;
  --destructive: var(--color-semantic-destructive, #b94642);
  --border: #303030;
  --input: #303030;
  --ring: #2e6b5e;
  --chart-1: var(--color-neutral-300, #d4d4d4);
  --chart-2: #737373;
  --chart-3: var(--color-neutral-600, #525252);
  --chart-4: var(--color-neutral-700, #404040);
  --chart-5: var(--color-semantic-muted, #262626);
  --radius: var(--radius-lg, 16px);
  --sidebar: var(--color-neutral-50, #fafafa);
  --sidebar-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-primary: var(--color-semantic-primary, #2e6b5e);
  --sidebar-primary-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-accent: var(--color-neutral-100, #f3f3f3);
  --sidebar-accent-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-border: var(--color-semantic-border, #303030);
  --sidebar-ring: var(--color-semantic-primary, #2e6b5e);
  --font-sans: "Archivo", ui-sans-serif, system-ui, sans-serif;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+460-52F, U+1C80-1C8A, U+20B4, U+2DE0-2DFF, U+A640-A69F, U+FE2E-FE2F;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-wght-normal.woff2") format("woff2-variations"); unicode-range: U+301, U+400-45F, U+490-491, U+4B0-4B1, U+2116;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-vietnamese-wght-normal.woff2") format("woff2-variations"); unicode-range: U+102-103, U+110-111, U+128-129, U+168-169, U+1A0-1A1, U+1AF-1B0, U+300-301, U+303-304, U+308-309, U+323, U+329, U+1EA0-1EF9, U+20AB;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+100-2BA, U+2BD-2C5, U+2C7-2CC, U+2CE-2D7, U+2DD-2FF, U+304, U+308, U+329, U+1D00-1DBF, U+1E00-1E9F, U+1EF2-1EFF, U+2020, U+20A0-20AB, U+20AD-20C0, U+2113, U+2C60-2C7F, U+A720-A7FF;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-wght-normal.woff2") format("woff2-variations"); unicode-range: U+0-FF, U+131, U+152-153, U+2BB-2BC, U+2C6, U+2DA, U+2DC, U+304, U+308, U+329, U+2000-206F, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+FEFF, U+FFFD;
}

:root,
:host {
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  --color-red-50: oklch(97.1% .013 17.38);
  --color-red-300: oklch(80.8% .114 19.571);
  --color-red-500: oklch(63.7% .237 25.331);
  --color-red-700: oklch(50.5% .213 27.518);
  --color-red-950: oklch(25.8% .092 26.042);
  --color-orange-100: oklch(95.4% .038 75.164);
  --color-orange-700: oklch(55.3% .195 38.402);
  --color-orange-800: oklch(47% .157 37.304);
  --color-amber-50: oklch(98.7% .022 95.277);
  --color-amber-200: oklch(92.4% .12 95.746);
  --color-amber-900: oklch(41.4% .112 45.904);
  --color-amber-950: oklch(27.9% .077 45.635);
  --color-green-50: oklch(98.2% .018 155.826);
  --color-green-300: oklch(87.1% .15 154.449);
  --color-green-500: oklch(72.3% .219 149.579);
  --color-green-600: oklch(62.7% .194 149.214);
  --color-green-700: oklch(52.7% .154 150.069);
  --color-green-800: oklch(44.8% .119 151.328);
  --color-green-950: oklch(26.6% .065 152.934);
  --color-sky-50: oklch(97.7% .013 236.62);
  --color-sky-300: oklch(82.8% .111 230.318);
  --color-sky-700: oklch(50% .134 242.749);
  --color-sky-950: oklch(29.3% .066 243.157);
  --color-blue-50: oklch(97% .014 254.604);
  --color-blue-300: oklch(80.9% .105 251.813);
  --color-blue-500: oklch(62.3% .214 259.815);
  --color-blue-600: oklch(54.6% .245 262.881);
  --color-blue-700: oklch(48.8% .243 264.376);
  --color-blue-950: oklch(28.2% .091 267.935);
  --color-purple-50: oklch(97.7% .014 308.299);
  --color-purple-300: oklch(82.7% .119 306.383);
  --color-purple-700: oklch(49.6% .265 301.924);
  --color-purple-950: oklch(29.1% .149 302.717);
  --color-black: #000;
  --color-white: #fff;
  --spacing: .25rem;
  --container-xs: 20rem;
  --container-sm: 24rem;
  --container-md: 28rem;
  --container-lg: 32rem;
  --container-xl: 36rem;
  --text-xs: .75rem;
  --text-xs--line-height: calc(1 / .75);
  --text-sm: .875rem;
  --text-sm--line-height: calc(1.25 / .875);
  --text-base: 1rem;
  --text-base--line-height: calc(1.5 / 1);
  --text-lg: 1.125rem;
  --text-lg--line-height: calc(1.75 / 1.125);
  --text-xl: 1.25rem;
  --text-xl--line-height: calc(1.75 / 1.25);
  --text-2xl: 1.5rem;
  --text-2xl--line-height: calc(2 / 1.5);
  --text-3xl: 1.875rem;
  --text-3xl--line-height: calc(2.25 / 1.875);
  --text-4xl: 2.25rem;
  --text-4xl--line-height: calc(2.5 / 2.25);
  --font-weight-light: 300;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-weight-extrabold: 800;
  --tracking-tight: -.025em;
  --tracking-widest: .1em;
  --leading-tight: 1.25;
  --leading-snug: 1.375;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
  --ease-in-out: cubic-bezier(.4, 0, .2, 1);
  --animate-spin: spin 1s linear infinite;
  --animate-pulse: pulse 2s cubic-bezier(.4, 0, .6, 1) infinite;
  --blur-xs: 4px;
  --aspect-video: 16 / 9;
  --default-transition-duration: .15s;
  --default-transition-timing-function: cubic-bezier(.4, 0, .2, 1);
  --default-font-family: var(--font-sans);
  --default-mono-font-family: var(--font-mono);
  --color-border: var(--border);
  --color-popover: var(--popover);
}

@property --tw-animation-delay {
  syntax: "*"; inherits: false; initial-value: 0s;
}

@property --tw-animation-direction {
  syntax: "*"; inherits: false; initial-value: normal;
}

@property --tw-animation-duration {
  syntax: "*"; inherits: false;
}

@property --tw-animation-fill-mode {
  syntax: "*"; inherits: false; initial-value: none;
}

@property --tw-animation-iteration-count {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --scroll-fade-t {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-b {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-s {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-e {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-mask {
  syntax: "*"; inherits: false;
}

@property --shimmer-angle {
  syntax: "<angle>"; inherits: true; initial-value: 20deg;
}

@property --shimmer-image {
  syntax: "*"; inherits: false;
}

@property --shimmer-text-fill {
  syntax: "*"; inherits: false;
}

@property --tw-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-z {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-scale-x {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-y {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-z {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-rotate-x {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-y {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-z {
  syntax: "*"; inherits: false;
}

@property --tw-skew-x {
  syntax: "*"; inherits: false;
}

@property --tw-skew-y {
  syntax: "*"; inherits: false;
}

@property --tw-scroll-snap-strictness {
  syntax: "*"; inherits: false; initial-value: proximity;
}

@property --tw-space-y-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-space-x-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-border-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-leading {
  syntax: "*"; inherits: false;
}

@property --tw-font-weight {
  syntax: "*"; inherits: false;
}

@property --tw-tracking {
  syntax: "*"; inherits: false;
}

@property --tw-ordinal {
  syntax: "*"; inherits: false;
}

@property --tw-slashed-zero {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-figure {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-spacing {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-fraction {
  syntax: "*"; inherits: false;
}

@property --tw-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-inset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-ring-inset {
  syntax: "*"; inherits: false;
}

@property --tw-ring-offset-width {
  syntax: "<length>"; inherits: false; initial-value: 0;
}

@property --tw-ring-offset-color {
  syntax: "*"; inherits: false; initial-value: #fff;
}

@property --tw-ring-offset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-outline-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-blur {
  syntax: "*"; inherits: false;
}

@property --tw-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-invert {
  syntax: "*"; inherits: false;
}

@property --tw-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-sepia {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-drop-shadow-size {
  syntax: "*"; inherits: false;
}

@property --tw-duration {
  syntax: "*"; inherits: false;
}

@property --tw-ease {
  syntax: "*"; inherits: false;
}

@property --tw-content {
  syntax: "*"; inherits: false; initial-value: "";
}

@property --tw-scrollbar-thumb {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-scrollbar-track {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-backdrop-blur {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-invert {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-sepia {
  syntax: "*"; inherits: false;
}

*,
::after,
::before,
::backdrop {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

::file-selector-button {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

html,
:host {
  text-size-adjust: 100%;
  tab-size: 4;
  line-height: 1.5;
  font-family: var(--default-font-family, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", "Noto Sans", Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji");
  font-feature-settings: var(--default-font-feature-settings, normal);
  font-variation-settings: var(--default-font-variation-settings, normal);
  -webkit-tap-highlight-color: transparent;
}

hr {
  height: 0px;
  color: inherit;
  border-top-width: 1px;
}

abbr:where([title]) {
  text-decoration: underline dotted;
}

h1,
h2,
h3,
h4,
h5,
h6 {
  font-size: inherit;
  font-weight: inherit;
}

a {
  color: inherit;
  text-decoration: inherit;
}

b,
strong {
  font-weight: bolder;
}

code,
kbd,
samp,
pre {
  font-family: var(--default-mono-font-family, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace);
  font-feature-settings: var(--default-mono-font-feature-settings, normal);
  font-variation-settings: var(--default-mono-font-variation-settings, normal);
  font-size: 1em;
}

small {
  font-size: 80%;
}

sub,
sup {
  vertical-align: baseline;
  font-size: 75%;
  line-height: 0;
  position: relative;
}

sub {
  bottom: -0.25em;
}

sup {
  top: -0.5em;
}

table {
  text-indent: 0px;
  border-color: inherit;
  border-collapse: collapse;
}

progress {
  vertical-align: baseline;
}

summary {
  display: list-item;
}

ol,
ul,
menu {
  list-style: none;
}

img,
svg,
video,
canvas,
audio,
iframe,
embed,
object {
  vertical-align: middle;
  display: block;
}

img,
video {
  max-width: 100%;
  height: auto;
}

button,
input,
select,
optgroup,
textarea {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

::file-selector-button {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

:where(select:is([multiple], [size])) optgroup {
  font-weight: bolder;
}

:where(select:is([multiple], [size])) optgroup option {
  padding-inline-start: 20px;
}

::file-selector-button {
  margin-inline-end: 4px;
}

::placeholder {
  opacity: 1;
}

@supports (not ((-webkit-appearance: -apple-pay-button))) or (contain-intrinsic-size: 1px) {
  ::placeholder {
    color: currentcolor;
  }

  @supports (color: color-mix(in lab, red, red)) {
    ::placeholder {
      color: color-mix(currentcolor, transparent);
    }
  }
}

textarea {
  resize: vertical;
}

::-webkit-search-decoration {
  appearance: none;
}

::-webkit-date-and-time-value {
  min-height: 1lh;
  text-align: inherit;
}

::-webkit-datetime-edit {
  display: inline-flex;
}

::-webkit-datetime-edit-fields-wrapper {
  padding: 0px;
}

::-webkit-datetime-edit {
  padding-block: 0px;
}

::-webkit-datetime-edit-year-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-month-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-day-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-hour-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-minute-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-second-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-millisecond-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-meridiem-field {
  padding-block: 0px;
}

::-webkit-calendar-picker-indicator {
  line-height: 1;
}

button,
input:where([type="button"], [type="reset"], [type="submit"]) {
  appearance: button;
}

::file-selector-button {
  appearance: button;
}

::-webkit-inner-spin-button {
  height: auto;
}

::-webkit-outer-spin-button {
  height: auto;
}

[hidden]:where(:not([hidden="until-found"])) {
  display: none !important;
}

* {
  border-color: var(--border);
  outline-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  * {
    outline-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

body {
  color: var(--foreground);
}

html {
  font-family: var(--font-sans);
}

body {
  font-family: var(--font-sans);
}

:root {
  --spacing: 0.25rem;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --starter-shadow: 0 0 #0000;
  --text-xs: 0.774rem;
  --text-sm: 0.903rem;
  --text-base: 1.032rem;
  --st-brand: #2e6b5e;
  --st-brand-fg: #ffffff;
  --st-stroke: 0px;
}

[data-slot="button"]:is([class~="bg-primary"], [class~="bg-secondary"], [class~="border-border"]),
[data-slot="input"][data-slot],
[data-slot="textarea"][data-slot],
[data-slot="select-trigger"][data-slot] {
  --tw-shadow: var(--starter-shadow);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is([data-slot="button"], [data-slot="input"], [data-slot="select-trigger"], [data-slot="native-select"], [data-slot="badge"], [data-slot="input-group"], [data-slot="toggle"], [data-slot="toggle-group"], [data-slot="toggle-group-item"], [data-slot="tabs-list"], [data-slot="tabs-trigger"], [data-slot="pagination-link"], [data-slot="menubar"], [data-slot="kbd"]):not([data-slot="button-group"] > *):not([data-slot="input-group"] *) {
  border-radius: 999px;
}

[data-slot="card"] {
  border-radius: 24px !important;
  background: color-mix(in oklab, var(--foreground) 3%, var(--background)) !important;
  box-shadow: none !important;
}

@keyframes enter {
  0% { opacity: var(--tw-enter-opacity, 1); transform: translate3d(var(--tw-enter-translate-x, 0),var(--tw-enter-translate-y, 0),0)scale3d(var(--tw-enter-scale, 1),var(--tw-enter-scale, 1),var(--tw-enter-scale, 1))rotate(var(--tw-enter-rotate, 0)); filter: blur(var(--tw-enter-blur, 0)); }
}

.base-ui-disable-scrollbar {
  scrollbar-width: none;
}

.base-ui-disable-scrollbar::-webkit-scrollbar {
  display: none;
}

.pointer-events-none {
  pointer-events: none;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.right-2 {
  right: calc(var(--spacing) * 2);
}

.bottom-0 {
  bottom: 0px;
}

.isolate {
  isolation: isolate;
}

.z-10 {
  z-index: 10;
}

.z-50 {
  z-index: 50;
}

.-mx-1 {
  margin-inline: calc(var(--spacing) * -1);
}

.my-1 {
  margin-block: var(--spacing);
}

.flex {
  display: flex;
}

.size-4 {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

.w-fit {
  width: fit-content;
}

.h-px {
  height: 1px;
}

.max-h-\(--available-height\) {
  max-height: var(--available-height);
}

.min-h-72 {
  min-height: calc(var(--spacing) * 72);
}

.w-\(--anchor-width\) {
  width: var(--anchor-width);
}

.w-\[768px\] {
  width: 768px;
}

.w-full {
  width: 100%;
}

.max-w-48 {
  max-width: calc(var(--spacing) * 48);
}

.max-w-64 {
  max-width: calc(var(--spacing) * 64);
}

.min-w-36 {
  min-width: calc(var(--spacing) * 36);
}

.flex-1 {
  flex: 1 1 0%;
}

.shrink-0 {
  flex-shrink: 0;
}

.origin-\(--transform-origin\) {
  transform-origin: var(--transform-origin);
}

.cursor-default {
  cursor: default;
}

.scroll-my-1 {
  scroll-margin-block: var(--spacing);
}

.items-center {
  align-items: center;
}

.justify-between {
  justify-content: space-between;
}

.justify-center {
  justify-content: center;
}

.gap-1\.5 {
  gap: calc(var(--spacing) * 1.5);
}

.gap-2 {
  gap: calc(var(--spacing) * 2);
}

.overflow-x-hidden {
  overflow-x: hidden;
}

.overflow-y-auto {
  overflow-y: auto;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-input {
  border-color: var(--input);
}

.bg-border {
  background-color: var(--border);
}

.bg-popover {
  background-color: var(--popover);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-1 {
  padding: var(--spacing);
}

.p-10 {
  padding: calc(var(--spacing) * 10);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-1 {
  padding-block: var(--spacing);
}

.py-2 {
  padding-block: calc(var(--spacing) * 2);
}

.pr-2 {
  padding-right: calc(var(--spacing) * 2);
}

.pr-8 {
  padding-right: calc(var(--spacing) * 8);
}

.pl-1\.5 {
  padding-left: calc(var(--spacing) * 1.5);
}

.pl-2\.5 {
  padding-left: calc(var(--spacing) * 2.5);
}

.text-left {
  text-align: left;
}

.text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.text-xs {
  font-size: var(--text-xs);
  line-height: var(--tw-leading, var(--text-xs--line-height));
}

.whitespace-nowrap {
  white-space: nowrap;
}

.text-muted-foreground {
  color: var(--muted-foreground);
}

.text-popover-foreground {
  color: var(--popover-foreground);
}

.shadow-md {
  --tw-shadow: 0 4px 6px -1px var(--tw-shadow-color, #0000001a), 0 2px 4px -2px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-1 {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-foreground\/10 {
  --tw-ring-color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .ring-foreground\/10 {
    --tw-ring-color: color-mix(in oklab, var(--foreground) 10%, transparent);
  }
}

.outline-hidden {
  --tw-outline-style: none;
  outline-style: none;
}

@media (forced-colors: active) {
  .outline-hidden {
    outline-offset: 2px;
    outline: rgba(0, 0, 0, 0) solid 2px;
  }
}

.transition-colors {
  transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.duration-100 {
  --tw-duration: .1s;
  transition-duration: 0.1s;
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.select-none {
  user-select: none;
}

.focus\:bg-accent:focus {
  background-color: var(--accent);
}

.focus\:text-accent-foreground:focus,
:is(.not-data-\[variant\=destructive\]\:focus\:\*\*\:text-accent-foreground:not([data-variant="destructive"]):focus *) {
  color: var(--accent-foreground);
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

.focus-visible\:ring-3:focus-visible {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.focus-visible\:ring-ring\/50:focus-visible {
  --tw-ring-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  .focus-visible\:ring-ring\/50:focus-visible {
    --tw-ring-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

.disabled\:cursor-not-allowed:disabled {
  cursor: not-allowed;
}

.disabled\:opacity-50:disabled {
  opacity: 0.5;
}

.aria-invalid\:border-destructive[aria-invalid="true"] {
  border-color: var(--destructive);
}

.aria-invalid\:ring-3[aria-invalid="true"] {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
  --tw-ring-color: var(--destructive);
}

@supports (color: color-mix(in lab, red, red)) {
  .aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
    --tw-ring-color: color-mix(in oklab, var(--destructive) 20%, transparent);
  }
}

.data-placeholder\:text-muted-foreground[data-placeholder] {
  color: var(--muted-foreground);
}

.data-\[align-trigger\=true\]\:animate-none[data-align-trigger="true"] {
  animation: auto ease 0s 1 normal none running none;
}

.data-\[size\=default\]\:h-8[data-size="default"] {
  height: calc(var(--spacing) * 8);
}

:is(.\*\:data-\[slot\=select-value\]\:line-clamp-1 > *)[data-slot="select-value"] {
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  display: -webkit-box;
  overflow: hidden;
}

:is(.\*\:data-\[slot\=select-value\]\:flex > *)[data-slot="select-value"] {
  display: flex;
}

:is(.\*\:data-\[slot\=select-value\]\:items-center > *)[data-slot="select-value"] {
  align-items: center;
}

:is(.\*\:data-\[slot\=select-value\]\:gap-1\.5 > *)[data-slot="select-value"] {
  gap: calc(var(--spacing) * 1.5);
}

.data-open\:animate-in:where([data-open]:not([data-open="false"])) {
  animation: enter var(--tw-animation-duration, var(--tw-duration, .15s))var(--tw-ease, ease)var(--tw-animation-delay, 0s)var(--tw-animation-iteration-count, 1)var(--tw-animation-direction, normal)var(--tw-animation-fill-mode, none);
}

.data-open\:fade-in-0:where([data-open]:not([data-open="false"])) {
  --tw-enter-opacity: 0;
}

.data-open\:zoom-in-95:where([data-open]:not([data-open="false"])) {
  --tw-enter-scale: .95;
}

.\[\&_svg\]\:pointer-events-none svg {
  pointer-events: none;
}

.\[\&_svg\]\:shrink-0 svg {
  flex-shrink: 0;
}

.\[\&_svg\:not\(\[class\*\=\'size-\'\]\)\]\:size-4 svg:not([class*="size-"]) {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

:is(.\*\:\[span\]\:last\:flex > *):is(span):last-child {
  display: flex;
}

:is(.\*\:\[span\]\:last\:items-center > *):is(span):last-child {
  align-items: center;
}

:is(.\*\:\[span\]\:last\:gap-2 > *):is(span):last-child {
  gap: calc(var(--spacing) * 2);
}
```

> **Broken references:** `--tw-border-style`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectLabel,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select"

const items = [
  { label: "Select a fruit", value: null },
  { label: "Apple", value: "apple" },
  { label: "Banana", value: "banana" },
  { label: "Blueberry", value: "blueberry" },
  { label: "Grapes", value: "grapes" },
  { label: "Pineapple", value: "pineapple" },
]

export function SelectDemo() {
  return (
    <Select items={items}>
      <SelectTrigger className="w-full max-w-48">
        <SelectValue />
      </SelectTrigger>
      <SelectContent>
        <SelectGroup>
          <SelectLabel>Fruits</SelectLabel>
          {items.map((item) => (
            <SelectItem key={item.value} value={item.value}>
              {item.label}
            </SelectItem>
          ))}
        </SelectGroup>
      </SelectContent>
    </Select>
  )
}
```

## Disabled

_variant: default · state: disabled_

```html
<div style="display:flex;width:192px;min-width:min-content;">
  <button type="button" data-disabled data-placeholder tabindex="-1" disabled id="base-ui-_r_0_" role="combobox" aria-expanded="false" aria-haspopup="listbox" data-slot="select-trigger" data-size="default" class="flex items-center justify-between gap-1.5 rounded-lg border border-input bg-transparent py-2 pr-2 pl-2.5 text-sm whitespace-nowrap transition-colors outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 disabled:cursor-not-allowed disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 data-placeholder:text-muted-foreground data-[size=default]:h-8 data-[size=sm]:h-7 data-[size=sm]:rounded-[min(var(--radius-md),10px)] *:data-[slot=select-value]:line-clamp-1 *:data-[slot=select-value]:flex *:data-[slot=select-value]:items-center *:data-[slot=select-value]:gap-1.5 dark:bg-input/30 dark:hover:bg-input/50 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 w-full max-w-48"><span data-placeholder data-slot="select-value" class="flex flex-1 text-left">Select a fruit</span><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down pointer-events-none size-4 text-muted-foreground" aria-hidden="true"><path d="m6 9 6 6 6-6"></path>▼</svg></button>
</div>
```

```css
:root {
  --background: #0d0d0d;
  --foreground: #f5f5f5;
  --card: #171717;
  --card-foreground: #f5f5f5;
  --popover: #171717;
  --popover-foreground: #f5f5f5;
  --primary: #2e6b5e;
  --primary-foreground: #ffffff;
  --secondary: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --secondary-foreground: #f5f5f5;
  --muted: #262626;
  --muted-foreground: #a1a1a1;
  --accent: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --accent-foreground: #f5f5f5;
  --destructive: var(--color-semantic-destructive, #b94642);
  --border: #303030;
  --input: #303030;
  --ring: #2e6b5e;
  --chart-1: var(--color-neutral-300, #d4d4d4);
  --chart-2: #737373;
  --chart-3: var(--color-neutral-600, #525252);
  --chart-4: var(--color-neutral-700, #404040);
  --chart-5: var(--color-semantic-muted, #262626);
  --radius: var(--radius-lg, 16px);
  --sidebar: var(--color-neutral-50, #fafafa);
  --sidebar-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-primary: var(--color-semantic-primary, #2e6b5e);
  --sidebar-primary-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-accent: var(--color-neutral-100, #f3f3f3);
  --sidebar-accent-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-border: var(--color-semantic-border, #303030);
  --sidebar-ring: var(--color-semantic-primary, #2e6b5e);
  --font-sans: "Archivo", ui-sans-serif, system-ui, sans-serif;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+460-52F, U+1C80-1C8A, U+20B4, U+2DE0-2DFF, U+A640-A69F, U+FE2E-FE2F;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-wght-normal.woff2") format("woff2-variations"); unicode-range: U+301, U+400-45F, U+490-491, U+4B0-4B1, U+2116;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-vietnamese-wght-normal.woff2") format("woff2-variations"); unicode-range: U+102-103, U+110-111, U+128-129, U+168-169, U+1A0-1A1, U+1AF-1B0, U+300-301, U+303-304, U+308-309, U+323, U+329, U+1EA0-1EF9, U+20AB;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+100-2BA, U+2BD-2C5, U+2C7-2CC, U+2CE-2D7, U+2DD-2FF, U+304, U+308, U+329, U+1D00-1DBF, U+1E00-1E9F, U+1EF2-1EFF, U+2020, U+20A0-20AB, U+20AD-20C0, U+2113, U+2C60-2C7F, U+A720-A7FF;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-wght-normal.woff2") format("woff2-variations"); unicode-range: U+0-FF, U+131, U+152-153, U+2BB-2BC, U+2C6, U+2DA, U+2DC, U+304, U+308, U+329, U+2000-206F, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+FEFF, U+FFFD;
}

:root,
:host {
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  --color-red-50: oklch(97.1% .013 17.38);
  --color-red-300: oklch(80.8% .114 19.571);
  --color-red-500: oklch(63.7% .237 25.331);
  --color-red-700: oklch(50.5% .213 27.518);
  --color-red-950: oklch(25.8% .092 26.042);
  --color-orange-100: oklch(95.4% .038 75.164);
  --color-orange-700: oklch(55.3% .195 38.402);
  --color-orange-800: oklch(47% .157 37.304);
  --color-amber-50: oklch(98.7% .022 95.277);
  --color-amber-200: oklch(92.4% .12 95.746);
  --color-amber-900: oklch(41.4% .112 45.904);
  --color-amber-950: oklch(27.9% .077 45.635);
  --color-green-50: oklch(98.2% .018 155.826);
  --color-green-300: oklch(87.1% .15 154.449);
  --color-green-500: oklch(72.3% .219 149.579);
  --color-green-600: oklch(62.7% .194 149.214);
  --color-green-700: oklch(52.7% .154 150.069);
  --color-green-800: oklch(44.8% .119 151.328);
  --color-green-950: oklch(26.6% .065 152.934);
  --color-sky-50: oklch(97.7% .013 236.62);
  --color-sky-300: oklch(82.8% .111 230.318);
  --color-sky-700: oklch(50% .134 242.749);
  --color-sky-950: oklch(29.3% .066 243.157);
  --color-blue-50: oklch(97% .014 254.604);
  --color-blue-300: oklch(80.9% .105 251.813);
  --color-blue-500: oklch(62.3% .214 259.815);
  --color-blue-600: oklch(54.6% .245 262.881);
  --color-blue-700: oklch(48.8% .243 264.376);
  --color-blue-950: oklch(28.2% .091 267.935);
  --color-purple-50: oklch(97.7% .014 308.299);
  --color-purple-300: oklch(82.7% .119 306.383);
  --color-purple-700: oklch(49.6% .265 301.924);
  --color-purple-950: oklch(29.1% .149 302.717);
  --color-black: #000;
  --color-white: #fff;
  --spacing: .25rem;
  --container-xs: 20rem;
  --container-sm: 24rem;
  --container-md: 28rem;
  --container-lg: 32rem;
  --container-xl: 36rem;
  --text-xs: .75rem;
  --text-xs--line-height: calc(1 / .75);
  --text-sm: .875rem;
  --text-sm--line-height: calc(1.25 / .875);
  --text-base: 1rem;
  --text-base--line-height: calc(1.5 / 1);
  --text-lg: 1.125rem;
  --text-lg--line-height: calc(1.75 / 1.125);
  --text-xl: 1.25rem;
  --text-xl--line-height: calc(1.75 / 1.25);
  --text-2xl: 1.5rem;
  --text-2xl--line-height: calc(2 / 1.5);
  --text-3xl: 1.875rem;
  --text-3xl--line-height: calc(2.25 / 1.875);
  --text-4xl: 2.25rem;
  --text-4xl--line-height: calc(2.5 / 2.25);
  --font-weight-light: 300;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-weight-extrabold: 800;
  --tracking-tight: -.025em;
  --tracking-widest: .1em;
  --leading-tight: 1.25;
  --leading-snug: 1.375;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
  --ease-in-out: cubic-bezier(.4, 0, .2, 1);
  --animate-spin: spin 1s linear infinite;
  --animate-pulse: pulse 2s cubic-bezier(.4, 0, .6, 1) infinite;
  --blur-xs: 4px;
  --aspect-video: 16 / 9;
  --default-transition-duration: .15s;
  --default-transition-timing-function: cubic-bezier(.4, 0, .2, 1);
  --default-font-family: var(--font-sans);
  --default-mono-font-family: var(--font-mono);
  --color-border: var(--border);
  --color-popover: var(--popover);
}

@property --tw-animation-delay {
  syntax: "*"; inherits: false; initial-value: 0s;
}

@property --tw-animation-direction {
  syntax: "*"; inherits: false; initial-value: normal;
}

@property --tw-animation-duration {
  syntax: "*"; inherits: false;
}

@property --tw-animation-fill-mode {
  syntax: "*"; inherits: false; initial-value: none;
}

@property --tw-animation-iteration-count {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --scroll-fade-t {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-b {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-s {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-e {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-mask {
  syntax: "*"; inherits: false;
}

@property --shimmer-angle {
  syntax: "<angle>"; inherits: true; initial-value: 20deg;
}

@property --shimmer-image {
  syntax: "*"; inherits: false;
}

@property --shimmer-text-fill {
  syntax: "*"; inherits: false;
}

@property --tw-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-z {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-scale-x {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-y {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-z {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-rotate-x {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-y {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-z {
  syntax: "*"; inherits: false;
}

@property --tw-skew-x {
  syntax: "*"; inherits: false;
}

@property --tw-skew-y {
  syntax: "*"; inherits: false;
}

@property --tw-scroll-snap-strictness {
  syntax: "*"; inherits: false; initial-value: proximity;
}

@property --tw-space-y-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-space-x-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-border-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-leading {
  syntax: "*"; inherits: false;
}

@property --tw-font-weight {
  syntax: "*"; inherits: false;
}

@property --tw-tracking {
  syntax: "*"; inherits: false;
}

@property --tw-ordinal {
  syntax: "*"; inherits: false;
}

@property --tw-slashed-zero {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-figure {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-spacing {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-fraction {
  syntax: "*"; inherits: false;
}

@property --tw-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-inset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-ring-inset {
  syntax: "*"; inherits: false;
}

@property --tw-ring-offset-width {
  syntax: "<length>"; inherits: false; initial-value: 0;
}

@property --tw-ring-offset-color {
  syntax: "*"; inherits: false; initial-value: #fff;
}

@property --tw-ring-offset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-outline-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-blur {
  syntax: "*"; inherits: false;
}

@property --tw-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-invert {
  syntax: "*"; inherits: false;
}

@property --tw-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-sepia {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-drop-shadow-size {
  syntax: "*"; inherits: false;
}

@property --tw-duration {
  syntax: "*"; inherits: false;
}

@property --tw-ease {
  syntax: "*"; inherits: false;
}

@property --tw-content {
  syntax: "*"; inherits: false; initial-value: "";
}

@property --tw-scrollbar-thumb {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-scrollbar-track {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-backdrop-blur {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-invert {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-sepia {
  syntax: "*"; inherits: false;
}

*,
::after,
::before,
::backdrop {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

::file-selector-button {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

html,
:host {
  text-size-adjust: 100%;
  tab-size: 4;
  line-height: 1.5;
  font-family: var(--default-font-family, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", "Noto Sans", Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji");
  font-feature-settings: var(--default-font-feature-settings, normal);
  font-variation-settings: var(--default-font-variation-settings, normal);
  -webkit-tap-highlight-color: transparent;
}

hr {
  height: 0px;
  color: inherit;
  border-top-width: 1px;
}

abbr:where([title]) {
  text-decoration: underline dotted;
}

h1,
h2,
h3,
h4,
h5,
h6 {
  font-size: inherit;
  font-weight: inherit;
}

a {
  color: inherit;
  text-decoration: inherit;
}

b,
strong {
  font-weight: bolder;
}

code,
kbd,
samp,
pre {
  font-family: var(--default-mono-font-family, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace);
  font-feature-settings: var(--default-mono-font-feature-settings, normal);
  font-variation-settings: var(--default-mono-font-variation-settings, normal);
  font-size: 1em;
}

small {
  font-size: 80%;
}

sub,
sup {
  vertical-align: baseline;
  font-size: 75%;
  line-height: 0;
  position: relative;
}

sub {
  bottom: -0.25em;
}

sup {
  top: -0.5em;
}

table {
  text-indent: 0px;
  border-color: inherit;
  border-collapse: collapse;
}

progress {
  vertical-align: baseline;
}

summary {
  display: list-item;
}

ol,
ul,
menu {
  list-style: none;
}

img,
svg,
video,
canvas,
audio,
iframe,
embed,
object {
  vertical-align: middle;
  display: block;
}

img,
video {
  max-width: 100%;
  height: auto;
}

button,
input,
select,
optgroup,
textarea {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

::file-selector-button {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

:where(select:is([multiple], [size])) optgroup {
  font-weight: bolder;
}

:where(select:is([multiple], [size])) optgroup option {
  padding-inline-start: 20px;
}

::file-selector-button {
  margin-inline-end: 4px;
}

::placeholder {
  opacity: 1;
}

@supports (not ((-webkit-appearance: -apple-pay-button))) or (contain-intrinsic-size: 1px) {
  ::placeholder {
    color: currentcolor;
  }

  @supports (color: color-mix(in lab, red, red)) {
    ::placeholder {
      color: color-mix(currentcolor, transparent);
    }
  }
}

textarea {
  resize: vertical;
}

::-webkit-search-decoration {
  appearance: none;
}

::-webkit-date-and-time-value {
  min-height: 1lh;
  text-align: inherit;
}

::-webkit-datetime-edit {
  display: inline-flex;
}

::-webkit-datetime-edit-fields-wrapper {
  padding: 0px;
}

::-webkit-datetime-edit {
  padding-block: 0px;
}

::-webkit-datetime-edit-year-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-month-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-day-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-hour-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-minute-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-second-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-millisecond-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-meridiem-field {
  padding-block: 0px;
}

::-webkit-calendar-picker-indicator {
  line-height: 1;
}

button,
input:where([type="button"], [type="reset"], [type="submit"]) {
  appearance: button;
}

::file-selector-button {
  appearance: button;
}

::-webkit-inner-spin-button {
  height: auto;
}

::-webkit-outer-spin-button {
  height: auto;
}

[hidden]:where(:not([hidden="until-found"])) {
  display: none !important;
}

* {
  border-color: var(--border);
  outline-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  * {
    outline-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

body {
  color: var(--foreground);
}

html {
  font-family: var(--font-sans);
}

body {
  font-family: var(--font-sans);
}

:root {
  --spacing: 0.25rem;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --starter-shadow: 0 0 #0000;
  --text-xs: 0.774rem;
  --text-sm: 0.903rem;
  --text-base: 1.032rem;
  --st-brand: #2e6b5e;
  --st-brand-fg: #ffffff;
  --st-stroke: 0px;
}

[data-slot="button"]:is([class~="bg-primary"], [class~="bg-secondary"], [class~="border-border"]),
[data-slot="input"][data-slot],
[data-slot="textarea"][data-slot],
[data-slot="select-trigger"][data-slot] {
  --tw-shadow: var(--starter-shadow);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is([data-slot="button"], [data-slot="input"], [data-slot="select-trigger"], [data-slot="native-select"], [data-slot="badge"], [data-slot="input-group"], [data-slot="toggle"], [data-slot="toggle-group"], [data-slot="toggle-group-item"], [data-slot="tabs-list"], [data-slot="tabs-trigger"], [data-slot="pagination-link"], [data-slot="menubar"], [data-slot="kbd"]):not([data-slot="button-group"] > *):not([data-slot="input-group"] *) {
  border-radius: 999px;
}

[data-slot="card"] {
  border-radius: 24px !important;
  background: color-mix(in oklab, var(--foreground) 3%, var(--background)) !important;
  box-shadow: none !important;
}

@keyframes enter {
  0% { opacity: var(--tw-enter-opacity, 1); transform: translate3d(var(--tw-enter-translate-x, 0),var(--tw-enter-translate-y, 0),0)scale3d(var(--tw-enter-scale, 1),var(--tw-enter-scale, 1),var(--tw-enter-scale, 1))rotate(var(--tw-enter-rotate, 0)); filter: blur(var(--tw-enter-blur, 0)); }
}

.base-ui-disable-scrollbar {
  scrollbar-width: none;
}

.base-ui-disable-scrollbar::-webkit-scrollbar {
  display: none;
}

.pointer-events-none {
  pointer-events: none;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.right-2 {
  right: calc(var(--spacing) * 2);
}

.bottom-0 {
  bottom: 0px;
}

.isolate {
  isolation: isolate;
}

.z-10 {
  z-index: 10;
}

.z-50 {
  z-index: 50;
}

.-mx-1 {
  margin-inline: calc(var(--spacing) * -1);
}

.my-1 {
  margin-block: var(--spacing);
}

.flex {
  display: flex;
}

.size-4 {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

.w-fit {
  width: fit-content;
}

.h-px {
  height: 1px;
}

.max-h-\(--available-height\) {
  max-height: var(--available-height);
}

.min-h-72 {
  min-height: calc(var(--spacing) * 72);
}

.w-\(--anchor-width\) {
  width: var(--anchor-width);
}

.w-\[768px\] {
  width: 768px;
}

.w-full {
  width: 100%;
}

.max-w-48 {
  max-width: calc(var(--spacing) * 48);
}

.max-w-64 {
  max-width: calc(var(--spacing) * 64);
}

.min-w-36 {
  min-width: calc(var(--spacing) * 36);
}

.flex-1 {
  flex: 1 1 0%;
}

.shrink-0 {
  flex-shrink: 0;
}

.origin-\(--transform-origin\) {
  transform-origin: var(--transform-origin);
}

.cursor-default {
  cursor: default;
}

.scroll-my-1 {
  scroll-margin-block: var(--spacing);
}

.items-center {
  align-items: center;
}

.justify-between {
  justify-content: space-between;
}

.justify-center {
  justify-content: center;
}

.gap-1\.5 {
  gap: calc(var(--spacing) * 1.5);
}

.gap-2 {
  gap: calc(var(--spacing) * 2);
}

.overflow-x-hidden {
  overflow-x: hidden;
}

.overflow-y-auto {
  overflow-y: auto;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-input {
  border-color: var(--input);
}

.bg-border {
  background-color: var(--border);
}

.bg-popover {
  background-color: var(--popover);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-1 {
  padding: var(--spacing);
}

.p-10 {
  padding: calc(var(--spacing) * 10);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-1 {
  padding-block: var(--spacing);
}

.py-2 {
  padding-block: calc(var(--spacing) * 2);
}

.pr-2 {
  padding-right: calc(var(--spacing) * 2);
}

.pr-8 {
  padding-right: calc(var(--spacing) * 8);
}

.pl-1\.5 {
  padding-left: calc(var(--spacing) * 1.5);
}

.pl-2\.5 {
  padding-left: calc(var(--spacing) * 2.5);
}

.text-left {
  text-align: left;
}

.text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.text-xs {
  font-size: var(--text-xs);
  line-height: var(--tw-leading, var(--text-xs--line-height));
}

.whitespace-nowrap {
  white-space: nowrap;
}

.text-muted-foreground {
  color: var(--muted-foreground);
}

.text-popover-foreground {
  color: var(--popover-foreground);
}

.shadow-md {
  --tw-shadow: 0 4px 6px -1px var(--tw-shadow-color, #0000001a), 0 2px 4px -2px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-1 {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-foreground\/10 {
  --tw-ring-color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .ring-foreground\/10 {
    --tw-ring-color: color-mix(in oklab, var(--foreground) 10%, transparent);
  }
}

.outline-hidden {
  --tw-outline-style: none;
  outline-style: none;
}

@media (forced-colors: active) {
  .outline-hidden {
    outline-offset: 2px;
    outline: rgba(0, 0, 0, 0) solid 2px;
  }
}

.transition-colors {
  transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.duration-100 {
  --tw-duration: .1s;
  transition-duration: 0.1s;
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.select-none {
  user-select: none;
}

.focus\:bg-accent:focus {
  background-color: var(--accent);
}

.focus\:text-accent-foreground:focus,
:is(.not-data-\[variant\=destructive\]\:focus\:\*\*\:text-accent-foreground:not([data-variant="destructive"]):focus *) {
  color: var(--accent-foreground);
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

.focus-visible\:ring-3:focus-visible {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.focus-visible\:ring-ring\/50:focus-visible {
  --tw-ring-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  .focus-visible\:ring-ring\/50:focus-visible {
    --tw-ring-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

.disabled\:cursor-not-allowed:disabled {
  cursor: not-allowed;
}

.disabled\:opacity-50:disabled {
  opacity: 0.5;
}

.aria-invalid\:border-destructive[aria-invalid="true"] {
  border-color: var(--destructive);
}

.aria-invalid\:ring-3[aria-invalid="true"] {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
  --tw-ring-color: var(--destructive);
}

@supports (color: color-mix(in lab, red, red)) {
  .aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
    --tw-ring-color: color-mix(in oklab, var(--destructive) 20%, transparent);
  }
}

.data-placeholder\:text-muted-foreground[data-placeholder] {
  color: var(--muted-foreground);
}

.data-\[align-trigger\=true\]\:animate-none[data-align-trigger="true"] {
  animation: auto ease 0s 1 normal none running none;
}

.data-\[size\=default\]\:h-8[data-size="default"] {
  height: calc(var(--spacing) * 8);
}

:is(.\*\:data-\[slot\=select-value\]\:line-clamp-1 > *)[data-slot="select-value"] {
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  display: -webkit-box;
  overflow: hidden;
}

:is(.\*\:data-\[slot\=select-value\]\:flex > *)[data-slot="select-value"] {
  display: flex;
}

:is(.\*\:data-\[slot\=select-value\]\:items-center > *)[data-slot="select-value"] {
  align-items: center;
}

:is(.\*\:data-\[slot\=select-value\]\:gap-1\.5 > *)[data-slot="select-value"] {
  gap: calc(var(--spacing) * 1.5);
}

.data-open\:animate-in:where([data-open]:not([data-open="false"])) {
  animation: enter var(--tw-animation-duration, var(--tw-duration, .15s))var(--tw-ease, ease)var(--tw-animation-delay, 0s)var(--tw-animation-iteration-count, 1)var(--tw-animation-direction, normal)var(--tw-animation-fill-mode, none);
}

.data-open\:fade-in-0:where([data-open]:not([data-open="false"])) {
  --tw-enter-opacity: 0;
}

.data-open\:zoom-in-95:where([data-open]:not([data-open="false"])) {
  --tw-enter-scale: .95;
}

.\[\&_svg\]\:pointer-events-none svg {
  pointer-events: none;
}

.\[\&_svg\]\:shrink-0 svg {
  flex-shrink: 0;
}

.\[\&_svg\:not\(\[class\*\=\'size-\'\]\)\]\:size-4 svg:not([class*="size-"]) {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

:is(.\*\:\[span\]\:last\:flex > *):is(span):last-child {
  display: flex;
}

:is(.\*\:\[span\]\:last\:items-center > *):is(span):last-child {
  align-items: center;
}

:is(.\*\:\[span\]\:last\:gap-2 > *):is(span):last-child {
  gap: calc(var(--spacing) * 2);
}
```

> **Broken references:** `--anchor-width`, `--available-height`, `--transform-origin`, `--tw-border-style`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select"

export function SelectDisabled() {
  const items = [
    { label: "Select a fruit", value: null },
    { label: "Apple", value: "apple" },
    { label: "Banana", value: "banana" },
    { label: "Blueberry", value: "blueberry" },
    { label: "Grapes", value: "grapes", disabled: true },
    { label: "Pineapple", value: "pineapple" },
  ]
  return (
    <Select items={items} disabled>
      <SelectTrigger className="w-full max-w-48">
        <SelectValue />
      </SelectTrigger>
      <SelectContent>
        <SelectGroup>
          {items.map((item) => (
            <SelectItem
              key={item.value}
              value={item.value}
              disabled={item.disabled}
            >
              {item.label}
            </SelectItem>
          ))}
        </SelectGroup>
      </SelectContent>
    </Select>
  )
}
```

## Invalid

_variant: default · state: error_

```html
<div style="display:flex;width:192px;min-width:min-content;color:oklch(0.577 0.245 27.325);">
  <button type="button" data-placeholder tabindex="0" id="base-ui-_r_0_" role="combobox" aria-expanded="false" aria-haspopup="listbox" data-slot="select-trigger" data-size="default" aria-invalid="true" class="flex w-fit items-center justify-between gap-1.5 rounded-lg border border-input bg-transparent py-2 pr-2 pl-2.5 text-sm whitespace-nowrap transition-colors outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 disabled:cursor-not-allowed disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 data-placeholder:text-muted-foreground data-[size=default]:h-8 data-[size=sm]:h-7 data-[size=sm]:rounded-[min(var(--radius-md),10px)] *:data-[slot=select-value]:line-clamp-1 *:data-[slot=select-value]:flex *:data-[slot=select-value]:items-center *:data-[slot=select-value]:gap-1.5 dark:bg-input/30 dark:hover:bg-input/50 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4"><span data-placeholder data-slot="select-value" class="flex flex-1 text-left">Select a fruit</span><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down pointer-events-none size-4 text-muted-foreground" aria-hidden="true"><path d="m6 9 6 6 6-6"></path>▼</svg></button>
</div>
```

```css
:root {
  --background: #0d0d0d;
  --foreground: #f5f5f5;
  --card: #171717;
  --card-foreground: #f5f5f5;
  --popover: #171717;
  --popover-foreground: #f5f5f5;
  --primary: #2e6b5e;
  --primary-foreground: #ffffff;
  --secondary: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --secondary-foreground: #f5f5f5;
  --muted: #262626;
  --muted-foreground: #a1a1a1;
  --accent: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --accent-foreground: #f5f5f5;
  --destructive: var(--color-semantic-destructive, #b94642);
  --border: #303030;
  --input: #303030;
  --ring: #2e6b5e;
  --chart-1: var(--color-neutral-300, #d4d4d4);
  --chart-2: #737373;
  --chart-3: var(--color-neutral-600, #525252);
  --chart-4: var(--color-neutral-700, #404040);
  --chart-5: var(--color-semantic-muted, #262626);
  --radius: var(--radius-lg, 16px);
  --sidebar: var(--color-neutral-50, #fafafa);
  --sidebar-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-primary: var(--color-semantic-primary, #2e6b5e);
  --sidebar-primary-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-accent: var(--color-neutral-100, #f3f3f3);
  --sidebar-accent-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-border: var(--color-semantic-border, #303030);
  --sidebar-ring: var(--color-semantic-primary, #2e6b5e);
  --font-sans: "Archivo", ui-sans-serif, system-ui, sans-serif;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+460-52F, U+1C80-1C8A, U+20B4, U+2DE0-2DFF, U+A640-A69F, U+FE2E-FE2F;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-wght-normal.woff2") format("woff2-variations"); unicode-range: U+301, U+400-45F, U+490-491, U+4B0-4B1, U+2116;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-vietnamese-wght-normal.woff2") format("woff2-variations"); unicode-range: U+102-103, U+110-111, U+128-129, U+168-169, U+1A0-1A1, U+1AF-1B0, U+300-301, U+303-304, U+308-309, U+323, U+329, U+1EA0-1EF9, U+20AB;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+100-2BA, U+2BD-2C5, U+2C7-2CC, U+2CE-2D7, U+2DD-2FF, U+304, U+308, U+329, U+1D00-1DBF, U+1E00-1E9F, U+1EF2-1EFF, U+2020, U+20A0-20AB, U+20AD-20C0, U+2113, U+2C60-2C7F, U+A720-A7FF;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-wght-normal.woff2") format("woff2-variations"); unicode-range: U+0-FF, U+131, U+152-153, U+2BB-2BC, U+2C6, U+2DA, U+2DC, U+304, U+308, U+329, U+2000-206F, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+FEFF, U+FFFD;
}

:root,
:host {
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  --color-red-50: oklch(97.1% .013 17.38);
  --color-red-300: oklch(80.8% .114 19.571);
  --color-red-500: oklch(63.7% .237 25.331);
  --color-red-700: oklch(50.5% .213 27.518);
  --color-red-950: oklch(25.8% .092 26.042);
  --color-orange-100: oklch(95.4% .038 75.164);
  --color-orange-700: oklch(55.3% .195 38.402);
  --color-orange-800: oklch(47% .157 37.304);
  --color-amber-50: oklch(98.7% .022 95.277);
  --color-amber-200: oklch(92.4% .12 95.746);
  --color-amber-900: oklch(41.4% .112 45.904);
  --color-amber-950: oklch(27.9% .077 45.635);
  --color-green-50: oklch(98.2% .018 155.826);
  --color-green-300: oklch(87.1% .15 154.449);
  --color-green-500: oklch(72.3% .219 149.579);
  --color-green-600: oklch(62.7% .194 149.214);
  --color-green-700: oklch(52.7% .154 150.069);
  --color-green-800: oklch(44.8% .119 151.328);
  --color-green-950: oklch(26.6% .065 152.934);
  --color-sky-50: oklch(97.7% .013 236.62);
  --color-sky-300: oklch(82.8% .111 230.318);
  --color-sky-700: oklch(50% .134 242.749);
  --color-sky-950: oklch(29.3% .066 243.157);
  --color-blue-50: oklch(97% .014 254.604);
  --color-blue-300: oklch(80.9% .105 251.813);
  --color-blue-500: oklch(62.3% .214 259.815);
  --color-blue-600: oklch(54.6% .245 262.881);
  --color-blue-700: oklch(48.8% .243 264.376);
  --color-blue-950: oklch(28.2% .091 267.935);
  --color-purple-50: oklch(97.7% .014 308.299);
  --color-purple-300: oklch(82.7% .119 306.383);
  --color-purple-700: oklch(49.6% .265 301.924);
  --color-purple-950: oklch(29.1% .149 302.717);
  --color-black: #000;
  --color-white: #fff;
  --spacing: .25rem;
  --container-xs: 20rem;
  --container-sm: 24rem;
  --container-md: 28rem;
  --container-lg: 32rem;
  --container-xl: 36rem;
  --text-xs: .75rem;
  --text-xs--line-height: calc(1 / .75);
  --text-sm: .875rem;
  --text-sm--line-height: calc(1.25 / .875);
  --text-base: 1rem;
  --text-base--line-height: calc(1.5 / 1);
  --text-lg: 1.125rem;
  --text-lg--line-height: calc(1.75 / 1.125);
  --text-xl: 1.25rem;
  --text-xl--line-height: calc(1.75 / 1.25);
  --text-2xl: 1.5rem;
  --text-2xl--line-height: calc(2 / 1.5);
  --text-3xl: 1.875rem;
  --text-3xl--line-height: calc(2.25 / 1.875);
  --text-4xl: 2.25rem;
  --text-4xl--line-height: calc(2.5 / 2.25);
  --font-weight-light: 300;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-weight-extrabold: 800;
  --tracking-tight: -.025em;
  --tracking-widest: .1em;
  --leading-tight: 1.25;
  --leading-snug: 1.375;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
  --ease-in-out: cubic-bezier(.4, 0, .2, 1);
  --animate-spin: spin 1s linear infinite;
  --animate-pulse: pulse 2s cubic-bezier(.4, 0, .6, 1) infinite;
  --blur-xs: 4px;
  --aspect-video: 16 / 9;
  --default-transition-duration: .15s;
  --default-transition-timing-function: cubic-bezier(.4, 0, .2, 1);
  --default-font-family: var(--font-sans);
  --default-mono-font-family: var(--font-mono);
  --color-border: var(--border);
  --color-popover: var(--popover);
}

@property --tw-animation-delay {
  syntax: "*"; inherits: false; initial-value: 0s;
}

@property --tw-animation-direction {
  syntax: "*"; inherits: false; initial-value: normal;
}

@property --tw-animation-duration {
  syntax: "*"; inherits: false;
}

@property --tw-animation-fill-mode {
  syntax: "*"; inherits: false; initial-value: none;
}

@property --tw-animation-iteration-count {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --scroll-fade-t {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-b {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-s {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-e {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-mask {
  syntax: "*"; inherits: false;
}

@property --shimmer-angle {
  syntax: "<angle>"; inherits: true; initial-value: 20deg;
}

@property --shimmer-image {
  syntax: "*"; inherits: false;
}

@property --shimmer-text-fill {
  syntax: "*"; inherits: false;
}

@property --tw-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-z {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-scale-x {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-y {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-z {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-rotate-x {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-y {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-z {
  syntax: "*"; inherits: false;
}

@property --tw-skew-x {
  syntax: "*"; inherits: false;
}

@property --tw-skew-y {
  syntax: "*"; inherits: false;
}

@property --tw-scroll-snap-strictness {
  syntax: "*"; inherits: false; initial-value: proximity;
}

@property --tw-space-y-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-space-x-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-border-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-leading {
  syntax: "*"; inherits: false;
}

@property --tw-font-weight {
  syntax: "*"; inherits: false;
}

@property --tw-tracking {
  syntax: "*"; inherits: false;
}

@property --tw-ordinal {
  syntax: "*"; inherits: false;
}

@property --tw-slashed-zero {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-figure {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-spacing {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-fraction {
  syntax: "*"; inherits: false;
}

@property --tw-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-inset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-ring-inset {
  syntax: "*"; inherits: false;
}

@property --tw-ring-offset-width {
  syntax: "<length>"; inherits: false; initial-value: 0;
}

@property --tw-ring-offset-color {
  syntax: "*"; inherits: false; initial-value: #fff;
}

@property --tw-ring-offset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-outline-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-blur {
  syntax: "*"; inherits: false;
}

@property --tw-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-invert {
  syntax: "*"; inherits: false;
}

@property --tw-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-sepia {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-drop-shadow-size {
  syntax: "*"; inherits: false;
}

@property --tw-duration {
  syntax: "*"; inherits: false;
}

@property --tw-ease {
  syntax: "*"; inherits: false;
}

@property --tw-content {
  syntax: "*"; inherits: false; initial-value: "";
}

@property --tw-scrollbar-thumb {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-scrollbar-track {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-backdrop-blur {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-invert {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-sepia {
  syntax: "*"; inherits: false;
}

*,
::after,
::before,
::backdrop {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

::file-selector-button {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

html,
:host {
  text-size-adjust: 100%;
  tab-size: 4;
  line-height: 1.5;
  font-family: var(--default-font-family, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", "Noto Sans", Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji");
  font-feature-settings: var(--default-font-feature-settings, normal);
  font-variation-settings: var(--default-font-variation-settings, normal);
  -webkit-tap-highlight-color: transparent;
}

hr {
  height: 0px;
  color: inherit;
  border-top-width: 1px;
}

abbr:where([title]) {
  text-decoration: underline dotted;
}

h1,
h2,
h3,
h4,
h5,
h6 {
  font-size: inherit;
  font-weight: inherit;
}

a {
  color: inherit;
  text-decoration: inherit;
}

b,
strong {
  font-weight: bolder;
}

code,
kbd,
samp,
pre {
  font-family: var(--default-mono-font-family, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace);
  font-feature-settings: var(--default-mono-font-feature-settings, normal);
  font-variation-settings: var(--default-mono-font-variation-settings, normal);
  font-size: 1em;
}

small {
  font-size: 80%;
}

sub,
sup {
  vertical-align: baseline;
  font-size: 75%;
  line-height: 0;
  position: relative;
}

sub {
  bottom: -0.25em;
}

sup {
  top: -0.5em;
}

table {
  text-indent: 0px;
  border-color: inherit;
  border-collapse: collapse;
}

progress {
  vertical-align: baseline;
}

summary {
  display: list-item;
}

ol,
ul,
menu {
  list-style: none;
}

img,
svg,
video,
canvas,
audio,
iframe,
embed,
object {
  vertical-align: middle;
  display: block;
}

img,
video {
  max-width: 100%;
  height: auto;
}

button,
input,
select,
optgroup,
textarea {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

::file-selector-button {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

:where(select:is([multiple], [size])) optgroup {
  font-weight: bolder;
}

:where(select:is([multiple], [size])) optgroup option {
  padding-inline-start: 20px;
}

::file-selector-button {
  margin-inline-end: 4px;
}

::placeholder {
  opacity: 1;
}

@supports (not ((-webkit-appearance: -apple-pay-button))) or (contain-intrinsic-size: 1px) {
  ::placeholder {
    color: currentcolor;
  }

  @supports (color: color-mix(in lab, red, red)) {
    ::placeholder {
      color: color-mix(currentcolor, transparent);
    }
  }
}

textarea {
  resize: vertical;
}

::-webkit-search-decoration {
  appearance: none;
}

::-webkit-date-and-time-value {
  min-height: 1lh;
  text-align: inherit;
}

::-webkit-datetime-edit {
  display: inline-flex;
}

::-webkit-datetime-edit-fields-wrapper {
  padding: 0px;
}

::-webkit-datetime-edit {
  padding-block: 0px;
}

::-webkit-datetime-edit-year-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-month-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-day-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-hour-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-minute-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-second-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-millisecond-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-meridiem-field {
  padding-block: 0px;
}

::-webkit-calendar-picker-indicator {
  line-height: 1;
}

button,
input:where([type="button"], [type="reset"], [type="submit"]) {
  appearance: button;
}

::file-selector-button {
  appearance: button;
}

::-webkit-inner-spin-button {
  height: auto;
}

::-webkit-outer-spin-button {
  height: auto;
}

[hidden]:where(:not([hidden="until-found"])) {
  display: none !important;
}

* {
  border-color: var(--border);
  outline-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  * {
    outline-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

body {
  color: var(--foreground);
}

html {
  font-family: var(--font-sans);
}

body {
  font-family: var(--font-sans);
}

:root {
  --spacing: 0.25rem;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --starter-shadow: 0 0 #0000;
  --text-xs: 0.774rem;
  --text-sm: 0.903rem;
  --text-base: 1.032rem;
  --st-brand: #2e6b5e;
  --st-brand-fg: #ffffff;
  --st-stroke: 0px;
}

[data-slot="button"]:is([class~="bg-primary"], [class~="bg-secondary"], [class~="border-border"]),
[data-slot="input"][data-slot],
[data-slot="textarea"][data-slot],
[data-slot="select-trigger"][data-slot] {
  --tw-shadow: var(--starter-shadow);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is([data-slot="button"], [data-slot="input"], [data-slot="select-trigger"], [data-slot="native-select"], [data-slot="badge"], [data-slot="input-group"], [data-slot="toggle"], [data-slot="toggle-group"], [data-slot="toggle-group-item"], [data-slot="tabs-list"], [data-slot="tabs-trigger"], [data-slot="pagination-link"], [data-slot="menubar"], [data-slot="kbd"]):not([data-slot="button-group"] > *):not([data-slot="input-group"] *) {
  border-radius: 999px;
}

[data-slot="card"] {
  border-radius: 24px !important;
  background: color-mix(in oklab, var(--foreground) 3%, var(--background)) !important;
  box-shadow: none !important;
}

@keyframes enter {
  0% { opacity: var(--tw-enter-opacity, 1); transform: translate3d(var(--tw-enter-translate-x, 0),var(--tw-enter-translate-y, 0),0)scale3d(var(--tw-enter-scale, 1),var(--tw-enter-scale, 1),var(--tw-enter-scale, 1))rotate(var(--tw-enter-rotate, 0)); filter: blur(var(--tw-enter-blur, 0)); }
}

.base-ui-disable-scrollbar {
  scrollbar-width: none;
}

.base-ui-disable-scrollbar::-webkit-scrollbar {
  display: none;
}

.pointer-events-none {
  pointer-events: none;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.right-2 {
  right: calc(var(--spacing) * 2);
}

.bottom-0 {
  bottom: 0px;
}

.isolate {
  isolation: isolate;
}

.z-10 {
  z-index: 10;
}

.z-50 {
  z-index: 50;
}

.-mx-1 {
  margin-inline: calc(var(--spacing) * -1);
}

.my-1 {
  margin-block: var(--spacing);
}

.flex {
  display: flex;
}

.size-4 {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

.w-fit {
  width: fit-content;
}

.h-px {
  height: 1px;
}

.max-h-\(--available-height\) {
  max-height: var(--available-height);
}

.min-h-72 {
  min-height: calc(var(--spacing) * 72);
}

.w-\(--anchor-width\) {
  width: var(--anchor-width);
}

.w-\[768px\] {
  width: 768px;
}

.w-full {
  width: 100%;
}

.max-w-48 {
  max-width: calc(var(--spacing) * 48);
}

.max-w-64 {
  max-width: calc(var(--spacing) * 64);
}

.min-w-36 {
  min-width: calc(var(--spacing) * 36);
}

.flex-1 {
  flex: 1 1 0%;
}

.shrink-0 {
  flex-shrink: 0;
}

.origin-\(--transform-origin\) {
  transform-origin: var(--transform-origin);
}

.cursor-default {
  cursor: default;
}

.scroll-my-1 {
  scroll-margin-block: var(--spacing);
}

.items-center {
  align-items: center;
}

.justify-between {
  justify-content: space-between;
}

.justify-center {
  justify-content: center;
}

.gap-1\.5 {
  gap: calc(var(--spacing) * 1.5);
}

.gap-2 {
  gap: calc(var(--spacing) * 2);
}

.overflow-x-hidden {
  overflow-x: hidden;
}

.overflow-y-auto {
  overflow-y: auto;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-input {
  border-color: var(--input);
}

.bg-border {
  background-color: var(--border);
}

.bg-popover {
  background-color: var(--popover);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-1 {
  padding: var(--spacing);
}

.p-10 {
  padding: calc(var(--spacing) * 10);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-1 {
  padding-block: var(--spacing);
}

.py-2 {
  padding-block: calc(var(--spacing) * 2);
}

.pr-2 {
  padding-right: calc(var(--spacing) * 2);
}

.pr-8 {
  padding-right: calc(var(--spacing) * 8);
}

.pl-1\.5 {
  padding-left: calc(var(--spacing) * 1.5);
}

.pl-2\.5 {
  padding-left: calc(var(--spacing) * 2.5);
}

.text-left {
  text-align: left;
}

.text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.text-xs {
  font-size: var(--text-xs);
  line-height: var(--tw-leading, var(--text-xs--line-height));
}

.whitespace-nowrap {
  white-space: nowrap;
}

.text-muted-foreground {
  color: var(--muted-foreground);
}

.text-popover-foreground {
  color: var(--popover-foreground);
}

.shadow-md {
  --tw-shadow: 0 4px 6px -1px var(--tw-shadow-color, #0000001a), 0 2px 4px -2px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-1 {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-foreground\/10 {
  --tw-ring-color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .ring-foreground\/10 {
    --tw-ring-color: color-mix(in oklab, var(--foreground) 10%, transparent);
  }
}

.outline-hidden {
  --tw-outline-style: none;
  outline-style: none;
}

@media (forced-colors: active) {
  .outline-hidden {
    outline-offset: 2px;
    outline: rgba(0, 0, 0, 0) solid 2px;
  }
}

.transition-colors {
  transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.duration-100 {
  --tw-duration: .1s;
  transition-duration: 0.1s;
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.select-none {
  user-select: none;
}

.focus\:bg-accent:focus {
  background-color: var(--accent);
}

.focus\:text-accent-foreground:focus,
:is(.not-data-\[variant\=destructive\]\:focus\:\*\*\:text-accent-foreground:not([data-variant="destructive"]):focus *) {
  color: var(--accent-foreground);
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

.focus-visible\:ring-3:focus-visible {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.focus-visible\:ring-ring\/50:focus-visible {
  --tw-ring-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  .focus-visible\:ring-ring\/50:focus-visible {
    --tw-ring-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

.disabled\:cursor-not-allowed:disabled {
  cursor: not-allowed;
}

.disabled\:opacity-50:disabled {
  opacity: 0.5;
}

.aria-invalid\:border-destructive[aria-invalid="true"] {
  border-color: var(--destructive);
}

.aria-invalid\:ring-3[aria-invalid="true"] {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
  --tw-ring-color: var(--destructive);
}

@supports (color: color-mix(in lab, red, red)) {
  .aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
    --tw-ring-color: color-mix(in oklab, var(--destructive) 20%, transparent);
  }
}

.data-placeholder\:text-muted-foreground[data-placeholder] {
  color: var(--muted-foreground);
}

.data-\[align-trigger\=true\]\:animate-none[data-align-trigger="true"] {
  animation: auto ease 0s 1 normal none running none;
}

.data-\[size\=default\]\:h-8[data-size="default"] {
  height: calc(var(--spacing) * 8);
}

:is(.\*\:data-\[slot\=select-value\]\:line-clamp-1 > *)[data-slot="select-value"] {
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  display: -webkit-box;
  overflow: hidden;
}

:is(.\*\:data-\[slot\=select-value\]\:flex > *)[data-slot="select-value"] {
  display: flex;
}

:is(.\*\:data-\[slot\=select-value\]\:items-center > *)[data-slot="select-value"] {
  align-items: center;
}

:is(.\*\:data-\[slot\=select-value\]\:gap-1\.5 > *)[data-slot="select-value"] {
  gap: calc(var(--spacing) * 1.5);
}

.data-open\:animate-in:where([data-open]:not([data-open="false"])) {
  animation: enter var(--tw-animation-duration, var(--tw-duration, .15s))var(--tw-ease, ease)var(--tw-animation-delay, 0s)var(--tw-animation-iteration-count, 1)var(--tw-animation-direction, normal)var(--tw-animation-fill-mode, none);
}

.data-open\:fade-in-0:where([data-open]:not([data-open="false"])) {
  --tw-enter-opacity: 0;
}

.data-open\:zoom-in-95:where([data-open]:not([data-open="false"])) {
  --tw-enter-scale: .95;
}

.\[\&_svg\]\:pointer-events-none svg {
  pointer-events: none;
}

.\[\&_svg\]\:shrink-0 svg {
  flex-shrink: 0;
}

.\[\&_svg\:not\(\[class\*\=\'size-\'\]\)\]\:size-4 svg:not([class*="size-"]) {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

:is(.\*\:\[span\]\:last\:flex > *):is(span):last-child {
  display: flex;
}

:is(.\*\:\[span\]\:last\:items-center > *):is(span):last-child {
  align-items: center;
}

:is(.\*\:\[span\]\:last\:gap-2 > *):is(span):last-child {
  gap: calc(var(--spacing) * 2);
}
```

> **Broken references:** `--anchor-width`, `--available-height`, `--transform-origin`, `--tw-border-style`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import { Field, FieldError, FieldLabel } from "@/components/ui/field"
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select"

const items = [
  { label: "Select a fruit", value: null },
  { label: "Apple", value: "apple" },
  { label: "Banana", value: "banana" },
  { label: "Blueberry", value: "blueberry" },
]

export function SelectInvalid() {
  return (
    <Field data-invalid className="w-full max-w-48">
      <FieldLabel>Fruit</FieldLabel>
      <Select items={items}>
        <SelectTrigger aria-invalid>
          <SelectValue />
        </SelectTrigger>
        <SelectContent>
          <SelectGroup>
            {items.map((item) => (
              <SelectItem key={item.value} value={item.value}>
                {item.label}
              </SelectItem>
            ))}
          </SelectGroup>
        </SelectContent>
      </Select>
      <FieldError>Please select a fruit.</FieldError>
    </Field>
  )
}
```

## Groups

_variant: groups · state: open_

```html
<div data-scene style="position:relative;width:501px;height:359px;overflow:hidden;transform:translateZ(0)">
  <div style="position:absolute;left:0px;top:0px;width:1280px;height:720px;transform:translateZ(0)"><div data-slot="preview" class="preview relative flex min-h-72 w-[768px] justify-center p-10 items-center"><button type="button" data-placeholder tabindex="0" id="base-ui-_r_0_" role="combobox" aria-expanded="true" aria-haspopup="listbox" data-slot="select-trigger" data-size="default" class="flex items-center justify-between gap-1.5 rounded-lg border border-input bg-transparent py-2 pr-2 pl-2.5 text-sm whitespace-nowrap transition-colors outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 disabled:cursor-not-allowed disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 data-placeholder:text-muted-foreground data-[size=default]:h-8 data-[size=sm]:h-7 data-[size=sm]:rounded-[min(var(--radius-md),10px)] *:data-[slot=select-value]:line-clamp-1 *:data-[slot=select-value]:flex *:data-[slot=select-value]:items-center *:data-[slot=select-value]:gap-1.5 dark:bg-input/30 dark:hover:bg-input/50 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 w-full max-w-48" data-popup-open data-pressed data-popup-side="bottom" aria-controls="base-ui-_r_0_-list"><span data-placeholder data-slot="select-value" class="flex flex-1 text-left">Select a fruit</span><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down pointer-events-none size-4 text-muted-foreground" aria-hidden="true" data-popup-open><path d="m6 9 6 6 6-6"></path>▼</svg></button><span aria-owns="_r_4_" style="clip-path: inset(50%); position: fixed; top: 0px; left: 0px;"></span><input id="base-ui-_r_0_-hidden-input" tabindex="-1" aria-hidden="true" value style="clip-path: inset(50%); overflow: hidden; white-space: nowrap; border: 0px; padding: 0px; width: 1px; height: 1px; margin: -1px; position: fixed; top: 0px; left: 0px;" /></div><div id="_r_4_" data-base-ui-portal><div role="presentation" style="position: fixed; inset: 0px; user-select: none; clip-path: polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%, 0% 0%, 288px 128px, 288px 160px, 480px 160px, 480px 128px, 288px 128px);"></div><div data-open data-side="none" data-align="center" role="presentation" class="isolate z-50" style="position: fixed; --available-width: 1270px; --available-height: 551px; --anchor-width: 192px; --anchor-height: 32px; --transform-origin: 96px -4px; left: 289px; height: 241px; max-height: none; margin-top: 10px; margin-bottom: 10px; top: 92px;"><div data-open data-side="none" data-align="center" tabindex="-1" data-base-ui-focusable role="presentation" class="relative isolate z-50 max-h-(--available-height) w-(--anchor-width) min-w-36 origin-(--transform-origin) overflow-x-hidden overflow-y-auto rounded-lg bg-popover text-popover-foreground shadow-md ring-1 ring-foreground/10 duration-100 data-[align-trigger=true]:animate-none data-[side=bottom]:slide-in-from-top-2 data-[side=inline-end]:slide-in-from-left-2 data-[side=inline-start]:slide-in-from-right-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 data-open:animate-in data-open:fade-in-0 data-open:zoom-in-95 data-closed:animate-out data-closed:fade-out-0 data-closed:zoom-out-95" data-slot="select-content" data-align-trigger="true" style="height: 100%; --transform-origin: 50% 17.42738589211618%;"><div id="base-ui-_r_0_-list" role="listbox" class="base-ui-disable-scrollbar" style="position: relative; max-height: 100%; overflow: hidden auto;"><div role="group" data-slot="select-group" class="scroll-my-1 p-1" aria-labelledby="base-ui-_r_5_"><div id="base-ui-_r_5_" aria-hidden="true" data-slot="select-label" class="px-1.5 py-1 text-xs text-muted-foreground">Fruits</div><div role="option" aria-selected="false" tabindex="0" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2" data-highlighted><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Apple</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Banana</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Blueberry</div></div></div><div data-orientation="horizontal" role="presentation" data-slot="select-separator" class="pointer-events-none -mx-1 my-1 h-px bg-border"></div><div role="group" data-slot="select-group" class="scroll-my-1 p-1" aria-labelledby="base-ui-_r_6_"><div id="base-ui-_r_6_" aria-hidden="true" data-slot="select-label" class="px-1.5 py-1 text-xs text-muted-foreground">Vegetables</div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Carrot</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Broccoli</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Spinach</div></div></div></div></div></div></div></div>
</div>
```

```css
:root {
  --background: #0d0d0d;
  --foreground: #f5f5f5;
  --card: #171717;
  --card-foreground: #f5f5f5;
  --popover: #171717;
  --popover-foreground: #f5f5f5;
  --primary: #2e6b5e;
  --primary-foreground: #ffffff;
  --secondary: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --secondary-foreground: #f5f5f5;
  --muted: #262626;
  --muted-foreground: #a1a1a1;
  --accent: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --accent-foreground: #f5f5f5;
  --destructive: var(--color-semantic-destructive, #b94642);
  --border: #303030;
  --input: #303030;
  --ring: #2e6b5e;
  --chart-1: var(--color-neutral-300, #d4d4d4);
  --chart-2: #737373;
  --chart-3: var(--color-neutral-600, #525252);
  --chart-4: var(--color-neutral-700, #404040);
  --chart-5: var(--color-semantic-muted, #262626);
  --radius: var(--radius-lg, 16px);
  --sidebar: var(--color-neutral-50, #fafafa);
  --sidebar-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-primary: var(--color-semantic-primary, #2e6b5e);
  --sidebar-primary-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-accent: var(--color-neutral-100, #f3f3f3);
  --sidebar-accent-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-border: var(--color-semantic-border, #303030);
  --sidebar-ring: var(--color-semantic-primary, #2e6b5e);
  --font-sans: "Archivo", ui-sans-serif, system-ui, sans-serif;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+460-52F, U+1C80-1C8A, U+20B4, U+2DE0-2DFF, U+A640-A69F, U+FE2E-FE2F;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-wght-normal.woff2") format("woff2-variations"); unicode-range: U+301, U+400-45F, U+490-491, U+4B0-4B1, U+2116;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-vietnamese-wght-normal.woff2") format("woff2-variations"); unicode-range: U+102-103, U+110-111, U+128-129, U+168-169, U+1A0-1A1, U+1AF-1B0, U+300-301, U+303-304, U+308-309, U+323, U+329, U+1EA0-1EF9, U+20AB;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+100-2BA, U+2BD-2C5, U+2C7-2CC, U+2CE-2D7, U+2DD-2FF, U+304, U+308, U+329, U+1D00-1DBF, U+1E00-1E9F, U+1EF2-1EFF, U+2020, U+20A0-20AB, U+20AD-20C0, U+2113, U+2C60-2C7F, U+A720-A7FF;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-wght-normal.woff2") format("woff2-variations"); unicode-range: U+0-FF, U+131, U+152-153, U+2BB-2BC, U+2C6, U+2DA, U+2DC, U+304, U+308, U+329, U+2000-206F, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+FEFF, U+FFFD;
}

:root,
:host {
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  --color-red-50: oklch(97.1% .013 17.38);
  --color-red-300: oklch(80.8% .114 19.571);
  --color-red-500: oklch(63.7% .237 25.331);
  --color-red-700: oklch(50.5% .213 27.518);
  --color-red-950: oklch(25.8% .092 26.042);
  --color-orange-100: oklch(95.4% .038 75.164);
  --color-orange-700: oklch(55.3% .195 38.402);
  --color-orange-800: oklch(47% .157 37.304);
  --color-amber-50: oklch(98.7% .022 95.277);
  --color-amber-200: oklch(92.4% .12 95.746);
  --color-amber-900: oklch(41.4% .112 45.904);
  --color-amber-950: oklch(27.9% .077 45.635);
  --color-green-50: oklch(98.2% .018 155.826);
  --color-green-300: oklch(87.1% .15 154.449);
  --color-green-500: oklch(72.3% .219 149.579);
  --color-green-600: oklch(62.7% .194 149.214);
  --color-green-700: oklch(52.7% .154 150.069);
  --color-green-800: oklch(44.8% .119 151.328);
  --color-green-950: oklch(26.6% .065 152.934);
  --color-sky-50: oklch(97.7% .013 236.62);
  --color-sky-300: oklch(82.8% .111 230.318);
  --color-sky-700: oklch(50% .134 242.749);
  --color-sky-950: oklch(29.3% .066 243.157);
  --color-blue-50: oklch(97% .014 254.604);
  --color-blue-300: oklch(80.9% .105 251.813);
  --color-blue-500: oklch(62.3% .214 259.815);
  --color-blue-600: oklch(54.6% .245 262.881);
  --color-blue-700: oklch(48.8% .243 264.376);
  --color-blue-950: oklch(28.2% .091 267.935);
  --color-purple-50: oklch(97.7% .014 308.299);
  --color-purple-300: oklch(82.7% .119 306.383);
  --color-purple-700: oklch(49.6% .265 301.924);
  --color-purple-950: oklch(29.1% .149 302.717);
  --color-black: #000;
  --color-white: #fff;
  --spacing: .25rem;
  --container-xs: 20rem;
  --container-sm: 24rem;
  --container-md: 28rem;
  --container-lg: 32rem;
  --container-xl: 36rem;
  --text-xs: .75rem;
  --text-xs--line-height: calc(1 / .75);
  --text-sm: .875rem;
  --text-sm--line-height: calc(1.25 / .875);
  --text-base: 1rem;
  --text-base--line-height: calc(1.5 / 1);
  --text-lg: 1.125rem;
  --text-lg--line-height: calc(1.75 / 1.125);
  --text-xl: 1.25rem;
  --text-xl--line-height: calc(1.75 / 1.25);
  --text-2xl: 1.5rem;
  --text-2xl--line-height: calc(2 / 1.5);
  --text-3xl: 1.875rem;
  --text-3xl--line-height: calc(2.25 / 1.875);
  --text-4xl: 2.25rem;
  --text-4xl--line-height: calc(2.5 / 2.25);
  --font-weight-light: 300;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-weight-extrabold: 800;
  --tracking-tight: -.025em;
  --tracking-widest: .1em;
  --leading-tight: 1.25;
  --leading-snug: 1.375;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
  --ease-in-out: cubic-bezier(.4, 0, .2, 1);
  --animate-spin: spin 1s linear infinite;
  --animate-pulse: pulse 2s cubic-bezier(.4, 0, .6, 1) infinite;
  --blur-xs: 4px;
  --aspect-video: 16 / 9;
  --default-transition-duration: .15s;
  --default-transition-timing-function: cubic-bezier(.4, 0, .2, 1);
  --default-font-family: var(--font-sans);
  --default-mono-font-family: var(--font-mono);
  --color-border: var(--border);
  --color-popover: var(--popover);
}

@property --tw-animation-delay {
  syntax: "*"; inherits: false; initial-value: 0s;
}

@property --tw-animation-direction {
  syntax: "*"; inherits: false; initial-value: normal;
}

@property --tw-animation-duration {
  syntax: "*"; inherits: false;
}

@property --tw-animation-fill-mode {
  syntax: "*"; inherits: false; initial-value: none;
}

@property --tw-animation-iteration-count {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --scroll-fade-t {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-b {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-s {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-e {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-mask {
  syntax: "*"; inherits: false;
}

@property --shimmer-angle {
  syntax: "<angle>"; inherits: true; initial-value: 20deg;
}

@property --shimmer-image {
  syntax: "*"; inherits: false;
}

@property --shimmer-text-fill {
  syntax: "*"; inherits: false;
}

@property --tw-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-z {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-scale-x {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-y {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-z {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-rotate-x {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-y {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-z {
  syntax: "*"; inherits: false;
}

@property --tw-skew-x {
  syntax: "*"; inherits: false;
}

@property --tw-skew-y {
  syntax: "*"; inherits: false;
}

@property --tw-scroll-snap-strictness {
  syntax: "*"; inherits: false; initial-value: proximity;
}

@property --tw-space-y-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-space-x-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-border-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-leading {
  syntax: "*"; inherits: false;
}

@property --tw-font-weight {
  syntax: "*"; inherits: false;
}

@property --tw-tracking {
  syntax: "*"; inherits: false;
}

@property --tw-ordinal {
  syntax: "*"; inherits: false;
}

@property --tw-slashed-zero {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-figure {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-spacing {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-fraction {
  syntax: "*"; inherits: false;
}

@property --tw-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-inset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-ring-inset {
  syntax: "*"; inherits: false;
}

@property --tw-ring-offset-width {
  syntax: "<length>"; inherits: false; initial-value: 0;
}

@property --tw-ring-offset-color {
  syntax: "*"; inherits: false; initial-value: #fff;
}

@property --tw-ring-offset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-outline-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-blur {
  syntax: "*"; inherits: false;
}

@property --tw-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-invert {
  syntax: "*"; inherits: false;
}

@property --tw-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-sepia {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-drop-shadow-size {
  syntax: "*"; inherits: false;
}

@property --tw-duration {
  syntax: "*"; inherits: false;
}

@property --tw-ease {
  syntax: "*"; inherits: false;
}

@property --tw-content {
  syntax: "*"; inherits: false; initial-value: "";
}

@property --tw-scrollbar-thumb {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-scrollbar-track {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-backdrop-blur {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-invert {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-sepia {
  syntax: "*"; inherits: false;
}

*,
::after,
::before,
::backdrop {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

::file-selector-button {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

html,
:host {
  text-size-adjust: 100%;
  tab-size: 4;
  line-height: 1.5;
  font-family: var(--default-font-family, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", "Noto Sans", Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji");
  font-feature-settings: var(--default-font-feature-settings, normal);
  font-variation-settings: var(--default-font-variation-settings, normal);
  -webkit-tap-highlight-color: transparent;
}

hr {
  height: 0px;
  color: inherit;
  border-top-width: 1px;
}

abbr:where([title]) {
  text-decoration: underline dotted;
}

h1,
h2,
h3,
h4,
h5,
h6 {
  font-size: inherit;
  font-weight: inherit;
}

a {
  color: inherit;
  text-decoration: inherit;
}

b,
strong {
  font-weight: bolder;
}

code,
kbd,
samp,
pre {
  font-family: var(--default-mono-font-family, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace);
  font-feature-settings: var(--default-mono-font-feature-settings, normal);
  font-variation-settings: var(--default-mono-font-variation-settings, normal);
  font-size: 1em;
}

small {
  font-size: 80%;
}

sub,
sup {
  vertical-align: baseline;
  font-size: 75%;
  line-height: 0;
  position: relative;
}

sub {
  bottom: -0.25em;
}

sup {
  top: -0.5em;
}

table {
  text-indent: 0px;
  border-color: inherit;
  border-collapse: collapse;
}

progress {
  vertical-align: baseline;
}

summary {
  display: list-item;
}

ol,
ul,
menu {
  list-style: none;
}

img,
svg,
video,
canvas,
audio,
iframe,
embed,
object {
  vertical-align: middle;
  display: block;
}

img,
video {
  max-width: 100%;
  height: auto;
}

button,
input,
select,
optgroup,
textarea {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

::file-selector-button {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

:where(select:is([multiple], [size])) optgroup {
  font-weight: bolder;
}

:where(select:is([multiple], [size])) optgroup option {
  padding-inline-start: 20px;
}

::file-selector-button {
  margin-inline-end: 4px;
}

::placeholder {
  opacity: 1;
}

@supports (not ((-webkit-appearance: -apple-pay-button))) or (contain-intrinsic-size: 1px) {
  ::placeholder {
    color: currentcolor;
  }

  @supports (color: color-mix(in lab, red, red)) {
    ::placeholder {
      color: color-mix(currentcolor, transparent);
    }
  }
}

textarea {
  resize: vertical;
}

::-webkit-search-decoration {
  appearance: none;
}

::-webkit-date-and-time-value {
  min-height: 1lh;
  text-align: inherit;
}

::-webkit-datetime-edit {
  display: inline-flex;
}

::-webkit-datetime-edit-fields-wrapper {
  padding: 0px;
}

::-webkit-datetime-edit {
  padding-block: 0px;
}

::-webkit-datetime-edit-year-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-month-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-day-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-hour-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-minute-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-second-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-millisecond-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-meridiem-field {
  padding-block: 0px;
}

::-webkit-calendar-picker-indicator {
  line-height: 1;
}

button,
input:where([type="button"], [type="reset"], [type="submit"]) {
  appearance: button;
}

::file-selector-button {
  appearance: button;
}

::-webkit-inner-spin-button {
  height: auto;
}

::-webkit-outer-spin-button {
  height: auto;
}

[hidden]:where(:not([hidden="until-found"])) {
  display: none !important;
}

* {
  border-color: var(--border);
  outline-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  * {
    outline-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

body {
  color: var(--foreground);
}

html {
  font-family: var(--font-sans);
}

body {
  font-family: var(--font-sans);
}

:root {
  --spacing: 0.25rem;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --starter-shadow: 0 0 #0000;
  --text-xs: 0.774rem;
  --text-sm: 0.903rem;
  --text-base: 1.032rem;
  --st-brand: #2e6b5e;
  --st-brand-fg: #ffffff;
  --st-stroke: 0px;
}

[data-slot="button"]:is([class~="bg-primary"], [class~="bg-secondary"], [class~="border-border"]),
[data-slot="input"][data-slot],
[data-slot="textarea"][data-slot],
[data-slot="select-trigger"][data-slot] {
  --tw-shadow: var(--starter-shadow);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is([data-slot="button"], [data-slot="input"], [data-slot="select-trigger"], [data-slot="native-select"], [data-slot="badge"], [data-slot="input-group"], [data-slot="toggle"], [data-slot="toggle-group"], [data-slot="toggle-group-item"], [data-slot="tabs-list"], [data-slot="tabs-trigger"], [data-slot="pagination-link"], [data-slot="menubar"], [data-slot="kbd"]):not([data-slot="button-group"] > *):not([data-slot="input-group"] *) {
  border-radius: 999px;
}

[data-slot="card"] {
  border-radius: 24px !important;
  background: color-mix(in oklab, var(--foreground) 3%, var(--background)) !important;
  box-shadow: none !important;
}

@keyframes enter {
  0% { opacity: var(--tw-enter-opacity, 1); transform: translate3d(var(--tw-enter-translate-x, 0),var(--tw-enter-translate-y, 0),0)scale3d(var(--tw-enter-scale, 1),var(--tw-enter-scale, 1),var(--tw-enter-scale, 1))rotate(var(--tw-enter-rotate, 0)); filter: blur(var(--tw-enter-blur, 0)); }
}

.base-ui-disable-scrollbar {
  scrollbar-width: none;
}

.base-ui-disable-scrollbar::-webkit-scrollbar {
  display: none;
}

.pointer-events-none {
  pointer-events: none;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.right-2 {
  right: calc(var(--spacing) * 2);
}

.bottom-0 {
  bottom: 0px;
}

.isolate {
  isolation: isolate;
}

.z-10 {
  z-index: 10;
}

.z-50 {
  z-index: 50;
}

.-mx-1 {
  margin-inline: calc(var(--spacing) * -1);
}

.my-1 {
  margin-block: var(--spacing);
}

.flex {
  display: flex;
}

.size-4 {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

.w-fit {
  width: fit-content;
}

.h-px {
  height: 1px;
}

.max-h-\(--available-height\) {
  max-height: var(--available-height);
}

.min-h-72 {
  min-height: calc(var(--spacing) * 72);
}

.w-\(--anchor-width\) {
  width: var(--anchor-width);
}

.w-\[768px\] {
  width: 768px;
}

.w-full {
  width: 100%;
}

.max-w-48 {
  max-width: calc(var(--spacing) * 48);
}

.max-w-64 {
  max-width: calc(var(--spacing) * 64);
}

.min-w-36 {
  min-width: calc(var(--spacing) * 36);
}

.flex-1 {
  flex: 1 1 0%;
}

.shrink-0 {
  flex-shrink: 0;
}

.origin-\(--transform-origin\) {
  transform-origin: var(--transform-origin);
}

.cursor-default {
  cursor: default;
}

.scroll-my-1 {
  scroll-margin-block: var(--spacing);
}

.items-center {
  align-items: center;
}

.justify-between {
  justify-content: space-between;
}

.justify-center {
  justify-content: center;
}

.gap-1\.5 {
  gap: calc(var(--spacing) * 1.5);
}

.gap-2 {
  gap: calc(var(--spacing) * 2);
}

.overflow-x-hidden {
  overflow-x: hidden;
}

.overflow-y-auto {
  overflow-y: auto;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-input {
  border-color: var(--input);
}

.bg-border {
  background-color: var(--border);
}

.bg-popover {
  background-color: var(--popover);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-1 {
  padding: var(--spacing);
}

.p-10 {
  padding: calc(var(--spacing) * 10);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-1 {
  padding-block: var(--spacing);
}

.py-2 {
  padding-block: calc(var(--spacing) * 2);
}

.pr-2 {
  padding-right: calc(var(--spacing) * 2);
}

.pr-8 {
  padding-right: calc(var(--spacing) * 8);
}

.pl-1\.5 {
  padding-left: calc(var(--spacing) * 1.5);
}

.pl-2\.5 {
  padding-left: calc(var(--spacing) * 2.5);
}

.text-left {
  text-align: left;
}

.text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.text-xs {
  font-size: var(--text-xs);
  line-height: var(--tw-leading, var(--text-xs--line-height));
}

.whitespace-nowrap {
  white-space: nowrap;
}

.text-muted-foreground {
  color: var(--muted-foreground);
}

.text-popover-foreground {
  color: var(--popover-foreground);
}

.shadow-md {
  --tw-shadow: 0 4px 6px -1px var(--tw-shadow-color, #0000001a), 0 2px 4px -2px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-1 {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-foreground\/10 {
  --tw-ring-color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .ring-foreground\/10 {
    --tw-ring-color: color-mix(in oklab, var(--foreground) 10%, transparent);
  }
}

.outline-hidden {
  --tw-outline-style: none;
  outline-style: none;
}

@media (forced-colors: active) {
  .outline-hidden {
    outline-offset: 2px;
    outline: rgba(0, 0, 0, 0) solid 2px;
  }
}

.transition-colors {
  transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.duration-100 {
  --tw-duration: .1s;
  transition-duration: 0.1s;
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.select-none {
  user-select: none;
}

.focus\:bg-accent:focus {
  background-color: var(--accent);
}

.focus\:text-accent-foreground:focus,
:is(.not-data-\[variant\=destructive\]\:focus\:\*\*\:text-accent-foreground:not([data-variant="destructive"]):focus *) {
  color: var(--accent-foreground);
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

.focus-visible\:ring-3:focus-visible {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.focus-visible\:ring-ring\/50:focus-visible {
  --tw-ring-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  .focus-visible\:ring-ring\/50:focus-visible {
    --tw-ring-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

.disabled\:cursor-not-allowed:disabled {
  cursor: not-allowed;
}

.disabled\:opacity-50:disabled {
  opacity: 0.5;
}

.aria-invalid\:border-destructive[aria-invalid="true"] {
  border-color: var(--destructive);
}

.aria-invalid\:ring-3[aria-invalid="true"] {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
  --tw-ring-color: var(--destructive);
}

@supports (color: color-mix(in lab, red, red)) {
  .aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
    --tw-ring-color: color-mix(in oklab, var(--destructive) 20%, transparent);
  }
}

.data-placeholder\:text-muted-foreground[data-placeholder] {
  color: var(--muted-foreground);
}

.data-\[align-trigger\=true\]\:animate-none[data-align-trigger="true"] {
  animation: auto ease 0s 1 normal none running none;
}

.data-\[size\=default\]\:h-8[data-size="default"] {
  height: calc(var(--spacing) * 8);
}

:is(.\*\:data-\[slot\=select-value\]\:line-clamp-1 > *)[data-slot="select-value"] {
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  display: -webkit-box;
  overflow: hidden;
}

:is(.\*\:data-\[slot\=select-value\]\:flex > *)[data-slot="select-value"] {
  display: flex;
}

:is(.\*\:data-\[slot\=select-value\]\:items-center > *)[data-slot="select-value"] {
  align-items: center;
}

:is(.\*\:data-\[slot\=select-value\]\:gap-1\.5 > *)[data-slot="select-value"] {
  gap: calc(var(--spacing) * 1.5);
}

.data-open\:animate-in:where([data-open]:not([data-open="false"])) {
  animation: enter var(--tw-animation-duration, var(--tw-duration, .15s))var(--tw-ease, ease)var(--tw-animation-delay, 0s)var(--tw-animation-iteration-count, 1)var(--tw-animation-direction, normal)var(--tw-animation-fill-mode, none);
}

.data-open\:fade-in-0:where([data-open]:not([data-open="false"])) {
  --tw-enter-opacity: 0;
}

.data-open\:zoom-in-95:where([data-open]:not([data-open="false"])) {
  --tw-enter-scale: .95;
}

.\[\&_svg\]\:pointer-events-none svg {
  pointer-events: none;
}

.\[\&_svg\]\:shrink-0 svg {
  flex-shrink: 0;
}

.\[\&_svg\:not\(\[class\*\=\'size-\'\]\)\]\:size-4 svg:not([class*="size-"]) {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

:is(.\*\:\[span\]\:last\:flex > *):is(span):last-child {
  display: flex;
}

:is(.\*\:\[span\]\:last\:items-center > *):is(span):last-child {
  align-items: center;
}

:is(.\*\:\[span\]\:last\:gap-2 > *):is(span):last-child {
  gap: calc(var(--spacing) * 2);
}
```

> **Broken references:** `--tw-border-style`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectLabel,
  SelectSeparator,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select"

export function SelectGroups() {
  const fruits = [
    { label: "Apple", value: "apple" },
    { label: "Banana", value: "banana" },
    { label: "Blueberry", value: "blueberry" },
  ]
  const vegetables = [
    { label: "Carrot", value: "carrot" },
    { label: "Broccoli", value: "broccoli" },
    { label: "Spinach", value: "spinach" },
  ]
  const allItems = [
    { label: "Select a fruit", value: null },
    ...fruits,
    ...vegetables,
  ]
  return (
    <Select items={allItems}>
      <SelectTrigger className="w-full max-w-48">
        <SelectValue />
      </SelectTrigger>
      <SelectContent>
        <SelectGroup>
          <SelectLabel>Fruits</SelectLabel>
          {fruits.map((item) => (
            <SelectItem key={item.value} value={item.value}>
              {item.label}
            </SelectItem>
          ))}
        </SelectGroup>
        <SelectSeparator />
        <SelectGroup>
          <SelectLabel>Vegetables</SelectLabel>
          {vegetables.map((item) => (
            <SelectItem key={item.value} value={item.value}>
              {item.label}
            </SelectItem>
          ))}
        </SelectGroup>
      </SelectContent>
    </Select>
  )
}
```

## Scrollable

_variant: scrollable · state: open_

```html
<div data-scene style="position:relative;width:529px;height:720px;overflow:hidden;transform:translateZ(0)">
  <div style="position:absolute;left:0px;top:0px;width:1280px;height:720px;transform:translateZ(0)"><div data-slot="preview" class="preview relative flex min-h-72 w-[768px] justify-center p-10 items-center"><button type="button" data-placeholder tabindex="0" id="base-ui-_r_0_" role="combobox" aria-expanded="true" aria-haspopup="listbox" data-slot="select-trigger" data-size="default" class="flex items-center justify-between gap-1.5 rounded-lg border border-input bg-transparent py-2 pr-2 pl-2.5 text-sm whitespace-nowrap transition-colors outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 disabled:cursor-not-allowed disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 data-placeholder:text-muted-foreground data-[size=default]:h-8 data-[size=sm]:h-7 data-[size=sm]:rounded-[min(var(--radius-md),10px)] *:data-[slot=select-value]:line-clamp-1 *:data-[slot=select-value]:flex *:data-[slot=select-value]:items-center *:data-[slot=select-value]:gap-1.5 dark:bg-input/30 dark:hover:bg-input/50 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 w-full max-w-64" data-popup-open data-pressed data-popup-side="bottom" aria-controls="base-ui-_r_0_-list"><span data-placeholder data-slot="select-value" class="flex flex-1 text-left">Select a timezone</span><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down pointer-events-none size-4 text-muted-foreground" aria-hidden="true" data-popup-open><path d="m6 9 6 6 6-6"></path>▼</svg></button><span aria-owns="_r_4_" style="clip-path: inset(50%); position: fixed; top: 0px; left: 0px;"></span><input id="base-ui-_r_0_-hidden-input" tabindex="-1" aria-hidden="true" value style="clip-path: inset(50%); overflow: hidden; white-space: nowrap; border: 0px; padding: 0px; width: 1px; height: 1px; margin: -1px; position: fixed; top: 0px; left: 0px;" /></div><div id="_r_4_" data-base-ui-portal><div role="presentation" style="position: fixed; inset: 0px; user-select: none; clip-path: polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%, 0% 0%, 256px 128px, 256px 160px, 512px 160px, 512px 128px, 256px 128px);"></div><div data-open data-side="none" data-align="center" role="presentation" class="isolate z-50" style="position: fixed; --available-width: 1270px; --available-height: 551px; --anchor-width: 256px; --anchor-height: 32px; --transform-origin: 128px -4px; left: 257px; height: 608px; max-height: none; margin-top: 10px; margin-bottom: 10px; bottom: 0px;"><div data-open data-side="none" data-align="center" tabindex="-1" data-base-ui-focusable role="presentation" class="relative isolate z-50 max-h-(--available-height) w-(--anchor-width) min-w-36 origin-(--transform-origin) overflow-x-hidden overflow-y-auto rounded-lg bg-popover text-popover-foreground shadow-md ring-1 ring-foreground/10 duration-100 data-[align-trigger=true]:animate-none data-[side=bottom]:slide-in-from-top-2 data-[side=inline-end]:slide-in-from-left-2 data-[side=inline-start]:slide-in-from-right-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 data-open:animate-in data-open:fade-in-0 data-open:zoom-in-95 data-closed:animate-out data-closed:fade-out-0 data-closed:zoom-out-95" data-slot="select-content" data-align-trigger="true" style="height: 100%; --transform-origin: 50% 7.6225045372050815%;"><div id="base-ui-_r_0_-list" role="listbox" class="base-ui-disable-scrollbar" style="position: relative; max-height: 100%; overflow: hidden auto;"><div role="group" data-slot="select-group" class="scroll-my-1 p-1" aria-labelledby="base-ui-_r_5_"><div id="base-ui-_r_5_" aria-hidden="true" data-slot="select-label" class="px-1.5 py-1 text-xs text-muted-foreground">North America</div><div role="option" aria-selected="false" tabindex="0" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2" data-highlighted><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Eastern Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Central Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Mountain Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Pacific Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Alaska Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Hawaii Standard Time</div></div></div><div role="group" data-slot="select-group" class="scroll-my-1 p-1" aria-labelledby="base-ui-_r_6_"><div id="base-ui-_r_6_" aria-hidden="true" data-slot="select-label" class="px-1.5 py-1 text-xs text-muted-foreground">Europe &amp; Africa</div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Greenwich Mean Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Central European Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Eastern European Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Western European Summer Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Central Africa Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">East Africa Time</div></div></div><div role="group" data-slot="select-group" class="scroll-my-1 p-1" aria-labelledby="base-ui-_r_7_"><div id="base-ui-_r_7_" aria-hidden="true" data-slot="select-label" class="px-1.5 py-1 text-xs text-muted-foreground">Asia</div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Moscow Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">India Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">China Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Japan Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Korea Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Indonesia Central Standard Time</div></div></div><div role="group" data-slot="select-group" class="scroll-my-1 p-1" aria-labelledby="base-ui-_r_8_"><div id="base-ui-_r_8_" aria-hidden="true" data-slot="select-label" class="px-1.5 py-1 text-xs text-muted-foreground">Australia &amp; Pacific</div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Australian Western Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Australian Central Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Australian Eastern Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">New Zealand Standard Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Fiji Time</div></div></div><div role="group" data-slot="select-group" class="scroll-my-1 p-1" aria-labelledby="base-ui-_r_9_"><div id="base-ui-_r_9_" aria-hidden="true" data-slot="select-label" class="px-1.5 py-1 text-xs text-muted-foreground">South America</div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Argentina Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Bolivia Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Brasilia Time</div></div><div role="option" aria-selected="false" tabindex="-1" data-slot="select-item" class="relative flex w-full cursor-default items-center gap-1.5 rounded-md py-1 pr-8 pl-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground not-data-[variant=destructive]:focus:**:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 *:[span]:last:flex *:[span]:last:items-center *:[span]:last:gap-2"><div class="flex flex-1 shrink-0 gap-2 whitespace-nowrap">Chile Standard Time</div></div></div></div><div data-direction="down" data-visible data-side="none" aria-hidden="true" data-slot="select-scroll-down-button" class="bottom-0 z-10 flex w-full cursor-default items-center justify-center bg-popover py-1 [&amp;_svg:not([class*='size-'])]:size-4" style="position: absolute;"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-down" aria-hidden="true"><path d="m6 9 6 6 6-6"></path></svg></div></div></div></div></div>
</div>
```

```css
:root {
  --background: #0d0d0d;
  --foreground: #f5f5f5;
  --card: #171717;
  --card-foreground: #f5f5f5;
  --popover: #171717;
  --popover-foreground: #f5f5f5;
  --primary: #2e6b5e;
  --primary-foreground: #ffffff;
  --secondary: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --secondary-foreground: #f5f5f5;
  --muted: #262626;
  --muted-foreground: #a1a1a1;
  --accent: color-mix(in oklab, var(--st-brand) 14%, #262626);
  --accent-foreground: #f5f5f5;
  --destructive: var(--color-semantic-destructive, #b94642);
  --border: #303030;
  --input: #303030;
  --ring: #2e6b5e;
  --chart-1: var(--color-neutral-300, #d4d4d4);
  --chart-2: #737373;
  --chart-3: var(--color-neutral-600, #525252);
  --chart-4: var(--color-neutral-700, #404040);
  --chart-5: var(--color-semantic-muted, #262626);
  --radius: var(--radius-lg, 16px);
  --sidebar: var(--color-neutral-50, #fafafa);
  --sidebar-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-primary: var(--color-semantic-primary, #2e6b5e);
  --sidebar-primary-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-accent: var(--color-neutral-100, #f3f3f3);
  --sidebar-accent-foreground: var(--color-semantic-foreground, #f3f3f3);
  --sidebar-border: var(--color-semantic-border, #303030);
  --sidebar-ring: var(--color-semantic-primary, #2e6b5e);
  --font-sans: "Archivo", ui-sans-serif, system-ui, sans-serif;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+460-52F, U+1C80-1C8A, U+20B4, U+2DE0-2DFF, U+A640-A69F, U+FE2E-FE2F;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-cyrillic-wght-normal.woff2") format("woff2-variations"); unicode-range: U+301, U+400-45F, U+490-491, U+4B0-4B1, U+2116;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-vietnamese-wght-normal.woff2") format("woff2-variations"); unicode-range: U+102-103, U+110-111, U+128-129, U+168-169, U+1A0-1A1, U+1AF-1B0, U+300-301, U+303-304, U+308-309, U+323, U+329, U+1EA0-1EF9, U+20AB;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-ext-wght-normal.woff2") format("woff2-variations"); unicode-range: U+100-2BA, U+2BD-2C5, U+2C7-2CC, U+2CE-2D7, U+2DD-2FF, U+304, U+308, U+329, U+1D00-1DBF, U+1E00-1E9F, U+1EF2-1EFF, U+2020, U+20A0-20AB, U+20AD-20C0, U+2113, U+2C60-2C7F, U+A720-A7FF;
}

@font-face {
  font-family: "Geist Variable"; font-style: normal; font-display: swap; font-weight: 100 900; src: url("https://cdn.jsdelivr.net/npm/@fontsource-variable/geist@5.3.0/files/geist-latin-wght-normal.woff2") format("woff2-variations"); unicode-range: U+0-FF, U+131, U+152-153, U+2BB-2BC, U+2C6, U+2DA, U+2DC, U+304, U+308, U+329, U+2000-206F, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+FEFF, U+FFFD;
}

:root,
:host {
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  --color-red-50: oklch(97.1% .013 17.38);
  --color-red-300: oklch(80.8% .114 19.571);
  --color-red-500: oklch(63.7% .237 25.331);
  --color-red-700: oklch(50.5% .213 27.518);
  --color-red-950: oklch(25.8% .092 26.042);
  --color-orange-100: oklch(95.4% .038 75.164);
  --color-orange-700: oklch(55.3% .195 38.402);
  --color-orange-800: oklch(47% .157 37.304);
  --color-amber-50: oklch(98.7% .022 95.277);
  --color-amber-200: oklch(92.4% .12 95.746);
  --color-amber-900: oklch(41.4% .112 45.904);
  --color-amber-950: oklch(27.9% .077 45.635);
  --color-green-50: oklch(98.2% .018 155.826);
  --color-green-300: oklch(87.1% .15 154.449);
  --color-green-500: oklch(72.3% .219 149.579);
  --color-green-600: oklch(62.7% .194 149.214);
  --color-green-700: oklch(52.7% .154 150.069);
  --color-green-800: oklch(44.8% .119 151.328);
  --color-green-950: oklch(26.6% .065 152.934);
  --color-sky-50: oklch(97.7% .013 236.62);
  --color-sky-300: oklch(82.8% .111 230.318);
  --color-sky-700: oklch(50% .134 242.749);
  --color-sky-950: oklch(29.3% .066 243.157);
  --color-blue-50: oklch(97% .014 254.604);
  --color-blue-300: oklch(80.9% .105 251.813);
  --color-blue-500: oklch(62.3% .214 259.815);
  --color-blue-600: oklch(54.6% .245 262.881);
  --color-blue-700: oklch(48.8% .243 264.376);
  --color-blue-950: oklch(28.2% .091 267.935);
  --color-purple-50: oklch(97.7% .014 308.299);
  --color-purple-300: oklch(82.7% .119 306.383);
  --color-purple-700: oklch(49.6% .265 301.924);
  --color-purple-950: oklch(29.1% .149 302.717);
  --color-black: #000;
  --color-white: #fff;
  --spacing: .25rem;
  --container-xs: 20rem;
  --container-sm: 24rem;
  --container-md: 28rem;
  --container-lg: 32rem;
  --container-xl: 36rem;
  --text-xs: .75rem;
  --text-xs--line-height: calc(1 / .75);
  --text-sm: .875rem;
  --text-sm--line-height: calc(1.25 / .875);
  --text-base: 1rem;
  --text-base--line-height: calc(1.5 / 1);
  --text-lg: 1.125rem;
  --text-lg--line-height: calc(1.75 / 1.125);
  --text-xl: 1.25rem;
  --text-xl--line-height: calc(1.75 / 1.25);
  --text-2xl: 1.5rem;
  --text-2xl--line-height: calc(2 / 1.5);
  --text-3xl: 1.875rem;
  --text-3xl--line-height: calc(2.25 / 1.875);
  --text-4xl: 2.25rem;
  --text-4xl--line-height: calc(2.5 / 2.25);
  --font-weight-light: 300;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-weight-extrabold: 800;
  --tracking-tight: -.025em;
  --tracking-widest: .1em;
  --leading-tight: 1.25;
  --leading-snug: 1.375;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
  --ease-in-out: cubic-bezier(.4, 0, .2, 1);
  --animate-spin: spin 1s linear infinite;
  --animate-pulse: pulse 2s cubic-bezier(.4, 0, .6, 1) infinite;
  --blur-xs: 4px;
  --aspect-video: 16 / 9;
  --default-transition-duration: .15s;
  --default-transition-timing-function: cubic-bezier(.4, 0, .2, 1);
  --default-font-family: var(--font-sans);
  --default-mono-font-family: var(--font-mono);
  --color-border: var(--border);
  --color-popover: var(--popover);
}

@property --tw-animation-delay {
  syntax: "*"; inherits: false; initial-value: 0s;
}

@property --tw-animation-direction {
  syntax: "*"; inherits: false; initial-value: normal;
}

@property --tw-animation-duration {
  syntax: "*"; inherits: false;
}

@property --tw-animation-fill-mode {
  syntax: "*"; inherits: false; initial-value: none;
}

@property --tw-animation-iteration-count {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-enter-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-enter-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-blur {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-opacity {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-rotate {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-scale {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-exit-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-exit-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --scroll-fade-t {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-b {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-s {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-e {
  syntax: "<length-percentage>"; inherits: false; initial-value: 0;
}

@property --scroll-fade-mask {
  syntax: "*"; inherits: false;
}

@property --shimmer-angle {
  syntax: "<angle>"; inherits: true; initial-value: 20deg;
}

@property --shimmer-image {
  syntax: "*"; inherits: false;
}

@property --shimmer-text-fill {
  syntax: "*"; inherits: false;
}

@property --tw-translate-x {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-y {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-translate-z {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-scale-x {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-y {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-scale-z {
  syntax: "*"; inherits: false; initial-value: 1;
}

@property --tw-rotate-x {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-y {
  syntax: "*"; inherits: false;
}

@property --tw-rotate-z {
  syntax: "*"; inherits: false;
}

@property --tw-skew-x {
  syntax: "*"; inherits: false;
}

@property --tw-skew-y {
  syntax: "*"; inherits: false;
}

@property --tw-scroll-snap-strictness {
  syntax: "*"; inherits: false; initial-value: proximity;
}

@property --tw-space-y-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-space-x-reverse {
  syntax: "*"; inherits: false; initial-value: 0;
}

@property --tw-border-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-leading {
  syntax: "*"; inherits: false;
}

@property --tw-font-weight {
  syntax: "*"; inherits: false;
}

@property --tw-tracking {
  syntax: "*"; inherits: false;
}

@property --tw-ordinal {
  syntax: "*"; inherits: false;
}

@property --tw-slashed-zero {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-figure {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-spacing {
  syntax: "*"; inherits: false;
}

@property --tw-numeric-fraction {
  syntax: "*"; inherits: false;
}

@property --tw-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-inset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-inset-ring-color {
  syntax: "*"; inherits: false;
}

@property --tw-inset-ring-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-ring-inset {
  syntax: "*"; inherits: false;
}

@property --tw-ring-offset-width {
  syntax: "<length>"; inherits: false; initial-value: 0;
}

@property --tw-ring-offset-color {
  syntax: "*"; inherits: false; initial-value: #fff;
}

@property --tw-ring-offset-shadow {
  syntax: "*"; inherits: false; initial-value: 0 0 #0000;
}

@property --tw-outline-style {
  syntax: "*"; inherits: false; initial-value: solid;
}

@property --tw-blur {
  syntax: "*"; inherits: false;
}

@property --tw-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-invert {
  syntax: "*"; inherits: false;
}

@property --tw-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-sepia {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-color {
  syntax: "*"; inherits: false;
}

@property --tw-drop-shadow-alpha {
  syntax: "<percentage>"; inherits: false; initial-value: 100%;
}

@property --tw-drop-shadow-size {
  syntax: "*"; inherits: false;
}

@property --tw-duration {
  syntax: "*"; inherits: false;
}

@property --tw-ease {
  syntax: "*"; inherits: false;
}

@property --tw-content {
  syntax: "*"; inherits: false; initial-value: "";
}

@property --tw-scrollbar-thumb {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-scrollbar-track {
  syntax: "<color>"; inherits: false; initial-value: #0000;
}

@property --tw-backdrop-blur {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-brightness {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-contrast {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-grayscale {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-hue-rotate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-invert {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-opacity {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-saturate {
  syntax: "*"; inherits: false;
}

@property --tw-backdrop-sepia {
  syntax: "*"; inherits: false;
}

*,
::after,
::before,
::backdrop {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

::file-selector-button {
  box-sizing: border-box;
  border: 0px solid;
  margin: 0px;
  padding: 0px;
}

html,
:host {
  text-size-adjust: 100%;
  tab-size: 4;
  line-height: 1.5;
  font-family: var(--default-font-family, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", "Noto Sans", Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji");
  font-feature-settings: var(--default-font-feature-settings, normal);
  font-variation-settings: var(--default-font-variation-settings, normal);
  -webkit-tap-highlight-color: transparent;
}

hr {
  height: 0px;
  color: inherit;
  border-top-width: 1px;
}

abbr:where([title]) {
  text-decoration: underline dotted;
}

h1,
h2,
h3,
h4,
h5,
h6 {
  font-size: inherit;
  font-weight: inherit;
}

a {
  color: inherit;
  text-decoration: inherit;
}

b,
strong {
  font-weight: bolder;
}

code,
kbd,
samp,
pre {
  font-family: var(--default-mono-font-family, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace);
  font-feature-settings: var(--default-mono-font-feature-settings, normal);
  font-variation-settings: var(--default-mono-font-variation-settings, normal);
  font-size: 1em;
}

small {
  font-size: 80%;
}

sub,
sup {
  vertical-align: baseline;
  font-size: 75%;
  line-height: 0;
  position: relative;
}

sub {
  bottom: -0.25em;
}

sup {
  top: -0.5em;
}

table {
  text-indent: 0px;
  border-color: inherit;
  border-collapse: collapse;
}

progress {
  vertical-align: baseline;
}

summary {
  display: list-item;
}

ol,
ul,
menu {
  list-style: none;
}

img,
svg,
video,
canvas,
audio,
iframe,
embed,
object {
  vertical-align: middle;
  display: block;
}

img,
video {
  max-width: 100%;
  height: auto;
}

button,
input,
select,
optgroup,
textarea {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

::file-selector-button {
  font: inherit;
  letter-spacing: inherit;
  color: inherit;
  opacity: 1;
  background-color: rgba(0, 0, 0, 0);
  border-radius: 0px;
}

:where(select:is([multiple], [size])) optgroup {
  font-weight: bolder;
}

:where(select:is([multiple], [size])) optgroup option {
  padding-inline-start: 20px;
}

::file-selector-button {
  margin-inline-end: 4px;
}

::placeholder {
  opacity: 1;
}

@supports (not ((-webkit-appearance: -apple-pay-button))) or (contain-intrinsic-size: 1px) {
  ::placeholder {
    color: currentcolor;
  }

  @supports (color: color-mix(in lab, red, red)) {
    ::placeholder {
      color: color-mix(currentcolor, transparent);
    }
  }
}

textarea {
  resize: vertical;
}

::-webkit-search-decoration {
  appearance: none;
}

::-webkit-date-and-time-value {
  min-height: 1lh;
  text-align: inherit;
}

::-webkit-datetime-edit {
  display: inline-flex;
}

::-webkit-datetime-edit-fields-wrapper {
  padding: 0px;
}

::-webkit-datetime-edit {
  padding-block: 0px;
}

::-webkit-datetime-edit-year-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-month-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-day-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-hour-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-minute-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-second-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-millisecond-field {
  padding-block: 0px;
}

::-webkit-datetime-edit-meridiem-field {
  padding-block: 0px;
}

::-webkit-calendar-picker-indicator {
  line-height: 1;
}

button,
input:where([type="button"], [type="reset"], [type="submit"]) {
  appearance: button;
}

::file-selector-button {
  appearance: button;
}

::-webkit-inner-spin-button {
  height: auto;
}

::-webkit-outer-spin-button {
  height: auto;
}

[hidden]:where(:not([hidden="until-found"])) {
  display: none !important;
}

* {
  border-color: var(--border);
  outline-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  * {
    outline-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

body {
  color: var(--foreground);
}

html {
  font-family: var(--font-sans);
}

body {
  font-family: var(--font-sans);
}

:root {
  --spacing: 0.25rem;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --starter-shadow: 0 0 #0000;
  --text-xs: 0.774rem;
  --text-sm: 0.903rem;
  --text-base: 1.032rem;
  --st-brand: #2e6b5e;
  --st-brand-fg: #ffffff;
  --st-stroke: 0px;
}

[data-slot="button"]:is([class~="bg-primary"], [class~="bg-secondary"], [class~="border-border"]),
[data-slot="input"][data-slot],
[data-slot="textarea"][data-slot],
[data-slot="select-trigger"][data-slot] {
  --tw-shadow: var(--starter-shadow);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is([data-slot="button"], [data-slot="input"], [data-slot="select-trigger"], [data-slot="native-select"], [data-slot="badge"], [data-slot="input-group"], [data-slot="toggle"], [data-slot="toggle-group"], [data-slot="toggle-group-item"], [data-slot="tabs-list"], [data-slot="tabs-trigger"], [data-slot="pagination-link"], [data-slot="menubar"], [data-slot="kbd"]):not([data-slot="button-group"] > *):not([data-slot="input-group"] *) {
  border-radius: 999px;
}

[data-slot="card"] {
  border-radius: 24px !important;
  background: color-mix(in oklab, var(--foreground) 3%, var(--background)) !important;
  box-shadow: none !important;
}

@keyframes enter {
  0% { opacity: var(--tw-enter-opacity, 1); transform: translate3d(var(--tw-enter-translate-x, 0),var(--tw-enter-translate-y, 0),0)scale3d(var(--tw-enter-scale, 1),var(--tw-enter-scale, 1),var(--tw-enter-scale, 1))rotate(var(--tw-enter-rotate, 0)); filter: blur(var(--tw-enter-blur, 0)); }
}

.base-ui-disable-scrollbar {
  scrollbar-width: none;
}

.base-ui-disable-scrollbar::-webkit-scrollbar {
  display: none;
}

.pointer-events-none {
  pointer-events: none;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.right-2 {
  right: calc(var(--spacing) * 2);
}

.bottom-0 {
  bottom: 0px;
}

.isolate {
  isolation: isolate;
}

.z-10 {
  z-index: 10;
}

.z-50 {
  z-index: 50;
}

.-mx-1 {
  margin-inline: calc(var(--spacing) * -1);
}

.my-1 {
  margin-block: var(--spacing);
}

.flex {
  display: flex;
}

.size-4 {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

.w-fit {
  width: fit-content;
}

.h-px {
  height: 1px;
}

.max-h-\(--available-height\) {
  max-height: var(--available-height);
}

.min-h-72 {
  min-height: calc(var(--spacing) * 72);
}

.w-\(--anchor-width\) {
  width: var(--anchor-width);
}

.w-\[768px\] {
  width: 768px;
}

.w-full {
  width: 100%;
}

.max-w-48 {
  max-width: calc(var(--spacing) * 48);
}

.max-w-64 {
  max-width: calc(var(--spacing) * 64);
}

.min-w-36 {
  min-width: calc(var(--spacing) * 36);
}

.flex-1 {
  flex: 1 1 0%;
}

.shrink-0 {
  flex-shrink: 0;
}

.origin-\(--transform-origin\) {
  transform-origin: var(--transform-origin);
}

.cursor-default {
  cursor: default;
}

.scroll-my-1 {
  scroll-margin-block: var(--spacing);
}

.items-center {
  align-items: center;
}

.justify-between {
  justify-content: space-between;
}

.justify-center {
  justify-content: center;
}

.gap-1\.5 {
  gap: calc(var(--spacing) * 1.5);
}

.gap-2 {
  gap: calc(var(--spacing) * 2);
}

.overflow-x-hidden {
  overflow-x: hidden;
}

.overflow-y-auto {
  overflow-y: auto;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-input {
  border-color: var(--input);
}

.bg-border {
  background-color: var(--border);
}

.bg-popover {
  background-color: var(--popover);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-1 {
  padding: var(--spacing);
}

.p-10 {
  padding: calc(var(--spacing) * 10);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-1 {
  padding-block: var(--spacing);
}

.py-2 {
  padding-block: calc(var(--spacing) * 2);
}

.pr-2 {
  padding-right: calc(var(--spacing) * 2);
}

.pr-8 {
  padding-right: calc(var(--spacing) * 8);
}

.pl-1\.5 {
  padding-left: calc(var(--spacing) * 1.5);
}

.pl-2\.5 {
  padding-left: calc(var(--spacing) * 2.5);
}

.text-left {
  text-align: left;
}

.text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.text-xs {
  font-size: var(--text-xs);
  line-height: var(--tw-leading, var(--text-xs--line-height));
}

.whitespace-nowrap {
  white-space: nowrap;
}

.text-muted-foreground {
  color: var(--muted-foreground);
}

.text-popover-foreground {
  color: var(--popover-foreground);
}

.shadow-md {
  --tw-shadow: 0 4px 6px -1px var(--tw-shadow-color, #0000001a), 0 2px 4px -2px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-1 {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.ring-foreground\/10 {
  --tw-ring-color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .ring-foreground\/10 {
    --tw-ring-color: color-mix(in oklab, var(--foreground) 10%, transparent);
  }
}

.outline-hidden {
  --tw-outline-style: none;
  outline-style: none;
}

@media (forced-colors: active) {
  .outline-hidden {
    outline-offset: 2px;
    outline: rgba(0, 0, 0, 0) solid 2px;
  }
}

.transition-colors {
  transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.duration-100 {
  --tw-duration: .1s;
  transition-duration: 0.1s;
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.select-none {
  user-select: none;
}

.focus\:bg-accent:focus {
  background-color: var(--accent);
}

.focus\:text-accent-foreground:focus,
:is(.not-data-\[variant\=destructive\]\:focus\:\*\*\:text-accent-foreground:not([data-variant="destructive"]):focus *) {
  color: var(--accent-foreground);
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

.focus-visible\:ring-3:focus-visible {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.focus-visible\:ring-ring\/50:focus-visible {
  --tw-ring-color: var(--ring);
}

@supports (color: color-mix(in lab, red, red)) {
  .focus-visible\:ring-ring\/50:focus-visible {
    --tw-ring-color: color-mix(in oklab, var(--ring) 50%, transparent);
  }
}

.disabled\:cursor-not-allowed:disabled {
  cursor: not-allowed;
}

.disabled\:opacity-50:disabled {
  opacity: 0.5;
}

.aria-invalid\:border-destructive[aria-invalid="true"] {
  border-color: var(--destructive);
}

.aria-invalid\:ring-3[aria-invalid="true"] {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
  --tw-ring-color: var(--destructive);
}

@supports (color: color-mix(in lab, red, red)) {
  .aria-invalid\:ring-destructive\/20[aria-invalid="true"] {
    --tw-ring-color: color-mix(in oklab, var(--destructive) 20%, transparent);
  }
}

.data-placeholder\:text-muted-foreground[data-placeholder] {
  color: var(--muted-foreground);
}

.data-\[align-trigger\=true\]\:animate-none[data-align-trigger="true"] {
  animation: auto ease 0s 1 normal none running none;
}

.data-\[size\=default\]\:h-8[data-size="default"] {
  height: calc(var(--spacing) * 8);
}

:is(.\*\:data-\[slot\=select-value\]\:line-clamp-1 > *)[data-slot="select-value"] {
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  display: -webkit-box;
  overflow: hidden;
}

:is(.\*\:data-\[slot\=select-value\]\:flex > *)[data-slot="select-value"] {
  display: flex;
}

:is(.\*\:data-\[slot\=select-value\]\:items-center > *)[data-slot="select-value"] {
  align-items: center;
}

:is(.\*\:data-\[slot\=select-value\]\:gap-1\.5 > *)[data-slot="select-value"] {
  gap: calc(var(--spacing) * 1.5);
}

.data-open\:animate-in:where([data-open]:not([data-open="false"])) {
  animation: enter var(--tw-animation-duration, var(--tw-duration, .15s))var(--tw-ease, ease)var(--tw-animation-delay, 0s)var(--tw-animation-iteration-count, 1)var(--tw-animation-direction, normal)var(--tw-animation-fill-mode, none);
}

.data-open\:fade-in-0:where([data-open]:not([data-open="false"])) {
  --tw-enter-opacity: 0;
}

.data-open\:zoom-in-95:where([data-open]:not([data-open="false"])) {
  --tw-enter-scale: .95;
}

.\[\&_svg\]\:pointer-events-none svg {
  pointer-events: none;
}

.\[\&_svg\]\:shrink-0 svg {
  flex-shrink: 0;
}

.\[\&_svg\:not\(\[class\*\=\'size-\'\]\)\]\:size-4 svg:not([class*="size-"]) {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

:is(.\*\:\[span\]\:last\:flex > *):is(span):last-child {
  display: flex;
}

:is(.\*\:\[span\]\:last\:items-center > *):is(span):last-child {
  align-items: center;
}

:is(.\*\:\[span\]\:last\:gap-2 > *):is(span):last-child {
  gap: calc(var(--spacing) * 2);
}
```

> **Broken references:** `--tw-border-style`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectLabel,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select"

const northAmerica = [
  { label: "Eastern Standard Time", value: "est" },
  { label: "Central Standard Time", value: "cst" },
  { label: "Mountain Standard Time", value: "mst" },
  { label: "Pacific Standard Time", value: "pst" },
  { label: "Alaska Standard Time", value: "akst" },
  { label: "Hawaii Standard Time", value: "hst" },
]

const europeAfrica = [
  { label: "Greenwich Mean Time", value: "gmt" },
  { label: "Central European Time", value: "cet" },
  { label: "Eastern European Time", value: "eet" },
  { label: "Western European Summer Time", value: "west" },
  { label: "Central Africa Time", value: "cat" },
  { label: "East Africa Time", value: "eat" },
]

const asia = [
  { label: "Moscow Time", value: "msk" },
  { label: "India Standard Time", value: "ist" },
  { label: "China Standard Time", value: "cst_china" },
  { label: "Japan Standard Time", value: "jst" },
  { label: "Korea Standard Time", value: "kst" },
  { label: "Indonesia Central Standard Time", value: "ist_indonesia" },
]

const australiaPacific = [
  { label: "Australian Western Standard Time", value: "awst" },
  { label: "Australian Central Standard Time", value: "acst" },
  { label: "Australian Eastern Standard Time", value: "aest" },
  { label: "New Zealand Standard Time", value: "nzst" },
  { label: "Fiji Time", value: "fjt" },
]

const southAmerica = [
  { label: "Argentina Time", value: "art" },
  { label: "Bolivia Time", value: "bot" },
  { label: "Brasilia Time", value: "brt" },
  { label: "Chile Standard Time", value: "clt" },
]

const items = [
  { label: "Select a timezone", value: null },
  ...northAmerica,
  ...europeAfrica,
  ...asia,
  ...australiaPacific,
  ...southAmerica,
]

export function SelectScrollable() {
  return (
    <Select items={items}>
      <SelectTrigger className="w-full max-w-64">
        <SelectValue />
      </SelectTrigger>
      <SelectContent>
        <SelectGroup>
          <SelectLabel>North America</SelectLabel>
          {northAmerica.map((item) => (
            <SelectItem key={item.value} value={item.value}>
              {item.label}
            </SelectItem>
          ))}
        </SelectGroup>
        <SelectGroup>
          <SelectLabel>Europe & Africa</SelectLabel>
          {europeAfrica.map((item) => (
            <SelectItem key={item.value} value={item.value}>
              {item.label}
            </SelectItem>
          ))}
        </SelectGroup>
        <SelectGroup>
          <SelectLabel>Asia</SelectLabel>
          {asia.map((item) => (
            <SelectItem key={item.value} value={item.value}>
              {item.label}
            </SelectItem>
          ))}
        </SelectGroup>
        <SelectGroup>
          <SelectLabel>Australia & Pacific</SelectLabel>
          {australiaPacific.map((item) => (
            <SelectItem key={item.value} value={item.value}>
              {item.label}
            </SelectItem>
          ))}
        </SelectGroup>
        <SelectGroup>
          <SelectLabel>South America</SelectLabel>
          {southAmerica.map((item) => (
            <SelectItem key={item.value} value={item.value}>
              {item.label}
            </SelectItem>
          ))}
        </SelectGroup>
      </SelectContent>
    </Select>
  )
}
```
