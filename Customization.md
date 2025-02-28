# 🎨 Customization – Jellisy Vanilla  

Jellisy Vanilla is designed to be **customizable**, allowing you to tweak settings, enable/disable mods, and personalize your experience while keeping the **vanilla feel** intact.  

---

## 🔹 **Mod Settings & Configurations**  

Most mods in this pack have configurable settings. To customize them:  

### **🔧 Using Mod Menu** (Recommended)  
1. Open Minecraft and go to **Options > Mods** (Mod Menu must be installed).  
2. Click on the mod you want to configure.  
3. If the mod has settings, there will be a **"Configure"** button.  
4. Adjust the settings as needed and restart Minecraft if necessary.  

### **📝 Editing Config Files Manually**  
1. Navigate to your **`.minecraft/config/`** folder.  
2. Find the `.json` or `.toml` file for the mod you want to change.  
3. Open the file in a text editor (**Notepad++**, **VS Code**, etc.).  
4. Modify the values and save the file.  
5. Restart Minecraft for changes to take effect.  

---

## 🔹 **Performance Tweaks**  

To optimize performance further, adjust these settings:  

### **Sodium (Video Settings > Advanced Settings)**  
- **Chunk Update Threads**: Increase for multi-core CPUs, decrease if stuttering.  
- **Entity Distance**: Lowering this can improve FPS in crowded areas.  
- **Mipmap Levels**: Setting this lower can improve performance.  

### **Lithium & Krypton**  
These mods work automatically but can be fine-tuned by editing:  
- **`config/lithium.properties`**  
- **`config/krypton.properties`**  

---

## 🔹 **Enhancing Visuals**  

### **Shaders (Iris Shaders)**  
To use shaders:  
1. Install **Iris** from the Modrinth page.  
2. Download shaders from [https://modrinth.com/shaders/](https://modrinth.com/shaders/).  
3. Place the shader `.zip` file into **`.minecraft/shaderpacks/`**.  
4. Select the shader in **Video Settings > Shader Packs**.  

### **Connected Textures (Athena)**  
- Some resource packs support **Athena’s Connected Textures**.  
- Place a compatible pack in **`.minecraft/resourcepacks/`** and enable it.  

---

## 🔹 **Customization Mods**  

### **FancyMenu – Main Menu Customization**  
FancyMenu allows you to **redesign the main menu and in-game screens**:  
- Navigate to **`.minecraft/config/fancymenu/`**.  
- Edit UI layouts or load a custom theme.  

### **Drippy Loading Screen**  
- Customize the loading screen via **`.minecraft/config/drippyloadingscreen/`**.  

---

## 🔹 **Disabling Unwanted Mods**  

If you don’t want a specific mod, you can disable it:  
1. Go to **`.minecraft/mods/`**.  
2. Find the `.jar` file of the mod you want to disable.  
3. Rename it from `modname.jar` → `modname.jar.disabled`.  
4. Restart Minecraft.  

⚠️ **Note:** Some mods depend on each other. Disabling one might break others.  

---

## 🔹 **Need Help?**  
- Check the [FAQ & Troubleshooting](./FAQ) page.  
- Report issues on [GitHub Issues](https://github.com/JellisyWoes/jellisy-vanilla/issues).  

🚀 **Enjoy customizing Jellisy Vanilla to your liking!** 🎮  
