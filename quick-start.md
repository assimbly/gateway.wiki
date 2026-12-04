# Quick start

Get **Assimbly Gateway 6** running in two minutes — **no Java installation and no terminal commands required** — then run your first Flow inside the Gateway itself.

---

## 1. Download and start

Go to the [latest release of Assimbly Gateway](https://github.com/assimbly/gateway/releases/tag/6.1.0.Beta) and download the bundle for your computer:

### On Windows

1. Download **`assimbly-gateway-[version]-windows-x64.zip`**.
2. Right-click the downloaded `.zip` file and click **Extract All…**, then open the extracted **`Assimbly`** folder.
3. Double-click **`Assimbly`** (Assimbly.exe).
   > *If Windows shows "Windows protected your PC"*: click **More info**, then click **Run anyway**.

### On Mac

The Mac bundle needs a Mac with **Apple Silicon** (M1 or newer: Apple menu → **About This Mac** shows *Chip: Apple M…*). On an Intel Mac, use [Docker or Java](#alternative-run-with-docker-or-java) below.

1. Download **`assimbly-gateway-[version]-mac-aarch64.tar.gz`**.
2. Double-click the downloaded `.tar.gz` file in Finder to unpack it (Safari may have done this already).
3. Drag the **`Assimbly`** folder to your **Applications** folder, then open it there.
   *(Starting it from Downloads works too, but then macOS first asks whether Terminal may access your Downloads folder: click **Allow**.)*
4. Double-click **`Start Assimbly.command`** (Finder may show it as **`Start Assimbly`**).
5. **The first time, macOS blocks it** with *"Start Assimbly.command" Not Opened*, because Assimbly is not notarized by Apple. Allow it once:
   1. Click **Done**.
   2. Open the Apple menu → **System Settings** → **Privacy & Security** and scroll down to **Security**. It says *"Start Assimbly.command" was blocked to protect your Mac*.
   3. Click **Open Anyway**, confirm with your password or Touch ID, and click **Open Anyway** again if asked.

   From then on, a double-click starts Assimbly right away.
   > *On macOS 14 (Sonoma) or older*: **right-click** (or Control-click) **`Start Assimbly.command`**, click **Open**, and click **Open** again.
   >
   > *Prefer one Terminal command over these steps?* See [Mac keeps blocking Assimbly](#troubleshooting).

A Terminal window opens and says Assimbly is starting. You can close it: Assimbly keeps running.

### What happens next?

1. A message **Assimbly is starting** appears, and the Assimbly icon appears in the taskbar tray (Windows, bottom right; it may be behind the **^** arrow) or in the menu bar (Mac, top right).
2. After about 10 seconds, the message **Assimbly is running** appears and your web browser opens **[http://localhost:8080](http://localhost:8080)**.
3. To stop Assimbly, click its icon and choose **Stop Assimbly**.

---

### Alternative: Run with Docker or Java

<details>
<summary><strong>Run with Docker</strong></summary>

```bash
docker run -p 8080:8088 -p 9001:9001 -v assimbly-data:/data assimbly/gateway-full
```

Open **[http://localhost:8080](http://localhost:8080)**. Port `9001` serves the REST APIs you create, and the `assimbly-data` volume keeps your Flows when the container is replaced. The Gateway in the container only sees folders you mount into it, for example `-v <your folder>/messages:/messages`.
</details>

<details>
<summary><strong>Run the JAR with Java 25</strong></summary>

If you already have **Java 25** (or newer) installed (check with `java -version`, or install from [Adoptium](https://adoptium.net/)), download `gateway-[version].jar` from [Releases](https://github.com/assimbly/gateway/releases/latest) and run:

```bash
java -jar gateway-[version].jar
```

Once started, your browser opens **[http://localhost:8080](http://localhost:8080)** automatically.
</details>

---

## 2. Sign in

1. At **[http://localhost:8080](http://localhost:8080)**, sign in with:
   * **Username**: `admin`
   * **Password**: `admin`
2. Because everyone knows that default password, the Gateway immediately asks you to choose your own:
   * Type `admin` as the **Current password**
   * Type your **New password** twice and click **Save**

After that you land on **Flows → Manage**.

---

## 3. Run your first Flow (in the Gateway)

Click **Tutorials** in the menu. A panel opens next to the page:

![The Tutorials panel in the Gateway](https://raw.githubusercontent.com/assimbly/documentation/master/tutorials/v6/tutorials-panel.png)

Click **Quick start** to follow these 4 quick steps right inside the Gateway:

1. **Open *ExampleFlow***: On **Flows → Manage**, click ***ExampleFlow***. It has a **Source** (sends one message when started) and a **Sink** (writes it to the log).
2. **Start it**: Click **Test** at the top of the editor, then click **▶** (**Start**). A **1** appears on both Steps.
3. **See the message**: Click the **Log** tab at the bottom. You see `Example flow running`.
4. **Stop it**: Click **■** (**Stop**).

Each interactive tutorial shows one step at a time, right next to the screen it's about:

* **Show me** points at the exact button or field the step talks about.
* A step ticks itself off automatically once the Gateway sees you've done it.
* Does a tutorial need a Flow you don't have yet? The panel offers to add it with one click.

---

## 4. Next tutorials

Continue with the tutorials inside the Gateway (Tutorials can be opened on the left bottom of the sidebar).

---

## Troubleshooting

| Problem | What to do |
|---------|------------|
| **Windows shows "Windows protected your PC"** | Click **More info**, then click **Run anyway**. |
| **Mac says "Start Assimbly.command" Not Opened, or that it is from an unidentified developer** | Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to *"Start Assimbly.command" was blocked*. The button shows for about an hour after you tried to open the file, so double-click it again first if you don't see it. On macOS 14 or older: right-click the file and click **Open**. |
| **Mac keeps blocking Assimbly** | Remove the "downloaded from the internet" mark from the whole folder: open **Terminal**, type `xattr -dr com.apple.quarantine ` (with a space at the end), drag the `Assimbly` folder onto the Terminal window and press Return. Then double-click **`Start Assimbly.command`** again. |
| **Mac asks whether Terminal may access files in your Downloads folder** | Click **Allow**, or move the `Assimbly` folder to **Applications** first. |
| **Mac asks whether "java" may accept incoming network connections** | Click **Allow** if other computers need to reach Assimbly. On this Mac it works either way. |
| **Terminal says "Assimbly stopped right after it started"** | macOS did not let the bundled Java run. Use the Terminal command from *Mac keeps blocking Assimbly* and start again. Still stuck? [Open an issue](https://github.com/assimbly/gateway/issues) with the exit code. |
| **Terminal says the bundle needs a Mac with Apple Silicon** | Your Mac has an Intel chip. Run Assimbly with [Docker or Java 25](#alternative-run-with-docker-or-java) instead. |
| **The browser page doesn't load** | Wait 10–15 seconds, until the Assimbly icon says *Assimbly is running*, then click the icon and choose **Open Assimbly**. |
| **Port 8080 is already in use by another program** | Nothing to do: Assimbly takes the next free port (8081, 8082, …) and opens the browser there. |
| **Assimbly doesn't start** | Click the Assimbly icon and choose **Open logs folder**, or open the `.assimbly/logs` folder in your home folder, and look at the latest log. |

Stuck? [Open an issue](https://github.com/assimbly/gateway/issues).
