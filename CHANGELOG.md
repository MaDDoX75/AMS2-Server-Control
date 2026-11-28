# Changelog – AMS2 Server Control

[Deutsch](CHANGELOG_DE.md)

Recent versions in English. The complete history (German) is in [CHANGELOG_DE.md](CHANGELOG_DE.md).

### v0.29 (28.11.2026)
- **Website language for visitors:** a **DE / EN** switch next to the designs at the top – the tool now creates the website data in both languages. On the first visit the page follows the browser language (German → DE, everything else → EN); an own choice is remembered by the browser
- Search engines and link previews: page title and description are now **bilingual** (»… Automobilista 2 League / Liga«, German and English sentence)
- **New honour »Early leaver«:** who leaves a running race most often (top 3, on the statistics page)
- **Custom design:** Website → General → »Custom design …«: name for the button, 5 colours (accent, headings, text, background, boxes) with colour wheel, brightness, colour code and quick colours, live preview and readability check. Presets: TGC, **THC (green, »Tapes Hold Cars«)**, blue, red, purple. Website graphics are tinted to match, **ad images are not**; extras: tape on the headings, hemp leaf in the header
- **Design choice:** »Design (default)« sets what visitors see first (unchanged: **TGC**); new »Offer for switching«: TGC · Dark · Light · Custom – all can be turned off, the default design is always included, only one on = no switcher at the top. **»Auto« is gone**
- **»Dark« is now called »Blue«.** **Background** is now just **Black** or **Asphalt** – the asphalt follows the design (TGC orange, Blue blue, Light bright with glowing dots, custom design in the accent colour); **»Let sparks light up«** now works in all designs. Carbon and grey asphalt are gone (old setting → asphalt)
- **Light design reworked:** calm grey instead of white, darker boxes, dark footer and dark ticker, yellow text in dark gold (readable), active choice at the top (design, language) dark grey instead of orange
- Fix website: **achievements** (names and descriptions, also on the driver card and in the news) now appear in the chosen language – before they stayed in the tool language
- Website footer: note »Your own colours, logo and texts are coming with v0.3« removed (custom colours exist now)
- Fix website: the line above the logos in the footer was hard to read in the Light design

### v0.28 (17.11.2026)
- **Real races:** band above »Our champions« with the next big real race (countdown, track outline, landscape image, »Next up …«, rotates through up to 3 races, »On our server: … – join in!« for own races on the same track ±14 days). Dates come from termine.json in the GitHub repo (loaded with the update check). Can be switched off under Website → Sections
- **Race series pack 1** (classics): BMW M1 Procar 1979, Formula 1 1988, Formula 1 1991, Group C 1989, FIA GT 1997/1998 (GT1) – real calendars with historic layouts, substitute tracks with reason
- Live list: drivers who were there stay greyed out as »Offline · last seen HH:MM« (until the tool restarts)
- Hint next to »Website on the internet« now says »Website link«
- Website: Dark and Light themes in the TGC layout (content in a grey frame, background outside) – in Dark the crest, header image and car silhouettes are now blue instead of orange, in Light the background is a calm light grey
- Website: below the server status there is now **info about the current race** – length of practice, quali and race (finished = red, running = green) plus weather and in-game time

