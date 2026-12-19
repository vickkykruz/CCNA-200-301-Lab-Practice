<p><b>Lab 6: Three Networks, One Router</b></p>

<p>A small office has three departments, each on its own network. R1 must connect them using directly connected networks only (no static routing or VLANs yet).</p>

<p><b>Addressing plan</b></p>
<table border="1" cellpadding="6">
<tr><th>Network</th><th>Device</th><th>IP address</th><th>Mask</th><th>Gateway</th></tr>
<tr><td>Sales</td><td>R1 Gi0/0</td><td>192.168.10.1</td><td>255.255.255.0</td><td>n/a</td></tr>
<tr><td>Sales</td><td>PC-S1</td><td>192.168.10.10</td><td>255.255.255.0</td><td>192.168.10.1</td></tr>
<tr><td>Engineering</td><td>R1 Gi0/1</td><td>172.16.0.1</td><td>255.255.0.0</td><td>n/a</td></tr>
<tr><td>Engineering</td><td>PC-E1</td><td>172.16.0.10</td><td>255.255.0.0</td><td>172.16.0.1</td></tr>
<tr><td>Servers</td><td>R1 Gi0/2</td><td>10.0.0.1</td><td>255.0.0.0</td><td>n/a</td></tr>
<tr><td>Servers</td><td>Server1</td><td>10.0.0.10</td><td>255.0.0.0</td><td>10.0.0.1</td></tr>
</table>

<p><b>Tasks</b></p>
<ol>
<li>Build it and use the correct cable type for every link.</li>
<li>On R1, set the hostname, configure all three interfaces, add a description to each (for example: description LINK TO SALES), and bring them up.</li>
<li>Run <b>show ip interface brief</b> and confirm all three show up/up with the right addresses.</li>
<li>Run <b>show ip route</b>. Find the C and L entries. What does each letter mean, and why does each interface produce two entries?</li>
<li>Ping from PC-S1 to PC-E1, then to Server1. Then ping all the way back from Server1 to PC-S1.</li>
<li>Run <b>show running-config interface gi0/1</b> and read it back line by line.</li>
</ol>

<p><b>Questions (answer before you build)</b></p>
<ol>
<li>What class is each of the three networks, and which of them are private?</li>
<li>What are the network ID and broadcast address of 172.16.0.0/16?</li>
<li>Is 172.32.0.1 a private address? Explain how you know.</li>
<li>What is the difference between administratively down/down and up/down on an interface?</li>
<li>Why does a PC need a default gateway if it only ever talks to devices on its own subnet?</li>
</ol>