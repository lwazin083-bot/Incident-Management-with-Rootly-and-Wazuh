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
