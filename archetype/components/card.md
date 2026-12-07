# Card

Displays a card with header, content, and footer.

Key: `card`

## Default

_variant: default_

```html
<div style="display:flex;width:384px;min-width:min-content;height:357px;">
  <div data-slot="card" data-size="default" class="group/card flex flex-col gap-(--card-spacing) overflow-hidden rounded-xl bg-card py-(--card-spacing) text-sm text-card-foreground ring-1 ring-foreground/10 [--card-spacing:--spacing(4)] has-data-[slot=card-footer]:pb-0 has-[&gt;img:first-child]:pt-0 data-[size=sm]:[--card-spacing:--spacing(3)] data-[size=sm]:has-data-[slot=card-footer]:pb-0 *:[img:first-child]:rounded-t-xl *:[img:last-child]:rounded-b-xl w-full max-w-sm"><div data-slot="card-header" class="group/card-header @container/card-header grid auto-rows-min items-start gap-1 rounded-t-xl px-(--card-spacing) has-data-[slot=card-action]:grid-cols-[1fr_auto] has-data-[slot=card-description]:grid-rows-[auto_auto] [.border-b]:pb-(--card-spacing)"><div data-slot="card-title" class="font-heading text-base leading-snug font-medium group-data-[size=sm]/card:text-sm">Login to your account</div><div data-slot="card-description" class="text-sm text-muted-foreground">Enter your email below to login to your account</div><div data-slot="card-action" class="col-start-2 row-span-2 row-start-1 self-start justify-self-end"><button type="button" tabindex="0" data-slot="button" class="group/button inline-flex shrink-0 items-center justify-center rounded-lg border border-transparent bg-clip-padding text-sm font-medium whitespace-nowrap transition-all outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 active:not-aria-[haspopup]:translate-y-px disabled:pointer-events-none disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 text-primary underline-offset-4 hover:underline h-8 gap-1.5 px-2.5 has-data-[icon=inline-end]:pr-2 has-data-[icon=inline-start]:pl-2">Sign Up</button></div></div><div data-slot="card-content" class="px-(--card-spacing)"><form><div class="flex flex-col gap-6"><div class="grid gap-2"><label data-slot="label" class="flex items-center gap-2 text-sm leading-none font-medium select-none group-data-[disabled=true]:pointer-events-none group-data-[disabled=true]:opacity-50 peer-disabled:cursor-not-allowed peer-disabled:opacity-50" for="email">Email</label><input id="email" data-slot="input" placeholder="m@example.com" required class="h-8 w-full min-w-0 rounded-lg border border-input bg-transparent px-2.5 py-1 text-base transition-colors outline-none file:inline-flex file:h-6 file:border-0 file:bg-transparent file:text-sm file:font-medium file:text-foreground placeholder:text-muted-foreground focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 disabled:pointer-events-none disabled:cursor-not-allowed disabled:bg-input/50 disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 md:text-sm dark:bg-input/30 dark:disabled:bg-input/80 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40" type="email" /></div><div class="grid gap-2"><div class="flex items-center"><label data-slot="label" class="flex items-center gap-2 text-sm leading-none font-medium select-none group-data-[disabled=true]:pointer-events-none group-data-[disabled=true]:opacity-50 peer-disabled:cursor-not-allowed peer-disabled:opacity-50" for="password">Password</label><a href="#" class="ml-auto inline-block text-sm underline-offset-4 hover:underline">Forgot your password?</a></div><input id="password" data-slot="input" required class="h-8 w-full min-w-0 rounded-lg border border-input bg-transparent px-2.5 py-1 text-base transition-colors outline-none file:inline-flex file:h-6 file:border-0 file:bg-transparent file:text-sm file:font-medium file:text-foreground placeholder:text-muted-foreground focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 disabled:pointer-events-none disabled:cursor-not-allowed disabled:bg-input/50 disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 md:text-sm dark:bg-input/30 dark:disabled:bg-input/80 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40" type="password" /></div></div></form></div><div data-slot="card-footer" class="flex items-center rounded-b-xl border-t bg-muted/50 p-(--card-spacing) flex-col gap-2"><button type="submit" tabindex="0" data-slot="button" class="group/button inline-flex shrink-0 items-center justify-center rounded-lg border border-transparent bg-clip-padding text-sm font-medium whitespace-nowrap transition-all outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 active:not-aria-[haspopup]:translate-y-px disabled:pointer-events-none disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 bg-primary text-primary-foreground hover:bg-primary/80 h-8 gap-1.5 px-2.5 has-data-[icon=inline-end]:pr-2 has-data-[icon=inline-start]:pl-2 w-full">Login</button><button type="button" tabindex="0" data-slot="button" class="group/button inline-flex shrink-0 items-center justify-center rounded-lg border bg-clip-padding text-sm font-medium whitespace-nowrap transition-all outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 active:not-aria-[haspopup]:translate-y-px disabled:pointer-events-none disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 border-border bg-background hover:bg-muted hover:text-foreground aria-expanded:bg-muted aria-expanded:text-foreground dark:border-input dark:bg-input/30 dark:hover:bg-input/50 h-8 gap-1.5 px-2.5 has-data-[icon=inline-end]:pr-2 has-data-[icon=inline-start]:pl-2 w-full">Login with Google</button></div></div>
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

.\@container\/card-header {
  container: card-header / inline-size;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.inset-0 {
  inset: 0px;
}

.z-20 {
  z-index: 20;
}

.z-30 {
  z-index: 30;
}

.col-start-2 {
  grid-column-start: 2;
}

.row-span-2 {
  grid-row: span 2 / span 2;
}

.row-start-1 {
  grid-row-start: 1;
}

.ml-auto {
  margin-left: auto;
}

.mx-auto {
  margin-inline: auto;
}

.mt-0\.5 {
  margin-top: calc(var(--spacing) * .5);
}

.flex {
  display: flex;
}

.grid {
  display: grid;
}

.inline-block {
  display: inline-block;
}

.inline-flex {
  display: inline-flex;
}

.size-4 {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

.h-7 {
  height: calc(var(--spacing) * 7);
}

.aspect-video {
  aspect-ratio: var(--aspect-video);
}

.h-5 {
  height: calc(var(--spacing) * 5);
}

.h-8 {
  height: calc(var(--spacing) * 8);
}

.w-fit {
  width: fit-content;
}

.w-full {
  width: 100%;
}

.max-w-sm {
  max-width: var(--container-sm);
}

.min-w-0 {
  min-width: 0px;
}

.max-w-xs {
  max-width: var(--container-xs);
}

.shrink-0 {
  flex-shrink: 0;
}

.auto-rows-min {
  grid-auto-rows: min-content;
}

.flex-col {
  flex-direction: column;
}

.items-center {
  align-items: center;
}

.items-start {
  align-items: flex-start;
}

.justify-center {
  justify-content: center;
}

.gap-\(--card-spacing\) {
  gap: var(--card-spacing);
}

.gap-1 {
  gap: var(--spacing);
}

.gap-1\.5 {
  gap: calc(var(--spacing) * 1.5);
}

.gap-2 {
  gap: calc(var(--spacing) * 2);
}

.gap-6 {
  gap: calc(var(--spacing) * 6);
}

.self-start {
  align-self: flex-start;
}

.justify-self-end {
  justify-self: flex-end;
}

.overflow-hidden {
  overflow: hidden;
}

.rounded-\[min\(var\(--radius-md\)\,12px\)\] {
  border-radius: min(var(--radius-md), var(--radius-md, 12px));
}

.rounded-4xl {
  border-radius: calc(var(--radius) * 2.6);
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-xl {
  border-radius: calc(var(--radius) * 1.4);
}

.rounded-t-xl {
  border-top-left-radius: calc(var(--radius) * 1.4);
  border-top-right-radius: calc(var(--radius) * 1.4);
}

.rounded-b-xl {
  border-bottom-right-radius: calc(var(--radius) * 1.4);
  border-bottom-left-radius: calc(var(--radius) * 1.4);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-t {
  border-top-style: var(--tw-border-style);
  border-top-width: 1px;
}

.border-border {
  border-color: var(--border);
}

.border-input {
  border-color: var(--input);
}

.border-transparent {
  border-color: rgba(0, 0, 0, 0);
}

.bg-background {
  background-color: var(--background);
}

.bg-black\/35 {
  background-color: rgba(0, 0, 0, 0.35);
}

@supports (color: color-mix(in lab, red, red)) {
  .bg-black\/35 {
    background-color: color-mix(in oklab, var(--color-black) 35%, transparent);
  }
}

.bg-card {
  background-color: var(--card);
}

.bg-muted\/50 {
  background-color: var(--muted);
}

@supports (color: color-mix(in lab, red, red)) {
  .bg-muted\/50 {
    background-color: color-mix(in oklab, var(--muted) 50%, transparent);
  }
}

.bg-primary {
  background-color: var(--primary);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.bg-secondary {
  background-color: var(--secondary);
}

.bg-clip-padding {
  background-clip: padding-box;
}

.object-cover {
  object-fit: cover;
}

.p-\(--card-spacing\) {
  padding: var(--card-spacing);
}

.px-\(--card-spacing\) {
  padding-inline: var(--card-spacing);
}

.px-2 {
  padding-inline: calc(var(--spacing) * 2);
}

.px-2\.5 {
  padding-inline: calc(var(--spacing) * 2.5);
}

.py-\(--card-spacing\) {
  padding-block: var(--card-spacing);
}

.py-1 {
  padding-block: var(--spacing);
}

.py-2 {
  padding-block: calc(var(--spacing) * 2);
}

.py-0\.5 {
  padding-block: calc(var(--spacing) * .5);
}

.pt-0 {
  padding-top: 0px;
}

.font-heading {
  font-family: var(--font-sans);
}

.text-base {
  font-size: var(--text-base);
  line-height: var(--tw-leading, var(--text-base--line-height));
}

.text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.leading-none {
  --tw-leading: 1;
  line-height: 1;
}

.text-\[0\.8rem\] {
  font-size: 0.8rem;
}

.text-xs {
  font-size: var(--text-xs);
  line-height: var(--tw-leading, var(--text-xs--line-height));
}

.leading-snug {
  --tw-leading: var(--leading-snug);
  line-height: var(--leading-snug);
}

.font-medium {
  --tw-font-weight: var(--font-weight-medium);
  font-weight: var(--font-weight-medium);
}

.whitespace-nowrap {
  white-space: nowrap;
}

.text-card-foreground {
  color: var(--card-foreground);
}

.text-muted-foreground {
  color: var(--muted-foreground);
}

.text-primary {
  color: var(--primary);
}

.text-primary-foreground {
  color: var(--primary-foreground);
}

.underline-offset-4 {
  text-underline-offset: 4px;
}

.text-secondary-foreground {
  color: var(--secondary-foreground);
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

.brightness-60 {
  --tw-brightness: brightness(60%);
  filter: var(--tw-blur, ) var(--tw-brightness, ) var(--tw-contrast, ) var(--tw-grayscale, ) var(--tw-hue-rotate, ) var(--tw-invert, ) var(--tw-saturate, ) var(--tw-sepia, ) var(--tw-drop-shadow, );
}

.grayscale {
  --tw-grayscale: grayscale(100%);
  filter: var(--tw-blur, ) var(--tw-brightness, ) var(--tw-contrast, ) var(--tw-grayscale, ) var(--tw-hue-rotate, ) var(--tw-invert, ) var(--tw-saturate, ) var(--tw-sepia, ) var(--tw-drop-shadow, );
}

.transition-all {
  transition-property: all;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.transition-colors {
  transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.select-none {
  user-select: none;
}

.\[--card-spacing\:--spacing\(4\)\] {
  --card-spacing: calc(var(--spacing) * 4);
}

.file\:inline-flex::file-selector-button {
  display: inline-flex;
}

.file\:h-6::file-selector-button {
  height: calc(var(--spacing) * 6);
}

.file\:border-0::file-selector-button {
  border-style: var(--tw-border-style);
  border-width: 0px;
}

.file\:bg-transparent::file-selector-button {
  background-color: rgba(0, 0, 0, 0);
}

.file\:text-sm::file-selector-button {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.file\:font-medium::file-selector-button {
  --tw-font-weight: var(--font-weight-medium);
  font-weight: var(--font-weight-medium);
}

.file\:text-foreground::file-selector-button {
  color: var(--foreground);
}

.placeholder\:text-muted-foreground::placeholder {
  color: var(--muted-foreground);
}

@media (hover: hover) {
  .hover\:bg-muted:hover {
    background-color: var(--muted);
  }

  .hover\:bg-primary\/80:hover {
    background-color: var(--primary);
  }

  @supports (color: color-mix(in lab, red, red)) {
    .hover\:bg-primary\/80:hover {
      background-color: color-mix(in oklab, var(--primary) 80%, transparent);
    }
  }

  .hover\:text-foreground:hover {
    color: var(--foreground);
  }

  .hover\:underline:hover {
    text-decoration-line: underline;
  }
}

.group-data-\[size\=sm\]\/card\:text-sm:is(:where(.group\/card)[data-size="sm"] *) {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

@media (hover: hover) {
  .hover\:bg-muted:hover {
    background-color: var(--muted);
  }

  .hover\:bg-primary\/80:hover {
    background-color: var(--primary);
  }

  @supports (color: color-mix(in lab, red, red)) {
    .hover\:bg-primary\/80:hover {
      background-color: color-mix(in oklab, var(--primary) 80%, transparent);
    }
  }

  .hover\:text-foreground:hover {
    color: var(--foreground);
  }
}

@media (hover: hover) {
  .hover\:bg-primary\/80:hover {
    background-color: var(--primary);
  }

  @supports (color: color-mix(in lab, red, red)) {
    .hover\:bg-primary\/80:hover {
      background-color: color-mix(in oklab, var(--primary) 80%, transparent);
    }
  }
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

.focus-visible\:ring-3:focus-visible {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.focus-visible\:ring-3:focus-visible,
.focus-visible\:ring-\[3px\]:focus-visible {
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

.active\:not-aria-\[haspopup\]\:translate-y-px:active:not([aria-haspopup]) {
  --tw-translate-y: 1px;
  translate: var(--tw-translate-x) var(--tw-translate-y);
}

.has-data-\[slot\=card-action\]\:grid-cols-\[1fr_auto\]:has([data-slot="card-action"]) {
  grid-template-columns: 1fr auto;
}

.has-data-\[slot\=card-description\]\:grid-rows-\[auto_auto\]:has([data-slot="card-description"]) {
  grid-template-rows: auto auto;
}

.has-data-\[slot\=card-footer\]\:pb-0:has([data-slot="card-footer"]) {
  padding-bottom: 0px;
}

.md\:text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.data-\[size\=sm\]\:\[--card-spacing\:--spacing\(3\)\][data-size="sm"] {
  --card-spacing: calc(var(--spacing) * 3);
}

.data-\[size\=sm\]\:has-data-\[slot\=card-footer\]\:pb-0[data-size="sm"]:has([data-slot="card-footer"]) {
  padding-bottom: 0px;
}
```

