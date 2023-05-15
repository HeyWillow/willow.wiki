# Software Architecture

The various components and frameworks essentially come together like this:

- The root of the project is the [ESP ADF](https://github.com/espressif/esp-adf) framework. We use the ESP ADF because it enables fairly straightforward management of "audio pipelines" that we use for i2s access to the audio hardware, connection to the recorder, streaming to the inference server, and optional support of AMR-WB for audio compression. In the future for audio playback support, etc we will have additional audio playback pipelines to stream response audio, music, etc.
- The ESP ADF then uses the [ESP IDF](https://github.com/espressif/esp-idf) as a component. This is somewhat counter-intuitive as the ESP ADF depends on the ESP IDF and one would think this would be the other way around.
- We then (manually) pull in a more recent version of the [ESP-SR](https://github.com/espressif/esp-idf) framework. ESP SR is what enables the AFE (Audio Front End) that performs things such as AGC (Automatic Gain Control), etc. Additionally, it provides wake word detection, local command recognition via Multinet, etc.
- We also use various "managed components" to support things like the LCD, etc.

TODO: Make a pretty diagram/flow thing or something.

## What's with the goofy on the wire format?
Many devs are familiar with things like WebRTC. Again, due to my years in VoIP I certainly am. At first glance Willow may seem like a good application for WebRTC. Here's why it isn't:

- WebRTC is very heavy. It mandates support for things such as ICE, DTLS, etc.
- ICE often leads to long session establishment times because ICE candidates need to be collected and evaluated. Yes there is "Trickle ICE" but that's another rant for another day.
- DTLS is fairly heavy too.
- WebRTC is very cool and offers many advantages. However, most of those advantages relate to WebRTC's ability to establish bidrectional media stream flow between two previously unknown peer devices that can both be behind NAT. We don't have that issue as the streaming server is expected to either be local or at an establish address that isn't behind NAT.
- However, because we do use HTTP (currently) you can still have both devices behind NAT as long as you properly forward HTTP/HTTPS through your NAT device.
- None of this really applies if you are locally self-hosting your inference server.

So, in short, we feel that WebRTC isn't appropriate or necessary for Willow.

## Server Mode Flow
Wake word -> start recording -> stream in realtime to inference server -> VAD detects end of speech -> send end chunk -> server performs speech to text -> JSON response with text and language -> POST to configured server (currently Home Assistant) -> display speech to text results and Home Assistant command success/failure

TODO: Make a pretty diagram/flow thing or something.

## Local Mode Flow
Wake word -> Multinet -> Multinet returns detected command ID -> look up corresponding text for command -> POST to configured server (currently Home Assistant) -> display speech to text results and Home Assistant command success/failure

TODO: Make a pretty diagram/flow thing or something.

## Current Status
As of this writing (May 13 2023) Willow is based on the ADF 2.5 release. This release is fairly old and is based on IDF 4.4. There are many things to look forward to in the upcoming ADF 2.6 release which is based on ESP IDF 5.x. Support for ESP IDF 5.x has been merged in the main ADF branch and we have a Willow [branch](https://github.com/toverainc/willow/tree/kk/esp-idf5) where we have started initial work to support ADF 2.6.

We have a few outstanding issues that we feel are better off waiting for the release of ADF 2.6 before we begin work on them. We are following the progress of official ADF support for IDF 5.x and will merge our idf5 branch when we feel it is ready.