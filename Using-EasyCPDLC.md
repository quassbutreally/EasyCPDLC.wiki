# Window Manipulation
EasyCPDLC's visual look is designed to be clean and easy to interpret. This means doing away with menu bars where possible. All windows can be resized by clicking and dragging the bottom right of the window, and can be moved by clicking and dragging on the EasyCPDLC logo.

***
# Description of Windows

This section contains visual and textual descriptions of all windows and panels in EasyCPDLC, to be used as a reference for navigating and understanding EasyCPDLC.

## The Login Window
The login window is your gateway to EasyCPDLC. It contains 2 fields, one for your Hoppie Logon Code and one for your VATSIM CID. If you wish EasyCPDLC to store your details for future use, tick the "Remember Me?" box. Once your details are filled in, click "Connect". This will take you to the EasyCPDLC Main Window.

![Login Window Image](https://i.imgur.com/M6Mnm3d.png) 

## The Main Window
The Main Window is the place from which all other CPDLC functions are launched or manipulated. It consists of several individual elements, each with a dedicated function.

![Main Window Image](https://i.imgur.com/S48KFvL.png)

| Element | Function |
|---|---|
| The Message Interface | Front and centre of the main window is the message interface. This is where all outbound and inbound messages are displayed. Right clicking on a message will bring up the Message Management Menu. |
| The CONNECT Button | The CONNECT Button initialises the connection to all necessary external networks, such as Hoppie, Simbrief and your flight simulator. |
| The TELEX Button | The TELEX Button opens the TELEX Window. |
| The ATC Button | The ATC Button opens the CPDLC Window. |
| The Settings Button | The Settings Button (shown as a cog in the top right) opens [the settings window](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#the-settings-window). |
| The Current ATC Unit Field | The Current ATC Unit Field will display the identifier of the Air Traffic Service Unit (ATSU) that EasyCPDLC is currently communicating with. If there is no valid ATSU, the field will display 4 dashed lines. |

## The Settings Window
The settings window allows the setting/changing of options that dictate how EasyCPDLC behaves.

![Settings Window Image](https://i.imgur.com/hswE30B.png)

| Element | Function |
|---|---|
| Keep Window On Top (y/n) | Toggles whether EasyCPDLC minimises when another window is selected or whether the window stays visible. This applies to all EasyCPDLC windows |
| Play Sound on Message Receive (y/n) | Toggles whether EasyCPDLC plays an audio alert when a message is received |
| Use Simulator Connection (y/n) | Toggles whether or not EasyCPDLC will interface with the simulator. This enables certain features such as ADS-C automatic position reporting and prefilling of certain fields. |
| Simbrief Pilot ID | If a valid pilot ID is entered, EasyCPDLC will load the most recent flight plan from Simbrief and use that to generate a list of reporting points that can be used for position reports etc. |
| CANCEL | Cancels all changes and reverts to state before the window was opened. |
| OK | Saves changes and implements them. |

## The TELEX Window
The TELEX Window facilitates sending of TELEX messages and information requests. By default, the TELEX window is in the "FREE TEXT" mode of operation.

![TELEX Window Image](https://i.imgur.com/1R0Ay9f.png)

| Element | Function |
|---|---|
| The Message Manipulation Panel | The Message Manipulation panel facilitates the editing of messages. It will display an editable template dependent on the mode of operation the window is in|
| FREE TEXT | The default state of the TELEX Window. Puts the Message Manipulation Panel into [FREE TEXT Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#free-text-mode).|
| METAR |  Puts the Message Manipulation Panel into [METAR REQUEST Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#metar-request-mode).|
| ATIS | Puts the Message Manipulation Panel into [ATIS REQUEST Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#atis-request-mode). |
| CLEAR | Returns the Message Manipulation Panel to default TELEX state and clears all data fields. |
| SEND | Sends message. |

### FREE TEXT Mode
FREE TEXT Mode is the default mode of the TELEX subpage. It facilitates the sending of a text message (max 255 characters) to any other station on the Hoppie network, including other aircraft, ACARS and dispatch stations and ATC.

![FREE TEXT Mode Image](https://i.imgur.com/1R0Ay9f.png)

| Element | Function |
| --- | --- |
| RECIPIENT | The identifier of the intended recipient of the message. |
| MSG | The message contents (maximum 255 characters permitted). |

### METAR REQUEST Mode
METAR REQUEST Mode permits the sending of a METAR REQUEST. If successful, the system will return the latest METAR for the specified airport.

![METAR REQUEST Mode Image](https://i.imgur.com/8kC79on.png)

| Element | Function |
| --- | --- |
| STATION | The ICAO identifier of the requested station. |

### ATIS REQUEST Mode
ATIS REQUEST Mode permits the sending of a ATIS REQUEST. If successful, the system will return the latest VATSIM ATIS for the specified airport.

![ATIS REQUEST Mode Image](https://i.imgur.com/gd9ghSL.png)

| Element | Function |
| --- | --- |
| STATION | The ICAO identifier of the requested station. |