> **Broken references:** `--tw-border-style`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width`, `--tw-translate-x` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import { Button } from "@/components/ui/button"
import {
  Card,
  CardAction,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"

export default function CardDemo() {
  return (
    <Card className="w-full max-w-sm">
      <CardHeader>
        <CardTitle>Login to your account</CardTitle>
        <CardDescription>
          Enter your email below to login to your account
        </CardDescription>
        <CardAction>
          <Button variant="link">Sign Up</Button>
        </CardAction>
      </CardHeader>
      <CardContent>
        <form>
          <div className="flex flex-col gap-6">
            <div className="grid gap-2">
              <Label htmlFor="email">Email</Label>
              <Input
                id="email"
                type="email"
                placeholder="m@example.com"
                required
              />
            </div>
            <div className="grid gap-2">
              <div className="flex items-center">
                <Label htmlFor="password">Password</Label>
                <a
                  href="#"
                  className="ml-auto inline-block text-sm underline-offset-4 hover:underline"
                >
                  Forgot your password?
                </a>
              </div>
              <Input id="password" type="password" required />
            </div>
          </div>
        </form>
      </CardContent>
      <CardFooter className="flex-col gap-2">
        <Button type="submit" className="w-full">
          Login
        </Button>
        <Button variant="outline" className="w-full">
          Login with Google
        </Button>
      </CardFooter>
    </Card>
  )
}
```

