# dotlyOS

A lightweight ChromeOS simulation built with HTML/CSS/JavaScript. Experience a desktop environment with windowing capabilities, app launcher, and interactive applications.

## 🚀 Boot Sequence

When you launch DotlyOS, you'll experience an authentic boot sequence:

### Boot Terminal
- Displays simulated boot messages and system initialization
- Shows hardware detection, memory information, and device initialization
- **Press ESC** to enter interactive terminal mode (optional)
- **Press Ctrl+C** to access the hardware selection menu

### Hardware Selection Menu
After pressing Ctrl+C at the boot screen, you can:
- Use **↑↓ Arrow Keys** to navigate through hardware options:
  - Hard Drive 1 (Samsung 970 EVO - 512GB)
  - **BIOS Settings** (System Configuration)
  - Hard Drive 2 (WD Blue - 1TB)
  - Network Boot (PXE Boot Enabled)
- Press **Enter** to select
- Press **Esc** to cancel and return to boot terminal

### BIOS Settings
Selecting the 2nd option (BIOS Settings) will show you:
- **Main Information**: System time, date, CPU, memory, storage devices
- **Hardware Status**: Temperature, voltage, fan speed, power status
- **Boot Configuration**: Boot mode, secure boot status, and system health checks
- **System Information**: Complete hardware and firmware details

### System Boot Flow
```
DotlyOS Boot Sequence
    ↓
Boot Terminal (auto-scroll boot messages)
    ↓
[ESC: Optional terminal entry]  [Ctrl+C: Hardware menu]
    ↓
[Skip or use terminal commands]  [Or access hardware menu]
    ↓
Hardware Selection Menu
    ↓
Select BIOS Settings (2nd option)
    ↓
BIOS Interface Display
    ↓
Click "Continue to OS" or [Esc]
    ↓
Setup Wizard (New Users) → Lock Screen → Desktop
```

## ✨ New Features: First-Time Setup Experience

### DotlyOS Setup Wizard
**For New Users:**
When you launch DotlyOS for the first time, you'll be guided through a 4-step setup process:

1. **Welcome Screen** - Introduction to DotlyOS features
2. **Account Creation** - Create your DotlyOS account with:
   - Username (3-30 characters)
   - Email address (for recovery)
   - Full name (optional)
3. **Admin Password** - Secure your system with:
   - Strong password requirements (8+ chars, uppercase, lowercase, numbers)
   - Real-time password strength indicator
   - Password confirmation
4. **Confirmation** - Review your setup and enter the OS

**For Returning Users:**
Your saved credentials and settings will be remembered. Access account information in Settings > Account Information.

### Account Security
- Admin password is required for sensitive operations
- Account information stored securely in browser localStorage
- Logout option available in Settings to reset the OS

### Lock Screen
After setup, DotlyOS displays a beautiful lock screen that requires your admin password to unlock:
- **Real-time clock and date display**
- **Battery status widget**
- **Password authentication**
- **Dark theme with glassmorphic design**
- **Press Enter or click Unlock to access the desktop**

## ✨ Features

### Core System
- **Desktop Environment**: Drag-and-drop windows, resizable windows, app launcher
- **Shelf**: Quick access to frequently used apps
- **System Tray**: Time display with quick settings panel
- **Settings**: Customizable wallpapers, clock format, greeting style, and system toggles
- **Storage**: Local data persistence using browser localStorage

### Applications

#### Productivity
- **Files**: File management with import/export capabilities
  - **/Home** - Your personal files directory
  - **/System** - Read-only system files and configuration
    - System boot logs
    - Configuration files
    - Kernel and driver information
    - Service manifests
    - OS version information
- **Todo List**: Task management with completion tracking
- **Calendar**: Monthly calendar view with date navigation
- **Docs**: Document editor placeholder

#### Entertainment & Tools
- **Chrome Browser**: Web browsing with URL navigation and multiple tabs
- **Music Player**: Audio player with playlist management (simulation)
- **Calculator**: Full-featured calculator with basic operations
- **Terminal**: Command-line interface with basic commands (help, date, whoami, weather, about)

#### System
- **App Store**: Discover and manage applications
- **Settings**: System configuration and customization
- **Camera**: Camera app placeholder

## 🎮 How to Use

### First Time Setup
1. Visit the DotlyOS page in your browser
2. You'll automatically be redirected to the setup wizard
3. Follow the 4-step process to create your account
4. Complete setup to enter the desktop

### Using the OS
1. **Open the Launcher**: Click the grid icon (⋮) in the shelf to view all apps
2. **Search Apps**: Use the search bar to find apps quickly
3. **Pin Apps**: Click "Pin" to add frequently used apps to the launcher
4. **Open Apps**: Click "Open" or use shelf buttons to launch applications
5. **Manage Windows**: Drag the title bar to move, use the resize handle for sizing
6. **Close Windows**: Click the red traffic light in the window title bar
7. **Account Settings**: Open Settings to view your account information and logout

### Account Management
- **View Account**: Settings app > Account Information section
- **Logout**: Click the logout button to reset and return to setup
- **Password**: Your admin password is stored securely (cannot be recovered if forgotten)

## 🚀 Quick Keyboard Tips

### Boot Sequence
- **ESC**: Enter interactive terminal mode during boot
- **Ctrl+C**: Open hardware selection menu
- **↑↓ Arrow Keys**: Navigate hardware menu options
- **Enter**: Select hardware option
- **Esc**: Cancel hardware selection

### General
- **Enter** in Terminal: Execute commands
- **Enter** in Todo: Add new tasks
- **Esc** in Launcher: Close launcher

## 📱 Window Controls

- **Red Button (●)**: Close window
- **Yellow Button (●)**: Minimize/restore window
- **Green Button (●)**: Toggle maximize
- **Resize Handle**: Bottom-right corner to resize

## 💾 Data Persistence

All user data is stored locally in your browser:
- Pinned apps
- Todo items  
- Files
- Settings & preferences

## 🎨 Customization

Available in Settings app:
- 8 different wallpapers
- 24-hour or 12-hour clock format
- Optional greeting message
- Wi-Fi, Bluetooth, and other quick toggles

## 🛠️ Technologies

- HTML5
- CSS3 (with backdrop filters and gradients)
- Vanilla JavaScript (no dependencies)
- Emojis for icons (via Twemoji CDN)

## 📦 App Additions

**Latest Updates (Enhanced OS):**
- ✅ Calculator with full arithmetic operations
- ✅ Terminal with command simulation
- ✅ Todo List with persistent storage
- ✅ Music Player with playlist controls
- ✅ Calendar with month navigation
- ✅ Expanded shelf with new quick-access apps

Enjoy your DotlyOS experience! 🎉