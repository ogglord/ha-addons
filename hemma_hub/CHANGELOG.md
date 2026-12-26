# Changelog

HA shows this in the add-on's update dialog. `scripts/release-hub.sh` adds a
section for each release, drafted from the commit titles; rewrite it for the
family.

## 0.1.63

- Klippen från utomhuskamerorna går att spela upp igen. Efter en uppdatering av
  kamerasystemet visade spelaren bara en svart ruta utan längd.

## 0.1.62

- Varje kväll 18:30–22:30 håller hubben barnrummens kameror igång i förväg, så
  att den fördröjda bilden (till exempel borta) startar snabbare. Aldrig när ett
  rum är i integritetsläge. Hemma på wifi, där bilden visas direkt, märks ingen
  skillnad.
- Tiderna kan ändras, eller det hela stängas av, under 'nursery_prewarm' i
  inställningarna.

## 0.1.61

- Barnrummens bild kommer ungefär en halv sekund snabbare när kameran startas
  från vila.
- Ny inställning att prova, 'nursery_fast_start' (avstängd): bilden kan komma
  ungefär 2 sekunder snabbare till. Stäng av den igen om bilden hackar.

## 0.1.60

- Hubben skriver nu i sin logg hur lång tid varje steg tar när en kamera
  startas från vila. Inget annat ändras; det hjälper oss att se varför
  första bilden dröjer.

## 0.1.59

- Hubben håller video från varje kamera på samma anslutningsväg som
  startade uppspelningen. Videon stoppas när integritetsläget slås på,
  även om spelaren fortfarande väntar på att kameran ska starta.

## 0.1.58

- Kamerorna i barnrummen skickar en lättare videoström som standard vid
  fördröjd uppspelning. Den nya HD-knappen i Hemma låter dig välja en
  skarpare bild när du vill.

## 0.1.57

- Godkännanden från homelab: stöd för trådar så att hubben visar hela samtalet
  och låter appen godkänna hela tråden med ett tryck. Att godkänna ett steg i
  taget fungerar som förut, även i äldre versioner av appen.

## 0.1.56

- Godkännanden från homelab: när du avvisar ett steg kan du skriva varför.
  Hubben skickar med det till homelab, så att den som bad om steget kan
  försöka igen på ett bättre sätt. Det kräver den nya appen.

## 0.1.55

- Godkännanden från homelab: när Home Assistant har bett homelab om något
  kan du godkänna hela begäran med ett tryck i stället för ett steg i
  taget. Det kräver den nya appen. Att godkänna ett steg i taget fungerar
  som förut och är fortfarande förvalt.

## 0.1.54

- Inget nytt som märks i appen. Den här versionen ändrar bara hur vi bygger
  och testar Hemma.

## 0.1.53

- När du importerar ett recept som innehåller en ingrediens med mängd som
  redan finns på inköpslistan räknas mängderna ihop (till exempel 2 dl + 2 dl
  crème fraiche blir 4 dl) och varan uppdateras på plats i stället för att
  hoppas över. Stöder även att uppdatera befintliga varor och lägga till nya
  i samma omgång.

## 0.1.52

- Stöd för att prata in varor och importera ingredienser från receptlänkar
  (eller inklistrad recepttext) till inköpslistan under fliken Idag, via
  Home Assistants AI Task-funktion (`ai_task`, upptäcks automatiskt eller
  ställs in i tilläggets inställningar).

## 0.1.51

- Virtuella datorer under fliken IT (t.ex. Devbox) läser nu även hur länge
  datorn varit vaken och varför den hålls igång (till exempel en aktiv
  SSH-session eller process) från Home Assistant.

## 0.1.50

- Stöd för virtuella datorer (t.ex. Devbox) under fliken IT: se status, starta,
  stäng av och slå på eller av Håll vaken via Home Assistant. Ställs in under
  `vms` i tilläggets inställningar.

## 0.1.49

- Delade listor (`lists`, t.ex. Att handla) och kommande kalenderhändelser
  (`calendars`, `calendar_days`) från Home Assistant till appens nya
  Vardag-flik. Ställs in under tilläggets inställningar i Home Assistant.

## 0.1.48

- Fliken Homelab fungerar igen. Den visar tjänsterna (starta om, starta och
  stoppa), backuperna, CPU, minne och temperaturer. Loggar, lagring och
  Underhåll är tomma tills vidare.

## 0.1.47

- Hemlabbets aviseringar kommer på ett nytt sätt. Inget ändras på
  telefonen.

## 0.1.46

- Klipp från utomhuskamerorna som förut visade en svart bild går att spela
  igen. När en kamera har tappat ljudet i sina inspelningar spelas klippet
  upp utan ljud i stället för inte alls.

## 0.1.45