## Small

_variant: default · size: sm_

```html
<div style="display:flex;width:320px;min-width:min-content;">
  <div data-slot="card" data-size="sm" class="group/card flex flex-col gap-(--card-spacing) overflow-hidden rounded-xl bg-card py-(--card-spacing) text-sm text-card-foreground ring-1 ring-foreground/10 [--card-spacing:--spacing(4)] has-data-[slot=card-footer]:pb-0 has-[&gt;img:first-child]:pt-0 data-[size=sm]:[--card-spacing:--spacing(3)] data-[size=sm]:has-data-[slot=card-footer]:pb-0 *:[img:first-child]:rounded-t-xl *:[img:last-child]:rounded-b-xl mx-auto w-full max-w-xs"><div data-slot="card-header" class="group/card-header @container/card-header grid auto-rows-min items-start gap-1 rounded-t-xl px-(--card-spacing) has-data-[slot=card-action]:grid-cols-[1fr_auto] has-data-[slot=card-description]:grid-rows-[auto_auto] [.border-b]:pb-(--card-spacing)"><div data-slot="card-title" class="font-heading text-base leading-snug font-medium group-data-[size=sm]/card:text-sm">Scheduled reports</div><div data-slot="card-description" class="text-sm text-muted-foreground">Weekly snapshots. No more manual exports.</div></div><div data-slot="card-content" class="px-(--card-spacing)"><ul class="grid gap-2 py-2 text-sm"><li class="flex gap-2"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-right mt-0.5 size-4 shrink-0 text-muted-foreground" aria-hidden="true"><path d="m9 18 6-6-6-6"></path></svg><span>Choose a schedule (daily, or weekly).</span></li><li class="flex gap-2"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-right mt-0.5 size-4 shrink-0 text-muted-foreground" aria-hidden="true"><path d="m9 18 6-6-6-6"></path></svg><span>Send to channels or specific teammates.</span></li><li class="flex gap-2"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chevron-right mt-0.5 size-4 shrink-0 text-muted-foreground" aria-hidden="true"><path d="m9 18 6-6-6-6"></path></svg><span>Include charts, tables, and key metrics.</span></li></ul></div><div data-slot="card-footer" class="flex items-center rounded-b-xl border-t bg-muted/50 p-(--card-spacing) flex-col gap-2"><button type="button" tabindex="0" data-slot="button" class="group/button inline-flex shrink-0 items-center justify-center border border-transparent bg-clip-padding font-medium whitespace-nowrap transition-all outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 active:not-aria-[haspopup]:translate-y-px disabled:pointer-events-none disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 bg-primary text-primary-foreground hover:bg-primary/80 h-7 gap-1 rounded-[min(var(--radius-md),12px)] px-2.5 text-[0.8rem] in-data-[slot=button-group]:rounded-lg has-data-[icon=inline-end]:pr-1.5 has-data-[icon=inline-start]:pl-1.5 [&amp;_svg:not([class*='size-'])]:size-3.5 w-full">Set up scheduled reports</button><button type="button" tabindex="0" data-slot="button" class="group/button inline-flex shrink-0 items-center justify-center border bg-clip-padding font-medium whitespace-nowrap transition-all outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 active:not-aria-[haspopup]:translate-y-px disabled:pointer-events-none disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 border-border bg-background hover:bg-muted hover:text-foreground aria-expanded:bg-muted aria-expanded:text-foreground dark:border-input dark:bg-input/30 dark:hover:bg-input/50 h-7 gap-1 rounded-[min(var(--radius-md),12px)] px-2.5 text-[0.8rem] in-data-[slot=button-group]:rounded-lg has-data-[icon=inline-end]:pr-1.5 has-data-[icon=inline-start]:pl-1.5 [&amp;_svg:not([class*='size-'])]:size-3.5 w-full">See what's new</button></div></div>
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

.\@container\/card-header {
  container: card-header / inline-size;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.inset-0 {
  inset: 0px;
}

.z-20 {
  z-index: 20;
}

.z-30 {
  z-index: 30;
}

.col-start-2 {
  grid-column-start: 2;
}

.row-span-2 {
  grid-row: span 2 / span 2;
}

.row-start-1 {
  grid-row-start: 1;
}

.ml-auto {
  margin-left: auto;
}

.mx-auto {
  margin-inline: auto;
}

.mt-0\.5 {
  margin-top: calc(var(--spacing) * .5);
}

.flex {
  display: flex;
}

.grid {
  display: grid;
}

.inline-block {
  display: inline-block;
}

.inline-flex {
  display: inline-flex;
}

.size-4 {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

.h-7 {
  height: calc(var(--spacing) * 7);
}

.aspect-video {
  aspect-ratio: var(--aspect-video);
}

.h-5 {
  height: calc(var(--spacing) * 5);
}

.h-8 {
  height: calc(var(--spacing) * 8);
}

.w-fit {
  width: fit-content;
}

.w-full {
  width: 100%;
}

.max-w-sm {
  max-width: var(--container-sm);
}

.min-w-0 {
  min-width: 0px;
}

.max-w-xs {
  max-width: var(--container-xs);
}

.shrink-0 {
  flex-shrink: 0;
}

.auto-rows-min {
  grid-auto-rows: min-content;
}

.flex-col {
  flex-direction: column;
}

.items-center {
  align-items: center;
}

.items-start {
  align-items: flex-start;
}

.justify-center {
  justify-content: center;
}

.gap-\(--card-spacing\) {
  gap: var(--card-spacing);
}

.gap-1 {
  gap: var(--spacing);
}

.gap-1\.5 {
  gap: calc(var(--spacing) * 1.5);
}

.gap-2 {
  gap: calc(var(--spacing) * 2);
}

.gap-6 {
  gap: calc(var(--spacing) * 6);
}

.self-start {
  align-self: flex-start;
}

.justify-self-end {
  justify-self: flex-end;
}

.overflow-hidden {
  overflow: hidden;
}

.rounded-\[min\(var\(--radius-md\)\,12px\)\] {
  border-radius: min(var(--radius-md), var(--radius-md, 12px));
}

.rounded-4xl {
  border-radius: calc(var(--radius) * 2.6);
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-xl {
  border-radius: calc(var(--radius) * 1.4);
}

.rounded-t-xl {
  border-top-left-radius: calc(var(--radius) * 1.4);
  border-top-right-radius: calc(var(--radius) * 1.4);
}

.rounded-b-xl {
  border-bottom-right-radius: calc(var(--radius) * 1.4);
  border-bottom-left-radius: calc(var(--radius) * 1.4);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-t {
  border-top-style: var(--tw-border-style);
  border-top-width: 1px;
}

.border-border {
  border-color: var(--border);
}

.border-input {
  border-color: var(--input);
}

.border-transparent {
  border-color: rgba(0, 0, 0, 0);
}

.bg-background {
  background-color: var(--background);
}

.bg-black\/35 {
  background-color: rgba(0, 0, 0, 0.35);
}

@supports (color: color-mix(in lab, red, red)) {
  .bg-black\/35 {
    background-color: color-mix(in oklab, var(--color-black) 35%, transparent);
  }
}

.bg-card {
  background-color: var(--card);
}

.bg-muted\/50 {
  background-color: var(--muted);
}

@supports (color: color-mix(in lab, red, red)) {
  .bg-muted\/50 {
    background-color: color-mix(in oklab, var(--muted) 50%, transparent);
  }
}

.bg-primary {
  background-color: var(--primary);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.bg-secondary {
  background-color: var(--secondary);
}

.bg-clip-padding {
  background-clip: padding-box;
}

.object-cover {
  object-fit: cover;
}

.p-\(--card-spacing\) {
  padding: var(--card-spacing);
}

.px-\(--card-spacing\) {
  padding-inline: var(--card-spacing);
}

.px-2 {
  padding-inline: calc(var(--spacing) * 2);
}

.px-2\.5 {
  padding-inline: calc(var(--spacing) * 2.5);
}

.py-\(--card-spacing\) {
  padding-block: var(--card-spacing);
}

.py-1 {
  padding-block: var(--spacing);
}

.py-2 {
  padding-block: calc(var(--spacing) * 2);
}

.py-0\.5 {
  padding-block: calc(var(--spacing) * .5);
}

.pt-0 {
  padding-top: 0px;
}

.font-heading {
  font-family: var(--font-sans);
}

.text-base {
  font-size: var(--text-base);
  line-height: var(--tw-leading, var(--text-base--line-height));
}

.text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.leading-none {
  --tw-leading: 1;
  line-height: 1;
}

.text-\[0\.8rem\] {
  font-size: 0.8rem;
}

.text-xs {
  font-size: var(--text-xs);
  line-height: var(--tw-leading, var(--text-xs--line-height));
}

.leading-snug {
  --tw-leading: var(--leading-snug);
  line-height: var(--leading-snug);
}

.font-medium {
  --tw-font-weight: var(--font-weight-medium);
  font-weight: var(--font-weight-medium);
}

.whitespace-nowrap {
  white-space: nowrap;
}

.text-card-foreground {
  color: var(--card-foreground);
}

.text-muted-foreground {
  color: var(--muted-foreground);
}

.text-primary {
  color: var(--primary);
}

.text-primary-foreground {
  color: var(--primary-foreground);
}

.underline-offset-4 {
  text-underline-offset: 4px;
}

.text-secondary-foreground {
  color: var(--secondary-foreground);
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

.brightness-60 {
  --tw-brightness: brightness(60%);
  filter: var(--tw-blur, ) var(--tw-brightness, ) var(--tw-contrast, ) var(--tw-grayscale, ) var(--tw-hue-rotate, ) var(--tw-invert, ) var(--tw-saturate, ) var(--tw-sepia, ) var(--tw-drop-shadow, );
}

.grayscale {
  --tw-grayscale: grayscale(100%);
  filter: var(--tw-blur, ) var(--tw-brightness, ) var(--tw-contrast, ) var(--tw-grayscale, ) var(--tw-hue-rotate, ) var(--tw-invert, ) var(--tw-saturate, ) var(--tw-sepia, ) var(--tw-drop-shadow, );
}

.transition-all {
  transition-property: all;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.transition-colors {
  transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.select-none {
  user-select: none;
}

.\[--card-spacing\:--spacing\(4\)\] {
  --card-spacing: calc(var(--spacing) * 4);
}

.file\:inline-flex::file-selector-button {
  display: inline-flex;
}

.file\:h-6::file-selector-button {
  height: calc(var(--spacing) * 6);
}

.file\:border-0::file-selector-button {
  border-style: var(--tw-border-style);
  border-width: 0px;
}

.file\:bg-transparent::file-selector-button {
  background-color: rgba(0, 0, 0, 0);
}

.file\:text-sm::file-selector-button {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.file\:font-medium::file-selector-button {
  --tw-font-weight: var(--font-weight-medium);
  font-weight: var(--font-weight-medium);
}

.file\:text-foreground::file-selector-button {
  color: var(--foreground);
}

.placeholder\:text-muted-foreground::placeholder {
  color: var(--muted-foreground);
}

@media (hover: hover) {
  .hover\:bg-muted:hover {
    background-color: var(--muted);
  }

  .hover\:bg-primary\/80:hover {
    background-color: var(--primary);
  }

  @supports (color: color-mix(in lab, red, red)) {
    .hover\:bg-primary\/80:hover {
      background-color: color-mix(in oklab, var(--primary) 80%, transparent);
    }
  }

  .hover\:text-foreground:hover {
    color: var(--foreground);
  }

  .hover\:underline:hover {
    text-decoration-line: underline;
  }
}

.group-data-\[size\=sm\]\/card\:text-sm:is(:where(.group\/card)[data-size="sm"] *) {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

@media (hover: hover) {
  .hover\:bg-muted:hover {
    background-color: var(--muted);
  }

  .hover\:bg-primary\/80:hover {
    background-color: var(--primary);
  }

  @supports (color: color-mix(in lab, red, red)) {
    .hover\:bg-primary\/80:hover {
      background-color: color-mix(in oklab, var(--primary) 80%, transparent);
    }
  }

  .hover\:text-foreground:hover {
    color: var(--foreground);
  }
}

@media (hover: hover) {
  .hover\:bg-primary\/80:hover {
    background-color: var(--primary);
  }

  @supports (color: color-mix(in lab, red, red)) {
    .hover\:bg-primary\/80:hover {
      background-color: color-mix(in oklab, var(--primary) 80%, transparent);
    }
  }
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

.focus-visible\:ring-3:focus-visible {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.focus-visible\:ring-3:focus-visible,
.focus-visible\:ring-\[3px\]:focus-visible {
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

.active\:not-aria-\[haspopup\]\:translate-y-px:active:not([aria-haspopup]) {
  --tw-translate-y: 1px;
  translate: var(--tw-translate-x) var(--tw-translate-y);
}

.has-data-\[slot\=card-action\]\:grid-cols-\[1fr_auto\]:has([data-slot="card-action"]) {
  grid-template-columns: 1fr auto;
}

.has-data-\[slot\=card-description\]\:grid-rows-\[auto_auto\]:has([data-slot="card-description"]) {
  grid-template-rows: auto auto;
}

.has-data-\[slot\=card-footer\]\:pb-0:has([data-slot="card-footer"]) {
  padding-bottom: 0px;
}

.md\:text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.data-\[size\=sm\]\:\[--card-spacing\:--spacing\(3\)\][data-size="sm"] {
  --card-spacing: calc(var(--spacing) * 3);
}

.data-\[size\=sm\]\:has-data-\[slot\=card-footer\]\:pb-0[data-size="sm"]:has([data-slot="card-footer"]) {
  padding-bottom: 0px;
}
```

