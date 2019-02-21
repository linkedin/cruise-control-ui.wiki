Welcome to the cruise-control-ui wiki!. Here you find details about how to leverage CCFE to get complete control over your kafka clusters

### How to Guides

* [Using CCFE in Single Kafka Cluster Environment](https://github.com/linkedin/cruise-control-ui/wiki/Single-Kafka-Cluster)
* [Using CCFE in Multiple Kafka Cluster Environment](https://github.com/linkedin/cruise-control-ui/wiki/Multiple-Kafka-Clusters)
* [Developing CCFE](https://github.com/linkedin/cruise-control-ui/wiki/Developing-CCFE)
* [CCFE Runtime Configuration File](https://github.com/linkedin/cruise-control-ui/wiki/config.csv-Syntax)

### Application Screenshots

#### 1. Kafka Cluster Status

This page shows the realtime status of the kafka cluster and reports any URP, Offline Partitions, Disks, etc.

![a](https://github.com/linkedin/cruise-control-ui/raw/master/images/01-kafka-cluster-status.png)

#### 2. Kafka Cluster Load

This page shows the load on all the brokers as calculated by Cruise Control.

![Kafka Cluster Load](https://github.com/linkedin/cruise-control-ui/raw/master/images/02-kafka-cluster-load.png)

#### 3. Cruise Control Status

This page shows the internal status of the Cruise Control (like Monitor, Executor, Analyzer & Anomaly Detector)

![Cruise Control Status](https://github.com/linkedin/cruise-control-ui/raw/master/images/06-cc-state.png)

#### 4. User Tasks

This page shows all the past/current tasks that Cruise Control got.

![User Tasks](https://github.com/linkedin/cruise-control-ui/raw/master/images/05-tasks.png)

#### 5. Administration

This page show all the brokers in the system along with the possible administrative actions (Add Broker, Remove Broker, Demote Broker, Rebalance, etc)

![Administration](https://github.com/linkedin/cruise-control-ui/raw/master/images/03-admin.png)

Below screen is for Doing Kafka Cluster rebalance with advanced options.

![Advanced Rebalance](https://github.com/linkedin/cruise-control-ui/raw/master/images/03-admin-1.png)

#### 6. Preferences

This screen show all the available preferences for the UI (disable features, show exceptions, etc)

![Preferences](https://github.com/linkedin/cruise-control-ui/raw/master/images/04-preferences.png)