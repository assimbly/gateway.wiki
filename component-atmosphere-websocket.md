The Atmosphere-Websocket component provides Websocket based endpoints for a servlet communicating with external clients over Websocket (as a servlet accepting websocket connections from external clients).
The component uses the [SERVLET](https://camel.apache.org/components/3.20.x/servlet-component.html) component and uses the [Atmosphere](https://github.com/Atmosphere/atmosphere) library to support the Websocket transport in various Servlet containers (e..g., Jetty, Tomcat, …​).

Unlike the [Websocket](https://camel.apache.org/components/3.20.x/websocket-component.html) component that starts the embedded Jetty server, this component uses the servlet provider of the container.

[Camel Documentation](https://camel.apache.org/components/latest/atmosphere-websocket-component.html)