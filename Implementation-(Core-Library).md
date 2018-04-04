### Entry Point
An instance of the main class, ```DynamicColors```, can be obtained by calling static ```.from()``` methods, passing in a data source pointing to an image. While you can supply your own, custom ```BitmapSource``` implementation, the options provided out of the box will probably fit your needs.

```kotlin
/* A plain Bitmap - yes, it may even be null! */
DynamicColors.from(Bitmap?)

/* A File */
DynamicColors.from(File)

/* A file path */
DynamicColors.from(String)

/* A Uri - file, content and http/https schemes are accepted */
DynamicColors.from(Context, Uri)

/* A Drawable resource */
DynamicColors.from(Resources, Int)
```
### Extraction

Having obtained an instance, you can go ahead and retrieve your desired colors by invoking one of the following synchronous extraction methods. Note that extraction results can not be recycled, hence each call to one of these methods results in Palette's extraction algorithms being exerted anew.

```kotlin
/* Obtain an instance */
val dynamicColors: DynamicColors = DynamicColors.from(source)


/* Retrieves UI colors, both, primary and accent color, may be light or dark */
val neutralUiColors: UIColorPackage = dynamicColors.extractNeutralUiColors()

/* Retrieves UI colors, both, primary and accent color, will be light */
val lightUiColors: UIColorPackage = dynamicColors.extractLightUiColors()

/* Retrieves UI colors, both, primary and accent color, will be dark */
val darkUiColors: UIColorPackage = dynamicColors.extractDarkUiColors()

/* Retrieves UI colors, though a custom configuration will be targeted */
val desiredUiColors: UIColorPackage = dynamicColors.extractUiColors(DynamicColors.MODE_PRIMARY_<MODE> or DynamicColors.MODE_ACCENT_<MODE>)

/* Retrieves the dominant color, no questions asked */
val dominantColor: DominantColorPackage = dynamicColors.extractDominantColor()
```

### Results

The resulting object, the "color package", offers not only the requested primary/accent or dominant colors, but also brings a bunch of other companion colors to the table. Shown below is an example concerning the "dominant" color:

```kotlin
/* Extract the colors */
val colorPackage: DominantColorPackage = dynamicColors.extractDominantColors()


/* The dominant color itself */
val dominant: Int = colorPackage.dominantColor

/* 20% darker variant of the dominant color */
val dominantDark: int = colorPackage.dominantDarkColor

/* Primary text color for text displayed on top of the dominant color */
val primaryText: Int = colorPackage.dominantTextColor

/* Secondary text color for text displayed on top of the dominant color */
val secondaryText: Int = colorPackage.dominantSecondaryTextColor

/* Disabled text color for text displayed on top of the dominant color */
val disabledText: Int = colorPackage.dominantDisabledTextColor

/* Active icon color for icons displayed on top of the dominant color */
val activeIcon: Int = colorPackage.dominantActiveIconColor

/* Inactive icon color for icons displayed on top of the dominant color */
val inactiveIcon: Int = colorPackage.dominantInactiveIconColor
```