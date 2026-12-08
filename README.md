# Android Analog Clock

A custom Android view that draws a live analog clock with the Canvas API.

![Java](https://img.shields.io/badge/Java-8-ED8B00) ![Android](https://img.shields.io/badge/Android-API%2021%2B-3DDC84) ![UI](https://img.shields.io/badge/UI-Canvas-4285F4)

## How it works

`ClockView` extends `View` and does all of its drawing in `onDraw`:

1. Measures the view once to work out the radius, padding and font size.
2. Draws the circle, the center point and the numbers 1 to 12.
3. Reads the current time and draws the hour, minute and second hands.
4. Invalidates itself so the hands keep moving.

Each hand is placed with basic trigonometry, where `loc` is a position from 0 to 60:

```java
double angle = Math.PI * loc / 30 - Math.PI / 2;
```

## Use it in a layout

Copy `ClockView.java` into your project and add it to your XML:

```xml
<com.m7amdelbana.android.canvasclock.ClockView
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

## Run the sample

Clone the repository, open it in Android Studio and run the `app` configuration. The project uses Android Gradle Plugin 3.1 with Gradle 4.4, so use JDK 8, or let Android Studio upgrade the plugin.

> Written in 2018 as a learning sample. Some APIs and dependencies have newer versions today.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