### v0.27 (14.11.2026)
- New: **chat menu `!menu`** in game – private, pick with numbers: 1 my stats · 2 ranking (my position, top 5 season, top 5 legends) · 3 next race · 4 achievements · 5 track & record · 6 links · 9 back · 0 close. Every driver has their own menu, it closes by itself after 60 seconds. Switch under chat commands
- `!help` now first points to `!menu`, then lists the shortcuts and `!nodata` / `!data`
- New: **22 new achievements** – Photo finish, Grand Slam, Marathon, Ironman (2 h), All-weather, Globetrotter, Track expert, Veteran, Night owl, Eternal runner-up, Short fun, Clean season, **Regular** (1/2/3/6 months every week, one week off allowed) – also retroactively from the saved races
- New: the addon records **grid position, laps led, pit stops and track limits** during the race. From now on this counts for: Comeback, Overtaker, Lights to flag, Last-lap hero, Track-faithful, Non-stopper
- The 22 new achievements have **their own images** (from ComfyUI)
- New: **images for the website** – the header image adapts (night/rain alternating, campfire image before Nordschleife, 24h and races of 2 hours or more, podium ceremony for a week after a finished championship); »Our champions« is shown in front of a podium image; the result window has cheering silhouettes at the top; the **Discord result post** shows a large image (podium ceremony after the last championship race) – only with »Website on the internet«
- Website: **»Next race«** now cycles every 9 seconds through the next up to 5 races (events from the scheduler and the further races of the running championship) – with dots to switch, a countdown per race, paused on hover
- Website: the image behind **»Next race«** now fits each race – night races on the Nordschleife/24h/2 hours or more with the campfire, other night races with the rainy night, day races with a daylight image
- New: **10 new website news** about the race (humans only, max. 3 per race): last-lap drama (win on the last lap / retired while leading), first podium, attendance record, tin instead of a trophy (P4 < 1 s behind the podium), charge (+5 places or more), **wrecking ball** (most repair costs, from €20,000), rival duel (3× in a row right behind each other), **Mr. Clean** (finished without a scratch), pit regular (3+ stops), shortcut expert (10+ track limits). Damage is now recorded per race; wrecking ball/Mr. Clean can be switched off under Website → General. Click opens the race
- Fix: **»Next race«** – long track names now shrink to fit instead of being cut off with »…«; at notebook width (900–1250 px) everything is a bit smaller so nothing gets hidden
- Website: **8 new mood images** behind »Next race« – depending on in-game weather and time of day: fog, rain, night, dusk, early morning and day, with own images for the Nordschleife by day and in fog
- Website: for **day races** the image now matches the **track's landscape** (8 new images): dry (Bathurst, Laguna Seca, Kyalami), forest (Spa, Spielberg, Hockenheim), British green, Mediterranean (Monza, Imola, Barcelona, Le Mans), America, South America, street circuit (Adelaide, Long Beach, Azure) and Japan – chosen by country, otherwise by track name
- Fix website: the News/Last race/Standings area kept growing over time (the news box measured its stretched height) – now stays as tall as its content
- Website/search engines: it now says everywhere that this is an **Automobilista 2 league** – in the page title, the description for Google and link previews, as structured data (sports organisation, sim racing) and visibly in the footer
- Help: new button **»Report bug / idea ↗«** – opens the support form on thegamecentral.de with AMS2 Server Control already selected
- Website: the header image is the **familiar track image** again – only for a week after a finished championship the podium ceremony appears at the top (the mood images are shown in the »Next race« band)
- Discord: **reminders clean up after themselves** – at race start the last reminder turns into »🟢 Live now«, older ones disappear, 2.5 h after the start it is gone too · own webhook **»Schedule«** · **Racer role**: whoever wants gets pinged »in 1 hour« (role ID in the tool) · **championships as a forum**: every championship gets its own post with calendar, results and full standings · Fix: server name »Name - | Championship« → »Name | Championship«
- Website: **search engines** – real page title in the HTML, `robots.txt` and `sitemap.xml` (for Google Search Console), canonical address; new switch **»Show in search engines«** (off = page only via link, Google won't list it)
- Website: footer »Made with **AMS2 Server Control** – free from **The Game Central**« linking to the product page on thegamecentral.de
- Help: the **license** in one sentence at the bottom (free for private use, share only unmodified, no selling) – click opens the full license
- Fix: **Windows shutdown** was blocked by the tool while the server was running (prompt »Server still running – stop?« or »unsaved changes«). Whoever walked away then had server and laptop running all night. Now the tool stops the server without asking on shutdown and lets Windows turn off
- New: **quiet time for continuous mode** (optional, e.g. 0–8 o'clock, tick it in the championship editor; off by default) – no switching at night, so no restart and no skipped race · New: **every start/stop with a reason** in the chat window and in `logs\server_ereignisse.log` (e.g. »Restart – reason: continuous mode (120 min nobody online)«), also in the diagnostics file
- Continuous mode: if **not a single race was driven** in a whole cycle (all skipped), the calendar simply starts over – **no empty season** in the archive and **no endlessly growing calendar**
- Race options: instead of just **»Default«** the **game's actual value** is now shown, e.g. »Default (On)«, »Default (Automatic)«. the values come from the server itself (unset = 0, damage scale 100 %, time progression 1x). Grid layout »Default« is now called »By qualifying«, track condition »Progressing«; wider fields without the English key in brackets

### v0.26
- Legend badges now have **their own images** (gold helmet, temple of columns, bronze/silver/gold medals, crown on a cushion, crown above a race car)
- Fix: **upload** now shows the current file, »file 12 of 82« and a progress bar in one line · Website: **achievements** are shown in equal-sized tiles
- New: **legend badges** – Legend (P1), Hall of Fame (top 10), Legend bronze/silver/gold (250/1,000/2,500 points), Throne Keeper (P1 for a long time), Kingslayer (dethroned the no. 1). So they are not too cheap at the start, they (and the legend news) only count after a minimum number of races; all numbers are under **Settings → Scoring & points → Hall of Legends**
- New: **ranking news** for the season and the new **Hall of Legends** (formerly “all-time”): tight at the top, new no. 1, climbers, overtakes / new in the top 10, points milestones (100, 250, 500 …). Human drivers only; a click opens the ranking and highlights the drivers
- Website news: clicking a **standings news** (close gap, new leader, match ball …) jumps straight to the **table** and highlights the drivers; **lap record** and **win streak** open the matching race
- Website news: **if the AI wins**, there is no more win message for the AI driver but e.g. »The AI was unbeatable at Bathurst – best human: Fuma in P5«; the fastest lap in the news is a human one
- Fix: **championship without restart** – after the race the lobby sometimes still showed the old track because the next race was sent two seconds too late. The tool now queues the next race when the race starts and checks again in the lobby (up to 3 retries)
- Fix: the new **crash protection** wrongly reported »server no longer running« on every intended restart (e.g. for success ballast) and could have started a second server on a slow start – it now waits 90 seconds after every start
- Fix: the website on the internet sometimes still showed the server as **offline** although it was running – the browser used its cache. The data is now always loaded fresh, and the tool adds a `.htaccess` (page, data and calendar are always revalidated)
- **Restart the server automatically after a crash** (Settings → Server → Safety & hints, on by default): if the server crashes or is closed from outside, the tool restarts it after 10 seconds – at most 3 times in 10 minutes, then a notice (log, tray). Nothing happens after »Stop server«
- **Daily data backup** (on by default): once a day a ZIP with results, championships, penalty records, achievements, templates, chat, settings, addon ranking and server.cfg in ServerControl\backups\daten – the last 14 are kept. Buttons »Back up now« and »Open backups«
- **»Still open« on the overview**: a small bar with what is still missing (set up Discord, put the website online, legal notice, switch off sample data) – one click jumps to the right place; can be hidden
- Website: **link preview** for Discord, WhatsApp, Facebook & co. (title, next race, preview image with logo – the image once »Website on the internet« is set) and a **favicon** in the browser tab
- Help: new button **»Pictures & guide ↗«** at the top next to »Changelog« → gallery on thegamecentral.de
- **Schedule & planner** – new page **»Schedule«**: real dates with date and time, **once, weekly or every 2 weeks** (optional »until«), skip single days. Type: **championship race** (fixed race or »next open race«), **quick race from a template** or **open session**
- **Race calendar at the push of a button**: choose the first race, time and interval (every week, every 2 weeks, every day) – the tool adds all (open) races of a championship as dates and announces the calendar on Discord
- Race calendar dialog: new choice **»just one date (next race)«** – adds only the next open race as a single date, existing dates stay
- **Auto start at the date**: the tool loads the race 30 minutes before (adjustable), the lobby is open. If a race with players is running, it waits until the end (at most 20 minutes, adjustable) and warns in the chat 60 seconds before the restart. Around a date the non-stop mode pauses; afterwards the non-stop mode of the previous championship continues. Missed dates (tool off) are not made up, only logged
- **Reminders** the day before, 1 hour and 10 minutes before – in the game chat and on Discord (with the time in each reader's time zone)
- Website: new page **»Calendar«** with month overview and list (times in the visitor's time zone, track outline, **»Add to my calendar«** button); the »next race« countdown now counts to the real date
- **Calendar subscription (iCal)**: `kalender.ics` is created and uploaded with the website – no names or Steam IDs, only the dates
- Navigation slightly tighter so »Schedule« fits even in the smallest window
- **First steps**: the start page now has **»Import settings …«** and **»Import championship …«** – e.g. to take over from your old PC
- **First steps → Cars**: **»GT3 (all generations)«** instead of only GT3 Gen2 – GT3 and GT3 Gen2 race together (like in the race series packages)
- **Help window**: the »AMS2 Server Control« logo at the top instead of the wheel with »SERVER / CONTROL« lettering
- Fix: the **server name with track or championship** (option »… append to server name«) now also shows **at the top of the tool, in the title bar and on Discord** – before only in the in-game server list
- Website → Upload: hint **»No webspace? … with XAMPP from your own PC«** opens a guide (at your own risk): XAMPP with Apache only, ready-made lines for httpd.conf with your own website folder to copy, port forwarding, DynDNS (MyFRITZ!, DuckDNS), DS-Lite, security
- Website overview: **»Next race« as a wide band at the top** – large track outline, name, date, **»Add to my calendar«** button and big countdown; below: news · previous race · standings with ad (stacked on phones)
- Website: **countdown without the big orange area** – dark tiles with orange digits in the TGC design, like a race clock in the other designs (white digits with colons)
- Fix: the »Relief …« news showed an empty box instead of the icon on Windows 10 (now 🎈)
- Website overview: **wider frame** and **more space** between news, next race and standings; **all three columns the same height** – standings and ad end flush with the middle
- Fix: the **news box** no longer changes size (every item the same height, title max. 2 lines, text 1 line)
- Statistics: **click a car** to see who drives it (laps, km, races, wins, podiums), **click a track** for lap records and all drivers by best time, **click an active driver** to open the driver card
- Championships: **divider line** between the cards and the selected championship, its header with emblem now framed
- Fix: calendar page and championship page used the same id for their hint text

### v0.25
- **Upload the website via FTPS** – new tab Website → **Upload**: server, user, password, folder; the password is stored with Windows encryption (only your Windows user can read it) and only sent encrypted. Buttons **»Test connection«** (log in, write and delete a test file), **»Upload now«**, **»Upload everything again«** and an **ALL-INKL guide**
- The upload runs **in the background** (the tool does not freeze) and sends **only changed files** – usually just the page data; pictures first, page last. **Automatically** after every race and on start/stop, at most every 2 minutes (can be switched off). Clear error messages (e.g. »wrong password«, »server not found«, »certificate does not match«)
- **Legal notice & privacy**: two link fields, the links are shown in the footer of every page; without a legal notice the tool asks before uploading
- **Guide »Website on the internet«** in its own scrollable window (button »Webspace guide«): create a folder, subdomain or own domain, SSL, own FTP user for this folder only, entering it in the tool, testing, legal notice/privacy, security and help with errors – general, with ALL-INKL examples
- Fix: Community → »Personal greeting«: the placeholder hint was cut off (now three full lines)
- Chat: **!nodata** – your own name disappears from the website (then »Driver 1«, »Driver 2« …), **!data** shows it again; both always active. New command **!web** sends the link to the website. The website's server rules explain !nodata
- Chat: **!steam** – the driver shares a **link to their Steam profile** on their driver card themselves, **»!steam off«** removes it; without consent there is no Steam link, and with !nodata it always stays off. The website's server rules explain !steam
- Website: **fonts served locally** (Titillium Web, Oswald, Barlow Condensed, SIL Open Font License) – the page no longer loads anything from Google and makes no connections to other servers (privacy)
- Website: the **running light of the header line** now runs once and then pauses for 10–15 seconds (before: without a pause)

### v0.236
- Website: **new »AMS2 Server Control« logo** in the footer (link to GitHub) and in its own ad
- **9 new achievements** with their own badges: Clean line (10 races in a row without a warning), Hat-trick (3 wins in a row), Rain master (win in the rain), Night owl (10 races starting between 8 pm and 5 am), Green Hell (5 races finished on the Nordschleife), Endurance and Endurance pro (1 or 10 races of at least 60 minutes finished), Formula driver (10 races in formula cars), Champion (won a championship). Counted from this version on; for rain and night the tool records weather and start time while it watches the race live
- Website: **honours with their own badges** instead of emojis (most loyal driver, unlucky one, ballast king, pole king, wrecking ball)
- Website: **championship crest** – new carbon crest instead of the drawn logo (home page, header, championship cards and new at the top of the championship view). The crest shows season, championship name and classes; long names shrink automatically. Small crests (header, cards) show the initials (e.g. »TGC«, »CN«) with the name next to it. The orange rim glows softly with a light running around it (off with »reduce motion«)
- Website: **joke ads in a window** – clicking an ad now opens it in a window over the page like the driver card; close with ×, a click outside or Esc
- Website: **new ad pictures** – newly painted pictures for Apex Coffee, Gravel Trap Travel, BUSTED, Flutsch Oil, Green Flag Pharmacy, Pit Lane TV and AMS2 Server Control; Pit Stop Carwash now has pictures too
- Website: **ad pictures sorted out** – removed Ballast Diet (2 pictures), Pit Radio Energy (1) and Flutsch Oil (banner); now Ballast Diet 1, Pit Radio 2, Flutsch Oil 1 picture
- Website: **10 more real track outlines** from OpenStreetMap: Hockenheim, Monza, Silverstone, Kansai GP (Suzuka), Brands Hatch, Donington, Interlagos, Road America, Bathurst and **Le Mans** (assembled from race track and public roads, 13.6 km). Tracks without a real outline show a **dashed line marked »Symbolic«**, so it is clear that it is not the real layout
- Website: **race window** – clicking a race card in the championship calendar or a race under »Results« opens a window like the driver card: track, date, weather, length, podium, pole, fastest lap, class winners and the full result list (car/class, laps, time/gap, best lap, points, penalties, DNF, AI). Clicking a driver opens the driver card. Result lists are available for races the tool puts on the website from this version on
- Website: **5 new car silhouettes** – GT4, kart, Copa Truck, classic formula (Classic, Retro, Vintage, V10) and stock car/V8 (Stock Car Brasil, Stock USA, Supercars, Opala) get their own pictures instead of the GT3, F1 or DTM picture
- Website: **»Last race« rotates** on the home page every 9 seconds between the **last 5 races – any championship or quick race** – and the **table next to it switches along** (standings of that championship, ranking for quick races; »Full table« opens exactly that championship) (dots to switch, pauses while the mouse is over it). Clicking the card opens the race window, clicking a driver the driver card; confetti still only for the newest race
- Website: **carbon background** in the TGC design – carbon weave with orange threads (12 % opacity) and a soft orange glow (pure CSS, no image file). The content sits in a **solid dark frame**, the carbon only shows on the outer left and right; the header image fades out over 20 px below it. In the middle of the transition there is an **orange glowing line** with two running lights like on the crests – one starts on the left, one on the right, they cross in the middle (off with »reduce motion«). **Selectable** in the tool under Website → View → »Background«: **Black / Carbon / Carbon orange / Asphalt / Asphalt orange** (takes effect right away). Asphalt = seamless tile made with ComfyUI (dark race asphalt, »orange« with sparks). **Default: Asphalt orange**. The **footer** also sits in its own frame; the **frame colour** is selectable (Website → View → »Frame«: **Grey** or **Orange** with a soft glow, default Grey). New: **»Visibility« slider** for the background (0–100 %) and **»Let sparks light up«** (Asphalt orange only, on by default): the orange sparks light up in 4 groups at seemingly random times, their strength follows the visibility (60 % weaker than the background, only 1 of 4 groups), and lower visibility also means fewer sparks (calm with »reduce motion«). The **header is the same on every page** (crest, title, server status, »Join now«, »Presented by«, transition and glowing line). Dark and Light are unchanged
- Website: **own »Ranking« tab** – the server ranking (all scored races, championships and quick races) now has its own page with a **Season / All-time** switch (all-time = every race since the server started) and shows up to **100 drivers** (previously 20, at the bottom of »Results«)
- Website: **»Our champions«** on the overview – winners of the last 3 finished championships with 2nd and 3rd place; clicking the name opens the driver card, clicking the card the championship
- Website: **new achievements wiggle on the driver card until you click them once** (remembered by the browser; calm with »reduce motion«)
- Website: **statistics on click** – clicking a class badge on the driver card opens a window with percentage bars: tracks (share, km, races, P1/P2/P3, best time) and cars of the class (share, km, races, wins, podiums); **»Me / Server«** switch. Classes on the statistics page are clickable too (server view). The tool now also counts kilometres per track and car
- Website: **theme badges** on the driver card by class group (from 100 laps, at least 60 % in one group): Formula purist, Classic fan, GT specialist, Endurance racer, Street king, plus **All-rounder** (4+ groups) – all with their own badges made with ComfyUI
- Website: **race series achievements** »Halfway« (at least half of the races of a championship, silver) and »Complete« (every race of a finished championship, gold) – every championship with 3+ races counts as a series, can be earned several times (»×2«), clicking shows the list of championships; with news and own badges made with ComfyUI
- Website: **TGC logo** (chip, made with ComfyUI) in the footer next to the AMS2 Server Control logo, own **TGC ad** in the ad rotation and now and then »Presented by **The Game Central**« in the header (otherwise a joke sponsor as before)
- Website: **mini track outlines** in the driver card track table and »favourite track«, in »most popular tracks« and in the statistics window; **3 more variants** from OpenStreetMap: Brands Hatch Indy, Donington National, Hockenheim Short B
- **»Join now«** (AMS2 v1.6.5+): button right next to the server status (only while the server is online) and in the »How to join« box – starts AMS2 via Steam and joins directly (`-connect IP:port`). The address (public IP automatically or your own DynDNS name) is **not shown as text** on the website, not even on mouse-over, never a password. New in the tool under Website → View → »Join now«. **Discord:** Steam links are not clickable there – so the Discord messages (»Join«) link to the new `beitreten.html` page of the website as soon as an address is entered under »Website on the internet«
- Website: **joke sponsor in the news** – about every 4th news item says »Presented by / Powered by / Brought to you by Pit Lane TV« (only with joke ads on; click opens the ad)
- Website: **new news in race-commentary style** (several lines per type): ⚔️ close fight in the standings (≤ 5 points), 👑 new championship leader, 🚀 comeback (+3 places), 💥 leader retires, 🏋️ more success ballast / 🪶 ballast removed for the next race, 📸 photo finish (< 0.5 s), 🎯 grand slam (pole + win + fastest lap), 🍾 first win, 🛑 winning streak broken. **Achievement news show the real badge** as icon
- Website: **clickable news** – championship news (new championship, match point, final, champion, highlight) open the championship, wins the race window, achievements, records, streaks and new drivers the driver card
- Website: **view badges large** – click an achievement on the driver card to see it big with name, description and date (locked ones grey with what's missing)
- Website: **driver card markers in racing style** – slanted racing font, status dot (green pulsing, red blinking), Fair Play with its own badge and gold shimmer, small icons for »since« and »last seen«
- **Virtual repair costs**: the tool now counts every impact in races (also without the Idiot Rule) and converts it to euros (impact strength × €10 × class factor: Hypercar/LMP ×3, formula ×2, GT ×1.5, touring/classic ×1, cup ×0.5, kart ×0.1). Driver card: caused, taken, most expensive crash – plus a personal offer from **BUSTED Insurance**; »Damage €« column in the ranking (click to sort); new honour **Wrecking ball**. Counted from this version on
- **One link for everything**: if »Link for {link}« is empty, the Discord link from the website settings is used
- New chat command **`!discord`** – sends the Discord link privately
- New tagline: *»The ultimate all-in-one solution for your Automobilista 2 dedicated server«* in the help window and the website footer
- Fix: Community → Welcome & chat – the save buttons covered the note at the bottom, the placeholder hint was cut off
- Added note (help/README and website footer): names of racing series, cars and tracks (e.g. IMSA, DTM) are trademarks of their respective owners

### v0.235
- Website: **custom achievement badges** instead of emojis – 12 round badges (bronze/silver/gold/platinum) on the driver card and in the »new achievement« toast; locked ones stay grey
- Website: **ads with images** – every gag ad now has 3 pictures that rotate (small picture in the ad box, large picture on the fun page, switchable with dots)
- **4 new gag ads**: Flutsch Oil, Green Flag Pharmacy, Pit Lane TV and Pit Stop Carwash (German and English)
- Images are written as separate files to `website\Server1\img`

### v0.234
- Website: **16 real track outlines** from OpenStreetMap data (Nordschleife 24h, Nürburgring GP, Spa, Imola, Hungaroring, Jerez, Barcelona, Spielberg, Kyalami, Montreal, Sebring, Road Atlanta, Laguna Seca, Watkins Glen, Daytona, Indianapolis); other tracks keep the placeholder

### v0.232
- Fix: minimizing to the notification area closed the tool – it now keeps running
- **Notification area icon** with status dot (green running, grey stopped, orange starting/update), tooltip with track and players, double-click opens the window, right-click menu (open, start/stop, restart, next championship race, chat, website, exit)
- **Minimize to the notification area**, notifications for server start/stop, race finished and updates, optional **start in the notification area** (Settings → Server → Display)
- Website: first real **track outline** – Nordschleife 24h from OpenStreetMap data

### v0.231
- Website: long server names in the header are no longer cut off (more width, slightly smaller font if needed, »…« only as a last resort)
- Help window: the version number was hidden behind the buttons

### v0.23 – Discord, chat & comfort
- **Announce a championship on Discord** with a switch in step 1: posted after saving, later changes **update** the message, **deleting** the championship removes it from Discord
- **Highlight tracks** (Nordschleife, Spa, Bathurst, Le Mans, Monza, Interlagos, Daytona, Imola): a special Discord announcement with a funny text when a race starts there; also in the championship announcement and as website news
- **Private achievement message** after the race; new chat commands **`!mystats`** and **`!achievements`** (answer only to the sender)
- **Weather dice with weather changes** (weighting none/1×/2×/3× under Championships → Automation) and a **dice per race** in the championship
- **Desktop shortcut** prompt on the first start of a new version, plus a button in Help
- **Backup on update** (`ServerControl\backups\exe`) and **»Back to v…«** in Help
- **Website can be switched off completely** (Settings → Server → Display): the menu item disappears

### v0.221
- **Website has its own menu item** on the left (below Community) with the tabs **General**, **Sections & rules** and **View** – previously Community → Website
- Website: bold text in results, ranking and driver card was smeared (became extra bold) – now clean everywhere

### v0.22 – Clearer website
- **New layout with tabs**: overview, championship, results, drivers, statistics, server rules; on phones the tabs sit at the bottom
- **Overview** in 3 columns: **rotating news**, next race with countdown, last result with **podium confetti**, top 5 standings, joke ads and **fun facts**
- **All championships** as cards (running, planned, finished) with calendar, standings and the new **points progression** chart; **hall of champions**
- **Honours** (most loyal driver, unlucky one, ballast king, pole king), **server rules** page with copyable server name, join guide, automatic rules from your settings and your own rules
- **Driver card in TV style**; BUSTED IDIOT stamp glows; joke ads rotate and open a small fun page
- In the tool: switch website sections on/off and enter your own rules; website now in `ServerControl\website\Server1`
- Fixes: blurry font in news and track names; sample data uses real AMS2 cars only

### v0.21 – Local website
- **Website** in `ServerControl\website` (new tab Community → Website): championship with calendar, standings and podium, **news**, latest results, season ranking, drivers with **driver card**, **server statistics** (most driven cars, popular tracks, classes, most active drivers, lap records), server status
- **Animated achievements**, **3 designs** + auto, optional **joke ads**, **sample data** to try it out; updates after every race, on server start/stop and on demand
- Fixes: firewall button uses the Windows tool netsh (Norton flagged the hidden PowerShell); missing English texts added

### v0.2 – Discord + network
- **Discord notifications** (new tab Community → Discord): webhooks for server status, results and championships, stored encrypted, with **Send test**; **server online/offline** as one message that is kept up to date; **result** after every race (podium, class winners, fastest lap, standings, optional BUSTED IDIOTs); **new championship** at the first race or with the »Discord« button; server name to copy for the AMS2 server browser search; German or English
- **Network check** under Settings → Network with a **traffic light on the overview**: Windows Firewall (»Allow in firewall« button), public IPv4 / DS-Lite, port 9000 exposure, automatic **Steam server browser check** after the server starts (no API key), **open ports via UPnP**
- **Router guide**: FRITZ!Box step by step with pictures, plus Speedport, Vodafone Station, o2 HomeBox, TP-Link, ASUS, Netgear and other routers with short guides and manufacturer links; IP and ports filled in; also in the setup assistant

### v0.199
- **Championship without restart**: after the race the next race is loaded automatically – live if players are online (everyone stays in the lobby), otherwise by restart. Chat shows next track, top of the standings and your ballast. If the success ballast changes, the server restarts 30 s after an announcement (the server only reads the ballast at start-up – tested)
- **Menu tidied up**: new **»Community«** page (below »Penalties«) with »Welcome & chat«, later Discord and website; **VIP list, reserved slots and admin commands** on the **Drivers** page (tab »VIP & admins«); **championship without restart, announcements and random weather** under **Championships → Automation**; settings keep »BoP & class limit«. Every moved tab has its own save buttons
- **Idiot Rule** (replaces rowdy protection, off by default): crashes in the race count as points by the **impact strength** the server reports – hard hit 1, contact ½, light touch 0; with AI ½, same opponent again ½, start phase (20 s) ½ except hard hits, **pushing off** (the other car hits the wall shortly after) +½, pile-up (4+ cars in 5 s) at most 1 – except for the cause hitting 3 or more cars. Points expire after an adjustable time (default 5 min). Warning at 2, final warning at 4, kick at 6 points with the message **»BUSTED IDIOT«**; repeat offenders get a ban; VIPs and admins exempt
- **Driver status**: normal → flagged (kicked once, warnings come earlier) → BUSTED IDIOT (kicked several times); flagged drivers get a note when joining, optional public warning; **second chance** after an adjustable number of clean races (default 5)
- **Test mode** for the Idiot Rule: AI counts fully, admins count too, no real kick/ban, every crash with points in the chat window – plus raw data of crash and track-cut events
- **Penalty record and achievements per Steam ID**: warnings, kicks, bans, last incident, statistics; achievements (milestones, first win, serial winner, podium hunter, pole setter, time hunter, iron man, fair play) are kept forever – existing results are added on first start. Right-click in the driver list: show record, raise/lower status, reset record
- **Race ban** for repeat offenders (new default instead of hours): first ban 3 races, then add the same again (3 → 6 → 9) or double (3 → 6 → 12), at most 12 races (all adjustable), optionally permanent from the Xth ban. The tool counts down after every race and kicks banned drivers when they join
- New **»Penalties«** page in the left menu: **overview** of flagged drivers (status, warnings, kicks, ban no., remaining ban, last incident; right-click actions), **ban list** (race/time bans and permanent bans – previously on the drivers page), **race control penalties** and **settings** (the Idiot Rule moved here)
- **Welcome message in the game chat no longer cut off**: long private messages (welcome, championship standing, ballast, `!rank`) are split into short lines, one every 2.5 seconds; custom texts can be split with `|`, new placeholder `{races}`
- **Results table narrower**: short headers (Laps, Time, Gap, Best, Pts, %) with the full name as tooltip; the CSV keeps the full names
- **»Warnings«** column in the driver list and the championship table (e.g. »⚠ 2 · 1× kick« or »⛔ 2 more races«), yellow for flagged, red for banned drivers / BUSTED IDIOTs
- Main window starts wider (1600 × 900); **Monitor** moved to the bottom of the menu next to Help and Settings
- Default server name is now **»AMS2 Server Control Server«**; every installation gets a unique **server ID**
- **Admin commands in the game chat**: `!skip`, `!skiprace`, `!restart`, `!kick name`, `!ai on/off`, `!admin` – only for listed Steam IDs
- **Continuous mode (community mode)** per championship: nobody online → skip the race without scoring; at the end start over (points carry on or new season with archive); optionally roll the weather for every race
- **Championship step 2**: race series as track source – »no race series« shows all tracks, a series only its races; add single races or all (replace or append), mix series, ✓ for races already in the calendar
- **🎲 Random**: random season, roll weather (weighting adjustable), random track and random date (quick race and championship)
- The next track is announced in the chat after the race (also with rotation)
- Server option »Anti-griefing collisions« is now called **»Ghosting for wrong-way & stopped cars«** (explained in the tooltip)
- **Start server** starts the next race of the championship currently open on the championship page (instead of the quick race)
- **Right-click** in the driver list and VIP list: **Copy Steam ID** and **Add / remove as admin**
- **Save in the settings** keeps a running championship (it used to switch to the quick race); only »Start race« / »Save only« in the quick race switch to the quick race
- `!skiprace` skips the race **without restart**: the next championship race is loaded live and everyone stays on the server – in the lobby the track changes immediately; during a session it is loaded for the next event and the chat explains the way: let the race start → back to the pits → back to the lobby; skipped races do not count. If there is no further race, a note is shown
- `!skiprace` during a session: if the next race is already loaded, it says »Already loaded: … comes as soon as you are back in the lobby«; »skipped« is cleared when the race is loaded again or marked as not driven
- `!skiprace` never restarts the server – not even when the success ballast changes (note in the chat)
- 🎲 buttons in orange with a black die so it is easy to see
- **Time-lapse races**: quick race → sessions with buttons 20/30/45/60/90/120 min (or any, e.g. 40) and »felt duration« 6/12/24 h – the tool picks the matching time-lapse step (1x–60x) for time of day and weather and shows what passes in the game (incl. »through the night« note). Per race in championships; endurance races from real calendars (6 h and more) become 60 minutes with matching time-lapse
- 🎲 random weather rolls as many weather slots as set; »like race« is kept
- Race cards show skipped races (»⏭ skipped«)

### v0.1985
- **New design: toggle switches** instead of check boxes – orange = on, grey = off, the knob slides (everywhere incl. the setup assistant)
- **Modern right-click menus**: dark, rounded, orange highlight, icons in front of the entries
- **Dark title bar** for all windows (Windows 10/11); on Windows 11 also an orange window border
- Dark scroll bars (attempt via Windows dark mode – may stay light depending on the Windows version)
- Tables: column headers no longer wrap (»Best lap« was cut off), columns are at least as wide as their header
- »Start server« automatically loads the next championship race when the loaded one has already been driven
- Default date for new races is midsummer (21 June, southern hemisphere 21 December)

### v0.198
- New **✎ Presets** page (navigation, below Monitor): preset cards with New, Edit, Duplicate, Delete and »Race it in quick race«
- Presets are created only on that page – the quick race keeps »Load preset« at the top
- **Preset mode**: edit in the quick race editor with an orange banner and »Save preset« / »Cancel« – the quick race is set aside and comes back unchanged
- **Red/green save buttons**: red with »●« for unsaved changes, green when everything is saved (settings, quick race, preset mode, championship editor)
- Championship step 1 tidied up: info lines removed, **»Load starting values from«**, the race series button shows the chosen series
- **GT3 race series** now add GT3 Gen1 **and** GT3 Gen2
- Server addon renamed to **TGC_Server_Manager** (was tgc_manager) – ranking and results are kept
- **Tooltips** for the navigation and the main buttons
- **Default date is midsummer** instead of »today«: new races get 21 June (southern hemisphere such as Bathurst/Interlagos: 21 December), following races +14 days within summer – sunshine into the evening. Real series calendars keep their original dates
- Championship: if the loaded race has already been **driven**, **»Start server«** automatically loads the next championship race (with ballast and standings)
- **Help window** with rounded design and its own **Changelog** tab
- Championship: **right-click → »Set as next race«** – »Start next race« then loads exactly this race; »Clear the mark« restores the order
- **Fill grid with AI fixed:** the server only adds AI on free slots (AI slots = grid size − max. players). The option now sits next to the grid settings with »→ 16 slots for AI«; if no slot is free the tool offers to halve max. players when saving
- **Message and input windows in the tool's design** (dark, rounded, pill buttons) instead of grey Windows boxes
- Championship: **right-click a driver in the standings → »Change ballast for the next race …«** (this race only, marked ✎)
- Results: sessions **sorted by date** again (newest first), the table fits the window width
- Success ballast now follows the most recently **driven** race (by time), not the calendar order
- Championship step 1: **all options as in the quick race** (driving aids, pit & technology, race flow incl. »fill grid with AI«, fairness, advanced)
- Race cards now also show **practice and qualifying**
- Quick race: the selected section tab is highlighted


### v0.197
- Championship step **3 Drivers**: entry list (number, name, Steam ID, team, ballast, power, drag), take drivers from results or the server
- Fixed names, allow list (option), team standings (all drivers or best 2 per race)
- Success ballast: »based on the last race« or »cumulative with decay«
- Balance of performance for all races (Settings → Players & VIP), own class per championship race
- Personal greeting with points, `{link}` placeholder, VIP announcement
- Chat: Steam ID in the chat log, colours (VIP gold, admin orange, server grey), right-click ban / copy Steam ID / open profile

### v0.196
- New name: **AMS2 Server Control** (`AMS2-Server-Control.exe`); the data folder `ServerManager` is renamed to `ServerControl` automatically
- New: help window with guide and features & changelog, update check and automatic update via GitHub releases
- Championship step 1: grid & AI, rules & driving aids and race options; step 2: practice/qualifying length, up to 4 weather changes, own start time and weather for practice and qualifying, »apply to all races«; step 3: dropped results and a table per class
- New race options: time and weather progression, qualifying stint and lap limit, minimum online rank and strength
- Exports go to `ServerControl\export` by default
- Carbon background removed again

### v0.195
- New: in-game chat language (same as the tool, German, English) and »Name in chat« for your own messages (»Admin: Hi«)
- New: track or championship name appended to the server name (can be switched off)
- New: pit lane speed limit (track default or 40–200 km/h)
- New: export/import of settings and of championships (with progress and results, or fresh); existing championships are never overwritten
- Championship editor step 1: setup applies immediately, own vehicles box
- New: optional carbon background
- Quick race, settings and championship editor adapt to the window width
- Rotation removed

### v0.194
- New: **race series** in quick race and in the championship editor, chosen in the modern look (cards, categories GT3 / Endurance / One-make cups / Classics)
- A race series sets the classes automatically – including multiclass: IMSA 2026 (LMDh, LMP2, GT3), IMSA DPi 2019 (DPi, LMP2, GTE, GT3), WEC 2026 (LMDh, GT3), Le Mans Series 2005 (LMP1, LMP2, GT1, GT2), FIA GT 2005 (GT1, GT2), Porsche Supercup, Lamborghini Super Trofeo, DTM Group A plus the GT3 series
- New real calendars: IMSA 2026, IMSA 2019, WEC 2026, Le Mans Series 2005, FIA GT 2005, Porsche Supercup 2026, Super Trofeo Europe 2026, DTM 1991 and 1992
- New: track filter »only tracks matching the class« / »Matching the class« (track type and car era)
- WEC 2026 uses LMDh instead of the AMS2 class »Hypercars« (road supercars)
- Fix: VIR is now the full layout in the calendars, Suzuka is replaced by Kansai GP

### v0.193
- Fix: the setup and getting-started assistants only open automatically on the very first start – even if they are cancelled. Afterwards they are available under Settings → General / Experts. (Exception: if no server is found at all, the setup assistant still asks.)
- State file `AMS2-Server-Manager.state.txt` next to the tool

### v0.192
- New: complete English translation of the interface, all messages and both assistants
- Language selection German/English under Settings → General and in the setup assistant on the first start
- In-game chat messages in the chosen language

### v0.191
- New: getting-started assistant for beginners
- Setup assistant: SteamCMD next to the server folder, automatic retries, servers in tool subfolders are found, window adapts to the screen height, clearer colours and messages
- Fixes: crash in step 3 of the setup assistant, monitor CPU/RAM display

### v0.19
- New: setup assistant (find/install server via SteamCMD, copy data, network check), server update via SteamCMD
