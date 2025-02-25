Socialismus provides a powerful and flexible Developer API, enabling you to extend its functionality, create custom modules, and integrate seamlessly with your server. Whether you're building custom commands, modifying chat behavior, or creating entirely new features, our API has you covered!

---

## 📦 Dependency Setup

The Socialismus API is available through [JitPack](https://jitpack.io/). We offer two types of releases:

- **`dev-SNAPSHOT`**: Contains the latest API changes from the most recent commit.  
- **Release Versions**: Stable releases, such as `2.0.0-RC1`.

To add the API to your project, include the following repository and dependency:

### 🔹 Gradle (Groovy)
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.whereareiam:Socialismus:version'
}
```

### 🔹 Gradle (Kotlin)
```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.whereareiam:Socialismus:version")
}
```

### 🔹 Maven
```xml
<repositories>
    <repository>
        <id>jitpack</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.whereareiam</groupId>
        <artifactId>Socialismus</artifactId>
        <version>version</version>
    </dependency>
</dependencies>
```

Replace `version` with either a stable release (e.g., `2.0.0-RC1`) or `dev-SNAPSHOT` for the latest development version.

---

## 🔑 Key API Features

The Socialismus API offers a wide range of features for plugin and module developers:

1. **🎈 Events:**  
   - Listen to and handle custom Socialismus events.  
   - Modify chat messages, module handling and other stuff.

2. **⚙️ Workers (Pipelines):**  
   - Use the pipeline system to inject your own tasks into Socialismus logic.  
   - For example, you can override the default chat handling and implement your own logic.

3. **⚡ Advanced Command Framework:**
   - Build powerful commands effortlessly with Socialismus' streamlined command system.  
   - Built on top of the **Cloud Framework**, enhanced with Socialismus utilities for easier development.
   - Write cleaner code with less boilerplate while maintaining flexibility and control.

4. **🪄 Module Loading & Handling:**  
   - Easily create and manage custom modules.  
   - Register new functionality without modifying the core plugin.

---

## 📖 Example Usage

Examples of API usage can be found:

- Within the **Socialismus plugin** itself.  
- In the **official Socialismus modules**.  

For practical examples and templates, explore the source code or check the example modules.

---

## 🛠️ Creating Custom Modules

If you'd like to create a custom module for Socialismus, we've made it easy with a module template.  
👉 [Socialismus Module Template](https://github.com/whereareiam/SocialismusModule)

---

For further assistance, feel free to reach out via [Telegram](https://whereareiam.t.me) or [Discord](https://discord.com/users/296977103742697474).
