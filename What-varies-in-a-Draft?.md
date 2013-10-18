CH's plan for MultiDraft is that it should support different types of draft. It should allow you to draft real Magic sets, Multiverse Magic sets, cubes; it should allow you to draft for Agricola; I'd like it to let you play **7 Wonders**, although that obviously needs game logic glued on.

So, what we really need to know is _what are the variables in a draft_?

## Examples
Bolded text differs from draft to draft, and therefore needs to be configurable by the user.

### A Magic booster draft
Each drafter has **3 packs from potentially different Magic sets**.

Each pack consists of **15 cards** from **a given Magic set (plus basic land)**, chosen **non-uniformly according to that set's distribution, with duplication** between packs. 

Each drafter opens the first pack **simultaneously** and **secretly**, picks **1 card** to keep, and passes the remainder to their **left**.

Pick process is repeated until **all 15 cards** have been picked.

Picks are **secret** _(therefore drafters may pick from any pack which has been passed to them without waiting)_.

Pack process is repeated for **pack two, passing right**; then **pack three, passing left**.
 
### A Magic cube draft
Each drafter has **3 packs**.

Each pack consists of **15 cards** from **a fixed list**, chosen **uniformly without duplication** between packs.

Otherwise, same as a booster draft.

### A Magic Rochester draft

Each drafter has **3 packs** as per other Magic drafts.

**One drafter at a time** opens their first pack **openly** (i.e. **sequentially, not simultaneously**).  That player picks **1 card** to keep, and passes the remainder to the **next player in order 123456788765432**.

Pick process is repeated until **all 15 cards** have been picked.

Picks are **public and reviewable**.

Pack process is repeated for **each of the next 3*NUMPLAYERS packs, with the next player in sequence being the opener and the player to their right being the wheel**.
 

### 7 Wonders
_Additional rules apply! These represent just the taking of cards out of packs._

**Minimum 3 drafters** _(rules change with 2)_

Each drafter has **3 packs in a specified order, drawn from potentially different sets**.

Each pack consists of **7 cards** from **a fixed list** _(varying with number of players)_, chosen **uniformly without duplication** between packs _(the list should be exhausted by the picking)_

Each drafter opens the first pack **simultaneously** and **secretly**, picks **1 card** to keep, and passes the remainder to their **left**

Pick process is repeated until **6 cards** have been picked. _The 7th is discarded_

Picks are **open** _(once each drafter has picked, the picks are revealed. A drafter may not pick from a waiting pack until this has happened)_.

Pack process is repeated for **pack two, passing right**; then **pack three, passing left**.

### Agricola setup

Each drafter has **2 packs: 1 of Occupations and 1 of Minor Improvements**.

Each pack consists of **7 cards** from **one or more given Agricola decks shuffled together**, chosen **uniformly without duplication** between packs.

Each drafter opens the first pack **simultaneously** and **secretly**, picks **1 card** to keep, and passes the remainder to their **left**.

Pick process is repeated until **all 7 cards** have been picked.

Picks are **secret** _(therefore drafters may pick from any pack which has been passed to them without waiting)_.

Pack process is repeated for **pack two, passing right**.
 