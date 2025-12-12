## Настройка пушей для Android

<a href="https://fdd.edna.ru/d/4f5be129a69048a0ba5b/?p=%2F&mode=list">Руководство</a> по настройке Android приложения

### Настройка FCM

Выполните пункты 2 - 2.1.3 из руководства по настройке Android приложения

#### build.gradle.

```groovy
buildscript {
    repositories {
        google()
        jcenter()
        mavenCentral()
        maven { url 'https://maven-pub.edna.ru/repository/maven-public' }
        ...
    }
    dependencies {
        classpath 'com.google.gms:google-services:4.3.8'
        ...
    }
}

allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://maven-pub.edna.ru/repository/maven-public' }
        ...
    }
}
```

#### app/build.gradle

```groovy
plugins {
    id "com.android.application"
    id "kotlin-android"
    id "dev.flutter.flutter-gradle-plugin"
    id 'com.google.gms.google-services'
}

apply plugin: 'com.google.gms.google-services'
```

### Настройка Huawei

Выполните пункты 4-4.1 из руководства по настройке Android приложения

#### build.gradle

```groovy
buildscript {
    repositories {
        google()
        jcenter()
        mavenCentral()
        maven { url 'https://maven-pub.edna.ru/repository/maven-public' }
        maven { url 'https://developer.huawei.com/repo/' }
        ...
    }
    dependencies {
        classpath("com.android.tools.build:gradle:7.3.0")
        classpath 'com.huawei.agconnect:agcp:1.6.0.300'
        ...
    }
}

allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://maven-pub.edna.ru/repository/maven-public' }
        maven { url 'https://developer.huawei.com/repo' }
        ...
    }
}
```

#### app/build.gradle

```groovy
plugins {
    id "com.android.application"
    id "kotlin-android"
    id "dev.flutter.flutter-gradle-plugin"
    id "com.huawei.agconnect"
    ...
}

apply plugin: 'com.huawei.agconnect'
...

dependencies {
    releaseImplementation 'com.edna.android:push-lite-huawei-release'
    debugImplementation 'com.edna.android:push-lite-huawei-debug'
    ...
}

```

Выполните пункт 4.3 из руководства по настройке Android приложения

При ошибке:

```logcatfilter
An exception occurred applying plugin request [id: 'com.huawei.agconnect']
> Failed to apply plugin 'com.huawei.agconnect'.
   > API 'android.registerTransform' is removed
```

Добавьте в в gradle.properties строку:
```groovy
apmsInstrumentationEnabled=false
```

### Настройка RuStore

Выполните пункт 5, 5.2,  из руководства по настройке Android приложения

#### build.gradle

```groovy
buildscript {
    repositories {
        google()
        jcenter()
        mavenCentral()
        maven { url 'https://maven-pub.edna.ru/repository/maven-public' }
        maven { url = uri("https://artifactory-external.vkpartner.ru/artifactory/maven") }
        ...
    }
}

allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://maven-pub.edna.ru/repository/maven-public' }
        maven { url = uri("https://artifactory-external.vkpartner.ru/artifactory/maven") }
        ...
    }
}
```

#### app/build.gradle

```groovy
dependencies {
    releaseImplementation 'com.edna.android:push-lite-rustore-release'
    debugImplementation 'com.edna.android:push-lite-rustore-debug'
}
```

MainApplication.kt

Создайте, если еще не создан MainApplication.kt
И инициализируйте RuStore

```kotlin
class MainApplication : FlutterApplication() {
    override fun onCreate() {
        super.onCreate()
        val r = RuStorePushClient.init(
                application = this,
                projectId = "PROJECT_ID",
                logger = DefaultLogger()
        )
    }
}
```

На место PROJECT_ID вставьте id вашего проекта.

### Настройка сборки приложения в консоли edna

Выполните пункт 3 из руководства по настройке Android приложения
