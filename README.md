# Fixing Creality K1 Static IP Configuration

## Disclaimer

**THERE IS THE RISK OF LOSSING ACCESS TO YOUR PRINTER OVER YOU WIFI, THEREFORE YOU MAY BE FORCE TO FACTORY REST IN THIS CASE. PROCEED AT YOUR OWN RISK**

**THIS REQUIRES ROOTING YOUR K1 PRINTER TO ACCESS OVER SSH**

Additionally, my own knowledge of networking is limited, as I've only played with it a handfull of time like the way I have in this document on Raspberry Pi's, and therefore assumptions such as the "cause" for my problem may not be 100% correct. *So take everything that I say with a pinch of salt and **do your own research where possible***

This modification involves changing the system startup scripts that run. 
(Although not done here) Always backup the original files before making changes to them, for example:

```bash
cp /etc/init.d/S40network /etc/init.d/S40network.backup
```

*AI Agents where used in the creation of this write up to help format that this document to provide an "as clear as possible" reading experience for primarily reminding myself in the future. Additional edits to the document where made by myself to reduce the AI "fluff" that they spit out and to correct any incorrect or confusing statements*


## Problem Description

The Creality K1 3D printer fails to properly apply static IP configuration during boot, despite having correct settings in `/etc/network/interfaces`.
The printer only obtains its static IP address after DHCP is turn on for the router.
However I also needed it to be gotten when DHCP was off, as I was operating under some restrictive network environments conditions where too many DHCP servers where strongly discouraged due to risk of overlap. However, it didn't without manually toggling the DHCP server state on the router.

## The Suspected Cause

The K1 runs a custom buildroot Linux system with Broadcom(?) WiFi chip initialisation scripts. I *think* the issue is a "timing problem in the boot sequence", with the key file being:

1. `S40network` - starts network configuration in background
2. `S43wifi_bcm_init_config` - sets up WiFi MAC address configuration
3. `S44wifi_bcm_up` - brings up the WiFi interface

Therefore I believe the static IP configuration is applied **before the WiFi hardware is fully initialised**, causing it to fail silently and leaving me confused when I check on the builtin display that the printer is connected to my network but not IP is assigned.

## The Solution

Considering I think `S40network` executes `/sbin/ifup -a &` in the background, attempting to configure `wlan0` before the WiFi driver is read, we need to create a post-WiFi network configuration script that will ensure a static IP is applied after WiFi initialisation is finished.

The steps I went through:

### Step 1: Verify Current Configuration

Check the `/etc/network/interfaces` file:

```bash
auto lo
iface lo inet loopback

auto wlan0
iface wlan0 inet static
  pre-up /etc/network/nfs_check
  wait-delay 15
  hostname $(hostname)
  address 192.168.1.100         # Your desired static IP
  netmask 255.255.255.0
  gateway 192.168.1.1           # Your router IP
  dns-nameservers 8.8.8.8 8.8.4.4
```

Feel free to update `/etc/network/interfaces` with your network settings

- For example I changed the file to suit my network setup like so:

    ```bash
    address 192.168.10.177
    netmask 255.255.255.0
    gateway 192.168.10.1
    dns-nameservers 192.168.10.1
    ```

    Your case is likely to be different.

### Step 2: Create the Script for the fix

Make sure to change `STATIC_IP` to your desired IP.
Create `/etc/init.d/S45network-static-fix`:

```bash
#!/bin/sh
#
# Re-apply static network configuration after WiFi is fully up
#

STATIC_IP="192.168.1.100"  # Change to your desired IP

case "$1" in
  start)
        echo "Re-applying static network configuration..."
        sleep 3  # Give WiFi time to fully initialize
        
        # Check if wlan0 has the correct static IP
        current_ip=$(ip addr show wlan0 2>/dev/null | grep 'inet ' | awk '{print $2}' | cut -d'/' -f1)
        
        if [ "$current_ip" != "$STATIC_IP" ]; then
            echo "Static IP not applied, configuring now..."
            /sbin/ifdown wlan0 2>/dev/null || true
            sleep 2
            /sbin/ifup wlan0
            
            # Verify it worked
            sleep 3
            new_ip=$(ip addr show wlan0 2>/dev/null | grep 'inet ' | awk '{print $2}' | cut -d'/' -f1)
            if [ "$new_ip" = "$STATIC_IP" ]; then
                echo "Static IP configuration successful: $new_ip"
            else
                echo "Static IP configuration failed"
            fi
        else
            echo "Static IP already correctly configured: $current_ip"
        fi
        ;;
  stop)
        ;;
  restart|reload)
        "$0" stop
        "$0" start
        ;;
  *)
        echo "Usage: $0 {start|stop|restart}"
        exit 1
esac

exit $?
```

### Step 3: Make the Script Executable

```bash
chmod +x /etc/init.d/S45network-static-fix
```

### Step 4: Customise for the Network (is not done already, and you just copy and pasted...)

Edit the script variables:

- `STATIC_IP`: Your desired static IP address
- Update `/etc/network/interfaces` with your network settings
  - For example I changed the file to suit my network setup like so:

    ```bash
    address 192.168.10.177
    netmask 255.255.255.0
    gateway 192.168.10.1
    dns-nameservers 192.168.10.1
    ```

    Your case is likely to be different.

## How It Works

1. **Script executes after WiFi initialization**, as `S45` runs after `S44wifi_bcm_up`
2. **Detects if static IP was applied correctly**
3. **Re-applies network configuration if needed** using standard ifdown/ifup
4. **Verifies the configuration** and reports status
5. **Only intervenes when necessary**, as it doesn't interfere if IP is already correct

## Verification

After implementing the fix, verify it works:

```bash
# Check IP configuration
ip addr show wlan0

# Check routing table
ip route show

# Test local connectivity
ping -c 3 192.168.1.1

# Test external connectivity
ping -c 3 8.8.8.8
```

## Troubleshooting

### Script doesn't run

- Check script permissions: `ls -la /etc/init.d/S45*`
- Verify the script's syntax: `sh -n /etc/init.d/S45network-static-fix`

### IP still not applied

- Try increasing sleep delays in the script
- Verify `/etc/network/interfaces` is writen correctly (syntax)

### Network connectivity issues

- Confirm gateway IP is correct: `ip route show`
- Test DNS resolution: `nslookup google.com`
- Check for IP conflicts on your network

## Disclaimer (Again)

**THERE IS THE RISK OF LOSSING ACCESS TO YOUR PRINTER OVER YOU WIFI, THEREFORE YOU MAY BE FORCE TO FACTORY REST IN THIS CASE. PROCEED AT YOUR OWN RISK**

**THIS REQUIRES ROOTING YOUR K1 PRINTER TO ACCESS OVER SSH**

Additionally, my own knowledge of networking is limited, as I've only played with it a handfull of time like the way I have in this document on Raspberry Pi's, and therefore assumptions such as the "cause" for my problem may not be 100% correct. *So take everything that I say with a pinch of salt and **do your own research where possible***

This modification involves changing the system startup scripts that run. 
(Although not done here) Always backup the original files before making changes to them, for example:

```bash
cp /etc/init.d/S40network /etc/init.d/S40network.backup
```

*AI Agents where used in the creation of this write up to help format that this document to provide an "as clear as possible" reading experience for primarily reminding myself in the future. Additional edits to the document where made by myself to reduce the AI "fluff" that they spit out and to correct any incorrect or confusing statements*
