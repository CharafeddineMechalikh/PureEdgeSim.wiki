# Building Your Scenario : Choosing Your Architecture / Computing Paradigms

## 1. The Evaluated Architecture (paradigm/ combination of computing paradigms):

In the `simulation_parameters.properties` file under the `settings/` folder, you can specify the architecture/ architectures that will be used by the task orchestrator during the simulation :

*   To use the Cloud alone for processing data (no processing of data on the Edge/Fog) set the `orchestration_architectures`  as

```

orchestration_architectures = CLOUD_ONLY

```

*   To use the Cloud with the Fog, for processing data set the `orchestration_architectures`  as

```

orchestration_architectures = FOG_AND_CLOUD

```

*   To use the edge devices for processing data (no processing of data on the Fog and the Cloud) set the `orchestration_architectures`  as

```

orchestration_architectures = EDGE_ONLY


```

*   To process data on the Cloud and the edge devices (no Fog servers) set the `orchestration_architectures`  as

```

orchestration_architectures = CLOUD_ONLY

```

*   To use all the three paradigms simultaniously set it to 

```

orchestration_architectures = ALL


```

*   You can also set it to FOG_ONLY if the cloud is absent in your scenario.