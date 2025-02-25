# 🚀 Installation Guide
Welcome to the installation guide for Socialismus! Whether you're running a Paper, Spigot, or Velocity server, this guide will walk you through the process of getting Socialismus up and running smoothly. 🌟

## ⚙️ Plugin Versions
Socialismus comes in three flavors, each tailored for specific server platforms. Make sure you choose the right one for your environment!

- **📝 PAPER**:  
  - Designed for Paper servers and forks like Folia.  
  - Requires Minecraft version **1.20 or newer** due to API changes.  
  - Offers the best performance and compatibility with modern server environments.  

- **⚒️ SPIGOT (Bukkit)**:  
  - Compatible with Bukkit, Spigot, and their forks.  
  - Supports Minecraft versions **1.16 to the latest version**.  
  - No Folia support and uses an older API with slightly lower performance compared to Paper.  

- **🌐 VELOCITY (Proxy Only)**:  
  - For the latest version of the Velocity proxy.
  - Ideal for networks using proxy-based setups.

💡 *The plugin will warn you in the console if a more suitable version is available for your server type.*

---

## 📦 Dependencies
Socialismus works out-of-the-box with no required dependencies. However, you can enhance its functionality with the following optional plugins:

1. **PlaceholderAPI** *(Optional)*  
   - Enables placeholders from PlaceholderAPI in all Socialismus messages.  
   - Recommended for enhanced message customization.  

2. **PacketEvents** *(Optional, Module-Specific)*  
   - Required for certain modules to function properly.  
   - If you don't use those modules, it's not needed.  

3. **PAPI Proxy Bridge** *(Optional, Velocity Only)*  
   - Allows PlaceholderAPI integration across backend servers (e.g., Paper servers).  

4. **ValioBungee (RedisBungee)** *(Optional)*  
   - Adds support for multi-proxy chatting across your network.  

---

## 📜 Modules
Socialismus is modular, allowing you to extend its features by installing modules. You can find available modules on:  

- [SpigotMC](https://www.spigotmc.org/resources/113119/)  
- [Modrinth](https://modrinth.com/plugin/socialismus/)  
- [GitHub](https://github.com/whereareiam/Socialismus)  

### 🔑 How to Install Modules
1. Download the desired module.  
2. Place the `.jar` file in `/plugins/Socialismus/modules/`.  
3. Restart the server to load the module.  

⚠️ *Some modules may have their own dependencies, server version requirements, or specific Socialismus version requirements. Check the documentation for each module before installing.*

---

## 🚀 First Launch
After installing Socialismus and any optional dependencies or modules:

1. Start your server.  
2. The plugin will automatically generate a default configuration file.  
3. Check the console for any warnings or recommendations regarding your setup.  

🎉 *You're now ready to start socializing with Socialismus!*

---

For further assistance, feel free to reach out via [Telegram](https://whereareiam.t.me) or [Discord](https://discord.com/users/296977103742697474).
Happy chatting! 🗨️
