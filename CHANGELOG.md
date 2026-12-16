# Changelog

All notable changes to the AndroidMeetingSDK are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/).

## [1.3.29] - 2026-12-15 (build 26.12.11.197)

### Changes / Fixes
- Fix potential heap corruption in audio and video libraries

## [1.3.27] - 2026-12-11 (build 26.9.1.181)

### Changes / Fixes
- No changes, increment version to match other platform SDKs

## [1.3.26] - 2026-11-24

### Changes / Fixes
- No changes, increment version to match other platform SDKs

## [1.3.25] - 2026-07-18

### Changes / Fixes
- No changes, increment version to match other platform SDKs

## [1.3.24] - 2026-06-15

### Changes / Fixes
- Fix intermittent crash during joining meeting
- Fix issue with black preview feed
- Fix issue with incoming video frames getting transparent (white-ish)

## [1.3.23] - 2026-06-11

### Changes / Fixes
- Fix intermittent crash during frame publishing caused by resizing video (camera resolution)
- Fix intermittent crash during device list fetching

## [1.3.22] - 2026-06-05

### Changes / Fixes
- Updated JSON serialization and deserialization for ModeratorSDK

## [1.3.21] - 2026-05-12

### Changes / Fixes
- Enhanced frame handling performance within the underlying video library and optimized SDK publishing

## [1.3.20] - 2026-04-01

### Changes / Fixes
- PTZ Control and info enhancements, to support better remote and local control

## [1.3.19.1] - 2026-03-17

### Changes / Fixes
- Added sanity checks and memory alignment for in memory sharing feature.
- Fixed returned frame size for in memory sharing feature

## [1.3.19] - 2026-03-10

### Changes / Fixes
- Fixed in memory sharing crashing and RGB sharing support

## [1.3.18.1] - 2026-02-25

### Changes / Fixes
- Fixed issue with ModeratorSDK commands publishing to meeting

## [1.3.18] - 2025-11-25

### Changes / Fixes
- FFmpeg version upgrade to 8.0
- Android 16KB support
- Provide API to set userAgent from client side for internal https requests

## [1.3.17] - 2025-10-14

### Changes / Fixes
- Fixed crash in underlying video library

## [1.3.16] - 2025-08-24

### Changes / Fixes
- Added mute / unmute callback for local participant
- Added moderator disabled device callback
- Updated Moderator SDK to work in request - response mode to avoid waiting for
  response from client
- Updated Moderator SDK to send request status instead of failure only
- BREAKING: participantAmplitudeChanged is no longer sent when local user got
  microphone enabled / disabled
- BREAKING: ModeratorSDK delegate no longer uses callbacks for onRequest
  methods. Instead `requestId` is passed to client and should be used later with
  sendModeratorResponse

## [1.3.15] - 2025-07-17

### Changes / Fixes
- Fix high memory usage when reported resolution is negative
- Fix GETROOT timeout that occurs after system suspend and resume

## [1.3.14] - 2025-07-11

### Changes / Fixes
- Added `participantAmplitudeChanged` notification when local participant is muted / unmuted
- Added `deviceListUpdated` notification when local participant is muted / unmuted
- Fixed loss, jitter and network bars values for network conditions update
- Fixed check if local participant is moderator
- Android SDK version increment to match other platforms

## [1.3.11] - 2025-04-22

### Changes / Fixes
- Moderator SDK commands support for Android

## [1.3.10] - 2025-03-26

### Changes / Fixes
- Fixed crash during network conditions processing
- Fixed issue with Android rotation for Android versions < 12
- Enhance NAT traversal logging for IGAudio in IGVideo
- Update SDK logging to close file on name change

## [1.3.9] - 2025-01-31

### Changes / Fixes
- Update of dependency libraries.
- Network statistics codec profile name fix

## [1.3.8] - 2025-01-16

### Changes / Fixes
- Fixed crash during join to meeting

## [1.3.7] - 2025-01-10

### Changes / Fixes
- Correct AudioStreamCondition and VideoStreamCondition member types

## [1.3.6] - 2025-01-08

### Changes / Fixes
- Update logging to open file once and flush content after full log message has been written to filestream

## [1.3.5] - 2024-12-12

### Changes / Fixes
- Updated Audio and Video library dependencies
- Corrected Network Stats types and added streamId
- Fixed issue with displaying camera buffer on Android device rotation
- Added configuration capability to Audio and Video

## [1.3.3] - 2024-11-28

### Changes / Fixes
- No changes, increment version to match other platform SDKs

## [1.3.1] - 2024-11-05

### API Changes
Added new callbacks for audio and video network conditions.

```cpp
public void audioConditionUpdate(AudioCondition ac);
public void videoConditionUpdate(VideoCondition ac);
```

Added dedicated objects for conditions data:

`AudioCondition` – represents general audio network condition and contains data for audio
streams

`AudioStreamCondition` - represents audio stream specific network conditions

`VideoCondition` - represents general video network condition and contains data for video streams

`VideoStreamCondition` - represents video stream specific network conditions

### Changes / Fixes
- Minor fixes in jni layer for typing (int32_t and int64_t objects).

### Known Issues
- Same as in v1.3.0

## [1.3.0] - 2024-10-03

### API Changes
Added APIs to allow for an “Image Capture” device. This is a device that the application
“creates” with an API call by specifying a directory to which image files can be written to (via
a new API call) and from which the underlying video engine can read image files to be sent
up into a meeting.

