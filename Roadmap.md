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

#### Mixed Reality Development

- Refine and extend the components, stream operators, and set of visualizers for mixed-reality development;

#### Situated Interaction Foundation

- Provide a toolkit (set of components, APIs and representations) that enable rapid development of physically situated interactive systems;

#### Data processing and Machine Learning

- Evolve and better document the data-processing APIs;
- Provide infrastructure and APIs for supporting the machine-learning development loop; 

<a name="FeaturesPlannedForNextRelease"></a>

# Features Planned for Next Release

This section contains more specific information about features we hope to make available in the next release. We will continue to update the list below on a faster cadence moving forward, so feel free to check back often. 

#### __Runtime__
* Support for naming components and stream operators for better pipeline visualization / debugging experience;

#### __Visualization__

* Support for easier/quicker navigation: e.g., double-click on a session to switch to it; double-click on a regular stream to expand the stream members; "Go To Time" button on PsiStudio toolbar; support for adding multiple partitions from a specified folder, etc.

#### __Diagnostics__

* Update pipeline visualization to show the type of interpolator used by Join and Fuse as a tooltip on hover over the respective component.
