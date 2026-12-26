# HMI Menus and Texts

**Status: ✅ Found** — the head unit's own list of screens, the buttons and
transitions on each screen, and every on-screen text in all languages.
They are read from firmware 1500 (`APPS/SILVER_1/RNSMIDEC/PROG/A_HDD.frg`).
The exact pixel layout of the screens was **not** recovered (see the end).

## Where things are

| What | Where in A_HDD.frg | Format |
|---|---|---|
| Screen list, buttons, transitions | `vdo/rns/ui/*Rules.class` (962 classes) | zip entries (deflate), plain Java classes |
| Screen groups ("menu nets") | `vdo/rns/ui/mgr/UIDescriptionManager.class` | Java class |
| On-screen texts | `Language_<lang>.bgl` (10 files) | UTF-16BE text + serialized `int[]` |
| Voice-control grammar per screen | `Menu_*.cfg`, `Menu_*/Menu_*.grm`, `.voc` | zip entries (SVOX grammars) |
| Skin | `color_bin.ser`, `font_bin.ser`, `imgdefArray.ser`, `imagesInfo.bin`, `monocolorImages.bin` | not decoded yet |

The `Menu_*.cfg` files that sit next to the screen names are **speech**
files (the `.grm` starts `VSGF6.00`, `$GR_NAME=Menu_MAP_MAIN`). They name
the screens but hold nothing about how they look.

## Screens: the `*Rules` classes

Each screen has a class `vdo/rns/ui/<Screen>Rules.class`. The class's
constant pool lists:

- its widgets: `Button_City_1`, `Button_Street_1`, `Text_1`, `LabelText_5` ...
- the button events it reacts to: `OK_Button`, `Poi_Button`, `TopRow_Button` ...
- the actions it can take: `Show_<SCREEN>`, `Load_<SCREEN>_FROM_<SCREEN>`,
  `Close_<...>_HANDLER`, `ShowOverlay_PO_<POPUP>`
- the model values it reads, for example
  `Nav_AddressEntry_MainStreetButtonState_True/_False`, which enable or
  grey out a button.

`TopRow_Button` is the title row: tapping it goes back one screen.
`Other_HardKey_Pressed` is a bezel key, which leaves the current screens.

Screen names start with `Menu_` (full screens), `Overlay_PO_` (pop-ups),
`ControlBar_` (the bar on the map), `MenuNet_` (a group of screens) and
`Handler_` (logic without a screen of its own).

### The navigation and map screens

| Screen | Widgets / events | Goes to |
|---|---|---|
| `Menu_NAV_MAIN_NOGUIDANCE_SINGLEDESTMODE` (NAV key) | `ControlBar_Button_Route_1`, `ControlBar_Button_Memory_1`, `ControlBar_Button_Fct_1`, start-guidance state | dest. input, load/save destination, memory manager, route options |
| `Menu_NAV_DEST_INPUT_MAIN_EU` | `AddressButtonPressed1`, `PoiButtonPressed`, `Map_GPSButtonPressed`, `HomeButtonPressed`, `LastDestButtonPressed`, `DestMemoryButtonPressed`, `TopDestButtonPressed`, `SDButtonButtonPressed` | address, POI, Map/GPS, home setup, the three destination lists, SD destinations |
| `Menu_NAV_DEST_INPUT_ADDRESS_MAIN_EU` | `Button_Country_1`, `Button_City_1`, `Button_Street_1`, `Button_Number_1`, `Button_Cross_1`, `Button_Save_1`, `Button_POI_1`, `Button_MAP_1`, `Button_OK_1` | the spellers or lists for each field, save destination, POI search, Map/GPS, OK to the destination handler |
| `Menu_NAV_DEST_INPUT_<FIELD>_SPELLER` | `Hits_Button_1`, `OKButtonPressed`, `Close_Button_1` | address main, `<FIELD>_LIST`, city follow-up |
| `Menu_NAV_DEST_INPUT_MAP_GPS_MAIN` | `ButtonGPS1`, `ZoomPlus_Button_1`, `ZoomMinus_Button_1`, `RocketZoom_Button_1`, `Save_Button_1`, `OK_Button_1` | `..._MAP_GPS_LAT` / `_LON` entry, save, OK |
| `Menu_NAV_DEST_INPUT_POI_LOCATION_MAIN` | `SearchArea_Button`, `OK_Button`, `Button_Phone_1` | `POI_AREA_MAIN`, search |
| `Menu_NAV_DEST_INPUT_POI_AREA_MAIN` | `NearPos_Button`, `NearDest_Button`, `NearCityCenter_Button`, `PointInMap_Button`, `Route_Button` | back to the location screen |
| `Menu_NAV_SELECT_POIDEST_DETAIL` | `Map_Button`, `ButtonSavePressed`, `Call_Button`, `Prev_Button`, `Next_Button` | map, save, call |
| `Menu_NAV_SELECT_LASTDEST_LIST` / `_DESTMEM_LIST` / `_TOPDEST_LIST` | `ListItem_Activated2`, `Search_Button`, `ShowAll_Button` | details, map, delete confirm, OK to the destination handler |
| `Menu_NAV_SETUP_HOME_MAIN` | `Button_Current_Pos`, `Button_Modify`, `Button_Delete` | address main, Map/GPS, "home stored" pop-up |
| `Menu_NAV_ROUTE_OPTIONS` | `HighwaysButtonPressed`, `FerryButtonPressed`, `TollroadsButtonPressed`, `TunnelButtonPressed`, `BRButtonPressed`, `AAButtonPressed` | — |
| `Menu_MAP_MAIN` (MAP key) | `AutoZoom_Button`, `OverallZoom_Button`, `RocketZoom_Button`, `CarCenter_Button`, `NorthUpRotation_Button`, `Dark_Button`, `TopRow_Button` | `MAP_POSITIONMAP_OPT`, manoeuvre list, route options, display off |
| `Menu_MAP_POSITIONMAP_OPT` | `View2D_ButtonPressed`, `View3D_ButtonPressed`, `Topographic_ButtonPressed`, `Traffic_ButtonPressed`, `NorthUpRotation_Button`, `AutoZoom_ButtonPressed`, zoom +/- | back to `MAP_MAIN` |
| `Menu_TRAFFIC_TMC_OVERVIEW` / `_MSG` / `_NO_MSG` | list, `Prev_Button_1`, `Next_Button_1` | message details |
| `Menu_SETUP_MAIN` (SETUP key) | list | `SETUP_MAIN_RADIO`, `_MEDIA`, `_PHONE`, `_MAP`, `_NAV`, `_TRAFFIC`, `_SYSTEM`, `_VOICE_CONTROL`, `_DISPLAY`, `_VIDEO` |

