[← MongoDB](10-mongodb.md) · [← Roadmap index](README.md) · [React Fundamentals →](12-react-fundamentals.md)

# 11. HTML, CSS & Browser Basics

*Phase 3 · Frontend · Topic 11 of 23  ·  **Priority:** Must know (full stack)*

> **About:** Full stack rounds start the frontend part here: semantic HTML, the box model, flexbox/grid, responsive design and how the browser renders. You built onekampas.com and responsive pages from Figma, so expect practical layout questions.  
> **Focus:** Semantic HTML, accessibility · Box model, specificity · Flexbox vs grid · Responsive design · Rendering, storage, cookies

### 11.1 What is semantic HTML and why does it matter?

Using tags that describe meaning, like header, nav, main, article, button and label, instead of divs for everything. It helps screen readers, SEO and keyboard navigation, and makes code easier to read. For example, a real button is focusable and works with Enter by default; a clickable div isn't.

### 11.2 Explain the CSS box model.

Every element is a box: content, then padding, then border, then margin. By default width only covers content, so padding and border add to it. box-sizing: border-box makes width include padding and border, which is why most projects set it globally.

### 11.3 How does CSS specificity work?

When rules conflict, the more specific selector wins: inline styles beat IDs, IDs beat classes, attributes and pseudo-classes, and those beat element selectors. If specificity is equal, the later rule wins. !important overrides almost everything, so I avoid it.

### 11.4 Flexbox vs CSS Grid?

Flexbox is one-dimensional: it lays items out in a row or a column, great for navbars, button groups and aligning items. Grid is two-dimensional: rows and columns together, great for page layouts and card grids. I often use grid for the page and flexbox inside components.

### 11.5 How do you center a div?

With flexbox: display: flex; justify-content: center; align-items: center on the parent. With grid: display: grid; place-items: center. For horizontal centering of a block with a width, margin: 0 auto also works.

### 11.6 How do you make a page responsive?

Start mobile-first, use relative units like rem and %, flexible layouts with flexbox and grid, media queries for breakpoints, responsive images with max-width: 100% or srcset, and the viewport meta tag. When I built pages from Figma, I checked each breakpoint against the designs on real devices.

### 11.7 What are the position values in CSS?

static is the default flow. relative shifts an element from its normal spot and becomes the anchor for absolute children. absolute positions relative to the nearest positioned ancestor. fixed sticks to the viewport. sticky behaves normally until a scroll threshold, then sticks, like a sticky header.

### 11.8 rem vs em vs px?

px is a fixed size. em is relative to the element's own or parent font size, so it compounds when nested. rem is relative to the root font size, so it's predictable and respects the user's browser font setting. I use rem for most sizing.

### 11.9 How does the browser render a page?

It parses HTML into the DOM and CSS into the CSSOM, combines them into a render tree, calculates layout (sizes and positions), paints pixels, and composites layers. JavaScript can block parsing, which is why scripts use defer or async.

### 11.10 What are reflow and repaint?

Reflow, or layout, recalculates positions and sizes when geometry changes, like width or adding elements; it's expensive. Repaint redraws pixels when only appearance changes, like color. Animating transform and opacity avoids both and stays smooth.

### 11.11 script, script async and script defer?

A normal script blocks HTML parsing while it downloads and runs. async downloads in parallel and runs as soon as it's ready, in any order. defer downloads in parallel and runs in order after parsing finishes. For app code, defer is usually right.

### 11.12 localStorage vs sessionStorage vs cookies?

localStorage persists until cleared, about 5 MB, readable by JavaScript. sessionStorage is the same but per tab and cleared when the tab closes. Cookies are small, sent automatically with every request to the server, and can be httpOnly so JavaScript can't read them, which is safer for auth tokens.

### 11.13 What is event bubbling and delegation?

Events start at the target element and bubble up through its ancestors. Event delegation uses this: put one listener on a parent and check event.target, instead of a listener on every child. It's efficient for long lists. stopPropagation stops the bubbling.

### 11.14 What is the DOM?

The Document Object Model is the browser's tree of objects representing the page. JavaScript reads and changes it to update the UI. Direct DOM updates are relatively slow, which is part of why React batches changes through its virtual DOM.

### 11.15 What is web accessibility, practically?

Making the site usable for everyone, including keyboard and screen reader users. Practically: semantic elements, alt text for images, labels for inputs, enough color contrast, visible focus styles, and ARIA attributes only when native HTML isn't enough.

### 11.16 What are CSS preprocessors and utility-first CSS?

Preprocessors like Sass add variables, nesting and mixins, compiled to CSS. Utility-first frameworks like Tailwind give small single-purpose classes, so you style in the markup and avoid naming and specificity problems. Modern CSS now has native variables and nesting too.

### 11.17 What are CSS custom properties?

Native CSS variables like --primary: #1f5f8b, used with var(--primary). They cascade and can change at runtime, so they're great for theming such as dark mode.

### 11.18 How do you optimize images on the web?

Use modern formats like WebP or AVIF, serve correct sizes with srcset, compress them, lazy-load below-the-fold images with loading='lazy', and set width and height to avoid layout shift. Next.js's Image component does much of this automatically.

### 11.19 What are Core Web Vitals?

Google's user experience metrics: LCP (Largest Contentful Paint) measures loading speed, INP (Interaction to Next Paint) measures responsiveness, and CLS (Cumulative Layout Shift) measures visual stability. They affect SEO and are good targets when optimizing a site like a company website.

### 11.20 How did you build pages from Figma, and what did you check?

I matched spacing, typography and colors from the design, built reusable sections, and made layouts responsive at each breakpoint. I checked real devices and browsers, and reviewed with stakeholders early, which cut revision cycles by two rounds.

---

[← MongoDB](10-mongodb.md) · [← Roadmap index](README.md) · [React Fundamentals →](12-react-fundamentals.md)
