# Bundle Processor

The basic idea of this platform is that it can be very modular and easy to change it's way of working.

For that the code that process a bundle is compiled as a shared library and used as plugin for the platform.

## Plugin definition

Each processor has to used the plugin API, to do that, each one has to include the **PluginAPI.h** and add this macro to their code.

```c++
NEW_PLUGIN(NameOfTheClass, "Name of the plug-in", "Version of the plug-in",
           "Description of the plug-in")
```

This new processor must be a derived class from the **BundleProcessor**. The new class must implement the following functions:

```c++
virtual void processBundle(std::unique_ptr<BundleContainer> bundleContainer);
```
Where the input is a BundleContainer (this can be the [default one](../blob/master/BundleAgent/Node/BundleQueue/BundleContainer.h) or you can write your own).

If you write your own, or you use the default one you must implement also the function:
```c++
virtual std::unique_ptr<BundleContainer> createBundleContainer(std::unique_ptr<Bundle> Bundle);
```
That generates this BundleContainer given a Bundle.

There are other functions that can be overwritten if needed this are:
```c++
virtual void start(
      Config config, std::shared_ptr<BundleQueue> bundleQueue,
      std::shared_ptr<NeighbourTable> neighbourTable,
      std::shared_ptr<ListeningEndpointsTable> listeningAppsTable);
```
By default starts the threads to process and receive bundles.
```c++
virtual void restoreRawBundleContainer(const std::string &data);
```
This function is called when restoring the bundle containers from disk.

It must be overwritten when a custom bundle container is used.
```c++
virtual void discard(std::unique_ptr<BundleContainer> bundleContainer);
```
This function is called when discarding a bundle container.

With this a new bundle processor can be created, the platform has some examples like:
 * [BasicBundleProcessor](../blob/master/BundleAgent/Node/BundleProcessor/BasicBundleProcessor.cpp) : This processor uses the [Worker](Worker) class to generate default codes form the [NodeState](Configuration-Files) and defines a custom process workflow.
 * [FirstADTNPlusFwk](../blob/master/BundleAgent/Node/BundleProcessor/FirstADTNPlusFwk.cpp) : This defines another workflow for processing the bundles, and uses an extension of the bundle to modify the code to execute.

The compilation example can be found in the [CMakeLists.txt](../blob/master/BundleAgent/CMakeLists.txt).
```
add_library(aDTNPlus_FirstFwkBundleProcessor MODULE
  Node/BundleProcessor/BundleProcessor.cpp 
  Node/BundleProcessor/FirstADTNPlusFwk.cpp
  Node/JsonFacades/NodeStateJson.cpp
  Node/JsonFacades/BundleStateJson.cpp
)
```