# FFmpegKit.Net

.NET bindings for the native **FFmpegKit** library, with one API across Android, iOS and macOS.
Run FFmpeg and FFprobe commands from C#, in .NET MAUI or plain .NET for Android / iOS / macOS.

```sh
dotnet add package FFmpegKit.Net.Full.Maui   # MAUI apps: adds the app-builder wiring
dotnet add package FFmpegKit.Net.Full        # everything else
```

```csharp
using Ffmpegkit.Net;

var session = await FFmpegKit.ExecuteAsync("-i input.mov -c:v libx264 output.mp4");

if (!session.Succeeded)
    Console.WriteLine(session.Output);   // FFmpeg's console output - the error text is in here
```

Prefer exceptions? `(await FFmpegKit.ExecuteAsync(...)).EnsureSuccess()` throws an
`FFmpegExecutionException` whose message ends with the output tail. MAUI apps can also take the
API as an injectable service instead of calling statics:

```csharp
builder.UseMauiApp<App>().UseFFmpegKit();     // registers IFFmpegKit

public MainPage(IFFmpegKit ffmpeg) => _ffmpeg = ffmpeg;   // fakeable in tests
```

> If your app's own root namespace starts with `FFmpegKit` (say, `FFmpegKit.Net.Sample`), the bare
> `FFmpegKit` above resolves to your namespace instead of the class - qualify the call as
> `Ffmpegkit.Net.FFmpegKit.ExecuteAsync(...)`, as [the sample](samples/README.md) does.

## Packages

