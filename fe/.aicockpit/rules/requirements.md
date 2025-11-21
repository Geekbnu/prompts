Consume the requirements on

The application is a Single Page Application (SPA) for searching movies/series. The UI and interaction must strictly adhere to the provided wireframes, specifically regarding the card layout and the "Title Hover" interaction pattern.

1. User Interface (UI) Layout
2.1. The Search Header

Position: Top of the viewport.

Styling: A clean bar containing a search input field.

Input Field: Located on the right side or centered (per wireframe aesthetic). Contains a magnifying glass icon/button.

2.2. The Results Grid (The "Card" Design)

Grid Structure:

Desktop: 4 columns per row (strictly matching the wireframe).

Mobile: Responsive (1 or 2 columns).

Card Content Hierarchy (Vertical Stack):

1. Poster Image: Located at the very top of the card. Aspect ratio should be preserved.

2. Movie Title: Located immediately below the poster. This is the interactive element (see Interaction section).

3. Type: Located immediately below the title (e.g., "movie", "series").

Visual Style: The cards are minimalist. Text is centered or left-aligned below the image.

3. Functional Behaviors
3.1. Search Logic (Input)

Mechanism: Instant search with Debounce (300-500ms) and AbortController to handle network efficiency.

Input: Typing triggers the search to the OMDB API (?s=...).

3.2. Detailed Interaction (The "Title Hover" Pattern)

Strict Trigger Rule:

The detailed popup must ONLY appear when the user's mouse hovers specifically over the <movie title> text element.

Hovering over the poster or the whitespace of the card should NOT trigger the popup.

Data Fetching:

Use the IMDB ID associated with the title to fetch details (?i=...).

Cache: Must check local cache first. If data exists, show immediately. If not, fetch and store.

The Popup (Tooltip) UI:

Position: The popup must float next to the title element (to the right or aligned near it), ensuring it does not obscure the text triggering it.

Style: A "speech bubble" or rounded box style with a high z-index to float above other grid elements.

Content Order (Strictly per Wireframe):

Movie Title (Bold/Header)

Year

Director

Rating (IMDB)

Exit Strategy: The popup disappears immediately when the mouse leaves the <movie title> element.

4. Technical Constraints (Performance Focus)
DOM Manipulation: Use DocumentFragment to render the grid results in a single batch.

Event Delegation:

Attach a single mouseover listener to the main #results-grid container.

Inside the listener, use event.target.matches('.movie-title') to verify if the user is hovering over the text specifically, rather than the card container.

Lazy Loading: Apply loading="lazy" to all poster images.

Stack: 100% Vanilla JavaScript. No frameworks.

5. Expected Error Handling
Missing Posters: If the API returns "N/A", render a placeholder rectangle with the text title inside, maintaining the grid structure.

API Errors: Display user-friendly messages in place of the grid if no results are found.