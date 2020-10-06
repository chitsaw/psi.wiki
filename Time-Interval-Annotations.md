This document provides an introduction to performing time interval annotations in Platform for Situated Intelligence Studio. It explains how to construct your own annotation schemas and definitions, and how to create annotation streams. The tutorial is structured in the following sections:

1. [**Overview**](#Overview): explains the capabilities of the annotations system in PsiStudio.
2. [**Unrestricted Annotation Schema**](#UnrestrictedAnnotationSchema): explains the structure of unrestricted annotation schemas.
3. [**Finite Annotation Schema**](#FiniteAnnotationSchema): explains the structure of finite annotation schemas.
4. [**Annotation Definition**](#AnnotationDefinition): explains the structure of an annotation definition JSON document.
5. [**Creating an Annotation Stream**](#CreatingAnAnnotationStream): explains how to create a new annotation stream in PsiStudio.
6. [**Annotation Editing**](#AnnotationEditing): explains how to add, edit, and delete annotations in PsiStudio.
7. [**Saving Changes**](#SavingChanges): explains how to save your changes after editing.

<a name="Overview"></a>

## 1. Overview

Platform for Situated Intelligence Studio (or PsiStudio) enables the creation of time interval annotations, that is, annotated temporal events with specified start and end times. Time interval annotations may contain any number of _tracks_, and each track may use its own annotation schema. for example, the image below illustrates temporal annotations performed to identify utterances, together with their transcript (in the first track), and valence (in the second track).

![Annotations (loading a store)](Annotations.Example.png)

Psistudio supports both _unrestricted_ annotation schemas, in which the set of possible values an annotation might take is infinite - such as the transcriptions above, as well as _finite_ annotation scehmas, where the set of possible values an annotation may take is known a priori - such as the valence above, which can have one of three possible values: _positive_, _negative_, or _neutral_.

<a name="UnrestrictedAnnotationSchema"></a>

## 2. Unrestricted Annotation Schema

An unrestricted annotation schema is one where no constraints are imposed on the possible values that an instance of the annotation schema may take. Annotation schemas can be defined in `.json` files, and an example of an unrestricted annotation schema object useful for performing transcriptions is shown below.

``` json
{
    "$type": "Microsoft.Psi.Data.Annotations.AnnotationSchema`1[[System.String, mscorlib]], Microsoft.Psi.Data",
    "Name": "TranscriptSchema",
    "IsFiniteAnnotationSchema": false,
    "DefaultValue": "Hello World",
    "Metadata": {
        "BorderColor": "LightSkyBlue",
        "FillColor": "Cyan",
        "TextColor": "Blue",
        "BorderWidth": 1.0
    }
}
 ```

The _$type_ property specifies the type of the annotation schema, all PsiStudio annotation schemas must derive from the generic `Microsoft.Psi.Data.Annotations.AnnotationSchema<T>`. In this case our schema is of type `Microsoft.Psi.Data.Annotations.AnnotationSchema<string>`, which is to say, each value in this annotation schema will be of type `System.String`. Since this is an unrestricted annotation schema, instances of this annotation schema may contain any System.String.

Next, the _Name_ property specifies the name of this annotation schema definition.

The _Default Value_ property indicates the default value that a newly created instance of this schema should take. In this case, whenever we add a new annotation in PsiStudio its initial value will be "Hello World".

The _Metadata_ object allows us to specify several visual properties, including border color, border width, fill color, and text color of the time interval annotations that are created using this schema.

Finally, the _IsFiniteAnnotationSchema_ property specifies whether or not this annotation schema is finite. In the next section we discuss how finite annotation schemas differ from unrestricted schemas.

<a name="FiniteAnnotationSchema"></a>

## 3. Finite Annotation Schema

A finite annotation schema is one where the set of valid values an annotation may take is finite and known a priori. An example of a finite annotation schema definition used to characterize the valence of an utterance as _positive_, _negative_, or _neutral_ is shown below:

``` json
{
	"$type": "Microsoft.Psi.Data.Annotations.FiniteAnnotationSchema`1[[System.String, mscorlib]], Microsoft.Psi.Data",
	"Name": "ValenceSchema",
	"IsFiniteAnnotationSchema": true,
	"DefaultValue": "Neutral",
	"Metadata": {
		"BorderColor": "LightGray",
		"FillColor": "DarkGray",
		"TextColor": "White",
		"BorderWidth": 1.0
	},
	"SchemaValues": [{
			"Value": "Negative"
		},
		{
			"Value": "Neutral"
		},
		{
			"Value": "Positive",
			"Metadata": {
				"BorderColor": "Red",
				"FillColor": "Red",
				"TextColor": "White",
				"BorderWidth": 1.0
			}
		}
	]
}
```

This JSON is very similar to the unrestricted annotation schema we defined in the previous section, but with a few differences.

The _$type_ property for a finite annotation schema must derive from `Microsoft.Psi.Data.Annotations.FiniteAnnotationSchema<T>`, and in this case our schema is of type `Microsoft.Psi.Data.Annotations.FiniteAnnotationSchema<string>`.

The _IsfiniteAnnotationSchema_ flag is set to _true_ for a finite annotation schema.

Most importantly, the _SchemaValues_ object defines all the possible values for an instance of a finite annotation schema. An instance of this schema may only take on one of the values defined by the SchemaValues object.  In this case we have three possible (or valid) values; _Negative_, _Neutral_, and _Positive_. Note also that we have defined the color scheme for this finite annotation schema with the _Metadata_ object in the same way as we did before - this specifies the default visual properties an annotation will use. Notice that we can also define a _Metadata_ object for each of the individual values. This metadata will override the default. In this case, for the annotations where the valence is _Positive_, we've defined a separate color scheme so that positive values will stand out when we visualize the annotations stream in PsiStudio, as shown below.

<a name="AnnotationDefinition"></a>

## 4. Annotation Definition

An _annotation definition_ is the complete definition of an annotation scheme and can contain any number of _tracks_ contained by a single annotation instance.  The structure of an annotation definition JSON file is shown below:

``` json
{
    "Name": "<Annotation Definition Name>",
    "SchemaDefinitions": [{
            "Name": "<TrackName1>",
            "Schema": <AnnotationSchema1>
        }, {
            "Name": "<TrackName2>",
            "Schema": <AnnotationSchema2>
        },
        ...
           {
            "Name": "<TrackNameN>",
            "Schema": <AnnotationSchemaN>
        },
    ]
}
```
Generally, the top-level _Name_ property would be the same as the filename of the JSON file on disk. This is followed by the `SchemaDefinitions` collection, and each object in this collection has a track name followed by the annotation schema defined for the track.

We're going to create a two track annotation definition named `TestDefinition` in a file called `TestDefinition.pad` (all annotation definition files should have the `.pad` extension). The first track will be named `Transcript` and will use the `TranscriptSchema` we defined above. The second track will be named `Valence` and will use the `ValenceSchema` we defined above.

Putting everything together we end up with a complete annotation definition as follows:

``` json
{
    "Name": "TestDefinition",
    "SchemaDefinitions": [{
            "Name": "Transcript",
            "Schema": {
                "$type": "Microsoft.Psi.Data.Annotations.AnnotationSchema`1[[System.String, mscorlib]], Microsoft.Psi.Data",
                "Name": "TranscriptSchema",
                "IsFiniteAnnotationSchema": false,
                "DefaultValue": "Hello World",
                "Metadata": {
                    "BorderColor": "LightSkyBlue",
                    "FillColor": "Cyan",
                    "TextColor": "Blue",
                    "BorderWidth": 1.0
                }
            }
        },
        {
            "Name": "Valence",
            "Schema": {
                "$type": "Microsoft.Psi.Data.Annotations.FiniteAnnotationSchema`1[[System.String, mscorlib]], Microsoft.Psi.Data",
                "Name": "ValenceSchema",
                "IsFiniteAnnotationSchema": true,
                "DefaultValue": "Neutral",
                "Metadata": {
                    "BorderColor": "LightGray",
                    "FillColor": "DarkGray",
                    "TextColor": "White",
                    "BorderWidth": 1.0
                },
                "SchemaValues": [{
                        "Value": "Negative"
                    },
                    {
                        "Value": "Neutral"
                    },
                    {
                        "Value": "Positive",
                        "Metadata": {
                            "BorderColor": "Red",
                            "FillColor": "Red",
                            "TextColor": "White",
                            "BorderWidth": 1.0
                        }
                    }
                ]
            }
        }
    ]
}
```

When PsiStudio starts up, it scans a subfolder of the Windows _MyDocuments_ special folder (usually located in `c:\Users\<User>\Documents\PsiStudio\AnnotationDefinitions`) for annotation definition files, i.e. files with the `.pad` extension, and will automatically load into memory any that it finds.  If you've previously run PsiStudio at least once then this directory will already exist, but if not you should create it now.

Next, paste the above annotation definition into a text editor such as _Notepad_ and save the file to the above directory with the filename `TestDefinition.pad`.

Since PsiStudio only scans this directory at startup, if you already have PsiStudio running you should shut it down and restart so that this annotation definition is loaded.

<a name="CreatingAnAnnotationStream"></a>

## 5. Creating an Annotation Stream

Now we need an existing store to annotate against. For this example we're going to use the store we created in the [Psi Studio](Psi-Studio) sample, so start up PsiStudio and load that store. Drag the _Audio_ stream into the visualization canvas, and then drag the _Voice Activity_ stream into the same panel, as we're going to be annotating this audio stream using the voice activity detector messages to easily set the edges of our annotation events. PsiStudio should now look like this:

![Annotations (loading a store)](Annotations.Start.png)

Now click the _Create Annotations Stream_ button to launch the _Add Annotation Stream_ dialog, it will look like the image below. There is a very important notice at the top of this dialog that should be explained. When \\psi writes streams to a store, all the messages from all of the streams are written in an interleaved fashion, as they arrive, to maximize throughput. As a consequence however, when PsiStudio needs to save the changes to a single stream to the store, it must read and then rewrite ALL the streams in the entire store. If the store is large or contains many streams, this save operation could take a very long time. For this reason, we recommend that you store your annotation streams in their own store (which generally will be small in size.)

![Annotations (create an annotation stream)](Annotations.AddAnnotationStream.png)

In the _Stream Name_ field, write `Annotations`, then select the _Create in new partition_ option button. The dialog will now change to look like the image below.

![Annotations (create annotations in new store)](Annotations.AddAnnotationInNewStore.png)

Give your new store a name and a path and then click _OK_ to close the dialog and continue.  You should see a new store in the dataset named _AnnotationsTest_ containing a single annotations stream named _Annotations_.

![Annotations (annotations store added)](Annotations.StoreAdded.png)

If you now drag the _Annotations_ stream into an empty area of the visualization canvas you should see a new timeline panel containing the _Annotations_ stream.  We haven't added any annotations yet, so the timeline panel will be blank.

![Annotations (empty annotations stream)](Annotations.EmptyAnnotationsStream.png)

<a name="AnnotationEditing"></a>

## 6. Annotation Editing

### 6.1 Adding Annotations

To add a time interval annotation, we first create a selection that will define the start and end times of the annotation event.  If necessary, use the mouse scroll wheel to zoom in to an interesting area of the streams. Then, while holding the SHIFT key, left-click where you want the annotation event to start; a green _Selection Start_ marker will be dropped where you clicked. Now, while again holding the SHIFT key, right-click where you want the annotation to end; a red _Selection End_ marker will be dropped where you clicked.

![Annotations (selection region)](Annotations.SelectionRegion.png)

Now, in the timeline panel that contains the empty annotations stream, right click somewhere within the selection region and from the context menu select _Add Annotation_. A new annotation will be created between the start and end markers, with the default values in each track as specified by the schema.

Repeat the above steps a couple more times to create several annotations. Your stream should now look like the image below.

![Annotations (add annotations)](Annotations.AddAnnotations.png)

If you wish to set the start and end times of your annotations exactly on corresponding message times of one of the stores in the stream, then you can do the following. First use the mouse scroll wheel to zoom into an area of the timeline where the voice activity value transitions from 0 to 1. Now, click on the _Voice Activity_ stream in the _Layout_ tab to display its properties on the right of PsiStudio and change the _Marker Style_ property to _Circle_. This will add a small marker to the voice activity plot for each message in the stream. Finally, right-click on the _Voice Activity_ stream in the _Layout_ tab and from the context menu select _Snap to Stream_.  Notice that the icon for this stream now changes to indicate that we are snapping the cursor to this stream.  If you then move the mouse over the voice activity stream in the timeline panel you should see that the timeline cursor now snaps from one message to the next as you move the mouse.

![Annotations (snap to stream)](Annotations.SnapToStream.png)

### 6.2 Editing Annotations

Currently all of our annotations have a _Transcript_ value of `Hello World` and a _Valence_ value of `Neutral`, so we need to start setting the correct values. Click on one of the annotations and its properties will be displayed in the _Properties_ tab on the right. Notice that the _StartTime_ and _EndTime_ properties are displayed for the annotation as well as the current values for each track. Recall that the _Transcript_ track is an unrestricted string annotation, so its value can be edited via a simple textbox. Changing the text of this property will be immediately reflected in the annotation itself. The _Valence_ property, however, is a finite annotation, so it is rendered as a dropdown combobox. If you click on the current value you can select the appropriate value from the list of possible values in the dropdown. Recall also that we used a custom _Metadata_ scheme for the `Positive` value of _Valence_, and setting the value to positive results in that track of the annotation instance taking on this color scheme. You can also right-click directly on an annotation and set the value from the resulting context menu.

![Annotations (annotation values)](Annotations.Values.png)

You can also adjust the start or end time of a time interval annotation after you have created it. Hover the mouse over one of the edges of the annotation and the mouse cursor will change to indicate the annotation instance can be resized. You can then click and drag the edge of the annotation to a new time (if the cursor is set to snap to the messages in a certain stream, it will do so throughout moving and adjusting the edge of the annotation). Time interval annotations are constrained to be non-overlapping, so you can drag the edge of an annotation instance no further than the edge of an adjacent annotation instance.

![Annotations (drag annotation edge)](Annotations.DragAnnotationEdge.png)

Once you've dragged the edge of an annotation instance so that it touches the edge of an adjacent annotation instance, these two edges become "locked" to each other. If you subsequently use the mouse to drag this common edge, then the edges of both annotation instances will be dragged so that they stay locked together. If you wish to "unlock" these two annotation edges, hold down the ALT key before dragging and they will separate.

### 6.2 Deleting Annotations

To delete an annotation, right-click on it and select _Delete Annotation_ from the context menu.

<a name="SavingChanges"></a>

## 7. Saving Changes

If you have made any changes to an annotation stream, then in the _Datasets_ tab an asterisk will appear next to the annotation stream that was editied, and also next to the partition that contains the annotation stream that was edited to denote that there are unsaved changes. Recall that the partition represents the physical store on disk, so the partition name is decorated with an asterisk to indicate that the entire store will be rewritten when you save.

![Annotations (unsaved changes)](Annotations.UnsavedChanges.png)

To save your changes to disk, right-click on the _Annotations Test_ partition node in the _Datasets_ tab and from the context menu select _Save Changes_. A progress dialog will apprear while the store is rewritten with the changes you have made and will close once the save operation has completed.


