# Diff review reference

Contents: [Severity](#severity) · [Fowler smells](#fowler-smells)

## Severity

One scale for the whole team (same words as Midorima's findings), plus `nit` for review-only remarks.

| Severity | When |
|---|---|
| `blocker` | Data loss or corruption, another tenant's data visible, money wrong, a main flow unusable, a security hole · review: a same-pattern place of a fix left unfixed |
| `major` | An AC not met or met wrongly; a side effect wrong (mail, session, counter) · review: a documented rule broken (Standards) |
| `minor` | An AC met with a workaround; cosmetic or copy issues · review: a documented rule bent where its intent still holds |
| `nit` | A Fowler smell, naming, or anything without evidence (`not proven`); never blocks |

## Fowler smells

From *Refactoring* ch. 3, as carried by `code-review` (mattpocock/skills). Each is a judgement call (`nit`), suppressed when a documented rule endorses the pattern; skip what lint already enforces. Format: what it is → fix.

- **Mysterious Name**: a name that does not say what it does or holds → rename; no honest name means the design is murky.
- **Duplicated Code**: the same logic shape in more than one hunk or file → extract it, call it from both.
- **Feature Envy**: a function reaching into another object's data more than its own → move it to that data.
- **Data Clumps**: the same few fields or params travelling together → one object for them.
- **Primitive Obsession**: a string or number standing in for a domain concept → a small named type or constant set.
- **Repeated Switches**: the same `switch`/`if` cascade on the same value in several places → one map both share.
- **Shotgun Surgery**: one logical change forcing scattered edits → gather what changes together.
- **Divergent Change**: one file edited for unrelated reasons → split by reason to change.
- **Speculative Generality**: options, hooks or abstraction the spec does not need → inline it back.
- **Message Chains**: long `a.b().c().d()` walks → one method on the first object.
- **Middle Man**: a function that only delegates → call the real target.
- **Refused Bequest**: an implementer ignoring most of what it inherits → composition instead.
