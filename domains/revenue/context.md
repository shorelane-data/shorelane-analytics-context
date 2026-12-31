# Revenue — Context

<!-- status: draft — simulated-analyst answers; not human-confirmed. -->

Shorelane has no single "revenue". Four teams each watch a different measure —
Finance recognized revenue (GAAP, the official number), Marketing GMV, Operations
net revenue, FP&A billed revenue — and collected cash is a fifth. The same question
has different correct answers depending on who asks; `company/terms.yaml` holds the
rule for which measure the word means. The measures differ in what
they count (full ticket vs Shorelane's take), when they count it (order,
recognition, invoice or collection date), and how refunds enter.

Subscriptions dominate gross dollars and are billed a year up front but
recognized monthly, which is why billed, recognized and collected diverge most
around subscription-heavy periods. `fct_revenue` is deliberately dimensionless:
it answers "how much, under which measure" and nothing else; any slice goes
through the originating order.
