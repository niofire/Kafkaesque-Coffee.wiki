# Kafka Terminology


## Producer API
## Consumer API
## Streams API
## Connector API

## Topics
Topics represents a logical feed which share a specific schema. A topic will have multiple logs under the hood, where each log is assigned a partition number.

## Logs
Logs are append-only streams used to store the underlying data pushed to a topic. Every appended entry in a log can be located through an offset.

## ZooKeeper
