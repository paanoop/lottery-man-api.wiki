📌 Lottery Man – Ticket Storage & Series Handling (Current State)

This block reflects the current working direction.
Some parts are confirmed. Some are exploratory.
Nothing beyond this is assumed.

────────────────────────────────────
CORE DOMAIN FACTS
────────────────────────────────────

- Ticket numbers range: 100000–999999.
- Books contain 25 consecutive numbers.
- Book start numbers are divisible by 25.
- Book range = startNumber → startNumber + 24.
- Each number exists across ALL series of that draw.
- Number of series per draw may vary (10, 12, 16 etc.).
- There is no public source for series data.
- Series may or may not be known at save-time.

────────────────────────────────────
TICKET STORAGE MODEL
────────────────────────────────────

TicketRange currently stores:

- groupCode
- resultDate
- startNumber
- endNumber
- series (String?)
- (planned) isBook (bool)

Two orthogonal dimensions exist:

1) RANGE dimension
   - Single number
   - Arbitrary range
   - Official book (25 consecutive)

2) SERIES dimension
   - Specific series (e.g., "AB")
   - Wildcard "*" meaning ALL series

────────────────────────────────────
SERIES MEANING
────────────────────────────────────

series = "AB"
→ Only that series.

series = "*"
→ All series for this draw.
   This may be used when:
   - It is a book
   - Series list is unknown at save-time
   - User intentionally selects full coverage

"*" is a deferred-expansion marker.
When draw-series becomes available from API,
it may optionally be expanded or interpreted dynamically.

────────────────────────────────────
BOOK LOGIC (CONFIRMED)
────────────────────────────────────

Book detection rule:

If startNumber % 25 == 0
→ Prompt user: “Is this a book?”

If user confirms:
   isBook = true
   endNumber = startNumber + 24
   series = "*"
   Lock endNumber editing
   Lock series editing

If user declines:
   isBook = false
   Normal entry rules apply

isBook represents structural invariant:
- Exactly 25 consecutive numbers.
- Represents official government-issued book.

isBook implies series = "*".
But "*" does NOT necessarily imply isBook.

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
    (either series == "*"
     OR both series are equal)

If isBook == true,
it behaves like series == "*".

────────────────────────────────────
DRAW-SERIES AUTOMATION (EXPLORATORY)
────────────────────────────────────

There are two tables proposed:

1) draw_series (authoritative)
2) draw_series_scanned (staging)

Scan submissions may:
- Accumulate
- Reach consensus threshold
- Promote to confirmed
- Trigger alerts if inconsistent

Manual entry by Anoop exists and is authoritative.

Automation is experimental.
Manual override always wins.
Thresholds not finalized.
System is in exploration phase.

────────────────────────────────────
CURRENT PHILOSOPHY
────────────────────────────────────

- Do not over-engineer.
- Manual entry (once per day) is acceptable.
- Automation should prove itself before replacing manual.
- isBook is confirmed and structural.
- "*" is a practical wildcard for all series.
- Nothing beyond this block is assumed final.
