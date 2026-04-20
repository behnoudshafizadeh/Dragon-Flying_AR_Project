# Dragon Flying AR Game

<div align="center">

### 🐉 AR Dragon — Gameplay Preview

![Dragon Flying AR Gameplay Demo](Dragon_Demo.gif)

*Auto-playing preview — AR dragon controlled by joystick on a real Android device*

---

### 📹 Full Video — Click ▶ to Play / Pause

<!-- ─────────────────────────────────────────────────────────────────
     VIDEO PLAYER setup (one-time):
     1. Go to your GitHub repo → open any Issue (don't submit it)
     2. Drag Dragon_Video.mp4 into the comment text box
     3. Wait for the CDN link to appear, e.g.:
        https://github.com/user-attachments/assets/XXXX-XXXX-XXXX
     4. Replace YOUR_VIDEO_CDN_URL_HERE (both places below) with it
     5. Commit — the interactive player appears live on your page
     ───────────────────────────────────────────────────────────────── -->

<video src="YOUR_VIDEO_CDN_URL_HERE"
       controls
       width="720"
       style="border-radius:12px; box-shadow:0 4px 24px rgba(0,0,0,0.4);">
  <a href="YOUR_VIDEO_CDN_URL_HERE">▶ Download & Watch Gameplay Video</a>
</video>

*Full gameplay with audio — play, pause, seek, and fullscreen supported*

</div>

---

## 📱 Project Overview

**Dragon Flying AR** is an augmented reality game built with Unity and AR Foundation that brings a magical dragon to life through your Android device's camera. Players control a flying dragon by pointing their device at a barcode reference image, which triggers AR image tracking to display and control an interactive dragon in the real world.

This is an advanced AR project showcasing image tracking, physics-based movement, and mobile game development for the Android platform.

---

## 🎮 Game Features

- **AR Image Tracking**: Real-time barcode detection and tracking using Unity AR Foundation
- **Interactive Dragon Control**: Joystick-based controls to move the dragon in 3D space
- **Physics-Based Movement**: Rigidbody physics for realistic dragon flight dynamics
- **Multiplayer Ready**: Support for multiple dragons with the FourEvilDragonsHP system
- **Mobile Optimized**: Fully built and tested on Android devices
- **Immersive AR Experience**: Seamless integration of virtual dragon into real-world camera feed

---

## 📊 Documentation

For detailed implementation information and technical specifications, see:
- **[Dragon_Report.pdf](./Dragon_Report.pdf)** - Complete project documentation and design details

---

## 🛠️ Technology Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Unity** | 2021.3.1f1 | Game engine |
| **AR Foundation** | Latest | AR image tracking and detection |
| **Platform** | Android | Target mobile platform |
| **Scripting Language** | C# | Game logic and controllers |
| **Physics Engine** | Unity Rigidbody | Movement physics |

---

## 📁 Project Structure

```
Dragon Flying_AR_Project/
├── ARImageTracking/
│   └── ARImageTracking/              # Main Unity Project
│       ├── Assets/
│       │   ├── DragonController.cs   # Main dragon movement controller
│       │   ├── PrefabCreator.cs      # AR image tracking & instantiation
│       │   ├── Barcode.jpeg          # Reference image for AR tracking
│       │   ├── ReferenceImageLibrary.asset  # AR reference library
│       │   ├── FourEvilDragonsHP/    # Enemy dragon systems
│       │   ├── Joystick Pack/        # UI joystick control system
│       │   ├── Scenes/               # Game scenes
│       │   └── XR/                   # XR Foundation configuration
│       ├── Builds/                   # Backup build folders
│       ├── ProjectSettings/          # Unity project configuration
│       ├── Packages/                 # Project dependencies (manifest.json, packages-lock.json)
│       ├── Library/                  # Unity generated library files
│       ├── Logs/                     # Build and runtime logs
│       └── DragonController.apk      # Compiled Android application
├── Dragon_Report.pdf                 # Detailed project documentation
└── Dragon_Video.mp4                  # Gameplay demonstration video
```

---

## 🎯 Core Game Mechanics

### 1. **AR Image Tracking** (`PrefabCreator.cs`)
- Detects the barcode reference image using AR Foundation
- Automatically instantiates the dragon prefab when image is tracked
- Maintains dragon position relative to tracked image

### 2. **Dragon Movement Control** (`DragonController.cs`)
- Uses on-screen joystick for player input
- Reads horizontal (X) and vertical (Z) joystick input
- Applies movement through Rigidbody velocity
- Auto-rotates dragon to face movement direction

### 3. **Reference Image Library**
- Contains the barcode image (`Barcode.jpeg`) for AR detection
- Registered in `ReferenceImageLibrary.asset`
- Enables consistent AR tracking across all devices

### 4. **Enemy Dragons System** (`FourEvilDragonsHP/`)
- Multiple enemy dragon implementations
- Health point tracking
- AI or scripted behavior patterns

---

## 📋 Requirements

### Development Requirements
- **Unity 2021.3.1f1 LTS** or compatible version
- **Android SDK** (API level 24 or higher)
- **ARCore** compatible device or emulator
- **C# Development Environment** (Visual Studio, VS Code, or Rider)

### Runtime Requirements (Android)
- **Android 7.0+** (API level 24+)
- **ARCore support** enabled on device
- **Camera permissions** granted in app
- **Minimum 300MB** free storage for installation

---

## 🚀 Building & Deployment

### Prerequisites
1. Install Unity Hub and Unity 2021.3.1f1
2. Install Android Build Support module for your Unity version
3. Configure Android SDK, NDK, and JDK paths in Unity Preferences

### Build Steps

1. **Open Project in Unity**
   ```
   Open ARImageTracking/ARImageTracking/ folder in Unity
   ```

2. **Configure Build Settings**
   - Go to `File > Build Settings`
   - Select `Android` platform
   - Click `Switch Platform`

3. **Configure Player Settings**
   - Package name: `com.YourCompany.DragonAR` (customize as needed)
   - Minimum API Level: 24
   - Target API Level: 31+

4. **Build APK**
   ```
   File > Build Settings > Build
   ```
   - Output: `DragonController.apk` (already available in project)

5. **Deploy to Device**
   ```
   adb install DragonController.apk
   ```
   Or transfer APK to device and install manually

### Using Pre-built APK
- The compiled `DragonController.apk` is ready to install
- Transfer to Android device and run the installer
- Grant required permissions when prompted

---

## 🎮 How to Play

### Gameplay Instructions

1. **Prepare the Reference Image**
   - Print or display the barcode image (`Barcode.jpeg`)
   - Ensure good lighting for AR tracking

2. **Launch the App**
   - Open Dragon Flying AR on your Android device
   - Grant camera permissions

3. **Point at Reference Image**
   - Aim your device camera at the barcode
   - The dragon will appear above/on the tracked image

4. **Control the Dragon**
   - Use the on-screen joystick to move the dragon
   - Drag left/right and up/down for movement
   - Dragon automatically rotates to face movement direction

5. **Battle Enemies** (if FourEvilDragonsHP is active)
   - Engage with enemy dragons
   - Manage health points
   - Defeat enemies to progress

---

## 🔧 Main Scripts Overview

### `DragonController.cs`
**Purpose**: Control dragon movement based on joystick input

**Key Functions**:
- `OnEnable()`: Initialize joystick and rigidbody references
- `FixedUpdate()`: Read joystick input and apply physics-based movement
- Dragon rotation uses `Mathf.Atan2()` for smooth directional facing

```csharp
// Movement formula
Vector3 movement = new Vector3(xVal, 0, yVal);
rigidBody.velocity = movement * Speed;
```

### `PrefabCreator.cs`
**Purpose**: Handle AR image detection and dragon instantiation

**Key Functions**:
- `OnEnable()`: Register AR image tracking callbacks
- `OnImageChanged()`: Triggered when reference image is detected
- Instantiates dragon prefab at tracked image position with offset

```csharp
// Dragon instantiation on image detection
dragon = Instantiate(dragonPrefab, image.transform);
dragon.transform.position += prefabOffset;
```

---

## 📚 Dependencies

### Installed Packages
- **AR Foundation** - Core AR functionality
- **Joystick Pack** - UI joystick control system
- **XR Plugin Management** - XR runtime support
- **ARCore XR Plugin** - Android AR support

Check `Packages/manifest.json` for complete dependency list.

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Dragon doesn't appear | Ensure barcode image is clearly visible and well-lit; check AR Foundation permissions |
| Joystick not responding | Verify input system is configured; check canvas scaling |
| App crashes on launch | Enable ARCore support; verify Android API level compatibility |
| Poor tracking | Ensure reference image is high quality and sufficient size |
| Physics feel sluggish | Adjust `Speed` parameter in DragonController inspector |

---

## 📝 Build Backups

The project includes backup folders:
- **`Builds/DragonController_BackUpThisFolder_ButDontShipItWithYourGame/`** - Old build outputs
- **`Builds/BoyController_BackUpThisFolder_ButDontShipItWithYourGame/`** - Previous controller versions
- **`DragonController_BackUpThisFolder_ButDontShipItWithYourGame/`** - Legacy controller backup

These are for reference only and should NOT be included in production builds.

---

## 🎨 Customization

### Adjusting Dragon Speed
1. Select dragon prefab in scene or assets
2. In Inspector, find `DragonController` component
3. Modify `Speed` value (higher = faster movement)

### Changing Reference Image
1. Replace `Barcode.jpeg` with your own image
2. Update `ReferenceImageLibrary.asset` in AR Foundation
3. Rebuild and redeploy APK

### Adding New Dragons
1. Duplicate dragon prefab
2. Adjust prefab offset in `PrefabCreator.cs`
3. Modify color or appearance in prefab

---

## 📦 Installation & Setup

### For End Users (Android)
1. Transfer `DragonController.apk` to your Android device
2. Go to Settings > Security > Enable "Unknown Sources"
3. Open file manager and tap the APK to install
4. Grant permissions when prompted
5. Launch "Dragon Flying AR" from app drawer

### For Developers
1. Clone or download this project
2. Open `ARImageTracking/ARImageTracking/` in Unity 2021.3.1f1
3. Follow the "Building & Deployment" section above

---

## 🎓 Learning Resources

- **AR Foundation Documentation**: https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@latest
- **Unity Physics Tutorial**: https://docs.unity3d.com/Manual/RigidbodiesOverview.html
- **Android Development**: https://developer.android.com/guide

---

## 📄 License

This project is part of an academic course in Genova. See project documentation for licensing details.

---

## ✨ Features Implemented

- ✅ AR image tracking with reference library
- ✅ Real-time dragon instantiation
- ✅ Physics-based joystick movement
- ✅ Auto-rotation based on direction
- ✅ Android APK compilation
- ✅ Multi-dragon support (FourEvilDragonsHP)
- ✅ Professional AR game architecture

---

## 📧 Project Information

**Project Name**: Dragon Flying AR Game  
**Engine**: Unity 2021.3.1f1  
**Platform**: Android (ARM64, ARM32)  
**Build**: DragonController.apk  
**Status**: Complete & Playable

---

## 🎬 Quick Start Video

**Watch the video demonstration** to see how the game works in real gameplay on an Android device:
- Click the `[▶️ CLICK HERE TO PLAY VIDEO]` link in the Video Demonstration section above
- Or download `Dragon_Video.mp4` and play locally with your video player
- The video shows all features: AR tracking, dragon spawning, and joystick controls

---

## 📋 Checklist for Running the Project

- [ ] Download `DragonController.apk`
- [ ] Prepare barcode reference image (print `Barcode.jpeg`)
- [ ] Enable "Unknown Sources" in Android settings
- [ ] Install APK on compatible Android device
- [ ] Grant camera permissions on first launch
- [ ] Point camera at barcode to spawn dragon
- [ ] Use on-screen joystick to control dragon
- [ ] Enjoy your AR Dragon experience!

---

**Last Updated**: April 2026  
**Unity Version**: 2021.3.1f1 LTS  
**Status**: Production Ready ✅

---

*For detailed implementation specifics, camera setup, and technical architecture, refer to [Dragon_Report.pdf](./Dragon_Report.pdf)*
