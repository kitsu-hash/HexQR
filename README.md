
# HexQR - *the next generation of QR code*



## 🤔 What is it?
It is a method of storing digital data on **paper**.

**But why paper?**

A book from 500 years ago is still readable today.
A floppy disk from a few decades ago is already dead.

So which one is **future‑proof**?

That is the question that created HexQR.
It was designed to preserve precious data **like a book would**—even in worst‑case scenarios.
When electronic systems collapse, magnetic fields corrupt hard drives, or infrastructure fails, digital data dies.
But analog survives.

So why not use analog methods for digital data?

## 💡 How to store digital data in analog form?

I first thought of printing raw binary directly—like '00100100100...'—but that would be insane to retrieve later.

Then I looked at QR codes: they store binary data graphically. But standard QR codes hold very little information. Scaling up to a full A4 page of QR helped, but it still required too many pages.

Then I realized something fundamental:
> *All data on a hard drive is just one huge binary number representing the CPU instructions to get that file as intended.*

If I convert that binary into hexadecimal, the number becomes much shorter.
But how to represent hex digits on paper?

I looked at the sky—and it clicked.

**Colors are frequencies.**
If high voltage and low voltage represent '0' and '1', then different color frequencies can represent '0' through 'F'.

**That is how HexQR was born.**

## 📉 The Efficiency Problem (And the Solution)

Storing hex still requires a huge number of pages.
A single JPG file would take up half a page—super inefficient.

So I asked:
*"How about finding a way to **generate** that number instead of storing it?"*

**But how?**

After about a month of fighting with the **linear number line**, a creative idea popped into my head—
like a fucking pop‑up ad on popcorn sites:

> *"What if I bend that 1D line into a 2D spiral?"*

**And boom!!**

## 🧠 The Math & Algorithm Idea

I'm not a mathematician, but a student who had a visual idea. So I'm describing the concept in plain language, so that others who actually know the math can formalize it properly.

### Here is the idea:

**1. The Core Shift**  
Instead of locating a number on a long straight line, bend it into a 2D spiral. The total length of that spiral from the center to any point represents the number—just like a number line where the starting point is the center (0) and the end is the number itself.

**2. The Scale**  
A fixed rule: a tiny, specific unit of spiral length (0.001) equals 1. This creates a direct bridge between geometry and numbers. No guesswork—just a clean, repeatable scale. And as the spiral moves outward, the arc length also increases, allowing more numbers to fit in one spin in a small area compared to the linear number line.

**3. The Coordinate**  
Instead of writing down the entire number (which takes a lot of paper), only write down the `(x, y)` coordinate of where the spiral ends. That coordinate is small, and fits easily on paper.

**4. The Regeneration**  
The decoder reads that coordinate, draws the spiral in its mind, and measures the total distance traveled from the center to that point. That distance is the original number—down to the exact digit.

**5. The File**  
Since every file (text, image, video, etc.) is just a massive binary number under the hood, this method applies to anything. You convert the file to a number, find the corresponding spiral coordinate, and store that coordinate.

> **Note:**  
> The HexQR image itself has no meaning. It is just an ordinary image file with pixels of 16 colors. The coordinate is just translated to the colors on the image. Only to the decoder those colors have meaning.

## 🪄 Trick to exploit the math even further: 
### 🔁 The Extraction Loop (Hopeful ∞)

In theory, HexQR can achieve infinite compression via recursive nesting:

- A single HexQR image contains just a coordinate.
- That coordinate decodes to a file, or a bundle of files.
- Those files can be other HexQR images, each pointing to a different coordinate.
- Those coordinates can then point to even more coordinates.
- … and so on.

**Each step multiplies the data.**
Without a terminal flag, the loop never ends—unless the decoder is configured to stop after a certain loop count, or when it stops discovering new HexQR images.

**This is how a tiny image can contain massive data.**
Not by storing it, but by **generating** it.
## 🌀 The Accident (Storage → Sharing)

Since every file's CPU instructions are unique like hashes. Collisions are impossible. This guarantees the Extraction Loop works flawlessly.

But it also revealed something unexpected: **the plaintext HexQR code can be used as a standalone code to generate entire files.**

This was a complete accident. The original intention was purely storage. I never set out to disrupt distribution. But HexQR ended up overthrowing torrents (using the HexQR image) and magnet links (using the plaintext HexQR code).

Honestly, I had originally planned to build a next‑generation torrent project called **"meu"** that prioritized sender and receiver anonymity. But when my HDD started failing, I delayed that project. **What happened next is history! Cause you get it, I don't have to explain it.**

## 🛡️ Ownership & Intent

I asked ChatGPT if it had heard of this idea—it said no. That confirmed what I already suspected: this is original.

But I don't have the intention to lock this behind legal walls. As I promised in my bio.

I just want:
- My data to survive for centuries.
- To stop worrying about corrupted hard drives.

**But I will not tolerate someone stealing this, slapping a patent on it, and making me pay for my own idea.**

So I am publishing my idea now—before I even finish the code. This is my anchor. This is timestamped proof that I thought of it first, and that I decided to make it open for all.

## A Word from the Creator

> *I made this as a student, back when I was studying number conversion—binary to whatever—out of a desperate need to bypass storage limitations and corruption. Since I couldn’t break physics, I bent it to my will. Now it’s your job to push it further, and keep it free for everyone.*

---

**Signed:** kitsu-hash  
**Date:** 2026-08-02  
**Commit:** GPG-signed