The address screen only lets you go down the fields in order: each field
button's `..._ButtonState_True/False` value enables it only once the field
above it is filled in.

## Texts: `Language_*.bgl`

The file directory at the start of A_HDD.frg lists `Language_Chinese`,
`_Czech`, `_Dutch`, `_EnglishUK`, `_EnglishUS`, `_French`, `_German`,
`_Italian`, `_Portuguese` and `_Spanish.bgl`. Eight of them were found as
the same structure, one after another from 0x1a19a8d:

1. the text: every string in **UTF-16 big-endian**, back to back, with no
   separators;
2. straight after it, a **Java-serialized `int[]`** (`AC ED 00 05`, `75 72`,
   class name `[I`, serialVersionUID, flags `02`, 0 fields, `78 70`),
   holding `[count, offset0, length0, offset1, length1, ...]`. The offsets
   and lengths are in **bytes** from the start of the text.

Every table has **3,425 strings**, and the same index means the same text
in every language. English is the table whose string 2 is `CD list`; in
firmware 1500 it starts at 0x1af39b1. `\n` inside a string is a line break
and `%1`, `%2` ... are placeholders.

The strings are grouped by screen, in a fixed order. For example, the
address screen's strings are 575–585: `City/P.cd.`, `Country`,
`Intersect.`, `Address entry`, `Number`, `Map`, `OK`, `POI`, `Save`, `Start`,
`Street`. "New destination" is 626–636: `Address`, `City center`,
`SD destinations`, `Home`, `Intersection`, `Last destinations`, `Map/GPS`,
`Dest. memory`, `POI`, `New destination`, `Fav. destinations`.

`research/bgl_reader.py` finds the tables (`find_tables()`,
`english_table()`). `test_parcel_reader.py` checks the menu labels used by
the map viewer against firmware 1500.

## Not recovered: the screen layout

The widget positions are not in the `*Rules` classes. Widget names listed
next to their widget classes (`Background_5 vdo/uis/wdg/WImage`,
`Zoom_1 vdo/uis/wdg/WPanel`, `OverallZoom_Button` ...) were found only in
`FHDD6.FLI`, inside Jeode's compacted class data (see
[Firmware Embedded Java Application Layer](Firmware-Embedded-Java-Application-Layer)).
That data has not been decoded. So the map viewer's screens use the
firmware's screens, buttons, texts and transitions, but lay them out in
its own simple grid.

## Map viewer

The map viewer's on-screen menus are built from these screens; see
[Map Viewer Tool](Map-Viewer-Tool#on-screen-menus-nav-map-traffic-setup).
