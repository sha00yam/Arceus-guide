# User Manual

## 1. Introduction
- Uses an RDP session with a new user account to reduce exam detection chances to 60%.
- Relies on [rdpwrap](https://github.com/asmtron/rdpwrap) for RDP functionality.

## 2. Important: Disable Antivirus
- **Requirement:** You must completely turn off your antivirus.
- **Why:** Antivirus blocks custom DLLs needed for RDP. If blocked, exams will not start.

## 3. Installation
1. Extract the `arceus` `.7z` file.
2. Run the `.exe` file.
> *Note:* The first run takes longer as it extracts temporary files for the Arceus browser. Do not close it.
3. **Login:** Enter your access key in the popup window.  
   ![Key Window](images/key_window.png)

### RDP Setup (Required)
You must set up RDP on your first use. RDP will not work until this is completed.
1. Go to the **Arceus +** tab and enter a username in the Username field.
   > **Note:** Do NOT use your existing Windows user account name. This process will create a completely new user account for the exam.
2. Click the **Setup this PC** button.
3. Hide the application using the shortcut (`Right Alt + M`).
4. An RDP Setup Installer will open on your screen.
5. Click **Next** and wait for the complete setup to finish.
6. Once the installation is finished, press `Right Alt + M` to show the application again.
   > *Video Reference:* You can watch [this setup video](https://drive.google.com/file/d/1iVWg9XUPQz_ynf6veRvod4XjiHLfUBJ2/view?usp=drivesdk) to see how the RDP setup works (Note: This is an older video, but useful for reference).
7. **Use RDP:** Take all exams inside the RDP environment to drop detection chances to 0%.
8. **Bypass Exam Browsers:** Go to the **Arceus +** tab and turn ON the toggle for your specific exam browser. *(Not needed for standard browsers like Chrome).*
   
   ![Arceus Plus Tab](images/arceus_plus.png)

## ⌨️ Master the Shortcuts
It is highly recommended to learn the keyboard shortcuts to quickly hide/show the application and take screenshots. You can find these in the **Arceus Core** tab or inside the **Arceus Browser** Settings (⚙️).

| Shortcut | Action | Description |
| :--- | :--- | :--- |
| `Right Alt + M` | **Show / Hide Browser** | Instantly hide or show the Arceus application. |
| `Right Alt + N` | **Capture Screenshot** | Silently captures the screen and saves it to the gallery. |
| `Right Alt + L` | **Type Clipboard Text** | Auto-types your clipboard text into the RDP session. |
| `Right Alt + J` | **Pause / Resume** | Pauses or resumes the auto-typing process. |
| `Right Alt + K` | **Stop & Clear Typing** | Stops the typing completely and clears pending text. |

## 5. Getting Started (How to Cheat)
Follow these exact steps to set up the environment and start your exam securely:

1. **Turn off Antivirus:** Ensure your antivirus is completely disabled.
2. **Restart PC (Optional):** Only restart if you face any issues. Otherwise, it is not required.
3. **Run Application:** Open `arceus.exe` and log in.
4. **Arceus+ Tab:** Navigate to the **Arceus +** tab.
5. **Toggle Exam Browser:** If your exam uses a secure exam browser, toggle it ON. If using a standard browser (like Chrome), skip this step.
6. **Start Virtual Environment:** Click the **Start Virtual Environment** button.
7. **Wait for RDP:** Do not click anything! Wait until Arceus automatically hides itself and then shows itself again.
8. **Start Browser:** Once the new user account window opens and the Arceus app is visible again, go to the **Arceus Core** tab and click **Start Browser**.
9. **Wait for ChatGPT:** Wait until the Arceus browser completely loads the ChatGPT website.
10. **WARNING - No Touchpad Gestures:** Do NOT use touchpad gestures. They do not work inside RDP, and if you accidentally swipe outside of the RDP window, your exam will lose focus and you will be detected!
11. **Hide Browser:** Press `Alt + M` to hide the Arceus browser completely.
12. **Start Exam:** You can now safely start and continue your exam. 

> *Next Step:* Read the **Features** section below to fully understand how to use the Arceus browser during your exam.

## 6. Arceus Features
The application is designed to be completely invisible to proctoring software. Here is how it protects you:

1. **Smart Keyboard Hooking:** Keyboard inputs are entirely dependent on where your mouse cursor is located.
   - When your cursor is *inside* the Arceus application, all keyboard inputs are sent only to Arceus.
   - When your cursor is *outside* the Arceus application, all keyboard inputs are sent to the exam window. This ensures zero interference with your typing during the exam.
2. **Taskbar Stealth:** The Arceus application does not have a taskbar icon, a popup window, or any miniature display in your taskbar. It is completely hidden from the OS interface.
3. **Alt+Tab Invisible:** Arceus will never appear in the Windows `Alt + Tab` switching menu. 
4. **No Focus Stealing:** Arceus never steals focus from other applications. When you use Arceus, your main exam window will remain the active, focused window at all times, preventing exam software from detecting a "focus lost" event.
5. **Task Manager Hidden:** The Arceus application is completely hidden from the Windows Task Manager, making it invisible to standard process monitoring.

### Core Stealth Features
1. **Cursor Teleportation:** When your cursor enters the Arceus window from the RDP session, its exact (X, Y) coordinates are recorded. As soon as the cursor leaves the Arceus window, it automatically teleports back to those exact coordinates. This prevents exam proctors from detecting abnormal mouse movements, keeping the detection chances at 0%.
2. **Right Alt Key Security:** The `Right Alt` key completely blocks all keyboard events from reaching the RDP session while it is pressed. This allows you to safely use application shortcuts without the exam software detecting any keystrokes, ensuring a 0% chance of detection.

### 🌐 Browser Features

![Arceus Browser](images/arceus_browser.png)

| Feature | Icon / Shortcut | Description |
| :--- | :--- | :--- |
| **Secret Screenshot** | 📷 or `Right Alt + N` | Take a stealthy screenshot of your exam screen. |
| **Mute Audio** | 🔇 | Ensure complete silence by muting the entire Arceus browser. No accidental audio will bleed into your microphone. |
| **AI Auto Paste** | *Settings Toggle* | Automatically pastes any captured screenshot into the active AI chat tab (ChatGPT/Gemini). |
| **Auto-Typing** | `Right Alt + L` | Perfectly simulates human typing to transfer text from ChatGPT into your exam window. |
| **Typing Controls** | `Right Alt + J` / `K` | Full control over typing: Pause and resume (`J`), or stop and clear it entirely (`K`). |
| **Adblocker** | 🛡️ | Keep your AI chats clean and fast by preventing ads, pop-ups, and trackers. |
| **Browsing Data** | 🍪 | Instantly wipe your cookies, cache, and session data with a single click. |
| **Resizable UI** | *Settings Slider* | Completely adjustable browser window size to make it as compact or large as you need. |
