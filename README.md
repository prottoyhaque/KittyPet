# Kitty – Android overlay pet

1. Install Android Studio (free), choose **Open** and select this `KittyPet` folder. Let Gradle sync.
2. Plug in your phone (USB debugging on) and press **Run**, or use **Build > Build APK(s)** and copy
   `app/build/outputs/apk/debug/app-debug.apk` to the phone to install it.
3. Open the Kitty app: allow "Display over other apps", then press "Let kitty out".

Controls: tap = play / hop, double-tap = double jump, drag = pick up and put down.
"Call" (notification button or in-app button), then touch the screen: kitty runs to your finger and follows it.
"Nap" sends kitty to sleep on the bottom edge. "Stop" puts it away.

Frames live in app/src/main/assets/frames (cut from your sprite sheet); behaviour is in PetController.kt.
