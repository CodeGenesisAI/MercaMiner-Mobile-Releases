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
- The app shows the live rate on its main screen. From a plugged-in phone
  you can also stream it to a PC with `hashrate.bat` in the download.
- These are solo-equivalent raw hashrates; what a pool credits you depends
  on the pool.

Got a different phone? Open an issue with the model, chip, thread count and
the sustained H/s and we'll add it to the table.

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
