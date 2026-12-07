# Tabs

A set of layered sections of content, known as tab panels, displayed one at a time.

Key: `tabs`

## Default

_variant: default_

```html
<div style="display:flex;width:400px;min-width:min-content;">
  <div data-orientation="horizontal" data-activation-direction="none" data-slot="tabs" class="group/tabs flex gap-2 data-horizontal:flex-col w-[400px]"><div data-orientation="horizontal" data-activation-direction="none" role="tablist" data-slot="tabs-list" data-variant="default" class="group/tabs-list inline-flex w-fit items-center justify-center rounded-lg p-[3px] text-muted-foreground group-data-horizontal/tabs:h-8 group-data-vertical/tabs:h-fit group-data-vertical/tabs:flex-col data-[variant=line]:rounded-none bg-muted"><button type="button" data-active data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="0" role="tab" aria-selected="true" id="base-ui-_r_0_" data-composite-item-active data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100" aria-controls="base-ui-_r_4_">Overview</button><button type="button" data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="-1" role="tab" aria-selected="false" id="base-ui-_r_1_" data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Analytics</button><button type="button" data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="-1" role="tab" aria-selected="false" id="base-ui-_r_2_" data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Reports</button><button type="button" data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="-1" role="tab" aria-selected="false" id="base-ui-_r_3_" data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Settings</button></div><div data-orientation="horizontal" data-activation-direction="none" id="base-ui-_r_4_" role="tabpanel" tabindex="0" data-index="0" data-slot="tabs-content" class="flex-1 text-sm outline-none" aria-labelledby="base-ui-_r_0_"><div data-slot="card" data-size="default" class="group/card flex flex-col gap-(--card-spacing) overflow-hidden rounded-xl bg-card py-(--card-spacing) text-sm text-card-foreground ring-1 ring-foreground/10 [--card-spacing:--spacing(4)] has-data-[slot=card-footer]:pb-0 has-[&gt;img:first-child]:pt-0 data-[size=sm]:[--card-spacing:--spacing(3)] data-[size=sm]:has-data-[slot=card-footer]:pb-0 *:[img:first-child]:rounded-t-xl *:[img:last-child]:rounded-b-xl"><div data-slot="card-header" class="group/card-header @container/card-header grid auto-rows-min items-start gap-1 rounded-t-xl px-(--card-spacing) has-data-[slot=card-action]:grid-cols-[1fr_auto] has-data-[slot=card-description]:grid-rows-[auto_auto] [.border-b]:pb-(--card-spacing)"><div data-slot="card-title" class="font-heading text-base leading-snug font-medium group-data-[size=sm]/card:text-sm">Overview</div><div data-slot="card-description" class="text-sm text-muted-foreground">View your key metrics and recent project activity. Track progress across all your active projects.</div></div><div data-slot="card-content" class="px-(--card-spacing) text-sm text-muted-foreground">You have 12 active projects and 3 pending tasks.</div></div></div></div>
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

.relative {
  position: relative;
}

.flex {
  display: flex;
}

.grid {
  display: grid;
}

.inline-flex {
  display: inline-flex;
}

.h-\[calc\(100\%-1px\)\] {
  height: calc(100% - 1px);
}

.w-\[400px\] {
  width: 400px;
}

.w-fit {
  width: fit-content;
}

.flex-1 {
  flex: 1 1 0%;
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

.overflow-hidden {
  overflow: hidden;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.rounded-xl {
  border-radius: calc(var(--radius) * 1.4);
}

.rounded-t-xl {
  border-top-left-radius: calc(var(--radius) * 1.4);
  border-top-right-radius: calc(var(--radius) * 1.4);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-transparent {
  border-color: rgba(0, 0, 0, 0);
}

.bg-card {
  background-color: var(--card);
}

.bg-muted {
  background-color: var(--muted);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-\[3px\] {
  padding: 3px;
}

.px-\(--card-spacing\) {
  padding-inline: var(--card-spacing);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-\(--card-spacing\) {
  padding-block: var(--card-spacing);
}

.py-0\.5 {
  padding-block: calc(var(--spacing) * .5);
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

.text-foreground\/60 {
  color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .text-foreground\/60 {
    color: color-mix(in oklab, var(--foreground) 60%, transparent);
  }
}

.text-muted-foreground {
  color: var(--muted-foreground);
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

.transition-all {
  transition-property: all;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.\[--card-spacing\:--spacing\(4\)\] {
  --card-spacing: calc(var(--spacing) * 4);
}

.group-data-\[variant\=line\]\/tabs-list\:bg-transparent:is(:where(.group\/tabs-list)[data-variant="line"] *) {
  background-color: rgba(0, 0, 0, 0);
}

.group-data-horizontal\/tabs\:h-8:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *) {
  height: calc(var(--spacing) * 8);
}

.group-data-vertical\/tabs\:h-fit:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  height: fit-content;
}

.group-data-vertical\/tabs\:w-full:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  width: 100%;
}

.group-data-vertical\/tabs\:flex-col:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  flex-direction: column;
}

.group-data-vertical\/tabs\:justify-start:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  justify-content: flex-start;
}

.after\:absolute::after {
  content: var(--tw-content);
  position: absolute;
}

.after\:bg-foreground::after {
  content: var(--tw-content);
  background-color: var(--foreground);
}

.after\:opacity-0::after {
  content: var(--tw-content);
  opacity: 0;
}

.after\:transition-opacity::after {
  content: var(--tw-content);
  transition-property: opacity;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.group-data-horizontal\/tabs\:after\:inset-x-0:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  inset-inline: 0px;
}

.group-data-horizontal\/tabs\:after\:bottom-\[-5px\]:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  bottom: -5px;
}

.group-data-horizontal\/tabs\:after\:h-0\.5:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  height: calc(var(--spacing) * .5);
}

.group-data-vertical\/tabs\:after\:inset-y-0:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  inset-block: 0px;
}

.group-data-vertical\/tabs\:after\:-right-1:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  right: calc(var(--spacing) * -1);
}

.group-data-vertical\/tabs\:after\:w-0\.5:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  width: calc(var(--spacing) * .5);
}

@media (hover: hover) {
  .hover\:text-foreground:hover {
    color: var(--foreground);
  }
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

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

.focus-visible\:outline-1:focus-visible {
  outline-style: var(--tw-outline-style);
  outline-width: 1px;
}

.focus-visible\:outline-ring:focus-visible {
  outline-color: var(--ring);
}

.has-data-\[slot\=card-description\]\:grid-rows-\[auto_auto\]:has([data-slot="card-description"]) {
  grid-template-rows: auto auto;
}

.data-\[variant\=line\]\:rounded-none[data-variant="line"] {
  border-radius: 0px;
}

.aria-disabled\:pointer-events-none[aria-disabled="true"] {
  pointer-events: none;
}

.aria-disabled\:opacity-50[aria-disabled="true"] {
  opacity: 0.5;
}

.data-active\:bg-background:where([data-active]:not([data-active="false"])) {
  background-color: var(--background);
}

.data-active\:text-foreground:where([data-active]:not([data-active="false"])) {
  color: var(--foreground);
}

.group-data-\[variant\=default\]\/tabs-list\:data-active\:shadow-sm:is(:where(.group\/tabs-list)[data-variant="default"] *):where([data-active]:not([data-active="false"])) {
  --tw-shadow: 0 1px 3px 0 var(--tw-shadow-color, #0000001a), 0 1px 2px -1px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.group-data-\[variant\=line\]\/tabs-list\:data-active\:bg-transparent:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])) {
  background-color: rgba(0, 0, 0, 0);
}

.group-data-\[variant\=line\]\/tabs-list\:data-active\:shadow-none:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])) {
  --tw-shadow: 0 0 #0000;
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is(.group-data-\[variant\=line\]\/tabs-list\:data-active\:after\:opacity-100:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-state="active"]), .group-data-\[variant\=line\]\/tabs-list\:data-active\:after\:opacity-100:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])))::after {
  content: var(--tw-content);
  opacity: 1;
}

.data-horizontal\:flex-col:where([data-orientation="horizontal"]) {
  flex-direction: column;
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
```