- Hemma kan dela telefonens plats med Home Assistant, i stället för
  Companion-appen. En admin kopplar telefonen till en person under Admin ›
  Parade telefoner; då vet huset när personen är hemma, borta eller i en
  annan zon, även när wifi:t är av. Platsen hämtas strömsnålt.

## 0.1.44

- Listan över parade telefoner talar om vilken version av appen varje
  telefon kör (syns i appen när den uppdateras).

## 0.1.43

- Huset visar dörrarna: öppen eller stängd, och sedan när. Källardörren nu,
  ytterdörren, altandörrarna och gäststugan när deras sensorer är på plats.
- Tv:arna i vardagsrummet och biorummet lyser i Huset när de är på.
- Ställs in under `doors` och `tvs` i tilläggets inställningar.

## 0.1.42

- Livebild som fryser (kameran slutar skicka) startar om av sig själv i
  stället för att stå still tills hubben startas om.
- Utomhus visar senaste händelsen för varje kamera, även den lugna när den
  andra har mycket som händer. "Natt" för bilar räknas i HA:s tidszon.
- Om hubben inte får skriva sina automationer i HA försöker den igen varje
  minut. Tar ni bort ett rum ur inställningarna försvinner dess
  hemma-hjälpare och automationer ur HA när hubben startar om.
- Elpriset kommer tillbaka av sig själv om Nord Pool-integrationen läggs
  till på nytt, och gårdagens priser visas aldrig som dagens.

## 0.1.41

- Städning: hubben skickar inte längre kameranamnet för varje rum till
  appen, som inte använder det. Inget ändras för er; appen behöver Hemma
  0.2.23 eller nyare.

## 0.1.40

- Högtalaren säger inte längre att ett barn gråter: gråtlarmet går bara till
  telefonerna. Ny inställning `announce_crying` under `nursery` (av som
  standard); slå på den för att få tillbaka utropet. Högtalaren säger
  fortfarande till om hubben slutar svara.

## 0.1.39

- Loggen är lättare att läsa: varje rad har tid, nivå och vad den gäller,
  som i Hemma Agent. Kameraströmmar som startar och stannar syns inte längre;
  fel syns i gult eller rött.
- Ny inställning `log_level` (standard `info`). Med `debug` syns allt igen.

## 0.1.38

- Nu heter tillägget Hemma Hub, med stort H, och har en egen ikon: det gula
  huset med hjärtat från appen. Det syns också i sidomenyn.
- I Home Assistant heter hjärtslaget och larmet när hubben tystnar nu
  "Hemma Hub: hjärtslag" och "Hemma Hub svarar inte".

## 0.1.37

- Den gamla okrypterade porten 8787 är stängd mot nätverket hemma. Telefonerna
  och homelabben pratar bara krypterat med hubben (port 8788). Tunneln når
  hubben inne i Home Assistant, så den påverkas inte. En telefon som inte har
  fått hubbens certifikat och saknar tunneln behöver paras om.

## 0.1.36

- Homelab-fliken har fått en underhållssida: kör nattens uppdatering,
  uppdatera systemet eller starta om homelabben, direkt från telefonen.
  Telefonen signerar varje kommando med sin egen nyckel, och homelabben gör
  bara det som telefonen den känner igen har bett om. Hubben och Home
  Assistant skickar bara vidare.
- Sidan kräver nästa version av appen.

## 0.1.35

- Huset visar nu bilen, laddboxen och datorn under ritningen. Bilen: om den
  är låst, bränsle och räckvidd, om den står hemma och vad som är öppet, med
  knappar för att förvärma, låsa och uppdatera (men inte låsa upp).
  Laddboxen: om den laddar och hur mycket. Datorn: om den är på, och knappar
  för att väcka den eller stänga av den.
- Fyll i `car`, `charger` och `computer` (början på deras entiteter i Home
  Assistant) i tilläggets inställningar för att visa dem. Korten kräver nästa
  version av appen.

## 0.1.34

- Hubben kan nu visa homelabben i appen, på en egen flik för administratörer:
  översikt, tjänster, mätvärden, backuper och lagring, var man än är. Den
  läser bara från homelabben. Att starta om en tjänst eller köra en backup
  går via Home Assistant, med de knappar homelabben redan har där.
- Fyll i `homelab_url` (homelabbens adress) i tilläggets inställningar för
  att slå på det. Fliken kräver nästa version av appen.

## 0.1.33

- Telefonerna pratar nu krypterat med hubben hemma på wifi:t. Hubben gör ett
  eget certifikat första gången den startar och lyssnar på en ny port, 8788.
  Telefonerna känner igen certifikatet, så en annan server på nätverket kan
  varken läsa med eller logga ut dem. Parade telefoner hämtar certifikatet
  via tunneln, utan att paras om. Det kräver nästa version av appen.
