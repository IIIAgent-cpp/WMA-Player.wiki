Welcome to the WMA-Player wiki!
WMA Player is a minimal, single-file C++ desktop audio player for Windows. It uses raw Win32 APIs, custom GDI rendering, and the Windows Media Control Interface (MCI) to handle audio playback without relying on external GUI frameworks.

Features

No external dependencies: Built entirely using the Windows API and system multimedia facilities.

Custom UI: Uses GDI shapes and text to draw a dark-themed interface instead of relying on standard Windows controls.

Format support: Plays .wma, .mp3, and .wav files.

Flicker-free rendering: Uses off-screen double buffering so the interface updates smoothly when redrawing.

Interactive seek bar: Click and drag to scrub through audio tracks.

OS integration: Automatically requests the immersive dark mode title bar on Windows 10 (20H1+) and Windows 11.

Building the Project

Since the project is contained within a single .cpp file, compilation is straightforward and does not require a complex build system. The project supports both MSVC and MinGW-w64 environments.

Prerequisites

Windows operating system.

A C++ compiler: Either Visual Studio (MSVC) with the "Desktop development with C++" workload, or a MinGW-w64 distribution (such as W64Devkit).

Option 1: Microsoft Visual C++ (MSVC)

Open the Developer Command Prompt for VS, navigate to the directory containing Source-code.cpp, and run the following command:



DOS

cl /EHsc /permissive- Source-code.cpp /link /SUBSYSTEM:WINDOWS


/EHsc: Enables standard C++ exception handling.

/permissive-: Enforces strict standard compliance.

/link /SUBSYSTEM:WINDOWS: Tells the linker this is a GUI application, which prevents the console window from appearing when you run the executable.

Option 2: MinGW-w64 / W64Devkit (GCC)

Open your terminal, navigate to the directory containing Source-code.cpp, and run the following command:



Bash

g++ Source-code.cpp -O2 -mwindows -o WMAPlayer.exe -luser32 -lgdi32 -lcomdlg32 -lwinmm -ldwmapi


-O2: Applies standard compiler optimizations.

-mwindows: Tells the compiler to build a Windows GUI application, ensuring the command-line console does not launch alongside the app.

-l...: Explicitly links the required Windows system libraries. While the source code contains #pragma comment(lib, ...) directives, passing the flags explicitly ensures compatibility across all MinGW-w64 distributions.

Architecture and Tech Stack

1. Audio Engine (MCI)

The player handles playback using the Media Control Interface (MCI) via mciSendStringW. Instead of linking against audio decoding libraries, the application sends text-based commands to the OS to manage the audio stream. For example:



open "file.wma" alias music

play music

pause music

status music position

2. Rendering (GDI)

All visual elements are drawn manually in the OnPaint function.



Double buffering: The application creates a memory Device Context (CreateCompatibleDC) and an off-screen bitmap. All shapes, text, and background colors are drawn to this hidden canvas first. Once the frame is complete, BitBlt copies it to the visible window in a single operation, preventing UI flicker.

UI components: The layout, album art placeholders, and icons are drawn using basic GDI primitives like RoundRect, Ellipse, and Polygon.

3. Event Loop and State

The WindowProc function handles all application events.



Timer: A 100 ms Windows message timer (WM_TIMER) polls the MCI API to update the current playback position and redraw the progress bar.

Hit-testing: Since there are no standard window buttons, mouse clicks (WM_LBUTTONDOWN) are processed by comparing their X and Y coordinates against hardcoded bounds (stored in the ui namespace) to determine if the user clicked a control or the seek bar.

Code Structure

If you are modifying the source code, here is a quick overview of how the logic is organized:

Component

Description

namespace ui

Hardcoded layout metrics, including widths, heights, hit-test boundaries, and center coordinates.

Global State

Stores fileName, isPlaying, positionMs, durationMs, and handles for fonts.

Mci()

Helper wrapper for mciSendStringW that handles error logging and string formatting.

OpenAudioFile()

Opens the standard Windows file dialog, loads the selected file via MCI, and resets the playback state.

OnTimer()

Polling mechanism that checks if the track has ended and updates the playback position.

OnPaint()

The core rendering loop. Sets up the off-screen DC, draws the UI elements, and copies the result to the screen.

WindowProc()

The main message router. Handles mouse clicks, dragging logic, timer triggers, and window painting requests.

WinMain()

The application entry point. Registers the window class, applies the dark title bar, creates the window, and starts the message loop.

Contributing

If you'd like to contribute, fork the repository and submit your changes. For questions, suggestions, or collaboration, contact @IIIAgent on Discord.  