> **Broken references:** `--tw-border-style`, `--tw-content`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import {
  Card,
  CardContent,
  CardDescription,
  CardHeader,
  CardTitle,
} from "@/components/ui/card"
import {
  Tabs,
  TabsContent,
  TabsList,
  TabsTrigger,
} from "@/components/ui/tabs"

export function TabsDemo() {
  return (
    <Tabs defaultValue="overview" className="w-[400px]">
      <TabsList>
        <TabsTrigger value="overview">Overview</TabsTrigger>
        <TabsTrigger value="analytics">Analytics</TabsTrigger>
        <TabsTrigger value="reports">Reports</TabsTrigger>
        <TabsTrigger value="settings">Settings</TabsTrigger>
      </TabsList>
      <TabsContent value="overview">
        <Card>
          <CardHeader>
            <CardTitle>Overview</CardTitle>
            <CardDescription>
              View your key metrics and recent project activity. Track progress
              across all your active projects.
            </CardDescription>
          </CardHeader>
          <CardContent className="text-sm text-muted-foreground">
            You have 12 active projects and 3 pending tasks.
          </CardContent>
        </Card>
      </TabsContent>
      <TabsContent value="analytics">
        <Card>
          <CardHeader>
            <CardTitle>Analytics</CardTitle>
            <CardDescription>
              Track performance and user engagement metrics. Monitor trends and
              identify growth opportunities.
            </CardDescription>
          </CardHeader>
          <CardContent className="text-sm text-muted-foreground">
            Page views are up 25% compared to last month.
          </CardContent>
        </Card>
      </TabsContent>
      <TabsContent value="reports">
        <Card>
          <CardHeader>
            <CardTitle>Reports</CardTitle>
            <CardDescription>
              Generate and download your detailed reports. Export data in
              multiple formats for analysis.
            </CardDescription>
          </CardHeader>
          <CardContent className="text-sm text-muted-foreground">
            You have 5 reports ready and available to export.
          </CardContent>
        </Card>
      </TabsContent>
      <TabsContent value="settings">
        <Card>
          <CardHeader>
            <CardTitle>Settings</CardTitle>
            <CardDescription>
              Manage your account preferences and options. Customize your
              experience to fit your needs.
            </CardDescription>
          </CardHeader>
          <CardContent className="text-sm text-muted-foreground">
            Configure notifications, security, and themes.
          </CardContent>
        </Card>
      </TabsContent>
    </Tabs>
  )
}
```

## Line

_variant: line_

```html
<div style="display:flex;width:230px;min-width:min-content;">
  <div data-orientation="horizontal" data-activation-direction="none" data-slot="tabs" class="group/tabs flex gap-2 data-horizontal:flex-col">
    <div data-orientation="horizontal" data-activation-direction="none" role="tablist" data-slot="tabs-list" data-variant="line" class="group/tabs-list inline-flex w-fit items-center justify-center rounded-lg p-[3px] text-muted-foreground group-data-horizontal/tabs:h-8 group-data-vertical/tabs:h-fit group-data-vertical/tabs:flex-col data-[variant=line]:rounded-none gap-1 bg-transparent"><button type="button" data-active data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="0" role="tab" aria-selected="true" id="base-ui-_r_0_" data-composite-item-active data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Overview</button><button type="button" data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="-1" role="tab" aria-selected="false" id="base-ui-_r_1_" data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Analytics</button><button type="button" data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="-1" role="tab" aria-selected="false" id="base-ui-_r_2_" data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Reports</button></div>
  </div>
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