- Den gamla okrypterade porten 8787 finns kvar för tunneln och homelabben.

## 0.1.32

- Knappar i notiser kan nu öppna en länk i Safari, eller be om ett kort svar
  som man skriver direkt i notisen (som i Home Assistants app). Svaret går
  bara till Home Assistant: hubben varken loggar eller sparar det. Att skriva
  i notisen kräver nästa version av appen.

## 0.1.31

- The homelab can notify the admins through Hemma, and send them steps to
  approve. A new option, `homelab_token`, is the homelab's key to the hub:
  set it to the same value the homelab has (32 characters or more). Left
  empty, nothing changes. Approving needs the next app.

## 0.1.30

- The speaker now speaks Swedish, without the internet: it uses Home
  Assistant's Piper instead of Google's English voice, and names the room
  ("Ludde gråter i sitt rum."). **After updating, change `tts` in the nursery
  options to `tts.piper`.** The new `tts_voice` option is the Piper voice
  (default `sv_SE-lisa-medium`).
- When a crying alert can't reach a phone (the internet is down, or the hub
  is), the speaker says it at once instead of after a minute.
- At start, the hub checks that the speaker's voice exists in Home Assistant
  and says so in its log and on the health page ("Högtalaren (tal)").

## 0.1.29

- For the next app: Huset shows the temperature and humidity on each floor,
  and the temperature outside. Two new options say where the sensors are:
  `climate` (a list of `place`, `temperature` and `humidity`, where place is
  a room such as `bedroom` or `bath_upstairs`, or a floor: `upper`, `main`,
  `basement`) and `weather` (a weather entity, e.g. `weather.forecast_home`).
  Left empty, Huset shows no temperatures. The current app works as before.

## 0.1.28

- Opening the add-on's Web UI in Home Assistant now shows the hub's health
  (Home Assistant, push, video, Frigate, ffmpeg, the heartbeat and any alert
  that didn't get through) instead of a "not paired" error. It reloads
  every 30 seconds.

## 0.1.27

- Home Assistant now notices when the hub is down. The hub checks in every
  minute; after 5 minutes without it (the new `hub_down_minutes` option),
  HA shows a notification saying alerts are not getting through, and says
  it on the speaker while Gråtlarm is on. The notification goes away when
  the hub is back.
- An alert that didn't reach a phone is no longer silent. The admins get a
  push about it (at most once an hour) and HA keeps a note. An alert sent
  without an APNs key now shows in Larmlogg with that reason.
- If the hub hangs, Home Assistant restarts it (the add-on's watchdog).
- For the next app: a health page for the admins (Home Assistant, push,
  video, Frigate, ffmpeg), which phones get no alerts, and the hub's
  version. The current app works as before.

## 0.1.26

- A small fix to 0.1.25: when a live video request failed, the add-on's log
  showed the short-lived link the phone used. It no longer does. Nothing
  needs re-pairing, and the app needs no update.

## 0.1.25

- Alerts are harder to lose. If the connection to Apple's push service has
  died quietly, the hub notices, opens a new one and sends the alert again
  (once), instead of failing every alert for a while. It also tries once
  more when Apple is busy.
- When Home Assistant restarts, the hub is back within about 5 seconds and
  its log says how long the gap was. An alert sent while the connection was
  down still can't arrive, so that gap is visible in the log.
- A button in the app that Home Assistant does not answer (moving a camera,
  "Barnen sover") now gives an error after 10 seconds instead of hanging.
  A camera no longer stays "still moving" afterwards.
- An error in one alert no longer stops the whole hub.
- A notification whose `tag` is a number (HA templates turn "123" into one)
  now arrives instead of failing.
- Nothing needs re-pairing, and the app needs no update.

## 0.1.24

- A nursery camera that is really offline (unplugged, or restarting) now
  shows as "Kameran är offline" in the app. 0.1.23 showed it as in
  Integritetsläge, which it was not. Still no picture or sound from the room
  until the camera is back. Nothing needs re-pairing, and the app needs no
  update.

## 0.1.23

- A security update. **Nothing needs re-pairing:** every phone keeps
  working as it is, and the app needs no update.
- A paired phone could reach more of Home Assistant through the hub than the
  notification pictures it is meant to fetch. That is closed.
- The pairing code the hub prints in this log for the very first admin phone
  no longer contains the Cloudflare key, and lasts an hour instead of a day.
  This only matters on a fresh install: that first phone then works on the
  home Wi-Fi only, until it is paired again from Admin › Lägg till telefon.
- While a nursery camera's privacy switch is unavailable (the camera is
  offline or restarting), the app shows that room as in Integritetsläge and
  shows no picture or sound from it, until the switch is back.
- Notifications no longer carry Home Assistant's camera names, and a button
  on a notification can only do what that notification offered.
- The add-on no longer runs as root. If it does not start after this update,
  go back to 0.1.22 from a backup and tell Oscar.

## 0.1.22

- Ready for the app's camera controls: move a nursery camera up, down, left
  or right, and change a few of its settings (step size, night vision, status
  light, flip, microphone). To turn it on, add `tapo:` to each room in
  Configuration: the camera's prefix in HA, e.g. `bedroom_ludvig` for
  `button.bedroom_ludvig_move_up`.

## 0.1.21

- Ready for the app's sharper Utomhus: at home, the outdoor cameras can
  show their full-resolution picture live instead of the small one. The
  driveway's camera sends a format the live path can't carry, so its sharp
  picture comes a few seconds behind instead.

## 0.1.20

- Ready for the app's next Utomhus: each outdoor camera's events from the
  last ten days, an event's picture in full size, and its clip from Frigate's
  recording, also away from home. Only the outdoor cameras' events are shown.

## 0.1.19

- The add-on log starts each run with a large HEMMA banner, the hub's version
  and the time it started, so it's easy to see where the latest start begins.

## 0.1.18

- The app's new El tab: whether the house uses more electricity than usual
  this week, the price per kWh now against the last 30 days with today's
  hours, and the metered plugs. Set it up under `electricity` in the
  add-on's Configuration (the same keys as `hub/hemma.yaml`). Without it the
  tab says there is no electricity data.

## 0.1.17

- The add-on log no longer fills with ffmpeg "No such file or directory"
  errors when a live stream stops (no viewers left, or Integritetsläge).

## 0.1.16

- Privatläge is now called Integritetsläge, in HA too: the helpers
  "Hemma: <room> integritetsläge till" and the automation
  "Hemma: integritetsläge av".

## 0.1.15

- Privatläge's timer in HA starts cleared when the hub creates it. Before,
  privacy mode turned on in the Tapo app could be turned off by HA within
  5 minutes.

## 0.1.14

- The snapshot says which nurseries have Privatläge and how long it lasts
  there (`privacy_hours`), so the app shows the button only where it works.

## 0.1.13

- Privatläge: a phone can put a nursery camera in its own privacy mode, with
  no picture, sound or alerts from that room. Only the phone that started it
  can end it; otherwise it ends by itself after 8 hours (`privacy_hours`).
  A room opts in with `privacy_switch`: the HA switch for the camera's
  privacy mode (from the TP-Link integration). Without it, nothing changes.

## 0.1.12

- The nursery switch in HA is now called "Gråtlarm" (was "Barnen sover"), and
  the hub renames an existing helper when its name in the settings changes.

## 0.1.11

- The hub remembers which app build each phone runs, and `/v1/me` tells a
  phone when another one runs a newer build (`newer_build`), so the app can
  point to TestFlight.

## 0.1.10

- The snapshot carries the sun's elevation (`sun_elevation`, from HA's
  `sun.sun`), for the sky in the app's house drawing.

