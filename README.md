# PROG7314-Ice4

# RecipeMate — Android demo using Spoonacular (via RapidAPI)

## Overview
RecipeMate is a simple Android app blueprint that demonstrates how to call the Spoonacular Recipe & Nutrition API (hosted on RapidAPI) using **OkHttp** and **Retrofit**. The app fetches recipe search results and displays them.

## Why this API
I selected the **Spoonacular** Recipe / Food / Nutrition API because:
- It contains a large dataset of recipes, ingredients, nutrition facts and search features.
- It’s practical for mobile users who want meal ideas, ingredient lists, or nutrition info.
- RapidAPI provides an easy onboarding path for API keys and testing. :contentReference[oaicite:2]{index=2}

## Features shown
- Retrofit + OkHttp integration
- OkHttp interceptor to add RapidAPI headers
- Simple Repository + ViewModel architecture
- Basic RecyclerView to display recipes

## Getting started
1. Create a RapidAPI account and subscribe to the Spoonacular (Recipe - Food - Nutrition) API on RapidAPI.
   - Save your RapidAPI key.
   - See the API on RapidAPI: Spoonacular - Recipe, Food, Nutrition. :contentReference[oaicite:3]{index=3}
2. Add the API key to your app (see `NetworkModule.kt` for how to inject).
   - For development, you can put it in `local.properties` or a gradle.properties file, but **don’t commit keys**.
3. Build & run:
   - Android Studio Arctic Fox or newer recommended.
   - Min SDK in sample code is 21+.

## How a mobile app would be relevant to users
- Instant recipe discovery and filtering (by dietary preference) for busy cooks.
- Mobile shopping-list integration from recipe ingredients.
- Nutrition lookup while grocery shopping.
- Meal-planning and saved favorites for quick access.

## Endpoints used in sample
- `GET /recipes/complexSearch` (search recipes) — used in sample code.

## References
- Spoonacular (RapidAPI): Recipe - Food - Nutrition. :contentReference[oaicite:4]{index=4}
