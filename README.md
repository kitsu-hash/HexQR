# HexQR
next generation of QR code
using color instade of black and white to represent the hex numbers (0-f). so thing to remember is that it's color sensitive. 
HexQR was originally created to preserve precious data in worst-case scenarios—when electronic systems collapse, magnetic fields corrupt hard drives, or infrastructure fails. Recent global conflicts (such as the ongoing US‑Iran tensions) have shown just how fragile modern storage really is. Without electricity, HDDs and SSDs can corrupt over time. They are electronic devices, vulnerable to dust, drops, water, and electromagnetic pulses. Digital data is not safe forever.
### So I asked: Can I store digital data on paper?
I first thought of storing raw binary directly—like 00100100100...—but that would be insane to retrieve later. Then I looked at QR codes: they store binary data graphically. But standard QR codes hold very little information. Scaling up to a full A4 page of QR helped, but it still required too many pages.
Then I realized something fundamental: all data on a hard drive is just one huge binary number. If I convert that binary into hexadecimal, the number becomes much shorter. But how to represent hex digits on paper?
I looked at the sky—and it clicked. Colors are frequencies. If high voltage and low voltage represent 0 and 1, then different color frequencies can represent 0 through F. That's how HexQR was born.
### How It Works
Binary Data → Hex Digits → Colored Blocks → Printed Page → Scan → Recover.
HexQR turns your data into a grid of color‑coded hex digits. Print it on ordinary paper with a good printer. Store it safely. Even if everything else is destroyed, the page survives.
Scanners can be rebuilt; data cannot.
This system is simple, open, and scalable. It just needs work.