## 0.1.9

- Lyssna has noise reduction: about 12 dB less hiss. Very faint sounds get a little fainter too (quiet speech about 4 dB), so there is a new option `listen_denoise` (default on) to turn it off.

## 0.1.8

- Lyssna filters out rumble below 100 Hz. Nobody hears it, but it was most of the level in a silent room, so the level meter moved with nothing to hear. A silent room now reads about -66 dB at the default gain (was -52).

## 0.1.7

- No change to the hub. The first release built by a faster release pipeline.

## 0.1.6

- Lyssna plays again. In 0.1.5 the audio stream never started in the add-on: ffmpeg could not open the output for the level meter on Linux and exited at once, so the app got no sound and no level.

## 0.1.5

- Lyssna has gain: new option `listen_gain_db` (0-40, default 20), with a limiter so a cry can't clip. A sleeping child's room sits near the camera's noise floor (about -70 dBFS), which the Tapo app plays back louder than a raw RTSP stream; at +20 dB breathing and household noise are audible.

## 0.1.4

- Lyssna starts faster. ffmpeg's audio path probes the stream briefly (3-4 s to the first playlist became about 1.3 s), and each nursery's audio stream is kept running (restarted if it exits or stalls), so the first request finds a playlist already there.

## 0.1.3

- Lyssna (listening) reads a nursery's sub stream instead of its main one. Frigate keeps the sub open, so it starts at once; a main stream opened on demand took up to a minute over a weak camera link.

## 0.1.2

- `GET /v1/me` also returns `lan_url` and `tunnel_url`, so phones pick up a changed address without pairing again (app 0.1.3 and later).

## 0.1.1

- Options `frigate_url` and `outdoor`, which the hub already read: set them to get the Utomhus tab.

## 0.1.0

- First add-on build: notifications, the nursery, pairing, live video.
