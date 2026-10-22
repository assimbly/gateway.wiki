# Quick start

Get Assimbly Gateway 6 running in a few minutes, then learn it inside the Gateway itself: the interactive tutorials walk you through each screen, one step at a time.

## 1. Prerequisites

You need **Java 25** (or newer) and a [release of the Assimbly Gateway](https://github.com/assimbly/gateway/releases): download `gateway-[version].jar`. Prefer containers? See [Run with Docker](#run-with-docker) instead.

Check your Java version:

```
java -version
```

The first line should say version `25` or higher, for example:

```
openjdk version "25" 2025-09-16 LTS
```

If it doesn't, install Java 25 from [Adoptium](https://adoptium.net/).

## 2. Start the Gateway

Open a terminal, go to the folder that contains the downloaded jar and start it:

```
java -jar gateway-[version].jar
```

Wait until the log says the application is running. Then open the Gateway in your browser:

**[http://localhost:8080](http://localhost:8080)**

Keep the terminal open: the Gateway stops when you close it (press `Ctrl+C` to stop it yourself).

> **Port already in use?** Pick another one: `java -Dserver.port=8888 -jar gateway-[version].jar`

### Run with Docker

```
docker run -p 8088:8088 -v assimbly-data:/data assimbly/gateway-full
```

The Gateway is then at **[http://localhost:8088](http://localhost:8088)**. The volume keeps your Flows when the container is replaced. The Gateway in the container only sees folders you mount into it, for example `-v <your folder>/messages:/messages`.

## 3. Sign in

Sign in with username `admin` and password `admin`.

Because everyone knows that password, the Gateway first asks you to choose your own: type `admin` as the current password, then your new one twice. Until you do, nothing else works.

After that you land on **Flows → Manage**.

## 4. Follow the tutorials in the Gateway

Click **Tutorials** at the bottom of the menu on the left. A panel opens next to the page:

![The Tutorials panel in the Gateway](https://raw.githubusercontent.com/assimbly/documentation/master/tutorials/v6/tutorials-panel.png)

Start with the **Quick start**: in 5 minutes you start your first Flow and see its message in the log.

Each tutorial shows one step at a time, next to the screen it's about:

* **Show me** points at the button or field the step talks about.
* A step ticks itself off once the Gateway shows you've done it, such as a Flow that started.
* Does a tutorial need a Flow you don't have yet? The panel offers to add it.

Then continue with the tutorials, each about one thing you can do with Assimbly:

| Tutorial | You learn to |
|----------|--------------|
| Quick start | Start a Flow and read its log |
| [1. Your first Flow and debugging it](https://github.com/assimbly/gateway/wiki/tutorial6-debugging-a-flow) | Build a Flow and find out why one fails |
| [2. Request/Reply](https://github.com/assimbly/gateway/wiki/tutorial6-request-reply) | Call a web service and save its reply |
| [3. Calling a REST API](https://github.com/assimbly/gateway/wiki/tutorial6-calling-a-rest-api) | Call a REST API on a schedule |
| [4. Creating a REST API](https://github.com/assimbly/gateway/wiki/tutorial6-creating-a-rest-api) | Create a REST API others can call |
| [5. Manage the broker](https://github.com/assimbly/gateway/wiki/tutorial6-create-a-new-broker) | Put a message on a queue and read it back |

The links open the same tutorials to read on GitHub. More are on the [Tutorials](https://github.com/assimbly/gateway/wiki/tutorials) page.

## Troubleshooting

| Problem | What to check |
|---------|---------------|
| `java -version` shows an older version | Install Java 25 and make sure it is the first Java on your `PATH`. |
| The page doesn't load | Check that the terminal is still running and that you use the right port (`8080` for the jar, `8088` for Docker). |

Stuck? [Open an issue](https://github.com/assimbly/gateway/issues).
