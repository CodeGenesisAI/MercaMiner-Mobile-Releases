# MercaMiner Mobile

Mine **Mercatura (MCA)** on an Android phone. One app, installed once from a
Windows PC over a USB cable. No app store, nothing to type on the phone.

- Mine on a stratum mining pool (stratum+tcp:// or encrypted stratum+ssl://), the same way MercaMiner-GPU does
- Live hashrate, battery temperature, CPU speed and charge on screen
- Overheating protection on by default: pauses at 45 C battery (limit 40 C,
  adjustable, never above 50 C), pauses below 20% battery when unplugged
- Keeps mining with the screen off; starts again after the phone restarts
- Dev fee: 1% of mining time

**Use at your own risk** - read the [Disclaimer](#disclaimer) before installing.

Needs: an Android 6 or newer phone with a 64-bit (arm64) processor, a Windows PC,
a USB cable, and a mining pool's stratum address.

## Download

Get **MercaMiner-Mobile-&lt;version&gt;.zip** from the
[Releases page](../../releases/latest).

## Install

1. **Unzip** the download into a folder, for example `C:\MercaMiner-Mobile`.

2. **Get adb from Google** (not included). Download *SDK Platform-Tools for
   Windows*:
   https://developer.android.com/tools/releases/platform-tools
   Open that zip, go into its `platform-tools` folder, and copy these three files
   **into the same folder as the MercaMiner files** (not into a subfolder):

   - `adb.exe`
   - `AdbWinApi.dll`
   - `AdbWinUsbApi.dll`

   Your folder should then look like this:

   ```
   C:\MercaMiner-Mobile\
       adb.exe
       AdbWinApi.dll
       AdbWinUsbApi.dll
       install-app.bat
       MercaMiner-0.8.6.apk
       phone-settings.txt
       README.txt
       COPYING
   ```

3. **Fill in `phone-settings.txt`** (open with Notepad): your `mca1...` wallet and the
   pool's address, such as `stratum+tcp://na.rplant.xyz:7072`, or `stratum+ssl://...`
   for an encrypted port. The password is usually `x`; some pools use it for settings,
   so check the pool's connect page. Keep this file private.

4. **Turn on USB debugging** on the phone: Settings > About phone > tap
   *Build number* 7 times; then Settings > System > Developer options >
   *USB debugging* on.

5. **Plug the phone in** and double-click **`install-app.bat`**. Tap **Allow** on
   the phone when it asks about USB debugging. The app installs, gets your
   settings and starts mining. Repeat for each phone (several can be plugged in
   at once).

You can unplug the phone afterwards. To change settings later, edit
`phone-settings.txt` and run `install-app.bat` again.

## Watch the live hashrate

The app shows the current hashrate on its main screen. To watch it from the
PC instead — handy for a phone running with its screen off, or several
phones — use **`hashrate.bat`**, included in the download:

1. Make sure the phone has **app v0.8.5 or newer** installed and mining
   (older versions don't report to the PC).
2. Keep `adb.exe`, `AdbWinApi.dll` and `AdbWinUsbApi.dll` in the same folder
   as `hashrate.bat` (the same files `install-app.bat` needs).
3. Plug the phone in with USB debugging on, then double-click
   **`hashrate.bat`**.

It streams the miner's status as the app reports it, about every 15 seconds:

```
20:20:52  MINING   103.06 H/s  |  6 threads  |  accepted 2, stale 0, rejected 0  |  up 00:01:15
20:20:52  DEVICE   battery 40.4 C  |  cores 1779/2001, 1102/1500 MHz (throttled)  |  power: plugged in
20:21:07  GUARD    battery limit 45 C (pause at 50 C)  |  pause below 5% unplugged
```

Leave it running and press **Ctrl+C** to stop. The `MINING` line is your
hashrate; the `DEVICE` line shows battery temperature and CPU clocks (a
`(throttled)` tag or clocks well below the maximum mean the phone is hot and
slowing itself down); `GUARD`/`TUNE` lines show the safety limits and
auto-tune progress.

With several phones plugged in at once, point `hashrate.bat` at one by
device serial:

```
adb.exe devices                       (lists the serials)
adb.exe -s SERIAL logcat -s MercaMiner:I
```

## Hashrates

MercaHash V2 is a CPU algorithm, so a phone's hashrate depends on its
processor and, just as much, on how well it sheds heat. Phones throttle
their own CPU clocks when they get warm, so the **sustained** rate once the
phone is hot is lower than the first-minute peak. Keep phones cool (out of
the case, standing up, with airflow or a small fan) for the best numbers.

Measured so far:

| Phone | Chip (cores) | Cool peak | Sustained (warm) | Threads |
|-------|--------------|-----------|------------------|---------|
| BLU View 3 (B140DL) | MediaTek Helio P22/P35, 8× Cortex-A53 | ~121 H/s | ~100–116 H/s | 6–8 |

Notes:
- On a phone that throttles hard, **fewer threads can give a higher
  sustained rate** — the chip stays cooler and holds higher clocks. On the
  BLU View 3, 6 threads held ~103 H/s steady where 8 threads sagged toward
  ~68 H/s once hot. Turn on **Auto-tune threads** to let the app find the
  best count on its own.
- The app shows the live rate on its main screen; from a plugged-in phone
  you can also read it on the PC (see [Watch the live
  hashrate](#watch-the-live-hashrate) above).
- These are solo-equivalent raw hashrates; what a pool credits you depends
  on the pool.

Got a different phone? Open an issue with the model, chip, thread count and
the sustained H/s and we'll add it to the table.

### Rough estimates (not measured)

**These are guesses, not test results.** Only the budget row above is real.
The numbers below are scaled from that one measurement by CPU type and clock,
so treat them as "which ballpark", not a spec — real figures can easily be
40% off, especially the sustained column, which depends heavily on how hot
the phone gets. MercaHash V2 leans on memory as much as the CPU (each thread
works a 16 MiB buffer), so faster memory (newer LPDDR) helps, and flagships
with many fast cores often run short of memory bandwidth and throttle hardest.

| Tier | Example chips | Rough peak | Likely sustained (no cooling) |
|------|---------------|------------|-------------------------------|
| Budget *(measured)* | Helio P22/P35, Snapdragon 4xx (8× A53) | ~120 H/s | ~100–116 H/s |
| Low–mid | Helio G35/G85, Snapdragon 665/680 (A53/A55) | ~130–200 H/s | ~110–170 H/s |
| Mid | Snapdragon 7xx, Dimensity 700–900 (A78+A55) | ~300–550 H/s | ~200–400 H/s |
| Flagship | Snapdragon 8-gen, Dimensity 9000+ (X/A7x) | ~700–1300 H/s | often about half of peak |

Confidence drops down the table: the low–mid row is a fair guess; the mid and
flagship rows are loose. Measured reports replace these as they come in.

## Uninstall

Phone: long-press the MercaMiner icon > App info > Uninstall.
Or from the folder: `adb.exe uninstall com.codegenesis.mercaminer`

## Verify your download

Each release lists SHA-256 checksums. In PowerShell:

```
Get-FileHash .\MercaMiner-Mobile-0.8.6.zip
```

## Disclaimer

Use at your own risk. MercaMiner Mobile is provided "as is", without warranty of any kind, express or implied. By downloading, installing, or running this software you accept full responsibility for any outcome.

Phone mining pushes hardware hard. This software runs your phone's processor at full load for long periods, usually while the phone is charging. That carries real risk of damage to or failure of phones, batteries, chargers, or cables, battery swelling or shortened battery life, overheating, electrical fault, increased power costs, or fire. Do not leave mining phones covered, stacked, in direct sun, or on or near anything flammable. You are solely responsible for your phones, chargers, cooling, placement, temperature limits, and thread settings. The temperature, battery, and safety limits in this software are conveniences, not guarantees.

To the maximum extent permitted by law, the author(s) and contributors (including CodeGenesisAI) accept no liability for any damage, loss, cost, or injury — direct, indirect, incidental, or consequential — arising from the use, misuse, or inability to use this software, including hardware damage, data loss, downtime, lost or unrecoverable coins, or lost revenue.

Cryptocurrency mining may be regulated or restricted where you live, and mining rewards (including any testnet or mainnet coins) may have no value. Mining may also void your phone's warranty or break the rules of your carrier, employer, or device owner. Ensuring your use is lawful and that your setup is safe is entirely up to you.

## License

MIT. adb is Google software and is downloaded separately under Google's terms.
