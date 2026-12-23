# Wildvow • The Sundered Crown 0.2.5

A first-person spell dueling game for keyboard and mouse. Pick an animal order, equip six spells and fight over the shrines of Vesper Isle or the ruins of Gloamreach. Supports one player offline and up to four players on a private local network.

## First session

On Mac, unzip the [Mac download](https://github.com/Joshandrews43/Wildvow/releases/latest), move **Wildvow.app** to Applications and open it. On Windows, extract the entire ZIP to a folder, keep Wildvow.pck beside Wildvow.exe and run **Wildvow.exe**. Choose the platform ZIP on the release page. The Mac app is signed locally and has no Apple notarization. The Windows build is unsigned. Windows graphics and controls still need a playtest.

Wildvow now opens centered and sized to the available desktop. Use F11 for fullscreen. If macOS can’t verify the developer, check that your copy is the official release. Only if you trust it, follow [Apple’s instructions for opening a specific app](https://support.apple.com/en-us/102445) in System Settings → Privacy & Security. Leave your system protections enabled.

- **Start with Solo play → Practice range.** Aim at **Still** and hold left click, then try the same spell against **Ward** while the shield faces you. New players with control hints on can follow the two prompts and see how much damage got through. Lead the moving target next. Press **R** for the alternate six spells and **T** to switch animal. Hold **Tab** to read the spells. **F** resets the targets, your position, cooldowns and damage counter. You can try all 48 spells here without changing your loadout or earning XP.
- **For a first challenge**, choose Order trials → Fox → First Ember. Sprint to a diamond, stand alone inside the ring until the bar fills, then move to the next shrine. Left-click repeatedly or hold to fire. Use Q to get away before your ward breaks.
- **For a quiet start**, choose Solo play → Free roam. Set Rivals to Travel alone, select Moonrise and choose Explore. Hold M for a map. Walk into a gold relic and return to the central vault. Remain within the ring for 1.5 seconds.
- **For a private duel**, open Multiplayer → Host game. Choose The Hunt and set Minimum players to 2. Choose Open lobby and wait for your friend. When the count shows **2 players · 0 bots**, choose **Start duel**.

## Controls

| Input | Action |
| --- | --- |
| W A S D and mouse | Move and aim |
| Shift / Space | Sprint / jump |
| 1–4 or scroll wheel | Select a spell |
| Left mouse | Cast, hold to repeat |
| Right mouse | Hold a frontal ward |
| E / Q | Cast signature / movement spell |
| Tab | Hold for scores and current Crown gifts, or spells in practice |
| R / T / F in practice | Swap spells / change order / reset range |
| M | Hold for the island map in Frontier or Free roam |
| H | Field guide |
| Esc | Pause, resume or go back |
| F11 | Toggle fullscreen |
| Up or down, Enter | Navigate a menu and select |
| Left or right | Adjust a highlighted setting |

The left and right halves of each selector move in opposite directions. If the game runs slowly, choose Settings → Graphics → Performance. Settings also adjust sensitivity, field of view, audio and control hints. Turn on **Reduce motion** to steady the camera, keep a constant field of view, remove storm lightning and stop the pulsing low-health border. Combat effects still include bright flashes.

## Orders and mastery

| Order | Passive | A combination to try |
| --- | --- | --- |
| Cinderfox | Extra damage on unblocked hits | Put Wildfire across an exit, then push a rival back with Cinder ring. |
| Storm owl | An unblocked hit grants an air jump | Launch with Soar, fire Thunderclap, then jump again in the air. |
| Grove stag | Heal for 4% of unblocked damage, plus 6 percentage points per additional rival hit in four seconds | Slow rivals with Bramble, cast Earthsplit beneath them, then heal with Heartwood. |
| Frost wolf | Unblocked hits chill enemies | Pounce into range, root with Deep freeze, then fire Howling wind up close. |

Every order starts with six spells. Finishing battles earns class mastery XP, including on losses. In Free roam, bank relics, defeat rivals and complete contracts for XP. Each order has 30 mastery levels. At levels 2, 3, 5, 7, 10 and 13 you learn alternatives for slots 1, 2, 3, 4, E and Q respectively. Open Spellbook to change your loadout before a match. Both sides of each row remain available once learned.

The spellbook lists damage before passives and wards. The center of a projectile deals full damage on a direct hit. Splash damage falls off with distance. Aim for the body. Ear tips, antlers, robes and staves give no extra target area. Every order has the same hit volumes.

Attacks share a 0.30-second recovery. Movement spells that deal no damage can interrupt after 0.10 seconds. Tap a spell up to 0.185 seconds early to queue it. Holding the left mouse button repeats your selected spell.

Raising a ward blocks 82% of frontal damage before rounding and prevents status effects from blocked attacks. Aim at a flank to beat it. A broken ward takes two seconds to start recharging. Keep holding to raise it automatically after one further second of charge, or release and raise it again once charge starts returning. Health begins recovering after five seconds without damage. Casting ends spawn protection. Rain spells warn the enemy with a ring before the strike. Aim at the ground to choose the landing zone.

## Game modes

- **Dominion**. Claim a shrine by standing alone in the ring for 2.4 seconds. Each uncontested shrine pays 1 point every 3 seconds even if you leave. Each elimination pays 8. Reach 100 first.
- **The Hunt**. First to 12 eliminations wins.
- **Eclipse**. The active shrine changes every 45 seconds. Capture it and stay inside uncontested for 1 point per player every second. Reach 100 first.
- **Frontier**. Explore 12 outposts. Carry up to three relics and deposit them for 10, 24 or 42 points. An elimination pays 2 points and takes your victim’s relics up to your carrying limit. Green potions restore 47 health. Reach 100 first.
- **Free roam**. Play without a time or score limit. Choose zero to three AI rivals or join friends. The 24 personal contracts repeat after the final one. XP, site discoveries and contract progress save as you play. Esc → Leave island ends the session. Carried relics, the current score and world positions reset on exit.

Arena matches last at most six minutes. Frontier runs up to twelve minutes. Highest score wins at time, with eliminations as the first tiebreaker. An exact tie is a draw. A Crown draw lets you retry with your gifts and lives intact. The host runs the simulation. Local network games keep running while menus are open.

## Solo challenges and rewards

**Order trials** offers six progressively harder trials per order. Win and meet the extra objective shown in the trial list to open the next encounter.

**Crown run** has six battles and two lives. Choose one of three gifts before each new encounter. A loss costs one life and you keep the same gifts for a retry. Your checkpoint saves at the start of the encounter and after each result. Return through Crown run to resume. A win at the end unlocks the next tier of ascension, from 0 through 6. Rivals gain additional gifts in higher tiers. Gifts apply only during that run.

Open **Regalia** to preview and equip armor and matching staff designs. Moonsteel unlocks at mastery 4. Loot all 12 ruins for Verdigris. Clear an order’s trials for Bloodthorn, reach mastery 20 for Starweave, and conquer all seven Crown tiers for Sun Crown. These sets are cosmetic.

## Private multiplayer

Check that the Multiplayer page shows **v0.2.5** on every machine. Use matching builds so movement, recovery and inputs follow the same rules. Each player chooses an order, armor and spells locally. On the same network one player opens a lobby. Others choose Multiplayer → Join game → Enter address, type the host’s displayed IPv4 address, then select Connect. The host sees the number of players and bots before starting. A host alone must confirm a solo or bot start. Starting closes the room to new players until you reopen it. AI fills up to the minimum total set by the host. Use a minimum of 2 for a human duel or 4 to fill all seats. A leaving guest is replaced by AI until the next round. The host can start a rematch from the results screen. When the host leaves the session ends.

The game uses direct ENet over UDP port 27741. Allow access to your private network if prompted. If the lobby shows a loopback address, check that the host has a local connection and use the host’s address on the shared network. This version has no public discovery service, voice input, dedicated server or matchmaking.

### Keeping duels responsive

Choose a host with a steady frame rate and a reliable connection to everyone. Use Ethernet where practical. Guests can check ping and jitter in the lobby, on Tab and in the pause menu. The host can compare each guest in the roster. If everyone sees the world hitch together, try lowering the host’s graphics preset. If a single player sees a warning, have that player check their connection first.

A warning appears for sustained high ping or jitter. “Connection interrupted” means the guest has stopped receiving world updates. Brief losses can resolve during the round. After about eight seconds with no traffic, a silent guest gives up their seat to AI. If the host goes away, guests return to the menu. The host must reopen a lobby to let a disconnected player back in.

You can move, raise your ward, start a dash and see projectiles leave your staff before the host replies. Damage numbers, eliminations, rewards and the final position come from the host. A predicted cast can be denied, for example if the host saw a root before your dash. See the network report included with the game for measurements, safeguards and limits.

## Updates

If you played a version older than 0.2.3, download the [current platform ZIP](https://github.com/Joshandrews43/Wildvow/releases/latest) once. Your profile is stored separately.

**Check for updates** on the main menu contacts GitHub when you select it. If a newer signed release is available, read its notes and select **Download** for your platform. You can go back to the menu while it downloads. A failed or cancelled download leaves the current game in place.

After the game verifies the ZIP, select **Open folder**. The game normally saves to a Wildvow folder inside Downloads. Close the game and unzip the new version. On Mac, move the app into Applications. On Windows, extract the whole ZIP into a fresh folder. Launch the new copy and check the version in Multiplayer. Wait until everyone has the same version before starting a match. The update signature verifies the download within Wildvow. Your operating system may still warn or block launch.

## Save your characters in the cloud

**Have an older private code?** Choose **Cloud saves → Sign in with an old save code** first. Once your characters appear, choose **Link an email address**. If you are already signed in with a code, go straight to linking. After verification, the code and other old sessions stop working. Sign in with your email on each device. An email with its own cloud save can’t be merged into another save.

1. For a new save, open **Cloud saves → Create account** on the computer with your progress. Use an email you control and a unique password of 12 to 128 characters. Leave **Remember me** off on shared devices.
2. Open the email from Wildvow and follow the link. Select **Complete verification** in the browser. When you see “Your email has been verified”, return to the game and select **I verified my email**. Your original guest profile stays on the device. If you closed the game, sign in again and choose **Create from guest save** to finish. For an interrupted code transfer, sign in with your old code first and repeat the linking step.
3. Before switching computers, select **Sync now** and wait for the confirmation. On the next computer, use **Cloud saves → Sign in** with the same email and password.
4. For a lost password, choose **Forgot password? → Send reset link**. Follow the link, set a new password, then sign in again. Check spam if the email doesn’t arrive. The next successful password sign-in invalidates earlier cloud sessions. Local files remain on those computers.

### What comes back

All four orders share one cloud profile. It includes mastery XP, spell unlocks and equipped spells, battle records, trial clears, Crown progress and checkpoint, regalia, explored sites and contract progress. Controls, sound, graphics and your selected animal stay local. Select your preferred animal in Solo play or Multiplayer. A live match and unbanked relics end when you leave.

Guest play works offline. A remembered profile can also keep playing offline after a successful sign-in. Progress saves locally first and retries when the connection returns. Signing out returns you to the guest profile. If two devices both advanced, compare the four mastery levels, XP, victories and trials and choose which version to keep. The choice replaces the other version. Progress from different timelines cannot be added together. A local copy of the previous profile is preserved when restoring over it.

### Privacy and account removal

Google Firebase Authentication handles your email, password, verification and password reset. The game sends your password directly to Firebase. The Wildvow save service on Cloudflare checks the signed identity token and stores a Firebase user ID linked to a random save ID, progress, revisions, timestamps and hashed session credentials. Legacy saves use a hashed private code until linked. The service uses the connection address for request limits. **Remember me** stores a session credential in the local data folder for up to 60 days. Keep that folder private.

For removal, choose **Cloud saves → Delete account & save**, reenter your email and password and confirm. An unlinked legacy save still requires its private code for deletion. An email account without a save offers separate removal after sign-in. The save service briefly blocks recreation after deletion using a hash of the account identifier. Local files and backups remain on the computer. Sign out before leaving a shared device.

## Your local files

The guest profile and each signed-in character profile use separate files. The paths below identify the guest save. Cloud copies use a separate file named wildvow- followed by the account ID. The .sync file records the last synchronized revision. Files ending in .before-cloud preserve earlier progress before a restore. To back up characters, copy the profile files privately. Leave wildvow-device.json on the original machine. Close the game before making a manual copy of the save and its sibling file `wildvow.cfg.bak`. The game writes and checks a temporary file before replacing the save. If a primary file is missing or incomplete, the game looks for the backup. A warning tells you about a recovery or a failed save. If both files are unreadable, the game preserves them and runs without saving. Running two copies can cause a save conflict. Restart to load the other window’s changes.

- macOS — `~/Library/Application Support/Godot/app_userdata/Wildvow/wildvow.cfg`
- Windows — `%APPDATA%/Godot/app_userdata/Wildvow/wildvow.cfg`