.relative {
  position: relative;
}

.flex {
  display: flex;
}

.grid {
  display: grid;
}

.inline-flex {
  display: inline-flex;
}

.h-\[calc\(100\%-1px\)\] {
  height: calc(100% - 1px);
}

.w-\[400px\] {
  width: 400px;
}

.w-fit {
  width: fit-content;
}

.flex-1 {
  flex: 1 1 0%;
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

.overflow-hidden {
  overflow: hidden;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.rounded-xl {
  border-radius: calc(var(--radius) * 1.4);
}

.rounded-t-xl {
  border-top-left-radius: calc(var(--radius) * 1.4);
  border-top-right-radius: calc(var(--radius) * 1.4);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-transparent {
  border-color: rgba(0, 0, 0, 0);
}

.bg-card {
  background-color: var(--card);
}

.bg-muted {
  background-color: var(--muted);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-\[3px\] {
  padding: 3px;
}

.px-\(--card-spacing\) {
  padding-inline: var(--card-spacing);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-\(--card-spacing\) {
  padding-block: var(--card-spacing);
}

.py-0\.5 {
  padding-block: calc(var(--spacing) * .5);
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

.text-foreground\/60 {
  color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .text-foreground\/60 {
    color: color-mix(in oklab, var(--foreground) 60%, transparent);
  }
}

.text-muted-foreground {
  color: var(--muted-foreground);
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

.transition-all {
  transition-property: all;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.\[--card-spacing\:--spacing\(4\)\] {
  --card-spacing: calc(var(--spacing) * 4);
}

.group-data-\[variant\=line\]\/tabs-list\:bg-transparent:is(:where(.group\/tabs-list)[data-variant="line"] *) {
  background-color: rgba(0, 0, 0, 0);
}

.group-data-horizontal\/tabs\:h-8:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *) {
  height: calc(var(--spacing) * 8);
}

.group-data-vertical\/tabs\:h-fit:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  height: fit-content;
}

.group-data-vertical\/tabs\:w-full:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  width: 100%;
}

.group-data-vertical\/tabs\:flex-col:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  flex-direction: column;
}

.group-data-vertical\/tabs\:justify-start:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  justify-content: flex-start;
}

.after\:absolute::after {
  content: var(--tw-content);
  position: absolute;
}

.after\:bg-foreground::after {
  content: var(--tw-content);
  background-color: var(--foreground);
}

.after\:opacity-0::after {
  content: var(--tw-content);
  opacity: 0;
}

.after\:transition-opacity::after {
  content: var(--tw-content);
  transition-property: opacity;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.group-data-horizontal\/tabs\:after\:inset-x-0:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  inset-inline: 0px;
}

.group-data-horizontal\/tabs\:after\:bottom-\[-5px\]:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  bottom: -5px;
}

.group-data-horizontal\/tabs\:after\:h-0\.5:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  height: calc(var(--spacing) * .5);
}

.group-data-vertical\/tabs\:after\:inset-y-0:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  inset-block: 0px;
}

.group-data-vertical\/tabs\:after\:-right-1:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  right: calc(var(--spacing) * -1);
}

.group-data-vertical\/tabs\:after\:w-0\.5:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  width: calc(var(--spacing) * .5);
}

