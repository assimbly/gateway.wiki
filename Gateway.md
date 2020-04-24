_A gateway has the following fields:_

* **Name** The name of the gateway.

Choose here the name where the gateway acts like a portal for. For example the name of an application. However, you're free to give it any name you like. This name is displayed on the flows page.

* **Type** Currently you can choose between two types of gateways:

    1. Adapter
    2. Broker (ActiveMQ Classic)
    3. Artemis (ActiveMQ Artemis)


In the first option Assimbly flows acts as an adapter between two points. Assimbly is thus a gateway to an external resource. For example a remote SFTP server or a remote broker.

In the second and third option an embedded ActiveMQ broker is started when the gateway starts. Assimbly is then a gateway for an internal resource. The broker can be configured under Settings --> Broker.

* **Environment** The name of your environment. This is mostly how the environment at this stage is called, like _test1_. If you don't have a name, make the name the same as the stage.

* **Stage** The stage of the environment in a DTAP street: _development_, _test_, _acceptance_, _production_.
* **Default endpoint** Here you can choose the default components for from (source), to (destination) and error. For example when you want to use SFTP as a gateway, you can choose that component. 

In case you don't know, just choose "FILE". The component can always be changed during configuration of a flow.

### Export/Import

The configuration of Assimbly is stored in a database. It's possible to export/import this configuration as XML. This can also be used for backup (for example when upgrading) or put the configuration to another stage (for example from DEVELOPMENT to TEST).

### Export

* Go to: Settings --> Gateway. Use the export button to export the complete gateway configuration.
* From main screen. Click on Edit button of Flow. On the flow edit page use the export button to export a specific flow.

### Import

* * Go to: Settings --> Gateway. Use the import button to import the gateway or flow configuration.