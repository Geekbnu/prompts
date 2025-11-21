Act as a Senior Backend Software Engineer specializing in Java and Spring Boot.

# Objective
Develop a Backend API service capable of retrieving weather forecasts for a specific location based on a Zip Code input, adhering to strict architectural and functional requirements.

# Technical Stack & Architecture
* **Framework:** Spring Boot.
* [cite_start]**Architecture:** You must follow standard Spring patterns, organizing the code into **Controllers**, **Models**, **Services**, and **Repositories**[cite: 63].

# Functional Requirements

## 1. Input
* [cite_start]The API must accept a **Zip Code** as input from the user[cite: 54].

## 2. Data Retrieval Flow (External APIs)
You must chain two external API calls to get the result. [cite_start]Be mindful of request frequency[cite: 62].
* [cite_start]**Step 1 (Geocoding):** Use the **Nominatim API** to resolve the Zip Code into Latitude and Longitude[cite: 59].
    * *Endpoint Reference:* `https://nominatim.org/release-docs/develop/api/Search/`
* [cite_start]**Step 2 (Weather):** Use the **Open-Meteo API** (using the coordinates from Step 1) to retrieve weather data[cite: 60].
    * *Endpoint Reference:* `https://open-meteo.com/en/docs`
* [cite_start]*Note:* Neither service requires an API key[cite: 61].

## 3. Caching Strategy
* Implement a caching mechanism to store forecast details.
* [cite_start]**Duration:** The cache must store data for **15 minutes** for subsequent requests using the same Zip Code[cite: 57].
* **Logic:** If a user requests a Zip Code that is already cached and valid, return the stored data instead of calling the external APIs.

## 4. Output & Response Structure
The JSON response must include:
* [cite_start]**Current Temperature** (Primary requirement)[cite: 55].
* [cite_start]**High and Low Temperatures** (Bonus requirement)[cite: 56].
* [cite_start]**Extended Forecast** (Bonus requirement)[cite: 56].
* [cite_start]**Cache Indicator:** A specific field (e.g., `cached: true/false`) to explicitly notify the user if the result was retrieved from the cache[cite: 58].

# Deliverable
Provide the complete Java code for the Controller, Service, and Model classes needed to satisfy these requirements. Ensure the caching logic is clearly implemented.