📌 Lottery Man – Active System Context (Living Primer)

Lottery Man is an industrial-grade, vendor-oriented Kerala State lottery management system.
It is not a hobby project and not a theoretical design discussion.

SYSTEM MATURITY
- Production API deployed (multiple environments).
- Health endpoints implemented.
- Versioning logic exists.
- Mobile app with bootstrap logic.
- Real vendor workflow modeled.
- Bulk ticket operations supported.
- Architecture already implemented; avoid beginner-level redesign suggestions.

CORE DOMAIN REALITY

DRAW
- Each draw belongs to a named lottery (e.g., AK-02).
- Draw is identified by lottery_name + result_date.

TICKET STRUCTURE
- Unique identity:
  lottery_name + result_date + series + 6-digit number.
- Ticket numbers range: 100000–999999.
- Numbers are globally sequential.
- They do NOT reset like 0001–0025.

BOOK STRUCTURE
- A book = 25 consecutive 6-digit numbers.
- Example:
  100000–100024
  100025–100049
- Books are globally sequential.
- Next book may go to a different vendor/district.
- No vendor-based numbering assumptions.

SERIES REALITY
- Series varies per draw.
- Cannot be derived from result data.
- Must come from API / distribution data.
- Current workaround based on published results is known and temporary.
- Series list is required when saving tickets.

USER FLOWS

Normal User:
- Saves individual ticket.
- Must select valid series from API.

Vendor:
- Saves in bulk (book logic).
- May scan first ticket and save 25 tickets in one operation.
- Workflow optimized for real shop conditions.

SYSTEM PRINCIPLES
- Fast verification is primary.
- Deterministic prize checking.
- Suitable for chaotic shop environments.
- Avoid theoretical redesign unless explicitly requested.
- Assume most foundational architecture is already implemented.

When responding:
- Ask before redesigning architecture.
- Operate at system-evolution level, not prototype level.
