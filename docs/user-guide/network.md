# Network

The Network page sets up the HTP-1's wired and wireless network connections.

![Network page showing the Ethernet current settings and the Wi-Fi section](images/ui-network.jpg)

## Ethernet

The **Current Settings** table shows the wired connection's Hostname, IP Address, Gateway, whether the
Network Cable is Connected or Disconnected, and the interface's MAC Address.

!!! note
    The HTP-1 supports gigabit Ethernet.
    If DHCP fails, check the cable and router or switch, then try reconnecting the Ethernet cable.

Under **Configuration for Wired Network**, leave **Use DHCP** on to obtain network settings automatically.

To use a static IPv4 address, turn **Use DHCP** off. Enter an **IP Address** and **Network Mask**, along
with the **Default Gateway** and **DNS Server** addresses required by your network. For example, the
mask `255.255.255.0` appears as `/24` beside the IP Address label.

![Static IPv4 controls with blank address fields and the default network mask](images/ui-network-static-crop.png)

Use the plus and minus buttons to add or remove address and DNS rows. Click **Apply Network Settings**
when finished, then confirm with **Apply Settings**. Invalid entries produce an error message and
are not sent.

The page shows **Applying settings…** while you wait. Look for **Network settings applied.**
If an error appears, check the settings before trying again.

Changing the address may disconnect your browser. If **Reopen Network settings** appears, click it
to check the saved settings. You can also reopen the web interface at the new address. If you use
DHCP, check the front panel's **Help** screen for the current IP address. If the saved settings
differ from your changes, check them before applying again.

If no Ethernet cable is connected, this section prompts you to connect one before you can configure
the wired network.

## Wi-Fi

Turn on the **Wi-Fi** button to enable the Wi-Fi radio. Make sure the antenna that came with the unit
is connected to the gold SMA antenna connector on the rear panel.

Set **Country Code for Wireless Regulatory Settings** to your country. This affects which Wi-Fi
channels and transmit power levels the HTP-1 is allowed to use, so pick the country you're actually
in.

Once connected, a **Current Settings** table shows the Connected Network, IP Address, Gateway, and
MAC Address for the Wi-Fi interface.

### Manage Wi-Fi Networks

**Available Networks** lists nearby Wi-Fi networks. The HTP-1 rescans automatically every five
seconds while this page is open — there is no separate Scan button, and scanning stops once you
navigate away.

Select a network from the list. If it requires a password, a **Password** field appears below
the list. Enter the password and use **Show password** if you want to check what you typed.

Press **Connect** below **Available Networks**. Wait for **Connecting to** followed by
**Connected to** and the network name.
The current network is marked **(Connected)** in both lists. If the connection fails, check the
password and signal strength, then try again.

![Home Wi-Fi marked as connected in both lists and Guest Wi-Fi selected with a blank password field](images/ui-network-wifi-crop.png)

**Configured Networks** lists networks you have already set up. Select a saved network and use
**Connect** to rejoin it, **Disconnect** to leave it without losing its settings, or **Forget**
to remove its saved settings. If Wi-Fi is your only connection, connect an Ethernet cable before
disconnecting, forgetting the current network or turning Wi-Fi off.

Set up DHCP or static addressing for the selected network in **Configuration for Wi-Fi Network**
below the lists. Apply the settings as described under [Ethernet](#ethernet).

!!! note "Dirac Live and Wi-Fi"
    Third-party tools like the Dirac Live calibration app may not find the HTP-1 if both network
    interfaces are enabled. Choose either wired or wireless for calibration.

## Resetting the Network Connection

To reset the network connections, tap the Help (?) icon at the top right of the front panel, then tap
**Reset Network**. This returns Ethernet and Wi-Fi to automatic configuration using DHCP.
