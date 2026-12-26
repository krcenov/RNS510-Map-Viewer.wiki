# HMI Menus and Texts

**Status: ✅ Found** — the head unit's own list of screens, the buttons and
transitions on each screen, every on-screen text in all languages, the
**exact pixel layout of every screen**, the speller keyboards and the
skins (colours, images, fonts). Everything is read from
`APPS/SILVER_1/RNSMIDEC/PROG/A_HDD.frg`; firmware 1500 and the newer
6276_MOD_C14 have the same structure. `research/hmi_firmware.py` reads it
all and draws any screen as an 800×480 image.

## Where things are

| What | Where in A_HDD.frg | Format |
|---|---|---|
| Screen list, buttons, transitions | `vdo/rns/ui/*Rules.class` (962 classes) | zip entries (deflate), plain Java classes |
| Screen groups ("menu nets") | `vdo/rns/ui/mgr/UIDescriptionManager.class` | Java class |
| Screen layouts | `vdo/rns/ui/PresSpaceManager.class` (1.5 MB) | one builder method per screen |
| List item layouts | `vdo/rns/uig/xbc/list/*Component.class` | builder code |
| Button looks | `vdo/rns/uig/gen/op/std/AppearancePlugin.class`, `TextColorPlugin.class` | static `int[]` tables |
| On-screen texts | file system: `resources/VWModelTarget/<LCID>.bin` + `.inf` | UTF-16BE text + serialized `int[]` |
| Speller keyboards | `resources/VWModelTarget/Alphabet/<language>.alf` | Java object stream |
| Skin | `resources/VWModelTarget/<car>/<Day\|Night>/color_bin.ser`, `font_bin.ser`, `imagesInfo.bin`, `multiImage`; `Generic/`, `Guidance/`; `imgdefArray.ser` | see below |
| Fonts | `arial.ttf`, `VWThesisSans{,Light,Semibold}Caps.ttf` | TrueType |
| Voice-control grammar per screen | `Menu_*.cfg`, `Menu_*/Menu_*.grm`, `.voc` | zip entries (SVOX grammars) |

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

## The file system inside A_HDD.frg

A_HDD.frg starts with a file directory (from 0x6f4 in firmware 1500), then
the file contents. Each directory entry is:

| Bytes | Meaning |
|---|---|
| 1 | `0x1N`: N = width of the size field (1–4 bytes) |
| 2 | checksum (?) |
| N | file size, big-endian |
| 1 + n | n, then n bytes: `00 02` and the folder ids of the path |
| 1 + len | name length, name |

Folder ids index a NUL-separated name table that starts with `tffs0`
(`resources` = 0x16, `VWModelTarget` = 0x17, `HighLine` = 0x1e, `Day` = 0x1f
...). The files of a directory block are stored **back to back in directory
order**, so one known file position fixes all of them; `hmi_firmware.py`
anchors on the first `color_bin.ser` (the colour stream that has the font
stream exactly `size` bytes later).

## Texts: `<LCID>.bin` + `<LCID>.inf`

The language tables are `resources/VWModelTarget/<LCID>.bin` (the text)
and `<LCID>.inf` (the index), named by Windows language id: 0405 Czech, 0407
German, 040A Spanish, 040C French, 0410 Italian, 0413 Dutch, **0809 English
UK**, 0816 Portuguese. (The `Language_*.bgl` files in the directory are
something else.)

1. the text: every string in **UTF-16 big-endian**, back to back, with no
   separators;
2. straight after it, a **Java-serialized `int[]`** (`AC ED 00 05`, `75 72`,
   class name `[I`, serialVersionUID, flags `02`, 0 fields, `78 70`),
   holding `[count, offset0, length0, offset1, length1, ...]`. The offsets
   and lengths are in **bytes** from the start of the text.

In firmware 1500 every table has **3,425 strings** (6276_MOD_C14: 2,847),
and the same index means the same text in every language of one firmware;
indices differ between firmware versions. English is the table whose string
2 is `CD list`; in firmware 1500 it starts at 0x1af39b1. `\n` inside a string is a line break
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

## Screen layouts: `PresSpaceManager`

The UI bundle registers itself as a `GuiResourceService` (format
`compiled`); `getPresentationSpace(name)` calls
`PresSpaceManager.get(name)`, which calls a method of the same name — one
per screen (865 in firmware 1500, 889 in 6276). Each method builds the
screen in straight-line bytecode:

