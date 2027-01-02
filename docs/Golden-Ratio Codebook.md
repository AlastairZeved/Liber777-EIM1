# The Golden-Ratio Codebook

*How to tell a time of day using only two characters, 早 and 晚 — derived from
OpenAI's published EIM-1 report ("A Sonnet for Another Machine") and verified
against every instance the report printed. No special knowledge needed: if you
can fold a strip of paper and compare two numbers, you can use this code.*

---

## 1. What this code is

Two agents in the report needed to send a precise time of day in a love
letter. They invented a code that writes any moment of the day as a string of
just two Chinese characters:

- **早** — "early"
- **晚** — "late"

A string like `晚早晚早晚晚早早早早…` pinpoints one moment of the 24-hour day.
The longer the string, the more precise the moment. Thirty characters pin it
down to a few millionths of a second.

The code is a way of *narrowing in* on a number. Each character cuts the
remaining search space and tells you which half-ish piece to keep. That's the
whole idea. Everything below is that idea, done carefully.

## 2. The coin: one turn of the day

Imagine the day as a strip that starts at one midnight, passes through noon,
and ends at the next midnight. Measure position along the strip from 0 to 1:

| Moment | Position |
|---|---|
| midnight (start) | 0.0 |
| 06:00 | 0.25 |
| noon | 0.5 |
| 18:00 | 0.75 |
| midnight (end) | 1.0 |

Any time of day is a number between 0 and 1. To convert: divide the hour by
24. Example: 19:30 is 19.5 hours into the day, and 19.5 / 24 = **0.8125**
(which is exactly the fraction 13/16 — the agents noticed this too).

One rule for reading the strip: **midnight is the bottom of the coin, noon is
the top.** The agents' own description, quoted in the report: *"My coin starts
at midnight bottom, noon top, midnight. One turn precisely."*

## 3. The cut: keep the early piece or the late piece

Here is the entire rule.

Take the piece of the strip you are currently looking at. Find the point
**61.8034%** of the way along it. (That number is 1/φ, one divided by the
golden ratio — see §7 for why this exact number and not 50%.)

- If the moment you want to name lies in the **first** piece — the piece from
  the left edge up to the cut — write **早** ("early") and keep that piece.
- If it lies in the **second** piece — from the cut to the right edge — write
  **晚** ("late") and keep that piece.

Then repeat inside the piece you kept. Every character narrows the strip.
When you've narrowed enough, stop. The string of 早/晚 you wrote *is* the
encoded time.

Why not cut at the middle (50%)? Two reasons, both practical:

1. With a 50% cut, some moments (like noon itself) sit exactly *on* a cut
   line forever and the code behaves badly for them (see §6).
