<p><b>Lab 7: The Fault Hunt</b></p>

<p>You have inherited a network that someone else built. Users are complaining and nothing is documented. The topology is the same as Lab 6, plus one extra PC on each of SW1 and SW2. The as-built table below contains several mistakes. Find every one of them.</p>

<p><b>Topology</b></p>
<table border="0" cellpadding="4">
<tr><td>PC-S1</td><td>---</td><td>SW1</td><td>--- Gi0/0</td><td><b>R1</b></td><td>Gi0/1 ---</td><td>SW2</td><td>---</td><td>PC-E1</td></tr>
<tr><td>PC-S2</td><td>---</td><td>(on SW1)</td><td></td><td>| Gi0/2</td><td></td><td>(on SW2)</td><td>---</td><td>PC-E2</td></tr>
<tr><td></td><td></td><td></td><td></td><td>SW3</td><td>---</td><td>Server1</td><td></td><td></td></tr>
</table>

<p><b>As-built state</b></p>
<table border="1" cellpadding="6">
<tr><th>Device</th><th>IP address</th><th>Mask</th><th>Gateway</th><th>Notes</th></tr>
<tr><td>R1 Gi0/0</td><td>198.168.10.1</td><td>255.255.255.0</td><td>n/a</td><td>up/up</td></tr>
<tr><td>R1 Gi0/1</td><td>172.16.0.1</td><td>255.255.0.0</td><td>n/a</td><td>shutdown was typed</td></tr>
<tr><td>R1 Gi0/2</td><td>10.0.0.1</td><td>255.255.255.0</td><td>n/a</td><td>up/up</td></tr>
<tr><td>PC-S1</td><td>192.168.10.10</td><td>255.255.255.0</td><td>192.168.1.1</td><td></td></tr>
<tr><td>PC-S2</td><td>192.168.10.1</td><td>255.255.255.0</td><td>192.168.10.1</td><td></td></tr>
<tr><td>PC-E1</td><td>172.16.0.10</td><td>255.255.0.0</td><td>172.16.0.1</td><td>cabled to SW2 with a crossover cable</td></tr>
<tr><td>PC-E2</td><td>172.17.0.20</td><td>255.255.0.0</td><td>172.16.0.1</td><td></td></tr>
<tr><td>Server1</td><td>10.0.0.10</td><td>255.0.0.0</td><td>10.0.0.254</td><td></td></tr>
</table>

<p>The intended design is the Lab 6 addressing plan. PC-S2 should be 192.168.10.11 and PC-E2 should be 172.16.0.20.</p>

<p><b>Rules</b></p>
<ol>
<li><b>Paper first.</b> Before you build anything, list every fault you can find in the table and the symptom each one causes. Faults can hide behind other faults, so think about what appears once the first problem is fixed.</li>
<li>Build the broken network exactly as the table says.</li>
<li>Prove each symptom with a real command or ping before you fix it. No fixing on a hunch.</li>
<li>Fix one fault at a time and re-test after each fix.</li>
<li>Keep a log with these columns: symptom, command used, what it showed, fix applied, how you verified.</li>
</ol>

<p><b>Finish line</b></p>
<ol>
<li>Every device can ping every other device.</li>
<li>show ip interface brief is clean on R1.</li>
<li>tracert from PC-S1 to Server1 completes. Before you run it, write down how many hops you expect and why.</li>
</ol>

<p><b>Final questions</b></p>
<ol>
<li>Which fault stops a device reaching anything outside its own subnet, but still lets it ping other devices on the same switch?</li>
<li>Which fault would not break a single ping in this lab, but would break the network the moment someone added a second Engineering or Server host with a different third octet?</li>
<li>After you fix the 198.168.10.1 typo, what new problem appears, and why did it not show before?</li>
</ol>