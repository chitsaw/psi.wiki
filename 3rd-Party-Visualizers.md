Platform for Situated Intelligence Studio (PsiStudio in short) supports loading custom visualizers from external DLLs. 

To enable PsiStudio to load external DLLs, you can add an `<AdditionalAssemblies>` XML tag inside the main `<PsiStudioSettings>` tag in the PsiStudioSettings.xml file. This settings file is stored in the PsiStudio folder under your user Documents folder. You can specify the assemblies containing visualizers that you would like PsiStudio to load with an `<AdditionalAssemblies>` tag, for example:

```xml
    <AdditionalAssemblies>C:\MyVisualizers\MyVisualizers.dll</AdditionalAssemblies>
```

Multiple assemblies can be specified via a semicolon-separated list, like below:

```xml
    <AdditionalAssemblies>C:\MyVisualizers\MyVisualizers.dll;C:\MyOtherVisualizers\MyOtherVisualizers.dll</AdditionalAssemblies>
```

Some of the visualizers that the \\psi framework provides are implemented in projects/DLLs outside of PsiStudio. If desired, these visualizers can be loaded by PsiStudio via the mechanism described above. Here is a list of current projects / DLLs from \\psi that contain visualizers:

| Project | Visualizers |
| :-------- | :----------------- |
| `Microsoft.Psi.AzureKinect.Visualization.Windows.x64` | Visualizers for AzureKinect tracked bodies. |
| `Microsoft.Psi.Kinect.Visualization.Windows` | Visualizers for Kinect tracked bodies. |
| `Microsoft.Psi.LiveCharts.Visualization.Windows` | Visualizers utilizing the [LiveCharts](https://lvcharts.net/) library. |
| `Microsoft.Psi.Spatial.Euclidean.Visualization.Windows` | Visualizers for various spatial euclidean objects. |
| `Microsoft.Psi.MixedReality.Visualization.Windows` | Visualizers for mixed reality types, including hands. |
