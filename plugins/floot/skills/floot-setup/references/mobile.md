# The Android and iPhone tools (optional)

Offer this only once the app has run on the web. Most of it is the buyer's: large installers with their own setup screens and licences.

## Android, on any platform

On Linux, Android needs an x64 computer: Google makes Android Studio, the emulator and the SDK tools for Linux on x64 only. When `uname -m` prints `aarch64`, tell the buyer so, say the way to Android is a Mac, a Windows PC or an x64 Linux computer, and offer nothing to install; `floot run android` says the same.

1. **Android Studio**, a hand-off: install it from https://developer.android.com/studio, open it, and take the **Standard** setup, accepting its licences there. It downloads the SDK and creates a virtual phone. On Linux it is a `.tar.gz` with no installer: the buyer extracts it into their home folder and starts `android-studio/bin/studio.sh`.
2. **The NDK**, a hand-off: in Android Studio, **Settings > Languages & Frameworks > Android SDK > SDK Tools**, tick **Show Package Details**, and under **NDK (Side by side)** tick version `28.2.13676358`, then **Apply**. Flutter's Android build needs that exact version, and the newer `android` command-line tool breaks the Gradle plugin's own download of it.
3. **Licences:** the Standard setup installs no `sdkmanager`, so `flutter doctor --android-licenses` fails; the licences the buyer accepted in Android Studio are the ones that count. Leave both licence routes to them.
4. **On Windows**, the emulator needs **Windows Hypervisor Platform**: a hand-off in **Turn Windows features on or off** (tick it, then restart, which ends the session).
5. Check: `floot requirements check --json` gives the `android-sdk` row `ok` (floot 1.1.0 and later), and `flutter doctor` (through FVM: `~/fvm/default/bin/flutter doctor`) shows the Android toolchain with its licences.
6. Run: `floot run android`, in the background on macOS and Linux, as a hand-off in the buyer's PowerShell on Windows. It uses a phone plugged in over USB with USB debugging allowed, else an open emulator, else it starts the virtual phone and waits for it to boot. A first boot can take longer than floot's five minutes, above all in a VM; running it again finds the emulator up.
7. **An emulator that closes as the app starts:** `floot run android` says the emulator closed and exits `69`. In a VM with no graphics card, the default renderer (Lavapipe) crashes there, with `exit 132` at the end of the emulator's own log (`emulator -avd <name> -verbose`, where `<name>` is what `emulator -list-avds` prints, not the `.avd` folder's name). Set `hw.gpu.mode=swiftshader` in the virtual phone's `~/.android/avd/<folder>.avd/config.ini` (`swiftshader_indirect` is not a mode the current emulator takes) and run again; tell the buyer the emulator stays slow there, since the processor draws it.

## iPhone simulator, on macOS

1. **Xcode**, a hand-off: install it from the App Store (it needs the buyer's Apple ID and is a large download), open it once, and accept its licence and install the components it offers, including the iOS simulator.
2. Check: `xcrun simctl list devices available` lists an iPhone.
3. Run: `floot run ios` in the background. From Xcode 27 the simulator opens in DeviceHub instead of the old Simulator app.
