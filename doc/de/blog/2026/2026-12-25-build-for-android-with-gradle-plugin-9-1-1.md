<!--
@license
Copyright (c) Audanika. All Rights Reserved.

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Mit dem Gradle-Plugin 9.1.1 für Android bauen

## Motivation

- Flutter 3.50.0 lehnt jedes Android-Gradle-Plugin unter 9.1.1 ab.
- Das Example nannte 9.1.0, deshalb scheiterte `flutter build apk`.

## Strategie

- Das Android-Gradle-Plugin von 9.1.0 auf 9.1.1 anheben.
- Kotlin von 2.4.0 auf 2.4.20 anheben, ab da warnt Flutter nicht mehr.

## Umsetzung

- `android/settings.gradle.kts` des Examples nennt beide Versionen.
- `android/build.gradle.kts` des Java-Teils nennt dieselbe Plugin-Version.

## Ergebnis

- Das Example baut ein Debug-APK.

## Offene Punkte

- Flutter warnt, dass Gradle unter 9.5.0 und das Plugin unter 9.3.1 bald nicht
  mehr unterstützt werden; beides ist ein späterer Schritt.
