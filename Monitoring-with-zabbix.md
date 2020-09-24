# This tutorial shows how you can monitor your flows in Zabbix

Steps:
1. get the data out of Assimbly using the REST service
2. create the input file for zabbix_sender executable
3. create zabbix items and triggers for your data


## get the data out of Assimbly using the REST service
Create a REST client in any programming language you want (i will include a groovy example later)

Get an initial token by calling this URL and store the parameter XSRF-TOKEN it in a cookie named X-XSRF-TOKEN<br/>
`GET http://your_assimbly_server:assimbly_port/api/account`

Post the login form data to (make sure you re-use your cookie data from the previous step)<br/>
`POST http://your_assimbly_server:assimbly_port/api/authentication`

Retrieve all flows from the assimbly instance<br/>
`GET http://your_assimbly_server:assimbly_port/api/flows?page=0&size=250&sort=name,asc`

Loop through the retrieved JSON with flowdata and GET their stats.<br/>
Use these parameters from each object for the stats request:<br/>
`<object>.gatewayId => <Gateway ID>`<br/>
`<object>.id => <Flow ID>`<br/>
`GET http://your_assimbly_server:assimbly_port/api/connector/<Gateway ID>/flow/stats/<Flow ID>`


## create the input file for zabbix_sender executable
Save the retrieved data in a textfile, values are separated by a `<space>`<br/>
`hostname zabbixkeyname unixtimestamp value`

for example:<br/>
`ASSIMBLYSERVER01 flow.maxprocessingtime[flow_name_from_a_to_b] 1600947605 188`<br/>
`ASSIMBLYSERVER01 flow.lastprocessingtime[flow_name_from_a_to_b] 1600947605 31`<br/>
`ASSIMBLYSERVER01 flow.meanprocessingtime[flow_name_from_a_to_b] 1600947605 54`<br/>
`ASSIMBLYSERVER01 flow.lastexchangefailureexchangeid[flow_name_from_a_to_b] 1600947605 0`<br/>
`ASSIMBLYSERVER01 flow.firstexchangefailuretimestamp[flow_name_from_a_to_b] 1600947605 0`<br/>
`ASSIMBLYSERVER01 flow.firstexchangecompletedexchangeid[flow_name_from_a_to_b] 1600947605 ID-1221`<br/>
`ASSIMBLYSERVER01 flow.lastexchangecompletedtimestamp[flow_name_from_a_to_b] 1600947605 2020-09-24T12:13:49`<br/>
`ASSIMBLYSERVER01 flow.exchangescompleted[flow_name_from_a_to_b] 1600947605 9`<br/>

This file can be sent to Zabbix using the following command:<br/>
`zabbix_sender.exe -vv -c zabbix_agentd.win.conf -T -i zabbix_data_file.txt`

## create zabbix items and triggers for your data
Example zabbix template



