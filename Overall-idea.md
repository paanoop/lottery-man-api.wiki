📌 Lottery Man – Series & 6-Digit Book Reality Context

Lottery Man handles Kerala State lottery tickets.

TICKET NUMBER STRUCTURE
- Ticket numbers are 6-digit numbers.
- Valid range: 100000–999999.
- Numbering is globally sequential.
- Numbers DO NOT reset like 0001–0025.
- Books are NOT 0001–0025 or 0026–0050 style.

BOOK STRUCTURE
- A book contains exactly 25 consecutive 6-digit numbers.
- Example:
  100000–100024  → Book 1
  100025–100049  → Book 2
- The next book is sequential but may go to a different vendor or district.
- Books are globally sequential, not vendor-specific.

SERIES REALITY
- Series cannot be derived from result data.
- Different draws of the same lottery may have completely different series ranges.
  Example:
    AK-01 → AA–AX
    AK-02 → XI–XZ
- Series availability is known only when tickets reach vendors.
- Series must be provided via API.
- The current workaround (deriving 12 series from 1st prize + consolation results)
  only works after result publication and is insufficient.

NORMAL USER SAVE FLOW
- User selects:
  - Lottery Name
  - Result Date
  - Series (from API list)
  - 6-digit Number

VENDOR BOOK SAVE FLOW
- Vendor scans one ticket.
- If that number is the beginning of a 25-ticket book,
  the app should offer an option to save the full book.
- If enabled:
  - Save from scanned_number
  - Through scanned_number + 24
  - For selected series
  - For selected lottery and result date

CORE CONSTRAINTS
- Series must come from API, not inferred from results.
- Books are 25 consecutive 6-digit numbers.
- No assumption of vendor-based number allocation.
- Must support both single ticket save and bulk book save.
