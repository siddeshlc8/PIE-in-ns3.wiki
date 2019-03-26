# Implementation

The timestamp method of delay calculation is implemented in ns3 along with the departure rate calculation method.

The updated code of pie can be found [here](https://github.com/siddeshlc8/freebsd-pie-in-ns3/tree/master/src/traffic-control/model).

# Testing

The timestamp method tested against the departure rate calculation method.

## Test Case -1

In this test case dumbbell topology with 5 sender and receivers on both sides of dumble with 2 routers.

### Topology

                    5Mbps, 0.00025ms                         5Mbps, 0.00025ms
		      l0--------------|                    |---------------r0
		                      |  5Mbps, 0.00075ms  |
	                              r1------------------r2
		    5Mbps, 0.0001ms   |  QueueLimit = 100  |  5Mbps, 0.0001ms
		      l1--------------|                    |---------------r1
		                      |                    |
		   5Mbps, 0.00005ms   |                    |  5Mbps, 0.00005ms
		      l2--------------|                    |---------------r2
		                      |                    |
		   5Mbps, 0.000025ms  |                    |   5Mbps, 0.000025ms
		      l3--------------|                    |---------------r3
		                      |                    |
		   5Mbps, 0.000005ms  |                    |   5Mbps, 0.000005ms
		      l4--------------|                    |---------------r4

### Result - Instantaneous Queue size of Router 1 (r1)

![.](https://github.com/siddeshlc8/freebsd-pie-in-ns3/blob/master/results/Inst_Queue-1.png)

### Result - Average Queue size of Router 1 (r1)

![.](https://github.com/siddeshlc8/freebsd-pie-in-ns3/blob/master/results/Avg_Queue-1.png)

### Result - Throghput 

![.](https://github.com/siddeshlc8/freebsd-pie-in-ns3/blob/master/results/Throughput-1.png)

