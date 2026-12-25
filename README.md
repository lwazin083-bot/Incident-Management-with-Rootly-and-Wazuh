# Incident-Management-with-Rootly-and-Wazuh
Incident Management is all about detecting issues early, responding quickly and remediating issues before they turn disastrous. It reduces downtime, limits damage, and reduces pressure. Tools like <b>Rootly</b> help teams organise and automate incident response, while <b>Wazuh</b> focuses on real-time monitoring. when you connect the two, you get both fast detection and response. Wazuh continuously monitors endpoints, servers, and applications, looking for suspicious and unauthorised activities. Rootly, on the other hand, handles what happens <i>after</i> an alert fires. It creates incidents, assigns the to the right people, and tracks response workflows.
<br/>
<br/>
<h2>How this works:</h2>
<br/>
<ol>
  <li>Wazuh detects an alert</li>
  <li>A custom Python script sends the alert to Rootly</li>
  <li>Rootly receives the alert via a webhook</li>
  <li>An incident is created</li>
</ol>
<br/>
<br/>
<p align="center">
Create a Webhook in Rootly <br/>
<img src="https://i.imgur.com/jDeIVjz.png" height="80%" width="80%"/>
<br/>
<br/>
Add source <br>
<img src="https://i.imgur.com/JvwHxdk.png" height="80%" width="80%"/>
<br/>
<br/>
Add fields to the alert source <br/>
<img src="https://i.imgur.com/5GjSvhc.png" height="80%" width="80%"/>
<br/>
<br/>
SSH into the Manager VM and create the integration script: <i>sudo nano /var/ossec/integration/custom-rootly</i> <br/>
<img src="https://i.imgur.com/a3L7gGJ.png" height="80%" width="80%"/>
<br/>
<br/>
Set permissions so Wazuh can run the script, then verify <br/>
<img src="https://i.imgur.com/cG7CoJg.png" height="80%" width="80%"/>
<br/>
The detection rule is added: <i>sudo nano /var/ossec/etc/rules/local_rules.xml</i>
<br/>
<br/>
Enable the integration <br/>
<img src="https://i.imgur.com/AtfMNrz.png" height="80%" width="80%"/>
<br/>
<br/>
Testing the detection in the agent VM by trying to log in as a user that does not exist<br/>
<img src="https://i.imgur.com/QEfg4dn.png" height="80%" width="80%"/>
<br/>
<br/>
In the manager VM terminal, we run the checks. starting with the Wazuh alert, with the command "<i>sudo grep -a "101556" /var/ossec/logs/alerts/alerts.log | tail -n 3</i>". Then the integration log "<i>sudo tail -n 15 /var/ossec/logs/integrations-rootly.log</i>". As we can see in the output, The integration works. On Wazuh side: rule "101556" is firing repeatedly. Script side: every payload gets <b>Rootly response 200</b>, Rootly accepted the alert and processes it in the background. However, some of these alerts are not from our tests. The log lines show real internet scanners (<b>Invalid user deploy</b>, <b>Invalid user admin</b> from public IPs) probing our SSH port. So the pipeline has already handled genuine brute-force traffic. <br/>
<img src="https://i.imgur.com/WSgamKj.png" height="80%" width="80%"/>
<br/>
<br/>
From Rootly, we can see the events and the fields. <br/>
<img src="https://i.imgur.com/bzwJeSW.png" height="80%" width="80%"/>
<br/>
<img src="https://i.imgur.com/SeS4ARr.png" height="80%" width="80%"/>
<br/>
<br/>
From an alert we can create an incident. <br/>
<img src="https://i.imgur.com/YvuZjb9.png" height="80%" width="80%"/>
<br/>
<img src="https://i.imgur.com/L4xnZkU.png" height="80%" width="80%"/>
<br/>
<br/>
As seen from Wazuh dashboard. <br/>
<img src="https://i.imgur.com/AzLRlOJ.png" height="80%" width="80%"/>
<br/>
<img src="https://i.imgur.com/W11Z19j.png" height="80%" width="80%"/>
<br/>
<br/>
The goal and architecture of the system: Wazuh detects, the custom script fowards, and Rootly handles the incident.
<br/>
<br/>
We can also simulate other behaviours, let us see the pipeline forward another Wazuh rule we point it at. 
<br/>
<br/>
We can simulate privilege abuse, adding users. <br/>
<img src="https://i.imgur.com/0T0ULWf.png" height="80%" width="80%"/>
<br/>
attempting to escalate privileges <br/>
<img src="https://i.imgur.com/P3XkM59.png" height="80%" width="80%"/>
<br/>
<br/>
From the manager VM we can see 'unauthorized attempt to use sudo (privilege escalation attempt)" <br/>
<img src="https://i.imgur.com/pzgpeOo.png" height="80%" width="80%"/>
<br/>
<br/>
The events have been forwarded to rootly <br/>
<img src="https://i.imgur.com/BROEQXJ.png" height="80%" width="80%"/>
<br/>
<br/>
From Rootly we can handle the events <br/>
<img src="https://i.imgur.com/VY1S9si.png" height="80%" width="80%"/>
<br/>
<img src="https://i.imgur.com/mFhVJg2.png" height="80%" width="80%"/>
<br/>











