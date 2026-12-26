# NWF: Android recipe app

An Android app for finding recipes, written in Java in **May 2023**, when I was in high school. I built it with two teammates for the national *Hardcore Entrepreneur 3.0* contest, where we won a **Special Prize**.

This is an early student project. Apart from removing the API key, the code is kept as it was in 2023, so please don't read it as an example of how I write code today.

## What it does
- Shows recipes by category (main course, soup, salad, breakfast and more)
- Searches recipes by tag
- Opens a page for each recipe with its picture, summary, ingredients and step-by-step instructions, including the equipment for each step
- Suggests similar recipes

## Built with
- Java, Android SDK 33 (minimum SDK 24), Gradle 8.0
- [Spoonacular API](https://spoonacular.com/food-api) for the recipe data
- Retrofit and Gson for the API requests, Picasso for the images

## Project structure
Everything is in `app/src/main/java/com/example/nwf/`:

| Path | Role |
|---|---|
| `MainActivity.java` | Home screen: search, categories, recipe list |
| `RecipeDetailsActivity.java` | Recipe page |
| `RequestManager.java` | All API requests |
| `Adapters/` | Fill the lists on screen |
| `Listeners/` | Callbacks for API responses and clicks |
| `Models/` | Classes matching the API's JSON |

## Running it
1. Get an API key from Spoonacular.
2. Replace `YOUR_SPOONACULAR_API_KEY` in `app/src/main/res/values/strings.xml` and in `RequestManager.java`. Do not commit your key.
3. Open the project in Android Studio and run the `app` module.

The project has not been tested with current versions of Android Studio, which may ask for updates.

## Known issues
- Pictures of similar recipes do not load, because of a typo in the image address (`htps://`) in `SimilarRecipeAdapter.java`.
- The recipe summary can show raw HTML tags.
- The app expects the API key directly in the code, in two places. It should be loaded from a file kept out of the repository.

## About the history
The 2023 commits were originally uploaded as `.zip` files. In December 2026 I unpacked them so the code can be read on GitHub, removed the API key and the build files, and updated the author to my current account. The commit dates are the original ones.