```text
new MGraphicPresSpace; setName("Menu_NAV_DEST_INPUT_ADDRESS_MAIN_EU"); setSize(800, 480)
new WRootPane "defaultPanel"; setBounds(0, 0, 800, 480); add
new VWPushButton "Button_City_1"; setBounds(10, 155, 200, 80); setAppearances(51);
    setEventSender("City"); setTextColors(5); setState(8)
  new WLabel "LabelText_3"; setBounds(20, 15, 160, 50); setLabelIdx(575);
      setForeground(59); setFontNameIdx(1); setFontSizeIdx(0); setHorizontalAlignment(1)
  new WImage "ButtonImage_4"; setBounds(0, 0, 200, 80)
...
new WImage "Background_1"; setBounds(0, 0, 800, 480); setImage(0x80000065)
```

So every widget has its class, name, bounds (relative to its parent), text
index, colours, font, alignment, image and event sender. Some properties
take a `java.awt.Point`, `Dimension` or `Rectangle` built in place
(`new Dimension(178, 65)`); the reader keeps all of its numbers (the map's
`MaxRange`, `Neutral` and `VisibleArea`, slider thumb sizes, the compass
and guidance canvas positions ...). The first child
added is drawn on top. `hmi_firmware.py` runs these methods with a small
bytecode interpreter (about 40 opcodes; 2–3 s for all screens) and returns
widget trees.