```cpp
public static int enableImageCapture(String displayName, String directory, String mode)
```

Asks the SDK to create a new image device. The `displayName` parameter is the
name that will appear in the corresponding `VideoInfo siteName` field for this
stream. The `directory` parameter is an absolute path to a directory on the
local device that can be written to. This absolute path **must** contain a
trailing directory separator. The `mode` parameter is a screen sharing mode to
be used for this stream (such as “BEST SCREEN”).

Returns an integer ID to be used with other API calls that need to reference
this device. Successful execution of this API call will generate an immediate
`participantVideoAdded` callback for this user in all applications connected to
the meeting.

```cpp
public static boolean disableImageCapture(int deviceId)
```

Disables a previously created image capture device. The `deviceId` parameter is
the identifier returned by the corresponding call to `enableImageCaptureDevice`
(which created this capture device). Returns a `boolean` indicating whether or
not the call was successful.

```cpp
public static boolean imageCapturePutImage(int deviceId, byte [] imageBuffer, int width, int height, int size)
```

Send a YUV420P image into the meeting for the specified device. The `deviceId`
parameter is the identifier returned by the call to `enableImageCaptureDevice`
the application used to create the capture device being used. The `imageBuffer`
parameter is a byte array containing an unpadded YUV420P image. The `width` and
`height` parameters are the width and height of the image, respectively. The
`size` parameter is the size of the byte array being passed in. Returns a
Boolean indicating whether or not the image was successfully received.

### Changes / Fixes
- Fixed bug that prevented background blurring from persisting when a device is rotated.

### Known Issues
- While the ability to specify a dedicated Looper upon which all delegate
  methods are invoked, the current Android MeetingSDK does not attempt to create
  a dedicated Looper if one is not specified. This will result in all delegate
  method calls being made on the same thread being used to parse low-level audio
  and video events coming from our audio/video engine.

## [1.2.5] - 2024-09-04

### Changes / Fixes
- Fixed bug that prevented the “blurring” flag from being properly passed when enabling video preview.

## [1.2.3] - 2024-08-26

### Changes / Fixes
- Fixed bug that mistakenly allowed H.261 as a video send resolution option.

## [1.2.2] - 2024-08-21

### Changes / Fixes
- Further fixes to reporting accuracies of network quality for all participants

## [1.2.1] - 2024-08-20

### Changes / Fixes
- Miscellaneous fixes in underlying audio/video engines.
- More accurate reporting of network quality for all participants

## [1.2] - 2024-08-10

### Changes / Fixes
- Fixed bug that might cause incoming screen shares to not be displayed properly (no frames rendered)

## [1.1.1] - 2024-07-31

### Changes / Fixes
- Fixed obscure bug that could have caused some problems when implementing the
  participantNetworkQuality delegate method.

## [1.1] - 2024-07-23

### Changes / Fixes
- When notifying the RTN service about the devices available to the user in a
  meeting, properly communicate whether or not a video device is enabled and
  what its encoding is.
- Miscellaneous fixes in underlying audio and video engines

## [1.0.2] - 2024-07-03

### Changes / Fixes
- Fixed a bug that prevented the `ModeratorSDK::sendPTZCommand()` from
  functioning properly when remote PTZ commands are allowed.
- Fixed a generic problem with sending JSON payloads to the RTN service

## [1.0.1] - 2024-07-02

### Changes / Fixes
- Fixed a crash that resulted when attempting to enable a video preview.

### Known Issues
- While the ability to specify a dedicated Looper upon which all delegate
  methods are invoked, the current Android MeetingSDK does not attempt to create
  a dedicated Looper if one is not specified. This will result in all delegate
  method calls being made on the same thread being used to parse low-level audio
  and video events coming from our audio/video engine.

## [1.0] - 2024-06-24
NOTE:
This is the first major release of the Visionable SDK. It contains three main modules:
* MeetingSDK
* ModeratorSDK
* VisionableAPI

These are all represented as separate singletons bundled in an Android aar file
named MeetingSDK.aar. All APIs are documented in our readme.io-based
documentation repository. The release notes below will cover changes made to the
original MeetingSDK singleton; please consult the readme.io repository for
information on new singletons (ModeratorSDK, VisionableAPI)

### API Changes
Please consult the Android MeetingSDK v1.0 Porting guide for a complete list of
changes to APIs from the last v0.x release.

```cpp
public static boolean enableVideoPreview(String deviceName, String resolution, Boolean enableBlurring)
public static boolean enableVideoPreview(String deviceName, String resolution)
```

A new, overloaded version of the `enableVideoPreview` API call has been provided that takes a
third argument. This argument is a boolean which, if true, will enable background blurring on
preview frames. If you do not wish to have blurring on preview frames, either pass false for
this parameter OR use the original 2-argument version.

### Changes / Fixes
- Any functionality associated with calling Visionable’s web service APIs has
  been moved into the new ModeratorSDK singleton.
- When connecting to a V3 or later server, the SDK now establishes a web socket
  connection to Visionable’s RTN service for the purposes of information updates
  from the Visionable back-end as well as out-of-band commands that may be sent
  to the client from a meeting Moderator or for the purposes of receiving PTZ
  commands (for supported cameras) from remote users.

### Known Issues
- While the ability to specify a dedicated Looper upon which all delegate
  methods are invoked, the current Android MeetingSDK does not attempt to create
  a dedicated Looper if one is not specified. This will result in all delegate
  method calls being made on the same thread being used to parse low-level audio
  and video events coming from our audio/video engine.
