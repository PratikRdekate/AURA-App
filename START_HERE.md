# AURA phone prototype — start here

This package contains:
- `android/`: Android Studio project for the AURA phone app.
- `backend/`: cloud-AI gateway that runs on your Windows PC and performs the currently supported PC actions.

## What this prototype can do
- Chat with the cloud AI through your PC backend.
- Use phone push-to-talk speech recognition and spoken replies.
- Ask the PC backend to launch the currently allow-listed Windows apps: Notepad, Calculator, Paint, File Explorer and Chrome.

## What it cannot do yet
- It is not an APK. Open `android/` in Android Studio and build an APK (instructions in `android/README.md`).
- It does not yet support always-on “Hey Aura” wake-word listening.
- It does not yet control arbitrary apps or perform video editing.
- The PC must be on and running the backend; phone and PC must be on the same trusted Wi-Fi network.

Read `android/README.md` and `backend/README.md` for setup.
