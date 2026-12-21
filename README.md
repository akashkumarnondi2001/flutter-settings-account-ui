# 📱 Flutter Settings & Account Profile UI

A clean, minimalist **2-screen mobile UI** built with **Flutter** and **Dart**, showcasing modern **Settings** and **Account Profile Editing** interfaces with custom color-coded icon badges, interactive toggles, and form controls.
1
---

### ✨ Screens & UI Components

1. **Settings Screen:**
   * **Account Card:** Displays user avatar, display name, subtitle, and quick navigation button (`>`) to the Account editor.
   * **Preference Controls:** Categorized rows with pastel circular icon badges for **Language**, **Notifications**, **Dark Mode** (with a live interactive `Switch`), and **Help**.
2. **Account Profile Screen:**
   * **Profile Photo Upload:** Centered avatar placeholder with an interactive **Upload Image** action trigger.
   * **User Details Form:** Clean underline text fields for **Name**, **Age**, and **Email**, paired with custom circular **Gender** selection buttons (Male / Female) and a top-right save confirmation button (`✓`).

---

### 🛠️ Tech Stack

* **Framework:** Flutter (Material Design)
* **Language:** Dart
* **UI Widgets:** `Scaffold`, `ListView` / `Column`, `Switch`, `TextField`, custom circular `Container` icon badges, and multi-screen `Navigator` routing

---

### 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd flutter-settings-account-ui
   ```
2. **Fetch Flutter packages:**
   ```bash
   flutter pub get
   ```
3. **Run the app on an emulator or connected device:**
   ```bash
   flutter run
   ```
