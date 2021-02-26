******ISSUE 2:******

_what happens when you reboot an instance and what can you do?_

Every time you start and stop an instance, there will be a new IPV4 address. That is not ideal as it may create confusion. To help resolve this issue, we need to create an Elastic IP address for a particular instance. Below shows the process of creating the Elastic IP address for an instance.

1. Click on the Elastic IPs under the network & security tab.

2. Click on the Allocate Elastic IP address.

3. Leave the location as it is and on Click Allocate

4. Click on the Elastic IP address created, then click on the Associate Elastic IP address in the top right corner.

5. Select an instance that you want an Elastic IP address for and click Associate.