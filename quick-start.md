# Quick start

Get **Assimbly Gateway 6** running in two minutes — **no Java installation and no terminal commands required** — then run your first Flow inside the Gateway itself.

---

## 1. Download and start

Go to the [latest beta release of Assimbly Gateway](https://github.com/assimbly/gateway/releases/tag/6.0.0Beta2) and download the bundle for your computer:

### On Windows

1. Download **`assimbly-gateway-[version]-windows-x64.zip`**.
2. Right-click the downloaded `.zip` file and click **Extract All…**, then open the extracted **`Assimbly`** folder.
3. Double-click **`Assimbly`** (or **`Start Assimbly.bat`**).
   > *If Windows shows "Windows protected your PC"*: click **More info**, then click **Run anyway**.

### On Mac

1. Download **`assimbly-gateway-[version]-mac-aarch64.tar.gz`**.
2. Double-click the downloaded `.tar.gz` file in Finder to unpack it, then open the **`Assimbly`** folder.
3. Double-click **`Start Assimbly.command`**.
   > *If Mac says the file is from an unidentified developer*: **right-click** (or Control-click) **`Start Assimbly.command`**, click **Open**, and click **Open** again.

### What happens next?

1. A terminal window opens and starts Assimbly.
2. After about 10 seconds, your web browser opens automatically to **[http://localhost:8080](http://localhost:8080)**.

> **Important:** Keep the terminal window open while you use Assimbly (you can minimize it). When you want to stop Assimbly, simply close that terminal window or press `Ctrl+C`.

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

Continue with the tutorials inside the Gateway (or read them on the Wiki):

| Tutorial | You learn to |
|----------|--------------|
| **Quick start** | Start a Flow and read its log |
| [1. Your first Flow](https://github.com/assimbly/gateway/wiki/tutorial6-your-first-flow) | Build a Flow from scratch |
| [2. Debugging a Flow](https://github.com/assimbly/gateway/wiki/tutorial6-debugging-a-flow) | Find out why a Flow fails and fix it |
| [3. Calling a REST API](https://github.com/assimbly/gateway/wiki/tutorial6-calling-a-rest-api) | Call a REST API on a schedule |
| [4. Creating a REST API](https://github.com/assimbly/gateway/wiki/tutorial6-creating-a-rest-api) | Create a REST API others can call |
| [5. Manage the broker](https://github.com/assimbly/gateway/wiki/tutorial6-create-a-new-broker) | Put a message on a queue and read it back |

More tutorials are on the [Tutorials](https://github.com/assimbly/gateway/wiki/tutorials) page.

---

## Troubleshooting

| Problem | What to do |
|---------|------------|
| **Windows shows "Windows protected your PC"** | Click **More info**, then click **Run anyway**. |
| **Mac says "cannot be opened because it is from an unidentified developer"** | Right-click (or Control-click) **`Start Assimbly.command`** and click **Open**, then confirm **Open**. |
| **The browser page doesn't load** | Wait 10–15 seconds until the terminal window prints `Assimbly is running!`, then refresh **[http://localhost:8080](http://localhost:8080)**. Make sure the terminal window is still open. |
| **Port 8080 is already in use** | Pick another port: `Start Assimbly.bat --server.port=8888` (Windows), `./Start\ Assimbly.command --server.port=8888` (Mac), or `java -Dserver.port=8888 -jar gateway-[version].jar`. |

Stuck? [Open an issue](https://github.com/assimbly/gateway/issues).
