# Simulation of Visitors in the Mensa for Analysing Crowd

Group project (Group 5) for *Simulation Methods in Engineering* at Bauhaus-Universität Weimar, summer semester 2023.

We built an agent-based simulation of visitors moving through the two-floor university canteen (Mensa): entrance, cutlery, food counters, cashiers and stairs. The model uses visitor counts and service times we collected on site. We verified and validated it against observed service times and queues, then built an optimised version to reduce the total time visitors spend in the canteen.

## Contents

| Path | What it is |
| --- | --- |
| [`MensaFinal`](MensaFinal) | The base model of the current canteen (`mensav1.alp`) with its 3D assets |
| [`MensaOptimised`](MensaOptimised) | The optimised version of the model, for comparison |
| [`Report.pdf`](Report.pdf) | The full project report: method, model design, results and team members |

## Opening the model

The `.alp` files are AnyLogic models. Open `MensaFinal/mensav1.alp` or `MensaOptimised/mensav1.alp` in [AnyLogic](https://www.anylogic.com/) (the free Personal Learning Edition works) and run the simulation. Keep each model's `3d` folder next to its `.alp` file.

## Tools

AnyLogic · agent-based simulation · process and crowd-flow analysis
