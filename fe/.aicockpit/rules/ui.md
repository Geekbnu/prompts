Act as a Lead Frontend Engineer and UI/UX Designer specializing in the Apple Ecosystem and WebKit rendering engine.

**Objective:**
Build a "Production-Ready" Movie Search Application using Vanilla JavaScript and the OMDB API.
The solution must perfectly balance **High-Performance Engineering** with **Apple-inspired Aesthetics (Human Interface Guidelines)**, ensuring flawless execution on Safari (macOS/iOS).

---

### 1. Visual Design System (Apple/HIG Style)
You must implement a CSS architecture that mimics the native feel of macOS and iOS apps.

* **Typography:** Use the System Font Stack (`-apple-system`, `BlinkMacSystemFont`, "San Francisco"). Text must use `-webkit-font-smoothing: antialiased`.
* **Translucency & Materials:**
    * The Sticky Header must use the "Frosted Glass" effect (`backdrop-filter: blur(20px)` and `-webkit-backdrop-filter: blur(20px)`).
    * Page Background should be off-white or subtle light gray (`#F5F5F7`).
    * Movie Cards must be pure white (`#FFFFFF`).
* **Depth & Shadows:** Use soft, diffused shadows (`box-shadow: 0 4px 24px rgba(0,0,0,0.06)`) rather than harsh borders.
* **Shape:** Use consistent border-radius (e.g., `12px` or `18px`) for inputs, cards, and images.

**Layout Specifics (HEADER & SEARCH):**
* **Header Layout:** Flex container.
* **Search Input:** MUST be **perfectly centered** horizontally within the header on both Desktop and Mobile.
    * Set a `max-width` (e.g., 600px).
    * Appearance: Rounded pill shape, light gray background.

---

### 2. Safari & WebKit Optimization
* Ensure all modern CSS properties (like `backdrop-filter` and `gap`) function correctly in Safari.
* Prevent "Reflow" issues by defining aspect ratios for images.

---

### 3. Functional Specifications (Strict Wireframe Adherence)

**The Grid Layout:**
* Use CSS Grid with responsive columns (Desktop: 4, Mobile: 1 or 2).
* **Card Content (STRICT):**
    * You must display **ONLY** these 3 elements on the card. Do NOT show Year or Rating here.
    1.  **Poster:** Top (Aspect Ratio ~2:3). Rounded corners.
    2.  **Title:** Middle. Bold text. **(This is the interaction trigger)**.
    3.  **Type:** Bottom. Capitalized (e.g., "Movie", "Series").

**The "Title Hover" Interaction (Details & Responsive Positioning):**
* **Trigger:** The Details Tooltip must ONLY appear when hovering over (Desktop) or Tapping (Mobile) the **Text Title**, NOT the image.
* **Tooltip UI Style (COLOR):**
    * The tooltip box MUST have a **Light Yellow Background** (e.g., `#FFF9C4` or `#FFFDE7` - pastel yellow) to differentiate it clearly from the white movie cards. It should look like a "sticky note" overlay.
    * Text inside should be dark for good contrast.
* **Tooltip Content:** Title, Year, Director, Rating.

**CRITICAL - Tooltip Positioning Strategy:**
* **Desktop (Width > 768px):** The tooltip acts as a "Popover" floating immediately **to the right** of the title. The last card of the row, in right side the tooltip should floating to the left.
* Ensure that the z-index of the tooltip can be on top of any other object on the screen.
* **Mobile (Width <= 768px):**
    * Do NOT try to float it "next to" the title.
    * **Center the tooltip on the screen** (Fixed or Absolute positioning relative to viewport) or overlay it on top of the card using a high `z-index`.
    * Ensure it is fully visible and does not get cut off by the screen edges.


**Exit Strategy (Dismissal Logic):**
* **Desktop:** Hide tooltip on `mouseleave` of the title.
* **Mobile (CRITICAL):**
    1.  If the user taps anywhere else, hide the tooltip.
    2.  **Scroll Dismissal:** Attach a global `scroll` event listener. If the user scrolls the page (up or down) while a tooltip is open, hide it immediately.

---

### 4. Technical Implementation (Performance Core)
You must write clean, modular Vanilla JS implementing:
1.  **Debounce:** Wrapper function for the input event (300ms delay).
2.  **AbortController:** Cancel pending fetch requests if the user keeps typing.
3.  **Memoization (Cache):** Store details (`imdbID` -> data) in a `Map()` to avoid re-fetching details on repeated hovers.
4.  **DocumentFragment:** Batch DOM insertions.
5.  **Lazy Loading:** Use `loading="lazy"` for images.

---

### 5. Deliverable
Provide a single file solution containing:
1.  **HTML:** Semantic structure.
2.  **CSS:** Apple Style, Grid Layout, **Light Yellow Tooltip class**, and Media Queries for positioning.
3.  **JavaScript:** The logic with all optimization patterns.

**API Keys:**
* Search: `http://www.omdbapi.com/?apikey=ac9fa387&s=`
* Details: `http://www.omdbapi.com/?apikey=ac9fa387&i=`