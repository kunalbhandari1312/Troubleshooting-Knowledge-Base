# Fix: Printer is not printing

| | |
|---|---|
| **Category** | Printers |
| **Applies to** | Windows 10/11 with a USB or network printer |
| **Status** | Tested |
| **Tested in lab** | Yes("Tested with a virtual printer (Microsoft Print to PDF) and a simulated offline network printer.") |
| **Drafted** | 2026-12-10 |

## Summary

Printing usually fails because of a stuck print job, the wrong printer being selected, a connection problem or a bad driver. Start with the printer itself, then the print queue, then the driver.

## Symptoms

- The job is sent but nothing prints
- The printer shows as Offline or the job stays in the queue
- An error message appears on the printer or the PC

## Environment

- Windows 10 or 11 PC
- USB or network printer

## Quick checks

1. Check the printer: power on, paper loaded, no paper jam, no error lights or messages.
   ![](../../assets/screenshots/printer-not-printing/01-printers-and-scanners-list.png)
2. For a USB printer, check the cable. For a network printer, check that it has a network connection.
3. Check that the user selected the correct printer, then print a test page from **Settings > Bluetooth & devices > Printers & scanners > (printer) > Print a test page**.
4. Check whether the printer is shown as **Offline**.

## Resolution

1. **Clear the print queue.** Open **Printers & scanners**, open the printer's queue, and cancel stuck jobs.
2. **Restart the Print Spooler.** Open Command Prompt **as administrator** and run:
   ```
   net stop spooler
   del /Q /F /S "%systemroot%\System32\spool\PRINTERS\*.*"
   net start spooler
   ```
3. **For a network printer**, find its IP address and run `ping <printer IP>`. If it does not reply, the problem is the printer's network connection, not the PC.
4. **Reinstall the printer.** Remove the printer in **Printers & scanners**, restart the PC, and add it again. Install the latest driver from the manufacturer's website if Windows does not find a working one.
5. **Try another PC.** If the printer works from another computer, the problem is on the original PC.

> **Warning:** Clearing the spooler folder deletes all waiting print jobs for every user of that PC. Tell the user first.

**Expected result:** the test page prints.

## Verification

- Print a test page
- Ask the user to print their document

## Escalate to L2 if

- The printer is offline for several users (printer, print server or network issue)
- A hardware fault is suspected, such as repeated paper jams or error codes
- The driver cannot be installed because of rights or policy
