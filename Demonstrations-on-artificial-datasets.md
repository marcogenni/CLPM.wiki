In these three examples below, we use three different generative mechanisms to create artificial interaction data. Then, we run `CLPM` on each of these datasets to visualize the interaction datasets in a latent space.

# Example 1

We study the interactions within a group of 60 nodes.

The time interval is partitioned into 4 _sub-intervals_ of 10 seconds each.

1 - In the first interval, all nodes behave in the same way, and the rate of interactions is set to 1 for all pairs of nodes.

2 - In the second time interval, the nodes are divided into three communities. The interaction rate is 10 between two nodes that belong to the first community, it is 5 between two nodes that belong to the second community, and it is 1 if the two nodes belong to the third community or if they belong to any two different communities.

3 - In the third interval, the third community is split in half. Half joins the first community, the other half joins the second community. Now we have two communities with both rates equal to 5.

4 - In the fourth interval, communities disappear and the framework is the same as in the first time interval.

In all time intervals, the first node is a **hub**, meaning that it has high rates of interactions towards all other nodes. The last node is **isolated**, in that it has low rate of interactions towards all other nodes.

| Visualization of the projection `CLPM`: | Visualization of the distance `CLPM`: |
| -------------- | -------------- |
| [![video_sim_1_proj](https://drive.google.com/uc?export=view&id=1e4QeYTHerUfn027GgTmV5NEcocLWSc8F)](https://drive.google.com/file/d/1O4ocHzNfHcdSV66N-tu95rdq75RDiCgz/view?usp=sharing) | [![video_sim_1_dist](https://drive.google.com/uc?export=view&id=1ltDcNNktG7UCmz_DIPHRKOPx2KF37hst)](https://drive.google.com/file/d/1BgyZ52kpkkiKZ57Yyjfq9EkZG5B9Yzjo/view?usp=sharing) |

# Example 2

In the second example, we use again a **community structure**. In this case, we have two communities at all times. The interaction rate between two nodes that belong to the same community _increases_ _over time_, so the community presence gets more cohesive over time. Also, halfway through the simulation, a node is transferred from one community to the other.

| Visualization of the projection `CLPM`: | Visualization of the distance `CLPM`: |
| -------------- | -------------- |
| [![video_sim_2_proj](https://drive.google.com/uc?export=view&id=1eH3VJqw4CIlzuqt8VYFY4BVGiR5MQbnR)](https://drive.google.com/file/d/1rXOnt5KpMaY63vMIPdATmceU1GmlZC8M/view?usp=sharing) | [![video_sim_2_dist](https://drive.google.com/uc?export=view&id=1cE3EkXdInj7WQ-jhgqOeY6hsUAkEDOjo)](https://drive.google.com/file/d/1qe_h-jhwE8MfVw3EQVMAPIUjR0s-mot6/view?usp=sharing) |

# Example 3

In this example, the interaction data is created according to the distance `CLPM` itself. The nodes are initially forming a _ring_ centered in zero, with radius one. They individually move towards the center at the same constant speed. They reach the center after 5 seconds, and then they move backwards in the same fashion, reaching their initial positions after 5 more seconds.

| Visualization of the projection `CLPM`: | Visualization of the distance `CLPM`: |
| -------------- | -------------- |
| [![video_sim_3_proj](https://drive.google.com/uc?export=view&id=12pVbT2jpyPA_n2SLFy9XuF22pUgY2dOm)](https://drive.google.com/file/d/1gvrApTtoymtmX0hHupWz-CbbQLkY6-eY/view?usp=sharing) | [![video_sim_3_dist](https://drive.google.com/uc?export=view&id=1zOsCWaRoheXzsBuETIpzR7VavxFmiDce)](https://drive.google.com/file/d/17-niQZWCOa_TornsQ673P9I7OmDDbadf/view?usp=sharing) |
