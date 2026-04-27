# Lesson 01: Java to Kotlin Migration

Migrated standard Spring Boot app from Java to Kotlin; setup basic Hello World functionality

## Changes
- Added Kotlin plugins + `kotlin-reflect` to `build.gradle`
- Added `kotlin.jvm.target.validation.mode=warning` to `gradle.properties` to suppress validation errors between Java 25 toolchain and Kotlin compiler version mismatch
- Changed `io.github.tylerrehm.hello_spring_boot` → `com.example.springboot`
- Created `Application.kt`
- Created `HelloController.kt` - simple GET `/` endpoint
- Created `HelloControllerTest.kt` - integration tests 


