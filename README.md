# Weather Demo

A beginner-friendly Android app built with **Kotlin**, **Jetpack Compose**, and
**Material 3**. Search for a city and see its (mock) temperature and weather
condition. No API key or internet connection required — all data is faked
locally.

## Features
- Search any city by name
- Big temperature display in degrees Celsius
- Weather condition with an emoji icon
- Humidity and wind detail row
- Material 3 design with dynamic color (Android 12+) and automatic dark mode
- Subtle entrance animation on the result card

## Tech stack
- Kotlin 2.0
- Jetpack Compose (Compose BOM 2024.12.01)
- Material 3
- ViewModel + StateFlow for state management
- minSdk 26, compileSdk/targetSdk 35
- Coroutines (used to simulate a network delay)

## How to run
1. Open the project folder in **Android Studio** (Ladybug or newer recommended).
2. Wait for the Gradle sync to finish.
3. Pick an emulator or a connected device and press **Run** (Shift + F10).

## Try these cities
`Chennai`, `Trichy`, `Bengaluru`, `Mumbai`, `Delhi`, `London`, `New York`,
`Tokyo`, `Reykjavik`, `Singapore`. Any other city name also works — it returns
a deterministic made-up result.

## Project structure
```
app/src/main/java/com/example/weatherdemo/
├── MainActivity.kt            # Entry point
├── WeatherViewModel.kt        # UI state + logic
├── data/
│   ├── Weather.kt             # Data model + condition enum
│   └── MockWeatherRepository.kt  # Fake data source
└── ui/
    ├── WeatherScreen.kt       # Main screen
    ├── components/
    │   ├── CitySearchBar.kt
    │   └── WeatherCard.kt
    └── theme/                 # Material 3 theme
```
