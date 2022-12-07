This document contains a [**list of components**](#ListOfComponents) available in the Platform for Situated Intelligence repository, as well as [**pointers to other third-party repositories**](#ThirdParty) containing other Platform for Situated Intelligence components.

<a name="ListOfComponents"></a>

## 1. Components in the \psi Repository

The table below contains the list of \psi components that are available in the current release, together with the namespace in which the component can be found (in general, the NuGet packages in which you can find the component follow the same naming convention, potentially with additional platform suffixes)

| Name / Namespace | Description | Windows | Linux |
| :--- | :---- | :-----: | :----: |
| <h3>Sensors</h3> | | | |
| __AudioCapture__ <br> Microsoft.Psi.Audio | Component that captures and streams audio from an input device such as a microphone |	AnyCPU | Yes |
| __MediaCapture__ <br> Microsoft.Psi.Media | Component that captures and streams video and audio from a video camera (audio is currently supported only on the Windows version) | X64 | Yes |
| __WindowCapture__ <br> Microsoft.Psi.Media | Component that captures and streams screen shots of a window specified by a window handle to a stream of `Shared<Image>` (defaults to primary screen) | X64 | No |
| __VisualCapture__ <br> Microsoft.Psi.Media | Component that captures and streams renderings of a specified `System.Windows.Media.Visual` to a stream of `Shared<Image>` | X64 | No |
| __RealSenseSensor__ <br> Microsoft.Psi.RealSense |	Component that captures and streams video and depth from an Intel RealSense camera | X64 | No | 
| __AzureKinectSensor__ <br> Microsoft.Psi.AzureKinect| Component that captures and streams information (video, depth, IMU, tracked bodies etc.) from an Azure Kinect sensor | x64 | Yes | 
| __AzureKinectBodyTracker__ <br> Microsoft.Psi.AzureKinect | Component that performs body tracking from the depth/IR images captured by the Azure Kinect sensor. | x64 | Yes | 
| __KinectSensor__ <br> Microsoft.Psi.Kinect| Component that captures and streams information (video, depth, audio, tracked bodies, etc.) from a Kinect One (v2) sensor | AnyCPU | No | 
| <h3>File sources</h3> | | | |
| __FFMPEGMediaSource__ <br> Microsoft.Psi.Media | Component that streams video and audio from an MPEG file | No | Yes | 
| __MediaSource__ <br> Microsoft.Psi.Media | Component that streams video and audio from a media file | X64 | No |
| __WaveFileAudioSource__ <br> Microsoft.Psi.Audio | Component that streams audio from a WAVE file | AnyCPU | Yes |
| __WaveStreamSampleSource__ <br> Microsoft.Psi.Audio | Component that streams audio from a System.IO.Stream when triggered by a boolean input stream. | AnyCPU | Yes |
| __File writers__ | | | |
| __WaveFileWriter__ <br> Microsoft.Psi.Audio | Component that writes an audio stream into a WAVE file | AnyCPU | Yes |
| __MPEG4Writer__ <br> Microsoft.Psi.Media | Component that writes video and audio streams into an MPEG-4 file | X64 | No |
| <h3>Imaging</h3> | | | |
| __DepthImageEncoder__ <br> Microsoft.Psi.Imaging | Component that encodes a depth image using a specified encoder (e.g. PNG) | AnyCPU | Yes |
| __ImageEncoder__ <br> Microsoft.Psi.Imaging | Component that encodes an image using a specified encoder (e.g. JPEG, PNG, GZip) | AnyCPU | Yes |
| __DepthImageDecoder__ <br> Microsoft.Psi.Imaging | Component that decodes a depth image using a specified decoder (e.g. JPEG, PNG, GZip) | AnyCPU | Yes |
| __ImageDecoder__ <br> Microsoft.Psi.Imaging | Component that decodes an image using a specified decoder (e.g. JPEG, PNG) | AnyCPU | Yes |
| __ImageTransformer__ <br> Microsoft.Psi.Imaging | Component that transforms an image given a specified transformer | AnyCPU | Yes |
| <h3>Vision</h3> | | | |
| __ImageAnalyzer__ <br> Microsoft.Psi.CognitiveServices.Vision | Component that performs image analysis via [Microsoft Cognitive Services Vision API](https://azure.microsoft.com/en-us/services/cognitive-services/computer-vision/). | AnyCPU | No |
| __FaceRecognizer__ <br> Microsoft.Psi.CognitiveServices.Face | Component that performs face recognition via [Microsoft Cognitive Services Face API](https://azure.microsoft.com/en-us/services/cognitive-services/face/). | AnyCPU | No |
| <h3>Machine Learning</h3>| | | |
| __OnnxModelRunner__ <br> Microsoft.Psi.Onnx | Component that runs an ONNX model. | AnyCPU | Yes |
| __TinyYoloV2OnnxModelRunner__ <br> Microsoft.Psi.Onnx | Component that runs the Tiny Yolo V2 object detection model. | AnyCPU | Yes |
| __ImageNetModelRunner__ <br> Microsoft.Psi.Onnx | Component that runs an ImageNet image classification model. | AnyCPU | Yes |
| <h3>Audio processing</h3> | | | |
| __AudioResampler__ <br> Microsoft.Psi.Audio | Component that resamples an audio stream into a different format | AnyCPU | No |
| __AcousticFeaturesExtractor__ <br> Microsoft.Psi.Audio | Component that extracts acoustic features (e.g. LogEnergy, ZeroCrossing, FFT) from an audio stream | AnyCPU | Yes |
| <h3>Speech processing</h3> | | | |
| __SystemVoiceActivityDetector__ <br> Microsoft.Psi.Speech | Component that performs voice activity detection by using the desktop speech recognition engine from `System.Speech__ | AnyCPU | No | 
| __SimpleVoiceActivityDetector__ <br> Microsoft.Psi.Speech | Component that performs voice activity detection via a simple heuristic using the energy in the audio stream | AnyCPU | Yes |
| __SystemSpeechRecognizer__ <br> Microsoft.Psi.Speech | Component that performs speech recognition using the desktop speech recognition engine from `System.Speech`. | AnyCPU | No | 
| __SystemSpeechIntentDetector__ <br> Microsoft.Psi.Speech | Component that performs grammar-based intent detection using the desktop speech recognition engine from `System.Speech`. | AnyCPU | No |
| __MicrosoftSpeechRecognizer__ <br> Microsoft.Psi.MicrosoftSpeech | <div style="color:red;font-weight:bold">[DEPRECATED]</div> Component that performs speech recognition using the Microsoft Speech Platform SDK. | AnyCPU | No |
| __MicrosoftSpeechIntentDetector__ <br> Microsoft.Psi.MicrosoftSpeech | <div style="color:red;font-weight:bold">[DEPRECATED]</div> Component that performs grammar-based intent detection using the speech recognition engine from the Microsoft Speech Platform SDK. | AnyCPU | No |
| __AzureSpeechRecognizer__ <br> Microsoft.Psi.CognitiveServices.Speech | Component that performs speech recognition using the [Microsoft Cognitive Services Speech to Text Service](https://azure.microsoft.com/en-us/services/cognitive-services/speech/). | AnyCPU | Yes |
| __LUISIntentDetector__ <br> Microsoft.Psi.CognitiveServices.Language | Component that performs intent detection and entity extraction using the [Microsoft Cognitive Services LUIS API](https://www.luis.ai/). | AnyCPU | Yes |
| __PersonalityChat__ <br> Microsoft.Psi.CognitiveServices.Language | Component that generates dialogue responses to textual inputs using the [Microsoft Cognitive Services Personality Chat API](https://labs.cognitive.microsoft.com/en-us/project-personality-chat). | AnyCPU | Yes |
| __BingSpeechRecognizer__ <br> Microsoft.Psi.CognitiveServices.Speech | <div style="color:red;font-weight:bold">[DEPRECATED]</div> Component that performs speech recognition using the [Microsoft Cognitive Services Bing Speech API](https://docs.microsoft.com/en-us/azure/cognitive-services/Speech). | AnyCPU | Yes |
| <h3>Calibration</h3>| | | |
| __ProjectTo3D__ <br> Microsoft.Psi.Calibration | Component that projects 2D color-space points into 3D camera-space points in the depth camera's coordinate system. | AnyCPU | Yes |
| <h3>Output</h3> | | | |
| __AudioPlayer__ <br> Microsoft.Psi.Audio | Component that plays back an audio stream to an output device such as the speakers. | AnyCPU | Yes |
| __SystemSpeechSynthesizer__ <br> Microsoft.Psi.Speech | Component that performs speech synthesis via the desktop speech synthesis engine from `System.Speech`. | AnyCPU | No |
| <h3>Remoting</h3>| | | |
| __RemoteExporter__ <br> Microsoft.Psi.Remoting | Component that acts as an exporter for remoting streams over a network transport. | AnyCPU | Yes |
| __RemoteImporter__ <br> Microsoft.Psi.Remoting | Component that acts as an importer for remoting streams over a network transport. | AnyCPU | Yes |
| __RemoteClockExporter__ <br> Microsoft.Psi.Remoting | Component that exports pipeline clock information over TCP to enable synchronization. | AnyCPU | Yes |
| __RemoteClockImporter__ <br> Microsoft.Psi.Remoting | Component that imports pipeline clock information over TCP to enable synchronization. | AnyCPU | Yes |
| <h3>Interop</h3>| | | |
| __FileWriter__ <br> Microsoft.Psi.Interop | Component that writes persisted files. | AnyCPU | Yes |
| __FileSource__ <br> Microsoft.Psi.Interop | Component that reads persisted files. | AnyCPU | Yes |
| __NetMQWriter__ <br> Microsoft.Psi.Interop | Component that publishes to NetMQ (ZeroMQ) topics. | AnyCPU | Yes |
| __NetMQSource__ <br> Microsoft.Psi.Interop | Component that subscribes to NetMQ (ZeroMQ) topics. | AnyCPU | Yes |
| __TcpWriter__ <br> Microsoft.Psi.Interop | Component that serializes and writes messages to a remote server over TCP. | AnyCPU | Yes |
| __TcpSource__ <br> Microsoft.Psi.Interop | Component that reads and deserializes from a remote server over TCP. | AnyCPU | Yes |
| <h3>Mixed Reality</h3>| | | |
| __PhotoVideoCamera__ <br> Microsoft.Psi.MixedReality.MediaCapture | Component that captures and streams RGB images from the mixed reality device's PV (photo-video) camera. | UWP | No |
| __Microphone__ <br> Microsoft.Psi.MixedReality.MediaCapture | Component that captures and streams audio from the mixed reality device's microphone. | UWP | No |
| __SceneUnderstanding__ <br> Microsoft.Psi.MixedReality | Component that captures and streams [Scene Understanding](https://docs.microsoft.com/en-us/windows/mixed-reality/design/scene-understanding) information. | UWP | No |
| __HandsSensor__ <br> Microsoft.Psi.MixedReality.OpenXR | Component that provides access to the user's hand poses via OpenXR. | AnyCPU | No |
| __GazeSensor__ <br> Microsoft.Psi.MixedReality.WinRT | Component that tracks the user's head and gaze poses | UWP | No |
| __DepthCamera__ <br> Microsoft.Psi.MixedReality.ResearchMode | Component that captures and streams depth images from the mixed reality device's depth camera. | UWP | No |
| __VisibleLightCamera__ <br> Microsoft.Psi.MixedReality.ResearchMode | Component that captures and streams grayscale images from the mixed reality device's visible light cameras. | UWP | No |
| __Gyroscope__ <br> Microsoft.Psi.MixedReality.ResearchMode | Component that captures and streams a mixed reality device's gyroscope data. | UWP | No |
| __Accelerometer__ <br> Microsoft.Psi.MixedReality.ResearchMode | Component that captures and streams a mixed reality device's accelerometer data. | UWP | No |
| __Magnetometer__ <br> Microsoft.Psi.MixedReality.ResearchMode | Component that captures and streams a mixed reality device's magnetometer data. | UWP | No |
| __Microphone__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that captures and streams audio from the mixed reality device's microphone. | AnyCPU | No |
| __HeadSensor__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that tracks the user's head pose. | AnyCPU | No |
| __EyesSensor__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that tracks the user's eye gaze. | AnyCPU | No |
| __HandsSensor__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that tracks the user's hand poses. | AnyCPU | No |
| __Handle__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that implements a moveable StereoKit UI handle. | AnyCPU | No |
| __SpatialSound__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that renders audio at a particular 3D location. | AnyCPU | No |
| __MeshRenderer__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that renders a single StereoKit mesh. | AnyCPU | No |
| __Mesh3DRenderer__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that renders a `Mesh3D` using StereoKit. | AnyCPU | No |
| __Rectangle3DRenderer__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that renders a `Rectangle3D` using StereoKit. | AnyCPU | No |
| __Box3DRenderer__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that renders a `Box3D` using StereoKit. | AnyCPU | No |
| __EncodedImageRectangle3DRenderer__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that renders an encoded image placed on a `Rectangle3D` using StereoKit. | AnyCPU | No |
| __TextRenderer__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that renders text on a billboard using StereoKit. | AnyCPU | No |
| __HandsRenderer__ <br> Microsoft.Psi.MixedReality.StereoKit | Component that controls how StereoKit renders the user's hands. | AnyCPU | No |

<a name="ThirdParty"></a>

## 2. Repositories with Components by Third Parties

You might also be interested in exploring the repositories below containing components for the Platform for Situated Intelligence ecosystem written by third parties, not affiliated with Microsoft. Microsoft makes NO WARRANTIES about these components, including about their usability or reliability.

| Repo | Description |
| :-- | :-- |
| https://github.com/bsu-slim/psi-components | Components developed by the [SLIM research group](https://coen.boisestate.edu/slim/) at Boise State University. |
| https://github.com/CMU-TBD/TBD.Psi.Components | Components developed by the [Transportation, Bots, & Disability Lab](tbd.ri.cmu.edu) at the Carnegie Mellon University. |