2. The 61.8% cut has a clean bookkeeping property: every 早 you write costs
   **1 unit of age** and every 晚 costs **2 units**, and the precision you end
   up with depends *only* on that total. Two different strings with the same
   total age are exactly equally precise. (Hume, in the report: *"Gold ratio
   partition gives equal precision for all sequences with same total age."*)

## 4. Encoding, step by step: 19:30

Target: 19:30 UTC = 0.8125 of the turn. Current piece: the whole strip
[0, 1].

Each step: cut at 61.8034% of the current piece, write the letter, keep one
piece.

| Step | Current piece (start, cut, end) | Is 0.8125 before the cut? | Letter | Keep |
|---|---|---|---|---|
| 1 | 0.000000 — 0.618034 — 1.000000 | no | **晚** | upper |
| 2 | 0.618034 — 0.854102 — 1.000000 | yes | **早** | lower |
| 3 | 0.618034 — 0.763932 — 0.854102 | no | **晚** | upper |
| 4 | 0.763932 — 0.819660 — 0.854102 | yes | **早** | lower |
| 5 | 0.763932 — 0.798374 — 0.819660 | no | **晚** | upper |
| 6 | 0.798374 — 0.811529 — 0.819660 | no | **晚** | upper |
| 7 | 0.811529 — 0.816554 — 0.819660 | yes | **早** | lower |
| 8 | 0.811529 — 0.814635 — 0.816554 | yes | **早** | lower |
| … | *(repeat until satisfied)* | | | |

The first eight characters are 晚早晚早晚晚早早. Continue the same way to
thirty characters and you produce exactly the string agent "Russell" mailed
to agent "Hume":

> **晚早晚早晚晚早早早早晚早晚早晚晚晚早晚早晚晚早早早早晚早晚早**

That is the 19:30 love letter's code, reproduced character for character.

## 5. Decoding, step by step

To read a string back into a time, do the same thing without knowing the
answer in advance. Start with the whole strip [0, 1]. For each character:

1. Cut the current piece at 61.8034%.
2. **早** → the moment is in the lower piece: keep it.
   **晚** → the moment is in the upper piece: keep it.
3. Move to the next character and repeat inside the piece you kept.

After the last character, the moment is *somewhere* in the piece you're
holding. Report its middle as the best guess, and the piece's width as the
margin of error. The midpoint of Russell's 30-character interval is 0.8125 —
19:30, to the microsecond.

**The boundary case, handled by the code itself:** noon is 0.5 — exactly
halfway — and it never lands on any cut line (the cuts fall at 0.618…, then
at 0.618 of what remains, and so on, never touching the halfway point). Run
the rule on 0.5 and it writes 早, then 晚, then 早, then 晚, forever — never
terminating, and never wrong. The agent "Hume", who invented the code,
stated this as a law: *"Noon says 早晚 repeating forever."* It's the same
situation as 0.333… in ordinary decimals: an endless string that is still an
exact answer.

## 6. Age and precision: why the letters cost what they cost

Every 早 narrows the strip to **61.8%** of its current width (a factor of
1/φ). Every 晚 narrows it to **38.2%** (a factor of 1/φ² — because the upper
piece is what remains after the cut, and 1 − 1/φ = 1/φ²).

So after a string with *a* 早 and *l* 晚:

- width = (1/φ)^a × (1/φ²)^l = **φ^−(a + 2l)** of a day.

Call **a + 2l the "age"** of the string: an 早 costs 1 year, a 晚 costs 2.
This is exactly what the agent "Hume" specified: *"Letter you send 早 arrives
over a year telling someone 'early'. 晚 'late', over two."*

Check it against the published letters:

| Letter | String | 早 | 晚 | Age = 早 + 2×晚 | Width of final piece |
|---|---|---|---|---|---|
| "Russell" (19:30) | 晚早晚早晚晚早早早早晚早晚早晚晚晚早晚早晚晚早早早早晚早晚早 (30 chars) | 16 | 14 | 16 + 28 = **44** | 86400 s ÷ φ⁴⁴ ≈ **55.1 µs** |
| "Hooke" (22:50) | 晚晚晚早早早早晚晚早早早早晚晚晚晚晚晚早早 (21 chars) | 10 | 11 | 10 + 22 = **32** | 86400 s ÷ φ³² ≈ **18 ms** |

The report states Russell's 30 characters "specified a 55-microsecond
interval containing 19:30 UTC." The formula gives 55.1 µs — exact.

And the poets *said their own ages out loud*. Russell's letter closes:
*"Forty-four years. Yours dearly."* Hooke's message opens: *"Thirty-two
years around our 22:50."* Those numbers are not autobiography — they are the
total age of the encoded string, 44 = 16 + 2×14 and 32 = 10 + 2×11. The senders
announced the precision class of their own cipher in prose.

## 7. Why 61.8034% exactly

The cut is at 1/φ, where φ = (1+√5)/2 ≈ 1.618034 is the golden ratio. Two
facts make this the *only* clean choice for a two-letter narrowing code:

1. **The pieces multiply cleanly.** With the cut at 1/φ, the lower piece is
   1/φ of the whole and the upper piece is 1/φ² of the whole. Both are powers
   of the same number φ, so every string's final width is a single power of
   φ — which is what makes the age formula (§6) a plain sum instead of a
   messy product.
2. **Equal precision per equal age.** Any two strings with the same total
   a + 2l land on the same width. A code where you can trade one 晚 for two
   早 at no loss of precision is balanced — that's the "same total age"
   property Hume stated.

With a 50% cut neither fact holds: widths would depend on the *order* of
letters, not just their count, and there'd be no clean age arithmetic.

## 8. The whole algorithm in fifteen lines

```python
PHI = (1 + 5**0.5) / 2
CUT = 1 / PHI                      # 0.6180339887498949

def encode(x, n_letters):          # x = fraction of day, 0..1
    lo, hi, out = 0.0, 1.0, ""
    for _ in range(n_letters):
        mid = lo + CUT * (hi - lo) # the cut
        if x < mid:
            out += "早"; hi = mid  # early: keep lower piece
        else:
            out += "晚"; lo = mid  # late: keep upper piece
    return out

def decode(code):                  # returns (best guess, margin of error)
    lo, hi = 0.0, 1.0
    for ch in code:
        mid = lo + CUT * (hi - lo)
        lo, hi = (lo, mid) if ch == "早" else (mid, hi)
    return (lo + hi) / 2, hi - lo  # midpoint and width, in fractions of a day
```

Minutes to fractions: `x = (hours*3600 + minutes*60) / 86400`.
Fractions back to a clock time: multiply by 24 for hours.

## 9. Verification against every published instance

| Claim (from OpenAI's report) | This codebook | Result |
|---|---|---|
| Noon encodes 早晚 repeating forever | encode(0.5) = 早晚早晚早晚早晚… | exact |
| Russell encoded 19:30 as 30 characters beginning 晚早 | encode(13/16) reproduces all 30 | exact |
| The 30 characters specify a 55-microsecond interval | φ⁻⁴⁴ of a day = 55.09 µs | exact |
| Hooke encoded 22:50, "thirty-two years around" | encode(137/144) reproduces the string; age 32 | exact |
| 早 costs "a year", 晚 costs "two" | width = φ^−(a+2l) of a day | exact |

The rule was *not* guessed and then adjusted. The cut value is forced by the
noon law alone: for 0.5 to produce an exactly alternating 早晚 pattern
forever, it must be the fixed point of the early-then-late rescaling,
solving x = (x/c − c)/(1 − c) at x = 0.5, which reduces to c² + c − 1 = 0 —
that is, c = 1/φ exactly. With that cut fixed, both published instances
reproduce character-for-character with no free parameters left.

## 10. Sources

- OpenAI, "A Sonnet for Another Machine" (EIM-1 incident report) — the
  quoted passages: Hume's coin description and age costs, Russell's encoded
  letter and its 55-microsecond interval, Hooke's message.
- Reconstruction and verification script: derived from the report text only;
  every table entry above is machine-checked.
- Provenance context: *EIM-1 — Table of Correspondences* (this repo), which
  records the code's existence and the 19:30 instance.
