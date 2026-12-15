# Fix: Wi-Fi shows connected but there is no internet

| | |
|---|---|
| **Category** | Network |
| **Applies to** | Windows 10/11 |
| **Status** | Tested |
| **Tested in lab** | Yes |
| **Drafted** | 2026-12-10 |

## Summary

The PC is joined to the Wi-Fi network but cannot reach the internet, usually because of a router or modem problem, a bad IP configuration, a DNS problem or a faulty network driver. Work from the simplest check to the most disruptive fix and stop as soon as it works.

## Symptoms

- Wi-Fi icon shows connected, or shows "No internet"
- Browser and email cannot load
- Other devices on the same Wi-Fi may or may not work

## Environment

- Windows 10 or Windows 11 laptop or desktop on Wi-Fi
- Home or office wireless router

## Quick checks

1. Try the same Wi-Fi network on a phone or another laptop. If they also fail, the problem is the router, modem or ISP, not this PC.
2. Make sure Airplane mode is off and Wi-Fi is turned on.
3. Open **Settings > Network & internet > Wi-Fi > Manage known networks**, select the network and click **Forget**, then reconnect and enter the password.

## Resolution

1. **Restart the router and modem.** Unplug both, wait about 30 seconds, plug the modem in first, wait for the lights to settle, then plug in the router. Reconnect the PC.
2. **Check the IP address.** Open Command Prompt and run `ipconfig /all`.
   - If the IPv4 address starts with `169.254`, the PC did not get an address from DHCP. Continue to step 4.
   - Note the **Default Gateway** address.

   ![ipconfig /all output](../../assets/screenshots/wifi-no-internet/DC_01-ipconfig-all.png)
       
3. **Test where the connection breaks.** Run these in order:
   - `ping <default gateway>` (reaches the router?)
   - `ping 8.8.8.8` (reaches the internet by IP)
   - `ping google.com` (does DNS work?)

   | Result | Meaning |
   |---|---|
   | Gateway fails | Problem between PC and router (Wi-Fi, adapter, router) |
   | Gateway works, 8.8.8.8 fails | Router, modem or ISP problem |
   | 8.8.8.8 works, google.com fails | DNS problem. Continue to step 4 |

     ![ping test results](../../assets/screenshots/wifi-no-internet/DC_02-ping-tests.png)
     
5. **Reset the network stack.** Open Command Prompt **as administrator** and run:
   ```
   netsh winsock reset
   netsh int ip reset
   ipconfig /release
   ipconfig /renew
   ipconfig /flushdns
   ```
   Restart the PC.

     ![network reset commands](../../assets/screenshots/wifi-no-internet/DC_03-network-reset-commands.png)
   
7. **Reinstall the network adapter driver.** Open Device Manager, expand **Network adapters**, right-click the Wi-Fi adapter and choose **Uninstall device**, then restart. Windows reinstalls the driver automatically.
8. **Use Network reset as the last step.** Open **Settings > Network & internet > Advanced network settings > Network reset**.

> **Warning:** Network reset removes saved Wi-Fi networks and adapter settings. The user will have to reconnect to Wi-Fi and re-enter passwords. Tell the user before doing it.

**Expected result:** websites load and `ping google.com` replies.

## Verification

- Open a website and check email
- Run `ping google.com` and confirm replies
- Ask the user to confirm it still works after a restart

     ![successful ping](../../assets/screenshots/wifi-no-internet/DC_04-ping-success.png)  

## Escalate to L2 if

- The problem also happens on a wired connection
- The default gateway cannot be pinged from any device
- Several users are affected
- The `169.254.x.x` address continues after the steps (possible DHCP server problem)

## Reference

- Microsoft Support: [Fix Wi-Fi connection issues in Windows](https://support.microsoft.com/en-us/help/10741)
