# Login and registration app for Android

A Java app with sign-up, login, a profile screen and logout. It keeps you logged in after you close it.

It follows the AndroidHive tutorial [Android Login and Registration with PHP, MySQL and SQLite](https://www.androidhive.info/2012/01/android-login-and-registration-with-php-mysql-and-sqlite/), and keeps that tutorial's package name.

## How it works

- **Sign-up and login** send your details to a server using Volley.
- **Your name and email** are then saved on the phone in SQLite. The password is not.
- **A saved flag** records that you are logged in, so the app opens on the profile screen next time.
- **Logging out** clears both.

## Set it up

**The server is not included.** You need to provide two pages, which the tutorial covers in PHP and MySQL:

| Page | Receives |
|---|---|
| `register.php` | `name`, `email`, `password` |
| `login.php` | `email`, `password` |

1. Open the project in Android Studio.
2. In `AppConfig.java`, change both addresses to your own server.
3. Build and run it.

This is a 2017 project for Android 4.0.3 and later, built against Android 6. A current Android Studio will need newer Gradle settings and libraries.

## Before using it for real

It sends passwords over plain HTTP, so anyone on the same network could read them. Use HTTPS.