> **Broken references:** `--tw-border-style`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width`, `--tw-translate-x` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import { ChevronRightIcon } from "lucide-react"

import { Button } from "@/components/ui/button"
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card"

export function CardSmall() {
  const featureName = "Scheduled reports"

  return (
    <Card size="sm" className="mx-auto w-full max-w-xs">
      <CardHeader>
        <CardTitle>{featureName}</CardTitle>
        <CardDescription>
          Weekly snapshots. No more manual exports.
        </CardDescription>
      </CardHeader>
      <CardContent>
        <ul className="grid gap-2 py-2 text-sm">
          <li className="flex gap-2">
            <ChevronRightIcon className="mt-0.5 size-4 shrink-0 text-muted-foreground" />
            <span>Choose a schedule (daily, or weekly).</span>
          </li>
          <li className="flex gap-2">
            <ChevronRightIcon className="mt-0.5 size-4 shrink-0 text-muted-foreground" />
            <span>Send to channels or specific teammates.</span>
          </li>
          <li className="flex gap-2">
            <ChevronRightIcon className="mt-0.5 size-4 shrink-0 text-muted-foreground" />
            <span>Include charts, tables, and key metrics.</span>
          </li>
        </ul>
      </CardContent>
      <CardFooter className="flex-col gap-2">
        <Button size="sm" className="w-full">
          Set up scheduled reports
        </Button>
        <Button variant="outline" size="sm" className="w-full">
          See what&apos;s new
        </Button>
      </CardFooter>
    </Card>
  )
}
```