Widget classes: `VWPushButton`, `VWToggleButton`, `VWCheckBoxButton`
(`AppearanceChecked`/`AppearanceUnchecked` icons), `VWDropDownControlButton`
(left label + value), `WLabel`, `VWGUITextfield*` (text fields; the
two-line ones keep their style in `*SingleLine` properties), `WImage`,
`VWGUIList*` (rows of item components placed at
`VWListLayoutFixPositions` `AnchorsX`/`AnchorsY`), `VWGUISpellerMatch`.
`%D`/`%S` texts are filled at run time; widgets with `Visible(0)` are
alternatives switched on at run time (the map control bar has panels
`Minimized_1`, `Zoom_1`, `Buttons_1`). Widget numbers can differ between
firmware versions (the control bar's), names of most screens stay the same.

List items (`VWList_Item1_1_205` ...) are separate classes whose
`<name>Component` builds the row in its constructor and `initComponents()`,
storing widgets in fields (e.g. Setup rows: a 390×80 button with a `%S`
label at 20, 15, 350×50).

## Button looks

`AppearancePlugin.OBJECTS[n]` (132 entries) is a 12-slot `int[]` of image
ids per button state: 0 normal, 1 pressed, 2 disabled, 3 selected, 4
selected+pressed, 9 selected+disabled. `TextColorPlugin` holds the matching
colour indices for the label (−1 = the label's own colour). Appearance 43
is the standard silver button, 51 the address field buttons, 84 the Setup
rows.

## Skin

Image id `i`: file `i // 10000` (0 `Generic`, 1 the car skin, 2 `Guidance`),
record `i % 10000`. An id with bit 31 set is an **image definition**
(`imgdefArray.ser`, 816 in firmware 1500: type 1 = left/middle/right
strip, 2 = top/middle/bottom, 4 = 3×3 nine-patch, 5 = image list, each
part an image id) drawn scaled to the widget's bounds.

- `imagesInfo.bin`: int count, then per image 5 ints (width, height,
  alpha, offset, length) into `multiImage`.
- `multiImage`: images back to back, each `DDBDDB\x01B__RGB555`, u16 width,
  u16 height, u16 format (`0x0041`), then zlib of an RGB555 big-endian plane
  followed by an 8-bit alpha plane.
- `color_bin.ser`: object stream of block data: int 4·n, then R, G, B, A per
  colour (108 colours in 1500, 110 in 6276); widget colours index it.
- `font_bin.ser`: 8 font names (VW Thesis Sans Semibold/Light/Regular) and
  16 sizes; `FontNameIdx`/`FontSizeIdx` index them.

**Image placement.** `WImage` is painted by `ImageUI` → `ImagePainter` →
`NewImagePainter.drawNoTexture`: the image at its own size from the
widget's top-left corner plus the image's offset, clipped to the widget.
`ImageInfo(id, w, h, alpha, offset, count, top, left, bottom, right)`
holds that offset, but `ImageInfoTable` builds every image with the
6-argument constructor, which passes 0 for all four margins; the skin's
image and DDB sizes agree. So every plain image is drawn from the top-left,
never centred. `ImageUI` passes the widget's `Orientation` as a texture
mode (16 horizontal, 32 vertical, 48 full tiling) when it is set; no
widget sets it. Two cases that show it:

- Map/GPS's OK button: `Icon_8` is 70×59 at (0, 80) in the 100×160 button,
  the "OK" image 100×80 with the text in its middle, so the text lands
  centred in the button's lower half.
- Route options: the avoid icons (70×80) in 100×80 boxes sit at the left,
  clear of the button text.

54 widgets have an image larger than their bounds and 594 a smaller one.

Skins: `HighLine/Day` (silver buttons, blue title band, orange Setup band),
`Skoda/Day`, `Sport/Day`, `Touareg/Day`, `Touareg/Night`. In both firmware
1500 and 6276 the Touareg Night files are byte-identical to Touareg Day.

## Speller keyboards: `.alf`

`Alphabet/<language>.alf` is a Java object stream of block data and
strings: the number of layouts (42 in 1500, 70 in 6276), then per layout
its name (`Upper_Match`, `Lower_Match`, `SpecialChar_Match`, `GPS_LAT`,
`Numbers` ...), XML name, the key templates it uses (`LetterButton`,
`ButtonDel`, `UmlautButton`, `ButtonOK`, `CursorButton`), and per key: x, y,
width, height, flags (2, −1), index, label, template index and typed value,
plus icon image ids for special keys. Keys at y = 20/100/180/260 are the
accent pop-up of the letter before them (À Á Â ... behind A). `Upper_Match`
(the address speller) is 7 letters of 97×80 per row from (10, 75), two
delete keys and a 100×160 OK key on the right, `-`, the accent key, a
special-character key and the space bar. The template buttons themselves
(`LetterButton_1` ...) are in the speller screen at (0, 0).

## Map icons: `map/*.png` and `mappoiicons.prop`

The file system's `map/` folder holds the map renderer's own PNG icons (134
in firmware 1500, 129 in 6276_MOD_C14): the destination flag `Zielflagge`
and stopover flags `ZWISCHENZIEL` (`_PASSED`, `_SOFT`), Canadian road
shields `can_h_UL` / `can_sh_3_UL` / `can_tch_UL` (highway, secondary
highway, Trans-Canada — not a car cursor), POI shadows `POI_SCHATTEN_*`,
`DOWNTOWN`, `EXIT_ACCESS`, `INTERSECTION`, the ten `VIP_*` destination
categories, `DestMarker_UL`, `AvoidAreaMarker_UL`, 26 TMC event signs in a
`_G` (grey) and `_R` (red) version plus `TMC_SHADOW_TYPE1-3`, `traffic_light`,
US shields (`highway_icon`, `interstate_icon`, `us_state_highway_UL`),
`fog_day`/`fog_night` (800×30 horizon fog for the 3D view), and in 6276 the
`GooglePin_A`–`J`, `google_blue` search-result pins. Most come as `_2D` and
`_3D` (perspective) versions with a matching shadow image.

`map/mappoiicons.prop` (text) ties them to POI categories (`Category_ID` of
`POI.DB3`):

- `Shadows`: 7 shadow shapes (0 square, 1 small, 2 round, 3 small round,
  4 downtown, 5 exit, 6 intersection), 2D and 3D; default 0.
- `CatIDWithShadow`: border crossing 7366 → round, city centre 7379 →
  downtown, rest area 11026 → small round, VW centre 40020 → round, parking
  11023 → small, motorway access 9970 / exit 9971 / access+exit 11035 →
  exit, motorway intersection 9969 → intersection.
- `Perspective`: categories drawn with the firmware's own icon instead of
  the database's: 7379 `DOWNTOWN`, 9970/9971/11035 `EXIT_ACCESS`, 9969
  `INTERSECTION`.
- `TrafficInfo`: 28 TMC event categories → icon id, severity, priority.

The icons are drawn at their own pixel size on the 800×480 screen (a POI
tile is 34×39). The current-position marker (a red ring around the car
position) is not among them and not a skin image: the native map engine
draws it, and the map configuration only holds vehicle colours.

## The map screen

`Menu_MAP_MAIN` holds the map itself (`WMap`) and its buttons:

- `WMap` `CenterPointX` = 400, `CenterPointY` = 330: the car position sits
  there when the map follows the car, but `Menu_MAP_MAINRules` changes it
  at run time. `CenterPointY` is 240 (the screen's middle) with north up
  in 2D and 330 otherwise (heading up, or `Nav_Map_Perspective` 3D).
  `CenterPointX` follows `Nav_SplitScreen_Content`: 600 with the split
  screen on the left (visible area `400.75.300.320`, the compass column at
  x 700), 200 with it on the right (`100.75.300.320`, compass at x 0), 400
  without (`100.75.600.320`). Every
  screen with a map has its own centre point: Map/GPS
  (`Menu_NAV_DEST_INPUT_MAP_GPS_MAIN`, where the crosshair is) 400, 265;
  the destination-info and POI maps (`Menu_NAV_SELECT_POIDEST_MAP`,
  `..._DEST_MEM_INFO_MAP`) 387, 225; others 387, 200 and, for the small
  maps beside a list, 185, 211 and 185, 153.
- `Menu_NAV_SELECT_POIDEST_MAP`, `..._DESTMEM_MAP` and `..._LASTDEST_MAP`
  (a list entry shown on the map) share one layout: the title (`%D` /
  `%F`, the name; the POI screen adds the category icon `Icon_1`, 34×39 at
  (30, 13)), overview `RocketZoom_Button_1` (10, 75), centre on the object
  `BT_Auto_Zoom_1` (10, 155), zoom + (10, 315) and − (10, 395), and
  Details `BT_Show_Details_1` (690, 395) back to the details screen.
- The Map/GPS crosshair is a skin image named by that screen's `WMap`:
  `GraticuleAppearanceUp` 11007 and `GraticuleAppearancePressed` 11006
  (while the map is dragged), 245×270 pixels — a red cross inside a
  dithered dark ring, centred on the centre point. It is taller than wide
  in pixels, so on the wider-than-5:3 panel it shows round.
- `MapOrientation_Button_1` at (700, 5, 100, 80): the compass.
  `Menu_MAP_MAINRules` sets its `LabelBitmap_1`: north up
  (`Nav_Map_IsOrientationNorthUp`) image 14263, a bold N with the needle
  up; heading up one of 16 images 14243–14258, the needle at the direction
  of north on the screen (`Nav_PositionInfo_NorthDirectionValue`, degrees
  clockwise): 14243 + the first of 23, 45, 67, 90, 112, 135, 157, 180, 202,
  225, 247, 270, 292, 315, 337, 360 above that value. Pressing it
  (`NorthUpRotation_Button`) toggles the orientation.
- `CarCenter_Button_1` at (700, 85, 100, 80), icon 13644: shown below the
  compass only while the map is moved away from the car.

`ControlBar_Map` is the bar along the bottom: minimise, View, Navigation,
the source button that carries the clock in its label (`Text_Clock_1` is a
separate clock text), Extras and the scale button. The scale button has a
`%D` text for the value and a label for the unit ("500" and "m"), and a
`LabelBitmap` for the scale bar; the next image id lower is the plain bar,
the one set is the auto-zoom variant. The View button shows the current
view, the 2D icon being `Button_4`'s image in `Menu_MAP_POSITIONMAP_OPT`.

## Touching the map

A touch on the map is `SystemEvent_MAP_CLICKED` (`MenuNet_GENERALRules`):
the unit shows `Overlay_PO_MAP_CLICKED_WAIT` while the map engine looks for
objects in the touched area, then on `SystemEvent_MAP_CLICKED_SEARCH_FINISHED`
goes by `Nav_MapConfig_NumberOfClickedObjects`:

- none (`..._SEARCH_FINISHED_NO_RESULT`): `Overlay_PO_MAP_CLICKED_NO_OBJECTS`,
  "No objects found in selected area." with OK;
- one: `Handler_MAP_OBJECT_OPTIONS` opens the options screen for the
  object's type (`Nav_MapConfig_ClickedObjectType`);
- several: `Menu_MAP_SEL_OBJECT`, "Select object:", a list of
  `Nav_MapConfig_ClickedObjectList`; a row opens that object's options.

The wait pop-up is `Text_1` "Collecting information for the selected
area. Please wait..." with Cancel (`Button1_1`), which leads to
`Overlay_PO_MAP_CLICKED_CANCELLED`.

Options screens, each in a NOGUIDANCE / SINGLE / TOUR / WPTOUR variant for
the guidance state:

- `Menu_MAP_OBJECT_OPTIONS_POI_*`: title `%F` (`Nav_MapConfig_ClickedObjectName`),
  a scrolling text `%D` (`Nav_MapConfig_ClickedObjectData`), Save
  (`Nav_AddressBook_SaveMapClickedObject`), the phone button (enabled when
  `Nav_MapConfig_IsPhoneCallPossibleForClickedObject`) and Start (or
  stopover in a tour).
- `Menu_MAP_OBJECT_OPTIONS_FAV_*`: a saved destination, the same without
  Save.
- The `_TOUR` variants (a route is set) have Save (POI only, 10, 395), the
  phone button, *Stopover* `ButtonInermDest_1` (330, 395;
  `Nav_Tour_NewIntermediateDestination`, greyed out at
  `Nav_Tour_MaxNoOfIntDest`) and *As dest.* `ButtonDestination_1`
  (560, 395). The title is formatted from text 166 "POI: %1" / 165
  "Favourite: %1" (firmware 6276 numbering).
- `Menu_MAP_OBJECT_OPTIONS_DESTINATION`: "Destination:", the destination's
  text `%F` with Prev / Next and Start.
- `Menu_MAP_OBJECT_OPTIONS_TRAFFICEVENT_TMC` / `_MANUEL`: a traffic event,
  "TMC message": the message in a `VWGUITextfieldTMC` (`Text_Area_1`), its
  source `%F` (`Source_1`), Bypass and Route options.

### Touch or drag

`WMap$MouseInputHandler.mouseDragged` decides. For maps of `MAPType` ≠ 1 a
touch only becomes a drag once it has moved more than the map's
`DragDetectionThreshold` (in 800×480 pixels) in x or y from where it went
down; until then it stays a click (`m_clickEvt`). Past it, the handler
sends `MapRendererControl.mapDragEvent(start, now)` and moves the start
point. `Menu_MAP_MAIN` (type 0) has 10, the list-entry maps (types 12,
13) 4.

### The Map/GPS joystick

Map/GPS is `MAPType` 1 and takes the other branch of the same handler. Its
`WMap` has `MaxRange` = `Dimension(178, 65)`, `Neutral` = `Point(172, 59)`,
`SpeedFactorX`/`Y` 300/400 and `TimeoutCenter` 10:

- `mousePressed`: only a press inside the graticule (its 245×270 image
  around the graticule position) starts dragging; the graticule shows
  `GraticuleAppearancePressed`. `setNeutralArea()` makes the neutral box
  `Rectangle(centre − Neutral, 2 × Neutral)`.
- `mouseDragged`: the graticule follows the finger, limited to `MaxRange`
  from the centre point in x and y. `mapDragEvent` is sent with type 3 when
  it enters the neutral box, 2 when it leaves it, 0 while it moves, with
  the start point and the graticule position.
- `mouseReleased`: a press that never dragged is `mapClickEvent` at the
  press point (also off the graticule); otherwise `mapDragEvent` type 1.
  The graticule goes back to normal, and a `Timer(TimeoutCenter)` (10 ms,
  no repeat) moves it back to the centre point.
- `setValuesToControl()` hands `SpeedFactorX`/`Y` to the native map engine
  (`MapRendererControl.setSpeedFactor`); the scrolling itself happens
  there, so the units of 300/400 aren't visible in the Java code. The
  scroll band between `Neutral` and `MaxRange` is only 6 pixels wide, so
  the map scrolls at full speed once the graticule is pushed to its limit.

## Destination details

`Menu_NAV_SELECT_<LASTDEST|DESTMEM|TOPDEST>_DETAILS` (Last destinations,
Destination memory, Favourite destinations) show one entry `%F`
(`Text_2`) with Prev / Next, *Show on map* (`MAPBtn_1`, the list's
`_MAP` screen) and *Select* (`SelectBtn_1`).

## NAV main and the tour plan

The NAV key opens one of four screens for the route state:
`Menu_NAV_MAIN_<NOGUIDANCE|GUIDANCE>_<SINGLEDESTMODE|TOURMODE>` (also
`_WPMODE` and `_RECORDING_WPMODE` for waypoint tours). They share one
layout; the differences:

- `Button_6`: *Start* (`ControlBar_StartRG`) without guidance, *Stop*
  (`ControlBar_StopRG`, `Nav_Journey_StopGuidance`) with it.
- `Text_2` (`%D` single, `%F` tour): in tour mode formatted from text 555
  "Tour: %1", 556 "... Destination: %2" or 557 "... Next stopover
  destination: %3" (`Nav_Tour_TourName`, `Nav_Tour_DestinationOfTour`,
  `Nav_Tour_NextIntermediateDestination`). Tapping it
  (`Text_Area_BTNField_1`) opens the tour plan, `Show_NAV_TP_MAIN`.

`Menu_NAV_TP_MAIN` ("Tour plan: %1", text 855) lists the tour: starting
point, stopovers, destination. A row opens `Menu_NAV_TP_MAIN_DETAIL`
("Destination data:"): `Text_2` from 847 "Tour starting point:\n%1",
844/845 "Stopover destination %1 (direct / nearby):\n%2" or 837
"Destination:\n%1" (835–843 add the remaining time or arrival time and
distance during guidance), with Prev / Next, Map (`Map_1`), Delete
(`Delete_1`, confirmed by `Overlay_PO_NAV_TP_INTDEST_DELETE_CONFIRM`, 1282
"Are you sure you want to delete?\n%1"), Type (direct / nearby), Move
(`Menu_NAV_TP_INTDEST_MOVE_SEL`, "Move object"), New and Start. Its map is
`Menu_NAV_TOURPLAN_INFO_MAP`, the same layout as the list-entry maps
without Details.

Text numbers differ between firmware versions (733/734 are "Stopover
destination" / "New destination" in 1500 but vCard texts in 6276). Each
`*Rules` class lists the numbers it formats as plain numeric strings in
its constant pool, so they can be read from the firmware in use
(`HmiFirmware.rule_text_ids()`).

## Guidance pictograms

The turn arrows are composed by the firmware from parts, in
`resources/VWModelTarget/Guidance/`:

- the Guidance image set (skin image ids 2xxxx, 220 images): road arms,
  arrowheads, roundabout pieces, 16-direction arrows, the compass dial in
  16 rotations, the distance bar's frame and segments;
- `<variant>/guidanceInfoFile.bin` (`VWHU_2D`, `VWHU_25D`): int count,
  then per pictogram `id`, `n`, and `n` ints in 7-int layers `(group,
  image id, x, y, w, h, 0)`, in the guidance canvas's coordinates. Group 0
  is always drawn; groups 1… are optional: the side roads of a junction,
  or the distance bar's fill (group *n* = *n* of 13 segments);
- `PictogramDescriptions_<variant>.idx`: named entries, each `u32 size`,
  `u32 name length`, the name, then the pictogram id and the junction-arm
  description used to pick the optional groups. Names include `Turn-0`,
  `Turn-045_r`/`_l`, `Turn-090_*`, `Turn-135_*`, `Roundabout-RHD-*` /
  `-LHD-*`, `Exit_L`/`_R`, `Exit_Exit_*`, `Exit-Parallel_*`, `Fork-*`,
  `Follow`, `U-Turn-Left`/`-Right`, `Arrived`, `Destination-000`…`-337`
  (the arrow towards the destination off the road network), `Compass-000`
  …`-337`, `DistanceBar` and `Prepare-*`.

`VWHU_25D` has the same names and layout with the 2.5D images; its
`Compass-NNN` are the round compass dial (one 323×194 image per 22.5°),
where the 2D set's are a plain arc.

The `VWICD_2D` / `VWICD_25D` descriptions (the instrument cluster) use
other pictogram ids and have no `guidanceInfoFile.bin`; `VWICD_BAP` maps
the same names to the codes sent to the cluster over BAP (with extra
`DirectionToRoute-*`, `DirectionToTarget-*`, `DirectionToWaypoint-*` and
`Prepare-Turn-*` entries), and the cluster draws its own symbols.

The head unit shows them in `VWGUICanvasGuidance` (`NavSymbol_1` of
`Splitscreen_Container`, 400×309): `Arrows2DBounds` (31, 13, 309, 231),
the distance bar `Bargraph2DBounds` (337, 60, 32, 166), the distance
`Distance2DBounds` (235, 194, 145, 41, right-aligned), the destination
`DestStreet2DBounds` at the top and the current street at the bottom,
colour 64 in font 1/0. The split screen container also holds the compass
(`VWGUICanvasCompass`), maneuver list, tour plan, GPS viewer, off-road and
overview maps, chosen by its dropdown.

`Menu_NAV_ROUTE_MANEUVERLIST_LIST` ("Manoeuvre list"),
`..._MANEUVERLIST_DETAIL` (text 669 "In %1 %2:\n%3") and
`Menu_NAV_ROUTE_ROUTELIST_LIST` ("Route list", 712 "Destination:\n%1")
list the route; the NAV main screen's Route button opens them during
guidance.

## The map bar's Navigation button

`ControlBar_Map`'s `ControlBar_Button3_1` (`VWControlMapNavButton`) holds
one panel per state: `NoGuidance_1` ("Navigation"), `GuidanceSingle_1`
(flag icon 14035 and a two-line `%F`), `GuidanceTour_1` (icon 13619),
the waypoint variants and `NoCorridor_1`. The `%F` text is filled from
`Nav_Guidance_DistanceToDestination` and
`Nav_Guidance_EstimatedTimeOfArrival`.

Its push-up is the generic `GUI_PushUp_Dynamic_Map`; `Menu_MAP_MAINRules`
reacts to item ids `NOGUIDANCE_NAV_1`–`4`, `GUIDANCE_NAV_SINGLE_1`–`5`,
`GUIDANCE_NAV_TOUR_1`–`6` and the waypoint ones. Each item is its own list
item class (`VWList_Item_1_1_182` = `NOGUIDANCE_NAV_1`, …) whose
`initialize()` loads its text with `sipush`:

| Item | Text | Action |
|---|---|---|
| `NOGUIDANCE_NAV_1` | Start route guidance | `Load_NAV_CALC_ROUTE_FROM_MAP` |
| `NOGUIDANCE_NAV_2` | Enter new destination | `Load_NAV_DEST_INPUT_DESTINATION_FROM_MAP` |
| `NOGUIDANCE_NAV_3` | Route options | `ShowMenu_NAV_ROUTE_OPTIONS_MAP_MAIN` |
| `NOGUIDANCE_NAV_4` | (flag destination) | `Nav_AddressBook_SaveFlag` |
| `GUIDANCE_NAV_SINGLE_1` / `TOUR_1` | Stop route guidance | `Nav_Journey_StopGuidance` |
| `GUIDANCE_NAV_SINGLE_2` (and `TOUR_1`'s 2nd text) | Enter stopover destination | `Nav_Tour_NewIntermediateDestination` |
| `GUIDANCE_NAV_SINGLE_3` / `TOUR_3` | Congestion ahead / Congest. ahead | `ShowMenu_MAP_ROUTE_CONGESTION_AHEAD` |
| `GUIDANCE_NAV_SINGLE_4` / `TOUR_4` | Route options | route options |
| `GUIDANCE_NAV_TOUR_5` | Save | save the tour |
| `GUIDANCE_NAV_TOUR_6` | Tour plan | `Show_NAV_TP_MAIN` |

## Waypoint navigation

The NAV main screen has three waypoint variants: `..._NOGUIDANCE_WPMODE`
(*Start*, *Waypoint tour*, the tour text `%F` beside "Tour: / From: / To: /
Next Waypoint:", title "Waypoint navigation"), `..._RECORDING_WPMODE`
(*Stop recording*, *Save current position as waypoint*) and
`..._GUIDANCE_WPMODE` (*Stop*, *Previous* / *Next*, *Turn around waypt
tour*, *Select waypoint*). The rules use `Nav_WaypointNavigation_*`
controls (`ActivateNextWaypoint`, `ReturnToStart`,
`AddPositionAsWaypointManNow`, `StopRecording`, `RecordingMode` …).
`Menu_NAV_WP_START_TOUR_MAIN` ("Start from which waypoint tour?") offers
*From the first*, *From the closest*, *Turn around waypt tour* and *Select
waypoint*. On the map bar the Navigation button has `NoGuidanceWP_1`,
`GuidanceWP_1` and `RecordWP_1`; the push-up items' texts are
`GUIDANCE_NAV_WP_1` "Stop route guidance", `_2` "Next" / "Previous", `_3`
"Turn around waypoint tour" / "Add current position as waypoint",
`NOGUIDANCE_NAV_WP` "Start waypoint tour" / "Enter new destination"
(`RECORD_NAV_WP_*` load no text).

## Congestion and blocked roads

`Menu_MAP_ROUTE_CONGESTION_AHEAD` ("Set length of congestion") is a map
screen with a length field (`FieldClickResolver_1`, `Text_1` `%D`,
`Nav_MapNav_CongestionLength`), zoom buttons and OK
(`Nav_MapNav_ConfirmCongestion`, then
`ShowOverlay_PO_MAP_ROUTE_CHANGED_HINT`). Temporary blocks are listed in
`Menu_NAV_ROUTE_DEL_TEMP_CONGESTION_LIST` ("Remove exclusion"); permanent
ones have their own screens (`Menu_NAV_ROUTE_PERMANENT_MAIN`,
`..._BLOCK_BEGIN/END_LIST/MAP`, `..._DEL_PERMANENT_CONGESTION_*`).

## Speech files

`resources/speech_de_DE_LONG.properties` / `_SHORT.properties` (German,
about 1,280 entries each) are the voice-control dialogue prompts
(`t600113=zwischenziel einfügen.`, `t705=spurempfehlung eingeschaltet.`,
`… tone_sds_rogerbeep`), keyed by text index. They hold no turn-by-turn
announcements: those are composed by the navigation engine and spoken by
the SVOX synthesizer (`speech/synth/`).

## Lane guidance plate

`Menu_MAP_MAIN`'s `Control_LaneGuidance_1` (`VWGUICanvasLaneGuidancePlate`,
`Nav_Guidance_LanePlateInfo`, 300×52 at (250, 15)) is painted by
`LaneManager`. `resources/VWModelTarget/Lane/Lane.info` lists
`type,mask,image` lines; the images are Generic skin images (set 0):

- type 1, the lane tiles (31×52): masks 1 sharp right (137), 4 right
  (133), 8 slight right (129), 16 straight (125), 32 slight left (127),
  64 left (131), 128 sharp left (135), 256 U-turn (135), 512 no arrow
  (142); mask + 1024 is the filled tile of a recommended lane (136, 132,
  128, 124, 126, 130, 134);
- type 2, the plate's ends (5×52): 1 → 140, 2 → 138, 4 → 141, 8 → 139
  (solid and dashed left / right ends);
- type 3, the separator between lanes: 143.

`paintLaneGuidance` draws an end, the lane tiles with separators between
them, and the other end, centred in the plate. These masks are the
navigation engine's, not the parcel's lane arrow bits
([Parcel Lanes](Parcel-Lanes)): straight is 16 here, bit 0 there.

## Tour memory

Tour mode's Memory button: *Load tour* (`Menu_NAV_LOAD_TOUR_LIST`, then
`Menu_NAV_LOAD_TOUR_DETAIL` with Next / Prev / Select and the tour formatted
from 511–521 "Tour: %1 / Stopover dest. n / Destination"), *Save tour*
(`Menu_NAV_EDIT_TOUR_NAME`, a free speller `VWGUISpellerFree`, then
`Overlay_PO_NAV_TOUR_SAVED_SUCCESS` "Tour saved.") and the tour memory
`Menu_NAV_TOUR_MEM_MANAGE_MAIN` (829 "%1 tour(s) in memory", *Delete all
tours* with `Overlay_PO_NAV_DEL_TOUR_MEM_CONFIRM`, *Delete/rename tours* →
`Menu_NAV_MODIFY_TOUR_LIST`).

## Lists and number entry

Lists (`VWList`) place rows at `VWListLayoutFixPositions` `AnchorsX` /
`AnchorsY`; the row looks come from `vdo/rns/uig/xbc/list/<Item>Component`
(built in the constructor and `initComponents()`). The scrollbar
`WScrollBar` contains a `WSlider` whose thumb is `ThumbAppearanceUp`
(`ThumbAppearanceDisabledUp` when everything fits) with a `RippleImage`
grip, sized by the visible share of the list.

- House number: `Menu_NAV_DEST_INPUT_HOUSENUMBER_SPELLER` with the
  `Numbers` keyboard.
- GPS: `Menu_NAV_DEST_INPUT_MAP_GPS_LAT` / `_LON` with the `GPS_LAT` /
  `GPS_LON` keyboards. The fields are `EntryField_1` (hemisphere, N/S or
  E/W), `EntryField_Hours_1` (degrees), `EntryField_Minutes_1` and
  `EntryField_Longitude_1` (the seconds), with cursor keys to move between
  them.

## Map viewer

The map viewer draws its on-screen menus from these screens; see
[Map Viewer Tool](Map-Viewer-Tool#on-screen-menus-nav-map-traffic-setup).
