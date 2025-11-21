The functional requirements on @requirements.md

Act as a Senior Frontend Engineer specializing in Web Performance and Vanilla JavaScript.

Objective: Implement the "Frontend" portion of the attached "Take Home Exercise". The goal is to build a highly performant, responsive "Instant Search" movie application using the Open Movie Database (OMDB) API.

Strict Constraints:

Stack: 100% Vanilla JavaScript (ES6+). NO frameworks (React, Angular, Vue, jQuery). NO external CSS libraries (Bootstrap, Tailwind).

Network Client: You must exclusively use the native fetch API for all HTTP requests. usage of XMLHttpRequest (XHR) or libraries like Axios is strictly prohibited.

File Structure: The solution must be separated into 3 distinct files:

index.html (Structure)

style.css (Presentation)

app.js (Logic)

Browser Compatibility: Modern browsers (Chrome, Safari, Firefox, Edge).

Performance: You must implement specific optimization patterns listed in the "Technical Implementation Requirements" section below.

API Configuration:

API Key: ac9fa387

Search API: https://www.omdbapi.com/?apikey=ac9fa387&s=<search_term>

Details API: https://www.omdbapi.com/?apikey=ac9fa387&i=<imdb_id>

Note: Use const variables for API keys/URLs to allow easy swapping.

Technical Implementation Requirements (Mandatory): You must explicitly implement the following techniques to handle high-frequency user input and DOM manipulation:

Network Efficiency (The "Abort" & "Debounce" Pattern):

Implement a debounce function (approx. 300-500ms) for the search input to prevent API spamming while typing.

Implement AbortController specifically for the fetch API. If the user continues typing and a new request is triggered, the previous pending fetch request MUST be cancelled immediately to prevent Race Conditions.

Caching Strategy (Memoization):

Implement a local cache (using a Map or Object) for Movie Details.

When a user hovers over a movie, check the cache first. If the data exists, use it. Only fetch from the API if the data is missing. This minimizes requests to the Details API.

DOM Performance (Batch Rendering):

Do not append elements to the DOM one by one inside a loop.

Use a DocumentFragment to build the entire list of movie cards in memory, then append the fragment to the DOM in a single operation to minimize Reflow/Repaint.

Event Efficiency (Event Delegation):

Do NOT attach mouseover/mouseenter event listeners to every single movie card.

Attach a single event listener to the parent container (e.g., #results-grid) and use event.target.closest('.movie-card') to detect which movie is being hovered.

Asset Optimization:

Handle broken images: If the API returns "N/A" for the poster, display a placeholder CSS block or default image.

Use loading="lazy" on all image tags.

UI/UX Requirements:

Layout: Use CSS Grid to create a responsive layout (grid of cards).

Hover Interaction: When hovering a card, display a "floating" details card (absolute/fixed position) containing the Year, Director, and Rating.

Feedback: Show a loading spinner during search and error messages if the API fails.

Output Format: Provide the solution clearly separated into three file blocks:

index.html: Clean HTML5 boilerplate linking to the CSS and JS files.

style.css: All styling (CSS Reset, Grid layout, Spinner animations).

app.js: All logic (organized with clear comments explaining the Debounce, AbortController with Fetch, and Cache logic).

Final Instruction: Prioritize code readability and "production-ready" logic over brevity.