
# Tobii Accessibility Bridge

This application is a local C#/.NET tool that reads gaze data from a **Tobii Eye Tracker** and publishes it via **WebSocket** at `ws://127.0.0.1:8765`. It enables accessibility testing and integration for applications that can consume gaze data.

## What does it do?

- Connects to a Tobii Eye Tracker device
- Reads real-time gaze data
- Publishes gaze data over a WebSocket server for other applications to use

## Hardware Required

- **Tobii Eye Tracker 5** (tested)
- **Tobii Eye Tracker 4C**
- Other Tobii devices compatible with the Tobii.Interaction API

## Steps to Test Accessibility

1. **Connect Hardware**
   - Plug your Tobii Eye Tracker into a USB port.

2. **Install Software**
   - Download and install **Tobii Experience** or **Tobii Game Hub** from the official Tobii site.
   - Calibrate your device using the Tobii software.

3. **Verify Tobii Services**
   - Make sure Tobii services are running. You can check this in PowerShell:
   
   ```powershell
     Get-Process | Where-Object {$_.ProcessName -like "*tobii*"}
   ```

   - You should see processes like `Tobii.EyeX.Engine`, `Tobii.Service`, etc.

4. **Install .NET Framework**
   - Ensure **.NET Framework 4.8** is installed (required to run the app).

5. **Build the Application**
   - Open a terminal in the project folder and run:
   
   ```powershell
     dotnet restore
     dotnet build     
     ```

6. **Copy Tobii DLLs**
   - Copy the required Tobii DLLs from the Tobii installation folder to the application's output directory:
   
   ```powershell
      cd TobiiAccessibility
      Copy-Item "C:\Program Files\Tobii\Tobii EyeX\*.dll" ".\bin\Debug\net48\" -Force
     ```

7. **Run the Application**
   - Start the bridge using:
   
   ```powershell
     dotnet run -c Debug -- --host 127.0.0.1 --port 8765
   ```

8. **Test Accessibility**
   - Use a client application or browser to connect to the WebSocket server and receive gaze data for accessibility testing.

---

- Number of gaze points processed
- Valid vs invalid points
- Number of connected WebSocket clients
- Tobii connection status

Example output:

```text
[bridge] Starting WebSocket server at ws://127.0.0.1:8765
[bridge] Tobii eye tracker connected successfully.
[bridge] Streaming gaze data. Logs will appear every 5 seconds.
[bridge] Stats: 300 total points | 285 valid | 15 invalid | 1 clients connected
[bridge] Gaze: (1024.3, 768.7) | Clients: 1
```

### Stopping the Application

- While the application is running in the terminal, press `Ctrl+C`
- The application will gracefully shut down and clean up resources