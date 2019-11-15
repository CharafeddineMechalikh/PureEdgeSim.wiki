# How to Build Your First Scenario

Start first by editing the simulation settings. Then, you can add your custom classes (energy model, mobility model,...) if needed.

## 1. The Simulation Settings

PureEdgeSim provides 5 input files located under the `settings/` folder (you can check them [here](https://github.com/CharafeddineMechalikh/PureEdgeSim/tree/master/PureEdgeSim/settings)):
  
*   The `simulation parameters` file : 

It groups all the simulation parameters, including the simulation environment settings  (simulation time, initialization time, update intervals, ..), the models settings (the parameters used by the mobility, energy, network, and tasks generation models..), and so on.    

You can learn more about the simulation parameters file here:

[The Simulation Parameters](https://github.com/CharafeddineMechalikh/PureEdgeSim/wiki/The-Simumaltion-Parameters)

*   The `applications XML` file: 

This file decribes the types of applications that will be used by the tasks generator. Each of these application has different characterestics (CPU utilization, files size, latency requirements..). When the     simulation starts, the tasks generator will associate one of these applications to each Edge device. Then, based on the assigned application type, it will generate the tasks of these device, which enables the support for devices heterogeneity ( the heterogeneity of their applications, in this case).

*   The `Cloud datacenters xml` file:  

This file describes the Cloud datacenters that will be generated during the simulation (similar to that of Fog servers). 

You can add as many datacenters, hosts or virtual machines in the `cloud.xml` file.

*   The `Fog datacenters XML` file : 

This file describes the Fog datacenters that will be generated during the simulation. However, unlike the Edge devices file, this file contains the Fog datacenters that need to be generated instead of their types. Therefore, if the user wants to generate 4 different servers, he must include each one of them in the file. Each datacenter is characterised by its compuitng capacity, its energy consumption, its location, and its hosts. Each host has a set of Virtual machines with a specified computing capacity. These virtual machines are responsible for executing the offloading tasks.

Similar to the cloud, but remember to set the location of each server ( in the `fog_servers.xml` file). 

You also need to make sure that these servers covers the simulation area by editing these lines from the `simulation_parameters.properties` file

```

fog_coverage=50

length=200

width=200

```     

In this example, the radius of the coverage area of Fog servers is set to 50 meters, while the simulation area is set to 200x 200 meters. 

If we only generate one Fog server, this means that some edge device may be not in the coverage area, which causes there tasks to fail. In this case we need to increase the coverage area (e.g. from 50 to 200 meters), minimize the simulation area (e.g. from 200x200 to 50x50 ) or add more fog servers in order to cover the whole area. 

*   The `Edge devices XML` file:  

PureEdgeSim also enables the user to generate hundreds or even thousands of heterogenous devices. To do this, the user will specify the types of Edge devices that will be generated and their proportions/ percentages in the `Edge_device.xml` file. The server manager will then generate the desired number of Edge devices based on the proposed types. For instance, if the user define two types of devices and sets the percentage of each type to 50% and sets the number of Edge devices (in the simulation parameters file) to 1000 devices, the server manager will generate 500 devices of type 1, and 500 devices of type 2. Each of those types can have different computing capacity, energy consumption,  and other settings as well that enable the heterogeneity of devices ( whether the device is mobile or not, battery-powered or not, and how much is its battery capacity...).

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

You will find more information about the `edge_devices.xml` file and how to model the devices heterogeneity here:

[Modeling the Heterogeneity of Edge Devices](https://github.com/CharafeddineMechalikh/PureEdgeSim/wiki/Modeling-the-heterogeneity-of-edge-devices)

## 2. Adding Your Custom Models/ Classes (Optional)

### Custom Mobility Model

If your scenario involves a specific mobility model, you can follow example 2 (under the `examples/` folder and implement your custom model. Remember to edit the `edge_devices.xml` file in order to specify which devices are mobile or not. If you don't add a custom mobility model, PureEdgeSim will use the default one.

### Custom Energy Model

Similar to the custom mobility model, you can follow example 3 to see how to add your energy model. If you don't add it, pureEdgeSim will use the default one. 

### Choosing the Right Architecture

Don't forget to select the right architecture (combination of computing paradigms), for more information go to: 
[Building Your Scenario : Choosing Your Architecture / Computing Paradigms](https://github.com/CharafeddineMechalikh/PureEdgeSim/wiki/Building-Your-Scenario-:-Choosing-Your-Architecture---Computing-Paradigms)

### Adding a Custom Load Balancing/ Tasks Orchestration Algorithm

To evaluate your load balancing / tasks orchestration algorithm, you need to implement it in PureEdgeSim. Fo more information about how to implement it vesit:
[Building Your Scenario : The Load Balancing/Tasks Orchestration Algorithm](https://github.com/CharafeddineMechalikh/PureEdgeSim/wiki/Building-Your-Scenario-:-The-Load-Balancing-Algorithm)