## Image

_variant: image_

```html
<div style="display:flex;width:384px;min-width:min-content;height:379px;">
  <div data-slot="card" data-size="default" class="group/card flex flex-col gap-(--card-spacing) overflow-hidden rounded-xl bg-card py-(--card-spacing) text-sm text-card-foreground ring-1 ring-foreground/10 [--card-spacing:--spacing(4)] has-data-[slot=card-footer]:pb-0 has-[&gt;img:first-child]:pt-0 data-[size=sm]:[--card-spacing:--spacing(3)] data-[size=sm]:has-data-[slot=card-footer]:pb-0 *:[img:first-child]:rounded-t-xl *:[img:last-child]:rounded-b-xl relative mx-auto w-full max-w-sm pt-0"><div class="absolute inset-0 z-30 aspect-video bg-black/35"></div><img alt="Event cover" class="relative z-20 aspect-video w-full object-cover brightness-60 grayscale dark:brightness-40" src="https://avatar.vercel.sh/shadcn1" /><div data-slot="card-header" class="group/card-header @container/card-header grid auto-rows-min items-start gap-1 rounded-t-xl px-(--card-spacing) has-data-[slot=card-action]:grid-cols-[1fr_auto] has-data-[slot=card-description]:grid-rows-[auto_auto] [.border-b]:pb-(--card-spacing)"><div data-slot="card-action" class="col-start-2 row-span-2 row-start-1 self-start justify-self-end"><span data-slot="badge" data-variant="secondary" class="group/badge inline-flex h-5 w-fit shrink-0 items-center justify-center gap-1 overflow-hidden rounded-4xl border border-transparent px-2 py-0.5 text-xs font-medium whitespace-nowrap transition-all focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 has-data-[icon=inline-end]:pr-1.5 has-data-[icon=inline-start]:pl-1.5 aria-invalid:border-destructive aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 [&amp;&gt;svg]:pointer-events-none [&amp;&gt;svg]:size-3! bg-secondary text-secondary-foreground [a]:hover:bg-secondary/80">Featured</span></div><div data-slot="card-title" class="font-heading text-base leading-snug font-medium group-data-[size=sm]/card:text-sm">Design systems meetup</div><div data-slot="card-description" class="text-sm text-muted-foreground">A practical talk on component APIs, accessibility, and shipping faster.</div></div><div data-slot="card-footer" class="flex items-center rounded-b-xl border-t bg-muted/50 p-(--card-spacing)"><button type="button" tabindex="0" data-slot="button" class="group/button inline-flex shrink-0 items-center justify-center rounded-lg border border-transparent bg-clip-padding text-sm font-medium whitespace-nowrap transition-all outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 active:not-aria-[haspopup]:translate-y-px disabled:pointer-events-none disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 bg-primary text-primary-foreground hover:bg-primary/80 h-8 gap-1.5 px-2.5 has-data-[icon=inline-end]:pr-2 has-data-[icon=inline-start]:pl-2 w-full">View Event</button></div></div>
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

.\@container\/card-header {
  container: card-header / inline-size;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.inset-0 {
  inset: 0px;
}

.z-20 {
  z-index: 20;
}

.z-30 {
  z-index: 30;
}

.col-start-2 {
  grid-column-start: 2;
}

.row-span-2 {
  grid-row: span 2 / span 2;
}

.row-start-1 {
  grid-row-start: 1;
}

.ml-auto {
  margin-left: auto;
}

.mx-auto {
  margin-inline: auto;
}

.mt-0\.5 {
  margin-top: calc(var(--spacing) * .5);
}

.flex {
  display: flex;
}

.grid {
  display: grid;
}

.inline-block {
  display: inline-block;
}

.inline-flex {
  display: inline-flex;
}

.size-4 {
  width: calc(var(--spacing) * 4);
  height: calc(var(--spacing) * 4);
}

.h-7 {
  height: calc(var(--spacing) * 7);
}

.aspect-video {
  aspect-ratio: var(--aspect-video);
}

.h-5 {
  height: calc(var(--spacing) * 5);
}

.h-8 {
  height: calc(var(--spacing) * 8);
}

.w-fit {
  width: fit-content;
}

.w-full {
  width: 100%;
}

.max-w-sm {
  max-width: var(--container-sm);
}

.min-w-0 {
  min-width: 0px;
}

.max-w-xs {
  max-width: var(--container-xs);
}

.shrink-0 {
  flex-shrink: 0;
}

.auto-rows-min {
  grid-auto-rows: min-content;
}

.flex-col {
  flex-direction: column;
}

.items-center {
  align-items: center;
}

.items-start {
  align-items: flex-start;
}

.justify-center {
  justify-content: center;
}

.gap-\(--card-spacing\) {
  gap: var(--card-spacing);
}

.gap-1 {
  gap: var(--spacing);
}

.gap-1\.5 {
  gap: calc(var(--spacing) * 1.5);
}

.gap-2 {
  gap: calc(var(--spacing) * 2);
}

.gap-6 {
  gap: calc(var(--spacing) * 6);
}

.self-start {
  align-self: flex-start;
}

.justify-self-end {
  justify-self: flex-end;
}

.overflow-hidden {
  overflow: hidden;
}

.rounded-\[min\(var\(--radius-md\)\,12px\)\] {
  border-radius: min(var(--radius-md), var(--radius-md, 12px));
}

.rounded-4xl {
  border-radius: calc(var(--radius) * 2.6);
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-xl {
  border-radius: calc(var(--radius) * 1.4);
}

.rounded-t-xl {
  border-top-left-radius: calc(var(--radius) * 1.4);
  border-top-right-radius: calc(var(--radius) * 1.4);
}

.rounded-b-xl {
  border-bottom-right-radius: calc(var(--radius) * 1.4);
  border-bottom-left-radius: calc(var(--radius) * 1.4);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-t {
  border-top-style: var(--tw-border-style);
  border-top-width: 1px;
}

.border-border {
  border-color: var(--border);
}

.border-input {
  border-color: var(--input);
}

.border-transparent {
  border-color: rgba(0, 0, 0, 0);
}

.bg-background {
  background-color: var(--background);
}

.bg-black\/35 {
  background-color: rgba(0, 0, 0, 0.35);
}

@supports (color: color-mix(in lab, red, red)) {
  .bg-black\/35 {
    background-color: color-mix(in oklab, var(--color-black) 35%, transparent);
  }
}

.bg-card {
  background-color: var(--card);
}

.bg-muted\/50 {
  background-color: var(--muted);
}

@supports (color: color-mix(in lab, red, red)) {
  .bg-muted\/50 {
    background-color: color-mix(in oklab, var(--muted) 50%, transparent);
  }
}

.bg-primary {
  background-color: var(--primary);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.bg-secondary {
  background-color: var(--secondary);
}

.bg-clip-padding {
  background-clip: padding-box;
}

.object-cover {
  object-fit: cover;
}

.p-\(--card-spacing\) {
  padding: var(--card-spacing);
}

.px-\(--card-spacing\) {
  padding-inline: var(--card-spacing);
}

.px-2 {
  padding-inline: calc(var(--spacing) * 2);
}

.px-2\.5 {
  padding-inline: calc(var(--spacing) * 2.5);
}

.py-\(--card-spacing\) {
  padding-block: var(--card-spacing);
}

.py-1 {
  padding-block: var(--spacing);
}

.py-2 {
  padding-block: calc(var(--spacing) * 2);
}

.py-0\.5 {
  padding-block: calc(var(--spacing) * .5);
}

.pt-0 {
  padding-top: 0px;
}

.font-heading {
  font-family: var(--font-sans);
}

.text-base {
  font-size: var(--text-base);
  line-height: var(--tw-leading, var(--text-base--line-height));
}

.text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.leading-none {
  --tw-leading: 1;
  line-height: 1;
}

.text-\[0\.8rem\] {
  font-size: 0.8rem;
}

.text-xs {
  font-size: var(--text-xs);
  line-height: var(--tw-leading, var(--text-xs--line-height));
}

.leading-snug {
  --tw-leading: var(--leading-snug);
  line-height: var(--leading-snug);
}

.font-medium {
  --tw-font-weight: var(--font-weight-medium);
  font-weight: var(--font-weight-medium);
}

.whitespace-nowrap {
  white-space: nowrap;
}

.text-card-foreground {
  color: var(--card-foreground);
}

.text-muted-foreground {
  color: var(--muted-foreground);
}

.text-primary {
  color: var(--primary);
}

.text-primary-foreground {
  color: var(--primary-foreground);
}

.underline-offset-4 {
  text-underline-offset: 4px;
}

.text-secondary-foreground {
  color: var(--secondary-foreground);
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

.brightness-60 {
  --tw-brightness: brightness(60%);
  filter: var(--tw-blur, ) var(--tw-brightness, ) var(--tw-contrast, ) var(--tw-grayscale, ) var(--tw-hue-rotate, ) var(--tw-invert, ) var(--tw-saturate, ) var(--tw-sepia, ) var(--tw-drop-shadow, );
}

.grayscale {
  --tw-grayscale: grayscale(100%);
  filter: var(--tw-blur, ) var(--tw-brightness, ) var(--tw-contrast, ) var(--tw-grayscale, ) var(--tw-hue-rotate, ) var(--tw-invert, ) var(--tw-saturate, ) var(--tw-sepia, ) var(--tw-drop-shadow, );
}

.transition-all {
  transition-property: all;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.transition-colors {
  transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.select-none {
  user-select: none;
}

.\[--card-spacing\:--spacing\(4\)\] {
  --card-spacing: calc(var(--spacing) * 4);
}

.file\:inline-flex::file-selector-button {
  display: inline-flex;
}

.file\:h-6::file-selector-button {
  height: calc(var(--spacing) * 6);
}

.file\:border-0::file-selector-button {
  border-style: var(--tw-border-style);
  border-width: 0px;
}

.file\:bg-transparent::file-selector-button {
  background-color: rgba(0, 0, 0, 0);
}

.file\:text-sm::file-selector-button {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.file\:font-medium::file-selector-button {
  --tw-font-weight: var(--font-weight-medium);
  font-weight: var(--font-weight-medium);
}

.file\:text-foreground::file-selector-button {
  color: var(--foreground);
}

.placeholder\:text-muted-foreground::placeholder {
  color: var(--muted-foreground);
}

@media (hover: hover) {
  .hover\:bg-muted:hover {
    background-color: var(--muted);
  }

  .hover\:bg-primary\/80:hover {
    background-color: var(--primary);
  }

  @supports (color: color-mix(in lab, red, red)) {
    .hover\:bg-primary\/80:hover {
      background-color: color-mix(in oklab, var(--primary) 80%, transparent);
    }
  }

  .hover\:text-foreground:hover {
    color: var(--foreground);
  }

  .hover\:underline:hover {
    text-decoration-line: underline;
  }
}

.group-data-\[size\=sm\]\/card\:text-sm:is(:where(.group\/card)[data-size="sm"] *) {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

@media (hover: hover) {
  .hover\:bg-muted:hover {
    background-color: var(--muted);
  }

  .hover\:bg-primary\/80:hover {
    background-color: var(--primary);
  }

  @supports (color: color-mix(in lab, red, red)) {
    .hover\:bg-primary\/80:hover {
      background-color: color-mix(in oklab, var(--primary) 80%, transparent);
    }
  }

  .hover\:text-foreground:hover {
    color: var(--foreground);
  }
}

@media (hover: hover) {
  .hover\:bg-primary\/80:hover {
    background-color: var(--primary);
  }

  @supports (color: color-mix(in lab, red, red)) {
    .hover\:bg-primary\/80:hover {
      background-color: color-mix(in oklab, var(--primary) 80%, transparent);
    }
  }
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

.focus-visible\:ring-3:focus-visible {
  --tw-ring-shadow: var(--tw-ring-inset, ) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.focus-visible\:ring-3:focus-visible,
.focus-visible\:ring-\[3px\]:focus-visible {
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

.active\:not-aria-\[haspopup\]\:translate-y-px:active:not([aria-haspopup]) {
  --tw-translate-y: 1px;
  translate: var(--tw-translate-x) var(--tw-translate-y);
}

.has-data-\[slot\=card-action\]\:grid-cols-\[1fr_auto\]:has([data-slot="card-action"]) {
  grid-template-columns: 1fr auto;
}

.has-data-\[slot\=card-description\]\:grid-rows-\[auto_auto\]:has([data-slot="card-description"]) {
  grid-template-rows: auto auto;
}

.has-data-\[slot\=card-footer\]\:pb-0:has([data-slot="card-footer"]) {
  padding-bottom: 0px;
}

.md\:text-sm {
  font-size: var(--text-sm);
  line-height: var(--tw-leading, var(--text-sm--line-height));
}

.data-\[size\=sm\]\:\[--card-spacing\:--spacing\(3\)\][data-size="sm"] {
  --card-spacing: calc(var(--spacing) * 3);
}

.data-\[size\=sm\]\:has-data-\[slot\=card-footer\]\:pb-0[data-size="sm"]:has([data-slot="card-footer"]) {
  padding-bottom: 0px;
}
```

> **Broken references:** `--tw-border-style`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width`, `--tw-translate-x` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import { Badge } from "@/components/ui/badge"
import { Button } from "@/components/ui/button"
import {
  Card,
  CardAction,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card"

export function CardImage() {
  return (
    <Card className="relative mx-auto w-full max-w-sm pt-0">
      <div className="absolute inset-0 z-30 aspect-video bg-black/35" />
      <img
        src="https://avatar.vercel.sh/shadcn1"
        alt="Event cover"
        className="relative z-20 aspect-video w-full object-cover brightness-60 grayscale dark:brightness-40"
      />
      <CardHeader>
        <CardAction>
          <Badge variant="secondary">Featured</Badge>
        </CardAction>
        <CardTitle>Design systems meetup</CardTitle>
        <CardDescription>
          A practical talk on component APIs, accessibility, and shipping
          faster.
        </CardDescription>
      </CardHeader>
      <CardFooter>
        <Button className="w-full">View Event</Button>
      </CardFooter>
    </Card>
  )
}
```
