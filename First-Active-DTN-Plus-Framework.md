This page defines the different extensions that the framework allows to modify, it also shows the defined variables that every function have access and the header's that can be used in the codes.

* [Extensions](#extensions)
* [Function Parameters](#function-parameters)
* [Headers](#header-access)

# Extensions

This framework allows the following extensions:

* [BundleContainerCreation](#bundle-container-creation)
* [BundleContainerDeletion](#bundle-container-deletion)
* [CheckDestination](#check-destination)
* [CheckLifetime](#check-lifetime)
* [CheckForward](#check-forward)

## Bundle Container Creation

This extension is called every time a new bundle container is created and this is done every time the node receives a new bundle.

### Default function

By default the bundle container creation sets the variables **delivered** and **discard** to **false**

### Function signature

The bundle container creation function has the following signature:

```c++
void bundleContainerCreation()
```

## Bundle Container Deletion

This extension is called when a bundle container is deleted from the node.

### Default function

By default the bundle container deletion does nothing.

### Function signature

The bundle container deletion function has the following signature:

```c++
void bundleContainerDeletion()
```

## Check Destination

This function is called every time a bundle is processed to check if the current node is the destination of the bundle, and returns a list with the names of the registered endpoints.

### Default function

By default the check destination returns an empty array.

### Function signature

The Check destination function has the following signature:

```c++
std::vector<std::string> checkDestination()
```

## Check Lifetime

This function is called every time a bundle is processed to check if the bundle has expired, if the function returns **true** the bundle is deleted, otherwise the bundle is kept.

### Default function

By default the check lifetime function returns **false**.

### Function Signature

The check lifetime function has the following signature:

```c++
bool checkLifetime()
```

## Check Forward

This function is called every time a bundle is processed to check to whom this bundle must be forward.

### Default function

By default the check forward function returns an empty array.

### Function Signature

The check forward function has the following signature:

```c++
std::vector<std::string> checkForward()
```

# Function Parameters

All the extensions have access to the following variables:
```c++
   Json ns;
   Json bs;
   json bps;
   super();
   uint64_t g_timeFrom2000
```

## ns (Node State)

This variable contains the Node State, it's a JSON like variable. This variable is unique for each node and it contains the following information.

### Paths

The node state has the following paths to access some variables:

 * id : it contains the identification name of the current node. (std::string)
 * eid.connected.all : it contains the current connected endpoints. (std::vector<std::string>)
 * eid.connected.single : it contains the current singleton connected endpoints. (std::vector<std::string>)
 * eid.registered : it contains a list of the registered endpoints in the node. (std::vector<std::string>)

To access to this information it must be used the **()** call. e.g.: ns("id"), ns("eid.registered")

## bs (Bundle State)

The variable contains the bundle state, it's a JSON like variable, that holds the date field of the active bundle.

It can be accessed to save any information or can be used to access to the default paths.

### Paths 

 * id : it contains the bundle identifier. (std::string)
 * destination : it contains the bundle destination. (std::string)
 * source : it contains the source of the bundle. (std::string)
 * timestamp.value : it contains the value of the bundle creation timestamp. (uint_64t)
 * timestamp.seq : it contains the sequence number of the bundle creation timestamp. (uint64_t)
 * lifetime : it contains the value of the bundle lifetime. (uint64_t) 
 
To access to this information it must be used the **()** call. e.g.: bs("id"), bs("timestamp.seq")

## bps (Bundle Processing State)

This variable contains the bundle processing state, it's a JSON like variable that it's created when a bundle is received and disappears when the bundle is discarded.

It can be accessed to save any information or can be used to access to the default paths.

### Paths

 * delivered : marks if the bundle has been delivered. (bool)
 * discard : marks if the bundle must be discarded after the next forwarding call. (bool)

To access to this information it must be used the **()** call. e.g.: bps("delivered")

## Super

This variable contains a function call, this function is the default function defined in the node.

This allows to use the default function any moment in the extension implementation.

## g_timeFrom2000

This variable defines the value of the universal time from the year 2000 used in the DTN.

# Header access

The extensions have access to the following headers:

 * [vector](http://www.cplusplus.com/reference/vector/)
 * [exception](http://www.cplusplus.com/reference/exception/)
 * [stdexcept](http://www.cplusplus.com/reference/stdexcept/)
 * [string](http://www.cplusplus.com/reference/string/)
 * [algorithm](http://www.cplusplus.com/reference/algorithm/)
 * [cstdlib](http://www.cplusplus.com/reference/cstdlib/)
 * [ctime](http://www.cplusplus.com/reference/ctime/)
 * [cstdint](http://www.cplusplus.com/reference/cstdint/)
 * [Json](http://nlohmann.github.io/json/)

