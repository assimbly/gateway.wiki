# Installation

Install **Assimbly Gateway 6** on your computer or on a server. Just want to try it? The [Quick start](https://github.com/assimbly/gateway/wiki/quick-start) is faster. Back to the [user guide](https://github.com/assimbly/gateway/wiki/user-guide#3-install-and-run).

## Option 1: Windows & Mac Bundle (No Java installation required)

The Windows and Mac bundles include their own embedded Java 25 runtime — just download, unpack, and double-click.

1. Download the bundle for your computer from [Releases](https://github.com/assimbly/gateway/releases/latest):
   * **Windows**: `assimbly-gateway-[version]-windows-x64.zip` (Right-click → **Extract All…**)
   * **Mac**: `assimbly-gateway-[version]-mac-aarch64.tar.gz` (Double-click in Finder to unpack)
2. Open the unpacked **`Assimbly`** folder and start it:
   * **Windows**: Double-click **`Assimbly`** (or **`Start Assimbly.bat`**). If Windows SmartScreen appears, click **More info → Run anyway**.
   * **Mac**: Double-click **`Start Assimbly.command`**. If macOS Gatekeeper blocks it, **right-click** **`Start Assimbly.command`** and click **Open**.
3. A terminal window opens, and after ~10 seconds your browser opens **[http://localhost:8080](http://localhost:8080)** automatically.
4. Sign in with `admin` / `admin` and choose your own password when prompted.

Keep the terminal window open while using Assimbly. Close it (or press `Ctrl+C`) to stop the Gateway.

---

## Option 2: Run the JAR (With your own Java 25)

### Requirements

| What | Version |
|------|---------|
| Java | **25** or newer, for example from [Adoptium](https://adoptium.net/). Check with `java -version`. |
| Gateway | `gateway-[version].jar` from [Releases](https://github.com/assimbly/gateway/releases/latest). |
| Browser | A current Chrome, Edge, Firefox or Safari. |

Prefer containers? Use [Docker](https://github.com/assimbly/gateway/wiki/Docker) instead.

### Start the JAR

1. Put `gateway-[version].jar` in a folder of its own.
2. Open a terminal in that folder and start it:

   ```sh
   java -jar gateway-[version].jar
   ```

3. Your browser opens **[http://localhost:8080](http://localhost:8080)** automatically once the Gateway is ready.
4. Sign in with `admin` / `admin`. The Gateway first asks you to choose your own password.

The Gateway runs as long as the terminal is open. Stop it with `Ctrl+C`.

---

## Where your data is

Everything the Gateway stores goes into a folder named `.assimbly`, in your home folder by default:

| Folder | Holds |
|--------|-------|
| `.assimbly/db` | The database: Flows, APIs, settings and users. |
| `.assimbly/security` | The generated keys and the certificate stores. Keep them with the database: without them stored secrets can't be read. |
| `.assimbly/broker` | Messages of the built-in broker. |
| `.assimbly/logs` | Daily log files. |

Use another folder with `-d`, for example `java -jar gateway-[version].jar -d=/opt/assimbly`. Back it up with `--backup`; see [Command line parameters](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters#maintenance).

## Run as a service

On a server, run the Gateway as a service so it starts with the machine and restarts after a failure.

### Linux (systemd)

1. Create a user and a folder, and put the jar there as `gateway.jar`:

   ```sh
   sudo useradd --system --home /opt/assimbly assimbly
   sudo mkdir -p /opt/assimbly && sudo cp gateway-[version].jar /opt/assimbly/gateway.jar
   sudo chown -R assimbly: /opt/assimbly
   ```

2. Create `/etc/systemd/system/assimbly.service`:

   ```ini
   [Unit]
   Description=Assimbly Gateway
   After=network.target

   [Service]
   User=assimbly
   WorkingDirectory=/opt/assimbly
   ExecStart=/usr/bin/java -jar /opt/assimbly/gateway.jar -d=/opt/assimbly
   SuccessExitStatus=143
   Restart=on-failure

   [Install]
   WantedBy=multi-user.target
   ```

3. Start it, and start it on boot:

   ```sh
   sudo systemctl daemon-reload
   sudo systemctl enable --now assimbly
   journalctl -u assimbly -f
   ```

### Windows (WinSW)

1. Download `WinSW-x64.exe` from [WinSW releases](https://github.com/winsw/winsw/releases) and put it next to the jar as `gateway.exe`. Rename the jar to `gateway.jar`.
2. Create `gateway.xml` in the same folder:

   ```xml
   <service>
     <id>assimbly-gateway</id>
     <name>Assimbly Gateway</name>
     <description>Assimbly Gateway</description>
     <!-- Or the full path, like C:\Program Files\Eclipse Adoptium\jdk-25\bin\java.exe -->
     <executable>java</executable>
     <arguments>-jar "%BASE%\gateway.jar" -d="%BASE%"</arguments>
     <startmode>Automatic</startmode>
     <log mode="roll-by-time">
       <pattern>yyyyMMdd</pattern>
     </log>
   </service>
   ```

3. In a terminal opened as administrator:

   ```bat
   gateway.exe install
   gateway.exe start
   ```

## Update to a new version

1. Stop the Gateway.
2. Back up `.assimbly`: `java -jar gateway-[version].jar --backup=<folder>`.
3. Replace the bundle or jar and start the Gateway again.

## Troubleshooting

| Problem | What to check |
|---------|---------------|
| Windows shows "Windows protected your PC" | Click **More info**, then click **Run anyway**. |
| Mac says "from an unidentified developer" | Right-click **`Start Assimbly.command`** and click **Open**. |
| `java -version` shows an older version | Use the Windows/Mac bundle (which includes Java 25), or install Java 25 and make it the first Java on your `PATH`. |
| The page doesn't load | Is the Gateway still running? Is it the right port: `8080`, or the one you chose? |
| Port already in use | Pick another one: `--server.port=8888`. |
| Can't sign in after a reinstall | The database in `.assimbly` still has the old users. Use the old password, or start clean with another `-d` folder. |

Next: choose a setup in [Deployment](https://github.com/assimbly/gateway/wiki/deployment), or set more options in [Command line parameters](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters).
