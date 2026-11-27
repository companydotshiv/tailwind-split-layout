# Tailwind CSS Split Layout Guide (40% / 60%)

This guide explains how to build a clean two-column layout using only official Tailwind CSS utility classes. It is written to help you understand what each class does and how to replicate it step-by-step.

---

## 1. Goal Overview

We want to build a page with:
1. **A two-column layout**:
   - **Left side**: 40% width.
   - **Right side**: 60% width.
2. **Left Column content**: An image and text placed **side-by-side** (horizontal, not stacked on top of each other).
3. **Right Column content**: A simple **image gallery** with items arranged in a 3-column grid.

---

## 2. Step-by-Step Instructions

### Step 1: Create the Main Flex Container
By default, standard HTML `<div>` tags stack vertically. To place two boxes side-by-side, wrap them in a container with `flex`:

```html
<div class="flex">
  <!-- Left column goes here -->
  <!-- Right column goes here -->
</div>
```
* **Class**: `flex` (`display: flex;`)
* **Documentation**: [Tailwind CSS - Flex](https://tailwindcss.com/docs/flex)

---

### Step 2: Set 40% and 60% Widths
Tailwind provides standard fraction-based classes for widths:
- \( 40\% = 2/5 \) &rarr; `w-2/5`
- \( 60\% = 3/5 \) &rarr; `w-3/5`

```html
<div class="flex">
  <div class="w-2/5">Left (40%)</div>
  <div class="w-3/5">Right (60%)</div>
</div>
```
* **Classes**: `w-2/5` and `w-3/5`
* **Documentation**: [Tailwind CSS - Width (Percentages)](https://tailwindcss.com/docs/width#percentages)

---

### Step 3: Put Image and Text Side-by-Side (Left Box)
Inside the left `w-2/5` box:
1. Add `flex` to the left box. This forces its child elements (the image and text `div`) to sit side-by-side rather than stacking vertically.
2. Add `gap-2` to put a small space between the image and text.
3. Add `p-2` for padding so content does not touch the edges.

```html
<div class="w-2/5 flex gap-2 p-2 bg-red-200">
  <img src="https://picsum.photos/100" alt="Sample" class="w-20 h-20">
  <div>
    <p class="font-bold">Content Title</p>
    <p>This text is placed next to the image.</p>
  </div>
</div>
```
* **Classes used**:
  - `flex`: Horizontal layout ([Doc](https://tailwindcss.com/docs/flex))
  - `gap-2`: Gap between items ([Doc](https://tailwindcss.com/docs/gap))
  - `p-2`: Inner padding ([Doc](https://tailwindcss.com/docs/padding))
  - `w-20 h-20`: Fixed width/height for image ([Doc](https://tailwindcss.com/docs/width))
  - `font-bold`: Bold text ([Doc](https://tailwindcss.com/docs/font-weight))

---

### Step 4: Build the 3-Column Image Gallery (Right Box)
Inside the right `w-3/5` box:
1. Use `grid` with `grid-cols-3` to automatically create 3 equal columns.
2. Add `gap-2` to add spacing between the images.
3. Use `w-full` on each image so it fits neatly into its grid column.

```html
<div class="w-3/5 p-2 bg-blue-200">
  <div class="grid grid-cols-3 gap-2">
    <img src="https://picsum.photos/200/150?1" alt="1" class="w-full">
    <img src="https://picsum.photos/200/150?2" alt="2" class="w-full">
    <img src="https://picsum.photos/200/150?3" alt="3" class="w-full">
    <img src="https://picsum.photos/200/150?4" alt="4" class="w-full">
    <img src="https://picsum.photos/200/150?5" alt="5" class="w-full">
    <img src="https://picsum.photos/200/150?6" alt="6" class="w-full">
  </div>
</div>
```
* **Classes used**:
  - `grid`: Enables CSS Grid ([Doc](https://tailwindcss.com/docs/display#grid))
  - `grid-cols-3`: 3 equal-width columns ([Doc](https://tailwindcss.com/docs/grid-template-columns))
  - `gap-2`: Spacing between grid cells ([Doc](https://tailwindcss.com/docs/gap))
  - `w-full`: Makes each image fill its cell width ([Doc](https://tailwindcss.com/docs/width#100%))

---

## 3. Quick Reference Table

| Goal | Tailwind Class | CSS Equivalent | Documentation |
| :--- | :--- | :--- | :--- |
| **Row Layout** | `flex` | `display: flex;` | [flex](https://tailwindcss.com/docs/flex) |
| **40% Width** | `w-2/5` | `width: 40%;` | [width#percentages](https://tailwindcss.com/docs/width#percentages) |
| **60% Width** | `w-3/5` | `width: 60%;` | [width#percentages](https://tailwindcss.com/docs/width#percentages) |
| **3 Column Grid** | `grid grid-cols-3` | `grid-template-columns: repeat(3, minmax(0, 1fr));` | [grid-template-columns](https://tailwindcss.com/docs/grid-template-columns) |
| **Element Spacing** | `gap-2` | `gap: 0.5rem; /* 8px */` | [gap](https://tailwindcss.com/docs/gap) |
| **Padding** | `p-2` | `padding: 0.5rem; /* 8px */` | [padding](https://tailwindcss.com/docs/padding) |
| **Full Width** | `w-full` | `width: 100%;` | [width](https://tailwindcss.com/docs/width#100%) |
