# Window Manipulation
EasyCPDLC's visual look is designed to be clean and easy to interpret. This means doing away with menu bars where possible. All windows can be resized by clicking and dragging the bottom right of the window, and can be moved by clicking and dragging on the EasyCPDLC logo.

***

# Description of Windows

This section contains visual and textual descriptions of all windows and panels in EasyCPDLC, to be used as a reference for navigating and understanding EasyCPDLC.

***

## The Login Window
The login window is your gateway to EasyCPDLC. It contains 2 fields, one for your Hoppie Logon Code and one for your VATSIM CID. If you wish EasyCPDLC to store your details for future use, tick the "Remember Me?" box. Once your details are filled in, click "Connect". This will take you to the EasyCPDLC Main Window.

![Login Window Image](https://i.imgur.com/M6Mnm3d.png) 

***

## The Main Window
The Main Window is the place from which all other CPDLC functions are launched or manipulated. It consists of several individual elements, each with a dedicated function.

![Main Window Image](https://i.imgur.com/S48KFvL.png)

| Element | Function |
|---|---|
| The Message Interface | Front and centre of the main window is the message interface. This is where all outbound and inbound messages are displayed. Right clicking on a message will bring up the [Message Management Menu](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#the-message-management-menu). |
| The CONNECT Button | The CONNECT Button initialises the connection to all necessary external networks, such as Hoppie, Simbrief and your flight simulator. |
| The TELEX Button | The TELEX Button opens the [TELEX Window](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#the-telex-window). |
| The ATC Button | The ATC Button opens the [CPDLC Window](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#the-atc-window). |
| The Settings Button | The Settings Button (shown as a cog in the top right) opens [the settings window](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#the-settings-window). |
| The Current ATC Unit Field | The Current ATC Unit Field will display the identifier of the Air Traffic Service Unit (ATSU) that EasyCPDLC is currently communicating with. If there is no valid ATSU, the field will display 4 dashed lines. |

### The Message Management Menu
The Message Management Menu facilitates message management. Depending on the message in question, several options will be available.
| Element | Function |
| --- | --- |
| DELETE | Deletes the current message. This is disabled for CPDLC messages that have not yet been acknowledged or responded to. |
| DELETE ALL | Deletes all messages, except for CPDLC messages that have not yet been acknowledged or responded to. |
| REPLY | Hovering over this shows the [REPLY Submenu](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#the-reply-submenu). Dependent on the type of message, several REPLY options will be available. |

### The REPLY Submenu
The Reply Submenu facilitates replying to received messages. Depending on the message in question, several options will be available. EasyCPDLC automatically deduces what reply options are valid, so only appropriate options will be displayed. 

| Element | Function |
| --- | --- |
| FREE TEXT | Opens the FREE TEXT mode of the TELEX Window, with the recipient pre-filled to be the sender of the original message. |
| WILCO | Sends a WILCO message in reply. |
| UNABLE | Sends an UNABLE message in reply. |
| ROGER | Sends a ROGER message in reply. |
| STANDBY | Sends a STANDBY message in reply. |
| AFFIRM | Sends an AFFIRM message in reply. |
| NEGATIVE | Sends a NEGATIVE message in reply. |

***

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

***

## The TELEX Window
The TELEX Window facilitates sending of TELEX messages and information requests. By default, the TELEX window is in the "FREE TEXT" mode of operation.

![TELEX Window Image](https://i.imgur.com/1R0Ay9f.png)

| Element | Function |
|---|---|
| The Message Manipulation Panel | The Message Manipulation panel facilitates the editing of messages. It will display an editable template dependent on the mode of operation the window is in. |
| FREE TEXT | The default state of the TELEX Window. Changes the Message Manipulation Panel to [FREE TEXT Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#free-text-mode).|
| METAR |  Changes the Message Manipulation Panel to [METAR REQUEST Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#metar-request-mode).|
| ATIS | Changes the Message Manipulation Panel to [ATIS REQUEST Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#atis-request-mode). |
| CLEAR | Returns the Message Manipulation Panel to default TELEX state and clears all data fields. |
| SEND | Sends message. |

### FREE TEXT Mode
FREE TEXT Mode is the default mode of the TELEX subpage. It facilitates the sending of a text message (max 255 characters) to any other station on the Hoppie network, including other aircraft, ACARS and dispatch stations and ATC.

![FREE TEXT Mode Image](https://i.imgur.com/1R0Ay9f.png)

| Element | Description |
| --- | --- |
| RECIPIENT | The identifier of the intended recipient of the message. |
| MSG | The message contents (maximum 255 characters permitted). |

### METAR REQUEST Mode
METAR REQUEST Mode permits the sending of a METAR REQUEST. If successful, the system will return the latest METAR for the specified airport.

![METAR REQUEST Mode Image](https://i.imgur.com/8kC79on.png)

| Element | Description |
| --- | --- |
| STATION | The ICAO identifier of the requested station. |

### ATIS REQUEST Mode
ATIS REQUEST Mode permits the sending of a ATIS REQUEST. If successful, the system will return the latest VATSIM ATIS for the specified airport.

![ATIS REQUEST Mode Image](https://i.imgur.com/gd9ghSL.png)

| Element | Description |
| --- | --- |
| STATION | The ICAO identifier of the requested station. |

***

## The ATC Window
The ATC Window facilitates the sending of ATC-specific messages, such as LOGON/LOGOFF, PDC and CPDLC requests and position reports. The ATC Window has several unique modes of operation depending on the type of message being sent.

![ATC Window Image](https://i.imgur.com/ilF9tMu.png)

| Element | Function |
| --- | --- |
| The Message Manipulation Panel | The Message Manipulation panel facilitates the editing of messages. It will display an editable template dependent on the mode of operation the window is in. |
| REQ PDC | Changes the Message Manipulation Panel to [PDC Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#pdc-mode). |
| LOGON | Changes the Message Manipulation Panel to [Connection Manage Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#connection-manage-mode). |
| REQUEST | Opens the REQUEST Submenu for selecting specific [REQUEST Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#the-request-submenu). |
| REPORT | Changes the Message Manipulation Panel to [REPORT Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#report-mode). |
| CLEAR | Resets the Message Manipulation Panel to the default (empty) state. |
| SEND | Sends the message. |

Additionally, all Modes of Operation contain a common field.
| Element | Description |
| --- | --- |
| RECIPIENT | The identifier of the intended recipient. This field will be automatically prefilled with the departure aerodrome if in PDC mode, or with the controlling ATSU in all other modes, if one exists. It is only able to be edited in PDC mode or if no CPDLC connection exists.|

### PDC Mode
PDC Mode facilitates the sending of Pre-Departure Clearance messages. Almost all fields in this mode are pre-filled but can be edited in case they are incorrectly pre-filled. The format of this message is shown below. Elements between curly brackets are editable by the user.

```REQUEST PREDEP CLEARANCE {CALLSIGN} {AIRCRAFT TYPE}
TO {DESTINATION} AT {ORIGIN}
STAND {STAND NUMBER} ATIS {ATIS LETTER}
{ADDITIONAL TEXT (Max 255 characters)}
```

### Connection Manage Mode
The Connection Manage Mode facilitates the creation or termination of a connection to an ATSU for the purposes of CPDLC communications. If a connection already exists, EasyCPDLC will terminate the connection when the message is sent. If not, the RECIPIENT field will be blank and EasyCPDLC will attempt to establish a CPDLC connection with the specified recipient.

### REPORT Mode
REPORT Mode facilitates the sending of CPDLC position reports. Some fields can be prefilled or assisted by EasyCPDLC if Simbrief or a simulator connection exist. Most fields can be edited in case they are incorrectly pre-filled. The format of this message is shown below. Elements between curly brackets are editable by the user.

```POSITION REPORT
OVERHEAD {WAYPOINT 1} AT {TIME OF ARRIVAL OVERHEAD WAYPOINT 1}Z FL{FLIGHT LEVEL}
NEXT {WAYPOINT 2} AT {ETA AT WAYPOINT 2}Z
THEN {WAYPOINT 3}
```

Where WAYPOINT 1 is the most recently passed fix, WAYPOINT 2 is the next fix and WAYPOINT 3 is the fix after waypoint 2.

The exact logic behind prefilling fields is shown below.
| Condition | Behaviour |
| --- | --- |
| Default | If a previous position report has been made, the WAYPOINT 1 and WAYPOINT 2 fixes will be prefilled from the WAYPOINT 2 and WAYPOINT 3 fields of the last report. TIME OVERHEAD WAYPOINT 1 defaults to the current time. LEVEL defaults to the filed level on the VATSIM flight plan. |
| Valid Simbrief User ID Specified | EasyCPDLC generates a list of fixes that could be used in a position report. When the WAYPOINT 1 field is changed, the text is compared against this list. If a matching fix is found, EasyCPDLC will automatically attempt to fill the WAYPOINT 1, WAYPOINT 2 and WAYPOINT 3 fields.
| Flight Simulator Connection Exists | FLIGHT LEVEL is prefilled with the current pressure altitude of the aircraft. |

### The REQUEST Submenu
The REQUEST Submenu lists several sub-modes for the Message Manipulation Panel.

| Element | Function |
| --- | --- |
| DIRECT | Changes the Message Manipulation Panel to [DIRECT Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#direct-mode). |
| LEVEL | Changes the Message Manipulation Panel to [LEVEL Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#level-mode). |
| SPEED | Changes the Message Manipulation Panel to [SPEED Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#speed-mode). |
| WHEN CAN WE? | Changes the Message Manipulation Panel to [ENQUIRE Mode](https://github.com/josh-seagrave/EasyCPDLC/wiki/Using-EasyCPDLC#enquire-mode). |

#### DIRECT Mode
DIRECT Mode facilitates sending of direct-to requests. The format of this message is shown below. Elements between curly brackets are editable by the user.

```
REQUEST DIRECT TO {WAYPOINT} {REASON}
```
The REASON field can be selected by either ticking the DUE TO WX or DUE TO A/C PERFORMANCE box. In the case that a valid Simbrief User ID was specified, EasyCPDLC generates a list of fixes. When the WAYPOINT field is changed, the text is compared against this list. If a matching fix is found, EasyCPDLC will prefill the WAYPOINT field with that fix.

#### LEVEL Mode
LEVEL Mode facilitates sending of level change requests. The format of this message is shown below. Elements between curly brackets are editable by the user.

```
REQUEST FL{FLIGHT LEVEL} {REASON}
```
The REASON field can be selected by either ticking the DUE TO WX or DUE TO A/C PERFORMANCE box.

#### SPEED Mode
SPEED Mode facilitates sending of speed change requests. SPEED Mode has 2 additional sub-modes, MACH or SPEED, dependent on whether the user intends to request a change in Mach number or a change in IAS. This sub-mode can be changed by selecting MACH or SPEED as appropriate. As of writing, MACH is limited to M0.99 due to limitations with the Hoppie network. The format of this message is shown below. Elements between curly brackets are editable by the user. 

```
REQUEST MACH: M{MACH NUMBER} {REASON}
```
OR
```
 REQUEST SPEED: {SPEED}KTS {REASON}
```
The REASON field can be selected by either ticking the DUE TO WX or DUE TO A/C PERFORMANCE box.

### ENQUIRE Mode.
The ENQUIRE Mode facilitates the sending of enquiries to the controlling ATSU. The format of this message is shown below. Elements between curly brackets are editable by the user.

```
WHEN CAN WE EXPECT {REQUEST}?
```
Because of the nature of enquiries, several options exist for the REQUEST field. The required mode can be selected by ticking the appropriate box and specifics entered as previously explained.

***


