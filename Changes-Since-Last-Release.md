The following are changes that have been made in [the Github repository](https://github.com/microsoft/psi) since the [last release](Release-Notes). These changes are _not_ yet reflected in the currently published NuGet packages.

* [Filling out and making symmetric our VOs and adapters for 3D points, lines, and rectangles.](https://github.com/microsoft/psi/commit/03880fd428a56c90c87fc7dc159fc194484fd1e9)
* [More visualization adapters for rectangles, and renamed `ListRectangleAdapter.cs` to `RectangleListAdapter.cs`](https://github.com/microsoft/psi/commit/07238c67732fdfaffa0814d3ef588005633f6d68)
* [Bug fixes for delay in `RelativeTimeWindow` and truncation in `StreamEnumerable<T>`](https://github.com/microsoft/psi/commit/c3dcbb65628b65d6ea58a825c65d8b9e753e0bd3)
* [Bug fix where saving annotations in PsiStudio would occasionally crash](https://github.com/microsoft/psi/commit/1167bc6f628aaca7746da127405fd38a2a210b06)
* [Bug fix for correctly handling Nullable<T> in Expand Members](https://github.com/microsoft/psi/commit/81bb9c17161c311ec2cc7ac418c707fe2202a1e9)
* [Encoded image bugfix -- entire underlying `MemoryStream` buffer being serialized/persisted](https://github.com/microsoft/psi/commit/23b6cc2579bb0ea9523702282c97468abfb5bbb9)
* [Implemented Wired Hardware Sync for Azure Kinect Sensors](https://github.com/microsoft/psi/commit/78f9daf7ce710662d716e10ec8ceb89fb771169f)
* [Fixed bug where `FromImage()` would crash since it doesn't support 8bpp](https://github.com/microsoft/psi/commit/b89b76a91026a99a9b5f532d99a34790a43959ba)
* [Moved `StreamMetadataBase` to `Microsoft.Psi` namespace](https://github.com/microsoft/psi/commit/f8ba4050d9c8626d13e68b2baebf81ee3dcf383f)
* [Removed sample projects](https://github.com/microsoft/psi/commit/8af87af735dd7dd3602848f046869bdb766df4d9) - These have moved to a separate [Psi Samples repository](https://github.com/microsoft/psi-samples).
* [Moved api docs to DocFX](https://github.com/microsoft/psi/commit/c7acd2b43aa748c8b64e92925bd14d6c3be02d8c) and [Added DocFX build project](https://github.com/microsoft/psi/commit/c604fff9d3da84b4bf56aeb01bda2b3718381bb1)