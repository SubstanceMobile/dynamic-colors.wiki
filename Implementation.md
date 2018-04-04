## Core library

An instance of the main class, ```DynamicColors```, can be obtained by calling static ```.from()``` methods, passing in a data source pointing to an image. While you can supply your own, custom ```BitmapSource``` implementation, the options provided out of the box will probably fit your needs:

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