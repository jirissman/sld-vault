# Sealed Boxes are not owned

A **Box** (an unopened **Edition**) is held and valued, but its contents don't count as owned: they don't make a **Drop** **Complete**, don't appear on the **Showcase**, and stay in **Cost to Complete**. Only opened **Singles** are owned. Counting sealed contents would double-count value (the **Box**'s price and its **Cards**' prices), and a **Box**'s **Random Bonus Card** or **Chase Card** is unknown until it's opened, so the **Box**'s **Cost Basis** can't be split across its **Cards** without an expected-value model. The owner plans to hold sealed product, not open it.

## Considered Options

- **Sealed contents count as owned (the old spreadsheet's approach).** Dropped because of the double-counting and the unknown bonus described above.
- **Expected value of opening each Box.** A possible post-v1 feature, not a basis for ownership.

## Consequences

- A **Box** has its own **Cost Basis** and **Market Value**, which needs a sealed price source (Scryfall has none).
- A missing **Card** that sits inside a held **Box** gets a private "in sealed" marker.
- Opening is manual in v1: delete the **Box**, then add the **Singles** that came out.
