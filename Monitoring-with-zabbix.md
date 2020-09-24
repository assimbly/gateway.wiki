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


