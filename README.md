# WS3SPN
Wicked Sick 3SPN made to work with UTComp, originally based on [3SPNvSoL 3.18](https://github.com/zenakuten/3SPNvSoL) 

V36
- bump version to v36

V35
- see WSUTComp changes

V34
- see WSUTComp changes

V33
- Fix "Join" button not working for spectators before match start
- Auto set netspeed now defaults to 1000000 instead of 15000 (still default off)

V32
- see WSUTComp changes

V31
- see WSUTComp changes

V30
- limit elo and rank history to a configurable number of days, default 30
- retain existing elo and rank as a legacy bucket that expires after the configured window
- fix bots logging a class load warning on every respawn

V29
- see WSUTComp readme for changes

V28
- Support vehicles in TAM/Freon/ArenaMaster
- Reset vehicles back to their factory between rounds
- Allow third person view while driving a vehicle
- Fix extra number at the end of the warmup countdown
- Team balancer now equalizes player count first, score/Elo only picks who moves
- Count teams live when picking a join team, stale team size could stack players
- Run a forced balance ('teams') even when auto balance at match start is off
- Respect team balancing when a spectator rejoins the game

V27
- see WSUTComp readme for changes

V26
- Dynamically scale TAM/ArenaMaster/Freon scoreboard rows to fit the player count, up to 64 on screen
- Fix hearing sounds from your old frozen location after thawing in freon

V25
- see WSUTComp readme for changes

V24
- see WSUTComp readme for changes

V23
- Fix Damage not restoring on re-join

V22
- Fix missing utcomp options in ArenaMaster settings
- Fix armor setting not working in ArenaMaster 

V21
- Show more than 9 players in each team hud
- Add balance by Elo option

V20
- no 3spn changes, utcomp changes for 3p view (not tam/freon)


V19
- Fix crash from V18 (ty Calypto!)
- rewrite 3p view

V18
- Fix aiming in 3p view (adapted from superaerialview)
- Possible? fix for shock crash
- Limit the custom weapon color range to minimum rgb value
- Add server option to disable all view shake

V17
- fix channel leak when controllers join/leave

V16
- emote menu improvements
- fix floating/ghost players appearing in some ONS games

V15
- Fix bug with extra countdown in warmup in TAM / Freon 
- Add SRank/Elo scoreboard
- Add option to spawn at path nodes (this was hardcoded true)
- Add option to spawn at jump spots (this was hardcoded true)

V14
- More elo stats

V13
- Fix teams balance bug when new player joins after teams call

V12
- Add support for utcomp team radar on hud
- Add support for mutant style team radar on hud
- Add new awards: combo king, shock therapy, rockets go boom
- fix bug with crosshairs not working with widescreen fix

V11
- Fix more log spamming
- Fix can't fire weapons issue

V10
- Fix log spamming issue in freon
- Attempt fix for random weapon fire sounds in freon games
- Move server config to its own file

V9
- No changes.   Feature/bug changes in WSUTComp.

V8
- Code cleanup.  Feature/bug changes in WSUTComp.

V7
- Make stats work after warmup ends
- In F3 stats, fix duplicate listing when players change name colors mid-game
- Reverse FF changes
  * FriendlyFireScale affects damage to teammates only.
  * Enable RFF to use ReverseFFScale, ReverseFFScale affects damage to self. Default is 50% (0.5)

V6 
- Remove restriction on allowing mutators with 'UTComp' in the name like WeaponConfig
- Remove voice taunt ban feature, move similar to UTComp
- UI updates, darken menu was too transparent
- add Balls Deep message
- add possible fix for no weapon issue

V5
- Rename client config from `PlayerSettings3SPNCW.ini` to `WS3SPN.ini`
- clean up unused or duplicated code 

V4 
- Fix camp count after warmpup changes
- Fix self damage for spawn protected
- Use UTComp death messages and config
