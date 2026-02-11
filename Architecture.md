# Architecture & Kernel 🏗️

GhostPaper OS uses a state-machine architecture to manage the transition between different modules while maintaining high performance on E-Ink.

## 🔄 State Machine (`AppState`)
The system kernel in `main.cpp` tracks the current state:
- `STATE_DASHBOARD`: The main system hub.
- `STATE_LIBRARY`: The bookshelf view.
- `STATE_READING`: The active reading engine.
- `STATE_GHOSTDROP`: Active WiFi transfer mode.
- `STATE_PRIVACY`: Locked state requiring PIN.

## 🎨 Graphics Engine
Because E-Ink displays are typically landscape by default, GhostPaper uses a custom **Rotation Wrapper** in `graphics.cpp`.
- **Coordinate Mapping**: Logic portrait (540x960) is mapped to physical landscape (960x540).
- **Physical Wash**: To prevent "ghosting" (lingering pixels), the OS performs a "Physical Wash" by pushing high-frequency black/white pixels before drawing complex UI elements.
- **Grayscale Buffering**: The OS utilizes the 8MB of PSRAM to store high-resolution 4-bit grayscale buffers.

## 🔋 Power Management
- **5-Minute Auto-Lock**: The system enters a low-power lock state after 5 minutes of inactivity.
- **Deep Sleep**: Long-term inactivity triggers ESP32 Deep Sleep, waking up only on a hardware button press (IO21).
- **RTC Wakeup**: Future versions will support scheduled wakeups for dashboard updates.