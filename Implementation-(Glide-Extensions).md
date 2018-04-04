### Prerequisites

First of all, because this module is based on Kotlin's extension functions, using it with Java is going to be only half as seamless as with Kotlin.

Next, in order for these extensions to properly plug into Glide, you will need to make sure that the latter is made aware of our dynamic-colors Glide module registration.

Add the following line(s) to your module-level build.gradle file:
```groovy
/* At the top of the file (Kotlin users only): */
apply plugin: 'kotlin-kapt'

/* In the dependencies section ('kapt' for Kotlin, 'annotationProcessor' for Java): */
kapt 'com.github.bumptech.glide:compiler:<GLIDE_VERSION>'
```

If you haven't already, you will also have to set up an implementation of Glide's ```ÀppGlideModule``` like so:
```kotlin
import com.bumptech.glide.annotation.GlideModule
import com.bumptech.glide.module.AppGlideModule

@GlideModule
class SampleGlideModule : AppGlideModule()
```

### Usage

As mentioned above, these extensions provide a seamless integration of dynamic-colors into your usual Glide load flow. The following snippet demonstrates how things work:
```kotlin
import mobile.substance.colors.extensions.glide.loadWithColors
import mobile.substance.colors.extensions.glide.mode
import mobile.substance.colors.extensions.glide.primaryMode
import mobile.substance.colors.extensions.glide.accentMode
import mobile.substance.colors.extensions.glide.into


val requestManager: RequestManager = Glide.with(context)

/* 
 * We're chipping in right after you've retrieved your RequestManager.
 * 'requestBuilder' is of type RequestBuilder<DynamicColorsWrapper<UIColorPackage>>,
 * so we're not taking anything away from Glide's functionality
 */
val requestBuilder = requestManager.loadWithColors<UIColorPackage>(model)

/* For UI color extraction, configuration looks like this */

/* Either */
requestBuilder.mode(DynamicColors.MODE_RANGE_PRIMARY_NEUTRAL 
        or DynamicColors.MODE_RANGE_ACCENT_NEUTRAL)
/* Or */
requestBuilder.primaryMode(DynamicColors.MODE_RANGE_PRIMARY_NEUTRAL)
/* And */
requestBuilder.accentMode(DynamicColors.MODE_RANGE_ACCENT_NEUTRAL)

/* DynamicColorsWrapper extends BitmapDrawable, so you're still able to perform default transitions */
requestBuilder.transition(DrawableTransitionOptions()
        .crossFade())

/* To wrap things up, your 'into' statement looks like this */
requestBuilder.into(imageView) { bitmap, colorPackage ->
             /* Take it away! */
         }
```

Now while this seems a little complicated at first, it is a pleasure to use. 

There's minimal effort on your side, and you're basically getting color extraction for free - after all, your code could look like this:

```kotlin
/* UI colors */
Glide.with(context)
        .loadWithColors<UIColorPackage>(model)
        .primaryMode(DynamicColors.MODE_RANGE_PRIMARY_NEUTRAL)
        .accentMode(DynamicColors.MODE_RANGE_ACCENT_NEUTRAL)
        .apply(RequestOptions()
                .placeholder(placeholderRes)
                .error(errorRes))
        .transition(DrawableTransitionOptions()
                .crossFade())
        .into(imageView) { bitmap, uiColorPackage ->
            /* Handle the extracted colors here */
        }

/* Dominant color */
Glide.with(context)
        .loadWithColors<DominantColorPackage>(model)
        .apply(RequestOptions()
                .placeholder(placeholderRes)
                .error(errorRes))
        .transition(DrawableTransitionOptions()
                .crossFade())
        .into(imageView) { bitmap, dominantColorPackage ->
            /* Handle the extracted colors here */
        }