@media (hover: hover) {
  .hover\:text-foreground:hover {
    color: var(--foreground);
  }
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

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

.focus-visible\:outline-1:focus-visible {
  outline-style: var(--tw-outline-style);
  outline-width: 1px;
}

.focus-visible\:outline-ring:focus-visible {
  outline-color: var(--ring);
}

.has-data-\[slot\=card-description\]\:grid-rows-\[auto_auto\]:has([data-slot="card-description"]) {
  grid-template-rows: auto auto;
}

.data-\[variant\=line\]\:rounded-none[data-variant="line"] {
  border-radius: 0px;
}

.aria-disabled\:pointer-events-none[aria-disabled="true"] {
  pointer-events: none;
}

.aria-disabled\:opacity-50[aria-disabled="true"] {
  opacity: 0.5;
}

.data-active\:bg-background:where([data-active]:not([data-active="false"])) {
  background-color: var(--background);
}

.data-active\:text-foreground:where([data-active]:not([data-active="false"])) {
  color: var(--foreground);
}

.group-data-\[variant\=default\]\/tabs-list\:data-active\:shadow-sm:is(:where(.group\/tabs-list)[data-variant="default"] *):where([data-active]:not([data-active="false"])) {
  --tw-shadow: 0 1px 3px 0 var(--tw-shadow-color, #0000001a), 0 1px 2px -1px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.group-data-\[variant\=line\]\/tabs-list\:data-active\:bg-transparent:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])) {
  background-color: rgba(0, 0, 0, 0);
}

.group-data-\[variant\=line\]\/tabs-list\:data-active\:shadow-none:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])) {
  --tw-shadow: 0 0 #0000;
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is(.group-data-\[variant\=line\]\/tabs-list\:data-active\:after\:opacity-100:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-state="active"]), .group-data-\[variant\=line\]\/tabs-list\:data-active\:after\:opacity-100:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])))::after {
  content: var(--tw-content);
  opacity: 1;
}

