# Modeling the Heterogeneity of Edge Devices
 
In this page, we will show you how to add your edge devices types. An example is given at the and to show you how simple is the process. 

## 1. A Scalable Simulation

Generating hundereds or thousands of heterogenous devices is not a simple task. To make it easy, using PureEdgeSim, you just need to define the types of devices and their count, and PureEdgeSim will do the rest.

So, in the `simulaion_parameters.proporties` file, you define how many devices will be generated, and PureEdgeSim will generate them.  

## 2. Modeling the growth of devices

With PureEdgeSim the growth can be easily modeled by simply defining the minimum and the maximum numbers of devices, and the growth rate.

## 3. Modeling the heterogeneity of devices 

PureEdgeSim enables you to model various types of edge devices. Not only, these devices can have different computing capacity, but also you can define whether they are mobile or not, battery-powered or not, and how mauch is the capacity of their batteries. It also allows to model the death of edge devices on runtime, when they run out of energy (0% battery). 

To define the types of devices the user needs to edit the `edge_devices.xml` file, which is located under the `settings/` folder. When adding a devices type, the user must define the `percentage` of devices of this type.

Each type is defined by the following attributes:   

|Attribute        |Type   |Options/Range|Description                                                                    |
|-----------------|-------|-------------|-------------------------------------------------------------------------------|
|`idleConsumption`|Double |>= 0         |The energy consumption rate when the datacenter is idle  (in wh/s)             |
|`maxConsumption` |Double |>= 0         |The energy consumption rate when the datacenter CPU operates at 100%  (in wh/s)|
|`isOrchestrator` |Boolean|true or false|To manually select this datacenter as orchestrator                             |
|`location`       |-      |-            |The X and Y coordinates that define the location of this datacenter            |
|`hosts`          |-      |-            |The list of hosts                                                              |
|`mobility`       |Boolean|true or false|"True" means the devices of this type are mobile                             |
|`battery`        |Boolean|true or false|"True" means that the devices of this type are battery-powered               |
|`batterycapacity`|Double |> 0          |The battery capacity (in Wh)                                                 |
|`percentage`     |Integer|> 0          |The percentage of devices of this type.                                      |

*   The hosts have the following characteristics

|Attribute|Type   |Options/Range|Description                    |
|---------|-------|-------------|-------------------------------|
|`core`   |Integer|> 0          |The number of CPU cores        |
|`mips`   |Integer|> 0          |The processing power  (in MIPS)|
|`ram`    |Integer|> 0          |RAM (in  MB)                   |
|`storage`|Integer|> 0          |Storage capacity (in MB)       |
|`VMs`    |-      |-            |The list of virtual machines   |

*   Each virtual machine have the following characteristics

|Attribute|Type   |Options/Range|Description                              |
|---------|-------|-------------|-----------------------------------------|
|`core`   |Integer|> 0          |The number of CPU cores used by this VM  |
|`mips`   |Integer|> 0          |The allocated processing power  (in MIPS)|
|`ram`    |Integer|> 0          |The allocated RAM (in  MB)               |
|`storage`|Integer|> 0          |The allocated storage (in MB)            |


## 4. Sample scenario

Let's assume that we need a growing number of devices ranging from 100 to 500 devices. 50% of these devices are battery-powered where 30% of them are mobile devices. The other 50% are non-battery-powered and they are not mobile,
25% are simple sensors that don't have computing capacity.

This mean that we have 4 types of devices as follows:

1. Type 1 : battery-powered, but non-mobile devices. They represent 20% of the generated devices.

2. Type 2 : mobile devices (they are battery powered). They represent 30% of all the generated devices.

3. Type 3 : non-battery-powered with computing capacity. They represent 25% of the generated devices.

4. Type 4 : non-battery-powered without computing capacity. They represent 25% of the generated devices.

_The count of the percentages must be equal to 100%_
 
as a result the edge_devices.xml file will be like :

![edge_devices.xml file](https://github.com/CharafeddineMechalikh/PureEdgeSim/blob/master/PureEdgeSim/files/edge_devices.JPG)

In this case the edge devices have one Host only, and each host has at most 1 VM (virtual machine). The devices without a virtual machine are considered simple sensors that are not capable of processing  any sort of tasks (type 4).

Now, to model the growth, we set the min number of devices to 100 , and the max number to 1000 in the `simulation_parameters.properties.file` 

![edge devices count](https://github.com/CharafeddineMechalikh/PureEdgeSim/blob/master/PureEdgeSim/files/edge_devices_count.JPG)

The `edge_device_counter_size` here, represents the growth rate. In this case 10 simulations (iterations) will be launched one after the other. Each one of them with a specific number of devices. The first simulation will have 100 devices, the second will have 200, the third 300... until it reaches the maximum number (1000). This is very important  in order to evaluate the scalability of the used algorithm/ architecture... 

The results of each simulation are saved in the same `*.csv` file, which alows you to easily draw charts like the following one, which shows the CPU usage of the Cloud and the Fog , for a growning number of devices.   

![chart example](https://github.com/CharafeddineMechalikh/PureEdgeSim/blob/master/PureEdgeSim/files/chart_example.JPG)

_The chart is from our paper, that you can find [Here](https://ieeexplore.ieee.org/document/8766744)._ 

