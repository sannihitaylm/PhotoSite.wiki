******ISSUE 2:******

_what happens when you reboot an instance and what can you do?_

Every time you start and stop an instance, there will be a new IPV4 address. That is not ideal as it may create confusion. To help resolve this issue, we need to create an Elastic IP address for a particular instance. Below shows the process of creating the Elastic IP address for an instance.

1. Click on the Elastic IPs under the network & security tab.
![Screen Shot 2021-02-26 at 3 17 22 PM](https://user-images.githubusercontent.com/65356966/109365489-25abec00-7846-11eb-91d6-fbb2dc425baa.png)
2. Click on the Allocate Elastic IP address.
![Screen Shot 2021-02-26 at 3 17 39 PM](https://user-images.githubusercontent.com/65356966/109365506-32304480-7846-11eb-96f4-f02513987250.png)
3. Leave the location as it is and on Click Allocate
![Screen Shot 2021-02-26 at 3 18 02 PM](https://user-images.githubusercontent.com/65356966/109365539-4411e780-7846-11eb-8969-327795606110.png)
4. Click on the Elastic IP address created, then click on the Associate Elastic IP address in the top right corner.
![Screen Shot 2021-02-26 at 3 18 28 PM](https://user-images.githubusercontent.com/65356966/109365565-57bd4e00-7846-11eb-9bcb-6aaebed64f18.png)
5. Select an instance that you want an Elastic IP address for and click Associate.
![Screen Shot 2021-02-26 at 3 18 53 PM](https://user-images.githubusercontent.com/65356966/109365581-60158900-7846-11eb-9bf1-21f094b74451.png)