.data-horizontal\:flex-col:where([data-orientation="horizontal"]) {
  flex-direction: column;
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
```

> **Broken references:** `--tw-border-style`, `--tw-content`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import { Tabs, TabsList, TabsTrigger } from "@/components/ui/tabs"

export function TabsLine() {
  return (
    <Tabs defaultValue="overview">
      <TabsList variant="line">
        <TabsTrigger value="overview">Overview</TabsTrigger>
        <TabsTrigger value="analytics">Analytics</TabsTrigger>
        <TabsTrigger value="reports">Reports</TabsTrigger>
      </TabsList>
    </Tabs>
  )
}
```

## Vertical

_variant: vertical_

```html
<div style="display:flex;width:104px;min-width:min-content;">
  <div data-orientation="vertical" data-activation-direction="none" data-slot="tabs" class="group/tabs flex gap-2 data-horizontal:flex-col">
    <div data-orientation="horizontal" data-activation-direction="none" role="tablist" data-slot="tabs-list" data-variant="default" class="group/tabs-list inline-flex w-fit items-center justify-center rounded-lg p-[3px] text-muted-foreground group-data-horizontal/tabs:h-8 group-data-vertical/tabs:h-fit group-data-vertical/tabs:flex-col data-[variant=line]:rounded-none bg-muted"><button type="button" data-active data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="0" role="tab" aria-selected="true" id="base-ui-_r_0_" data-composite-item-active data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Account</button><button type="button" data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="-1" role="tab" aria-selected="false" id="base-ui-_r_1_" data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Password</button><button type="button" data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="-1" role="tab" aria-selected="false" id="base-ui-_r_2_" data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Notifications</button></div>
  </div>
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

.relative {
  position: relative;
}

.flex {
  display: flex;
}

.grid {
  display: grid;
}

.inline-flex {
  display: inline-flex;
}

.h-\[calc\(100\%-1px\)\] {
  height: calc(100% - 1px);
}

.w-\[400px\] {
  width: 400px;
}

.w-fit {
  width: fit-content;
}

.flex-1 {
  flex: 1 1 0%;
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

.overflow-hidden {
  overflow: hidden;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.rounded-xl {
  border-radius: calc(var(--radius) * 1.4);
}

.rounded-t-xl {
  border-top-left-radius: calc(var(--radius) * 1.4);
  border-top-right-radius: calc(var(--radius) * 1.4);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-transparent {
  border-color: rgba(0, 0, 0, 0);
}

.bg-card {
  background-color: var(--card);
}

.bg-muted {
  background-color: var(--muted);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-\[3px\] {
  padding: 3px;
}

.px-\(--card-spacing\) {
  padding-inline: var(--card-spacing);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-\(--card-spacing\) {
  padding-block: var(--card-spacing);
}

.py-0\.5 {
  padding-block: calc(var(--spacing) * .5);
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

.text-foreground\/60 {
  color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .text-foreground\/60 {
    color: color-mix(in oklab, var(--foreground) 60%, transparent);
  }
}

.text-muted-foreground {
  color: var(--muted-foreground);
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

.transition-all {
  transition-property: all;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.\[--card-spacing\:--spacing\(4\)\] {
  --card-spacing: calc(var(--spacing) * 4);
}

.group-data-\[variant\=line\]\/tabs-list\:bg-transparent:is(:where(.group\/tabs-list)[data-variant="line"] *) {
  background-color: rgba(0, 0, 0, 0);
}

.group-data-horizontal\/tabs\:h-8:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *) {
  height: calc(var(--spacing) * 8);
}

.group-data-vertical\/tabs\:h-fit:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  height: fit-content;
}

.group-data-vertical\/tabs\:w-full:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  width: 100%;
}

.group-data-vertical\/tabs\:flex-col:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  flex-direction: column;
}

.group-data-vertical\/tabs\:justify-start:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  justify-content: flex-start;
}

.after\:absolute::after {
  content: var(--tw-content);
  position: absolute;
}

.after\:bg-foreground::after {
  content: var(--tw-content);
  background-color: var(--foreground);
}

.after\:opacity-0::after {
  content: var(--tw-content);
  opacity: 0;
}

.after\:transition-opacity::after {
  content: var(--tw-content);
  transition-property: opacity;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.group-data-horizontal\/tabs\:after\:inset-x-0:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  inset-inline: 0px;
}

.group-data-horizontal\/tabs\:after\:bottom-\[-5px\]:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  bottom: -5px;
}

.group-data-horizontal\/tabs\:after\:h-0\.5:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  height: calc(var(--spacing) * .5);
}

.group-data-vertical\/tabs\:after\:inset-y-0:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  inset-block: 0px;
}

.group-data-vertical\/tabs\:after\:-right-1:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  right: calc(var(--spacing) * -1);
}

.group-data-vertical\/tabs\:after\:w-0\.5:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  width: calc(var(--spacing) * .5);
}

@media (hover: hover) {
  .hover\:text-foreground:hover {
    color: var(--foreground);
  }
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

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

.focus-visible\:outline-1:focus-visible {
  outline-style: var(--tw-outline-style);
  outline-width: 1px;
}

.focus-visible\:outline-ring:focus-visible {
  outline-color: var(--ring);
}

.has-data-\[slot\=card-description\]\:grid-rows-\[auto_auto\]:has([data-slot="card-description"]) {
  grid-template-rows: auto auto;
}

.data-\[variant\=line\]\:rounded-none[data-variant="line"] {
  border-radius: 0px;
}

.aria-disabled\:pointer-events-none[aria-disabled="true"] {
  pointer-events: none;
}

.aria-disabled\:opacity-50[aria-disabled="true"] {
  opacity: 0.5;
}

.data-active\:bg-background:where([data-active]:not([data-active="false"])) {
  background-color: var(--background);
}

.data-active\:text-foreground:where([data-active]:not([data-active="false"])) {
  color: var(--foreground);
}

.group-data-\[variant\=default\]\/tabs-list\:data-active\:shadow-sm:is(:where(.group\/tabs-list)[data-variant="default"] *):where([data-active]:not([data-active="false"])) {
  --tw-shadow: 0 1px 3px 0 var(--tw-shadow-color, #0000001a), 0 1px 2px -1px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.group-data-\[variant\=line\]\/tabs-list\:data-active\:bg-transparent:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])) {
  background-color: rgba(0, 0, 0, 0);
}

.group-data-\[variant\=line\]\/tabs-list\:data-active\:shadow-none:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])) {
  --tw-shadow: 0 0 #0000;
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is(.group-data-\[variant\=line\]\/tabs-list\:data-active\:after\:opacity-100:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-state="active"]), .group-data-\[variant\=line\]\/tabs-list\:data-active\:after\:opacity-100:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])))::after {
  content: var(--tw-content);
  opacity: 1;
}

.data-horizontal\:flex-col:where([data-orientation="horizontal"]) {
  flex-direction: column;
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
```

> **Broken references:** `--tw-border-style`, `--tw-content`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import { Tabs, TabsList, TabsTrigger } from "@/components/ui/tabs"

export function TabsVertical() {
  return (
    <Tabs defaultValue="account" orientation="vertical">
      <TabsList>
        <TabsTrigger value="account">Account</TabsTrigger>
        <TabsTrigger value="password">Password</TabsTrigger>
        <TabsTrigger value="notifications">Notifications</TabsTrigger>
      </TabsList>
    </Tabs>
  )
}
```

## Icons

_variant: icons_

```html
<div style="display:flex;width:165px;min-width:min-content;">
  <div data-orientation="horizontal" data-activation-direction="none" data-slot="tabs" class="group/tabs flex gap-2 data-horizontal:flex-col">
    <div data-orientation="horizontal" data-activation-direction="none" role="tablist" data-slot="tabs-list" data-variant="default" class="group/tabs-list inline-flex w-fit items-center justify-center rounded-lg p-[3px] text-muted-foreground group-data-horizontal/tabs:h-8 group-data-vertical/tabs:h-fit group-data-vertical/tabs:flex-col data-[variant=line]:rounded-none bg-muted"><button type="button" data-active data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="0" role="tab" aria-selected="true" id="base-ui-_r_0_" data-composite-item-active data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-app-window" aria-hidden="true"><rect x="2" y="4" width="20" height="16" rx="2"></rect><path d="M10 4v4"></path><path d="M2 8h20"></path><path d="M6 4v4"></path></svg>Preview</button><button type="button" data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="-1" role="tab" aria-selected="false" id="base-ui-_r_1_" data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-code" aria-hidden="true"><path d="m16 18 6-6-6-6"></path><path d="m8 6-6 6 6 6"></path></svg>Code</button></div>
  </div>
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

.relative {
  position: relative;
}

.flex {
  display: flex;
}

.grid {
  display: grid;
}

.inline-flex {
  display: inline-flex;
}

.h-\[calc\(100\%-1px\)\] {
  height: calc(100% - 1px);
}

.w-\[400px\] {
  width: 400px;
}

.w-fit {
  width: fit-content;
}

.flex-1 {
  flex: 1 1 0%;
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

.overflow-hidden {
  overflow: hidden;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.rounded-xl {
  border-radius: calc(var(--radius) * 1.4);
}

.rounded-t-xl {
  border-top-left-radius: calc(var(--radius) * 1.4);
  border-top-right-radius: calc(var(--radius) * 1.4);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-transparent {
  border-color: rgba(0, 0, 0, 0);
}

.bg-card {
  background-color: var(--card);
}

.bg-muted {
  background-color: var(--muted);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-\[3px\] {
  padding: 3px;
}

.px-\(--card-spacing\) {
  padding-inline: var(--card-spacing);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-\(--card-spacing\) {
  padding-block: var(--card-spacing);
}

.py-0\.5 {
  padding-block: calc(var(--spacing) * .5);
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

.text-foreground\/60 {
  color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .text-foreground\/60 {
    color: color-mix(in oklab, var(--foreground) 60%, transparent);
  }
}

.text-muted-foreground {
  color: var(--muted-foreground);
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

.transition-all {
  transition-property: all;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.\[--card-spacing\:--spacing\(4\)\] {
  --card-spacing: calc(var(--spacing) * 4);
}

.group-data-\[variant\=line\]\/tabs-list\:bg-transparent:is(:where(.group\/tabs-list)[data-variant="line"] *) {
  background-color: rgba(0, 0, 0, 0);
}

.group-data-horizontal\/tabs\:h-8:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *) {
  height: calc(var(--spacing) * 8);
}

.group-data-vertical\/tabs\:h-fit:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  height: fit-content;
}

.group-data-vertical\/tabs\:w-full:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  width: 100%;
}

.group-data-vertical\/tabs\:flex-col:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  flex-direction: column;
}

.group-data-vertical\/tabs\:justify-start:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  justify-content: flex-start;
}

.after\:absolute::after {
  content: var(--tw-content);
  position: absolute;
}

.after\:bg-foreground::after {
  content: var(--tw-content);
  background-color: var(--foreground);
}

.after\:opacity-0::after {
  content: var(--tw-content);
  opacity: 0;
}

.after\:transition-opacity::after {
  content: var(--tw-content);
  transition-property: opacity;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.group-data-horizontal\/tabs\:after\:inset-x-0:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  inset-inline: 0px;
}

.group-data-horizontal\/tabs\:after\:bottom-\[-5px\]:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  bottom: -5px;
}

.group-data-horizontal\/tabs\:after\:h-0\.5:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  height: calc(var(--spacing) * .5);
}

.group-data-vertical\/tabs\:after\:inset-y-0:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  inset-block: 0px;
}

.group-data-vertical\/tabs\:after\:-right-1:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  right: calc(var(--spacing) * -1);
}

