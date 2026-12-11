# Fix: PC is running slow

| | |
|---|---|
| **Category** | Windows |
| **Applies to** | Windows 10/11 |
| **Status** | Tested |
| **Tested in lab** | Yes |
| **Drafted** | 2026-12-10 |

## Summary

A PC slows down when CPU, memory or disk is overloaded, when too many programs start at boot, when the disk is nearly full, or when updates, malware or damaged system files get in the way. Find which resource is busy first, then fix that.

## Symptoms

- Slow startup, slow app opening, freezing or long delays
- Fan running loudly or the disk light constantly on

## Environment

- Windows 10 or 11 laptop or desktop

## Quick checks

1. Restart the PC if it has not been restarted for several days.
2. Open **Task Manager** (Ctrl + Shift + Esc) and look at the **Processes** tab. Sort by CPU, Memory and Disk to see what is using the most.
3. Check free disk space in **File Explorer > This PC**. Very low free space slows Windows.

## Resolution

1. **End or fix the heavy process.** If one application is using most of a resource, save work, close it, and restart it. If it keeps happening, note the application name for the ticket.
2. **Reduce startup programs.** In Task Manager open the **Startup apps** tab and **Disable** unneeded items with high startup impact.
3. **Free disk space.** Open **Settings > System > Storage**, review the categories and remove temporary files and the Recycle Bin contents. Uninstall unused apps with the user's approval.
4. **Install pending updates.** Open **Settings > Windows Update**, install updates and restart.
5. **Scan for malware.** Run a full scan in **Windows Security > Virus & threat protection**.
6. **Repair system files.** Open Command Prompt **as administrator** and run:
   ```
   sfc /scannow
   DISM /Online /Cleanup-Image /RestoreHealth
   ```
   Restart when they finish.

> **Warning:** Do not delete files the user may need. Ask before removing anything other than temporary files.

**Expected result:** faster startup and normal CPU, memory and disk usage in Task Manager.

## Verification

- Restart and time the startup
- Open the apps the user normally uses and confirm they respond normally
- Recheck Task Manager after 10 minutes of normal use

## Escalate to L2 if

- Disk usage stays at 100 percent after the steps above
- Malware is found or suspected (also inform the security team)
- You hear clicking noises from the disk or see disk errors (possible hardware failure)
- The PC needs a RAM or disk upgrade
