# Release notes
(Updated December 8, 2026)

**For Cisco collaboration devices for Microsoft Teams Rooms, Microsoft only supports RoomOS software that they have released on Teams Admin Center. RoomOS versions on the Stable channel are therefore not necessarily supported by Microsoft. See: [latest RoomOS software version supported by Microsoft](https://learn.microsoft.com/microsoftteams/devices/certified-hardware-android?tabs=firmware#cisco).**

**The latest software version supported by Microsoft: RoomOS 27.0.1.5, based on RoomOS November 2026. This software version includes Teams Rooms App 1449/1.0.96.2026261804.**

**NOTE:** From RoomOS 11.29.1, which introduces Android 13, it is not possible to downgrade to an earlier version of RoomOS. If you must downgrade, you need to first factory reset the device and then onboard it as a RoomOS device with the software version you want to downgrade to. Then you can onboard it the device to Microsoft Teams Rooms. This is due that Android 13 cannot downgrade between security patches. Read more about this on the [Software Upgrade](https://roomos.cisco.com/doc/MTR/DeviceManagement#software-upgrades) page.

This release note describes new software features and capabilities included in Cisco collaboration devices running RoomOS with Microsoft Teams Rooms on Android. Microsoft Teams Rooms is supported on the following Cisco collaboration devices:

* Cisco Board Pro 55
* Cisco Board Pro 75
* Cisco Board Pro G2
* Cisco Board Pro G3
* Cisco Desk Pro
* Cisco Desk Pro G2
* Cisco Room Bar
* Cisco Room Bar Pro
* Cisco Room Kit EQ
* Cisco Room Kit EQX
* Cisco Room Kit Pro with Room Navigator
* Cisco Room Kit Pro G2 with Room Navigator
* Cisco Room Navigator for Microsoft Teams panels

Room Navigator with Board Pro is now supported. 

Only one Room Navigator per device is supported.

Room Navigator with 2GB RAM is not supported.

Cisco Touch 10 is not supported.

Software versions for onboarding new devices or devices registered to other calling platforms:

* Board Pro: Minimum software version RoomOS 11.3.1.16
* Desk Pro, Room Bar, Room Kit Pro: Minimum software version RoomOS 11.6.1.5
* Room Kit EQ: Minimum software version RoomOS 11.7.1.8
* Room Kit EQX, Board Pro G2: Minimum software version RoomOS 11.15.1.6

Read about software upgrades on the [Requirements page](/doc/MTR/Requirements).

## Current Android security patch levels

The following Android security patch levels apply to RoomOS 26.8 and 26.9 running Microsoft Teams Rooms. The patch level is the date reported by Android. It can differ between a room device and its paired Room Navigator.

| Device | Android version | Security patch level |
| --- | --- | --- |
| Board Pro, Board Pro G2, Desk Pro, Room Bar, Room Bar Pro, Room Kit EQ, Room Kit EQX, and Room Kit Pro | 13 | 2025-12-01 |
| Room Navigator paired with an Android 13 device, or running Microsoft Teams panels | 13 | 2025-12-05 |
| Board Pro G3, Desk Pro G2, and Room Kit Pro G2 | 15 (Microsoft Device Ecosystem Platform, MDEP) | 2026-01-01 |
| Room Navigator paired with an Android 15 device | 15 (MDEP) | 2025-10-01 |

## Additional resources

For release notes covering Microsoft Teams Rooms on Android see: https://learn.microsoft.com/en-us/microsoftteams/rooms/rooms-release-note?tabs=Android

For new features and capabilities supported on RoomOS with Control Hub registration see: 
* [Release notes for RoomOS devices](https://help.webex.com/6ger7db/)
* [What’s new in Control Hub](https://help.webex.com/u9dlxd/)

# RoomOS 27.1.1.5 

**December 8, 2026**

### Fixed issues

* CSCww17243 - Sharing static content through Miracast causes display color fringing and inconsistent white rendering between video frames.

## RoomOS 26.9.1.10

**November 4, 2026**

### Fixed issues

* CSCwx24718 - DNSSEC Mode On fails after the root KSK rollover.
* CSCwx37551 - Remove Compromised eMudhra CAs.
* CVE-2026-111497 - Buffer overflow vulnerability in the Brotli decoder.

## RoomOS 27.0.1.3

**November 2, 2026**

### Fixed issues

* CSCwu02161 - Devices volume does not sync when using the RoomOS side panel.
* CSCww00573 - Device goes into standby while in a call.

## RoomOS 26.10.1.8

**October 27, 2026**

### Fixed issues

* CSCwx24718 - DNSSEC Mode On fails after the root KSK rollover.
* CSCwx37551 - Remove Compromised eMudhra CAs.
* CVE-2026-111497 - Buffer overflow vulnerability in the Brotli decoder.

## RoomOS 26.10.1.4

**October 12, 2026**

### Fixed issues

* CSCww00573 - Device goes into standby while in a call.
* CSCww30147 - Codec Pro G2 has black secondary screen when block screen capture is enabled in Intune.

## RoomOS 26.9.1.4

**September 9, 2026**

### Fixed issues

* CSCwv77307 - Device stops sending video in a Teams meeting after Webex App wireless share.

## RoomOS 26.8.1.6

**August 17, 2026**

### Fixed issues

* CSCww07424 - AES67 audio output stopped after a while.
* CSCwv92008 - Quad Camera fails to upgrade from 11.14.2.3 with Codec Pro G2.

## RoomOS 26.8.1.3

**August 10, 2026**

### Fixed issues

* CSCwu00647 - Camera unexpectedly stops during a call.
* CSCwt96895 - Codec EQ crashes when multiple Room Vision PTZ Cameras are connected.
* CSCwu30770 - Devices may become unresponsive after nightly reboot.

## RoomOS 26.7.1.12

**July 23, 2026**

### Support for Cisco Codec Pro G2, Cisco Board Pro 55 G3, and Cisco Board Pro 75 G3

We've added support for Codec Pro G2,  Board Pro 55 G3, and Board Pro 75 G3 devices.

These devices run Android 15 (MDEP) with security patch level **2026-01-01**. Their paired Room Navigators run Android 15 (MDEP) with security patch level **2025-10-01**.

### Android security patch level

The Android 13 security patch level for Room Navigator is updated to **2025-12-05**. This applies to Room Navigators paired with Android 13 devices and to Microsoft Teams panels.

### Fixed issues

* CSCwu07275 - Quad Camera intermittent focusing issues.
* CSCwu84627 - Active speaker not present in filmstrip on Room Kit Pro.
* CSCwu19242 - A dual-screen Room Kit device left display goes blank.

## RoomOS 26.6.1.8 

**July 23, 2026**

### Fixed issues

* CSCwu53670 - Room Navigator fails to start Microsoft Teams Rooms app.
* CSCwu46096 - Remote access connection to Room Navigator is lost when starting the remote access session with a RoomOS MTR device with a Navigator connected.

## RoomOS 26.7.1.7 

**June 22, 2026**

### Fixed issues

* CSCwu53670 - Room Navigator fails to start Microsoft Teams Rooms app.
* CSCwu46096 - Room Navigator disconnects after a few minutes during remote access session.
* CSCwu00647 - Camera unexpectedly stops during a call.
* CSCwp17364 - Device loses main video during a Microsoft Teams Meeting until source switch occurs.
* CSCwu10097 - Not able to register to ThousandEyes.


## June 2026

### Custom channels for Microsoft approved software

We've added three more custom channels for Microsoft approved software: Verification, Trial, and Approval Candidate. This provides more flexibility for testing and rolling out new software versions in your deployment.

These additional software channels are available in Control Hub when advanced software control is enabled.

Requires Control Hub registration.

Read more about [custom software channels](https://roomos.cisco.com/doc/MTR/DeviceManagement#software-upgrades).

## RoomOS 26.5.1.5

**June 17, 2026**

### Fixed issues

* CSCwu53670 - After upgrading from RoomOS 26.4.1.4 to 26.5.1.3 some Room Navigators fail to start the Microsoft Teams Rooms application. Symptom is that the Room Navigator is showing three dots on the screen, while the RoomOs sidebar works. This was due to a bug in the software upgrade handling.

## RoomOS 26.6.1.4

**May 11, 2026**

## RoomOS 26.5.1.3

**April 15, 2026**

### Support for Cisco Desk Pro G2 with Android 15

This release introduces Microsoft Teams Rooms support for Cisco Desk Pro G2, running Android 15 (MDEP) with security patch level **2026-01-01**.

### Join Google Meet meetings

You can now enable users to join Google Meet meetings from the devices side control panel. 

Users swipe right on the device UI, open the side menu, select Google Meet, enter the meeting code, and join directly from the room device. This is a WebRTC based join.

Joining Google Meet meetings requires that the Cisco device is Webex registered.

Read more about [Google Meet meetings](https://roomos.cisco.com/doc/MTR/JoinThirdPartyMeetings).

## RoomOS 26.4.1.4

**March 9, 2026**

## RoomOS 26.3.1.3

**February 2, 2026**

**Cisco Camera Modes in Microsoft Teams UI and Microsoft IntelliFrame**

You can now select your favorite camera mode right from the Microsoft Teams app on our devices. Enjoy the same Cisco camera experiences now shown under Microsoft's naming convention for seamless integration.

As part of this update, we're also introducing the availability of Cloud IntelliFrame - Microsoft's cloud-based video intelligence.

Here's what's available in the new camera mode menu:
* IntelliFrame: Microsoft’s cloud-based smart video feeds zoom into the faces of the in-room participants, eliminating distractions
* Room: A view of the whole room, powered by Cisco’s Group framing technology
* Active Speaker: Cisco’s on-device Speaker tracking technology focuses on the active speaker in the room
* Composite: Uses Cisco’s AI-powered Frames technology to zoom-in, crop and frame individuals and groups of speakers in a single view that eliminates unused space, while preserving the meeting context

Learn more about IntelliFrame here: https://learn.microsoft.com/en-us/microsoftteams/devices/cloud-intelliframe

Read more about [Cisco camera modes](/doc/MTR/CiscoCameraModesInMTR).

Note: Dynamic Mode remains the default camera experience and there is no change to the side swipe menu. 

### Fixed issues
* CSCws45837 - Device can crash with the following signature in logs: SIGSEGV in art::gc::collector::ConcurrentCopying::Copy.
* CSCws67180 - Green video feed from Room Vision PTZ camera. 

## RoomOS 26.2.1.5

**January 15, 2026**

**Microsoft Teams Panel screenshots**

A Remote Access key is no longer required to take screenshots of a Microsoft Teams Panel from the device's web interface.

### Android security patch level

The security patch level for room devices and Room Navigators running Android 13 is updated to **2025-12-01**.

### Fixed issues
* CSCws67180 - Green feed from Room Vision PTZ.
* CSCws41827 - Screen flickering using Miracast sharing.
* CSCws45837 - Device can crash with the following signature in logs: SIGSEGV in art::gc::collector::ConcurrentCopying::Copy"
* CSCwq75099 - PowerPoint Live: Embedded videos freeze occasionally.
* CSCws76661 - Microsoft Teams Panel freezes after attempting to open the sidebar.

## RoomOS 26.1.1.3

**December 8, 2025**

**HDMI out now Enabled by default**

With this update we are enabling HDMI out by default on Board Pro, Board Pro G2, and Desk Pro - meaning any external displays connected to the HDMI output port will be active without requiring a device reboot.

Previously, HDMI out was not enabled by default and required being explicitly configured through user settings.

Work is ongoing to ensure proper software behavior when a new screen is connected, and we are currently awaiting documentation from Microsoft to specify which configurations are officially supported.

### Android security patch level

The security patch level for room devices and Room Navigators running Android 13 is updated to **2025-11-01**.

### Fixed issues

* CSCwq37949 - Room Navigator becomes unresponsive when tapping the reaction button during a meeting.
* CSCwr78261 - Room Navigator is stuck on 'Getting everything ready'.
* CSCwo88434 - Using active pen for whiteboarding causes the device to crash.
* CSCwr43696 - Device crashes or becomes unresponsive after issuing the command Security Certificates CSR Create.

## RoomOS 26.0.1.2

**November 10, 2025**

### Android security patch level

The Android 13 security patch level for Room Navigator is updated to **2025-09-01**. This applies to Room Navigators paired with Android 13 devices and to Microsoft Teams panels.

### Wireless touch forwarding on Miracast shares

Support for Miracast touch forwarding is available on all RoomOS devices with an embedded touch screen or third-party touch screen. Miracast touch forwarding is also supported in companion mode.

Touch forwarding allows you to control your laptop screen directly from the device's touch screen. It is available during local sharing or while in a call.

When you share with Miracast from your Windows OS, you can move through your content using the devices touch screen mechanism.

Ideal for activities such as:

* Dragging and dropping files.
* Using drawing software.
* Working with maps.
* Moving between slides in a presentation.

Limitations:

* Annotation on the shared screen is not available.
* Only available with Windows OS.

Read more about [sharing with Miracast](https://help.webex.com/kfdwufb/).

### Fixed issues

* CSCwr78261 - Room Navigator is stuck on 'Getting everything ready'.
* CSCwr77606 - Share tray opens when Miracast share starts in a Microsoft Teams call covering the share button.

## RoomOS 11.33.1.7

**October 27, 2025**

### Fixed issues
* CSCwr78261 - Room Navigator is stuck on 'Getting everything ready'.

## RoomOS 11.33.1.3

**October 1, 2025**

### Wireless sharing with AirPlay

You can now share wirelessly using AirPlay to Cisco devices in Microsoft Teams Room mode. Airplay can be used for both out of call previews and in call presentations. 

Apple users will see available devices in their share options. AirPlay is available from iPhones, iPads, and Macs. 

AirPlay sharing currently requires that the Cisco device is Webex registered.

Read more about how to [configure](https://help.webex.com/n29ja5v/) and [use](https://roomos.cisco.com/doc/MTR/GetStartedMTR#content-sharing) AirPlay on Cisco devices.

### Fixed issues
* CSCwq80350 - Devices cannot join E2EE Webex Meetings when starting the meeting through a connected Webex App.
* CSCwq37949 - Room Navigator becomes unresponsive when clicking on reaction button during a meeting.

## RoomOS 11.32.1.6

### Active stylus support with third-party touch screens

Enhance your collaboration experience with active stylus support on third-party touch screens. Users can now draw, pan, and interact seamlessly with the whiteboard using active styluses.

Read more about [third-party touch screen support](https://help.webex.com/ncyh2f/).

### Fixed issues
* CSCwq70358 - Presentation automatically starts after it is closed and a new call is made when a laptop is still connected.
* CSCwq37949 - Room Navigator becomes unresponsive when clicking on reaction button during a meeting.

## RoomOS 11.31.1.5

**August 14, 2025**

### Fixed issues
* CSCwp65243 - Codec with Quadcam and PTZ 4K cameras connected, randomly crashes and reboots.

## RoomOS 11.30.1.5

**July 8, 2025**

### Miracast Indicator on Microsoft Teams Rooms

Miracast allows you to wirelessly share content from your laptop or mobile to your Cisco device. With this change users will now have visible iconography to indicate when Miracast is enabled on a device.

<img src="/doc/images/MTR/miracast-icon-homescreen.jpeg" style="width: 400px" />

### Fixed issues
* CSCwo67365 - Cannot scroll through camera presets.
* CSCwo60665 - Removing the USB-C cable during active share disables ability to share from HDMI during Teams meetings.

## RoomOS 11.29.1.5

**NOTE:** RoomOS June is available for devices with Microsoft Teams Rooms that have finalized the AOSP Device Management migration. Read more about [Moving Microsoft Teams Android Devices to AOSP Device Management](/doc/MTR/AOSP).

**June 4, 2025**

### Support for Android 13

From RoomOS 11.29 and onward, Cisco collaboration devices with Microsoft Teams Rooms includes Android version 13. This upgrade ensures continued security fixes.

NOTE: With Android 13 and onward, it is not possible to downgrade to an earlier version of RoomOS. If you must downgrade, you need to first factory reset the device and then onboard it as a RoomOS device with the software version you want to downgrade to. Then you can onboard it the device to Microsoft Teams Rooms. Read more about this on the [Software Upgrade](/doc/MTR/RoomOSUpgrades#android13_downgrade) page.

### Fixed issues

* CSCwp17364 - Device loses main video during Microsoft Teams Meeting until source switch occurs.

## RoomOS 11.28.1.5

**NOTE:** RoomOS May is available for devices with Microsoft Teams Rooms that have finalized the AOSP Device Management migration. Read more about [Moving Microsoft Teams Android Devices to AOSP Device Management](/doc/MTR/AOSP).

**May 14, 2025**

### Classroom camera mode

The classroom camera mode is designed for easy use in rooms where you present content and conduct educational and training sessions. The setup helps bring together groups from different sites. Whether the presenter is in the room or calling in from a remote location, participants receive a good and engaging experience.

Classroom mode is available on:
* Room Kit EQ
* Room Kit EQX
* Room Kit Pro
* Room Bar Pro
* Board Pro G2

Read more about [Classroom mode](/doc/MTR/classroom).

## RoomOS 11.27.1.8

**NOTE:** RoomOS April is available for devices with Microsoft Teams Rooms that have finalized the AOSP Device Management migration. Read more about [Moving Microsoft Teams Android Devices to AOSP Device Management](/doc/MTR/AOSP).

**April 28, 2025**

### Fixed issues
* CSCwo90323 - "Microphone muted" notification appears in some scenarios when microphone is not muted.

## RoomOS 11.27.1.7

**April 10, 2025**

### Extended USB camera support

You can now choose to use an additional USB camera as the main video source in a meeting or a call. Previously USB cameras were only supported for sharing content.

Read more about [USB content camera support](/doc/MTR/USBContentCameraMainVideo).

### Fixed issues
* CSCwo33123 - Unable to disable Standby Level Networked Mode.


## RoomOS 11.26.1.5

**NOTE:** RoomOS February and RoomOS March is available for devices with Microsoft Teams Rooms that have finalized the AOSP Device Management migration. Read more about Moving Microsoft Teams Android Devices to AOSP Device Management.

**March 5, 2025**

### USB content camera support
RoomOS devices now support content cameras that can be plugged into a USB port in or out of a call. Any USB2.0 camera that supports MJPEG format should work.
USB cameras are only supported for content and not for video. You can select the camera content stream from the share tray.

Supported devices:
* Room Bar and Room Bar Pro
* Room Kit EQ and EQX
* Room Kit Pro
* Board Pro and Board Pro G2
* Desk Pro

Read more about [USB content camera support](/doc/MTR/USBContentCameraMainVideo).

### Cisco Zoom Implementation 

Join Zoom meetings with the best possible experience by leveraging Zoom’s CRC. Zoom’s CRC meeting use the Cisco interop solution for Zoom, with a Cisco UI to interact with Zoom’s CRC DTMF API.

Both ad-hoc (through the side panel), and One Button to Push (OBTP) will start a SIP CRC call into Zoom. No Zoom license is required. 

Requirements: 
* Control Hub registration
* Hybrid calendar enabled for OBTP

Read more about [Zoom Meetings with One Button To Push](/doc/MTR/ZoomMeetings).

### Fixed issues
* CSCwm50278 - Recorder Mode not working as described.

## RoomOS 11.25.1.6

**February 12, 2025**

### Fixed issues
* CSCwn25022 - 'Video Input Connector 6' configurations for Codec Pro not visible in the device web interface.

## RoomOS 11.24.1.8

**February 20, 2025** 

### Fixed issues
* CSCwn49592 - Auto-share of black screen if a powered extender is connected to a device.
* CSCwn15520 - Share tray comes up out of standby.
* CSCwn17177 - Powerpoint Live playback is not smooth.
* CSCwn38129 - Miracast share has to be selected when shared into Microsoft Teams call. Auto-share is not available.


## RoomOS 11.23.1.8

**December 13, 2024**

### Remote access to devices

Remote access allows administrators to interact with the device UI from Control Hub or the device's web interface as if the admin is in the room. Remote access assists you in troubleshooting and onboarding a device regardless of its platform. 

Remote access can help with tasks, such as drawing up meeting zones, configuring microphones, and testing macros.

Requires Control Hub registration.

#### Limitations:

* Remote access is only available after Control Hub registration of the device is complete.
* Onboarding to GCC High Cloud (Government Community Cloud) is not supported. For detailed instructions [using mouse support](/doc/MTR/MTROnBoarding#onboarding-to-gcc-highg). 
* MAC address provisioning and sign-in is not supported. For more information about [Microsoft Teams remote provisioning and login](https://learn.microsoft.com/microsoftteams/devices/remote-provision-remote-login). 

#### Known issues:

* If **Meet Now** button is pressed during a Remote access session, the device is considered in call and the remote access session will be closed. There is no API to close the meeting, so it is be possible to start a remote access session for 5 minutes until the meeting room opened times out. 

Read more about [remote access](https://help.webex.com/gge81eb/).

### Screen lock for devices in personal use

You can now lock the screen of a device used a personal device with a PIN. 

The PIN can be managed by a user through [user hub](https://user.webex.com/) or by an administraro through [Control Hub](https://admin.webex.com/).

Requires Control Hub registration.

Read more about [screen lock](/doc/MTR/PINlock).

### Fixed issues
* CSCwn15520 - Share tray comes up out of standby.
* CSCwn17177 - Powerpoint Live playback is not smooth.
* CSCwm59937 - RoomOs local share doesn't share audio until share is initiated from Microsoft Teams share menu.
* CSCwm53333 - Software encoder fallback when joining meetings.

## RoomOS 11.22.1.7

**November 7, 2024** 

### Fixed issues
* CSCwm59937 - Local share doesn't share audio until share is initiated from Microsoft Teams Rooms UI.
* CSCwm45255 - Room Navigator is showing RoomOS mode UI.
* CSCwm55140 - Crash during sharing event.
* CSCwm47351 - Microphone mute doesn't work when doing USB-C passthrough.

## RoomOS 11.21.1.4

**October 7, 2024**

### Microsoft Teams panel

We now support Cisco Room Navigator for Microsoft Teams panels. When setup as a Microsoft Teams panel, a Room Navigator provides you with the ability to view location and meeting details at a glance and reserve an available meeting room. With text and color-coded indicators, you can see the meeting space’s availability.

Microsoft Teams panel can display meeting details scheduled through Microsoft Teams or Outlook 365 calendaring applications. With meeting details prominently displayed, attendees can confirm they’re in the right meeting space, at the right time, and for the right meeting.

The Room Navigator must have direct internet connectivity and must be set up as a stand-alone device. It can't be paired to a device locally or remotely.

Read more about [Microsoft Teams panels](https://learn.microsoft.com/microsoftteams/devices/overview-teams-panels).

### Fixed issues 

* CSCwk81006 - PresenterTrack UI is not available if only a PTZ4K or a P60 camera is connected to a device.
* CSCwm55140 - Crash during sharing event.
* CSCwm32910 - No audio when Miracast sharing in a Teams call.

## RoomOS 11.20.1.7

**September 17, 2024**

### Fixed issues 

* CSCwm03535 - Codec does not go into standby after Miracast share.
  
**Software version: RoomOS 11.20.1.5 2d95ec00b03**

### Fixed issues 

* CSCwm32910 - No audio when sharing with Miracast in a Microsoft Teams call on a device for Microsoft Teams Rooms.
* CSCwk81006 - PresenterTrack UI is not available if only PTZ4K or P60 camera is connected to a device for Microsoft Teams Rooms.
* CSCwj29348 - System crash in a device for Microsoft Teams Rooms.
* CSCwk77160 - Miracast local audio not working on a device for Microsoft Teams Rooms.

## RoomOS 11.19.1.7

**August 8, 2024**

### New and changed features

**Webex and Zoom calling**

You can now call to Zoom and Webex Meetings from the side-plan. The Zoom calls use the Cisco-Zoom CRC integration. The Webex button lets you call Webex personal room meetings, Webex addresses, and start Webex instant meetings.

<img src="/doc/images/MTR/webex-button.png" style="width: 400px" />

Read more about [Webex and Zoom calling](/doc/MTR/JoinThirdPartyMeetings).

**Extended speaker view**

Get a front-row seat, wherever you are.

Adaptive speaker tracking and intelligent framing by the Cisco Quad Camera and the Cisco PTZ 4K pan-tilt-zoom camera, capture the active speaker and other in-room participants, even in the largest spaces.

Requirement: Room Kit EQ, Room Kit EQX, or Room Kit Pro, 1 x 4K PTZ cameras, minimum 4–6 x Table Microphone Pro's (depending on room size).

Read more about [extended speaker view](https://help.webex.com/n1av2t9/).


### Fixed issues 

* CSCwk77160 - Miracast local audio not working on device with Microsoft Teams Rooms.

## RoomOS 11.18.1.6

**July 8, 2024**

NOTE: If you have registered your devices to Control Hub, you may see the following configuration change on a device's History page in Control Hub. This configuration doesn't have any effect on the device and can be ignored.

Configuration name: Webex > Provisional Activation Service

Value change: Disabled (Default) - Enabled

### New and changed features

**4K screen preview**

For local preview, you can now experience an improved sharing experience.

Benefits include:
* 4K screen previews with cable
* Higher resolution Miracast previews
* Multiscreen capable for non-touch devices - up to 3 outputs (applies to devices with more than one screen)
* Multisource – view up to 3 different sources across screens (applies to devices with more than one screen)
* Touch redirect (Windows laptops only)

### Fixed issues 

* CSCwk29266 - Video freezes when Miracast disconnects.
* CSCwj85340 - UTC offset display difference for America/Mexico_City time zone for devices with and without Microsoft Teams Rooms.
* CSCwj91288 - Had to toggle mute button to get the device to send audio to the far-end site.
* CSCwk11016 - Unify the xStatus output for devices with and without Microsoft Teams Rooms.

## RoomOS 11.16.1.7

**May 13, 2024**

### New and changed features

**Talkback accessibility option**

Talkback is an android accessibility option for the vision impaired that provides text to speech functionality for UI elements. When it's enabled, single tapping on an UI element will repeat the text over audio and a double tap will perform the action.

**Call app**

You can now use Cisco devices to dial a SIP URIs and Webex addresses. The call app is located in the side panel.

Requires Control Hub registration.

Read more about [the call app](/doc/MTR/RoomOSCalling).

## RoomOS 11.15.1.8

**May 8, 2024**

## RoomOS 11.15.1.6

**April 11, 2024**

### New and changed features

**Government Corporate Cloud High**

Cisco collaboration devices can now use [Microsoft Teams Government Corporate Cloud High](https://learn.microsoft.com/en-us/microsoftteams/plan-for-government-gcc-high).

Read more about the [feature availability on the different security levels](https://learn.microsoft.com/en-us/microsoftteams/rooms/teams-devices-feature-comparison?source=recommendations&tabs=GCCHigh).

Onboarding a Cisco collaboration device on GCC High requires you to [connect a USB-mouse to the device](/doc/MTR/MTROnBoarding).

**Third-party touch screens**

You can replicate the Board Pro experience when using a Room Bar, Room Bar Pro, or EQ with a compatible third-party touchscreen.

Turn meeting rooms into immersive ideation spaces by easily connecting your interactive touch display to Cisco collaboration devices. Now you can add digital whiteboarding and interaction into your collaboration experience.

We support Samsung and Dell interactive displays through USB-A. Other displays can be tested in the future. 

Cisco collaboration devices for Microsoft Teams Rooms only support one touch screen. Two screen scenario is not supported for these devices.

Read more about [third-party touch screen support](https://help.webex.com/ncyh2f/).

**21:9 aspect ratio screens**

We've added support for 21:9 aspect ratio screens to our Cisco devices portfolio.

Limitations: 

* You can only connect one screen to the collaboration device. 
* Other apps than Microsoft Teams Rooms may be cropped to 16:9 with black bars on the side until they are made to fully utilize the 21:9 resolution. For example, when joining a native Webex meeting, the layout is cropped to 16:9.

Known issues:

* Caveats apply to input resolutions and how input sources are displayed in and outside a call.

**Support for Cisco Room Kit EQX**

We have added support for Cisco Room Kit EQX. Read more about the product details in the [datasheet](https://www.webex.com/content/dam/www/us/en/datasheets/devices/room-series/cisco-room-kit-eqx/ds-room-kit-EQX-datasheet_CM-6120.pdf). 

**Support for Cisco Board Pro G2**

We have added support for Cisco Board Pro G2. Read more about the product details in the [datasheet](https://www.cisco.com/c/en/us/products/collateral/collaboration-endpoints/webex-board/board-pro-g2-ds.html). 

**Presenter track on Room Bar Pro**

Presenter tracking is now supported on Room Bar Pro when connected to a PTZ camera. 

Read more about [setting up presenter tracking](https://help.webex.com/9ur0g6/). 

### Fixed issues 

* CSCwj29348 - System crash in Microsoft Teams Rooms.
* CSCwj14420 - Disable the Webex Assistant wakeword.


## RoomOS 11.14.1.5

**March 6, 2024**

### New and changed features

**Camera presets**

Across the Microsoft Teams Rooms supported RoomOS devices, you can now make camera presets. This allows setting camera angle and zoom, and saving, recalling and editing presets. 

Read more about [camera settings](/doc/MTR/CameraOptions).

**Bulk API onboarding**

You can now use the API to onboard devices in bullk. You can use the API onboarding on new devices and devices that have been previously registered to Control Hub.

Read more about [onboarding devices](/doc/MTR/MTROnBoarding).

**Support for ThousandEyes agent integration**

ThousandEyes agent that is integrated with RoomOS devices offers network path visibility for active troubleshooting of meetings to pinpoint issues in real time. RoomOS software includes the ThousandEyes agent, so there is nothing to download but you need to activate the agent. ThousandEyes agent integration is supported on both Ethernet and Wi-Fi connections.

When a proxy is configured on the device, the ThousandEyes agent on the device can access the ThousandEyes cloud platform through the configured proxy.

Requirements: 

* [ThousandEyes Endpoint Agent licenses](https://docs.thousandeyes.com/product-documentation/global-vantage-points/endpoint-agents/endpoint-agent-licensing) (either essential or advantage). You need one endpoint license per device.
* [Add Dynamic Test for Microsoft Teams Rooms in ThousandEyes portal](https://docs.thousandeyes.com/product-documentation/end-user-monitoring/automated-session-test/configure-automated-session-tests)

Devices with Control Hub registration:

* [ThousandEyes installation for RoomOS devices](https://docs.thousandeyes.com/product-documentation/global-vantage-points/endpoint-agents/installing/install-roomos)
* [Enable from Control Hub](https://help.webex.com/gg3kd3/)

Devices without Control Hub registration: 

* [Enable from device web interface](DeviceManagement.md#the-device-web-interface)

### Fixed issues 

CSCwi73188 - PPT-Live video stops when unmuted and continues when muted. 

CSCwj08082 - Changing the MainVideoSource on a system with mulitple cameras leads to a camera freeze.

