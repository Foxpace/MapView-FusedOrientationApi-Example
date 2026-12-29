<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="Map orientation on Android icon">
</p>

<h1 align="center">Map orientation on Android</h1>

<p align="center">
  Rotate a Google Maps camera with the phone’s compass heading.
</p>

<p align="center">
  <img alt="Android API 29+" src="https://img.shields.io/badge/Android-API%2029%2B-26885E?logo=android&amp;logoColor=white">
  <img alt="Language Kotlin" src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&amp;logoColor=white">
  <img alt="UI Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&amp;logoColor=white">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

A map can turn with the phone even when its center stays fixed. The sample takes the heading from the fused orientation provider and uses it as the camera bearing, so rotating the device changes which direction points up.

## Try it

Install Android SDK Platform 34. Use a device with Google Play services running API 29 or later. Create `secrets.properties` in the repository root with a Maps SDK for Android key restricted to your app. Git ignores this file.

```properties
MAPS_API_KEY=your_maps_key
```

```sh
sh gradlew :app:installDebug
```

Launch the app and turn the device. Watch the map rotate around the same point. Background the app and return to it to trace how the orientation listener stops and restarts.

## Where to look

- [OrientationRepo.kt](app/src/main/java/com/tomasrepcik/mapview_fusedorientationapi_example/OrientationRepo.kt) registers and removes the orientation listener.
- [OrientationViewModel.kt](app/src/main/java/com/tomasrepcik/mapview_fusedorientationapi_example/OrientationViewModel.kt) applies `headingDegrees` to the camera bearing.
- [OrientationUi.kt](app/src/main/java/com/tomasrepcik/mapview_fusedorientationapi_example/OrientationUi.kt) connects lifecycle events to the listener and renders the map.

[Read the original tutorial](https://medium.com/proandroiddev/update-for-your-compass-new-android-orientation-api-dc4e5c25ca35)
