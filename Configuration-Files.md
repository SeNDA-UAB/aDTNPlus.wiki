# Configuration Files

Table of Contents
=================

* [Configuration Files](#configuration-files)
  * [adtn.ini](#adtnini)
      * [Node](#node)
      * [NeighbourDiscovery](#neighbourdiscovery)
      * [Logger](#logger)
      * [Constants](#constants)
      * [BundleProcess](#bundleprocess)
      * [AppListener](#applistener)
      * [NodeState](#nodestate)
  * [NodeState.json](#nodestatejson)
      * [configuration](#configuration)

## adtn.ini

In this section the configuration file is explained.

By default the configuration file is found at **/usr/local/etc/adtnPlus/adtn.ini**

This file is composed by the following sections:

### Node
This section contains the information of the node.

* **nodeId** : this is the name used by the platform as unique identifier.
* **nodeAddress** : this is the IP address used to receive bundle connections.
* **nodePort** : this is the port in which the bundles will be received.
* **clean** : this is a boolean value for deleting all saved bundles at starting the platform.

### NeighbourDiscovery
This section contains the information of the discovery process.

* **discoveryAdrress** : this is the multicast IP address where the beacons will be send.
* **discoveryPort** : this is the port to listen to beacons.
* **discoveryPeriod** : interval in seconds to send each beacon.
* **neighbourExpirationTime** : time in seconds to mark a neighbour as disappeared if no beacon is received in that elapsed time.
* **neighbourCleanerTime** : time in seconds that is checked if a neighbour has to be marked as disappeared
* **testMode** : this is a boolean that allows to take our own beacons as a neigbhour ones.

### Logger
This section contains the information of the logger.

* **filename** : path and name of the file that will contain the log (The platform must have rw permissions)
* **level** : a number between **1 - 100** that specify the level of the logs, 1 for errors, up to 6 for warnings, up to 20 for information and the rest are debug ones.

### Constants
This section contains the constants used in the platform.

* **timeout** : time in seconds for each socket used in the platform to perform a timeout (With bigger timeouts the platform takes longer to close, but if this is not a problem it makes fewer calls)
* **queueByteSize** : size in bytes that can hold the queue, if full drops the new bundles, it can contain the factor (B, K, M or G) if not specified it is taken as bytes by default.

### BundleProcess
This section contains the paths to the folders used by the processor. (All paths must have rw permissions)

* **dataPath** : path to save the bundles
* **bundleProcessName** : path to the plugin used to process the bundles (This plugin is a .so file)
* **codePath** : path to save the compiled codes
* **deliveryPath** : path to save the not correctly delivered bundles.
* **trashAggregationReception** : path to save the trashed bundles when aggregating in the node.
* **trashAggregationDelivery** : path to save the trashed bundles when aggregating at delivery.
* **trashDropp** : path to save the trashed bundles when full queue.

### AppListener
This section contains the values used by the listener.

* **listenerAddress** : IP address at which the platform listen for registering eids
* **listenerPort** : port to listen at the given address.

### NodeState
This section contains the values for the Node State.

* **path** : path to the NodeState.json

## NodeState.json

The NodeState.json is a json file that contains information used by the node at runtime. It can be written by the node or by the bundles and can be read by them.

The NodeState has the following sections:

### configuration

This section contains variables used to configure the node, it presents the default values used.

* **defaultCodes** : This is a list of string pairs that define the default behaviour of the following processing calls (This functions are defined in [FirstFramework](First-Active-DTN-Plus-Framework#extensions):
  * **forwarding** : The default code used when a checkForward call is issued.
  * **lifetime** : The default code used when a checkLifetime call is issued.
  * **destination** : The default code used when a checkDestination call is issued.
  * **creation** : The default code used when a createBundle call is issued.
  * **deletion** : The default code used when a deleteBundle call is issued.
* **logLevel** : The level of logging that is used.




