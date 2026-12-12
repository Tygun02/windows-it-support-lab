# T005 – A Windows test page is stuck in the print queue

**Windows 11 lab · Awaiting print retest**

**Example user report.** “I sent a page to the printer. Nothing came out. Should I send it again?”

## Investigation

I selected `Test_Printer_Faulty` in **Printers & scanners**, sent a Windows test page and opened its queue. The queue recorded job 2 at 15:31 on 12 December 2025. Its status was **Printing, Error**. The printer settings also showed **Error**. This reproduced the symptom independently of the user’s application. [Failed test page and queue status](01-test-page-error.png)

In Print Management, Windows identified **Generic / Text Only** as a driver in use by that queue and blocked its removal. That identifies the driver dependency. The cause of the print failure still needs testing. [Driver and affected queue](02-driver-in-use.png)

## Example update to the user

“I can see your test page in the queue, so there’s no need to resend it. I’m checking which printer this queue points to. Once it’s ready, I’ll send one test page and ask you to confirm it arrived.”

## Retest and closure

1. Confirm the intended printer, its connection and the Windows queue’s configured port. Check whether another user can print to the same device.
2. With the user’s agreement, cancel their failed test job. Correct the queue or driver if the checks identify a mismatch.
3. Send one Windows test page. Record the time, the queue result and confirmation that the intended printer produced the page.
4. If the test still fails, pass the queue name, port, driver, error and test time to the print administrator.

The screenshots document the failed test and the driver check. A successful print is still pending.
