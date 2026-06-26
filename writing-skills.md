**Gaurav Arora** · Writing Skills

## 1. An unconventional route in my career

The most unconventional route I've taken was choosing to build an in-house wallet at Ajio when buying one was the safer, faster, and more obviously defensible decision.

When the project landed on my desk, the easy path was a SaaS wallet provider — six-week integration, predictable cost, no maintenance burden. I argued for build, and I argued unsuccessfully at first. The pushback was reasonable: "wallets aren't our core competency, and we'll spend a year solving problems someone else has already solved."

What changed the room was the framing. I stopped arguing engineering elegance and started arguing unit economics. At our transaction volume, MDR fees to external wallets compounded to a number that paid back a build in eleven months. After that, every transaction was margin. I also pointed out that "buy" wasn't really buy — RBI's payment aggregator guidelines meant we'd carry similar compliance overhead either way. The buy decision was hiding work, not avoiding it.

We built. It took five months, hit 67% adoption among repeat customers within ninety days, and delivered a 72% reduction in payment-tier MDR cost. The wallet became a strategic asset — a place to push refunds instantly, run promotions, and underwrite credit experiments.

The lesson I took from this: unconventional decisions aren't won on conviction. They're won on translating engineering judgment into the financial vocabulary the rest of the business uses. I had the right instinct from week one; what I lacked initially was the ability to *defend* it on terms my stakeholders could evaluate. That gap — between technical right and organizational persuasive — is one I've worked on deliberately ever since.

---

## 2. Intense, relentless focus on a task that helped me grow

The first time I contributed a feature to `python-docx` is the work I think of when I'm asked about deep focus.

I'd been using the library at work and ran into a use case it didn't support — multi-column layouts inside a Word document. The library's maintainers had marked it "not currently planned," and the underlying OOXML spec for column layouts is, to put it charitably, baroque. I decided to build it anyway.

What that decision cost me was about three months of evenings and weekends. I read the OOXML specification — the relevant chapters are roughly four hundred pages of XML schema definitions written in a style that assumes you already know what each field does. I built minimum reproducible Word documents in Microsoft Word, unzipped the .docx files, and diffed the XML to reverse-engineer what each setting actually emitted. I wrote prototypes, threw them away, wrote them again. I learned more about Python's XML handling, namespace management, and Word's internal model in those three months than in any course I'd taken.

The pull request was eventually merged. The feature became a documented part of the library and is still in use today.

The thing it taught me wasn't technical — it was about my own tolerance for ambiguity. Most of those weekends I had no idea whether the approach I was pursuing would even work. I'd hit a wall, sleep on it, and come back with a slightly different angle. The skill I developed wasn't OOXML; it was the muscle of staying productive in a problem space where there's no Stack Overflow answer, no senior engineer to ask, no clear endpoint until you've actually reached it.

---

## 3. Joining a new team with significant context to absorb quickly

When I joined Ajio's payments team in 2021, I walked into five live services, fifteen ongoing initiatives, and a payment platform processing crores in daily volume that I was expected to be productive on within weeks. The team had institutional memory I didn't have, vendors I'd never worked with, and a regulatory landscape (RBI mandates, PCI-DSS, multiple payment aggregators) I knew only superficially.

I approached it in three deliberate phases.

**The first two weeks I read more than I wrote.** I traced every payment flow on a whiteboard, end to end — user click to settlement. I sat in on incident reviews even when I had nothing to contribute. I built a personal glossary of terms (every domain has its own dialect) and asked the same question to three different engineers to triangulate where consensus existed and where it didn't. I deliberately resisted offering opinions in this window; senior engineers who walk in opinionated lose credibility fast.

**Weeks three to six I picked one small, well-bounded problem and shipped it.** A logging utility that masked sensitive card data. Low-risk, high-visibility, useful immediately to multiple teams. Shipping something — anything — is what shifts you from "the new guy" to "a team member."

**From week six onward I started forming judgments and challenging things.** By then I had earned the right to push back on a design or propose an alternative, because I'd demonstrated I understood the constraints before trying to change them.

The framework I now use: *listen, ship something small, then start leading*. In that order. Reversing it is how new senior hires fail in their first ninety days.