.group-data-vertical\/tabs\:after\:w-0\.5:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  width: calc(var(--spacing) * .5);
}

@media (hover: hover) {
  .hover\:text-foreground:hover {
    color: var(--foreground);
  }
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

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

.focus-visible\:outline-1:focus-visible {
  outline-style: var(--tw-outline-style);
  outline-width: 1px;
}

.focus-visible\:outline-ring:focus-visible {
  outline-color: var(--ring);
}

.has-data-\[slot\=card-description\]\:grid-rows-\[auto_auto\]:has([data-slot="card-description"]) {
  grid-template-rows: auto auto;
}

.data-\[variant\=line\]\:rounded-none[data-variant="line"] {
  border-radius: 0px;
}

.aria-disabled\:pointer-events-none[aria-disabled="true"] {
  pointer-events: none;
}

.aria-disabled\:opacity-50[aria-disabled="true"] {
  opacity: 0.5;
}

.data-active\:bg-background:where([data-active]:not([data-active="false"])) {
  background-color: var(--background);
}

.data-active\:text-foreground:where([data-active]:not([data-active="false"])) {
  color: var(--foreground);
}

.group-data-\[variant\=default\]\/tabs-list\:data-active\:shadow-sm:is(:where(.group\/tabs-list)[data-variant="default"] *):where([data-active]:not([data-active="false"])) {
  --tw-shadow: 0 1px 3px 0 var(--tw-shadow-color, #0000001a), 0 1px 2px -1px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.group-data-\[variant\=line\]\/tabs-list\:data-active\:bg-transparent:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])) {
  background-color: rgba(0, 0, 0, 0);
}

.group-data-\[variant\=line\]\/tabs-list\:data-active\:shadow-none:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])) {
  --tw-shadow: 0 0 #0000;
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is(.group-data-\[variant\=line\]\/tabs-list\:data-active\:after\:opacity-100:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-state="active"]), .group-data-\[variant\=line\]\/tabs-list\:data-active\:after\:opacity-100:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])))::after {
  content: var(--tw-content);
  opacity: 1;
}