Every package below comes in eight variants - substitute `Full` for `Audio`, `FullGpl`, `Https`,
`HttpsGpl`, `Min`, `MinGpl` or `Video` depending on which FFmpeg build you need. See
[License](#license) before picking a `-Gpl` one.

| Package | What it is | Built by |
| --- | --- | --- |
| `FFmpegKit.Net.<Variant>.Maui` | MAUI wiring: `UseFFmpegKit()`/`AddFFmpegKit()` DI registration and a FilePicker helper | this repository |
| `FFmpegKit.Net.<Variant>` | The cross-platform client: `FFmpegKit`, `FFprobeKit`, `FFmpegKitConfig`, `IFFmpegKit` | this repository |
| `FFmpegKit.Net.<Variant>.Android` | The raw binding to the native FFmpegKit Android SDK | [sbokatuk/FFmpegKit.Android][ffmpegkit-android] |
| `FFmpegKit.Net.<Variant>.iOS` | The raw binding to the native FFmpegKit iOS SDK | [sbokatuk/FFmpegKit.iOS][ffmpegkit-ios] |
| `FFmpegKit.Net.<Variant>.Mac` | The raw binding to the native FFmpegKit frameworks on macOS | [sbokatuk/FFmpegKit.Mac][ffmpegkit-mac] |

Each package pulls in the one below it, so a single reference is enough. This repository only
builds the top two - the cross-platform client and the MAUI package - and depends on the platform
bindings as ordinary NuGet packages already published to nuget.org, pinned to an exact version in
[Directory.Build.props](Directory.Build.props) (`FFmpegKitAndroidPackageVersion` /
`FFmpegKitIosPackageVersion` / `FFmpegKitMacPackageVersion`). Drop to a platform binding directly
when you need something the cross-platform API does not expose - the full SDK surface is there
under `Ffmpegkit.Droid.*` (Android), `Ffmpegkit.Ios.*` (iOS) and `Ffmpegkit.Mac.*` (macOS).

## Why there is a cross-platform layer

The platform bindings are faithful, independent projections of FFmpegKit's own Java and Objective-C
APIs, and they do not resemble each other in the small print: Android cancels a session through a
static `FFmpegKit.Cancel(sessionId)`, iOS calls `session.Cancel()` on the session itself; the two
`Statistics` and `MediaInformation` types are unrelated generated classes with a parallel but not
identical shape (Android boxes some FFprobe numbers as Java `Long`s, iOS keeps everything as
`NSString`). `FFmpegKit.Net` is the layer that hides that, so an app targeting more than one platform is
not the one writing the adapter between `Ffmpegkit.Droid`, `Ffmpegkit.Ios` and `Ffmpegkit.Mac`
by hand.

The sample is the evidence: [`samples/FFmpegKit.Net.Sample`](samples) runs the same
`MainPage.xaml.cs` against both platforms, with no per-platform code at all.

## What is bound

All three platform bindings bind FFmpegKit's own API whole - `FFmpegKit`, `FFprobeKit`,
`FFmpegKitConfig`, `MediaInformation` and the rest - not just the entry points this repository's
cross-platform layer happens to cover. Where the native binaries come from, how each binding
versions itself, and how to build them from source are questions for their own repositories:
[sbokatuk/FFmpegKit.Android][ffmpegkit-android], [sbokatuk/FFmpegKit.iOS][ffmpegkit-ios] and
[sbokatuk/FFmpegKit.Mac][ffmpegkit-mac].

Android, iOS and macOS binding versions are pinned independently in
[Directory.Build.props](Directory.Build.props) and do not track each other - see that file's
comments before assuming one implies another. So the platforms can carry different FFmpeg versions:
this repository's version names the newest of them, and each release note lists them per platform.

**macOS is supported by the cross-platform client only** (`net*-macos`, via
[sbokatuk/FFmpegKit.Mac][ffmpegkit-mac]): a plain .NET for macOS or AppKit app references
`FFmpegKit.Net.<Variant>` directly and gets the same API as Android and iOS. `FFmpegKit.Net.Maui`
stays Android+iOS, because MAUI has no `net*-macos` head - its "Mac" is **Mac Catalyst, which is
not supported**: no binding publishes a Catalyst slice, and none can, since no live source ships
Catalyst binaries. The Mac repository carries its own native AppKit sample.

## Building

See [docs/BUILD.md](docs/BUILD.md). In short:

```sh
build/BuildNugets.sh    # packs the cross-platform client and the MAUI package into ./artifacts
```

Requires macOS: both packages multi-target Android, iOS and (for the client) macOS together, so restoring either needs
the iOS workload regardless of which platform's code you are exercising.

## Testing

Three tiers, described in [docs/BUILD.md](docs/BUILD.md#testing): fast desktop unit tests for the
platform-neutral logic (`dotnet test tests/FFmpegKit.Net.UnitTests`), package-shape tests over the
packed `.nupkg` files, and on-device smoke tests that run real FFmpeg commands through the
cross-platform API on an Android emulator, an iOS simulator and a macOS host - CI runs them on
every pull request as a matrix over the net8 and net10 asset sets in parallel, the two extremes of what the
packages ship.

## Troubleshooting

**A command failed - where is the error?** On the result: `session.Output` is the session's
console transcript, exactly what FFmpeg would have printed to a terminal, error text included.
`session.EnsureSuccess()` throws with the transcript's tail in the exception message. Neither
requires touching the platform binding.

**`'ExecuteAsync' does not exist in the namespace 'FFmpegKit'`.** Your app's own root namespace
starts with `FFmpegKit`, which shadows the class - qualify the call as
`Ffmpegkit.Net.FFmpegKit.ExecuteAsync(...)` or alias `using FFmpeg = Ffmpegkit.Net.FFmpegKit;`.

**Android: builds fine, crashes on load with `UnsatisfiedLinkError`.** The native binaries are
64-bit only (`arm64-v8a`, `x86_64`) and need API 24+. Set
`<SupportedOSPlatformVersion>24</SupportedOSPlatformVersion>` and don't add 32-bit
`RuntimeIdentifiers` - no FFmpegKit variant or version restores `armeabi-v7a`/`x86` support.

**iOS or macOS: warning `FFMPEGKIT001`.** The FFmpeg 8.1.3 frameworks need iOS 15.0 and macOS 11.0,
and the platform bindings warn when an app's `SupportedOSPlatformVersion` is lower. Raise it to at
least that. An app that must keep supporting iOS 12.2-14.x or macOS 10.15 has to stay on
`8.1.3.1`, whose iOS and macOS pins still carry FFmpeg 8.1.2. The Android binding uses the same
code for its API 24 check, so one `<NoWarn>FFMPEGKIT001</NoWarn>` silences all three.

**iOS on a real device, or macOS in Release: crashes with `Could not find the type 'ObjCRuntime.__Registrar__'`.**
Should not happen - the platform bindings ship a `buildTransitive` target defaulting the app to a
registrar that avoids it, and it reaches your app transitively through `FFmpegKit.Net.<Variant>`
and `FFmpegKit.Net.<Variant>.Maui`. If your app sets `<Registrar>` explicitly, that value wins.

- **iOS:** the .NET SDK issue [dotnet/macios#22071](https://github.com/dotnet/macios/issues/22071).
  The binding defaults to `Registrar=dynamic`. The iOS simulator does not reproduce the crash, so
  an app can pass simulator tests and still crash on a phone. **NativeAOT** (`PublishAot=true`)
  requires the managed static registrar, so a NativeAOT iOS app must choose its own `Registrar`
  and this crash is unfixed there until the upstream issue is. `Registrar=static` avoids it and is
  lighter than `dynamic`.
- **macOS:** the SDK's Release default, `managed-static`, crashes untrimmed and partly trimmed apps
  on SDKs without the fix for [dotnet/macios#21636](https://github.com/dotnet/macios/issues/21636).
  From Mac `8.1.3.3` the binding picks the registrar by how much the app trims: `partial-static`
  when nothing is trimmed, the SDK's own choice with `TrimMode=full` (the `dotnet new macos`
  Release setting) and for NativeAOT, and `static` when a Release build trims partly. Before that
  it was `partial-static` for every app, which failed to link trimmed Release builds with
  `_OBJC_CLASS_$_CIFilter`; see the
  [Mac 8.1.3.3 release note](https://github.com/sbokatuk/FFmpegKit.Mac/blob/main/docs/release-notes/8.1.3.3.md).

**Log or progress callbacks touch the UI and crash.** Both arrive on an FFmpegKit worker
thread. `IProgress<T>` created as `new Progress<T>(...)` on the UI thread marshals itself;
a log delegate must marshal explicitly (`MainThread.BeginInvokeOnMainThread` in MAUI).

**Files picked via FilePicker won't open on Android.** A `content://` URI is not a path - run
it through `FFmpegKitMaui.GetInputArgumentAsync(fileResult)` first (from the `.Maui` package).

## License

> This section describes what upstream states. It is not legal advice - if the distinction
> matters for your product, get it reviewed.

The C# code in this repository is MIT. **The published NuGet packages are not** - each one
transitively pulls in a platform binding that embeds native FFmpeg binaries carrying their own
copyleft terms:

| Variant suffix | Native license | SPDX expression |
| --- | --- | --- |
| `Audio`, `Full`, `Https`, `Min`, `Video` | LGPL-3.0 | `MIT AND LGPL-3.0-only` |
| `FullGpl`, `HttpsGpl`, `MinGpl` | **GPL-3.0** | `MIT AND GPL-3.0-only` |

The `-Gpl` variants enable `x264`, `x265`, `xvid` and `vidstab`, which are GPL - upstream keeps
them as separate artifacts specifically so they never contaminate the LGPL ones. **If your app is
closed-source, use a non-GPL variant.** Neither package built in this repository embeds any native
payload of its own, but each declares the same expression as whichever binding it resolves to for
a given target framework - that is what a consumer actually ends up shipping transitively.

Every package ships the texts it is covered by under `licenses/` - `LICENSE` (MIT, this
repository's code) and `LGPL-3.0.txt` or `GPL-3.0.txt` (the native binaries) - the same texts as
in this repository's [`licenses/`](licenses) folder, matching what the platform binding packages
already do.

[ffmpegkit-android]: https://github.com/sbokatuk/FFmpegKit.Android
[ffmpegkit-ios]: https://github.com/sbokatuk/FFmpegKit.iOS
[ffmpegkit-mac]: https://github.com/sbokatuk/FFmpegKit.Mac
