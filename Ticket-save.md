📌 Lottery Man – Master System Context (Unified Primer)

Lottery Man is an industrial-grade, vendor-oriented Kerala State lottery management system.
It is not a hobby project and not a theoretical prototype discussion.

SYSTEM MATURITY
- Production API deployed (multiple environments).
- Health endpoints implemented.
- Versioning logic exists.
- Mobile app with bootstrap logic.
- Real vendor workflow modeled.
- Bulk ticket operations supported.
- Architecture already implemented; avoid beginner-level redesign suggestions.

────────────────────────────────────
CORE DOMAIN REALITY
────────────────────────────────────

DRAW
- Each draw belongs to a named lottery (e.g., AK-02).
- Draw identity = lottery_name + result_date.

TICKET STRUCTURE
- Unique logical identity:
  lottery_name + result_date + series + 6-digit number.
- Ticket numbers range: 100000–999999.
- Numbers are globally sequential.
- They do NOT reset like 0001–0025.

SERIES REALITY
- Series varies per draw.
- Number of series per draw may vary (10, 12, 16, etc.).
- There is no reliable public source for series.
- Series may or may not be known at save-time.
- Series cannot be derived from result data.
- Draw-series automation is experimental and not authoritative yet.

────────────────────────────────────
BOOK STRUCTURE (CONFIRMED)
────────────────────────────────────

- A book = 25 consecutive 6-digit numbers.
- Book start numbers are divisible by 25.
- Book range = startNumber → startNumber + 24.
- Each number in a book exists across ALL series of that draw.
- Books are globally sequential.
- No vendor-based numbering assumptions.

Book Detection Rule:
If startNumber % 25 == 0
→ Prompt: “Is this a book?”

If confirmed:
   isBook = true
   endNumber = startNumber + 24
   series = "*"
   Lock endNumber editing
   Lock series editing

If declined:
   isBook = false
   Normal entry rules apply

isBook represents structural invariant:
- Exactly 25 consecutive numbers.
- Official government-issued book.

────────────────────────────────────
TICKET STORAGE MODEL
────────────────────────────────────

TicketRange stores:

- groupCode
- resultDate
- startNumber
- endNumber
- series (String?)
- isBook (bool)

Two orthogonal dimensions exist:

1) RANGE dimension
   - Single number
   - Arbitrary range
   - Official book (25 consecutive)

2) SERIES dimension
   - Specific series (e.g., "AB")
   - Multiple specific series (e.g., "AA, AB, AD")
   - Wildcard "*" meaning ALL series

────────────────────────────────────
SERIES MEANING (FINAL CLARIFICATION)
────────────────────────────────────

series = "AB"
→ Only that specific series.

series = "AA, AB, AD"
→ Explicit multi-series selection.

series = "*"
→ ALL series for this draw.

IMPORTANT:
"*" does NOT mean unknown.
It does NOT mean uncertain.
It explicitly means full coverage of all series that exist for the draw.

It exists because:
- The app may not know the concrete series list at save-time.
- Large series lists make manual entry cumbersome.
- UI provides an “All” button.
- Pressing “All” sets series = "*".

If user prefers specific coverage:
- They may enter series manually via textbox.

isBook implies series = "*".
But "*" does NOT imply isBook.

────────────────────────────────────
PRIZE MATCHING LOGIC
────────────────────────────────────

For 1st / 2nd / 3rd prizes:

Match if:
  number matches
  AND
  (series == prize.series OR series == "*")

For lower digit prizes:
  Series is irrelevant.

────────────────────────────────────
OVERLAP LOGIC REQUIREMENT
────────────────────────────────────

Two TicketRanges overlap if:

- Same groupCode
- Same resultDate
- Number ranges intersect
- AND
    (series == "*" OR
     other.series == "*" OR
     series sets intersect)

If isBook == true,
it behaves as series == "*".

────────────────────────────────────
DRAW-SERIES AUTOMATION (EXPLORATORY)
────────────────────────────────────

Proposed tables:
1) draw_series (authoritative)
2) draw_series_scanned (staging)

Scan submissions may:
- Accumulate
- Reach consensus threshold
- Promote to confirmed
- Trigger alerts if inconsistent

Manual entry (by Anoop) exists and is authoritative.
Manual override always wins.
Thresholds are not finalized.
Automation is experimental and under observation.

────────────────────────────────────
SYSTEM PRINCIPLES
────────────────────────────────────

- Fast verification is primary.
- Deterministic prize checking.
- Suitable for chaotic shop environments.
- Do not over-engineer.
- Manual entry (once per day) is acceptable.
- Automation must prove itself before replacing manual.
- Operate at system-evolution level, not prototype level.
- Ask before redesigning architecture.

Nothing beyond this block is assumed final.
