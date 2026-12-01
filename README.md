# MercaMiner Mobile

Mine **Mercatura (MCA)** on an Android phone. One app, installed once from a
Windows PC over a USB cable. No app store, nothing to type on the phone.

- MercaHash V2 solo mining straight to your own Mercatura node
- Live hashrate, battery temperature, CPU speed and charge on screen
- Overheating protection on by default: pauses at 45 C battery (limit 40 C,
  adjustable, never above 50 C), pauses below 20% battery when unplugged
- Keeps mining with the screen off; starts again after the phone restarts
- Dev fee: 2.5% of mining time

Needs: an Android 6 or newer phone with a 64-bit (arm64) processor, a Windows PC,
a USB cable, and a Mercatura node you run yourself on the same network.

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
       MercaMiner-0.5.9c.apk
       phone-settings.txt
       README.txt
       COPYING
   ```

3. **Fill in `phone-settings.txt`** (open with Notepad): your `tmca1...` wallet
   address, your node's address (the PC/VM IP on your network, for example
   `http://192.168.1.50:27775`, never `127.0.0.1`), and the RPC user and password
   from your node's `mercatura.conf`. Keep this file private, because it holds
   your RPC password.

4. **Turn on USB debugging** on the phone: Settings > About phone > tap
   *Build number* 7 times; then Settings > System > Developer options >
   *USB debugging* on.

5. **Plug the phone in** and double-click **`install-app.bat`**. Tap **Allow** on
   the phone when it asks about USB debugging. The app installs, gets your
   settings and starts mining. Repeat for each phone (several can be plugged in
   at once).

You can unplug the phone afterwards. To change settings later, edit
`phone-settings.txt` and run `install-app.bat` again.

## Your node must accept phones

In `mercatura.conf` on the node: `server=1`, `rpcbind=0.0.0.0`,
`rpcallowip=192.168.1.0/24` (your network), plus `rpcuser`/`rpcpassword`.
If the node runs in a VirtualBox VM, forward the RPC port (testnet 27775) and
allow it through the PC firewall for your private network. Never expose RPC to
the internet.

## Uninstall

Phone: long-press the MercaMiner icon > App info > Uninstall.
Or from the folder: `adb.exe uninstall com.codegenesis.mercaminer`

## Verify your download

Each release lists SHA-256 checksums. In PowerShell:

```
Get-FileHash .\MercaMiner-Mobile-0.5.9c.zip
```

## License

MIT. adb is Google software and is downloaded separately under Google's terms.
