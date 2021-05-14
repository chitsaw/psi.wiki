This is an early version of Platform for Situated Intelligence, which includes the runtime, visualization tools, and an initial set of components (mostly geared towards audio and visual processing).
The Platform for Situated Intelligence codebase is currently in beta and various aspects of the platform are at different levels of completion and robustness, and we will still likely be making some breaking API changes. 

Moving forward, we plan to prioritize addressing the bugs and issues that are discovered. The [Roadmap](#Roadmap) section below describes some of the areas we plan to focus our development efforts in the near future. The [Features Planned for Next Release](#FeaturesPlannedForNextRelease) section of this page contains more specific information about features we hope to make available in the next release. 

We're also excited to hear back from the community on ideas of new features you'd like to see developed. Feel free to share feature requests by creating a new discussion in the [Ideas discussion category](https://github.com/microsoft/psi/discussions/categories/ideas), or simply open an issue and tag it with `feature request` tag.

<a name="Roadmap"></a>

# Roadmap

The major areas of focus for the near future are:

#### Visualization and Platform for Situated Intelligence Studio

- Continue to refine the support for data annotation scenarios in PsiStudio;
- Refine and extend the set of existing visualizers;
- Evolve and document the support for third-party visualizers and batch task processing in PsiStudio;

#### Situated Interaction Foundation

- Provide a toolkit (set of components, APIs and representations) that enable rapid development of physically situated interactive systems;

#### Integrations and interoperation with other ecosystems

- A sample application showing how use \psi to create Microsoft Teams bots;
- Components and sample code for streaming sensor data from Microsoft's HoloLens 2 into a \psi application;

#### Data processing and Machine Learning

- Evolve and better document the data-processing APIs;
- Provide infrastructure and APIs for supporting the machine-learning development loop; 

<a name="FeaturesPlannedForNextRelease"></a>

# Features Planned for Next Release

This section contains more specific information about features we hope to make available in the next release. We will continue to update the list below on a faster cadence moving forward, so feel free to check back often. 

#### __Visualization and PsiStudio__

* Support for font size and border thickness in billboard visualizer;
* Support for throughput statistics (per hour, min, sec.) in dataset / session / partition / streams tree;
* Visualizer for 3D graphs;
* WinML-based ONNX model runner component;