.data-horizontal\:flex-col:where([data-orientation="horizontal"]) {
  flex-direction: column;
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
```

> **Broken references:** `--tw-border-style`, `--tw-content`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import { AppWindowIcon, CodeIcon } from "lucide-react"

import { Tabs, TabsList, TabsTrigger } from "@/components/ui/tabs"

export function TabsIcons() {
  return (
    <Tabs defaultValue="preview">
      <TabsList>
        <TabsTrigger value="preview">
          <AppWindowIcon />
          Preview
        </TabsTrigger>
        <TabsTrigger value="code">
          <CodeIcon />
          Code
        </TabsTrigger>
      </TabsList>
    </Tabs>
  )
}
```

## Disabled

_variant: default · state: disabled_

```html
<div style="display:flex;width:130px;min-width:min-content;">
  <div data-orientation="horizontal" data-activation-direction="none" data-slot="tabs" class="group/tabs flex gap-2 data-horizontal:flex-col">
    <div data-orientation="horizontal" data-activation-direction="none" role="tablist" data-slot="tabs-list" data-variant="default" class="group/tabs-list inline-flex w-fit items-center justify-center rounded-lg p-[3px] text-muted-foreground group-data-horizontal/tabs:h-8 group-data-vertical/tabs:h-fit group-data-vertical/tabs:flex-col data-[variant=line]:rounded-none bg-muted"><button type="button" data-active data-orientation="horizontal" data-activation-direction="none" aria-disabled="false" tabindex="0" role="tab" aria-selected="true" id="base-ui-_r_0_" data-composite-item-active data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Home</button><button type="button" data-disabled data-orientation="horizontal" data-activation-direction="none" aria-disabled="true" tabindex="-1" role="tab" aria-selected="false" id="base-ui-_r_1_" data-slot="tabs-trigger" class="relative inline-flex h-[calc(100%-1px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-1.5 py-0.5 text-sm font-medium whitespace-nowrap text-foreground/60 transition-all group-data-vertical/tabs:w-full group-data-vertical/tabs:justify-start hover:text-foreground focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 focus-visible:outline-1 focus-visible:outline-ring disabled:pointer-events-none disabled:opacity-50 has-data-[icon=inline-end]:pr-1 has-data-[icon=inline-start]:pl-1 aria-disabled:pointer-events-none aria-disabled:opacity-50 dark:text-muted-foreground dark:hover:text-foreground group-data-[variant=default]/tabs-list:data-active:shadow-sm group-data-[variant=line]/tabs-list:data-active:shadow-none [&amp;_svg]:pointer-events-none [&amp;_svg]:shrink-0 [&amp;_svg:not([class*='size-'])]:size-4 group-data-[variant=line]/tabs-list:bg-transparent group-data-[variant=line]/tabs-list:data-active:bg-transparent dark:group-data-[variant=line]/tabs-list:data-active:border-transparent dark:group-data-[variant=line]/tabs-list:data-active:bg-transparent data-active:bg-background data-active:text-foreground dark:data-active:border-input dark:data-active:bg-input/30 dark:data-active:text-foreground after:absolute after:bg-foreground after:opacity-0 after:transition-opacity group-data-horizontal/tabs:after:inset-x-0 group-data-horizontal/tabs:after:bottom-[-5px] group-data-horizontal/tabs:after:h-0.5 group-data-vertical/tabs:after:inset-y-0 group-data-vertical/tabs:after:-right-1 group-data-vertical/tabs:after:w-0.5 group-data-[variant=line]/tabs-list:data-active:after:opacity-100">Disabled</button></div>
  </div>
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

.relative {
  position: relative;
}

.flex {
  display: flex;
}

.grid {
  display: grid;
}

.inline-flex {
  display: inline-flex;
}

.h-\[calc\(100\%-1px\)\] {
  height: calc(100% - 1px);
}

.w-\[400px\] {
  width: 400px;
}

.w-fit {
  width: fit-content;
}

.flex-1 {
  flex: 1 1 0%;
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

.overflow-hidden {
  overflow: hidden;
}

.rounded-lg {
  border-radius: var(--radius);
}

.rounded-md {
  border-radius: calc(var(--radius) * .8);
}

.rounded-xl {
  border-radius: calc(var(--radius) * 1.4);
}

.rounded-t-xl {
  border-top-left-radius: calc(var(--radius) * 1.4);
  border-top-right-radius: calc(var(--radius) * 1.4);
}

.border {
  border-style: var(--tw-border-style);
  border-width: 1px;
}

.border-transparent {
  border-color: rgba(0, 0, 0, 0);
}

.bg-card {
  background-color: var(--card);
}

.bg-muted {
  background-color: var(--muted);
}

.bg-transparent {
  background-color: rgba(0, 0, 0, 0);
}

.p-\[3px\] {
  padding: 3px;
}

.px-\(--card-spacing\) {
  padding-inline: var(--card-spacing);
}

.px-1\.5 {
  padding-inline: calc(var(--spacing) * 1.5);
}

.py-\(--card-spacing\) {
  padding-block: var(--card-spacing);
}

.py-0\.5 {
  padding-block: calc(var(--spacing) * .5);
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

.text-foreground\/60 {
  color: var(--foreground);
}

@supports (color: color-mix(in lab, red, red)) {
  .text-foreground\/60 {
    color: color-mix(in oklab, var(--foreground) 60%, transparent);
  }
}

.text-muted-foreground {
  color: var(--muted-foreground);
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

.transition-all {
  transition-property: all;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.outline-none {
  --tw-outline-style: none;
  outline-style: none;
}

.\[--card-spacing\:--spacing\(4\)\] {
  --card-spacing: calc(var(--spacing) * 4);
}

.group-data-\[variant\=line\]\/tabs-list\:bg-transparent:is(:where(.group\/tabs-list)[data-variant="line"] *) {
  background-color: rgba(0, 0, 0, 0);
}

.group-data-horizontal\/tabs\:h-8:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *) {
  height: calc(var(--spacing) * 8);
}

.group-data-vertical\/tabs\:h-fit:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  height: fit-content;
}

.group-data-vertical\/tabs\:w-full:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  width: 100%;
}

.group-data-vertical\/tabs\:flex-col:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  flex-direction: column;
}

.group-data-vertical\/tabs\:justify-start:is(:where(.group\/tabs):where([data-orientation="vertical"]) *) {
  justify-content: flex-start;
}

.after\:absolute::after {
  content: var(--tw-content);
  position: absolute;
}

.after\:bg-foreground::after {
  content: var(--tw-content);
  background-color: var(--foreground);
}

.after\:opacity-0::after {
  content: var(--tw-content);
  opacity: 0;
}

.after\:transition-opacity::after {
  content: var(--tw-content);
  transition-property: opacity;
  transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
  transition-duration: var(--tw-duration, var(--default-transition-duration));
}

.group-data-horizontal\/tabs\:after\:inset-x-0:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  inset-inline: 0px;
}

.group-data-horizontal\/tabs\:after\:bottom-\[-5px\]:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  bottom: -5px;
}

.group-data-horizontal\/tabs\:after\:h-0\.5:is(:where(.group\/tabs):where([data-orientation="horizontal"]) *)::after {
  content: var(--tw-content);
  height: calc(var(--spacing) * .5);
}

.group-data-vertical\/tabs\:after\:inset-y-0:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  inset-block: 0px;
}

.group-data-vertical\/tabs\:after\:-right-1:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  right: calc(var(--spacing) * -1);
}

.group-data-vertical\/tabs\:after\:w-0\.5:is(:where(.group\/tabs):where([data-orientation="vertical"]) *)::after {
  content: var(--tw-content);
  width: calc(var(--spacing) * .5);
}

@media (hover: hover) {
  .hover\:text-foreground:hover {
    color: var(--foreground);
  }
}

.focus-visible\:border-ring:focus-visible {
  border-color: var(--ring);
}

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

.focus-visible\:outline-1:focus-visible {
  outline-style: var(--tw-outline-style);
  outline-width: 1px;
}

.focus-visible\:outline-ring:focus-visible {
  outline-color: var(--ring);
}

.has-data-\[slot\=card-description\]\:grid-rows-\[auto_auto\]:has([data-slot="card-description"]) {
  grid-template-rows: auto auto;
}

.data-\[variant\=line\]\:rounded-none[data-variant="line"] {
  border-radius: 0px;
}

.aria-disabled\:pointer-events-none[aria-disabled="true"] {
  pointer-events: none;
}

.aria-disabled\:opacity-50[aria-disabled="true"] {
  opacity: 0.5;
}

.data-active\:bg-background:where([data-active]:not([data-active="false"])) {
  background-color: var(--background);
}

.data-active\:text-foreground:where([data-active]:not([data-active="false"])) {
  color: var(--foreground);
}

.group-data-\[variant\=default\]\/tabs-list\:data-active\:shadow-sm:is(:where(.group\/tabs-list)[data-variant="default"] *):where([data-active]:not([data-active="false"])) {
  --tw-shadow: 0 1px 3px 0 var(--tw-shadow-color, #0000001a), 0 1px 2px -1px var(--tw-shadow-color, #0000001a);
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

.group-data-\[variant\=line\]\/tabs-list\:data-active\:bg-transparent:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])) {
  background-color: rgba(0, 0, 0, 0);
}

.group-data-\[variant\=line\]\/tabs-list\:data-active\:shadow-none:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])) {
  --tw-shadow: 0 0 #0000;
  box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
}

:is(.group-data-\[variant\=line\]\/tabs-list\:data-active\:after\:opacity-100:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-state="active"]), .group-data-\[variant\=line\]\/tabs-list\:data-active\:after\:opacity-100:is(:where(.group\/tabs-list)[data-variant="line"] *):where([data-active]:not([data-active="false"])))::after {
  content: var(--tw-content);
  opacity: 1;
}

.data-horizontal\:flex-col:where([data-orientation="horizontal"]) {
  flex-direction: column;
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
```

> **Broken references:** `--tw-border-style`, `--tw-content`, `--tw-inset-ring-shadow`, `--tw-inset-shadow`, `--tw-ring-offset-shadow`, `--tw-ring-offset-width` — no token
> defines these, so the declarations using them render as if unset. Ask which token
> replaced them, or use another example. Don't substitute a literal value.

```tsx
import { Tabs, TabsList, TabsTrigger } from "@/components/ui/tabs"

export function TabsDisabled() {
  return (
    <Tabs defaultValue="home">
      <TabsList>
        <TabsTrigger value="home">Home</TabsTrigger>
        <TabsTrigger value="settings" disabled>
          Disabled
        </TabsTrigger>
      </TabsList>
    </Tabs>
  )
}
```
