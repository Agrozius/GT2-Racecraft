# Gran Turismo 2: Racecraft v1.0

Unofficial fan modification by **Adenissimo**.

## Download

**[Download GT2-Racecraft-v1.0.zip](https://github.com/Agrozius/GT2-Racecraft/raw/main/GT2-Racecraft-v1.0.zip)** (66 MB). It holds the patch, the .cue file and this guide.
No game files are included: you patch your own copy.



WHAT YOU NEED
-------------
- Your own copy of Gran Turismo 2, USA, Simulation Mode disc (disc 2), version 1.1,
  as a single BIN file:
      Serial  SCUS-94488
      CRC32   79233562
      SHA-1   5bd38f406bc9374335ce9f0e13b546acd64164d3
  Other versions (v1.0, v1.2, European, Japanese, Arcade disc) will NOT work.
  Check your file at redump.org, or with:
      Mac:      shasum -a 1 "your file.bin"
      Windows:  certutil -hashfile "your file.bin" SHA1
- If your game is a .chd file, unpack it first (chdman comes with MAME):
      chdman extractcd -i game.chd -o game.cue
- Make a backup of your game before patching.


HOW TO INSTALL
--------------
Windows:  Download Delta Patcher (free). Original file = your GT2 BIN.
          XDelta patch = GT2-Racecraft-v1.0.xdelta. Click "Apply patch".
Mac:      Download MultiPatch (free). Choose the patch, then your GT2 BIN,
          choose where to save, click "Apply Patch".
Browser:  Rom Patcher JS works too, but is slow with a whole CD image.

Then:
1. Name the patched file exactly:  GT2 Racecraft.bin
2. Put it in the same folder as the included  GT2 Racecraft.cue
3. Load the .cue in DuckStation (or copy both files to your Xstation / ODE SD card).

Patched file SHA-1, to confirm it worked:  55a6b8a3d5498838e4e2dd087b74d4143cd3503f

Handhelds and frontends name memory cards after the file, so keep the name
"GT2 Racecraft.bin" for every future version and your saves will carry over.

Saves from the original game load in Racecraft (your cars, parts and money).


WHAT IT DOES
------------
Racing
- Damage and health: crashes cost health, harder hits cost much more. A damaged car
  loses speed and pulls to one side; rivals can break down. Health bar on screen.
- Weight-based contact: heavier cars push lighter ones.
- Human-like rivals: they avoid rear-ending, slipstream, brake late, slide, and make
  small mistakes, more often when damaged. Each rival has its own handling personality,
  pace and launch.
- Rivals no longer slow down when they are ahead of you; catch-up is capped at 12%.
- Qualifying, F1 style: the first time you press GO! on an event you drive a 3-lap
  qualifying session (out lap + 2 timed laps). You wait at the back of the pit lane while
  the rivals leave one by one, then a "PIT OUT" countdown releases you. A live timing tower
  shows your lap, your running lap time and every car ranked by best lap (you in yellow,
  fastest time in purple). After the session the race loads straight away: finish your
  laps and you start from your qualified slot ("QUALIFIED P2", then "STARTING P2"); quit
  the session and you start last. To leave the event instead, choose Exit on the
  Start Race screen.
  Not in rally events, two-car duels, licence tests or machine tests.
- Minimal HUD.

Events
- 234 events reworked: tracks (incl. reverse layouts, mini courses, test courses,
  Rome Night), laps, power limits, opponents, rival difficulty, prize cars.
- New event types: Mirror Cup (every rival drives your car) and Head-to-Head duels.
- Coloured lines on the event screen show the race type:
  red duel, blue mirror cup, green mini/test course, purple reverse layout, orange rally.
- Endurance races are about one fifth of their original length.

Cars
- 172 cars hand-tuned (chassis, engine, drivetrain, tyres, prices).
- Over 300 extra upgrade parts, including new NA tune and turbo stages for most cars.
- Better default setups and as-bought parts across the board.
- 80 more cars appear in the used-car lots.
- Weights shown in kg.

Switches (like a cheat menu; hold SELECT and tap a button, on any screen)
- SELECT + L2        Force field (push rivals away)        default OFF
- SELECT + R2        Boost (hold R2 for extra speed)        default OFF
- SELECT + L1        Damage                                 default ON
- SELECT + R1        Unlimited money                        default OFF
- SELECT + Triangle  All licences                           default ON
- SELECT + Circle    Qualifying                             default ON
Hold SELECT to see the list (green = on). In races a message confirms each change.
Unlimited money keeps your real balance aside and gives it back when you switch it off.
Saves always store your real money and real licence results.

Soundtrack
- New soundtrack by Adenissimo.


KNOWN ISSUES
------------
- The menu switch list has no background box, so it can overlap screen titles.
- The 2-second "BOOST ON"-style message only appears in races.
- With the licences switch on, licence medals show gold in the licence menu only;
  the licence screens inside a test still show your real result.


TROUBLESHOOTING
---------------
"Checksum mismatch" or the patch fails:
    your game isn't the exact version above. Patch a fresh, unmodified copy of that version.
Game won't boot after patching:
    check the patched SHA-1 above and that the .cue's first line matches your BIN's name.


CREDITS
-------
Adenissimo (Adenchik in online games) - Racecraft design, tuning, soundtrack and testing
xdelta (Joshua MacDonald), Delta Patcher, MultiPatch, Rom Patcher JS - patching tools


DISCLAIMER
----------
This is an unofficial, free fan modification. It is not affiliated with or endorsed by
Sony Interactive Entertainment or Polyphony Digital. No game data is included: you need
your own legally owned copy of Gran Turismo 2. Please don't ask for, or share, game files.
