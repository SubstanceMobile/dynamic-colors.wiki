## Overview

dynamic-colors is a small and lightweight wrapper around Google's Palette API from the Android Support Library. This library simplifies and abstracts dealing with image color extraction on Android - focusing on two major usecases.

### Installation

First, add the jitpack repository to your top-level build.gradle file:
```groovy
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```
Next, add the following line(s) to your module-level build.gradle file's dependencies section:
```groovy
/* Include the whole library */
implementation 'com.github.SubstanceMobile:dynamic-colors:<version>'

/* Include only the core library (excluding the Glide extensions) */
implementation 'com.github.SubstanceMobile.dynamic-colors:dynamic-colors-core:<version>'
```