`<?xml version="1.0" encoding="UTF-8"?>`
`<zabbix_export>`
  `<version>3.2</version>`
  `<date>2020-08-24T08:37:37Z</date>`
  `<groups>`
    `<group>`
      `<name>Templates</name>`
    `</group>`
  `</groups>`
  `<templates>`
    `<template>`
      `<template>Assimbly Flow Status</template>`
      `<name>Assimbly Flow Status</name>`
      `<description/>`
      `<groups>`
        `<group>`
          `<name>Templates</name>`
        `</group>`
      `</groups>`
      `<applications>`
        `<application>`
          `<name>Assimbly</name>`
        `</application>`
      `</applications>`
      `<items>`
        `<item>`
          `<name>flow autostart </name>`
          `<type>2</type>`
          `<snmp_community/>`
          `<multiplier>0</multiplier>`
          `<snmp_oid/>`
          `<key>flow.autostart[{flowname}]</key>`
          `<delay>60</delay>`
          `<history>7</history>`
          `<trends>365</trends>`
          `<status>0</status>`
          `<value_type>4</value_type>`
          `<allowed_hosts/>`
          `<units/>`
          `<delta>0</delta>`
          `<snmpv3_contextname/>`
          `<snmpv3_securityname/>`
          `<snmpv3_securitylevel>0</snmpv3_securitylevel>`
          `<snmpv3_authprotocol>0</snmpv3_authprotocol>`
          `<snmpv3_authpassphrase/>`
          `<snmpv3_privprotocol>0</snmpv3_privprotocol>`
          `<snmpv3_privpassphrase/>`
          `<formula>1</formula>`
          `<delay_flex/>`
          `<params/>`
          `<ipmi_sensor/>`
          `<data_type>0</data_type>`
          `<authtype>0</authtype>`
          `<username/>`
          `<password/>`
          `<publickey/>`
          `<privatekey/>`
          `<port/>`
          `<description/>`
          `<inventory_link>0</inventory_link>`
          `<applications>`
            `<application>`
              `<name>Assimbly</name>`
            `</application>`
          `</applications>`
          `<valuemap/>`
          `<logtimefmt/>`
        `</item>`
        `<item>`
          `<name>flow status </name>`
          `<type>2</type>`
          `<snmp_community/>`
          `<multiplier>0</multiplier>`
          `<snmp_oid/>`
          `<key>flow.status[{flowname}]</key>`
          `<delay>60</delay>`
          `<history>7</history>`
          `<trends>365</trends>`
          `<status>0</status>`
          `<value_type>4</value_type>`
          `<allowed_hosts/>`
          `<units/>`
          `<delta>0</delta>`
          `<snmpv3_contextname/>`
          `<snmpv3_securityname/>`
          `<snmpv3_securitylevel>0</snmpv3_securitylevel>`
          `<snmpv3_authprotocol>0</snmpv3_authprotocol>`
          `<snmpv3_authpassphrase/>`
          `<snmpv3_privprotocol>0</snmpv3_privprotocol>`
          `<snmpv3_privpassphrase/>`
          `<formula>1</formula>`
          `<delay_flex/>`
          `<params/>`
          `<ipmi_sensor/>`
          `<data_type>0</data_type>`
          `<authtype>0</authtype>`
          `<username/>`
          `<password/>`
          `<publickey/>`
          `<privatekey/>`
          `<port/>`
          `<description/>`
          `<inventory_link>0</inventory_link>`
          `<applications>`
            `<application>`
              `<name>Assimbly</name>`
            `</application>`
          `</applications>`
          `<valuemap/>`
          `<logtimefmt/>`
        `</item>`
        `<item>`
          `<name>flow alert count </name>`
          `<type>2</type>`
          `<snmp_community/>`
          `<multiplier>0</multiplier>`
          `<snmp_oid/>`
          `<key>flow.alertcount[{flowname}]</key>`
          `<delay>60</delay>`
          `<history>7</history>`
          `<trends>365</trends>`
          `<status>0</status>`
          `<value_type>3</value_type>`
          `<allowed_hosts/>`
          `<units/>`
          `<delta>0</delta>`
          `<snmpv3_contextname/>`
          `<snmpv3_securityname/>`
          `<snmpv3_securitylevel>0</snmpv3_securitylevel>`
          `<snmpv3_authprotocol>0</snmpv3_authprotocol>`
          `<snmpv3_authpassphrase/>`
          `<snmpv3_privprotocol>0</snmpv3_privprotocol>`
          `<snmpv3_privpassphrase/>`
          `<formula>1</formula>`
          `<delay_flex/>`
          `<params/>`
          `<ipmi_sensor/>`
          `<data_type>0</data_type>`
          `<authtype>0</authtype>`
          `<username/>`
          `<password/>`
          `<publickey/>`
          `<privatekey/>`
          `<port/>`
          `<description/>`
          `<inventory_link>0</inventory_link>`
          `<applications>`
            `<application>`
              `<name>Assimbly</name>`
            `</application>`
          `</applications>`
          `<valuemap/>`
          `<logtimefmt/>`
        `</item>`
        `<item>`
          `<name>flow failureshandled count </name>`
          `<type>2</type>`
          `<snmp_community/>`
          `<multiplier>0</multiplier>`
          `<snmp_oid/>`
          `<key>flow.failureshandled[{flowname}]</key>`
          `<delay>60</delay>`
          `<history>7</history>`
          `<trends>365</trends>`
          `<status>0</status>`
          `<value_type>3</value_type>`
          `<allowed_hosts/>`
          `<units/>`
          `<delta>1</delta>`
          `<snmpv3_contextname/>`
          `<snmpv3_securityname/>`
          `<snmpv3_securitylevel>0</snmpv3_securitylevel>`
          `<snmpv3_authprotocol>0</snmpv3_authprotocol>`
          `<snmpv3_authpassphrase/>`
          `<snmpv3_privprotocol>0</snmpv3_privprotocol>`
          `<snmpv3_privpassphrase/>`
          `<formula>1</formula>`
          `<delay_flex/>`
          `<params/>`
          `<ipmi_sensor/>`
          `<data_type>0</data_type>`
          `<authtype>0</authtype>`
          `<username/>`
          `<password/>`
          `<publickey/>`
          `<privatekey/>`
          `<port/>`
          `<description/>`
          `<inventory_link>0</inventory_link>`
          `<applications>`
            `<application>`
              `<name>Assimbly</name>`
            `</application>`
          `</applications>`
          `<valuemap/>`
          `<logtimefmt/>`
        `</item>`
        `<item>`
          `<name>flow exchangescompleted count </name>`
          `<type>2</type>`
          `<snmp_community/>`
          `<multiplier>0</multiplier>`
          `<snmp_oid/>`
          `<key>flow.exchangescompleted[{flowname}]</key>`
          `<delay>60</delay>`
          `<history>7</history>`
          `<trends>365</trends>`
          `<status>0</status>`
          `<value_type>3</value_type>`
          `<allowed_hosts/>`
          `<units/>`
          `<delta>1</delta>`
          `<snmpv3_contextname/>`
          `<snmpv3_securityname/>`
          `<snmpv3_securitylevel>0</snmpv3_securitylevel>`
          `<snmpv3_authprotocol>0</snmpv3_authprotocol>`
          `<snmpv3_authpassphrase/>`
          `<snmpv3_privprotocol>0</snmpv3_privprotocol>`
          `<snmpv3_privpassphrase/>`
          `<formula>1</formula>`
          `<delay_flex/>`
          `<params/>`
          `<ipmi_sensor/>`
          `<data_type>0</data_type>`
          `<authtype>0</authtype>`
          `<username/>`
          `<password/>`
          `<publickey/>`
          `<privatekey/>`
          `<port/>`
          `<description/>`
          `<inventory_link>0</inventory_link>`
          `<applications>`
            `<application>`
              `<name>Assimbly</name>`
            `</application>`
          `</applications>`
          `<valuemap/>`
          `<logtimefmt/>`
        `</item>`
      `</items>`
    `</template>`
  `</templates>`
  `<triggers>`
    `<trigger>`
      `<expression>{Assimbly Flow Status:flow.alertcount[{flowname}].min(15m)}&gt;10</expression>`
      `<recovery_mode>0</recovery_mode>`
      `<recovery_expression/>`
      `<name>flow alert count is high: {flowname}</name>`
      `<correlation_mode>0</correlation_mode>`
      `<correlation_tag/>`
      `<url/>`
      `<status>0</status>`
      `<priority>2</priority>`
      `<description>&gt; 10 alert messages on flow {flowname}</description>`
      `<type>0</type>`
      `<manual_close>0</manual_close>`
      `<dependencies/>`
      `<tags/>`
    `</trigger>`
    `<trigger>`
      `<expression>{Assimbly Flow Status:flow.alertcount[{flowname}].nodata(1h)}&lt;&gt;0</expression>`
      `<recovery_mode>0</recovery_mode>`
      `<recovery_expression/>`
      `<name>Flow no data for {ITEM.NAME&lt;1&gt;} on {HOST.NAME}</name>`
      `<correlation_mode>0</correlation_mode>`
      `<correlation_tag/>`
      `<url/>`
      `<status>0</status>`
      `<priority>4</priority>`
      `<description/>`
      `<type>0</type>`
      `<manual_close>0</manual_close>`
      `<dependencies/>`
      `<tags/>`
    `</trigger>`
    `<trigger>`
      `<expression>{Assimbly Flow Status:flow.autostart[{flowname}].str(true)}=1 and {Assimbly Flow Status:flow.status[{flowname}].str(started)}=0</expression>`
      `<recovery_mode>0</recovery_mode>`
      `<recovery_expression/>`
      `<name>flow is not started: {flowname}</name>`
      `<correlation_mode>0</correlation_mode>`
      `<correlation_tag/>`
      `<url/>`
      `<status>0</status>`
      `<priority>2</priority>`
      `<description>flow startup type = auto but state not "started"</description>`
      `<type>0</type>`
      `<manual_close>0</manual_close>`
      `<dependencies/>`
      `<tags/>`
    `</trigger>`
  `</triggers>`
`</zabbix_export>`




