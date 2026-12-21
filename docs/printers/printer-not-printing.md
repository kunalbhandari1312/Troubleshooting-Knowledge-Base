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
   ![](../../assets/screenshots/printer-not-printing/02-printer-print-test-page.png)

4. Check whether the printer is shown as **Offline**.
   ![](../../assets/screenshots/printer-not-printing/03-printer-offline-status.png)

## Resolution

1. **Clear the print queue.** Open **Printers & scanners**, open the printer's queue, and cancel stuck jobs.
   ![Opening the printer's queue](../../assets/screenshots/printer-not-printing/04-print-queue-stuck-job.png)

   ![Cancelling stuck jobs](../../assets/screenshots/printer-not-printing/05-print-queue-cancel-all.png)


2. **Restart the Print Spooler.** Open Command Prompt **as administrator** and run:
   ```
   net stop spooler
   del /Q /F /S "%systemroot%\System32\spool\PRINTERS\*.*"
   net start spooler
   ```
   ![](../../assets/screenshots/printer-not-printing/06-cmd-restart-spooler.png)

3. **For a network printer**, find its IP address and run `ping <printer IP>`. If it does not reply, the problem is the printer's network connection, not the PC.
   ![Finding IP address for a network printer](../../assets/screenshots/printer-not-printing/07-printer-properties-ports.png)

   ![Ping printer IP](../../assets/screenshots/printer-not-printing/08-cmd-ping-printer-fail.png)

4. **Reinstall the printer.** Remove the printer in **Printers & scanners**, restart the PC, and add it again. Install the latest driver from the manufacturer's website if Windows does not find a working one.
   ![](../../assets/screenshots/printer-not-printing/09-settings-remove-printer.png)
   ![](../../assets/screenshots/printer-not-printing/10-settings-add-printer.png)

5. **Try another PC.** If the printer works from another computer, the problem is on the original PC.


> **Warning:** Clearing the spooler folder deletes all waiting print jobs for every user of that PC. Tell the user first.


  **Expected result:**
 
   ![](../../assets/screenshots/printer-not-printing/11-print-test-page-dialog.png)
 the test page prints.

## Verification

- Print a test page

   ![Windows test page opened as a PDF](../../assets/screenshots/printer-not-printing/12-test-page-result.png)

- Ask the user to print their document

## Escalate to L2 if

- The printer is offline for several users (printer, print server or network issue)
- A hardware fault is suspected, such as repeated paper jams or error codes
- The driver cannot be installed because of rights or policy
