# Start the Invoice Application

Copy and paste this entire block into **Windows PowerShell**:

```powershell
Start-Process wt.exe -ArgumentList "wsl.exe -d Ubuntu --cd /home/e015293/projects/invoice-demo bash -lc './mvnw spring-boot:run'"

$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
& $adb reverse tcp:8080 tcp:8080

Set-Location "$env:USERPROFILE\source\repos\invoice_mobile"
flutter run -d emulator-5554


Requirements
Android Studio must be installed.
The Pixel 7 emulator must be running.
PostgreSQL must be running in WSL.
Spring Boot starts on port 8080.

Flutter hot commands
r = Hot reload
R = Hot restart
q = Quit

Backend test

Open another PowerShell window:
curl.exe -i -u admin:admin http://localhost:8080/api/invoices
Expected response:
HTTP/1.1 200

Important

The Flutter app uses:
const baseUrl = 'http://10.0.2.2:8080';

If the emulator was restarted, run this again before starting Flutter:

$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
& $adb reverse tcp:8080 tcp:8080