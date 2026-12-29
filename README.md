# Hubitat Samsung TV Remote

Hubitat driver for Samsung Tizen TVs (2016 and later): power, remote keys, apps and presets over the
TV's local websocket API, with an optional SmartThings connection for data the local API does not
provide.

Based on [Dave Gutheinz's Samsung TV Remote](https://github.com/DaveGut/HubitatActive/tree/master/SamsungTvRemote),
with his agreement; the changes below are on top of his 2.3.9b. Thank you, Dave, for the driver.
Support thread: [[RELEASE] Samsung TV Remote (2016 and later TVs)](https://community.hubitat.com/t/release-samsung-tv-remote-2016-and-later-tvs/166829).

## Install

- **Hubitat Package Manager:** install from the manifest URL
  `https://raw.githubusercontent.com/hubitrep/SamsungTvRemote/main/packageManifest.json`.
- **Manually:** Drivers Code → New Driver → Import, with
  `https://raw.githubusercontent.com/hubitrep/SamsungTvRemote/main/SamsungTVRemote.groovy`.

On the TV, turn on AirPlay (the driver finds the TV through it; not needed if you type the IP) and,
under Settings → General → Network → Expert Settings, Power On with Mobile and IP Remote.

Then add a virtual device with the Samsung TV Remote driver, turn the TV on, leave the IP blank and
click Save. The driver finds the TV on the network; with several TVs, pick one under **TV** and save
again. Follow Dave's [installation guide](Docs/Installation.pdf) for the rest.

If the TV isn't found, it is a 2016-2017 TV (no AirPlay), the hub is on another subnet or VLAN, or
AirPlay is off in the TV's settings. Type the IP instead, ideally with a DHCP reservation. To switch
to another TV, clear the IP and save, or run **Find TVs**: with several TVs found, pick one under **TV** and
save. Discovery is tested on hub firmware 2.5.2 and later.

After a power cut the hub may not find the TV again until the hub restarts: a TV that drops off the
network without signing off, then comes back under the same name, is missing from the hub's search
results. Standby is not affected: the TV signs off when it goes to standby. A DHCP reservation
keeps the TV reachable either way.

## Moving from Dave's version

The driver keeps its name (`Samsung TV Remote`) and namespace (`davegut`), so existing devices keep
working and nothing has to be recreated.

- **Installed with HPM:**
  1. **Package Manager Settings** → **Un-Match a Package** → **Remove a Matched Package**: pick
     "Samsung TV Remote" (Dave's package).
  2. **Match Up**: pick "Samsung TV Remote (hubitrep)".
  3. **Repair**: pick "Samsung TV Remote (hubitrep)" to download the code.
- **Installed by hand:** open the driver in Drivers Code, Import from the URL above, and Save.
- **Installed from Dave's bundle:** import the driver as above. The `davegut` libraries the bundle
  added to Libraries Code are no longer used by this driver.

Each TV device updates itself at its next power poll; its settings are kept.

## SmartThings

The driver can also get information from SmartThings: picture and sound mode, input source and the
app that is playing. For that it needs a SmartThings key. The **Samsung TV SmartThings Link** app
gets that key for you and keeps it working.

**What you need**

- A SmartThings **Developer Plan** subscription ($4.99 a month in the US). It is sold in the US,
  Korea, Belgium, France, Germany, Italy, the Netherlands, Poland and the UK.
- Your TV already working in Hubitat with this driver.
- Your TV in the SmartThings app on your phone.

You do this once.

### Step 1: Subscribe to the Developer Plan

1. Go to the [SmartThings API plans](https://developers.smartthingsgdev.com/smartthingsapi) page.
2. Under **Developer**, click **Get Started**.
3. Sign in with your Samsung account (the one your SmartThings app uses) and subscribe.

### Step 2: Create your SmartThings access

1. Go to the [SmartThings Developer Center console](https://developer.smartthings.com/console).
2. Click **Service Integrations**, then **Get Started**.
3. Fill in the form like this:

   | Field | What to enter |
   |---|---|
   | App Display Name | `Hubitat Samsung TV` |
   | Redirect URIs | `https://cloud.hubitat.com/oauth/stateredirect` |
   | Target URL | leave it empty |
   | OAuth scopes | `r:devices:*` and `x:devices:*` |

4. Finish. SmartThings shows a **Client ID** and a **Client Secret**. Copy both into a note: you
   need them in Step 4. Keep the secret private.

These steps follow SmartThings' own
[instructions](https://developer.smartthings.com/docs/service-integrations/app-setup).

### Step 3: Add the app to Hubitat

With HPM: open **Hubitat Package Manager**, choose **Modify**, select **Samsung TV Remote (hubitrep)** and
add **Samsung TV SmartThings Link**. Without HPM:

1. In Hubitat, open **Apps code** (in the menu on the left, under **For developers**).
2. Click **+ Add app**.
3. Click the **⋮** button at the top right, then **Import**.
4. Paste this address and click **Import**:

   `https://raw.githubusercontent.com/hubitrep/SamsungTvRemote/main/SamsungTVSmartThingsLink.groovy`

5. Click **Save**.

Then open **Apps** in the menu, click **+ Add user app**, then **Samsung TV SmartThings Link**.

The app's page opens:

![The app's page before setup](Docs/images/smartthings-link-1-new.png)

### Step 4: Enter your Client ID and Client Secret

1. Click under **Client ID**, paste the Client ID from Step 2 and press Enter.
2. Click under **Client secret**, paste the Client Secret and press Enter.

The secret field empties again and says **saved**. That is normal: the app keeps it hidden.

![Client ID entered, secret saved](Docs/images/smartthings-link-2-sign-in.png)

### Step 5: Sign in to SmartThings

1. Click **Sign in to SmartThings**. SmartThings opens in a new tab.
2. Sign in with your Samsung account and allow access. If it asks which devices, include your TVs.
3. When the tab says **Signed in to SmartThings**, close it.
4. Back on the app's page, reload the page. It now says **Signed in**.

### Step 6: Choose your TVs

1. Under **3. TVs**, click **Samsung TV Remote devices to keep linked**, tick your TVs and click
   **Update**.
2. If you have more than one TV in SmartThings, a box appears for each TV: pick the same TV in that
   list.
3. Click **Done**.

![Signed in, one TV linked](Docs/images/smartthings-link-3-linked.png)

That's it. The app keeps the key working from now on; there is nothing more to do.

### Check that it worked

Open the app again: it says **1 TV linked** (or however many you chose).

You can also open your TV in **Devices** and look under **Preferences**: **Connect to
SmartThings** is on and **SmartThings API Key** is filled in. Don't change these fields; the app
updates them by itself.

![The TV's SmartThings preferences, filled in by the app](Docs/images/smartthings-link-4-tv-settings.png)

### If something goes wrong

- **A TV says "not linked yet":** set up the TV in Hubitat first (it needs its IP address), then
  open the app and click **Done**.
- **The app says "Signed out by SmartThings":** click **Sign in again** and repeat Step 5. This can
  happen if the hub was off for a long time.
- **To stop using it:** click **Sign out and remove the key from the TVs**, then remove the app.

**Good to know:** the Developer Plan allows 100,000 SmartThings calls a month. With the TV's
**SmartThings Poll Interval** at 15 minutes (the default), one TV uses about 5,800 a month, so
several TVs fit. Don't set it to 1 minute: one TV would then use almost the whole allowance.

## Apps the scan does not find

**Scan for App Codes** tries a fixed list of app IDs. For an app it misses:

- **With SmartThings connected:** open the app on the TV with its remote. The driver adds it to its app
  list, and **App Open By Name** then works with its name.
- **Without SmartThings:** type the app's ID in **App Open By Name** (for example
  `rJyOSqC6Up.PPlusIntl`). The driver adds the app to its list, so its name works afterwards, in
  presets too.

To check an ID, open `http://<TV IP>:8001/api/v2/applications/<ID>` in a browser while the TV is on.
The TV answers with the app's name when it knows the ID.

## Tester

The optional **Samsung TV Remote Tester** app runs the driver through a set of tests on your TV and
writes a report to paste in the support thread. Its page (**Open tester**) shows each test as it
runs and asks you what only you can see, such as when the picture came on. See [tests/README.md](tests/README.md). With HPM, add
it to an installed package with **Modify**.

## Changes

### 2.4.12 (driver 2.4.12)

- **App Open By Name** also takes an app ID, for an app that **Scan for App Codes** does not find. See
  [Apps the scan does not find](#apps-the-scan-does-not-find).
- **Scan for App Codes** also finds Paramount+ (international) and Big Player.

### 2.4.11 (driver 2.4.11, Tester 0.5.0, new SmartThings Link 0.1.0)

- New optional app **Samsung TV SmartThings Link** (beta): signs in to your SmartThings account and
  keeps each TV's SmartThings key renewed. Requires a paid SmartThings Developer Plan subscription.
  See [SmartThings](#smartthings).
- Driver: new command **setSmartThingsKey**, used by the Link app.
- Driver: **appName** shows the app's name whenever SmartThings reports an app the device has a code for.
- Tester: tests for the SmartThings functions (status, volume, volume keys, mute, picture and sound
  mode, input, channel), run when the device uses SmartThings.

### 2.4.10 (Tester 0.4.0; driver unchanged)

- The Tester has its own page (**Open tester** on the app page). Each test shows as it runs, with a
  countdown to the end of the step it waits on.
- Where only you can tell, it asks, next to the test: choose Allow on the TV, whether the Home screen
  showed, whether the screen went off, when the picture came on, whether art shows, whether the app
  opened, whether AirPlay is on. Turn off **I'm at the TV** for a run with no questions.
- It also asks about two TV settings the TV doesn't report (Power On with Mobile, IP Remote), checks
  the device's MAC against the TV and the hub, and reads the TV's status every 5 s around power off
  and on.
- A remote with every driver command, plus Send key, works outside a run; its log shows what the TV
  answered to each press.
- Tests are numbered in the order they run.

### 2.4.9

- Keys are no longer lost on TVs that take more than 3 s to accept the connection (seen on a 2022
  QN95B): the TV refuses them until then, and the driver now sends them again once it accepts.
- Spaces around the TV IP address are removed on Save.
- Install notes list the TV settings the driver needs: AirPlay, Power On with Mobile, IP Remote.
- Tester 0.3.2 counts a key the TV refused and the driver sent again once.

### 2.4.8 (beta)

- SmartThings: `appName` and `nowPlaying` show the playing app right after the upgrade; 2.4.7
  waited for the app to change.
- SmartThings: leave the Device ID blank and the driver finds the TV on the account. With several
  TVs, pick one under SmartThings TV and save again.
- Tidier logging in the driver and in the Tester (0.3.1).

### 2.4.7 (beta)

- SmartThings: on 2025 and later TVs, the driver looks up the app that is playing, as it does on
  older TVs. Before, `appName` stayed unset and `nowPlaying` read `null: <app code>`.

### 2.4.6 (beta)

- SmartThings: the picture and sound mode lists used by the toggle commands refresh while the TV
  is on. Before, they were read only on Save, and a TV that was off could list fewer modes.

### 2.4.5 (beta)

- SmartThings: picture and sound mode work on TVs that report them as `samsungvd.pictureMode` and
  `samsungvd.soundMode` (2025 models). Before, the SmartThings poll failed on those TVs.

### 2.4.4 (beta)

- With the IP left blank, Save finds the TV over mDNS (AirPlay) and confirms it with a request to
  the TV's REST API. With several TVs, pick one under **TV** and save.
- When a TV that was on stops answering, the driver looks for it again and follows it to its new
  IP, matching it by MAC. It searches at most once every 5 minutes.
- New command **Find TVs** searches again and logs the TVs found.
- The tester gained a Discovery test (tester 0.3.0).

### 2.4.3 (beta)

- Frame TVs: `artModeStatus` is read over the art channel at configure, after each power change and
  after `artMode`, and `artMode` sets art mode there instead of sending a blind `KEY_POWER`. Before,
  the driver never opened the art channel, so `artModeStatus` stayed `none`. `KEY_POWER` remains the
  fallback for a Frame that doesn't answer on it.
- A late close report from a replaced socket no longer marks the new one closed.
- Refresh also polls the TV's power state; before, it only refreshed SmartThings attributes.
- While the TV shows its "allow" dialog for a new connection, keys wait up to 30 s for the TV's
  answer instead of going out after 3 s and being lost.
- New preference: trace logging of the TV's messages (token masked) for 30 minutes. The tester in
  [`tests/`](tests/README.md) reads it.

### 2.4.2

- With SmartThings, `inputSource` reads and sets the input through `samsungvd.mediaInputSource`
  when the TV reports it (2018 and later TVs leave the standard `mediaInputSource` empty).
- The switch logs at info when it changes, including when the TV is turned on or off with its own
  remote.
- `on()` resends Wake-on-LAN at 10 s and 20 s until the TV answers; on Wi-Fi it often misses
  the first packet. With SmartThings, it also sends SmartThings `switch on` at 17 s if the TV
  still hasn't answered.
- `setInputSource` is a command on the device page (same as `sourceSetST`).
- Saving preferences with the TV off now warns that the saved TV settings were kept, so a wrong IP
  address shows up.
- A code update is also applied at hub start and on `refresh`, not only at the next power poll.
- `appOpenByName` and app presets no longer report a failed launch when the app opened. The TV
  answers `true`, which the driver couldn't parse, so `appName` and `appId` were never set and
  `presetCreate` couldn't save an app.

### 2.4.1

- The device's Data section shows the TV's model number (`modelName`), platform (`platform`) and
  REST API version (`apiVersion`), filled the first time the TV answers. Include them when asking
  for help.
- `powerStateReported` says whether the TV reports `PowerState`. When it is `false`, power state
  comes from the websocket. The poll updates it, so a firmware update that drops the field shows up.

### 2.4.0

- The socket counts as ready when the TV sends `ms.channel.connect`, not when the connection opens.
  Keys queued before that are sent then; a burst of keys opens one connection, not one per key.
  Keys queued more than 15 s earlier are dropped instead of sent late.
- Power detection without `PowerState` waits for that confirmation too, and treats
  `ms.channel.timeOut` as asleep, as both Home Assistant integrations do.
- Socket state is kept in memory, so after a hub reboot or code update the driver no longer
  believes a socket is still open. New `Initialize` capability resets it at hub start.
- Power-off: the regular-TV socket closes only after the POWER key is out; the Frame held press
  starts once the socket is ready. A power-off that never reached the TV no longer fires later.
- The TV Startup Display mode runs only after the `on` command, not when the switch comes back on
  after a missed poll.
- `on` clears an earlier socket failure and checks the TV 10 s and 20 s later.
- The Wake-on-LAN packets no longer wait 10 s for a reply that never comes, which queued later
  hub commands from the device behind them.
- The switch event is sent on every poll, so the device's last activity stays current.
- Presets, fast forward/back and art mode at power-on no longer pause the driver; their steps are
  scheduled instead, so they act on the TV's reply rather than on the values from before.
- The app-code scan no longer stops power polling, and a bad reply no longer ends the scan.
- With SmartThings, `mute` and `unmute` set the state instead of toggling it. Without it the
  driver can't read the mute state, so both still send the mute key.
- SmartThings: commands no longer block the driver. An expired key (HTTP 401) is reported once and
  SmartThings polling stops until a new key is saved; channel changes then fall back to remote keys.
- Frame TVs: `artMode` and `artModeStatus` are always declared, and the art channel connects
  without the token, which 2024+ Frames reject.
- Info logging defaults to on when the preference has never been saved.

The Frame and SmartThings changes are untested on hardware.

### 2.3.10

- Power state works on TV firmware that no longer reports `PowerState` in `/api/v2/`: the driver
  uses the remote websocket instead, as Home Assistant's `samsungtv` integration does.
- After power-off the socket is closed and the switch is held off for one poll interval plus 5 s,
  so a TV that is still shutting down does not read as on. Turning the TV on ends the hold.
- Power-on by Wake-on-LAN only, sent to ports 9 and 7. `KEY_POWER` is a toggle and could switch an
  on TV off.
- Power-off: a single key press on regular TVs; on a Frame TV, a held press once the socket is open.
- A websocket failure overrides a stale REST "on".
- Key sends go through a queue that is sent in order once the socket opens. Before, only the last
  key was kept, so multi-digit channel numbers lost digits.
- When the TV rejects the pairing token, the driver clears it so the next connection asks for
  permission on the TV again.
- The art-mode socket is no longer opened on TVs that are not Frames.
- Key payloads include `Option: "false"`, as other Samsung TV clients send.
- New preference: close the websocket after an idle period (default: never). On a TV that doesn't
  report `PowerState`, the next power poll reopens it, so the setting has no lasting effect there.
- With the TV off, a code update or Save Preferences no longer logs an error once the device is set
  up (the saved TV settings are kept), and no warning about the app-code scan unless one was asked for.
- After a code update the driver re-initializes once on its next poll.
- Fixes: `appData` NPE, the app-launch request body, and four preset defects.
- New command `getInstalledApps`, a diagnostic that asks the TV for its app list and logs the reply.
  Some TVs do not answer it.

## Dave's documentation

- [Preferences and states](Docs/Prefs-States.pdf)
- [Commands](Docs/Commands.pdf)
- [Button interface](Docs/ButtonInterface.pdf)
- [Apps and presets](Docs/AppsAndPresets.pdf)
- [Samsung app list](Docs/SamsungAppList.pdf) (reference only)
- [Samsung remote key list](Docs/SamsungKeyList.pdf) (reference only)

## License

Apache License 2.0; see [LICENSE](LICENSE). Copyright Dave Gutheinz; changes copyright hubitrep.
Files changed in this fork say so in their header.
