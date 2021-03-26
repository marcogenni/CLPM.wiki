# Example 1

# Example 2

We study the interactions within a group of 60 nodes.

The time interval is partitioned into 4 sub-intervals of 10 seconds each.

1 - In the first interval, all nodes behave in the same way, and the rate of interactions is set to 1 for all pairs of nodes.

2 - In the second time interval, the nodes are divided into three communities. The interaction rate is 10 between two nodes that belong to the first community, it is 5 between two nodes that belong to the second community, and it is 1 if the two nodes belong to the third community or if they belong to any two different communities.

3 - In the third interval, the third community is split in half. Half joins the first community, the other half joins the second community. Now we have two communities with both rates equal to 5.

4 - In the fourth interval, communities disappear and the framework is the same as in the first time interval.

In all time intervals, the first node is a hub, meaning that it has high rates of interactions towards all other nodes. The last node is isolated, in that it has low rate of interactions towards all other nodes.

Visualization of the projection `CLPM`:

[![video_sim1a](https://drive.google.com/uc?export=view&id=1MvBE0TJ_79O9ozzXyYswgp57YzcmsH0n)](https://drive.google.com/file/d/1gITmcoMtyo5jt_e75QKr-RCfT46MLDHD/view?usp=sharing)

Visualization of the distance `CLPM`:

[![video_sim1a](https://drive.google.com/uc?export=view&id=1MvBE0TJ_79O9ozzXyYswgp57YzcmsH0n)](https://drive.google.com/file/d/1gITmcoMtyo5jt_e75QKr-RCfT46MLDHD/view?usp=sharing)

