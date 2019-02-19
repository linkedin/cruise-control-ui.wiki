This tutorial is helpful for users who are running a single kafka cluster and would like to use Cruise Control UI (CCFE).

# Assumptions

1. Zookeeper(s) is/are up and running.
2. Three Kafka Clusters (1 or more) are setup and running.
3. Three Cruise Control (1 or more) instances are setup and running.
    1. CC-1 Running on ip `10.0.0.1` & port `9090` with hostname `cc-1.example.com`
    2. CC-2 Running on ip `10.0.0.2` & port `9090` with hostname `cc-2.example.com`
    3. CC-3 Running on ip `10.0.0.3` & port `9090` with hostname `cc-3.example.com`
4. Cruise Control Servers are exposing their REST API on URL Path `/kafkacruisecontrol/*`

# Requirements

You need a webserver like Apache, Nginx which supports serving static content and at the same time supports Reverse Proxy

1. Lets say, this webserver is running on ip `10.0.0.4` & port `80` with hostname `ccfe.example.com`

# Configure Webserver

In this example, we assume that nginx is up and running.

TODO.
