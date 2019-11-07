# Building Your Scenario : Adding Your Custom Classes

## 1. Custom Mobility Model

If your scenario involves a specific mobility model, you can follow example 1, and implement your custom model. Remember to edit the `edge_devices.xml` file in order to specify which devices are mobile or not. If you don't add a custom mobility model, PureEdgeSim will use the default one.

## 2. Custom Energy Model

Similar to the custom mobility model, you can follow example 2 to see how to add your energy model. If you don't add it, pureEdgeSim will use the default one.

## 3. The cloud datacenters

You can add as many datacenters, hosts or virtual machines in the `cloud.xml` file.

## 4. The fog servers

Similar to the cloud, but remember to set the location of each server ( in the `fog_servers.xml` file). 

You also need to make sure that these servers covers the simulation area by editing these lines from the `simulation_parameters.properties` file

```

fog_coverage=50

length=200

width=200

```     

In this example, the radius of the coverage area of Fog servers is set to 50 meters, while the simulation area is set to 200x 200 meters. 

If we only generate one Fog server, this means that some edge device may be not in the coverage area, which causes there tasks to fail. In this case we need to increase the coverage area (e.g. from 50 to 200 meters), minimize the simulation area (e.g. from 200x200 to 50x50 ) or add more fog servers in order to cover the whole area. 

## 5. The edge devices

You can define the types of edge devices in the `edge_devices.xml` file. If you want to add mobile devices, set `<mobility>` to true. You can specifify the speed of mobile device in the `simulation_parameters.properties` file as follows:

```

speed = 1.4

```

in this example the speed is set to 1.4 meters per second (approximately 5 km/h).

You can also set whether the devices of that type are battery powered or not, by changing the `<battery>` value. `true` which means battery powered)

To test the scalability of the selected architecture (the computing paradigms) you can use a growing number of devices. To do so, edit the following values  

```

min_number_of_edge_devices=100

max_number_of_edge_devices=500

edge_device_counter_size=100

```

In this case, the simulation will start with 100 devices, and grow up to 500 devices (from 100 , to 200, to 300, to 400, to 500). The counter value is the growth rate between the iterations.  

