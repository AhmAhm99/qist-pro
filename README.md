<!DOCTYPE html>
<html lang="ar" dir="rtl" class="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>قِسط برو | نظام إدارة الأقساط والتقويم الذكي</title>
    <meta name="theme-color" content="#4f46e5">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <link rel="manifest" href="manifest.webmanifest">
    <link rel="apple-touch-icon" href="icon-192.png">
    <style>/*! tailwindcss v4.3.3 | MIT License | https://tailwindcss.com */
@layer properties;
@layer theme, base, components, utilities;
@layer theme {
  :root, :host {
    --font-sans: Cairo,Tahoma,Arial,sans-serif;
    --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono",
      "Courier New", monospace;
    --color-amber-50: oklch(98.7% 0.022 95.277);
    --color-amber-100: oklch(96.2% 0.059 95.617);
    --color-amber-200: oklch(92.4% 0.12 95.746);
    --color-amber-300: oklch(87.9% 0.169 91.605);
    --color-amber-400: oklch(82.8% 0.189 84.429);
    --color-amber-500: oklch(76.9% 0.188 70.08);
    --color-amber-600: oklch(66.6% 0.179 58.318);
    --color-amber-700: oklch(55.5% 0.163 48.998);
    --color-amber-800: oklch(47.3% 0.137 46.201);
    --color-amber-900: oklch(41.4% 0.112 45.904);
    --color-amber-950: oklch(27.9% 0.077 45.635);
    --color-emerald-50: oklch(97.9% 0.021 166.113);
    --color-emerald-100: oklch(95% 0.052 163.051);
    --color-emerald-200: oklch(90.5% 0.093 164.15);
    --color-emerald-300: oklch(84.5% 0.143 164.978);
    --color-emerald-400: oklch(76.5% 0.177 163.223);
    --color-emerald-500: oklch(69.6% 0.17 162.48);
    --color-emerald-600: oklch(59.6% 0.145 163.225);
    --color-emerald-700: oklch(50.8% 0.118 165.612);
    --color-emerald-800: oklch(43.2% 0.095 166.913);
    --color-emerald-900: oklch(37.8% 0.077 168.94);
    --color-emerald-950: oklch(26.2% 0.051 172.552);
    --color-indigo-100: oklch(93% 0.034 272.788);
    --color-indigo-300: oklch(78.5% 0.115 274.713);
    --color-indigo-500: oklch(58.5% 0.233 277.117);
    --color-indigo-700: oklch(45.7% 0.24 277.023);
    --color-indigo-900: oklch(35.9% 0.144 278.697);
    --color-rose-50: oklch(96.9% 0.015 12.422);
    --color-rose-100: oklch(94.1% 0.03 12.58);
    --color-rose-200: oklch(89.2% 0.058 10.001);
    --color-rose-300: oklch(81% 0.117 11.638);
    --color-rose-400: oklch(71.2% 0.194 13.428);
    --color-rose-500: oklch(64.5% 0.246 16.439);
    --color-rose-600: oklch(58.6% 0.253 17.585);
    --color-rose-700: oklch(51.4% 0.222 16.935);
    --color-rose-900: oklch(41% 0.159 10.272);
    --color-rose-950: oklch(27.1% 0.105 12.094);
    --color-slate-50: oklch(98.4% 0.003 247.858);
    --color-slate-100: oklch(96.8% 0.007 247.896);
    --color-slate-200: oklch(92.9% 0.013 255.508);
    --color-slate-300: oklch(86.9% 0.022 252.894);
    --color-slate-400: oklch(70.4% 0.04 256.788);
    --color-slate-500: oklch(55.4% 0.046 257.417);
    --color-slate-600: oklch(44.6% 0.043 257.281);
    --color-slate-700: oklch(37.2% 0.044 257.287);
    --color-slate-800: oklch(27.9% 0.041 260.031);
    --color-slate-900: oklch(20.8% 0.042 265.755);
    --color-slate-950: oklch(12.9% 0.042 264.695);
    --color-gray-200: oklch(92.8% 0.006 264.531);
    --color-white: #fff;
    --spacing: 0.25rem;
    --container-sm: 24rem;
    --container-md: 28rem;
    --container-xl: 36rem;
    --container-7xl: 80rem;
    --text-xs: 0.75rem;
    --text-xs--line-height: calc(1 / 0.75);
    --text-sm: 0.875rem;
    --text-sm--line-height: calc(1.25 / 0.875);
    --text-base: 1rem;
    --text-base--line-height: calc(1.5 / 1);
    --text-lg: 1.125rem;
    --text-lg--line-height: calc(1.75 / 1.125);
    --font-weight-semibold: 600;
    --font-weight-bold: 700;
    --font-weight-extrabold: 800;
    --tracking-tight: -0.025em;
    --tracking-widest: 0.1em;
    --leading-relaxed: 1.625;
    --radius-md: 0.375rem;
    --radius-lg: 0.5rem;
    --radius-xl: 0.75rem;
    --radius-2xl: 1rem;
    --radius-3xl: 1.5rem;
    --blur-xs: 4px;
    --blur-md: 12px;
    --blur-xl: 24px;
    --default-transition-duration: 150ms;
    --default-transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
    --default-font-family: var(--font-sans);
    --default-mono-font-family: var(--font-mono);
    --color-primary-50: #eef2ff;
    --color-primary-100: #e0e7ff;
    --color-primary-200: #c7d2fe;
    --color-primary-300: #a5b4fc;
    --color-primary-400: #818cf8;
    --color-primary-500: #6366f1;
    --color-primary-600: #4f46e5;
    --color-primary-700: #4338ca;
    --color-primary-900: #312e81;
    --color-primary-950: #1e1b4b;
  }
}
@layer base {
  *, ::after, ::before, ::backdrop, ::file-selector-button {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    border: 0 solid;
  }
  html, :host {
    line-height: 1.5;
    -webkit-text-size-adjust: 100%;
    tab-size: 4;
    font-family: var(--default-font-family, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", "Noto Sans", Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji");
    font-feature-settings: var(--default-font-feature-settings, normal);
    font-variation-settings: var(--default-font-variation-settings, normal);
    -webkit-tap-highlight-color: transparent;
  }
  hr {
    height: 0;
    color: inherit;
    border-top-width: 1px;
  }
  abbr:where([title]) {
    -webkit-text-decoration: underline dotted;
    text-decoration: underline dotted;
  }
  h1, h2, h3, h4, h5, h6 {
    font-size: inherit;
    font-weight: inherit;
  }
  a {
    color: inherit;
    -webkit-text-decoration: inherit;
    text-decoration: inherit;
  }
  b, strong {
    font-weight: bolder;
  }
  code, kbd, samp, pre {
    font-family: var(--default-mono-font-family, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace);
    font-feature-settings: var(--default-mono-font-feature-settings, normal);
    font-variation-settings: var(--default-mono-font-variation-settings, normal);
    font-size: 1em;
  }
  small {
    font-size: 80%;
  }
  sub, sup {
    font-size: 75%;
    line-height: 0;
    position: relative;
    vertical-align: baseline;
  }
  sub {
    bottom: -0.25em;
  }
  sup {
    top: -0.5em;
  }
  table {
    text-indent: 0;
    border-color: inherit;
    border-collapse: collapse;
  }
  :-moz-focusring:where(:not(iframe)) {
    outline: auto;
  }
  progress {
    vertical-align: baseline;
  }
  summary {
    display: list-item;
  }
  ol, ul, menu {
    list-style: none;
  }
  img, svg, video, canvas, audio, iframe, embed, object {
    display: block;
    vertical-align: middle;
  }
  img, video {
    max-width: 100%;
    height: auto;
  }
  button, input, select, optgroup, textarea, ::file-selector-button {
    font: inherit;
    font-feature-settings: inherit;
    font-variation-settings: inherit;
    letter-spacing: inherit;
    color: inherit;
    border-radius: 0;
    background-color: transparent;
    opacity: 1;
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
  @supports (not (-webkit-appearance: -apple-pay-button))  or (contain-intrinsic-size: 1px) {
    ::placeholder {
      color: currentcolor;
      @supports (color: color-mix(in lab, red, red)) {
        color: color-mix(in oklab, currentcolor 50%, transparent);
      }
    }
  }
  textarea {
    resize: vertical;
  }
  ::-webkit-search-decoration {
    -webkit-appearance: none;
  }
  ::-webkit-date-and-time-value {
    min-height: 1lh;
    text-align: inherit;
  }
  ::-webkit-datetime-edit {
    display: inline-flex;
  }
  ::-webkit-datetime-edit-fields-wrapper {
    padding: 0;
  }
  ::-webkit-datetime-edit, ::-webkit-datetime-edit-year-field, ::-webkit-datetime-edit-month-field, ::-webkit-datetime-edit-day-field, ::-webkit-datetime-edit-hour-field, ::-webkit-datetime-edit-minute-field, ::-webkit-datetime-edit-second-field, ::-webkit-datetime-edit-millisecond-field, ::-webkit-datetime-edit-meridiem-field {
    padding-block: 0;
  }
  ::-webkit-calendar-picker-indicator {
    line-height: 1;
  }
  :-moz-ui-invalid {
    box-shadow: none;
  }
  button, input:where([type="button"], [type="reset"], [type="submit"]), ::file-selector-button {
    appearance: button;
  }
  ::-webkit-inner-spin-button, ::-webkit-outer-spin-button {
    height: auto;
  }
  [hidden]:where(:not([hidden="until-found"])) {
    display: none !important;
  }
}
@layer utilities {
  .pointer-events-none {
    pointer-events: none;
  }
  .visible {
    visibility: visible;
  }
  .absolute {
    position: absolute;
  }
  .fixed {
    position: fixed;
  }
  .relative {
    position: relative;
  }
  .sticky {
    position: sticky;
  }
  .inset-0 {
    inset: 0px;
  }
  .inset-y-0 {
    inset-block: 0px;
  }
  .top-0 {
    top: 0px;
  }
  .top-1\.5 {
    top: calc(var(--spacing) * 1.5);
  }
  .top-1\/2 {
    top: calc(1 / 2 * 100%);
  }
  .right-0 {
    right: 0px;
  }
  .right-1\.5 {
    right: calc(var(--spacing) * 1.5);
  }
  .right-3\.5 {
    right: calc(var(--spacing) * 3.5);
  }
  .left-3 {
    left: calc(var(--spacing) * 3);
  }
  .z-30 {
    z-index: 30;
  }
  .z-40 {
    z-index: 40;
  }
  .z-50 {
    z-index: 50;
  }
  .z-\[60\] {
    z-index: 60;
  }
  .z-\[100\] {
    z-index: 100;
  }
  .col-span-full {
    grid-column: 1 / -1;
  }
  .container {
    width: 100%;
    @media (width >= 40rem) {
      max-width: 40rem;
    }
    @media (width >= 48rem) {
      max-width: 48rem;
    }
    @media (width >= 64rem) {
      max-width: 64rem;
    }
    @media (width >= 80rem) {
      max-width: 80rem;
    }
    @media (width >= 96rem) {
      max-width: 96rem;
    }
  }
  .m-3 {
    margin: calc(var(--spacing) * 3);
  }
  .mx-auto {
    margin-inline: auto;
  }
  .mt-0\.5 {
    margin-top: calc(var(--spacing) * 0.5);
  }
  .mt-1 {
    margin-top: var(--spacing);
  }
  .mt-1\.5 {
    margin-top: calc(var(--spacing) * 1.5);
  }
  .mt-2 {
    margin-top: calc(var(--spacing) * 2);
  }
  .mt-4 {
    margin-top: calc(var(--spacing) * 4);
  }
  .mr-auto {
    margin-right: auto;
  }
  .mb-0 {
    margin-bottom: 0px;
  }
  .mb-1 {
    margin-bottom: var(--spacing);
  }
  .mb-1\.5 {
    margin-bottom: calc(var(--spacing) * 1.5);
  }
  .mb-2 {
    margin-bottom: calc(var(--spacing) * 2);
  }
  .mb-2\.5 {
    margin-bottom: calc(var(--spacing) * 2.5);
  }
  .mb-4 {
    margin-bottom: calc(var(--spacing) * 4);
  }
  .block {
    display: block;
  }
  .flex {
    display: flex;
  }
  .grid {
    display: grid;
  }
  .hidden {
    display: none;
  }
  .inline-block {
    display: inline-block;
  }
  .inline-flex {
    display: inline-flex;
  }
  .table {
    display: table;
  }
  .h-1\.5 {
    height: calc(var(--spacing) * 1.5);
  }
  .h-2 {
    height: calc(var(--spacing) * 2);
  }
  .h-2\.5 {
    height: calc(var(--spacing) * 2.5);
  }
  .h-3 {
    height: calc(var(--spacing) * 3);
  }
  .h-3\.5 {
    height: calc(var(--spacing) * 3.5);
  }
  .h-4 {
    height: calc(var(--spacing) * 4);
  }
  .h-5 {
    height: calc(var(--spacing) * 5);
  }
  .h-6 {
    height: calc(var(--spacing) * 6);
  }
  .h-8 {
    height: calc(var(--spacing) * 8);
  }
  .h-10 {
    height: calc(var(--spacing) * 10);
  }
  .h-12 {
    height: calc(var(--spacing) * 12);
  }
  .h-14 {
    height: calc(var(--spacing) * 14);
  }
  .h-16 {
    height: calc(var(--spacing) * 16);
  }
  .h-full {
    height: 100%;
  }
  .max-h-\[92vh\] {
    max-height: 92vh;
  }
  .max-h-\[420px\] {
    max-height: 420px;
  }
  .min-h-16 {
    min-height: calc(var(--spacing) * 16);
  }
  .min-h-screen {
    min-height: 100vh;
  }
  .w-1\.5 {
    width: calc(var(--spacing) * 1.5);
  }
  .w-2\.5 {
    width: calc(var(--spacing) * 2.5);
  }
  .w-3 {
    width: calc(var(--spacing) * 3);
  }
  .w-3\.5 {
    width: calc(var(--spacing) * 3.5);
  }
  .w-4 {
    width: calc(var(--spacing) * 4);
  }
  .w-5 {
    width: calc(var(--spacing) * 5);
  }
  .w-6 {
    width: calc(var(--spacing) * 6);
  }
  .w-8 {
    width: calc(var(--spacing) * 8);
  }
  .w-10 {
    width: calc(var(--spacing) * 10);
  }
  .w-12 {
    width: calc(var(--spacing) * 12);
  }
  .w-16 {
    width: calc(var(--spacing) * 16);
  }
  .w-72 {
    width: calc(var(--spacing) * 72);
  }
  .w-full {
    width: 100%;
  }
  .max-w-7xl {
    max-width: var(--container-7xl);
  }
  .max-w-md {
    max-width: var(--container-md);
  }
  .max-w-sm {
    max-width: var(--container-sm);
  }
  .max-w-xl {
    max-width: var(--container-xl);
  }
  .min-w-0 {
    min-width: 0px;
  }
  .min-w-\[130px\] {
    min-width: 130px;
  }
  .flex-1 {
    flex: 1;
  }
  .shrink-0 {
    flex-shrink: 0;
  }
  .border-collapse {
    border-collapse: collapse;
  }
  .translate-x-full {
    --tw-translate-x: 100%;
    translate: var(--tw-translate-x) var(--tw-translate-y);
  }
  .-translate-y-1\/2 {
    --tw-translate-y: calc(calc(1 / 2 * 100%) * -1);
    translate: var(--tw-translate-x) var(--tw-translate-y);
  }
  .transform {
    transform: var(--tw-rotate-x,) var(--tw-rotate-y,) var(--tw-rotate-z,) var(--tw-skew-x,) var(--tw-skew-y,);
  }
  .cursor-pointer {
    cursor: pointer;
  }
  .grid-cols-1 {
    grid-template-columns: repeat(1, minmax(0, 1fr));
  }
  .grid-cols-2 {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
  .grid-cols-3 {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
  .grid-cols-7 {
    grid-template-columns: repeat(7, minmax(0, 1fr));
  }
  .flex-col {
    flex-direction: column;
  }
  .flex-wrap {
    flex-wrap: wrap;
  }
  .items-center {
    align-items: center;
  }
  .items-end {
    align-items: flex-end;
  }
  .items-stretch {
    align-items: stretch;
  }
  .justify-between {
    justify-content: space-between;
  }
  .justify-center {
    justify-content: center;
  }
  .justify-end {
    justify-content: flex-end;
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
  .gap-2\.5 {
    gap: calc(var(--spacing) * 2.5);
  }
  .gap-3 {
    gap: calc(var(--spacing) * 3);
  }
  .gap-4 {
    gap: calc(var(--spacing) * 4);
  }
  .gap-6 {
    gap: calc(var(--spacing) * 6);
  }
  :where(.space-y-1 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(var(--spacing) * var(--tw-space-y-reverse));
    margin-block-end: calc(var(--spacing) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-1\.5 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 1.5) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 1.5) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-2 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 2) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 2) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-3 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 3) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 3) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-4 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 4) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 4) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-5 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 5) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 5) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-6 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 6) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 6) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.divide-y > :not(:last-child)) {
    --tw-divide-y-reverse: 0;
    border-bottom-style: var(--tw-border-style);
    border-top-style: var(--tw-border-style);
    border-top-width: calc(1px * var(--tw-divide-y-reverse));
    border-bottom-width: calc(1px * calc(1 - var(--tw-divide-y-reverse)));
  }
  :where(.divide-slate-100 > :not(:last-child)) {
    border-color: var(--color-slate-100);
  }
  .truncate {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .overflow-hidden {
    overflow: hidden;
  }
  .overflow-x-auto {
    overflow-x: auto;
  }
  .overflow-y-auto {
    overflow-y: auto;
  }
  .rounded {
    border-radius: 0.25rem;
  }
  .rounded-2xl {
    border-radius: var(--radius-2xl);
  }
  .rounded-3xl {
    border-radius: var(--radius-3xl);
  }
  .rounded-full {
    border-radius: calc(infinity * 1px);
  }
  .rounded-lg {
    border-radius: var(--radius-lg);
  }
  .rounded-md {
    border-radius: var(--radius-md);
  }
  .rounded-xl {
    border-radius: var(--radius-xl);
  }
  .border {
    border-style: var(--tw-border-style);
    border-width: 1px;
  }
  .border-t {
    border-top-style: var(--tw-border-style);
    border-top-width: 1px;
  }
  .border-b {
    border-bottom-style: var(--tw-border-style);
    border-bottom-width: 1px;
  }
  .border-l {
    border-left-style: var(--tw-border-style);
    border-left-width: 1px;
  }
  .border-dashed {
    --tw-border-style: dashed;
    border-style: dashed;
  }
  .border-amber-200 {
    border-color: var(--color-amber-200);
  }
  .border-amber-200\/80 {
    border-color: color-mix(in srgb, oklch(92.4% 0.12 95.746) 80%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-amber-200) 80%, transparent);
    }
  }
  .border-emerald-200\/70 {
    border-color: color-mix(in srgb, oklch(90.5% 0.093 164.15) 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-emerald-200) 70%, transparent);
    }
  }
  .border-emerald-300\/80 {
    border-color: color-mix(in srgb, oklch(84.5% 0.143 164.978) 80%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-emerald-300) 80%, transparent);
    }
  }
  .border-primary-100 {
    border-color: var(--color-primary-100);
  }
  .border-primary-200 {
    border-color: var(--color-primary-200);
  }
  .border-primary-300 {
    border-color: var(--color-primary-300);
  }
  .border-primary-400 {
    border-color: var(--color-primary-400);
  }
  .border-primary-600 {
    border-color: var(--color-primary-600);
  }
  .border-rose-200 {
    border-color: var(--color-rose-200);
  }
  .border-rose-200\/70 {
    border-color: color-mix(in srgb, oklch(89.2% 0.058 10.001) 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-rose-200) 70%, transparent);
    }
  }
  .border-slate-100 {
    border-color: var(--color-slate-100);
  }
  .border-slate-200 {
    border-color: var(--color-slate-200);
  }
  .border-slate-200\/70 {
    border-color: color-mix(in srgb, oklch(92.9% 0.013 255.508) 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-slate-200) 70%, transparent);
    }
  }
  .border-slate-200\/80 {
    border-color: color-mix(in srgb, oklch(92.9% 0.013 255.508) 80%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-slate-200) 80%, transparent);
    }
  }
  .bg-\[\#25D366\] {
    background-color: #25D366;
  }
  .bg-\[\#25D366\]\/15 {
    background-color: color-mix(in oklab, #25D366 15%, transparent);
  }
  .bg-amber-50 {
    background-color: var(--color-amber-50);
  }
  .bg-amber-50\/70 {
    background-color: color-mix(in srgb, oklch(98.7% 0.022 95.277) 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-amber-50) 70%, transparent);
    }
  }
  .bg-amber-100 {
    background-color: var(--color-amber-100);
  }
  .bg-amber-500 {
    background-color: var(--color-amber-500);
  }
  .bg-amber-600 {
    background-color: var(--color-amber-600);
  }
  .bg-emerald-50 {
    background-color: var(--color-emerald-50);
  }
  .bg-emerald-50\/70 {
    background-color: color-mix(in srgb, oklch(97.9% 0.021 166.113) 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-emerald-50) 70%, transparent);
    }
  }
  .bg-emerald-100 {
    background-color: var(--color-emerald-100);
  }
  .bg-emerald-500 {
    background-color: var(--color-emerald-500);
  }
  .bg-emerald-600 {
    background-color: var(--color-emerald-600);
  }
  .bg-indigo-100 {
    background-color: var(--color-indigo-100);
  }
  .bg-primary-50 {
    background-color: var(--color-primary-50);
  }
  .bg-primary-50\/40 {
    background-color: color-mix(in srgb, #eef2ff 40%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-primary-50) 40%, transparent);
    }
  }
  .bg-primary-50\/70 {
    background-color: color-mix(in srgb, #eef2ff 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-primary-50) 70%, transparent);
    }
  }
  .bg-primary-600 {
    background-color: var(--color-primary-600);
  }
  .bg-rose-50 {
    background-color: var(--color-rose-50);
  }
  .bg-rose-50\/70 {
    background-color: color-mix(in srgb, oklch(96.9% 0.015 12.422) 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-rose-50) 70%, transparent);
    }
  }
  .bg-rose-100 {
    background-color: var(--color-rose-100);
  }
  .bg-rose-500 {
    background-color: var(--color-rose-500);
  }
  .bg-rose-600 {
    background-color: var(--color-rose-600);
  }
  .bg-slate-50 {
    background-color: var(--color-slate-50);
  }
  .bg-slate-50\/50 {
    background-color: color-mix(in srgb, oklch(98.4% 0.003 247.858) 50%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-50) 50%, transparent);
    }
  }
  .bg-slate-50\/60 {
    background-color: color-mix(in srgb, oklch(98.4% 0.003 247.858) 60%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-50) 60%, transparent);
    }
  }
  .bg-slate-50\/70 {
    background-color: color-mix(in srgb, oklch(98.4% 0.003 247.858) 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-50) 70%, transparent);
    }
  }
  .bg-slate-50\/80 {
    background-color: color-mix(in srgb, oklch(98.4% 0.003 247.858) 80%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-50) 80%, transparent);
    }
  }
  .bg-slate-100 {
    background-color: var(--color-slate-100);
  }
  .bg-slate-200 {
    background-color: var(--color-slate-200);
  }
  .bg-slate-800 {
    background-color: var(--color-slate-800);
  }
  .bg-slate-900\/50 {
    background-color: color-mix(in srgb, oklch(20.8% 0.042 265.755) 50%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-900) 50%, transparent);
    }
  }
  .bg-slate-900\/60 {
    background-color: color-mix(in srgb, oklch(20.8% 0.042 265.755) 60%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-900) 60%, transparent);
    }
  }
  .bg-slate-950\/95 {
    background-color: color-mix(in srgb, oklch(12.9% 0.042 264.695) 95%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-950) 95%, transparent);
    }
  }
  .bg-white {
    background-color: var(--color-white);
  }
  .bg-white\/80 {
    background-color: color-mix(in srgb, #fff 80%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-white) 80%, transparent);
    }
  }
  .bg-gradient-to-br {
    --tw-gradient-position: to bottom right in oklab;
    background-image: linear-gradient(var(--tw-gradient-stops));
  }
  .bg-gradient-to-tr {
    --tw-gradient-position: to top right in oklab;
    background-image: linear-gradient(var(--tw-gradient-stops));
  }
  .from-primary-600 {
    --tw-gradient-from: var(--color-primary-600);
    --tw-gradient-stops: var(--tw-gradient-via-stops, var(--tw-gradient-position), var(--tw-gradient-from) var(--tw-gradient-from-position), var(--tw-gradient-to) var(--tw-gradient-to-position));
  }
  .from-slate-900 {
    --tw-gradient-from: var(--color-slate-900);
    --tw-gradient-stops: var(--tw-gradient-via-stops, var(--tw-gradient-position), var(--tw-gradient-from) var(--tw-gradient-from-position), var(--tw-gradient-to) var(--tw-gradient-to-position));
  }
  .to-indigo-500 {
    --tw-gradient-to: var(--color-indigo-500);
    --tw-gradient-stops: var(--tw-gradient-via-stops, var(--tw-gradient-position), var(--tw-gradient-from) var(--tw-gradient-from-position), var(--tw-gradient-to) var(--tw-gradient-to-position));
  }
  .to-slate-800 {
    --tw-gradient-to: var(--color-slate-800);
    --tw-gradient-stops: var(--tw-gradient-via-stops, var(--tw-gradient-position), var(--tw-gradient-from) var(--tw-gradient-from-position), var(--tw-gradient-to) var(--tw-gradient-to-position));
  }
  .p-1 {
    padding: var(--spacing);
  }
  .p-1\.5 {
    padding: calc(var(--spacing) * 1.5);
  }
  .p-2 {
    padding: calc(var(--spacing) * 2);
  }
  .p-3 {
    padding: calc(var(--spacing) * 3);
  }
  .p-3\.5 {
    padding: calc(var(--spacing) * 3.5);
  }
  .p-4 {
    padding: calc(var(--spacing) * 4);
  }
  .p-5 {
    padding: calc(var(--spacing) * 5);
  }
  .p-6 {
    padding: calc(var(--spacing) * 6);
  }
  .p-8 {
    padding: calc(var(--spacing) * 8);
  }
  .p-10 {
    padding: calc(var(--spacing) * 10);
  }
  .px-2 {
    padding-inline: calc(var(--spacing) * 2);
  }
  .px-2\.5 {
    padding-inline: calc(var(--spacing) * 2.5);
  }
  .px-3 {
    padding-inline: calc(var(--spacing) * 3);
  }
  .px-3\.5 {
    padding-inline: calc(var(--spacing) * 3.5);
  }
  .px-4 {
    padding-inline: calc(var(--spacing) * 4);
  }
  .px-5 {
    padding-inline: calc(var(--spacing) * 5);
  }
  .px-6 {
    padding-inline: calc(var(--spacing) * 6);
  }
  .py-0\.5 {
    padding-block: calc(var(--spacing) * 0.5);
  }
  .py-1 {
    padding-block: var(--spacing);
  }
  .py-1\.5 {
    padding-block: calc(var(--spacing) * 1.5);
  }
  .py-2 {
    padding-block: calc(var(--spacing) * 2);
  }
  .py-2\.5 {
    padding-block: calc(var(--spacing) * 2.5);
  }
  .py-3 {
    padding-block: calc(var(--spacing) * 3);
  }
  .py-3\.5 {
    padding-block: calc(var(--spacing) * 3.5);
  }
  .py-4 {
    padding-block: calc(var(--spacing) * 4);
  }
  .py-8 {
    padding-block: calc(var(--spacing) * 8);
  }
  .pt-1 {
    padding-top: var(--spacing);
  }
  .pt-2 {
    padding-top: calc(var(--spacing) * 2);
  }
  .pt-3 {
    padding-top: calc(var(--spacing) * 3);
  }
  .pr-10 {
    padding-right: calc(var(--spacing) * 10);
  }
  .pb-3 {
    padding-bottom: calc(var(--spacing) * 3);
  }
  .pb-4 {
    padding-bottom: calc(var(--spacing) * 4);
  }
  .pl-4 {
    padding-left: calc(var(--spacing) * 4);
  }
  .text-center {
    text-align: center;
  }
  .text-right {
    text-align: right;
  }
  .font-mono {
    font-family: var(--font-mono);
  }
  .text-base {
    font-size: var(--text-base);
    line-height: var(--tw-leading, var(--text-base--line-height));
  }
  .text-lg {
    font-size: var(--text-lg);
    line-height: var(--tw-leading, var(--text-lg--line-height));
  }
  .text-sm {
    font-size: var(--text-sm);
    line-height: var(--tw-leading, var(--text-sm--line-height));
  }
  .text-xs {
    font-size: var(--text-xs);
    line-height: var(--tw-leading, var(--text-xs--line-height));
  }
  .text-\[10px\] {
    font-size: 10px;
  }
  .text-\[11px\] {
    font-size: 11px;
  }
  .leading-none {
    --tw-leading: 1;
    line-height: 1;
  }
  .leading-relaxed {
    --tw-leading: var(--leading-relaxed);
    line-height: var(--leading-relaxed);
  }
  .font-bold {
    --tw-font-weight: var(--font-weight-bold);
    font-weight: var(--font-weight-bold);
  }
  .font-extrabold {
    --tw-font-weight: var(--font-weight-extrabold);
    font-weight: var(--font-weight-extrabold);
  }
  .font-semibold {
    --tw-font-weight: var(--font-weight-semibold);
    font-weight: var(--font-weight-semibold);
  }
  .tracking-tight {
    --tw-tracking: var(--tracking-tight);
    letter-spacing: var(--tracking-tight);
  }
  .tracking-widest {
    --tw-tracking: var(--tracking-widest);
    letter-spacing: var(--tracking-widest);
  }
  .whitespace-nowrap {
    white-space: nowrap;
  }
  .text-\[\#1da851\] {
    color: #1da851;
  }
  .text-amber-400 {
    color: var(--color-amber-400);
  }
  .text-amber-500 {
    color: var(--color-amber-500);
  }
  .text-amber-600 {
    color: var(--color-amber-600);
  }
  .text-amber-600\/80 {
    color: color-mix(in srgb, oklch(66.6% 0.179 58.318) 80%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      color: color-mix(in oklab, var(--color-amber-600) 80%, transparent);
    }
  }
  .text-amber-700 {
    color: var(--color-amber-700);
  }
  .text-amber-800 {
    color: var(--color-amber-800);
  }
  .text-emerald-400 {
    color: var(--color-emerald-400);
  }
  .text-emerald-500 {
    color: var(--color-emerald-500);
  }
  .text-emerald-600 {
    color: var(--color-emerald-600);
  }
  .text-emerald-700 {
    color: var(--color-emerald-700);
  }
  .text-indigo-700 {
    color: var(--color-indigo-700);
  }
  .text-primary-600 {
    color: var(--color-primary-600);
  }
  .text-primary-600\/80 {
    color: color-mix(in srgb, #4f46e5 80%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      color: color-mix(in oklab, var(--color-primary-600) 80%, transparent);
    }
  }
  .text-primary-700 {
    color: var(--color-primary-700);
  }
  .text-rose-500 {
    color: var(--color-rose-500);
  }
  .text-rose-600 {
    color: var(--color-rose-600);
  }
  .text-rose-600\/80 {
    color: color-mix(in srgb, oklch(58.6% 0.253 17.585) 80%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      color: color-mix(in oklab, var(--color-rose-600) 80%, transparent);
    }
  }
  .text-rose-700 {
    color: var(--color-rose-700);
  }
  .text-slate-300 {
    color: var(--color-slate-300);
  }
  .text-slate-400 {
    color: var(--color-slate-400);
  }
  .text-slate-500 {
    color: var(--color-slate-500);
  }
  .text-slate-600 {
    color: var(--color-slate-600);
  }
  .text-slate-700 {
    color: var(--color-slate-700);
  }
  .text-slate-800 {
    color: var(--color-slate-800);
  }
  .text-slate-900 {
    color: var(--color-slate-900);
  }
  .text-white {
    color: var(--color-white);
  }
  .antialiased {
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }
  .accent-\[\#25D366\] {
    accent-color: #25D366;
  }
  .accent-amber-600 {
    accent-color: var(--color-amber-600);
  }
  .opacity-50 {
    opacity: 50%;
  }
  .shadow-2xl {
    --tw-shadow: 0 25px 50px -12px var(--tw-shadow-color, rgb(0 0 0 / 0.25));
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .shadow-lg {
    --tw-shadow: 0 10px 15px -3px var(--tw-shadow-color, rgb(0 0 0 / 0.1)), 0 4px 6px -4px var(--tw-shadow-color, rgb(0 0 0 / 0.1));
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .shadow-md {
    --tw-shadow: 0 4px 6px -1px var(--tw-shadow-color, rgb(0 0 0 / 0.1)), 0 2px 4px -2px var(--tw-shadow-color, rgb(0 0 0 / 0.1));
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .shadow-xs {
    --tw-shadow: 0 1px 2px 0 var(--tw-shadow-color, rgb(0 0 0 / 0.05));
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .ring-1 {
    --tw-ring-shadow: var(--tw-ring-inset,) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .ring-2 {
    --tw-ring-shadow: var(--tw-ring-inset,) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .shadow-emerald-600\/20 {
    --tw-shadow-color: color-mix(in srgb, oklch(59.6% 0.145 163.225) 20%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      --tw-shadow-color: color-mix(in oklab, color-mix(in oklab, var(--color-emerald-600) 20%, transparent) var(--tw-shadow-alpha), transparent);
    }
  }
  .shadow-primary-500\/30 {
    --tw-shadow-color: color-mix(in srgb, #6366f1 30%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      --tw-shadow-color: color-mix(in oklab, color-mix(in oklab, var(--color-primary-500) 30%, transparent) var(--tw-shadow-alpha), transparent);
    }
  }
  .shadow-primary-600\/25 {
    --tw-shadow-color: color-mix(in srgb, #4f46e5 25%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      --tw-shadow-color: color-mix(in oklab, color-mix(in oklab, var(--color-primary-600) 25%, transparent) var(--tw-shadow-alpha), transparent);
    }
  }
  .ring-primary-500 {
    --tw-ring-color: var(--color-primary-500);
  }
  .ring-white {
    --tw-ring-color: var(--color-white);
  }
  .blur-md {
    --tw-blur: blur(var(--blur-md));
    filter: var(--tw-blur,) var(--tw-brightness,) var(--tw-contrast,) var(--tw-grayscale,) var(--tw-hue-rotate,) var(--tw-invert,) var(--tw-saturate,) var(--tw-sepia,) var(--tw-drop-shadow,);
  }
  .filter {
    filter: var(--tw-blur,) var(--tw-brightness,) var(--tw-contrast,) var(--tw-grayscale,) var(--tw-hue-rotate,) var(--tw-invert,) var(--tw-saturate,) var(--tw-sepia,) var(--tw-drop-shadow,);
  }
  .backdrop-blur-md {
    --tw-backdrop-blur: blur(var(--blur-md));
    -webkit-backdrop-filter: var(--tw-backdrop-blur,) var(--tw-backdrop-brightness,) var(--tw-backdrop-contrast,) var(--tw-backdrop-grayscale,) var(--tw-backdrop-hue-rotate,) var(--tw-backdrop-invert,) var(--tw-backdrop-opacity,) var(--tw-backdrop-saturate,) var(--tw-backdrop-sepia,);
    backdrop-filter: var(--tw-backdrop-blur,) var(--tw-backdrop-brightness,) var(--tw-backdrop-contrast,) var(--tw-backdrop-grayscale,) var(--tw-backdrop-hue-rotate,) var(--tw-backdrop-invert,) var(--tw-backdrop-opacity,) var(--tw-backdrop-saturate,) var(--tw-backdrop-sepia,);
  }
  .backdrop-blur-xl {
    --tw-backdrop-blur: blur(var(--blur-xl));
    -webkit-backdrop-filter: var(--tw-backdrop-blur,) var(--tw-backdrop-brightness,) var(--tw-backdrop-contrast,) var(--tw-backdrop-grayscale,) var(--tw-backdrop-hue-rotate,) var(--tw-backdrop-invert,) var(--tw-backdrop-opacity,) var(--tw-backdrop-saturate,) var(--tw-backdrop-sepia,);
    backdrop-filter: var(--tw-backdrop-blur,) var(--tw-backdrop-brightness,) var(--tw-backdrop-contrast,) var(--tw-backdrop-grayscale,) var(--tw-backdrop-hue-rotate,) var(--tw-backdrop-invert,) var(--tw-backdrop-opacity,) var(--tw-backdrop-saturate,) var(--tw-backdrop-sepia,);
  }
  .backdrop-blur-xs {
    --tw-backdrop-blur: blur(var(--blur-xs));
    -webkit-backdrop-filter: var(--tw-backdrop-blur,) var(--tw-backdrop-brightness,) var(--tw-backdrop-contrast,) var(--tw-backdrop-grayscale,) var(--tw-backdrop-hue-rotate,) var(--tw-backdrop-invert,) var(--tw-backdrop-opacity,) var(--tw-backdrop-saturate,) var(--tw-backdrop-sepia,);
    backdrop-filter: var(--tw-backdrop-blur,) var(--tw-backdrop-brightness,) var(--tw-backdrop-contrast,) var(--tw-backdrop-grayscale,) var(--tw-backdrop-hue-rotate,) var(--tw-backdrop-invert,) var(--tw-backdrop-opacity,) var(--tw-backdrop-saturate,) var(--tw-backdrop-sepia,);
  }
  .transition {
    transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to, opacity, box-shadow, transform, translate, scale, rotate, filter, -webkit-backdrop-filter, backdrop-filter, display, content-visibility, overlay, pointer-events;
    transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
    transition-duration: var(--tw-duration, var(--default-transition-duration));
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
  .transition-transform {
    transition-property: transform, translate, scale, rotate;
    transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
    transition-duration: var(--tw-duration, var(--default-transition-duration));
  }
  .duration-200 {
    --tw-duration: 200ms;
    transition-duration: 200ms;
  }
  .duration-300 {
    --tw-duration: 300ms;
    transition-duration: 300ms;
  }
  .select-none {
    -webkit-user-select: none;
    user-select: none;
  }
  @media (hover: hover) {
    .hover\:bg-\[\#1ebe5d\]:hover {
      background-color: #1ebe5d;
    }
    .hover\:bg-\[\#25D366\]:hover {
      background-color: #25D366;
    }
    .hover\:bg-amber-100:hover {
      background-color: var(--color-amber-100);
    }
    .hover\:bg-amber-500:hover {
      background-color: var(--color-amber-500);
    }
    .hover\:bg-amber-600:hover {
      background-color: var(--color-amber-600);
    }
    .hover\:bg-amber-700:hover {
      background-color: var(--color-amber-700);
    }
    .hover\:bg-emerald-600:hover {
      background-color: var(--color-emerald-600);
    }
    .hover\:bg-emerald-700:hover {
      background-color: var(--color-emerald-700);
    }
    .hover\:bg-primary-50:hover {
      background-color: var(--color-primary-50);
    }
    .hover\:bg-primary-500:hover {
      background-color: var(--color-primary-500);
    }
    .hover\:bg-primary-700:hover {
      background-color: var(--color-primary-700);
    }
    .hover\:bg-rose-600:hover {
      background-color: var(--color-rose-600);
    }
    .hover\:bg-rose-700:hover {
      background-color: var(--color-rose-700);
    }
    .hover\:bg-slate-50:hover {
      background-color: var(--color-slate-50);
    }
    .hover\:bg-slate-50\/70:hover {
      background-color: color-mix(in srgb, oklch(98.4% 0.003 247.858) 70%, transparent);
    }
    @supports (color: color-mix(in lab, red, red)) {
      .hover\:bg-slate-50\/70:hover {
        background-color: color-mix(in oklab, var(--color-slate-50) 70%, transparent);
      }
    }
    .hover\:bg-slate-50\/80:hover {
      background-color: color-mix(in srgb, oklch(98.4% 0.003 247.858) 80%, transparent);
    }
    @supports (color: color-mix(in lab, red, red)) {
      .hover\:bg-slate-50\/80:hover {
        background-color: color-mix(in oklab, var(--color-slate-50) 80%, transparent);
      }
    }
    .hover\:bg-slate-100:hover {
      background-color: var(--color-slate-100);
    }
    .hover\:bg-slate-200:hover {
      background-color: var(--color-slate-200);
    }
    .hover\:bg-slate-700:hover {
      background-color: var(--color-slate-700);
    }
    .hover\:text-primary-600:hover {
      color: var(--color-primary-600);
    }
    .hover\:text-slate-600:hover {
      color: var(--color-slate-600);
    }
    .hover\:text-white:hover {
      color: var(--color-white);
    }
    .hover\:underline:hover {
      text-decoration-line: underline;
    }
  }
  .focus\:ring-2:focus {
    --tw-ring-shadow: var(--tw-ring-inset,) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color, currentcolor);
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .focus\:ring-primary-500:focus {
    --tw-ring-color: var(--color-primary-500);
  }
  .focus\:outline-none:focus {
    --tw-outline-style: none;
    outline-style: none;
  }
  @media (width >= 40rem) {
    .sm\:block {
      display: block;
    }
    .sm\:h-5 {
      height: calc(var(--spacing) * 5);
    }
    .sm\:h-16 {
      height: calc(var(--spacing) * 16);
    }
    .sm\:w-5 {
      width: calc(var(--spacing) * 5);
    }
    .sm\:min-w-\[160px\] {
      min-width: 160px;
    }
    .sm\:flex-none {
      flex: none;
    }
    .sm\:grid-cols-2 {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
    .sm\:grid-cols-3 {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
    .sm\:flex-row {
      flex-direction: row;
    }
    .sm\:items-center {
      align-items: center;
    }
    .sm\:justify-start {
      justify-content: flex-start;
    }
    .sm\:gap-1\.5 {
      gap: calc(var(--spacing) * 1.5);
    }
    .sm\:gap-2\.5 {
      gap: calc(var(--spacing) * 2.5);
    }
    .sm\:gap-3 {
      gap: calc(var(--spacing) * 3);
    }
    .sm\:gap-4 {
      gap: calc(var(--spacing) * 4);
    }
    .sm\:gap-6 {
      gap: calc(var(--spacing) * 6);
    }
    :where(.sm\:space-y-6 > :not(:last-child)) {
      --tw-space-y-reverse: 0;
      margin-block-start: calc(calc(var(--spacing) * 6) * var(--tw-space-y-reverse));
      margin-block-end: calc(calc(var(--spacing) * 6) * calc(1 - var(--tw-space-y-reverse)));
    }
    .sm\:p-2\.5 {
      padding: calc(var(--spacing) * 2.5);
    }
    .sm\:p-4 {
      padding: calc(var(--spacing) * 4);
    }
    .sm\:p-5 {
      padding: calc(var(--spacing) * 5);
    }
    .sm\:p-6 {
      padding: calc(var(--spacing) * 6);
    }
    .sm\:p-8 {
      padding: calc(var(--spacing) * 8);
    }
    .sm\:px-3 {
      padding-inline: calc(var(--spacing) * 3);
    }
    .sm\:px-4 {
      padding-inline: calc(var(--spacing) * 4);
    }
    .sm\:py-2 {
      padding-block: calc(var(--spacing) * 2);
    }
    .sm\:text-base {
      font-size: var(--text-base);
      line-height: var(--tw-leading, var(--text-base--line-height));
    }
    .sm\:text-lg {
      font-size: var(--text-lg);
      line-height: var(--tw-leading, var(--text-lg--line-height));
    }
    .sm\:text-sm {
      font-size: var(--text-sm);
      line-height: var(--tw-leading, var(--text-sm--line-height));
    }
    .sm\:text-xs {
      font-size: var(--text-xs);
      line-height: var(--tw-leading, var(--text-xs--line-height));
    }
  }
  @media (width >= 48rem) {
    .md\:inline {
      display: inline;
    }
    .md\:grid-cols-2 {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
    .md\:grid-cols-3 {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
    .md\:flex-row {
      flex-direction: row;
    }
    .md\:items-center {
      align-items: center;
    }
  }
  @media (width >= 64rem) {
    .lg\:static {
      position: static;
    }
    .lg\:col-span-2 {
      grid-column: span 2 / span 2;
    }
    .lg\:hidden {
      display: none;
    }
    .lg\:translate-x-0 {
      --tw-translate-x: 0px;
      translate: var(--tw-translate-x) var(--tw-translate-y);
    }
    .lg\:grid-cols-2 {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
    .lg\:grid-cols-3 {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
    .lg\:flex-row {
      flex-direction: row;
    }
    .lg\:items-center {
      align-items: center;
    }
    .lg\:p-8 {
      padding: calc(var(--spacing) * 8);
    }
    .lg\:px-8 {
      padding-inline: calc(var(--spacing) * 8);
    }
    .lg\:text-lg {
      font-size: var(--text-lg);
      line-height: var(--tw-leading, var(--text-lg--line-height));
    }
  }
  @media (width >= 80rem) {
    .xl\:inline {
      display: inline;
    }
  }
  .dark\:block:where(.dark, .dark *) {
    display: block;
  }
  .dark\:hidden:where(.dark, .dark *) {
    display: none;
  }
  :where(.dark\:divide-slate-800:where(.dark, .dark *) > :not(:last-child)) {
    border-color: var(--color-slate-800);
  }
  .dark\:border-amber-900\/50:where(.dark, .dark *) {
    border-color: color-mix(in srgb, oklch(41.4% 0.112 45.904) 50%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-amber-900) 50%, transparent);
    }
  }
  .dark\:border-emerald-800\/60:where(.dark, .dark *) {
    border-color: color-mix(in srgb, oklch(43.2% 0.095 166.913) 60%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-emerald-800) 60%, transparent);
    }
  }
  .dark\:border-emerald-900\/50:where(.dark, .dark *) {
    border-color: color-mix(in srgb, oklch(37.8% 0.077 168.94) 50%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-emerald-900) 50%, transparent);
    }
  }
  .dark\:border-primary-600:where(.dark, .dark *) {
    border-color: var(--color-primary-600);
  }
  .dark\:border-primary-700:where(.dark, .dark *) {
    border-color: var(--color-primary-700);
  }
  .dark\:border-primary-900\/50:where(.dark, .dark *) {
    border-color: color-mix(in srgb, #312e81 50%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-primary-900) 50%, transparent);
    }
  }
  .dark\:border-rose-900\/50:where(.dark, .dark *) {
    border-color: color-mix(in srgb, oklch(41% 0.159 10.272) 50%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-rose-900) 50%, transparent);
    }
  }
  .dark\:border-slate-700:where(.dark, .dark *) {
    border-color: var(--color-slate-700);
  }
  .dark\:border-slate-800:where(.dark, .dark *) {
    border-color: var(--color-slate-800);
  }
  .dark\:bg-amber-900\/50:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(41.4% 0.112 45.904) 50%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-amber-900) 50%, transparent);
    }
  }
  .dark\:bg-amber-950\/30:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(27.9% 0.077 45.635) 30%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-amber-950) 30%, transparent);
    }
  }
  .dark\:bg-amber-950\/40:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(27.9% 0.077 45.635) 40%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-amber-950) 40%, transparent);
    }
  }
  .dark\:bg-emerald-900\/30:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(37.8% 0.077 168.94) 30%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-emerald-900) 30%, transparent);
    }
  }
  .dark\:bg-emerald-900\/40:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(37.8% 0.077 168.94) 40%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-emerald-900) 40%, transparent);
    }
  }
  .dark\:bg-emerald-950\/30:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(26.2% 0.051 172.552) 30%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-emerald-950) 30%, transparent);
    }
  }
  .dark\:bg-emerald-950\/40:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(26.2% 0.051 172.552) 40%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-emerald-950) 40%, transparent);
    }
  }
  .dark\:bg-indigo-900\/40:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(35.9% 0.144 278.697) 40%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-indigo-900) 40%, transparent);
    }
  }
  .dark\:bg-primary-900\/30:where(.dark, .dark *) {
    background-color: color-mix(in srgb, #312e81 30%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-primary-900) 30%, transparent);
    }
  }
  .dark\:bg-primary-950\/30:where(.dark, .dark *) {
    background-color: color-mix(in srgb, #1e1b4b 30%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-primary-950) 30%, transparent);
    }
  }
  .dark\:bg-rose-900\/30:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(41% 0.159 10.272) 30%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-rose-900) 30%, transparent);
    }
  }
  .dark\:bg-rose-900\/40:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(41% 0.159 10.272) 40%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-rose-900) 40%, transparent);
    }
  }
  .dark\:bg-rose-950\/30:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(27.1% 0.105 12.094) 30%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-rose-950) 30%, transparent);
    }
  }
  .dark\:bg-rose-950\/40:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(27.1% 0.105 12.094) 40%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-rose-950) 40%, transparent);
    }
  }
  .dark\:bg-slate-700:where(.dark, .dark *) {
    background-color: var(--color-slate-700);
  }
  .dark\:bg-slate-800:where(.dark, .dark *) {
    background-color: var(--color-slate-800);
  }
  .dark\:bg-slate-800\/20:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(27.9% 0.041 260.031) 20%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-800) 20%, transparent);
    }
  }
  .dark\:bg-slate-800\/30:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(27.9% 0.041 260.031) 30%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-800) 30%, transparent);
    }
  }
  .dark\:bg-slate-800\/40:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(27.9% 0.041 260.031) 40%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-800) 40%, transparent);
    }
  }
  .dark\:bg-slate-800\/50:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(27.9% 0.041 260.031) 50%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-800) 50%, transparent);
    }
  }
  .dark\:bg-slate-800\/60:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(27.9% 0.041 260.031) 60%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-800) 60%, transparent);
    }
  }
  .dark\:bg-slate-800\/70:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(27.9% 0.041 260.031) 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-800) 70%, transparent);
    }
  }
  .dark\:bg-slate-900:where(.dark, .dark *) {
    background-color: var(--color-slate-900);
  }
  .dark\:bg-slate-900\/80:where(.dark, .dark *) {
    background-color: color-mix(in srgb, oklch(20.8% 0.042 265.755) 80%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-slate-900) 80%, transparent);
    }
  }
  .dark\:bg-slate-950:where(.dark, .dark *) {
    background-color: var(--color-slate-950);
  }
  .dark\:from-slate-800:where(.dark, .dark *) {
    --tw-gradient-from: var(--color-slate-800);
    --tw-gradient-stops: var(--tw-gradient-via-stops, var(--tw-gradient-position), var(--tw-gradient-from) var(--tw-gradient-from-position), var(--tw-gradient-to) var(--tw-gradient-to-position));
  }
  .dark\:to-slate-950:where(.dark, .dark *) {
    --tw-gradient-to: var(--color-slate-950);
    --tw-gradient-stops: var(--tw-gradient-via-stops, var(--tw-gradient-position), var(--tw-gradient-from) var(--tw-gradient-from-position), var(--tw-gradient-to) var(--tw-gradient-to-position));
  }
  .dark\:text-amber-300:where(.dark, .dark *) {
    color: var(--color-amber-300);
  }
  .dark\:text-amber-300\/70:where(.dark, .dark *) {
    color: color-mix(in srgb, oklch(87.9% 0.169 91.605) 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      color: color-mix(in oklab, var(--color-amber-300) 70%, transparent);
    }
  }
  .dark\:text-amber-400:where(.dark, .dark *) {
    color: var(--color-amber-400);
  }
  .dark\:text-emerald-300:where(.dark, .dark *) {
    color: var(--color-emerald-300);
  }
  .dark\:text-indigo-300:where(.dark, .dark *) {
    color: var(--color-indigo-300);
  }
  .dark\:text-primary-300\/70:where(.dark, .dark *) {
    color: color-mix(in srgb, #a5b4fc 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      color: color-mix(in oklab, var(--color-primary-300) 70%, transparent);
    }
  }
  .dark\:text-primary-400:where(.dark, .dark *) {
    color: var(--color-primary-400);
  }
  .dark\:text-rose-300:where(.dark, .dark *) {
    color: var(--color-rose-300);
  }
  .dark\:text-rose-300\/70:where(.dark, .dark *) {
    color: color-mix(in srgb, oklch(81% 0.117 11.638) 70%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      color: color-mix(in oklab, var(--color-rose-300) 70%, transparent);
    }
  }
  .dark\:text-rose-400:where(.dark, .dark *) {
    color: var(--color-rose-400);
  }
  .dark\:text-slate-100:where(.dark, .dark *) {
    color: var(--color-slate-100);
  }
  .dark\:text-slate-200:where(.dark, .dark *) {
    color: var(--color-slate-200);
  }
  .dark\:text-slate-300:where(.dark, .dark *) {
    color: var(--color-slate-300);
  }
  .dark\:text-slate-400:where(.dark, .dark *) {
    color: var(--color-slate-400);
  }
  .dark\:text-white:where(.dark, .dark *) {
    color: var(--color-white);
  }
  .dark\:ring-slate-900:where(.dark, .dark *) {
    --tw-ring-color: var(--color-slate-900);
  }
  @media (hover: hover) {
    .dark\:hover\:bg-primary-900\/30:where(.dark, .dark *):hover {
      background-color: color-mix(in srgb, #312e81 30%, transparent);
    }
    @supports (color: color-mix(in lab, red, red)) {
      .dark\:hover\:bg-primary-900\/30:where(.dark, .dark *):hover {
        background-color: color-mix(in oklab, var(--color-primary-900) 30%, transparent);
      }
    }
    .dark\:hover\:bg-slate-700:where(.dark, .dark *):hover {
      background-color: var(--color-slate-700);
    }
    .dark\:hover\:bg-slate-800:where(.dark, .dark *):hover {
      background-color: var(--color-slate-800);
    }
    .dark\:hover\:bg-slate-800\/40:where(.dark, .dark *):hover {
      background-color: color-mix(in srgb, oklch(27.9% 0.041 260.031) 40%, transparent);
    }
    @supports (color: color-mix(in lab, red, red)) {
      .dark\:hover\:bg-slate-800\/40:where(.dark, .dark *):hover {
        background-color: color-mix(in oklab, var(--color-slate-800) 40%, transparent);
      }
    }
    .dark\:hover\:bg-slate-800\/50:where(.dark, .dark *):hover {
      background-color: color-mix(in srgb, oklch(27.9% 0.041 260.031) 50%, transparent);
    }
    @supports (color: color-mix(in lab, red, red)) {
      .dark\:hover\:bg-slate-800\/50:where(.dark, .dark *):hover {
        background-color: color-mix(in oklab, var(--color-slate-800) 50%, transparent);
      }
    }
    .dark\:hover\:bg-slate-800\/60:where(.dark, .dark *):hover {
      background-color: color-mix(in srgb, oklch(27.9% 0.041 260.031) 60%, transparent);
    }
    @supports (color: color-mix(in lab, red, red)) {
      .dark\:hover\:bg-slate-800\/60:where(.dark, .dark *):hover {
        background-color: color-mix(in oklab, var(--color-slate-800) 60%, transparent);
      }
    }
  }
}
@layer base {
  *,::before,::after {
    border-color: var(--color-gray-200);
  }
  button:not(:disabled),label,select {
    cursor: pointer;
  }
}
@property --tw-translate-x {
  syntax: "*";
  inherits: false;
  initial-value: 0;
}
@property --tw-translate-y {
  syntax: "*";
  inherits: false;
  initial-value: 0;
}
@property --tw-translate-z {
  syntax: "*";
  inherits: false;
  initial-value: 0;
}
@property --tw-rotate-x {
  syntax: "*";
  inherits: false;
}
@property --tw-rotate-y {
  syntax: "*";
  inherits: false;
}
@property --tw-rotate-z {
  syntax: "*";
  inherits: false;
}
@property --tw-skew-x {
  syntax: "*";
  inherits: false;
}
@property --tw-skew-y {
  syntax: "*";
  inherits: false;
}
@property --tw-space-y-reverse {
  syntax: "*";
  inherits: false;
  initial-value: 0;
}
@property --tw-divide-y-reverse {
  syntax: "*";
  inherits: false;
  initial-value: 0;
}
@property --tw-border-style {
  syntax: "*";
  inherits: false;
  initial-value: solid;
}
@property --tw-gradient-position {
  syntax: "*";
  inherits: false;
}
@property --tw-gradient-from {
  syntax: "<color>";
  inherits: false;
  initial-value: #0000;
}
@property --tw-gradient-via {
  syntax: "<color>";
  inherits: false;
  initial-value: #0000;
}
@property --tw-gradient-to {
  syntax: "<color>";
  inherits: false;
  initial-value: #0000;
}
@property --tw-gradient-stops {
  syntax: "*";
  inherits: false;
}
@property --tw-gradient-via-stops {
  syntax: "*";
  inherits: false;
}
@property --tw-gradient-from-position {
  syntax: "<length-percentage>";
  inherits: false;
  initial-value: 0%;
}
@property --tw-gradient-via-position {
  syntax: "<length-percentage>";
  inherits: false;
  initial-value: 50%;
}
@property --tw-gradient-to-position {
  syntax: "<length-percentage>";
  inherits: false;
  initial-value: 100%;
}
@property --tw-leading {
  syntax: "*";
  inherits: false;
}
@property --tw-font-weight {
  syntax: "*";
  inherits: false;
}
@property --tw-tracking {
  syntax: "*";
  inherits: false;
}
@property --tw-shadow {
  syntax: "*";
  inherits: false;
  initial-value: 0 0 #0000;
}
@property --tw-shadow-color {
  syntax: "*";
  inherits: false;
}
@property --tw-shadow-alpha {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 100%;
}
@property --tw-inset-shadow {
  syntax: "*";
  inherits: false;
  initial-value: 0 0 #0000;
}
@property --tw-inset-shadow-color {
  syntax: "*";
  inherits: false;
}
@property --tw-inset-shadow-alpha {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 100%;
}
@property --tw-ring-color {
  syntax: "*";
  inherits: false;
}
@property --tw-ring-shadow {
  syntax: "*";
  inherits: false;
  initial-value: 0 0 #0000;
}
@property --tw-inset-ring-color {
  syntax: "*";
  inherits: false;
}
@property --tw-inset-ring-shadow {
  syntax: "*";
  inherits: false;
  initial-value: 0 0 #0000;
}
@property --tw-ring-inset {
  syntax: "*";
  inherits: false;
}
@property --tw-ring-offset-width {
  syntax: "<length>";
  inherits: false;
  initial-value: 0px;
}
@property --tw-ring-offset-color {
  syntax: "*";
  inherits: false;
  initial-value: #fff;
}
@property --tw-ring-offset-shadow {
  syntax: "*";
  inherits: false;
  initial-value: 0 0 #0000;
}
@property --tw-blur {
  syntax: "*";
  inherits: false;
}
@property --tw-brightness {
  syntax: "*";
  inherits: false;
}
@property --tw-contrast {
  syntax: "*";
  inherits: false;
}
@property --tw-grayscale {
  syntax: "*";
  inherits: false;
}
@property --tw-hue-rotate {
  syntax: "*";
  inherits: false;
}
@property --tw-invert {
  syntax: "*";
  inherits: false;
}
@property --tw-opacity {
  syntax: "*";
  inherits: false;
}
@property --tw-saturate {
  syntax: "*";
  inherits: false;
}
@property --tw-sepia {
  syntax: "*";
  inherits: false;
}
@property --tw-drop-shadow {
  syntax: "*";
  inherits: false;
}
@property --tw-drop-shadow-color {
  syntax: "*";
  inherits: false;
}
@property --tw-drop-shadow-alpha {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 100%;
}
@property --tw-drop-shadow-size {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-blur {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-brightness {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-contrast {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-grayscale {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-hue-rotate {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-invert {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-opacity {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-saturate {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-sepia {
  syntax: "*";
  inherits: false;
}
@property --tw-duration {
  syntax: "*";
  inherits: false;
}
@layer properties {
  @supports ((-webkit-hyphens: none) and (not (margin-trim: inline))) or ((-moz-orient: inline) and (not (color:rgb(from red r g b)))) {
    *, ::before, ::after, ::backdrop {
      --tw-translate-x: 0;
      --tw-translate-y: 0;
      --tw-translate-z: 0;
      --tw-rotate-x: initial;
      --tw-rotate-y: initial;
      --tw-rotate-z: initial;
      --tw-skew-x: initial;
      --tw-skew-y: initial;
      --tw-space-y-reverse: 0;
      --tw-divide-y-reverse: 0;
      --tw-border-style: solid;
      --tw-gradient-position: initial;
      --tw-gradient-from: #0000;
      --tw-gradient-via: #0000;
      --tw-gradient-to: #0000;
      --tw-gradient-stops: initial;
      --tw-gradient-via-stops: initial;
      --tw-gradient-from-position: 0%;
      --tw-gradient-via-position: 50%;
      --tw-gradient-to-position: 100%;
      --tw-leading: initial;
      --tw-font-weight: initial;
      --tw-tracking: initial;
      --tw-shadow: 0 0 #0000;
      --tw-shadow-color: initial;
      --tw-shadow-alpha: 100%;
      --tw-inset-shadow: 0 0 #0000;
      --tw-inset-shadow-color: initial;
      --tw-inset-shadow-alpha: 100%;
      --tw-ring-color: initial;
      --tw-ring-shadow: 0 0 #0000;
      --tw-inset-ring-color: initial;
      --tw-inset-ring-shadow: 0 0 #0000;
      --tw-ring-inset: initial;
      --tw-ring-offset-width: 0px;
      --tw-ring-offset-color: #fff;
      --tw-ring-offset-shadow: 0 0 #0000;
      --tw-blur: initial;
      --tw-brightness: initial;
      --tw-contrast: initial;
      --tw-grayscale: initial;
      --tw-hue-rotate: initial;
      --tw-invert: initial;
      --tw-opacity: initial;
      --tw-saturate: initial;
      --tw-sepia: initial;
      --tw-drop-shadow: initial;
      --tw-drop-shadow-color: initial;
      --tw-drop-shadow-alpha: 100%;
      --tw-drop-shadow-size: initial;
      --tw-backdrop-blur: initial;
      --tw-backdrop-brightness: initial;
      --tw-backdrop-contrast: initial;
      --tw-backdrop-grayscale: initial;
      --tw-backdrop-hue-rotate: initial;
      --tw-backdrop-invert: initial;
      --tw-backdrop-opacity: initial;
      --tw-backdrop-saturate: initial;
      --tw-backdrop-sepia: initial;
      --tw-duration: initial;
    }
  }
}
</style>
    <style>
        html, body {
            font-family: 'Cairo', 'Inter', Tahoma, Arial, sans-serif;
            overflow-x: hidden;
            max-width: 100vw;
        }
        * {
            box-sizing: border-box;
        }
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(148, 163, 184, 0.4);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(100, 116, 139, 0.6);
        }
        @media print {
            body * {
                visibility: hidden;
            }
            #receipt-print-area, #receipt-print-area * {
                visibility: visible;
            }
            #receipt-print-area {
                position: fixed;
                left: 0;
                top: 0;
                width: 100%;
                background: white !important;
                color: black !important;
                padding: 2rem;
                box-shadow: none !important;
            }
            .no-print {
                display: none !important;
            }
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-200 antialiased">

    <!-- App Lock Screen Overlay -->
    <div id="app-lock-screen" class="fixed inset-0 z-[100] hidden items-center justify-center bg-slate-950/95 backdrop-blur-xl p-4">
        <div class="bg-white dark:bg-slate-900 rounded-3xl max-w-sm w-full border border-slate-200 dark:border-slate-800 shadow-2xl p-6 sm:p-8 text-center space-y-5">
            <div class="w-16 h-16 rounded-2xl bg-gradient-to-tr from-primary-600 to-indigo-500 text-white mx-auto flex items-center justify-center shadow-lg shadow-primary-500/30">
                <i data-lucide="shield-check" class="w-8 h-8"></i>
            </div>
            <div>
                <h2 class="text-lg font-extrabold text-slate-900 dark:text-white">التطبيق محمي بكلمة سر</h2>
                <p id="lock-company-subtitle" class="text-xs text-slate-500 mt-1">أدخل كلمة السر للمتابعة إلى نظام إدارة الأقساط</p>
            </div>
            <form onsubmit="handleUnlockSubmit(event)" class="space-y-3 text-right">
                <div class="relative">
                    <input type="password" id="unlock-password-input" autocomplete="current-password" placeholder="أدخل كلمة السر..." class="w-full px-4 py-3 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-bold text-center tracking-widest focus:outline-none focus:ring-2 focus:ring-primary-500">
                    <button type="button" onclick="toggleUnlockPasswordVisibility()" class="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600">
                        <i data-lucide="eye" class="w-4 h-4"></i>
                    </button>
                </div>
                <p id="unlock-error-msg" class="hidden text-xs font-bold text-rose-600 text-center bg-rose-50 dark:bg-rose-950/40 py-2 px-3 rounded-xl border border-rose-200 dark:border-rose-900/50"></p>
                <button type="submit" id="unlock-submit-btn" class="w-full py-3 rounded-xl bg-primary-600 hover:bg-primary-700 text-white text-sm font-extrabold shadow-lg shadow-primary-600/25 transition">
                    فتح التطبيق
                </button>
            </form>
            <div class="pt-1 flex items-center justify-center gap-1.5 text-[11px] text-slate-400">
                <i data-lucide="lock" class="w-3.5 h-3.5 text-emerald-500"></i>
                <span>تشفير محلي آمن SHA-256 (يعمل بدون نت)</span>
            </div>
        </div>
    </div>

    <!-- App Wrapper -->
    <div id="app-main-wrapper" class="min-h-screen flex flex-col lg:flex-row">

        <!-- Mobile Sidebar Backdrop -->
        <div id="sidebar-backdrop" onclick="toggleSidebar(false)" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-40 hidden lg:hidden"></div>

        <!-- Sidebar Navigation -->
        <aside id="sidebar" class="fixed lg:static inset-y-0 right-0 z-50 w-72 bg-white dark:bg-slate-900 border-l border-slate-200 dark:border-slate-800 transform translate-x-full lg:translate-x-0 transition-transform duration-300 flex flex-col justify-between">
            <div>
                <!-- Brand Logo -->
                <div class="h-16 px-6 flex items-center justify-between border-b border-slate-100 dark:border-slate-800">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-primary-600 to-indigo-500 flex items-center justify-center text-white shadow-lg shadow-primary-500/30">
                            <i data-lucide="calendar-check-2" class="w-6 h-6"></i>
                        </div>
                        <div>
                            <h1 class="font-extrabold text-lg tracking-tight text-slate-900 dark:text-white leading-none">قِسط برو</h1>
                            <span class="text-[11px] font-semibold text-primary-600 dark:text-primary-400">إدارة الأقساط الذكية</span>
                        </div>
                    </div>
                    <button onclick="toggleSidebar(false)" class="lg:hidden p-2 rounded-lg text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800">
                        <i data-lucide="x" class="w-5 h-5"></i>
                    </button>
                </div>

                <!-- Navigation Menu -->
                <nav class="p-4 space-y-1.5">
                    <button onclick="switchTab('dashboard')" data-tab="dashboard" class="nav-btn w-full flex items-center justify-between px-4 py-3 rounded-xl text-sm font-bold transition-all bg-primary-50 text-primary-600 dark:bg-primary-900/30 dark:text-primary-400">
                        <div class="flex items-center gap-3">
                            <i data-lucide="layout-dashboard" class="w-5 h-5"></i>
                            <span>لوحة القيادة</span>
                        </div>
                    </button>

                    <button onclick="switchTab('contracts')" data-tab="contracts" class="nav-btn w-full flex items-center justify-between px-4 py-3 rounded-xl text-sm font-semibold text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800/60 transition-all">
                        <div class="flex items-center gap-3">
                            <i data-lucide="file-spreadsheet" class="w-5 h-5"></i>
                            <span>عقود الأقساط</span>
                        </div>
                        <span id="nav-contracts-count" class="px-2 py-0.5 text-xs rounded-full bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300">0</span>
                    </button>

                    <button onclick="switchTab('calendar')" data-tab="calendar" class="nav-btn w-full flex items-center justify-between px-4 py-3 rounded-xl text-sm font-semibold text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800/60 transition-all">
                        <div class="flex items-center gap-3">
                            <i data-lucide="calendar-days" class="w-5 h-5"></i>
                            <span>التقويم والمزامنة</span>
                        </div>
                        <span class="px-2 py-0.5 text-[10px] font-bold rounded-full bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300">مزامنة</span>
                    </button>

                    <button onclick="switchTab('alerts')" data-tab="alerts" class="nav-btn w-full flex items-center justify-between px-4 py-3 rounded-xl text-sm font-semibold text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800/60 transition-all">
                        <div class="flex items-center gap-3">
                            <i data-lucide="bell-ring" class="w-5 h-5"></i>
                            <span>التنبيهات والتذكير</span>
                        </div>
                        <span id="nav-alerts-badge" class="px-2 py-0.5 text-xs font-bold rounded-full bg-rose-500 text-white hidden">0</span>
                    </button>

                    <button onclick="switchTab('customers')" data-tab="customers" class="nav-btn w-full flex items-center justify-between px-4 py-3 rounded-xl text-sm font-semibold text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800/60 transition-all">
                        <div class="flex items-center gap-3">
                            <i data-lucide="users" class="w-5 h-5"></i>
                            <span>سجل العملاء</span>
                        </div>
                    </button>

                    <button onclick="switchTab('settings')" data-tab="settings" class="nav-btn w-full flex items-center justify-between px-4 py-3 rounded-xl text-sm font-semibold text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800/60 transition-all">
                        <div class="flex items-center gap-3">
                            <i data-lucide="settings" class="w-5 h-5"></i>
                            <span>الإعدادات والنسخ</span>
                        </div>
                    </button>
                </nav>
            </div>

            <!-- Sidebar Footer -->
            <div class="p-4 border-t border-slate-100 dark:border-slate-800 space-y-3">
                <div class="p-3.5 rounded-2xl bg-gradient-to-br from-slate-900 to-slate-800 dark:from-slate-800 dark:to-slate-950 text-white">
                    <div class="flex items-center justify-between mb-1">
                        <span class="text-xs text-slate-300">مزامنة التقويم</span>
                        <i data-lucide="refresh-cw" class="w-3.5 h-3.5 text-emerald-400"></i>
                    </div>
                    <p class="text-[11px] text-slate-400 leading-relaxed mb-2.5">صدّر جميع مواعيد الأقساط القادمة إلى تقويم هاتفك بضغطة واحدة.</p>
                    <button onclick="exportAllToICS()" class="w-full py-2 px-3 rounded-xl bg-primary-600 hover:bg-primary-500 text-xs font-bold flex items-center justify-center gap-1.5 transition">
                        <i data-lucide="download" class="w-3.5 h-3.5"></i>
                        <span>تصدير ملف التقويم (.ics)</span>
                    </button>
                </div>
            </div>
        </aside>

        <!-- Main Content Area -->
        <div class="flex-1 flex flex-col min-w-0">

            <!-- Top Header -->
            <header class="min-h-16 py-2 bg-white/80 dark:bg-slate-900/80 backdrop-blur-md border-b border-slate-200 dark:border-slate-800 px-3 sm:px-4 lg:px-8 flex items-center justify-between gap-2 sticky top-0 z-30">
                <div class="flex items-center gap-2 sm:gap-3 min-w-0 flex-1">
                    <button onclick="toggleSidebar(true)" class="lg:hidden shrink-0 p-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">
                        <i data-lucide="menu" class="w-5 h-5"></i>
                    </button>
                    <div class="min-w-0">
                        <div class="flex items-center gap-1.5">
                            <h2 id="page-title" class="font-extrabold text-sm sm:text-base lg:text-lg text-slate-900 dark:text-white truncate">لوحة القيادة</h2>
                        </div>
                        <p id="current-date-display" class="text-[11px] text-slate-500 dark:text-slate-400 hidden sm:block truncate"></p>
                    </div>
                </div>

                <!-- Header Actions -->
                <div class="flex items-center gap-1.5 sm:gap-2.5 shrink-0">
                    <button onclick="openCustomerModal()" class="p-2 sm:px-3 sm:py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-bold shadow-md shadow-emerald-600/20 flex items-center gap-1.5 transition" title="إضافة عميل جديد">
                        <i data-lucide="user-plus" class="w-4 h-4"></i>
                        <span class="hidden md:inline">عميل جديد</span>
                    </button>

                    <button onclick="openDeleteCustomerPicker()" class="p-2 sm:px-3 sm:py-2 rounded-xl bg-rose-50 dark:bg-rose-950/40 border border-rose-200 dark:border-rose-900/50 text-rose-600 dark:text-rose-400 hover:bg-rose-600 hover:text-white text-xs sm:text-sm font-bold flex items-center gap-1.5 transition" title="حذف عميل">
                        <i data-lucide="user-minus" class="w-4 h-4"></i>
                        <span class="hidden xl:inline">حذف عميل</span>
                    </button>

                    <button onclick="switchTab('alerts')" class="relative p-2 sm:p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 hover:bg-slate-200 dark:hover:bg-slate-700 transition" title="التنبيهات">
                        <i data-lucide="bell" class="w-4 h-4 sm:w-5 sm:h-5"></i>
                        <span id="header-alert-dot" class="hidden absolute top-1.5 right-1.5 w-2.5 h-2.5 rounded-full bg-rose-500 ring-2 ring-white dark:ring-slate-900"></span>
                    </button>

                    <button onclick="switchTab('settings')" class="p-2 sm:p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 hover:bg-slate-200 dark:hover:bg-slate-700 transition" title="الإعدادات">
                        <i data-lucide="settings" class="w-4 h-4 sm:w-5 sm:h-5"></i>
                    </button>

                    <button id="header-lock-btn" onclick="lockAppNow()" class="hidden p-2 sm:p-2.5 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200/80 dark:border-amber-900/50 text-amber-600 dark:text-amber-400 hover:bg-amber-500 hover:text-white transition" title="قفل التطبيق فوراً">
                        <i data-lucide="lock" class="w-4 h-4 sm:w-5 sm:h-5"></i>
                    </button>

                    <button onclick="toggleDarkMode()" class="p-2 sm:p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 hover:bg-slate-200 dark:hover:bg-slate-700 transition" title="تبديل المظهر">
                        <i data-lucide="moon" class="w-4 h-4 sm:w-5 sm:h-5 dark:hidden"></i>
                        <i data-lucide="sun" class="w-4 h-4 sm:w-5 sm:h-5 hidden dark:block text-amber-400"></i>
                    </button>
                </div>
            </header>

            <!-- Dynamic Views Container -->
            <main class="flex-1 p-3 sm:p-4 lg:p-8 max-w-7xl w-full mx-auto space-y-4 sm:space-y-6">

                <!-- 1. DASHBOARD VIEW -->
                <section id="view-dashboard" class="view-section space-y-6">
                    <!-- Urgent & Upcoming Installments Table -->
                    <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200/80 dark:border-slate-800 overflow-hidden">
                        <div class="p-5 border-b border-slate-100 dark:border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <div>
                                <h3 class="font-bold text-base text-slate-900 dark:text-white">أقساط تستحق المتابعة الفورية</h3>
                                <p class="text-xs text-slate-400">الأقساط المتأخرة أو المستحقة خلال الأيام القادمة</p>
                            </div>
                            <button onclick="switchTab('contracts')" class="text-xs font-bold text-primary-600 dark:text-primary-400 hover:underline flex items-center gap-1">
                                <span>عرض كافة العقود</span>
                                <i data-lucide="arrow-left" class="w-4 h-4"></i>
                            </button>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-right border-collapse">
                                <thead>
                                    <tr class="bg-slate-50/80 dark:bg-slate-800/50 text-slate-500 dark:text-slate-400 text-xs border-b border-slate-100 dark:border-slate-800">
                                        <th class="py-3.5 px-4 font-bold">العميل</th>
                                        <th class="py-3.5 px-4 font-bold">العقد / السلعة</th>
                                        <th class="py-3.5 px-4 font-bold">رقم القسط</th>
                                        <th class="py-3.5 px-4 font-bold">تاريخ الاستحقاق</th>
                                        <th class="py-3.5 px-4 font-bold">المبلغ المتبقي</th>
                                        <th class="py-3.5 px-4 font-bold">الحالة</th>
                                        <th class="py-3.5 px-4 font-bold text-center">إجراءات سريعة</th>
                                    </tr>
                                </thead>
                                <tbody id="dashboard-urgent-tbody" class="divide-y divide-slate-100 dark:divide-slate-800 text-sm"></tbody>
                            </table>
                        </div>
                    </div>
                </section>

                <!-- 2. CONTRACTS VIEW -->
                <section id="view-contracts" class="view-section hidden space-y-6">
                    <div class="bg-white dark:bg-slate-900 p-4 rounded-2xl border border-slate-200/80 dark:border-slate-800 flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3">
                        <div class="relative flex-1">
                            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute right-3.5 top-1/2 -translate-y-1/2"></i>
                            <input type="text" id="contracts-search" oninput="renderContracts()" placeholder="ابحث باسم العميل، رقم الهاتف، أو اسم السلعة..." class="w-full pr-10 pl-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-primary-500">
                        </div>
                        <div class="flex items-center gap-2">
                            <select id="contracts-filter" onchange="renderContracts()" class="px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-semibold">
                                <option value="all" selected>جميع العقود (شامل المسددة)</option>
                                <option value="active">عقود نشطة</option>
                                <option value="overdue">بها متأخرات</option>
                                <option value="completed">مكتملة السداد</option>
                            </select>
                            <button onclick="openNewContractModal()" class="px-4 py-2.5 rounded-xl bg-primary-600 hover:bg-primary-700 text-white text-sm font-bold whitespace-nowrap flex items-center gap-1.5">
                                <i data-lucide="plus" class="w-4 h-4"></i>
                                <span>إضافة عقد</span>
                            </button>
                        </div>
                    </div>

                    <div id="contracts-list" class="space-y-4"></div>
                </section>

                <!-- 3. CALENDAR & SYNC VIEW -->
                <section id="view-calendar" class="view-section hidden space-y-6">
                    <div class="bg-white dark:bg-slate-900 p-4 sm:p-5 rounded-2xl border border-slate-200/80 dark:border-slate-800 flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3 sm:gap-4">
                        <div class="flex items-center justify-between sm:justify-start gap-2 sm:gap-3">
                            <button onclick="changeCalendarMonth(-1)" class="p-2 sm:p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition">
                                <i data-lucide="chevron-right" class="w-5 h-5"></i>
                            </button>
                            <h3 id="calendar-month-label" class="text-base sm:text-lg font-extrabold text-slate-900 dark:text-white min-w-[130px] sm:min-w-[160px] text-center"></h3>
                            <button onclick="changeCalendarMonth(1)" class="p-2 sm:p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition">
                                <i data-lucide="chevron-left" class="w-5 h-5"></i>
                            </button>
                                <span>تصدير الكل للتقويم</span>
                            </button>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-4 sm:gap-6">
                        <div class="lg:col-span-2 bg-white dark:bg-slate-900 p-3 sm:p-6 rounded-2xl border border-slate-200/80 dark:border-slate-800">
                            <div class="grid grid-cols-7 gap-1 sm:gap-1.5 text-center text-[10px] sm:text-xs font-extrabold text-slate-400 pb-3 border-b border-slate-100 dark:border-slate-800">
                                <div>الأحد</div>
                                <div>الإثنين</div>
                                <div>الثلاثاء</div>
                                <div>الأربعاء</div>
                                <div>الخميس</div>
                                <div>الجمعة</div>
                                <div>السبت</div>
                            </div>
                            <div id="calendar-grid" class="grid grid-cols-7 gap-1 sm:gap-1.5 pt-3"></div>
                            <div class="flex flex-wrap items-center gap-4 mt-4 pt-3 border-t border-slate-100 dark:border-slate-800 text-xs text-slate-500">
                                <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span> مدفوع</span>
                                <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span> قادم</span>
                                <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-rose-500"></span> متأخر</span>
                            </div>
                        </div>

                        <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200/80 dark:border-slate-800 flex flex-col">
                            <div class="pb-3 border-b border-slate-100 dark:border-slate-800 mb-4">
                                <span class="text-xs font-bold text-primary-600 dark:text-primary-400">تفاصيل اليوم المحدد</span>
                                <h4 id="selected-day-title" class="text-base font-extrabold text-slate-900 dark:text-white mt-0.5"></h4>
                            </div>
                            <div id="selected-day-installments" class="flex-1 space-y-3 overflow-y-auto max-h-[420px]"></div>
                        </div>
                    </div>
                </section>

                <!-- 4. ALERTS & REMINDERS VIEW -->
                <section id="view-alerts" class="view-section hidden space-y-6">
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                        <div class="bg-rose-50/70 dark:bg-rose-950/30 border border-rose-200 dark:border-rose-900/50 p-4 rounded-2xl">
                            <div class="flex items-center justify-between mb-2">
                                <h3 class="font-extrabold text-rose-700 dark:text-rose-400 text-sm flex items-center gap-2">
                                    <i data-lucide="flame" class="w-4 h-4"></i>
                                    <span>أقساط متأخرة (عاجل)</span>
                                </h3>
                                <span id="alert-count-overdue" class="px-2 py-0.5 rounded-full bg-rose-600 text-white text-xs font-bold">0</span>
                            </div>
                            <p class="text-xs text-rose-600/80 dark:text-rose-300/70">تجاوزت تاريخ الاستحقاق ولم تُسدد بالكامل</p>
                        </div>

                        <div class="bg-amber-50/70 dark:bg-amber-950/30 border border-amber-200 dark:border-amber-900/50 p-4 rounded-2xl">
                            <div class="flex items-center justify-between mb-2">
                                <h3 class="font-extrabold text-amber-700 dark:text-amber-400 text-sm flex items-center gap-2">
                                    <i data-lucide="clock" class="w-4 h-4"></i>
                                    <span>تستحق اليوم أو قريباً</span>
                                </h3>
                                <span id="alert-count-soon" class="px-2 py-0.5 rounded-full bg-amber-600 text-white text-xs font-bold">0</span>
                            </div>
                            <p class="text-xs text-amber-600/80 dark:text-amber-300/70">خلال فترة التنبيه المسبقة المحددة في الإعدادات</p>
                        </div>

                        <div class="bg-primary-50/70 dark:bg-primary-950/30 border border-primary-200 dark:border-primary-900/50 p-4 rounded-2xl flex flex-col justify-between">
                            <div class="flex items-center justify-between mb-2">
                                <h3 class="font-extrabold text-primary-700 dark:text-primary-400 text-sm flex items-center gap-2">
                                    <i data-lucide="message-square" class="w-4 h-4"></i>
                                    <span>التذكير السريع عبر واتساب</span>
                                </h3>
                                <button onclick="switchTab('settings')" class="px-2.5 py-1 rounded-lg bg-primary-600 text-white text-[11px] font-bold hover:bg-primary-700">تعديل القالب</button>
                            </div>
                            <p class="text-xs text-primary-600/80 dark:text-primary-300/70">أرسل تذكير واتساب جاهز للعميل بضغطة زر واحدة</p>
                        </div>
                    </div>

                    <div id="alerts-feed" class="space-y-3"></div>
                </section>

                <!-- 5. CUSTOMERS VIEW -->
                <section id="view-customers" class="view-section hidden space-y-6">
                    <div class="flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3 bg-white dark:bg-slate-900 p-4 rounded-2xl border border-slate-200/80 dark:border-slate-800">
                        <div class="relative flex-1">
                            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute right-3.5 top-1/2 -translate-y-1/2"></i>
                            <input type="text" id="customers-search" oninput="renderCustomers()" placeholder="ابحث عن عميل بالاسم أو رقم الهاتف..." class="w-full pr-10 pl-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                        </div>
                        <div class="flex items-center gap-2">
                            <button onclick="openCustomerModal()" class="px-4 py-2.5 rounded-xl bg-primary-600 hover:bg-primary-700 text-white text-sm font-bold flex items-center justify-center gap-1.5">
                                <i data-lucide="user-plus" class="w-4 h-4"></i>
                                <span>عميل جديد</span>
                            </button>
                            <button onclick="openDeleteCustomerPicker()" class="px-4 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-bold flex items-center justify-center gap-1.5 shadow-xs">
                                <i data-lucide="user-x" class="w-4 h-4"></i>
                                <span>حذف عميل</span>
                            </button>
                        </div>
                    </div>

                    <div id="customers-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
                </section>

                <!-- 6. SETTINGS VIEW -->
                <section id="view-settings" class="view-section hidden space-y-6">
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                        <div class="bg-white dark:bg-slate-900 p-6 rounded-2xl border border-slate-200/80 dark:border-slate-800 space-y-4">
                            <h3 class="font-bold text-base text-slate-900 dark:text-white flex items-center gap-2">
                                <i data-lucide="building-2" class="w-5 h-5 text-primary-600"></i>
                                <span>بيانات المؤسسة والعملة</span>
                            </h3>
                            <div class="space-y-3">
                                <div>
                                    <label class="block text-xs font-bold text-slate-500 mb-1">اسم المؤسسة / المتجر (يظهر في الإيصالات)</label>
                                    <input type="text" id="set-company-name" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-500 mb-1">رقم التواصل</label>
                                    <input type="text" id="set-company-phone" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                                </div>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                    <div>
                                        <label class="block text-xs font-bold text-slate-500 mb-1">العملة المستخدمة</label>
                                        <select id="set-currency" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                                            <option value="د.ع">دينار عراقي (د.ع)</option>
                                            <option value="ر.س">ريال سعودي (ر.س)</option>
                                            <option value="د.إ">درهم إماراتي (د.إ)</option>
                                            <option value="ج.م">جنيه مصري (ج.م)</option>
                                            <option value="د.أ">دينار أردني (د.أ)</option>
                                            <option value="$">دولار أمريكي ($)</option>
                                        </select>
                                    </div>
                                    <div>
                                        <label class="block text-xs font-bold text-slate-500 mb-1">قيمة القسط الواحد الافتراضية</label>
                                        <input type="number" id="set-default-installment" min="0" step="any" placeholder="مثال: 75000 (0 = تلقائي)" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-bold">
                                    </div>
                                </div>
                                <p class="text-[11px] text-slate-400">عند تحديد قيمة القسط الواحد هنا، سيقوم النظام بحساب عدد الأقساط تلقائياً عند إدخال سعر السلعة.</p>
                                <button onclick="saveSettings()" class="px-5 py-2.5 rounded-xl bg-primary-600 hover:bg-primary-700 text-white text-sm font-bold transition">حفظ الإعدادات</button>
                            </div>
                        </div>

                        <div class="bg-white dark:bg-slate-900 p-6 rounded-2xl border border-slate-200/80 dark:border-slate-800 space-y-4">
                            <h3 class="font-bold text-base text-slate-900 dark:text-white flex items-center gap-2">
                                <i data-lucide="bell-ring" class="w-5 h-5 text-amber-500"></i>
                                <span>إعدادات التنبيهات ورسائل التذكير</span>
                            </h3>
                            <div class="space-y-3">
                                <div>
                                    <label class="block text-xs font-bold text-slate-500 mb-1">التنبيه المسبق قبل الاستحقاق (بالأيام)</label>
                                    <input type="number" id="set-reminder-days" min="1" max="30" value="7" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-500 mb-1">قالب رسالة التذكير عبر واتساب</label>
                                    <textarea id="set-whatsapp-template" rows="3" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs leading-relaxed"></textarea>
                                    <p class="text-[11px] text-slate-400 mt-1">المتغيرات المتاحة: <code class="text-primary-600">{customer}</code> ، <code class="text-primary-600">{contract}</code> ، <code class="text-primary-600">{number}</code> ، <code class="text-primary-600">{amount}</code> ، <code class="text-primary-600">{date}</code></p>
                                </div>
                                <button onclick="saveAlertSettings()" class="px-4 py-2 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold transition">حفظ إعدادات التنبيهات</button>
                            </div>
                        </div>

                        <div class="lg:col-span-2 bg-white dark:bg-slate-900 p-6 rounded-2xl border border-slate-200/80 dark:border-slate-800 space-y-4">
                            <div class="flex flex-wrap items-center justify-between gap-2">
                                <h3 class="font-bold text-base text-slate-900 dark:text-white flex items-center gap-2">
                                    <i data-lucide="database-backup" class="w-5 h-5 text-emerald-600"></i>
                                    <span>النسخ الاحتياطي واستعادة البيانات</span>
                                </h3>
                                <span id="offline-status-badge" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300 shrink-0" title="حفظ مباشر مزدوج في ذاكرة الجهاز ويعمل بدون إنترنت">
                                    <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                                    <span id="offline-status-text">حفظ مباشر بالتخزين (بدون نت)</span>
                                </span>
                            </div>
                            <p class="text-xs text-slate-500 leading-relaxed">يتم حفظ جميع البيانات مباشرة وبشكل فوري ومزدوج في ذاكرة الجهاز الداخلية (IndexedDB + LocalStorage) ليعمل التطبيق بكفاءة 100% بدون الحاجة للإنترنت. يمكنك أيضاً تصدير نسخة احتياطية بصيغة JSON.</p>
                            <div class="flex flex-wrap gap-3 pt-2">
                                <button onclick="exportBackupJSON()" class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold flex items-center gap-1.5">
                                    <i data-lucide="download" class="w-4 h-4"></i>
                                    <span>تحميل نسخة احتياطية (JSON)</span>
                                </button>
                                <label class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-xs font-bold flex items-center gap-1.5 cursor-pointer">
                                    <i data-lucide="upload" class="w-4 h-4"></i>
                                    <span>استعادة نسخة احتياطية</span>
                                    <input type="file" accept=".json,.txt,application/json,text/plain" onchange="importBackupJSON(event)" class="hidden">
                                </label>
                                <button onclick="copyBackup()" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-xs font-bold">نسخ البيانات</button>
                                <button onclick="shareBackup()" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-xs font-bold">مشاركة النسخة</button>
                            </div>
                            <textarea id="backup-text" rows="3" dir="ltr" placeholder="الصق هنا نص النسخة الاحتياطية" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs"></textarea>
                            <button onclick="restoreBackupText(document.getElementById('backup-text').value)" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-xs font-bold">استعادة من النص الملصق</button>
                            <p id="backup-msg" class="text-xs font-bold text-emerald-600"></p>
                        </div>

                        <!-- Security & Password Protection Card -->
                        <div class="lg:col-span-2 bg-white dark:bg-slate-900 p-6 rounded-2xl border border-slate-200/80 dark:border-slate-800 space-y-4">
                            <div class="flex flex-wrap items-center justify-between gap-2">
                                <h3 class="font-bold text-base text-slate-900 dark:text-white flex items-center gap-2">
                                    <i data-lucide="shield-check" class="w-5 h-5 text-primary-600"></i>
                                    <span>نظام الحماية وكلمة السر (SHA-256)</span>
                                </h3>
                                <span id="security-status-badge" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-bold bg-slate-100 text-slate-600 dark:bg-slate-800 dark:text-slate-300">
                                    غير مفعّل
                                </span>
                            </div>
                            <p class="text-xs text-slate-500 leading-relaxed">احمِ عقودك وبيانات عملائك بكلمة سر مشفرة بتقنية SHA-256 داخل الجهاز (تعمل بدون إنترنت وتمنع فتح التطبيق إلا بكلمة المرور).</p>

                            <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
                                <div id="sec-current-pass-wrap" class="hidden">
                                    <label class="block text-xs font-bold text-slate-500 mb-1">كلمة السر الحالية *</label>
                                    <input type="password" id="sec-current-password" placeholder="أدخل كلمة السر الحالية" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-500 mb-1">كلمة السر الجديدة (4 أحرف/أرقام فأكثر) *</label>
                                    <input type="password" id="sec-new-password" placeholder="أدخل كلمة سر قوية" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-500 mb-1">تأكيد كلمة السر الجديدة *</label>
                                    <input type="password" id="sec-confirm-password" placeholder="أعد كتابة كلمة السر" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                                <div>
                                    <label class="block text-xs font-bold text-slate-500 mb-1">القفل التلقائي عند عدم الاستخدام</label>
                                    <select id="sec-auto-lock-minutes" onchange="saveSecurityAutoLock()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                                        <option value="0">معطّل (يُقفل عند إغلاق الصفحة فقط)</option>
                                        <option value="1">بعد دقيقة واحدة من الخمول</option>
                                        <option value="5">بعد 5 دقائق من الخمول</option>
                                        <option value="15">بعد 15 دقيقة من الخمول</option>
                                    </select>
                                </div>
                                <div class="flex items-end">
                                    <p id="sec-feedback-msg" class="text-xs font-bold text-emerald-600 hidden py-2"></p>
                                </div>
                            </div>

                            <div class="flex flex-wrap items-center gap-2.5 pt-2">
                                <button type="button" onclick="saveAppPassword()" class="px-5 py-2.5 rounded-xl bg-primary-600 hover:bg-primary-700 text-white text-xs font-bold flex items-center gap-1.5 transition">
                                    <i data-lucide="key-round" class="w-4 h-4"></i>
                                    <span id="sec-save-btn-text">تفعيل وحفظ كلمة السر</span>
                                </button>
                                <button type="button" id="sec-lock-now-btn" onclick="lockAppNow()" class="hidden px-4 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-bold flex items-center gap-1.5 transition">
                                    <i data-lucide="lock" class="w-4 h-4"></i>
                                    <span>قفل التطبيق الآن</span>
                                </button>
                                <button type="button" id="sec-disable-btn" onclick="disableAppPassword()" class="hidden px-4 py-2.5 rounded-xl bg-rose-50 dark:bg-rose-950/40 text-rose-600 hover:bg-rose-600 hover:text-white text-xs font-bold flex items-center gap-1.5 transition">
                                    <i data-lucide="shield-off" class="w-4 h-4"></i>
                                    <span>إلغاء كلمة السر</span>
                                </button>
                            </div>
                        </div>
                    </div>
                </section>

            </main>
        </div>
    </div>

    <!-- ================= MODALS ================= -->

    <!-- 1. New / Edit Contract Modal -->
    <div id="modal-contract" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
        <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-xl w-full border border-slate-200 dark:border-slate-800 shadow-2xl overflow-hidden max-h-[92vh] flex flex-col">
            <div class="px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
                <h3 id="contract-modal-title" class="font-extrabold text-base text-slate-900 dark:text-white">إنشاء عقد تقسيط جديد</h3>
                <button onclick="closeModal('modal-contract')" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handleContractSubmit(event)" class="p-6 overflow-y-auto space-y-4">
                <input type="hidden" id="contract-edit-id">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <div class="flex items-center justify-between mb-1">
                            <label class="block text-xs font-bold text-slate-600 dark:text-slate-400">العميل *</label>
                            <div class="flex items-center gap-2">
                                <button type="button" id="delete-contract-cust-btn" onclick="deleteSelectedContractCustomer()" class="hidden text-[11px] font-bold text-rose-600 hover:underline">مسح العميل</button>
                                <button type="button" id="toggle-new-cust-btn" onclick="toggleInlineNewCustomer()" class="text-[11px] font-bold text-primary-600 dark:text-primary-400 hover:underline">+ عميل جديد</button>
                            </div>
                        </div>
                        <select id="contract-customer" onchange="syncContractCustomerPhone()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"></select>
                        <input type="text" id="contract-new-customer-name" placeholder="أدخل اسم العميل الجديد..." class="hidden w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-primary-400 dark:border-primary-600 text-sm">
                        <div id="edit-contract-customer-name-wrap" class="hidden mt-2">
                            <label class="block text-[11px] font-bold text-primary-600 dark:text-primary-400 mb-1">تعديل اسم العميل المحدد:</label>
                            <input type="text" id="contract-edit-customer-name" placeholder="اسم العميل..." class="w-full px-3 py-2 rounded-xl bg-primary-50/40 dark:bg-slate-800 border border-primary-200 dark:border-slate-700 text-xs font-bold">
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">خانة رقم الهاتف (واتساب) *</label>
                        <input type="tel" id="contract-customer-phone" required dir="ltr" placeholder="07701234567" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm text-right font-mono font-bold">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">اسم السلعة / الخدمة *</label>
                    <input type="text" id="contract-title" required placeholder="مثال: آيفون 15 برو ماكس" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                </div>

                <div id="edit-recalc-toggle-wrap" class="hidden p-3 rounded-xl bg-amber-50/70 dark:bg-amber-950/30 border border-amber-200/80 dark:border-amber-900/50">
                    <label class="flex items-center gap-2 cursor-pointer">
                        <input type="checkbox" id="contract-recalculate-schedule" onchange="toggleEditFinancialFields()" class="w-4 h-4 accent-amber-600 rounded">
                        <span class="text-xs font-bold text-amber-800 dark:text-amber-300">تعديل سعر السلعة والأقساط وإعادة جدولة الأقساط تلقائياً</span>
                    </label>
                </div>

                <div id="contract-financial-fields" class="space-y-4">
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                        <div>
                            <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">السعر الأساسي *</label>
                            <input type="number" id="contract-price" min="1" step="any" dir="ltr" oninput="onContractPriceOrDownChange()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm text-right font-bold">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">الدفعة المقدمة</label>
                            <input type="number" id="contract-downpayment" min="0" value="0" step="any" dir="ltr" oninput="onContractPriceOrDownChange()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm text-right font-bold">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">نسبة الربح / الفائدة (%)</label>
                            <input type="number" id="contract-interest" min="0" value="0" step="any" dir="ltr" placeholder="0" oninput="onContractPriceOrDownChange()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm text-right font-bold">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">قيمة القسط الواحد</label>
                            <input type="number" id="contract-single-installment" min="1" step="any" dir="ltr" placeholder="يُحسب تلقائياً أو أدخله يدوياً" oninput="onSingleInstallmentInput()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-primary-300 dark:border-primary-700 text-sm text-right font-extrabold text-primary-600 dark:text-primary-400">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">عدد الأقساط *</label>
                            <input type="number" id="contract-count" min="1" max="120" value="6" dir="ltr" oninput="onInstallmentCountInput()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm text-right font-bold">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">دورية السداد</label>
                            <select id="contract-frequency" onchange="calculateContractPreview()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                                <option value="monthly">شهري</option>
                                <option value="weekly">أسبوعي</option>
                                <option value="quarterly">ربع سنوي (كل 3 أشهر)</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">تاريخ أول قسط *</label>
                            <input type="date" id="contract-start-date" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                        </div>
                    </div>

                    <div class="p-3.5 rounded-2xl bg-primary-50/70 dark:bg-primary-950/30 border border-primary-100 dark:border-primary-900/50 grid grid-cols-3 gap-2 text-center">
                        <div class="min-w-0">
                            <span class="text-[11px] text-slate-500 block">المبلغ المموّل</span>
                            <strong id="prev-financed" class="text-xs sm:text-sm font-extrabold text-slate-800 dark:text-white whitespace-nowrap">0</strong>
                        </div>
                        <div class="min-w-0">
                            <span class="text-[11px] text-slate-500 block">قيمة القسط الواحد</span>
                            <strong id="prev-installment" class="text-xs sm:text-sm font-extrabold text-primary-600 dark:text-primary-400 whitespace-nowrap">0</strong>
                        </div>
                        <div class="min-w-0">
                            <span class="text-[11px] text-slate-500 block">الإجمالي النهائي</span>
                            <strong id="prev-total" class="text-xs sm:text-sm font-extrabold text-emerald-600 whitespace-nowrap">0</strong>
                        </div>
                    </div>
                </div>

                <div class="flex items-center justify-between gap-2 pt-2">
                    <button type="button" id="contract-delete-item-btn" onclick="deleteContractFromModal()" class="hidden px-3.5 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold flex items-center gap-1.5">
                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                        <span>حذف السلعة</span>
                    </button>
                    <div class="flex items-center gap-2 mr-auto">
                        <button type="button" onclick="closeModal('modal-contract')" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">إلغاء</button>
                        <button type="submit" id="contract-submit-btn" class="px-5 py-2.5 rounded-xl bg-primary-600 hover:bg-primary-700 text-white text-xs font-bold">توليد جدول الأقساط وحفظ العقد</button>
                    </div>
                </div>
            </form>
        </div>
    </div>

    <!-- 2. Edit Installment Modal -->
    <div id="modal-edit-installment" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
        <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-md w-full border border-slate-200 dark:border-slate-800 shadow-2xl overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
                <h3 class="font-extrabold text-base text-slate-900 dark:text-white">تعديل بيانات القسط</h3>
                <button onclick="closeModal('modal-edit-installment')" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handleEditInstallmentSubmit(event)" class="p-6 space-y-4">
                <input type="hidden" id="edit-inst-contract-id">
                <input type="hidden" id="edit-inst-id">
                <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700">
                    <div id="edit-inst-customer" class="font-extrabold text-sm text-slate-900 dark:text-white"></div>
                    <div id="edit-inst-contract" class="text-xs text-slate-500 mt-0.5"></div>
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">رقم هاتف العميل (واتساب)</label>
                    <input type="tel" id="edit-inst-phone" dir="ltr" placeholder="07701234567" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-mono font-bold text-right">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">تاريخ الاستحقاق *</label>
                    <input type="date" id="edit-inst-date" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">قيمة القسط *</label>
                        <input type="number" id="edit-inst-amount" min="1" step="any" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-bold">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">المبلغ المدفوع</label>
                        <input type="number" id="edit-inst-paid" min="0" step="any" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-bold">
                    </div>
                </div>
                <div class="flex items-center justify-end gap-2 pt-2">
                    <button type="button" onclick="closeModal('modal-edit-installment')" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">إلغاء</button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl bg-primary-600 hover:bg-primary-700 text-white text-xs font-bold">حفظ التعديلات</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 3. Record Payment Modal -->
    <div id="modal-payment" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
        <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-md w-full border border-slate-200 dark:border-slate-800 shadow-2xl overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
                <h3 class="font-extrabold text-base text-slate-900 dark:text-white">تسجيل دفعة سداد</h3>
                <button onclick="closeModal('modal-payment')" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handlePaymentSubmit(event)" class="p-6 space-y-4">
                <input type="hidden" id="pay-contract-id">
                <input type="hidden" id="pay-installment-id">
                <div class="p-3.5 rounded-xl bg-emerald-50/70 dark:bg-emerald-950/30 border border-emerald-200/70 dark:border-emerald-900/50 space-y-1">
                    <div id="pay-customer-name" class="font-extrabold text-sm text-slate-900 dark:text-white"></div>
                    <div id="pay-contract-title" class="text-xs text-slate-500"></div>
                    <div class="text-xs pt-1">المتبقي للسداد: <strong id="pay-remaining-amount" class="text-emerald-600 font-extrabold"></strong></div>
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">رقم هاتف العميل (واتساب للإيصال)</label>
                    <input type="tel" id="pay-customer-phone-input" dir="ltr" placeholder="07701234567" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-mono font-bold text-right">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">المبلغ المدفوع الآن *</label>
                        <input type="number" id="pay-amount" min="0.01" step="any" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-extrabold text-emerald-600">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">تاريخ السداد *</label>
                        <input type="date" id="pay-date" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">طريقة الدفع</label>
                    <select id="pay-method" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                        <option value="نقدي">نقدي</option>
                        <option value="تحويل بنكي / زين كاش">تحويل بنكي / زين كاش</option>
                        <option value="بطاقة مصرفية">بطاقة مصرفية</option>
                    </select>
                </div>
                <div class="flex items-center justify-end gap-2 pt-2">
                    <button type="button" onclick="closeModal('modal-payment')" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">إلغاء</button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">تأكيد السداد وإصدار الإيصال</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 4. Add / Edit Customer Modal -->
    <div id="modal-customer" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
        <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-md w-full border border-slate-200 dark:border-slate-800 shadow-2xl overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
                <h3 id="customer-modal-title" class="font-extrabold text-base text-slate-900 dark:text-white">إضافة عميل جديد</h3>
                <button onclick="closeModal('modal-customer')" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handleCustomerSubmit(event)" class="p-6 space-y-4">
                <input type="hidden" id="cust-id">
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">اسم العميل الكامل *</label>
                    <input type="text" id="cust-name" required placeholder="أدخل اسم العميل..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">رقم الهاتف (واتساب) *</label>
                    <input type="tel" id="cust-phone" required dir="ltr" placeholder="07701234567" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-mono font-bold text-right">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">ملاحظات / العنوان</label>
                    <textarea id="cust-notes" rows="2" placeholder="العنوان أو ملاحظات إضافية..." class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs"></textarea>
                </div>
                <div class="flex items-center justify-between gap-2 pt-2">
                    <button type="button" id="cust-delete-btn" onclick="deleteCustomerFromModal()" class="hidden px-3.5 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold flex items-center gap-1.5">
                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                        <span>حذف العميل</span>
                    </button>
                    <div class="flex items-center gap-2 mr-auto">
                        <button type="button" onclick="closeModal('modal-customer')" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">إلغاء</button>
                        <button type="submit" class="px-5 py-2.5 rounded-xl bg-primary-600 hover:bg-primary-700 text-white text-xs font-bold">حفظ بيانات العميل</button>
                    </div>
                </div>
            </form>
        </div>
    </div>

    <!-- 5. Payment Receipt Modal -->
    <div id="modal-receipt" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
        <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-md w-full border border-slate-200 dark:border-slate-800 shadow-2xl overflow-hidden">
            <select id="rec-select" class="hidden m-3 mb-0 px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold no-print"></select>
            <div id="receipt-print-area" class="p-6 space-y-4">
                <div class="text-center border-b border-dashed border-slate-200 dark:border-slate-700 pb-4">
                    <h4 id="rec-company-name" class="font-extrabold text-lg text-slate-900 dark:text-white"></h4>
                    <p id="rec-company-phone" class="text-xs text-slate-500"></p>
                    <span class="inline-block mt-2 px-3 py-1 rounded-full bg-emerald-50 dark:bg-emerald-900/30 text-emerald-600 text-xs font-extrabold">سند قبض / إيصال سداد قسط</span>
                </div>
                <div class="space-y-2 text-xs">
                    <div class="flex justify-between"><span class="text-slate-500">رقم الإيصال:</span><strong id="rec-number"></strong></div>
                    <div class="flex justify-between"><span class="text-slate-500">تاريخ الإصدار:</span><strong id="rec-date"></strong></div>
                    <div class="flex justify-between"><span class="text-slate-500">اسم العميل:</span><strong id="rec-customer"></strong></div>
                    <div class="flex justify-between"><span class="text-slate-500">رقم الهاتف:</span><strong id="rec-customer-phone" dir="ltr" class="font-mono"></strong></div>
                    <div class="flex justify-between"><span class="text-slate-500">العقد / السلعة:</span><strong id="rec-contract"></strong></div>
                    <div class="flex justify-between"><span class="text-slate-500">رقم القسط:</span><strong id="rec-inst-num"></strong></div>
                    <div class="flex justify-between"><span class="text-slate-500">طريقة الدفع:</span><strong id="rec-method"></strong></div>
                </div>
                <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 flex items-center justify-between">
                    <span class="text-xs font-bold text-slate-600 dark:text-slate-300">المبلغ المدفوع</span>
                    <strong id="rec-amount" class="text-lg font-extrabold text-emerald-600"></strong>
                </div>
                <p class="text-[11px] text-center text-slate-400">شكراً لالتزامكم بالسداد في الموعد المحدد</p>
            </div>
            <div class="px-6 py-4 bg-slate-50 dark:bg-slate-800/50 border-t border-slate-100 dark:border-slate-800 flex flex-wrap items-center justify-end gap-2 no-print">
                <button onclick="closeModal('modal-receipt')" class="px-4 py-2 rounded-xl bg-slate-200 dark:bg-slate-700 text-xs font-bold">إغلاق</button>
                <button id="rec-whatsapp-btn" class="px-4 py-2 rounded-xl bg-[#25D366] hover:bg-[#1ebe5d] text-white text-xs font-bold flex items-center gap-1.5 shadow-xs">
                    <svg viewBox="0 0 24 24" fill="currentColor" class="w-4 h-4"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/></svg>
                    <span>إرسال واتساب</span>
                </button>
                <button onclick="window.print()" class="px-4 py-2 rounded-xl bg-primary-600 hover:bg-primary-700 text-white text-xs font-bold flex items-center gap-1.5">
                    <i data-lucide="printer" class="w-4 h-4"></i>
                    <span>طباعة</span>
                </button>
            </div>
        </div>
    </div>

    <!-- 6. Quick WhatsApp Send & Phone Editor Modal -->
    <div id="modal-whatsapp" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
        <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-md w-full border border-slate-200 dark:border-slate-800 shadow-2xl overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
                <div class="flex items-center gap-2 text-[#1da851]">
                    <svg viewBox="0 0 24 24" fill="currentColor" class="w-5 h-5" aria-hidden="true"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/></svg>
                    <h3 class="font-extrabold text-base text-slate-900 dark:text-white">إرسال رسالة واتساب</h3>
                </div>
                <button onclick="closeModal('modal-whatsapp')" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handleWhatsAppModalSubmit(event)" class="p-6 space-y-4">
                <input type="hidden" id="wa-modal-customer-id">
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">اسم المستلم</label>
                    <input type="text" id="wa-modal-customer-name" readonly class="w-full px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800/60 border border-slate-200 dark:border-slate-700 text-xs font-bold text-slate-700 dark:text-slate-300">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">رقم هاتف واتساب (مع رمز الدولة) *</label>
                    <input type="tel" id="wa-modal-phone" required dir="ltr" placeholder="9647701234567" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-mono font-bold text-right">
                    <label class="flex items-center gap-2 mt-1.5 cursor-pointer">
                        <input type="checkbox" id="wa-modal-save-phone" checked class="w-3.5 h-3.5 accent-[#25D366] rounded">
                        <span class="text-[11px] text-slate-500">حفظ وتحديث رقم الهاتف في ملف العميل تلقائياً</span>
                    </label>
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1">نص الرسالة</label>
                    <textarea id="wa-modal-message" rows="5" required class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs leading-relaxed"></textarea>
                </div>
                <div class="flex items-center justify-end gap-2 pt-2">
                    <button type="button" onclick="closeModal('modal-whatsapp')" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">إلغاء</button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl bg-[#25D366] hover:bg-[#1ebe5d] text-white text-xs font-bold flex items-center gap-1.5 shadow-md">
                        <svg viewBox="0 0 24 24" fill="currentColor" class="w-4 h-4"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/></svg>
                        <span>إرسال الآن عبر واتساب</span>
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Custom Confirm Modal -->
    <div id="modal-confirm" class="fixed inset-0 z-[60] hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
        <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-sm w-full border border-slate-200 dark:border-slate-800 shadow-2xl p-6 text-center space-y-4">
            <div class="w-12 h-12 rounded-full bg-rose-100 dark:bg-rose-900/30 text-rose-600 mx-auto flex items-center justify-center">
                <i data-lucide="alert-circle" class="w-6 h-6"></i>
            </div>
            <h4 id="confirm-title" class="font-extrabold text-base text-slate-900 dark:text-white">تأكيد الإجراء</h4>
            <p id="confirm-message" class="text-xs text-slate-500 leading-relaxed"></p>
            <div class="flex items-center justify-center gap-2 pt-2">
                <button onclick="closeModal('modal-confirm')" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">تراجع</button>
                <button id="confirm-yes-btn" class="px-5 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold">نعم، متابعة</button>
            </div>
        </div>
    </div>

    <!-- Delete Customer Selector Modal -->
    <div id="modal-delete-customer" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
        <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-md w-full border border-slate-200 dark:border-slate-800 shadow-2xl overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
                <h3 class="font-extrabold text-base text-rose-600 flex items-center gap-2">
                    <i data-lucide="user-x" class="w-5 h-5"></i>
                    <span>حذف عميل مع التأكيد</span>
                </h3>
                <button onclick="closeModal('modal-delete-customer')" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-6 space-y-4">
                <div>
                    <label class="block text-xs font-bold text-slate-600 dark:text-slate-400 mb-1.5">اختر العميل المراد حذفه *</label>
                    <select id="delete-customer-select" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-bold"></select>
                </div>
                <p class="text-[11px] text-rose-500 bg-rose-50 dark:bg-rose-950/30 p-3 rounded-xl border border-rose-200/70 dark:border-rose-900/50">
                    سيتم عرض رسالة تأكيد نهائية توضح عدد العقود والأقساط المرتبطة بالعميل قبل إتمام عملية الحذف.
                </p>
                <div class="flex items-center justify-end gap-2 pt-2">
                    <button type="button" onclick="closeModal('modal-delete-customer')" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">إلغاء</button>
                    <button type="button" onclick="confirmSelectedCustomerDeletion()" class="px-5 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold flex items-center gap-1.5">
                        <i data-lucide="trash-2" class="w-4 h-4"></i>
                        <span>حذف العميل</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        const ICONS = {"alert-circle":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><circle cx=\"12\" cy=\"12\" r=\"10\"></circle><line x1=\"12\" x2=\"12\" y1=\"8\" y2=\"12\"></line><line x1=\"12\" x2=\"12.01\" y1=\"16\" y2=\"16\"></line></svg>","arrow-left":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"m12 19-7-7 7-7\"></path><path d=\"M19 12H5\"></path></svg>","bell":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9\"></path><path d=\"M10.3 21a1.94 1.94 0 0 0 3.4 0\"></path></svg>","bell-ring":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9\"></path><path d=\"M10.3 21a1.94 1.94 0 0 0 3.4 0\"></path><path d=\"M4 2C2.8 3.7 2 5.7 2 8\"></path><path d=\"M22 8c0-2.3-.8-4.3-2-6\"></path></svg>","building-2":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M6 22V4a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2v18Z\"></path><path d=\"M6 12H4a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h2\"></path><path d=\"M18 9h2a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2h-2\"></path><path d=\"M10 6h4\"></path><path d=\"M10 10h4\"></path><path d=\"M10 14h4\"></path><path d=\"M10 18h4\"></path></svg>","calendar-check-2":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M8 2v4\"></path><path d=\"M16 2v4\"></path><path d=\"M21 14V6a2 2 0 0 0-2-2H5a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h8\"></path><path d=\"M3 10h18\"></path><path d=\"m16 20 2 2 4-4\"></path></svg>","calendar-days":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M8 2v4\"></path><path d=\"M16 2v4\"></path><rect width=\"18\" height=\"18\" x=\"3\" y=\"4\" rx=\"2\"></rect><path d=\"M3 10h18\"></path><path d=\"M8 14h.01\"></path><path d=\"M12 14h.01\"></path><path d=\"M16 14h.01\"></path><path d=\"M8 18h.01\"></path><path d=\"M12 18h.01\"></path><path d=\"M16 18h.01\"></path></svg>","calendar-plus":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M8 2v4\"></path><path d=\"M16 2v4\"></path><path d=\"M21 13V6a2 2 0 0 0-2-2H5a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h8\"></path><path d=\"M3 10h18\"></path><path d=\"M16 19h6\"></path><path d=\"M19 16v6\"></path></svg>","chevron-left":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"m15 18-6-6 6-6\"></path></svg>","chevron-right":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"m9 18 6-6-6-6\"></path></svg>","clock":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><circle cx=\"12\" cy=\"12\" r=\"10\"></circle><polyline points=\"12 6 12 12 16 14\"></polyline></svg>","database-backup":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><ellipse cx=\"12\" cy=\"5\" rx=\"9\" ry=\"3\"></ellipse><path d=\"M3 12a9 3 0 0 0 5 2.69\"></path><path d=\"M21 9.3V5\"></path><path d=\"M3 5v14a9 3 0 0 0 6.47 2.88\"></path><path d=\"M12 12v4h4\"></path><path d=\"M13 20a5 5 0 0 0 9-3 4.5 4.5 0 0 0-4.5-4.5c-1.33 0-2.54.54-3.41 1.41L12 16\"></path></svg>","download":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4\"></path><polyline points=\"7 10 12 15 17 10\"></polyline><line x1=\"12\" x2=\"12\" y1=\"15\" y2=\"3\"></line></svg>","download-cloud":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M12 13v8l-4-4\"></path><path d=\"m12 21 4-4\"></path><path d=\"M4.393 15.269A7 7 0 1 1 15.71 8h1.79a4.5 4.5 0 0 1 2.436 8.284\"></path></svg>","edit-2":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M21.174 6.812a1 1 0 0 0-3.986-3.987L3.842 16.174a2 2 0 0 0-.5.83l-1.321 4.352a.5.5 0 0 0 .623.622l4.353-1.32a2 2 0 0 0 .83-.497z\"></path></svg>","edit-3":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M12 20h9\"></path><path d=\"M16.376 3.622a1 1 0 0 1 3.002 3.002L7.368 18.635a2 2 0 0 1-.855.506l-2.872.838a.5.5 0 0 1-.62-.62l.838-2.872a2 2 0 0 1 .506-.854z\"></path></svg>","eye":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0\"></path><circle cx=\"12\" cy=\"12\" r=\"3\"></circle></svg>","file-spreadsheet":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z\"></path><path d=\"M14 2v4a2 2 0 0 0 2 2h4\"></path><path d=\"M8 13h2\"></path><path d=\"M14 13h2\"></path><path d=\"M8 17h2\"></path><path d=\"M14 17h2\"></path></svg>","flame":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M8.5 14.5A2.5 2.5 0 0 0 11 12c0-1.38-.5-2-1-3-1.072-2.143-.224-4.054 2-6 .5 2.5 2 4.9 4 6.5 2 1.6 3 3.5 3 5.5a7 7 0 1 1-14 0c0-1.153.433-2.294 1-3a2.5 2.5 0 0 0 2.5 2.5z\"></path></svg>","key-round":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M2.586 17.414A2 2 0 0 0 2 18.828V21a1 1 0 0 0 1 1h3a1 1 0 0 0 1-1v-1a1 1 0 0 1 1-1h1a1 1 0 0 0 1-1v-1a1 1 0 0 1 1-1h.172a2 2 0 0 0 1.414-.586l.814-.814a6.5 6.5 0 1 0-4-4z\"></path><circle cx=\"16.5\" cy=\"7.5\" r=\".5\" fill=\"currentColor\"></circle></svg>","layout-dashboard":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><rect width=\"7\" height=\"9\" x=\"3\" y=\"3\" rx=\"1\"></rect><rect width=\"7\" height=\"5\" x=\"14\" y=\"3\" rx=\"1\"></rect><rect width=\"7\" height=\"9\" x=\"14\" y=\"12\" rx=\"1\"></rect><rect width=\"7\" height=\"5\" x=\"3\" y=\"16\" rx=\"1\"></rect></svg>","lock":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><rect width=\"18\" height=\"11\" x=\"3\" y=\"11\" rx=\"2\" ry=\"2\"></rect><path d=\"M7 11V7a5 5 0 0 1 10 0v4\"></path></svg>","menu":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><line x1=\"4\" x2=\"20\" y1=\"12\" y2=\"12\"></line><line x1=\"4\" x2=\"20\" y1=\"6\" y2=\"6\"></line><line x1=\"4\" x2=\"20\" y1=\"18\" y2=\"18\"></line></svg>","message-square":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z\"></path></svg>","moon":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z\"></path></svg>","plus":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M5 12h14\"></path><path d=\"M12 5v14\"></path></svg>","printer":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2\"></path><path d=\"M6 9V3a1 1 0 0 1 1-1h10a1 1 0 0 1 1 1v6\"></path><rect x=\"6\" y=\"14\" width=\"12\" height=\"8\" rx=\"1\"></rect></svg>","refresh-cw":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8\"></path><path d=\"M21 3v5h-5\"></path><path d=\"M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16\"></path><path d=\"M8 16H3v5\"></path></svg>","search":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><circle cx=\"11\" cy=\"11\" r=\"8\"></circle><path d=\"m21 21-4.3-4.3\"></path></svg>","settings":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z\"></path><circle cx=\"12\" cy=\"12\" r=\"3\"></circle></svg>","shield-check":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z\"></path><path d=\"m9 12 2 2 4-4\"></path></svg>","shield-off":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"m2 2 20 20\"></path><path d=\"M5 5a1 1 0 0 0-1 1v7c0 5 3.5 7.5 7.67 8.94a1 1 0 0 0 .67.01c2.35-.82 4.48-1.97 5.9-3.71\"></path><path d=\"M9.309 3.652A12.252 12.252 0 0 0 11.24 2.28a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1v7a9.784 9.784 0 0 1-.08 1.264\"></path></svg>","sun":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><circle cx=\"12\" cy=\"12\" r=\"4\"></circle><path d=\"M12 2v2\"></path><path d=\"M12 20v2\"></path><path d=\"m4.93 4.93 1.41 1.41\"></path><path d=\"m17.66 17.66 1.41 1.41\"></path><path d=\"M2 12h2\"></path><path d=\"M20 12h2\"></path><path d=\"m6.34 17.66-1.41 1.41\"></path><path d=\"m19.07 4.93-1.41 1.41\"></path></svg>","trash-2":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M3 6h18\"></path><path d=\"M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6\"></path><path d=\"M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2\"></path><line x1=\"10\" x2=\"10\" y1=\"11\" y2=\"17\"></line><line x1=\"14\" x2=\"14\" y1=\"11\" y2=\"17\"></line></svg>","upload":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4\"></path><polyline points=\"17 8 12 3 7 8\"></polyline><line x1=\"12\" x2=\"12\" y1=\"3\" y2=\"15\"></line></svg>","user-minus":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2\"></path><circle cx=\"9\" cy=\"7\" r=\"4\"></circle><line x1=\"22\" x2=\"16\" y1=\"11\" y2=\"11\"></line></svg>","user-plus":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2\"></path><circle cx=\"9\" cy=\"7\" r=\"4\"></circle><line x1=\"19\" x2=\"19\" y1=\"8\" y2=\"14\"></line><line x1=\"22\" x2=\"16\" y1=\"11\" y2=\"11\"></line></svg>","user-x":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2\"></path><circle cx=\"9\" cy=\"7\" r=\"4\"></circle><line x1=\"17\" x2=\"22\" y1=\"8\" y2=\"13\"></line><line x1=\"22\" x2=\"17\" y1=\"8\" y2=\"13\"></line></svg>","users":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2\"></path><circle cx=\"9\" cy=\"7\" r=\"4\"></circle><path d=\"M22 21v-2a4 4 0 0 0-3-3.87\"></path><path d=\"M16 3.13a4 4 0 0 1 0 7.75\"></path></svg>","x":"<svg stroke=\"currentColor\" fill=\"none\" stroke-width=\"2\" viewBox=\"0 0 24 24\" stroke-linecap=\"round\" stroke-linejoin=\"round\" xmlns=\"http://www.w3.org/2000/svg\"><path d=\"M18 6 6 18\"></path><path d=\"m6 6 12 12\"></path></svg>"};

        // --- State & Storage Keys ---
        const STORAGE_KEY = 'qist_pro_data_v3';
        const DB_NAME = 'QistProOfflineDB';
        const DB_STORE = 'appStateStore';
        let currentTab = 'dashboard';
        let calendarCursor = new Date();
        let selectedCalendarDateStr = formatDateISO(new Date());
        let cashflowChartInstance = null;
        let statusChartInstance = null;

        const DEFAULT_WHATSAPP_TEMPLATE = "السلام عليكم أ/ {customer}،\nنود تذكيركم بموعد استحقاق القسط رقم ({number}) الخاص بعقد ({contract}) بمبلغ ({amount}) وذلك بتاريخ ({date}).\nشكراً لتعاونكم.";

        let appState = {
            company: {
                name: 'قِسط برو',
                phone: '',
                currency: 'د.ع',
                defaultInstallmentAmount: 0
            },
            alertsConfig: {
                reminderDays: 7,
                whatsappTemplate: DEFAULT_WHATSAPP_TEMPLATE
            },
            security: {
                enabled: false,
                passwordHash: '',
                salt: '',
                autoLockMinutes: 0
            },
            customers: [],
            contracts: []
        };

        // --- Offline Cryptographic Security (SHA-256 + Fallback Hash) ---
        let isAppUnlocked = false;
        let failedUnlockAttempts = 0;
        let lockCooldownUntil = 0;
        let autoLockTimer = null;

        function generateRandomSalt() {
            const arr = new Uint8Array(16);
            if (window.crypto && window.crypto.getRandomValues) {
                window.crypto.getRandomValues(arr);
            } else {
                for (let i = 0; i < arr.length; i++) arr[i] = Math.floor(Math.random() * 256);
            }
            return Array.from(arr, b => b.toString(16).padStart(2, '0')).join('');
        }

        async function hashPasswordSecure(password, salt) {
            const payload = `${salt}::qist_pro_shield::${password}`;
            if (window.crypto && window.crypto.subtle) {
                const encoded = new TextEncoder().encode(payload);
                const digest = await window.crypto.subtle.digest('SHA-256', encoded);
                return Array.from(new Uint8Array(digest)).map(b => b.toString(16).padStart(2, '0')).join('');
            }
            // Offline deterministic fallback if subtle crypto is unavailable in non-secure context
            let h1 = 0xdeadbeef, h2 = 0x41c6ce57;
            for (let i = 0; i < payload.length; i++) {
                const ch = payload.charCodeAt(i);
                h1 = Math.imul(h1 ^ ch, 2654435761);
                h2 = Math.imul(h2 ^ ch, 1597334677);
            }
            h1 = Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^ Math.imul(h2 ^ (h2 >>> 13), 3266489909);
            h2 = Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^ Math.imul(h1 ^ (h1 >>> 13), 3266489909);
            return (4294967296 * (2097151 & h2) + (h1 >>> 0)).toString(16);
        }

        function applyLockStateUI() {
            const sec = appState.security || { enabled: false };
            const lockScreen = document.getElementById('app-lock-screen');
            const mainWrapper = document.getElementById('app-main-wrapper');
            const headerLockBtn = document.getElementById('header-lock-btn');

            if (sec.enabled && sec.passwordHash) {
                if (headerLockBtn) headerLockBtn.classList.remove('hidden');
                if (!isAppUnlocked) {
                    const sub = document.getElementById('lock-company-subtitle');
                    if (sub) sub.textContent = `أدخل كلمة السر للدخول إلى (${appState.company.name || 'قِسط برو'})`;
                    if (lockScreen) {
                        lockScreen.classList.remove('hidden');
                        lockScreen.classList.add('flex');
                    }
                    if (mainWrapper) {
                        mainWrapper.classList.add('blur-md', 'pointer-events-none', 'select-none');
                        mainWrapper.inert = true;
                    }
                    document.querySelectorAll('[id^="modal-"]').forEach(m => closeModal(m.id));
                    renderIconsSafely();
                    setTimeout(() => {
                        const inp = document.getElementById('unlock-password-input');
                        if (inp) inp.focus();
                    }, 80);
                    return;
                }
            } else {
                isAppUnlocked = true;
                if (headerLockBtn) headerLockBtn.classList.add('hidden');
            }

            if (lockScreen) {
                lockScreen.classList.add('hidden');
                lockScreen.classList.remove('flex');
            }
            if (mainWrapper) {
                mainWrapper.classList.remove('blur-md', 'pointer-events-none', 'select-none');
                mainWrapper.inert = false;
            }
            resetAutoLockTimer();
        }

        function lockAppNow() {
            if (!appState.security || !appState.security.enabled || !appState.security.passwordHash) return;
            isAppUnlocked = false;
            const inp = document.getElementById('unlock-password-input');
            const errEl = document.getElementById('unlock-error-msg');
            if (inp) inp.value = '';
            if (errEl) errEl.classList.add('hidden');
            applyLockStateUI();
        }

        function toggleUnlockPasswordVisibility() {
            const inp = document.getElementById('unlock-password-input');
            if (!inp) return;
            inp.type = inp.type === 'password' ? 'text' : 'password';
        }

        async function handleUnlockSubmit(e) {
            e.preventDefault();
            const errEl = document.getElementById('unlock-error-msg');
            const inp = document.getElementById('unlock-password-input');
            const now = Date.now();

            if (now < lockCooldownUntil) {
                const secs = Math.ceil((lockCooldownUntil - now) / 1000);
                errEl.textContent = `تم إيقاف المحاولات مؤقتاً. انتظر ${secs} ثانية.`;
                errEl.classList.remove('hidden');
                return;
            }

            const entered = (inp.value || '').trim();
            if (!entered) return;

            const sec = appState.security || {};
            const hashed = await hashPasswordSecure(entered, sec.salt || '');
            if (hashed === sec.passwordHash) {
                failedUnlockAttempts = 0;
                isAppUnlocked = true;
                inp.value = '';
                errEl.classList.add('hidden');
                applyLockStateUI();
            } else {
                failedUnlockAttempts++;
                inp.value = '';
                if (failedUnlockAttempts >= 5) {
                    lockCooldownUntil = Date.now() + 30000;
                    failedUnlockAttempts = 0;
                    errEl.textContent = 'تجاوزت الحد المسموح (5 محاولات). تم القفل لمدة 30 ثانية.';
                } else {
                    errEl.textContent = `كلمة السر غير صحيحة (${5 - failedUnlockAttempts} محاولات متبقية)`;
                }
                errEl.classList.remove('hidden');
            }
        }

        function resetAutoLockTimer() {
            clearTimeout(autoLockTimer);
            const mins = Number(appState.security?.autoLockMinutes || 0);
            if (appState.security?.enabled && isAppUnlocked && mins > 0) {
                autoLockTimer = setTimeout(() => {
                    lockAppNow();
                }, mins * 60 * 1000);
            }
        }

        function showSecurityFeedback(msg, isError = false) {
            const el = document.getElementById('sec-feedback-msg');
            if (!el) return;
            el.textContent = msg;
            el.className = `text-xs font-bold py-2 ${isError ? 'text-rose-600' : 'text-emerald-600'}`;
            el.classList.remove('hidden');
            clearTimeout(window._secMsgTimer);
            window._secMsgTimer = setTimeout(() => el.classList.add('hidden'), 3500);
        }

        async function saveAppPassword() {
            const sec = appState.security || { enabled: false, passwordHash: '', salt: '', autoLockMinutes: 0 };
            const currentPass = (document.getElementById('sec-current-password')?.value || '').trim();
            const newPass = (document.getElementById('sec-new-password')?.value || '').trim();
            const confirmPass = (document.getElementById('sec-confirm-password')?.value || '').trim();

            if (sec.enabled && sec.passwordHash) {
                if (!currentPass) {
                    showSecurityFeedback('يرجى إدخال كلمة السر الحالية أولاً.', true);
                    return;
                }
                const currentHash = await hashPasswordSecure(currentPass, sec.salt || '');
                if (currentHash !== sec.passwordHash) {
                    showSecurityFeedback('كلمة السر الحالية غير صحيحة.', true);
                    return;
                }
            }

            if (newPass.length < 4) {
                showSecurityFeedback('يجب أن تتكون كلمة السر من 4 أحرف أو أرقام على الأقل.', true);
                return;
            }
            if (newPass !== confirmPass) {
                showSecurityFeedback('كلمة السر الجديدة وتأكيدها غير متطابقين.', true);
                return;
            }

            const salt = generateRandomSalt();
            const hash = await hashPasswordSecure(newPass, salt);
            appState.security = {
                enabled: true,
                passwordHash: hash,
                salt,
                autoLockMinutes: Number(document.getElementById('sec-auto-lock-minutes')?.value || 0)
            };
            isAppUnlocked = true;

            document.getElementById('sec-current-password').value = '';
            document.getElementById('sec-new-password').value = '';
            document.getElementById('sec-confirm-password').value = '';

            saveState();
            loadSettingsUI();
            applyLockStateUI();
            showSecurityFeedback('تم تفعيل وحفظ كلمة السر بنجاح ✓');
        }

        function saveSecurityAutoLock() {
            if (!appState.security) appState.security = { enabled: false, passwordHash: '', salt: '', autoLockMinutes: 0 };
            appState.security.autoLockMinutes = Number(document.getElementById('sec-auto-lock-minutes')?.value || 0);
            saveState();
            resetAutoLockTimer();
            showSecurityFeedback('تم تحديث إعداد القفل التلقائي ✓');
        }

        async function disableAppPassword() {
            const sec = appState.security || {};
            const currentPass = (document.getElementById('sec-current-password')?.value || '').trim();
            if (!currentPass) {
                showSecurityFeedback('أدخل كلمة السر الحالية في الحقل أعلاه لتأكيد الإلغاء.', true);
                return;
            }
            const currentHash = await hashPasswordSecure(currentPass, sec.salt || '');
            if (currentHash !== sec.passwordHash) {
                showSecurityFeedback('كلمة السر الحالية غير صحيحة.', true);
                return;
            }

            appState.security = {
                enabled: false,
                passwordHash: '',
                salt: '',
                autoLockMinutes: 0
            };
            isAppUnlocked = true;
            document.getElementById('sec-current-password').value = '';
            document.getElementById('sec-new-password').value = '';
            document.getElementById('sec-confirm-password').value = '';
            saveState();
            loadSettingsUI();
            applyLockStateUI();
            showSecurityFeedback('تم إلغاء قفل كلمة السر.');
        }

        // --- Direct Device Storage (IndexedDB + LocalStorage) ---
        function openDirectDB() {
            return new Promise((resolve, reject) => {
                if (!window.indexedDB) return reject(new Error('No IndexedDB'));
                const req = indexedDB.open(DB_NAME, 1);
                req.onupgradeneeded = (e) => {
                    const db = e.target.result;
                    if (!db.objectStoreNames.contains(DB_STORE)) {
                        db.createObjectStore(DB_STORE);
                    }
                };
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
        }

        function writeToDirectDB(data) {
            openDirectDB().then(db => {
                const tx = db.transaction(DB_STORE, 'readwrite');
                tx.objectStore(DB_STORE).put(JSON.parse(JSON.stringify(data)), STORAGE_KEY);
            }).catch(() => {});
        }

        function readFromDirectDB() {
            return openDirectDB().then(db => {
                return new Promise((resolve) => {
                    const tx = db.transaction(DB_STORE, 'readonly');
                    const req = tx.objectStore(DB_STORE).get(STORAGE_KEY);
                    req.onsuccess = () => resolve(req.result || null);
                    req.onerror = () => resolve(null);
                });
            }).catch(() => null);
        }

        // --- Helper Functions ---
        function esc(v) {
            return String(v ?? '').replace(/[&<>"']/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[ch]));
        }

        function formatDateISO(date) {
            const y = date.getFullYear();
            const m = String(date.getMonth() + 1).padStart(2, '0');
            const d = String(date.getDate()).padStart(2, '0');
            return `${y}-${m}-${d}`;
        }

        function formatArabicDate(dateStr) {
                            <button onclick="resetCalendarToToday()" class="px-3 py-2 rounded-xl bg-primary-50 dark:bg-primary-900/30 text-primary-600 dark:text-primary-400 text-xs font-bold">اليوم</button>
                        </div>

                        <div class="flex flex-wrap items-center gap-2">
                            <button onclick="exportMonthToICS()" class="flex-1 sm:flex-none justify-center px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold flex items-center gap-1.5 transition">
            if (!dateStr) return '-';
            const [y, m, d] = dateStr.split('-').map(Number);
            const dt = new Date(y, m - 1, d);
            return dt.toLocaleDateString('ar-IQ', { year: 'numeric', month: 'short', day: 'numeric' });
        }

        function formatMoney(amount) {
            const num = Number(amount || 0);
            const formatted = num.toLocaleString('en-US', { maximumFractionDigits: 2 });
            return `${formatted} ${appState.company.currency || 'د.ع'}`;
        }

        function getDaysDiff(dueDateStr) {
            const today = new Date();
            today.setHours(0, 0, 0, 0);
            const [y, m, d] = dueDateStr.split('-').map(Number);
            const due = new Date(y, m - 1, d);
            due.setHours(0, 0, 0, 0);
            return Math.round((due - today) / (1000 * 60 * 60 * 24));
        }

        function addDays(dateStr, days) {
            const [y, m, d] = dateStr.split('-').map(Number);
            const dt = new Date(y, m - 1, d + days);
            return formatDateISO(dt);
        }

        function addMonthsSafe(dateStr, months) {
            const [y, m, d] = dateStr.split('-').map(Number);
            const targetMonth = (m - 1) + months;
            const dt = new Date(y, targetMonth, 1);
            const maxDay = new Date(dt.getFullYear(), dt.getMonth() + 1, 0).getDate();
            dt.setDate(Math.min(d, maxDay));
            return formatDateISO(dt);
        }

        function formatPhoneForWhatsApp(rawPhone) {
            if (!rawPhone) return '';
            let digits = String(rawPhone)
                .replace(/[٠-٩]/g, d => d.charCodeAt(0) - 0x0660)
                .replace(/[۰-۹]/g, d => d.charCodeAt(0) - 0x06F0)
                .replace(/\D/g, '');
            if (!digits) return '';
            if (digits.startsWith('00')) digits = digits.slice(2);
            if (digits.startsWith('07') && digits.length === 11) {
                digits = '964' + digits.slice(1);
            } else if (digits.startsWith('0') && digits.length === 10) {
                digits = '964' + digits.slice(1);
            }
            return digits;
        }

        function getWhatsAppIconSVG(classes = 'w-4 h-4') {
            return `<svg viewBox="0 0 24 24" fill="currentColor" class="${classes}" aria-hidden="true"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/></svg>`;
        }

        function openModal(id) {
            const el = document.getElementById(id);
            if (!el) return;
            el.classList.remove('hidden');
            el.classList.add('flex');
            renderIconsSafely();
        }

        function closeModal(id) {
            const el = document.getElementById(id);
            if (!el) return;
            el.classList.add('hidden');
            el.classList.remove('flex');
        }

        function showConfirmModal(title, message, onConfirm) {
            document.getElementById('confirm-title').textContent = title;
            document.getElementById('confirm-message').textContent = message;
            const yesBtn = document.getElementById('confirm-yes-btn');
            yesBtn.onclick = () => {
                closeModal('modal-confirm');
                if (typeof onConfirm === 'function') onConfirm();
            };
            openModal('modal-confirm');
        }

        function seedInitialData() {
            saveState();
        }

        async function loadState() {
            let raw = localStorage.getItem(STORAGE_KEY);
            if (raw) {
                try { JSON.parse(raw); } catch (e) { raw = null; }
            }
            // إذا مُسح LocalStorage نستعيد من IndexedDB قبل أي كتابة
            if (!raw) {
                const dbData = await readFromDirectDB();
                if (dbData && Array.isArray(dbData.customers) && Array.isArray(dbData.contracts)) {
                    raw = JSON.stringify(dbData);
                    try { localStorage.setItem(STORAGE_KEY, raw); } catch (e) {}
                }
            }
            if (raw) {
                try {
                    const parsed = JSON.parse(raw);
                    appState = {
                        ...appState,
                        ...parsed,
                        alertsConfig: {
                            reminderDays: 7,
                            whatsappTemplate: DEFAULT_WHATSAPP_TEMPLATE,
                            ...(parsed.alertsConfig || {})
                        },
                        security: {
                            enabled: false,
                            passwordHash: '',
                            salt: '',
                            autoLockMinutes: 0,
                            ...(parsed.security || {})
                        }
                    };
                    writeToDirectDB(appState);
                } catch (e) {
                    seedInitialData();
                }
            } else {
                seedInitialData();
            }

        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
            } catch (e) {}
            writeToDirectDB(appState);
            const textEl = document.getElementById('offline-status-text');
            if (textEl) {
                textEl.textContent = 'تم الحفظ مباشرة بالتخزين ✓';
                clearTimeout(window._saveBadgeTimer);
                window._saveBadgeTimer = setTimeout(() => {
                    textEl.textContent = 'حفظ مباشر بالتخزين (بدون نت)';
                }, 1500);
            }
        }

        // --- Payment History ---
        function nextReceiptNo() {
            appState.receiptSeq = Number(appState.receiptSeq || 0) + 1;
            return 'REC-' + String(appState.receiptSeq).padStart(5, '0');
        }
        function addPayment(inst, amount, date, method) {
            ensurePayments(inst);
            inst.payments.push({ receiptNo: nextReceiptNo(), amount: Math.round(amount * 100) / 100, date, method });
        }
        // يحول المدفوعات القديمة (بدون سجل) إلى قيد واحد
        function ensurePayments(inst) {
            if (Array.isArray(inst.payments)) return;
            inst.payments = [];
            if (Number(inst.paidAmount) > 0) {
                inst.payments.push({ receiptNo: nextReceiptNo(), amount: Number(inst.paidAmount), date: inst.paidDate || formatDateISO(new Date()), method: inst.method || 'نقدي' });
            }
        }

        // --- Core Data Aggregators ---
        function getAllInstallmentsFlattened() {
            const list = [];
            appState.contracts.forEach(contract => {
                const customer = appState.customers.find(c => c.id === contract.customerId) || { name: 'عميل غير معروف', phone: '' };
                contract.installments.forEach(inst => {
                    const remaining = Math.max(0, inst.amount - inst.paidAmount);
                    const diff = getDaysDiff(inst.dueDate);
                    let computedStatus = 'pending';
                    if (remaining <= 0.01) computedStatus = 'paid';
                    else if (diff < 0) computedStatus = 'overdue';
                    else if (diff === 0) computedStatus = 'due_today';
                    else if (diff <= (appState.alertsConfig.reminderDays || 7)) computedStatus = 'due_soon';

                    list.push({
                        ...inst,
                        remaining,
                        diffDays: diff,
                        computedStatus,
                        contractId: contract.id,
                        contractTitle: contract.title,
                        customerId: contract.customerId,
                        customerName: customer.name,
                        customerPhone: customer.phone
                    });
                });
            });
            return list;
        }

        function getStatusBadge(status, dueDate) {
            const diff = getDaysDiff(dueDate);
            if (status === 'paid') {
                return `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300">مدفوع بالكامل</span>`;
            }
            if (status === 'overdue') {
                return `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-[11px] font-bold bg-rose-100 text-rose-700 dark:bg-rose-900/40 dark:text-rose-300">متأخر (${Math.abs(diff)} يوم)</span>`;
            }
            if (status === 'due_today') {
                return `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-[11px] font-bold bg-amber-100 text-amber-800 dark:bg-amber-900/50 dark:text-amber-300">يستحق اليوم!</span>`;
            }
            if (status === 'due_soon') {
                return `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-[11px] font-bold bg-indigo-100 text-indigo-700 dark:bg-indigo-900/40 dark:text-indigo-300">خلال ${diff} أيام</span>`;
            }
            return `<span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-600 dark:bg-slate-800 dark:text-slate-300">قادم</span>`;
        }

        // --- Navigation & Layout ---
        function switchTab(tabId) {
            currentTab = tabId;
            document.querySelectorAll('.view-section').forEach(sec => sec.classList.add('hidden'));
            const target = document.getElementById(`view-${tabId}`);
            if (target) target.classList.remove('hidden');

            document.querySelectorAll('.nav-btn').forEach(btn => {
                const isTarget = btn.dataset.tab === tabId;
                btn.className = isTarget
                    ? 'nav-btn w-full flex items-center justify-between px-4 py-3 rounded-xl text-sm font-bold transition-all bg-primary-50 text-primary-600 dark:bg-primary-900/30 dark:text-primary-400'
                    : 'nav-btn w-full flex items-center justify-between px-4 py-3 rounded-xl text-sm font-semibold text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800/60 transition-all';
            });

            const titles = {
                dashboard: 'لوحة القيادة',
                contracts: 'إدارة عقود وجداول الأقساط',
                calendar: 'تقويم الأقساط والمزامنة',
                alerts: 'مركز التنبيهات والتذكير',
                customers: 'سجل العملاء',
                settings: 'الإعدادات والنسخ الاحتياطي'
            };
            document.getElementById('page-title').textContent = titles[tabId] || '';
            toggleSidebar(false);
            refreshAllUI();
        }

        function toggleSidebar(show) {
            const sidebar = document.getElementById('sidebar');
            const backdrop = document.getElementById('sidebar-backdrop');
            if (show) {
                sidebar.classList.remove('translate-x-full');
                backdrop.classList.remove('hidden');
            } else {
                sidebar.classList.add('translate-x-full');
                backdrop.classList.add('hidden');
            }
        }

        function toggleDarkMode() {
            const html = document.documentElement;
            html.classList.toggle('dark');
            localStorage.setItem('qist_theme', html.classList.contains('dark') ? 'dark' : 'light');
        }

        // --- Dashboard Rendering ---
        function renderDashboard() {
            const all = getAllInstallmentsFlattened();

            // Urgent Table
            const urgentItems = all
                .filter(i => ['overdue', 'due_today', 'due_soon'].includes(i.computedStatus))
                .sort((a, b) => a.dueDate.localeCompare(b.dueDate))
                .slice(0, 8);

            const tbody = document.getElementById('dashboard-urgent-tbody');
            if (!tbody) return;

            if (urgentItems.length === 0) {
                tbody.innerHTML = `<tr><td colspan="7" class="py-8 text-center text-xs text-slate-400">لا توجد أقساط متأخرة أو مستحقة حالياً</td></tr>`;
            } else {
                tbody.innerHTML = urgentItems.map(item => `
                    <tr class="hover:bg-slate-50/80 dark:hover:bg-slate-800/40 transition">
                        <td class="py-3.5 px-4">
                            <div class="font-bold text-slate-900 dark:text-white text-xs">${esc(item.customerName)}</div>
                            <div class="text-[11px] text-slate-400 font-mono" dir="ltr">${esc(item.customerPhone || 'بدون هاتف')}</div>
                        </td>
                        <td class="py-3.5 px-4 text-xs font-semibold text-slate-700 dark:text-slate-300">
                            <div class="flex items-center gap-1.5">
                                <span>${esc(item.contractTitle)}</span>
                                <button onclick="openEditContractModal('${item.contractId}')" class="p-1 rounded-md text-slate-400 hover:text-primary-600 hover:bg-primary-50 dark:hover:bg-primary-900/30" title="تعديل السلعة">
                                    <i data-lucide="edit-2" class="w-3 h-3"></i>
                                </button>
                            </div>
                        </td>
                        <td class="py-3.5 px-4 text-xs font-bold text-slate-500">#${item.number}</td>
                        <td class="py-3.5 px-4 text-xs font-semibold">${formatArabicDate(item.dueDate)}</td>
                        <td class="py-3.5 px-4 text-xs font-extrabold text-slate-900 dark:text-white">${formatMoney(item.remaining)}</td>
                        <td class="py-3.5 px-4">${getStatusBadge(item.computedStatus, item.dueDate)}</td>
                        <td class="py-3.5 px-4">
                            <div class="flex items-center justify-center gap-1.5">
                                <button onclick="openPaymentModal('${item.contractId}', '${item.id}')" class="px-2.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-[11px] font-bold">سداد</button>
                                <button onclick="openWhatsAppModal('${item.contractId}', '${item.id}')" class="p-1.5 rounded-lg bg-[#25D366]/15 hover:bg-[#25D366] text-[#1da851] hover:text-white transition" title="إرسال واتساب">
                                    ${getWhatsAppIconSVG('w-4 h-4')}
                                </button>
                                <button onclick="openEditInstallmentModal('${item.contractId}', '${item.id}')" class="p-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 hover:bg-primary-50 text-slate-600 dark:text-slate-300 hover:text-primary-600 transition" title="تعديل القسط">
                                    <i data-lucide="edit-3" class="w-3.5 h-3.5"></i>
                                </button>
                            </div>
                        </td>
                    </tr>
                `).join('');
            }
        }

        // --- Contracts Rendering ---
        function isContractCompleted(contract) {
            if (!contract || !Array.isArray(contract.installments) || contract.installments.length === 0) return false;
            const totalAmount = contract.installments.reduce((s, i) => s + Number(i.amount || 0), 0);
            const totalPaid = contract.installments.reduce((s, i) => s + Number(i.paidAmount || 0), 0);
            const allInstsSettled = contract.installments.every(i => (Number(i.amount || 0) - Number(i.paidAmount || 0)) <= 0.5);
            return allInstsSettled || (totalAmount > 0 && (totalAmount - totalPaid) <= 0.5);
        }

        function updateContractFilterLabels() {
            const filterSel = document.getElementById('contracts-filter');
            if (!filterSel) return;
            const totalCount = appState.contracts.length;
            const completedCount = appState.contracts.filter(c => isContractCompleted(c)).length;
            const activeCount = totalCount - completedCount;
            const overdueCount = appState.contracts.filter(c =>
                !isContractCompleted(c) &&
                c.installments.some(i => (Number(i.amount || 0) - Number(i.paidAmount || 0)) > 0.5 && getDaysDiff(i.dueDate) < 0)
            ).length;

            const opts = filterSel.options;
            if (opts[0]) opts[0].textContent = `جميع العقود (${totalCount})`;
            if (opts[1]) opts[1].textContent = `عقود نشطة (${activeCount})`;
            if (opts[2]) opts[2].textContent = `بها متأخرات (${overdueCount})`;
            if (opts[3]) opts[3].textContent = `مكتملة السداد (${completedCount})`;
        }

        function settleFullContract(contractId) {
            const contract = appState.contracts.find(c => c.id === contractId);
            if (!contract) return;
            showConfirmModal(
                'تأكيد تسديد العقد بالكامل',
                `هل تريد تسجيل سداد جميع الأقساط المتبقية لعقد "${contract.title}" ليصبح مكتمل السداد ويبقى محفوظاً في القائمة؟`,
                () => {
                    const today = formatDateISO(new Date());
                    contract.installments.forEach(inst => {
                        const rem = Number(inst.amount || 0) - Number(inst.paidAmount || 0);
                        if (rem > 0) {
                            addPayment(inst, rem, today, 'نقدي');
                            inst.paidAmount = Number(inst.amount || 0);
                            inst.paidDate = today;
                            inst.method = inst.method || 'نقدي';
                        }
                    });
                    // Keep filter on 'all' so settled contracts stay visible in the list immediately
                    const filterSel = document.getElementById('contracts-filter');
                    if (filterSel && filterSel.value === 'active') {
                        filterSel.value = 'all';
                    }
                    saveState();
                    refreshAllUI();
                }
            );
        }

        function renderContracts() {
            const container = document.getElementById('contracts-list');
            if (!container) return;
            updateContractFilterLabels();

            const search = (document.getElementById('contracts-search')?.value || '').trim().toLowerCase();
            const filter = document.getElementById('contracts-filter')?.value || 'all';

            const filtered = appState.contracts.filter(contract => {
                const customer = appState.customers.find(c => c.id === contract.customerId) || { name: '', phone: '' };
                const matchesSearch = !search ||
                    contract.title.toLowerCase().includes(search) ||
                    customer.name.toLowerCase().includes(search) ||
                    (customer.phone || '').includes(search);

                if (!matchesSearch) return false;

                const allPaid = isContractCompleted(contract);
                const hasOverdue = !allPaid && contract.installments.some(i => (Number(i.amount || 0) - Number(i.paidAmount || 0)) > 0.5 && getDaysDiff(i.dueDate) < 0);

                if (filter === 'completed') return allPaid;
                if (filter === 'overdue') return hasOverdue;
                if (filter === 'active') return !allPaid;
                return true;
            });

            if (filtered.length === 0) {
                const emptyMessages = {
                    completed: 'لا توجد عقود مكتملة السداد حالياً. عند تسديد جميع أقساط أي عقد سيظهر هنا تلقائياً.',
                    overdue: 'لا توجد عقود متأخرة السداد حالياً.',
                    active: 'لا توجد عقود نشطة حالياً.',
                    all: 'لا توجد عقود مطابقة للبحث الحالي'
                };
                container.innerHTML = `<div class="bg-white dark:bg-slate-900 p-10 rounded-2xl border border-slate-200/80 dark:border-slate-800 text-center text-sm text-slate-400">${emptyMessages[filter] || emptyMessages.all}</div>`;
                return;
            }

            container.innerHTML = filtered.map(contract => {
                const customer = appState.customers.find(c => c.id === contract.customerId) || { name: 'عميل غير معروف', phone: '' };
                const actualTotal = contract.installments.reduce((s, i) => s + Number(i.amount || 0), 0) || Number(contract.totalFinanced || 0);
                const paidTotal = contract.installments.reduce((s, i) => s + Number(i.paidAmount || 0), 0);
                const completed = isContractCompleted(contract);
                const remTotal = completed ? 0 : Math.max(0, actualTotal - paidTotal);
                const pct = completed ? 100 : (actualTotal > 0 ? Math.min(99, Math.round((paidTotal / actualTotal) * 100)) : 0);

                const rowsHtml = contract.installments.map(inst => {
                    const rem = Math.max(0, Number(inst.amount || 0) - Number(inst.paidAmount || 0));
                    const diff = getDaysDiff(inst.dueDate);
                    let status = 'pending';
                    if (rem <= 0.5) status = 'paid';
                    else if (diff < 0) status = 'overdue';
                    else if (diff === 0) status = 'due_today';
                    else if (diff <= (appState.alertsConfig.reminderDays || 7)) status = 'due_soon';

                    return `
                        <tr class="hover:bg-slate-50/70 dark:hover:bg-slate-800/40 text-xs whitespace-nowrap">
                            <td class="py-2.5 px-2.5 sm:px-3 font-bold">#${inst.number}</td>
                            <td class="py-2.5 px-2.5 sm:px-3 font-semibold">${formatArabicDate(inst.dueDate)}</td>
                            <td class="py-2.5 px-2.5 sm:px-3 font-bold">${formatMoney(inst.amount)}</td>
                            <td class="py-2.5 px-2.5 sm:px-3 text-emerald-600 font-bold">${formatMoney(inst.paidAmount)}</td>
                            <td class="py-2.5 px-2.5 sm:px-3 font-extrabold">${formatMoney(rem <= 0.5 ? 0 : rem)}</td>
                            <td class="py-2.5 px-2.5 sm:px-3">${getStatusBadge(status, inst.dueDate)}</td>
                            <td class="py-2.5 px-2.5 sm:px-3">
                                <div class="flex items-center justify-center gap-1.5">
                                    ${rem > 0.5 ? `<button onclick="openPaymentModal('${contract.id}', '${inst.id}')" class="px-2.5 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-[11px] font-bold">سداد</button>` : `<button onclick="openReceiptModal('${contract.id}', '${inst.id}')" class="px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-bold">إيصال</button>`}
                                    ${rem > 0.5 && Number(inst.paidAmount) > 0 ? `<button onclick="openReceiptModal('${contract.id}', '${inst.id}')" class="px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 text-[11px] font-bold">إيصال</button>` : ''}
                                    <button onclick="openWhatsAppModal('${contract.id}', '${inst.id}')" class="p-1.5 rounded-lg bg-[#25D366]/15 hover:bg-[#25D366] text-[#1da851] hover:text-white transition" title="تذكير واتساب">
                                        ${getWhatsAppIconSVG('w-3.5 h-3.5')}
                                    </button>
                                    <button onclick="openEditInstallmentModal('${contract.id}', '${inst.id}')" class="p-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 hover:bg-primary-50 text-slate-600 dark:text-slate-300 hover:text-primary-600 transition" title="تعديل القسط">
                                        <i data-lucide="edit-3" class="w-3.5 h-3.5"></i>
                                    </button>
                                </div>
                            </td>
                        </tr>
                    `;
                }).join('');

                return `
                    <div class="bg-white dark:bg-slate-900 rounded-2xl border ${completed ? 'border-emerald-300/80 dark:border-emerald-800/60' : 'border-slate-200/80 dark:border-slate-800'} overflow-hidden shadow-xs">
                        <div class="p-5 border-b border-slate-100 dark:border-slate-800 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                            <div class="space-y-1">
                                <div class="flex flex-wrap items-center gap-2">
                                    <h4 class="font-extrabold text-base text-slate-900 dark:text-white">${esc(contract.title)}</h4>
                                    <span class="px-2.5 py-0.5 rounded-full bg-primary-50 dark:bg-primary-900/30 text-primary-600 dark:text-primary-400 text-xs font-bold">${esc(customer.name)}</span>
                                    ${completed ? `<span class="px-2.5 py-0.5 rounded-full bg-emerald-100 dark:bg-emerald-900/40 text-emerald-700 dark:text-emerald-300 text-xs font-extrabold">مكتمل السداد ✓ (محفوظ)</span>` : ''}
                                    ${customer.phone ? `<span class="text-xs font-mono text-slate-500" dir="ltr">${esc(customer.phone)}</span>` : ''}
                                </div>
                                <div class="flex flex-wrap items-center gap-4 text-xs text-slate-500">
                                    <span>الإجمالي الممول: <strong class="text-slate-800 dark:text-slate-200">${formatMoney(actualTotal)}</strong></span>
                                    <span>المدفوع: <strong class="text-emerald-600">${formatMoney(paidTotal)}</strong></span>
                                    <span>المتبقي: <strong class="${completed ? 'text-emerald-600' : 'text-amber-600'}">${formatMoney(remTotal)}</strong></span>
                                </div>
                            </div>
                            <div class="flex flex-wrap items-center gap-2">
                                ${!completed ? `<button onclick="settleFullContract('${contract.id}')" class="px-3 py-2 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-300 hover:bg-emerald-600 hover:text-white text-xs font-bold flex items-center gap-1.5 transition">
                                    <i data-lucide="calendar-check-2" class="w-3.5 h-3.5"></i>
                                    <span>تسديد الكل</span>
                                </button>` : ''}
                                <button onclick="openEditContractModal('${contract.id}')" class="px-3 py-2 rounded-xl bg-amber-50 dark:bg-amber-950/40 text-amber-700 dark:text-amber-300 hover:bg-amber-100 text-xs font-bold flex items-center gap-1.5 transition">
                                    <i data-lucide="edit-3" class="w-3.5 h-3.5"></i>
                                    <span>تعديل السلعة</span>
                                </button>
                                ${!completed ? `<button onclick="deleteContract('${contract.id}')" class="px-3 py-2 rounded-xl bg-rose-50 dark:bg-rose-950/40 text-rose-600 hover:bg-rose-600 hover:text-white text-xs font-bold flex items-center gap-1.5 transition">
                                    <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                                    <span>حذف السلعة</span>
                                </button>` : `<span class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-500 dark:text-slate-400 text-xs font-bold flex items-center gap-1.5" title="محفوظ في القائمة ولا يمكن حذفه">
                                    <i data-lucide="lock" class="w-3.5 h-3.5 text-emerald-600"></i>
                                    <span>محفوظ في القائمة</span>
                                </span>`}
                            </div>
                        </div>
                        <div class="px-5 py-2.5 bg-slate-50/70 dark:bg-slate-800/40 border-b border-slate-100 dark:border-slate-800 flex items-center gap-3">
                            <span class="text-xs font-extrabold ${completed ? 'text-emerald-600' : 'text-primary-600'}">${pct}%</span>
                            <div class="flex-1 h-2 rounded-full bg-slate-200 dark:bg-slate-700 overflow-hidden">
                                <div class="h-full rounded-full ${completed ? 'bg-emerald-500' : 'bg-primary-600'} transition-all duration-300" style="width: ${pct}%"></div>
                            </div>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-right border-collapse">
                                <thead>
                                    <tr class="bg-slate-50/60 dark:bg-slate-800/30 text-slate-500 dark:text-slate-400 text-[11px] border-b border-slate-100 dark:border-slate-800 whitespace-nowrap">
                                        <th class="py-2.5 px-2.5 sm:px-3 font-bold">القسط</th>
                                        <th class="py-2.5 px-2.5 sm:px-3 font-bold">تاريخ الاستحقاق</th>
                                        <th class="py-2.5 px-2.5 sm:px-3 font-bold">القيمة</th>
                                        <th class="py-2.5 px-2.5 sm:px-3 font-bold">المدفوع</th>
                                        <th class="py-2.5 px-2.5 sm:px-3 font-bold">المتبقي</th>
                                        <th class="py-2.5 px-2.5 sm:px-3 font-bold">الحالة</th>
                                        <th class="py-2.5 px-2.5 sm:px-3 font-bold text-center">إجراءات</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-slate-100 dark:divide-slate-800">
                                    ${rowsHtml}
                                </tbody>
                            </table>
                        </div>
                    </div>
                `;
            }).join('');
            renderIconsSafely();
        }

        // --- Calendar, Alerts & Customers Rendering ---
        function renderCalendar() {
            const grid = document.getElementById('calendar-grid');
            const label = document.getElementById('calendar-month-label');
            if (!grid || !label) return;

            const year = calendarCursor.getFullYear();
            const month = calendarCursor.getMonth();
            label.textContent = new Date(year, month, 1).toLocaleDateString('ar-IQ', { year: 'numeric', month: 'long' });

            const firstDay = new Date(year, month, 1).getDay();
            const daysInMonth = new Date(year, month + 1, 0).getDate();
            const allInsts = getAllInstallmentsFlattened();
            const todayStr = formatDateISO(new Date());

            let cells = '';
            for (let i = 0; i < firstDay; i++) {
                cells += `<div class="h-14 sm:h-16 rounded-xl bg-slate-50/50 dark:bg-slate-800/20"></div>`;
            }
            for (let d = 1; d <= daysInMonth; d++) {
                const dateStr = `${year}-${String(month + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
                const dayItems = allInsts.filter(x => x.dueDate === dateStr);
                const isSelected = dateStr === selectedCalendarDateStr;
                const isToday = dateStr === todayStr;

                const dots = dayItems.slice(0, 3).map(it => {
                    const color = it.computedStatus === 'paid' ? 'bg-emerald-500' : (it.computedStatus === 'overdue' ? 'bg-rose-500' : 'bg-amber-500');
                    return `<span class="w-1.5 h-1.5 rounded-full ${color}"></span>`;
                }).join('');

                cells += `
                    <button type="button" onclick="selectCalendarDate('${dateStr}')" class="h-14 sm:h-16 p-1.5 rounded-xl border text-right flex flex-col justify-between transition ${isSelected ? 'border-primary-600 bg-primary-50/70 dark:bg-primary-900/30' : 'border-slate-100 dark:border-slate-800 hover:bg-slate-50 dark:hover:bg-slate-800/50'} ${isToday ? 'ring-1 ring-primary-500' : ''}">
                        <span class="text-xs font-extrabold ${isToday ? 'text-primary-600' : 'text-slate-700 dark:text-slate-300'}">${d}</span>
                        <div class="flex items-center gap-1 flex-wrap">${dots}</div>
                    </button>
                `;
            }
            grid.innerHTML = cells;
            renderSelectedCalendarDay();
        }

        function selectCalendarDate(dateStr) {
            selectedCalendarDateStr = dateStr;
            renderCalendar();
        }

        function changeCalendarMonth(delta) {
            calendarCursor = new Date(calendarCursor.getFullYear(), calendarCursor.getMonth() + delta, 1);
            renderCalendar();
        }

        function resetCalendarToToday() {
            calendarCursor = new Date();
            selectedCalendarDateStr = formatDateISO(new Date());
            renderCalendar();
        }

        function renderSelectedCalendarDay() {
            const titleEl = document.getElementById('selected-day-title');
            const listEl = document.getElementById('selected-day-installments');
            if (!titleEl || !listEl) return;

            titleEl.textContent = formatArabicDate(selectedCalendarDateStr);
            const items = getAllInstallmentsFlattened().filter(i => i.dueDate === selectedCalendarDateStr);

            if (items.length === 0) {
                listEl.innerHTML = `<p class="text-xs text-slate-400 text-center py-8">لا توجد أقساط مجدولة في هذا اليوم</p>`;
                return;
            }
            listEl.innerHTML = items.map(item => `
                <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/70 dark:border-slate-700 space-y-2">
                    <div class="flex items-center justify-between gap-2">
                        <strong class="text-xs font-extrabold text-slate-900 dark:text-white">${esc(item.customerName)}</strong>
                        ${getStatusBadge(item.computedStatus, item.dueDate)}
                    </div>
                    <div class="text-[11px] text-slate-500">${esc(item.contractTitle)} — القسط #${item.number}</div>
                    <div class="flex items-center justify-between pt-1">
                        <span class="text-xs font-extrabold text-primary-600">${formatMoney(item.remaining > 0 ? item.remaining : item.amount)}</span>
                        <div class="flex items-center gap-1.5">
                            ${item.remaining > 0.5 ? `<button onclick="openPaymentModal('${item.contractId}', '${item.id}')" class="px-2.5 py-1 rounded-lg bg-emerald-600 text-white text-[11px] font-bold">سداد</button>` : ''}
                            <button onclick="openWhatsAppModal('${item.contractId}', '${item.id}')" class="p-1.5 rounded-lg bg-[#25D366]/15 text-[#1da851]">${getWhatsAppIconSVG('w-3.5 h-3.5')}</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function icsText(v) {
            return String(v).replace(/\\/g, '\\\\').replace(/([,;])/g, '\\$1').replace(/\r?\n/g, '\\n');
        }

        function downloadICSFile(items, filename) {
            const lines = [
                'BEGIN:VCALENDAR',
                'VERSION:2.0',
                'PRODID:-//QistPro//Installments Calendar//AR'
            ];
            items.forEach(item => {
                const d = item.dueDate.replace(/-/g, '');
                lines.push(
                    'BEGIN:VEVENT',
                    `UID:${item.id}@qistpro.local`,
                    `DTSTART;VALUE=DATE:${d}`,
                    `DTSTAMP:${new Date().toISOString().replace(/[-:]/g, '').split('.')[0]}Z`,
                    `DTEND;VALUE=DATE:${addDays(item.dueDate, 1).replace(/-/g, '')}`,
                    `SUMMARY:${icsText(`قسط #${item.number} - ${item.customerName} (${item.contractTitle})`)}`,
                    `DESCRIPTION:${icsText(`المبلغ: ${formatMoney(item.remaining > 0 ? item.remaining : item.amount)}`)}`,
                    'END:VEVENT'
                );
            });
            lines.push('END:VCALENDAR');
            const blob = new Blob([lines.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        function exportMonthToICS() {
            const ym = `${calendarCursor.getFullYear()}-${String(calendarCursor.getMonth() + 1).padStart(2, '0')}`;
            const items = getAllInstallmentsFlattened().filter(i => i.dueDate.startsWith(ym) && i.remaining > 0.5);
            downloadICSFile(items, `qist_pro_${ym}.ics`);
        }

        function exportAllToICS() {
            const items = getAllInstallmentsFlattened().filter(i => i.remaining > 0.5);
            downloadICSFile(items, `qist_pro_all_${formatDateISO(new Date())}.ics`);
        }

        function renderAlerts() {
            const feed = document.getElementById('alerts-feed');
            if (!feed) return;
            const all = getAllInstallmentsFlattened();
            const overdue = all.filter(i => i.computedStatus === 'overdue');
            const soon = all.filter(i => ['due_today', 'due_soon'].includes(i.computedStatus));

            const odEl = document.getElementById('alert-count-overdue');
            const snEl = document.getElementById('alert-count-soon');
            if (odEl) odEl.textContent = overdue.length;
            if (snEl) snEl.textContent = soon.length;

            const combined = [...overdue, ...soon].sort((a, b) => a.dueDate.localeCompare(b.dueDate));
            if (combined.length === 0) {
                feed.innerHTML = `<div class="bg-white dark:bg-slate-900 p-8 rounded-2xl border border-slate-200/80 dark:border-slate-800 text-center text-xs text-slate-400">لا توجد تنبيهات عاجلة حالياً</div>`;
                return;
            }
            feed.innerHTML = combined.map(item => `
                <div class="bg-white dark:bg-slate-900 p-4 rounded-2xl border border-slate-200/80 dark:border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="space-y-1">
                        <div class="flex items-center gap-2">
                            <strong class="text-sm font-extrabold text-slate-900 dark:text-white">${esc(item.customerName)}</strong>
                            ${getStatusBadge(item.computedStatus, item.dueDate)}
                        </div>
                        <p class="text-xs text-slate-500">${esc(item.contractTitle)} — القسط #${item.number} | الاستحقاق: <strong>${formatArabicDate(item.dueDate)}</strong> | المتبقي: <strong class="text-rose-600">${formatMoney(item.remaining)}</strong></p>
                    </div>
                    <div class="flex items-center gap-2">
                        <button onclick="openPaymentModal('${item.contractId}', '${item.id}')" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">تسجيل سداد</button>
                        <button onclick="openWhatsAppModal('${item.contractId}', '${item.id}')" class="px-3.5 py-2 rounded-xl bg-[#25D366] hover:bg-[#1ebe5d] text-white text-xs font-bold flex items-center gap-1.5">
                            ${getWhatsAppIconSVG('w-4 h-4')}
                            <span>تذكير واتساب</span>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function renderCustomers() {
            const grid = document.getElementById('customers-grid');
            if (!grid) return;
            const q = (document.getElementById('customers-search')?.value || '').trim().toLowerCase();
            const list = appState.customers.filter(c => !q || c.name.toLowerCase().includes(q) || (c.phone || '').includes(q));

            if (list.length === 0) {
                grid.innerHTML = `<div class="col-span-full bg-white dark:bg-slate-900 p-8 rounded-2xl border border-slate-200/80 dark:border-slate-800 text-center text-xs text-slate-400">لا يوجد عملاء مطابقون للبحث</div>`;
                return;
            }
            grid.innerHTML = list.map(cust => {
                const custContracts = appState.contracts.filter(c => c.customerId === cust.id);
                const completedCount = custContracts.filter(c => isContractCompleted(c)).length;
                return `
                    <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200/80 dark:border-slate-800 flex flex-col justify-between gap-4">
                        <div class="space-y-1.5">
                            <div class="flex items-center justify-between gap-2">
                                <h4 class="font-extrabold text-sm text-slate-900 dark:text-white">${esc(cust.name)}</h4>
                                <span class="px-2 py-0.5 rounded-full bg-primary-50 dark:bg-primary-900/30 text-primary-600 text-[11px] font-bold">${custContracts.length} عقود</span>
                            </div>
                            <p class="text-xs font-mono text-slate-500" dir="ltr">${esc(cust.phone || 'بدون رقم هاتف')}</p>
                            ${cust.notes ? `<p class="text-xs text-slate-400">${esc(cust.notes)}</p>` : ''}
                            ${completedCount > 0 ? `<span class="inline-block text-[11px] font-bold text-emerald-600">عقود مكتملة السداد: ${completedCount}</span>` : ''}
                        </div>
                        <div class="flex items-center justify-between gap-2 pt-3 border-t border-slate-100 dark:border-slate-800">
                            <button onclick="openCustomerWhatsAppDirect('${cust.id}')" class="px-3 py-1.5 rounded-xl bg-[#25D366]/15 hover:bg-[#25D366] text-[#1da851] hover:text-white text-xs font-bold flex items-center gap-1 transition">
                                ${getWhatsAppIconSVG('w-3.5 h-3.5')}
                                <span>واتساب</span>
                            </button>
                            <div class="flex items-center gap-1.5">
                                <button onclick="openCustomerModal('${cust.id}')" class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">تعديل</button>
                                <button onclick="deleteCustomer('${cust.id}')" class="px-3 py-1.5 rounded-xl bg-rose-50 dark:bg-rose-950/40 text-rose-600 text-xs font-bold">حذف</button>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function openCustomerModal(customerId = null) {
            const cust = customerId ? appState.customers.find(c => c.id === customerId) : null;
            document.getElementById('customer-modal-title').textContent = cust ? 'تعديل بيانات العميل' : 'إضافة عميل جديد';
            document.getElementById('cust-id').value = cust ? cust.id : '';
            document.getElementById('cust-name').value = cust ? cust.name : '';
            document.getElementById('cust-phone').value = cust ? (cust.phone || '') : '';
            document.getElementById('cust-notes').value = cust ? (cust.notes || '') : '';
            const delBtn = document.getElementById('cust-delete-btn');
            if (delBtn) delBtn.classList.toggle('hidden', !cust);
            openModal('modal-customer');
        }

        function handleCustomerSubmit(e) {
            e.preventDefault();
            const id = document.getElementById('cust-id').value;
            const name = document.getElementById('cust-name').value.trim();
            const phone = document.getElementById('cust-phone').value.trim();
            const notes = document.getElementById('cust-notes').value.trim();
            if (!name) return;

            if (id) {
                const cust = appState.customers.find(c => c.id === id);
                if (cust) {
                    cust.name = name;
                    cust.phone = phone;
                    cust.notes = notes;
                }
            } else {
                appState.customers.push({
                    id: 'cust_' + Date.now(),
                    name,
                    phone,
                    notes
                });
            }
            saveState();
            closeModal('modal-customer');
            refreshAllUI();
        }

        function deleteCustomer(customerId) {
            const cust = appState.customers.find(c => c.id === customerId);
            if (!cust) return;
            const linkedContracts = appState.contracts.filter(c => c.customerId === customerId);
            const completedContracts = linkedContracts.filter(c => isContractCompleted(c));
            const activeContracts = linkedContracts.filter(c => !isContractCompleted(c));

            if (completedContracts.length > 0 && activeContracts.length === 0) {
                showConfirmModal(
                    'لا يمكن الحذف — عقود مكتملة السداد',
                    `العميل "${cust.name}" لديه (${completedContracts.length}) عقد مكتمل السداد. يتم الاحتفاظ بالعقود مكتملة السداد وسجلات عملائها تلقائياً ولا تُحذف.`,
                    null
                );
                return;
            }

            const msg = completedContracts.length > 0
                ? `هل أنت متأكد من حذف العقود النشطة فقط (${activeContracts.length}) للعميل "${cust.name}"؟ سيتم الإبقاء على بيانات العميل وعقوده مكتملة السداد (${completedContracts.length}) دون حذف.`
                : `هل أنت متأكد من حذف العميل "${cust.name}"؟ سيتم أيضاً حذف (${activeContracts.length}) عقود نشطة مرتبطة به نهائياً.`;

            showConfirmModal(
                'تأكيد الحذف',
                msg,
                () => {
                    appState.contracts = appState.contracts.filter(c => c.customerId !== customerId || isContractCompleted(c));
                    if (completedContracts.length === 0) {
                        appState.customers = appState.customers.filter(c => c.id !== customerId);
                    }
                    saveState();
                    closeModal('modal-customer');
                    refreshAllUI();
                }
            );
        }

        function deleteCustomerFromModal() {
            const id = document.getElementById('cust-id').value;
            if (id) deleteCustomer(id);
        }

        function openDeleteCustomerPicker() {
            const sel = document.getElementById('delete-customer-select');
            if (!sel) return;
            if (appState.customers.length === 0) {
                showConfirmModal('لا يوجد عملاء', 'قائمة العملاء فارغة حالياً ولا يوجد عملاء لحذفهم.', null);
                return;
            }
            sel.innerHTML = appState.customers.map(c => `<option value="${c.id}">${esc(c.name)} (${esc(c.phone || 'بدون رقم')})</option>`).join('');
            openModal('modal-delete-customer');
        }

        function confirmSelectedCustomerDeletion() {
            const id = document.getElementById('delete-customer-select').value;
            closeModal('modal-delete-customer');
            if (id) deleteCustomer(id);
        }

        // --- Contract Create / Edit & Calculations ---
        let isInlineNewCustomer = false;

        function populateContractCustomerSelect(selectedId = null) {
            const sel = document.getElementById('contract-customer');
            if (!sel) return;
            sel.innerHTML = appState.customers.map(c => `<option value="${c.id}" ${c.id === selectedId ? 'selected' : ''}>${esc(c.name)}</option>`).join('');
            syncContractCustomerPhone();
        }

        function syncContractCustomerPhone() {
            if (isInlineNewCustomer) return;
            const custId = document.getElementById('contract-customer')?.value;
            const cust = appState.customers.find(c => c.id === custId);
            const phoneInp = document.getElementById('contract-customer-phone');
            const editNameWrap = document.getElementById('edit-contract-customer-name-wrap');
            const editNameInp = document.getElementById('contract-edit-customer-name');
            const delBtn = document.getElementById('delete-contract-cust-btn');

            if (cust) {
                if (phoneInp) phoneInp.value = cust.phone || '';
                if (editNameInp) editNameInp.value = cust.name || '';
                if (editNameWrap) editNameWrap.classList.remove('hidden');
                if (delBtn) delBtn.classList.remove('hidden');
            } else {
                if (editNameWrap) editNameWrap.classList.add('hidden');
                if (delBtn) delBtn.classList.add('hidden');
            }
        }

        function toggleInlineNewCustomer(forceNew = null) {
            isInlineNewCustomer = forceNew !== null ? forceNew : !isInlineNewCustomer;
            const sel = document.getElementById('contract-customer');
            const newInp = document.getElementById('contract-new-customer-name');
            const btn = document.getElementById('toggle-new-cust-btn');
            const editNameWrap = document.getElementById('edit-contract-customer-name-wrap');
            const delBtn = document.getElementById('delete-contract-cust-btn');

            if (isInlineNewCustomer) {
                sel.classList.add('hidden');
                newInp.classList.remove('hidden');
                newInp.value = '';
                document.getElementById('contract-customer-phone').value = '';
                if (editNameWrap) editNameWrap.classList.add('hidden');
                if (delBtn) delBtn.classList.add('hidden');
                btn.textContent = 'اختيار عميل حالي';
            } else {
                sel.classList.remove('hidden');
                newInp.classList.add('hidden');
                btn.textContent = '+ عميل جديد';
                syncContractCustomerPhone();
            }
        }

        function deleteSelectedContractCustomer() {
            const custId = document.getElementById('contract-customer')?.value;
            if (!custId) return;
            closeModal('modal-contract');
            deleteCustomer(custId);
        }

        function getFinancedTotalFromInputs() {
            const price = Math.max(0, Number(document.getElementById('contract-price').value || 0));
            const down = Math.max(0, Number(document.getElementById('contract-downpayment').value || 0));
            const interest = Math.max(0, Number(document.getElementById('contract-interest').value || 0));
            const principal = Math.max(0, price - down);
            return principal + (principal * (interest / 100));
        }

        function onContractPriceOrDownChange() {
            const totalFinanced = getFinancedTotalFromInputs();
            const defaultInst = Number(appState.company.defaultInstallmentAmount || 0);
            const singleInp = document.getElementById('contract-single-installment');
            const countInp = document.getElementById('contract-count');

            if (defaultInst > 0 && totalFinanced > 0) {
                singleInp.value = defaultInst;
                countInp.value = Math.max(1, Math.ceil(totalFinanced / defaultInst));
            } else if (totalFinanced > 0) {
                const cnt = Math.max(1, Number(countInp.value || 6));
                singleInp.value = Math.round((totalFinanced / cnt) * 100) / 100;
            }
            calculateContractPreview();
        }

        function onSingleInstallmentInput() {
            const totalFinanced = getFinancedTotalFromInputs();
            const singleVal = Number(document.getElementById('contract-single-installment').value || 0);
            if (totalFinanced > 0 && singleVal > 0) {
                document.getElementById('contract-count').value = Math.max(1, Math.ceil(totalFinanced / singleVal));
            }
            calculateContractPreview();
        }

        function onInstallmentCountInput() {
            const totalFinanced = getFinancedTotalFromInputs();
            const cnt = Math.max(1, Number(document.getElementById('contract-count').value || 1));
            if (totalFinanced > 0) {
                document.getElementById('contract-single-installment').value = Math.round((totalFinanced / cnt) * 100) / 100;
            }
            calculateContractPreview();
        }

        function calculateContractPreview() {
            const down = Math.max(0, Number(document.getElementById('contract-downpayment').value || 0));
            const financed = getFinancedTotalFromInputs();
            const count = Math.max(1, Number(document.getElementById('contract-count').value || 1));
            const single = financed > 0 ? getBaseInstallment(financed, count) : 0;

            document.getElementById('prev-financed').textContent = formatMoney(financed);
            document.getElementById('prev-installment').textContent = formatMoney(single);
            document.getElementById('prev-total').textContent = formatMoney(financed + down);
        }

        function toggleEditFinancialFields() {
            const isEdit = Boolean(document.getElementById('contract-edit-id').value);
            const recalc = document.getElementById('contract-recalculate-schedule').checked;
            const box = document.getElementById('contract-financial-fields');
            if (!box) return;
            if (isEdit && !recalc) {
                box.classList.add('opacity-50', 'pointer-events-none');
            } else {
                box.classList.remove('opacity-50', 'pointer-events-none');
            }
        }

        function openNewContractModal() {
            document.getElementById('contract-modal-title').textContent = 'إنشاء عقد تقسيط جديد';
            document.getElementById('contract-edit-id').value = '';
            document.getElementById('contract-title').value = '';
            document.getElementById('contract-price').value = '';
            document.getElementById('contract-downpayment').value = '0';
            document.getElementById('contract-interest').value = '0';
            const defInst = Number(appState.company.defaultInstallmentAmount || 0);
            document.getElementById('contract-single-installment').value = defInst > 0 ? defInst : '';
            document.getElementById('contract-count').value = '6';
            document.getElementById('contract-frequency').value = 'monthly';
            document.getElementById('contract-start-date').value = formatDateISO(new Date());

            document.getElementById('edit-recalc-toggle-wrap').classList.add('hidden');
            document.getElementById('contract-delete-item-btn').classList.add('hidden');
            document.getElementById('contract-submit-btn').textContent = 'توليد جدول الأقساط وحفظ العقد';

            populateContractCustomerSelect();
            toggleInlineNewCustomer(appState.customers.length === 0);
            toggleEditFinancialFields();
            calculateContractPreview();
            openModal('modal-contract');
        }

        function openEditContractModal(contractId, enableFinancialEdit = false) {
            const contract = appState.contracts.find(c => c.id === contractId);
            if (!contract) return;

            document.getElementById('contract-modal-title').textContent = 'تعديل السلعة وبيانات العقد';
            document.getElementById('contract-edit-id').value = contract.id;
            document.getElementById('contract-title').value = contract.title;
            document.getElementById('contract-price').value = contract.basePrice || contract.totalFinanced;
            document.getElementById('contract-downpayment').value = contract.downPayment || 0;
            document.getElementById('contract-interest').value = contract.interestRate || 0;
            document.getElementById('contract-count').value = contract.installments.length || 1;
            const avgInst = contract.installments[0] ? contract.installments[0].amount : 0;
            document.getElementById('contract-single-installment').value = avgInst;
            document.getElementById('contract-frequency').value = contract.frequency || 'monthly';
            document.getElementById('contract-start-date').value = contract.installments[0]?.dueDate || formatDateISO(new Date());

            document.getElementById('edit-recalc-toggle-wrap').classList.remove('hidden');
            document.getElementById('contract-recalculate-schedule').checked = Boolean(enableFinancialEdit);
            const delBtn = document.getElementById('contract-delete-item-btn');
            if (delBtn) delBtn.classList.toggle('hidden', isContractCompleted(contract));
            document.getElementById('contract-submit-btn').textContent = 'حفظ التعديلات';

            populateContractCustomerSelect(contract.customerId);
            toggleInlineNewCustomer(false);
            toggleEditFinancialFields();
            calculateContractPreview();
            openModal('modal-contract');
        }

        function getBaseInstallment(total, count) {
            const single = Number(document.getElementById('contract-single-installment').value || 0);
            // قيمة القسط المدخلة تُعتمد، والقسط الأخير يأخذ الباقي
            if (single > 0 && single * (count - 1) < total && single * count >= total - 0.001) return single;
            return Math.floor((total / count) * 100) / 100;
        }

        function generateInstallmentsSchedule(totalFinanced, count, frequency, startDateStr) {
            const installments = [];
            const baseAmt = getBaseInstallment(totalFinanced, count);
            let accumulated = 0;

            for (let i = 0; i < count; i++) {
                let dueDate = startDateStr;
                if (i > 0) {
                    if (frequency === 'weekly') dueDate = addDays(startDateStr, i * 7);
                    else if (frequency === 'quarterly') dueDate = addMonthsSafe(startDateStr, i * 3);
                    else dueDate = addMonthsSafe(startDateStr, i);
                }
                const amt = (i === count - 1) ? Math.round((totalFinanced - accumulated) * 100) / 100 : baseAmt;
                accumulated += amt;

                installments.push({
                    id: 'inst_' + Date.now() + '_' + (i + 1),
                    number: i + 1,
                    dueDate,
                    amount: amt,
                    paidAmount: 0,
                    paidDate: null,
                    method: null
                });
            }
            return installments;
        }

        function handleContractSubmit(e, confirmedReschedule = false) {
            e.preventDefault();
            const editId = document.getElementById('contract-edit-id').value;
            const title = document.getElementById('contract-title').value.trim();
            const phone = document.getElementById('contract-customer-phone').value.trim();
            if (!title) return;

            const recalcChecked = document.getElementById('contract-recalculate-schedule').checked;
            if ((!editId || recalcChecked) && getFinancedTotalFromInputs() <= 0) {
                showConfirmModal('بيانات ناقصة', 'أدخل سعراً أكبر من الدفعة المقدمة.', null);
                return;
            }
            const existing = appState.contracts.find(c => c.id === editId);
            if (existing && recalcChecked && !confirmedReschedule && existing.installments.some(i => Number(i.paidAmount) > 0)) {
                showConfirmModal('تحذير: مدفوعات مسجلة', 'إعادة الجدولة ستمسح كل المدفوعات المسجلة على هذا العقد. هل تريد المتابعة؟',
                    () => handleContractSubmit({ preventDefault() {} }, true));
                return;
            }

            let customerId = document.getElementById('contract-customer').value;
            if (isInlineNewCustomer) {
                const newName = document.getElementById('contract-new-customer-name').value.trim();
                if (!newName) return;
                customerId = 'cust_' + Date.now();
                appState.customers.push({ id: customerId, name: newName, phone, notes: '' });
            } else if (customerId) {
                const cust = appState.customers.find(c => c.id === customerId);
                if (cust) {
                    const editedName = document.getElementById('contract-edit-customer-name')?.value.trim();
                    if (editedName) cust.name = editedName;
                    if (phone) cust.phone = phone;
                }
            }

            const basePrice = Math.max(0, Number(document.getElementById('contract-price').value || 0));
            const downPayment = Math.max(0, Number(document.getElementById('contract-downpayment').value || 0));
            const interestRate = Math.max(0, Number(document.getElementById('contract-interest').value || 0));
            const totalFinanced = getFinancedTotalFromInputs();
            const count = Math.max(1, Number(document.getElementById('contract-count').value || 1));
            const frequency = document.getElementById('contract-frequency').value;
            const startDate = document.getElementById('contract-start-date').value || formatDateISO(new Date());

            if (editId) {
                const contract = appState.contracts.find(c => c.id === editId);
                if (contract) {
                    contract.customerId = customerId;
                    contract.title = title;
                    if (document.getElementById('contract-recalculate-schedule').checked) {
                        contract.basePrice = basePrice;
                        contract.downPayment = downPayment;
                        contract.interestRate = interestRate;
                        contract.totalFinanced = totalFinanced;
                        contract.frequency = frequency;
                        contract.installments = generateInstallmentsSchedule(totalFinanced, count, frequency, startDate);
                    }
                }
            } else {
                appState.contracts.unshift({
                    id: 'cont_' + Date.now(),
                    customerId,
                    title,
                    basePrice,
                    downPayment,
                    interestRate,
                    totalFinanced,
                    frequency,
                    createdAt: formatDateISO(new Date()),
                    installments: generateInstallmentsSchedule(totalFinanced, count, frequency, startDate)
                });
            }

            saveState();
            closeModal('modal-contract');
            refreshAllUI();
        }

        function deleteContract(contractId) {
            const contract = appState.contracts.find(c => c.id === contractId);
            if (!contract) return;
            if (isContractCompleted(contract)) {
                showConfirmModal(
                    'عقد مكتمل السداد — محمي من الحذف',
                    `العقد "${contract.title}" مكتمل السداد ولا يمكن حذفه أبداً حفاظاً على سجل المدفوعات.`,
                    null
                );
                return;
            }
            showConfirmModal(
                'تأكيد حذف السلعة / العقد',
                `هل تريد حذف عقد "${contract.title}" وجميع أقساطه نهائياً؟`,
                () => {
                    appState.contracts = appState.contracts.filter(c => c.id !== contractId || isContractCompleted(c));
                    saveState();
                    closeModal('modal-contract');
                    refreshAllUI();
                }
            );
        }

        function deleteContractFromModal() {
            const id = document.getElementById('contract-edit-id').value;
            if (id) deleteContract(id);
        }

        // --- Installment Edit & Payment ---
        function openEditInstallmentModal(contractId, instId) {
            const contract = appState.contracts.find(c => c.id === contractId);
            const inst = contract?.installments.find(i => i.id === instId);
            if (!contract || !inst) return;
            const cust = appState.customers.find(c => c.id === contract.customerId) || { name: '', phone: '' };

            document.getElementById('edit-inst-contract-id').value = contract.id;
            document.getElementById('edit-inst-id').value = inst.id;
            document.getElementById('edit-inst-customer').textContent = cust.name;
            document.getElementById('edit-inst-contract').textContent = `${contract.title} — القسط #${inst.number}`;
            document.getElementById('edit-inst-phone').value = cust.phone || '';
            document.getElementById('edit-inst-date').value = inst.dueDate;
            document.getElementById('edit-inst-amount').value = inst.amount;
            document.getElementById('edit-inst-paid').value = inst.paidAmount;
            openModal('modal-edit-installment');
        }

        function handleEditInstallmentSubmit(e) {
            e.preventDefault();
            const contractId = document.getElementById('edit-inst-contract-id').value;
            const instId = document.getElementById('edit-inst-id').value;
            const contract = appState.contracts.find(c => c.id === contractId);
            const inst = contract?.installments.find(i => i.id === instId);
            if (!contract || !inst) return;

            const cust = appState.customers.find(c => c.id === contract.customerId);
            const newPhone = document.getElementById('edit-inst-phone').value.trim();
            if (cust && newPhone) cust.phone = newPhone;

            inst.dueDate = document.getElementById('edit-inst-date').value;
            inst.amount = Math.max(1, Number(document.getElementById('edit-inst-amount').value || 0));
            const newPaid = Math.max(0, Number(document.getElementById('edit-inst-paid').value || 0));
            const delta = newPaid - Number(inst.paidAmount || 0);
            if (Math.abs(delta) > 0.001) addPayment(inst, delta, formatDateISO(new Date()), 'تعديل يدوي');
            inst.paidAmount = newPaid;
            if (inst.paidAmount > 0 && !inst.paidDate) inst.paidDate = formatDateISO(new Date());

            saveState();
            closeModal('modal-edit-installment');
            refreshAllUI();
        }

        function openPaymentModal(contractId, instId) {
            const contract = appState.contracts.find(c => c.id === contractId);
            const inst = contract?.installments.find(i => i.id === instId);
            if (!contract || !inst) return;
            const cust = appState.customers.find(c => c.id === contract.customerId) || { name: '', phone: '' };
            const rem = Math.max(0, Number(inst.amount || 0) - Number(inst.paidAmount || 0));

            document.getElementById('pay-contract-id').value = contract.id;
            document.getElementById('pay-installment-id').value = inst.id;
            document.getElementById('pay-customer-name').textContent = cust.name;
            document.getElementById('pay-contract-title').textContent = `${contract.title} — القسط #${inst.number}`;
            document.getElementById('pay-remaining-amount').textContent = formatMoney(rem);
            document.getElementById('pay-customer-phone-input').value = cust.phone || '';
            document.getElementById('pay-amount').value = rem;
            document.getElementById('pay-date').value = formatDateISO(new Date());
            openModal('modal-payment');
        }

        function handlePaymentSubmit(e) {
            e.preventDefault();
            const contractId = document.getElementById('pay-contract-id').value;
            const instId = document.getElementById('pay-installment-id').value;
            const contract = appState.contracts.find(c => c.id === contractId);
            const inst = contract?.installments.find(i => i.id === instId);
            if (!contract || !inst) return;

            const due = Math.round((Number(inst.amount || 0) - Number(inst.paidAmount || 0)) * 100) / 100;
            if (Number(document.getElementById('pay-amount').value || 0) > due) {
                showConfirmModal('المبلغ أكبر من المتبقي', `المتبقي لهذا القسط ${formatMoney(due)} فقط. سجّل الزيادة على القسط التالي.`, null);
                return;
            }

            const cust = appState.customers.find(c => c.id === contract.customerId);
            const phone = document.getElementById('pay-customer-phone-input').value.trim();
            if (cust && phone) cust.phone = phone;

            const paidNow = Math.max(0, Number(document.getElementById('pay-amount').value || 0));
            const payDate = document.getElementById('pay-date').value || formatDateISO(new Date());
            const method = document.getElementById('pay-method').value;

            addPayment(inst, paidNow, payDate, method);
            inst.paidAmount = Math.round((Number(inst.paidAmount || 0) + paidNow) * 100) / 100;
            inst.paidDate = payDate;
            inst.method = method;

            saveState();
            closeModal('modal-payment');
            refreshAllUI();
            openReceiptModal(contractId, instId);
        }

        function openReceiptModal(contractId, instId, receiptNo = null) {
            const contract = appState.contracts.find(c => c.id === contractId);
            const inst = contract?.installments.find(i => i.id === instId);
            if (!contract || !inst) return;
            if (!Array.isArray(inst.payments)) { ensurePayments(inst); saveState(); }
            const list = inst.payments.filter(p => p.amount > 0);
            const pay = list.find(p => p.receiptNo === receiptNo) || list[list.length - 1];
            if (!pay) return;
            const cust = appState.customers.find(c => c.id === contract.customerId) || { name: 'عميل', phone: '' };

            const sel = document.getElementById('rec-select');
            sel.innerHTML = '';
            list.forEach(p => sel.add(new Option(`${p.receiptNo} — ${formatMoney(p.amount)}`, p.receiptNo, false, p === pay)));
            sel.classList.toggle('hidden', list.length < 2);
            sel.onchange = () => openReceiptModal(contractId, instId, sel.value);

            const set = (id, v) => document.getElementById(id).textContent = v;
            set('rec-company-name', appState.company.name || 'قِسط برو');
            set('rec-company-phone', appState.company.phone || '');
            set('rec-number', pay.receiptNo);
            set('rec-date', formatArabicDate(pay.date));
            set('rec-customer', cust.name);
            set('rec-customer-phone', cust.phone || '-');
            set('rec-contract', contract.title);
            set('rec-inst-num', `#${inst.number}`);
            set('rec-method', pay.method);
            set('rec-amount', formatMoney(pay.amount));

            document.getElementById('rec-whatsapp-btn').onclick = () => {
                const waPhone = formatPhoneForWhatsApp(cust.phone);
                const msg = `سند قبض ${pay.receiptNo} من (${appState.company.name})\nالعميل: ${cust.name}\nالعقد: ${contract.title}\nالقسط رقم: #${inst.number}\nالمبلغ المدفوع: ${formatMoney(pay.amount)}\nالتاريخ: ${formatArabicDate(pay.date)}\nشكراً لتعاونكم.`;
                window.open(`https://wa.me/${waPhone}?text=${encodeURIComponent(msg)}`, '_blank');
            };
            openModal('modal-receipt');
        }

        // --- WhatsApp Modal ---
        function openWhatsAppModal(contractId, instId) {
            const contract = appState.contracts.find(c => c.id === contractId);
            const inst = contract?.installments.find(i => i.id === instId);
            if (!contract || !inst) return;
            const cust = appState.customers.find(c => c.id === contract.customerId) || { id: '', name: 'عميل', phone: '' };
            const rem = Math.max(0, Number(inst.amount || 0) - Number(inst.paidAmount || 0));

            const tpl = appState.alertsConfig.whatsappTemplate || DEFAULT_WHATSAPP_TEMPLATE;
            const message = tpl
                .replace(/\{customer\}/g, cust.name)
                .replace(/\{contract\}/g, contract.title)
                .replace(/\{number\}/g, inst.number)
                .replace(/\{amount\}/g, formatMoney(rem > 0 ? rem : inst.amount))
                .replace(/\{date\}/g, formatArabicDate(inst.dueDate));

            document.getElementById('wa-modal-customer-id').value = cust.id || '';
            document.getElementById('wa-modal-customer-name').value = cust.name;
            document.getElementById('wa-modal-phone').value = cust.phone || '';
            document.getElementById('wa-modal-message').value = message;
            openModal('modal-whatsapp');
        }

        function openCustomerWhatsAppDirect(customerId) {
            const cust = appState.customers.find(c => c.id === customerId);
            if (!cust) return;
            document.getElementById('wa-modal-customer-id').value = cust.id;
            document.getElementById('wa-modal-customer-name').value = cust.name;
            document.getElementById('wa-modal-phone').value = cust.phone || '';
            document.getElementById('wa-modal-message').value = `السلام عليكم أ/ ${cust.name}،\nمعكم ${appState.company.name}.`;
            openModal('modal-whatsapp');
        }

        function handleWhatsAppModalSubmit(e) {
            e.preventDefault();
            const custId = document.getElementById('wa-modal-customer-id').value;
            const rawPhone = document.getElementById('wa-modal-phone').value.trim();
            const msg = document.getElementById('wa-modal-message').value.trim();
            const shouldSave = document.getElementById('wa-modal-save-phone').checked;

            if (shouldSave && custId && rawPhone) {
                const cust = appState.customers.find(c => c.id === custId);
                if (cust) {
                    cust.phone = rawPhone;
                    saveState();
                    refreshAllUI();
                }
            }
            const waPhone = formatPhoneForWhatsApp(rawPhone);
            const url = waPhone ? `https://wa.me/${waPhone}?text=${encodeURIComponent(msg)}` : `https://wa.me/?text=${encodeURIComponent(msg)}`;
            window.open(url, '_blank');
            closeModal('modal-whatsapp');
        }

        // --- Settings & Backup ---
        function loadSettingsUI() {
            const cName = document.getElementById('set-company-name');
            if (!cName) return;
            cName.value = appState.company.name || '';
            document.getElementById('set-company-phone').value = appState.company.phone || '';
            document.getElementById('set-currency').value = appState.company.currency || 'د.ع';
            document.getElementById('set-default-installment').value = appState.company.defaultInstallmentAmount || '';
            document.getElementById('set-reminder-days').value = appState.alertsConfig.reminderDays || 7;
            document.getElementById('set-whatsapp-template').value = appState.alertsConfig.whatsappTemplate || DEFAULT_WHATSAPP_TEMPLATE;

            const sec = appState.security || { enabled: false, autoLockMinutes: 0 };
            const badge = document.getElementById('security-status-badge');
            const curWrap = document.getElementById('sec-current-pass-wrap');
            const saveText = document.getElementById('sec-save-btn-text');
            const lockBtn = document.getElementById('sec-lock-now-btn');
            const disableBtn = document.getElementById('sec-disable-btn');
            const autoLockSel = document.getElementById('sec-auto-lock-minutes');

            if (autoLockSel) autoLockSel.value = String(sec.autoLockMinutes || 0);
            if (sec.enabled && sec.passwordHash) {
                if (badge) {
                    badge.textContent = 'مفعّل ومشفّر ✓';
                    badge.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300';
                }
                if (curWrap) curWrap.classList.remove('hidden');
                if (saveText) saveText.textContent = 'تغيير كلمة السر';
                if (lockBtn) lockBtn.classList.remove('hidden');
                if (disableBtn) disableBtn.classList.remove('hidden');
            } else {
                if (badge) {
                    badge.textContent = 'غير مفعّل';
                    badge.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-bold bg-slate-100 text-slate-600 dark:bg-slate-800 dark:text-slate-300';
                }
                if (curWrap) curWrap.classList.add('hidden');
                if (saveText) saveText.textContent = 'تفعيل وحفظ كلمة السر';
                if (lockBtn) lockBtn.classList.add('hidden');
                if (disableBtn) disableBtn.classList.add('hidden');
            }
        }

        function saveSettings() {
            appState.company.name = document.getElementById('set-company-name').value.trim() || 'قِسط برو';
            appState.company.phone = document.getElementById('set-company-phone').value.trim();
            appState.company.currency = document.getElementById('set-currency').value;
            appState.company.defaultInstallmentAmount = Math.max(0, Number(document.getElementById('set-default-installment').value || 0));
            saveState();
            refreshAllUI();
        }

        function saveAlertSettings() {
            appState.alertsConfig.reminderDays = Math.max(1, Number(document.getElementById('set-reminder-days').value || 7));
            appState.alertsConfig.whatsappTemplate = document.getElementById('set-whatsapp-template').value.trim() || DEFAULT_WHATSAPP_TEMPLATE;
            saveState();
            refreshAllUI();
        }

        function backupText() {
            const { security, ...data } = appState;
            return JSON.stringify(data, null, 2);
        }
        function backupName() { return `qist_pro_backup_${formatDateISO(new Date())}.json`; }
        function backupMsg(t) { document.getElementById('backup-msg').textContent = t; }

        function exportBackupJSON() {
            const url = URL.createObjectURL(new Blob([backupText()], { type: 'application/json' }));
            const a = document.createElement('a');
            a.href = url;
            a.download = backupName();
            document.body.appendChild(a);
            a.click();
            a.remove();
            setTimeout(() => URL.revokeObjectURL(url), 1000);
        }

        async function copyBackup() {
            try {
                await navigator.clipboard.writeText(backupText());
                backupMsg('تم نسخ البيانات ✓');
            } catch (e) {
                const box = document.getElementById('backup-text');
                box.value = backupText();
                box.select();
                backupMsg('حدد النص وانسخه يدوياً.');
            }
        }

        async function shareBackup() {
            const file = new File([backupText()], backupName().replace('.json', '.txt'), { type: 'text/plain' });
            if (navigator.canShare && navigator.canShare({ files: [file] })) {
                try { await navigator.share({ files: [file] }); } catch (e) {}
            } else {
                exportBackupJSON();
                backupMsg('المشاركة غير متاحة هنا، تم تنزيل الملف.');
            }
        }

        function importBackupJSON(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => restoreBackupText(e.target.result);
            reader.readAsText(file);
            event.target.value = '';
        }

        function restoreBackupText(text) {
                try {
                    const parsed = JSON.parse(text);
                    const safeId = v => /^[\w-]+$/.test(String(v));
                    const ok = Array.isArray(parsed.customers) && Array.isArray(parsed.contracts)
                        && parsed.customers.every(c => safeId(c.id) && typeof c.name === 'string')
                        && parsed.contracts.every(c => safeId(c.id) && typeof c.title === 'string' && Array.isArray(c.installments)
                            && c.installments.every(i => safeId(i.id) && /^\d{4}-\d{2}-\d{2}$/.test(i.dueDate)
                                && Number.isFinite(Number(i.amount)) && Number.isFinite(Number(i.paidAmount))
                                && Number.isInteger(i.number)));
                    if (!ok) throw new Error('invalid');
                    showConfirmModal('استعادة النسخة الاحتياطية', 'ستُستبدل جميع البيانات الحالية ببيانات الملف. هل تريد المتابعة؟', () => {
                        appState = {
                            ...appState,
                            customers: parsed.customers,
                            contracts: parsed.contracts,
                            receiptSeq: Math.max(Number(appState.receiptSeq || 0), Number(parsed.receiptSeq || 0)),
                            company: { ...appState.company, ...(parsed.company || {}) },
                            alertsConfig: { ...appState.alertsConfig, ...(parsed.alertsConfig || {}) }
                        };
                        saveState();
                        refreshAllUI();
                    });
                } catch (err) {
                    showConfirmModal('تعذرت الاستعادة', 'الملف تالف أو ليس نسخة احتياطية صحيحة.', null);
                }
        }

        // --- Offline & Icons Engine ---
        function renderIconsSafely() {
            document.querySelectorAll('i[data-lucide]').forEach(el => {
                const t = document.createElement('template');
                t.innerHTML = ICONS[el.dataset.lucide] || '';
                const svg = t.content.firstChild;
                if (!svg) return;
                svg.setAttribute('class', el.getAttribute('class') || '');
                el.replaceWith(svg);
            });
        }

        function setupOfflineEngine() {
            if (navigator.storage && navigator.storage.persist) {
                navigator.storage.persist().catch(() => {});
            }
            window.addEventListener('storage', (e) => {
                if (e.key !== STORAGE_KEY || !e.newValue) return;
                appState = JSON.parse(e.newValue);
                applyLockStateUI();
                refreshAllUI();
            });
            if ('serviceWorker' in navigator && location.protocol === 'https:') {
                navigator.serviceWorker.register('sw.js').catch(() => {});
            }
        }

        function refreshAllUI() {
            const contractsCount = document.getElementById('nav-contracts-count');
            if (contractsCount) contractsCount.textContent = appState.contracts.length;

            const urgentCount = getAllInstallmentsFlattened().filter(i => ['overdue', 'due_today', 'due_soon'].includes(i.computedStatus)).length;
            const alertBadge = document.getElementById('nav-alerts-badge');
            const headerDot = document.getElementById('header-alert-dot');
            if (alertBadge) {
                alertBadge.textContent = urgentCount;
                alertBadge.classList.toggle('hidden', urgentCount === 0);
            }
            if (headerDot) {
                headerDot.classList.toggle('hidden', urgentCount === 0);
            }

            renderDashboard();
            renderContracts();
            renderCalendar();
            renderAlerts();
            renderCustomers();
            loadSettingsUI();
            renderIconsSafely();
        }

        async function initApp() {
            const savedTheme = localStorage.getItem('qist_theme');
            if (savedTheme === 'dark') {
                document.documentElement.classList.add('dark');
            }

            const dateEl = document.getElementById('current-date-display');
            if (dateEl) {
                dateEl.textContent = new Date().toLocaleDateString('ar-IQ', {
                    weekday: 'long',
                    year: 'numeric',
                    month: 'long',
                    day: 'numeric'
                });
            }

            setupOfflineEngine();
            await loadState();
            applyLockStateUI();
            ['click', 'keydown', 'touchstart'].forEach(evt => {
                document.addEventListener(evt, resetAutoLockTimer, { passive: true });
            });
            switchTab(currentTab || 'dashboard');
        }

        if (document.readyState === 'loading') {
            document.addEventListener('DOMContentLoaded', initApp);
        } else {
            initApp();
        }
    </script>
</body>
</html>
                                <i data-lucide="calendar-plus" class="w-4 h-4"></i>
                                <span>مزامنة هذا الشهر (.ics)</span>
                            </button>
                            <button onclick="exportAllToICS()" class="flex-1 sm:flex-none justify-center px-3.5 py-2 rounded-xl bg-slate-800 dark:bg-slate-700 hover:bg-slate-700 text-white text-xs font-bold flex items-center gap-1.5 transition">
                                <i data-lucide="download-cloud" class="w-4 h-4"></i>
