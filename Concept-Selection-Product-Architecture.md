### Assign weightage for the stated Objectives
| Objectives | Weightage |
|-|-|
| User friendly | 9 |
| Safety | 8 |
| Stability | 5 |
| Speed | 4 |
| Cost | 2 |
### PUGH Chart
| Objective | Weightage | Design idea 1 | Design idea 2 | Design idea 3 | Design idea 4 |
|-|-|-|-|-|-|
| User friendly | 9 | Datum | 0 | 0 | + |
| Safety | 8 | Datum | 0 | + | + |
| Stability | 5 | Datum | 0 | 0 | - |
| Speed | 4 | Datum | 0 | + | + | 
| Cost | 2 | Datum | -- | + | ++ |
| +Score |-| Datum | 0 | 14 | 25 |
| -Score |-| Datum | -4 | 0 | -5 |
| Total |-| Datum | -4 | 14 | 20 |
### Justifications
| Design idea No | Objective | Score given | Justification |
|-|-|-|-|
| 1 | User friendly | Datum |-|
|-| Safety | Datum |-|
|-| Stability | Datum |-|
|-| Speed | Datum |-|
|-| Cost | Datum |-|
| 2 | User friendly | 0 |-|
|-| Safety | 0 |-|
|-| Stability | 0 |-|
|-| Speed| 0 |-|
|-| Cost | -4 | Installation of the long rack increases the cost |
| 3 | User friendly | 0 |-|
|-| Safety | 8 | More safer as the hook installed will ensure safety of the payload |
|-| Stability | 0 |-|
|-| Speed | 5 | Light weight results in faster motion |
|-| Cost | 4 | No costly components required |
| 4 | User friendly | 9 | Easy to communicate and moves on single rope |
|-| Safety | 8 | More safe to use as drums in design idea 1 increases the risk factors |
|-| Stability | -5 | Due to the hopping mechanism , stability is not a case here |
|-| Speed | 4 | Due to light weight , can travel faster |
|-| Cost | 4 | More simpler and cheaper components used |

### Clustered Functional Tree

![edeited expo glass box](https://user-images.githubusercontent.com/47107481/53187523-56d6fd80-3629-11e9-9046-0023542d1fec.jpg)

### Identified Sub Systems list:
| SL.no | Sub System name |
|-|-|
| 1 | Pick and place |
| 2 | motion of machine |
| 3 | Obstacle detection |
| 4 | Notification |

Interaction details :

Material Interaction : Solids , liquids and gases that flow from one sub system to next.

Energy Interaction : Energies that must be transmitted or shielded between sub systems.

Data Interaction : Signals (tactile , acoustic , electrical , visual , etc ) that must be processed from one sub system to the next.

Spatial Interaction : Geometrical dimensions , degrees of freedom , tolerances and constraints that must be maintained between the sub system.

| Sub System 1 | | | |
|-|-|-|-|
|  | Sub System 2 | Sub System 3 | Sub System 4 |
| Energy Interaction | 0 | 0 | 0 |
| Data Interaction | 0 | 0 | 0 |
| Material Interaction | 1 | 0 | 0 |
| Spatial Interaction | 1 | 0 | 0 |

Explanation

1. The machine picks the payload and moves on the rope.

2. For picking the machine there is necessary of motion of machine.

| Sub System 2 | | | |
|-|-|-|-|
|  | Sub System 1 | Sub System 3 | Sub System 4 |
| Energy Interaction | 0 | 0 | 0 |
| Data Interaction | 0 | 1 | 0 |
| Material Interaction | 1 | 0 | 0 |
| Spatial Interaction | 1 | 1 | 0 |

Explanation

1. The machine picks the payload and moves on the rope.

2. For picking the machine there is necessary of motion of machine.

3. When the obstacle is detected the message is sent to the machine to stop.

4. The motion of the machine stops when there is an obstacle.


| Sub System 3 | | | |
|-|-|-|-|
|  | Sub System 1 | Sub System 2 | Sub System 4 |
| Energy Interaction | 0 | 0 | 0 |
| Data Interaction | 0 | 1 | 1 |
| Material Interaction | 0 | 0 | 0 |
| Spatial Interaction | 0 | 1 | 0 |

Explanation

1. When the obstacle is detected the message is sent to the machine to stop.

2. The motion of the machine stops when there is an obstacle.

3. An message is sent to the machine to notify the user when the obstacle is detected 

| Sub System 4 | | | |
|-|-|-|-|
|  | Sub System 1 | Sub System 2 | Sub System 3 |
| Energy Interaction | 0 | 0 | 0 |
| Data Interaction | 0 | 0 | 1 |
| Material Interaction | 0 | 0 | 0 |
| Spatial Interaction | 0 | 0 | 0 |

Explanation

1. An message is sent to the machine to notify the user when the obstacle is detected 





