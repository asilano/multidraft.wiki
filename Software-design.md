The below may have been somewhat superseded by the discovery that OpenShift provides persistent data storage for its apps - a generous 1GB, although that does include the repo, app and database. Therefore, we shouldn't need to pay for S3 storage.

The design notes are probably still good design, though.
----
(At a lower level, what will the various bits of software do?)

First off, what technology are we looking at using? The obvious would be:
* Rails v3.x
* Ruby 1.9
* probably using jQuery and SCSS
* potentially using Compass
* hosted on heroku cedar

Why? We're both familiar with it to some extent. Why not Rails 4, the new shiny? Or Ruby 2, the new shiny? Well, for one - I'm pretty much stuck with Windows, which means RailsInstaller is by far the easiest way to get set up; and that only has 3.x and 1.9 at the moment. --CH

> I'm certainly happy with all that. I'd also be developing from Windows for the most part, and I prefer simpler setups to less-simple ones, so sticking with what's supported by RailsInstaller is fine by me. --AC

### Card sets
Card sets which are fixed (e.g. real Magic sets; Agricola sets; 7 Wonders) could be stored as part of the codebase (although, obviously, it'd take a bit of space to store all of Magic's 13,000 and counting cards).

> The "and counting" is relevant. It's not just a consideration of space, but also maintenance overhead, for the 5-6 times per year when new cardsets are released. --AC
> > A valid point. That means that, should we wish to support real-Magic drafting, we would need some site that let us hit it for the cards in a set; and for images. I say "should we wish to" because it's not a forgone conclusion - we potentially risk being CeaseAndDesisted if Wizards notice, so we might just want to steer clear. --CH

Card sets which are *not* fixed - primarily Multiverse sets, which can be edited on Multiverse while a Multidraft is taking place (but also any sets created on the fly, if we allow users to fully specify the card set at draft creation) - will need to be stored somewhere for (at least) the duration of the draft. 

Heroku does not allow you to save files to its filesystem. Options therefore include
* in database
* somewhere else, maybe an Amazon S3 account *(I believe this is the recommended practice for uploaded files)*
  * Although one wonders quite how much space would be needed... Though, so long as it's under 5GB, 20k GETs and 2k PUTs per month it's [free for a year](http://aws.amazon.com/s3/#pricing) and may be [too cheap to bill](http://www.roughtype.com/?p=924) thereafter.--CH

We should also consider whether non-fixed cardsets should be stored for subsequent use (possibly for a limited time). Options here include
* Automatically store all non-fixed cardsets for future use
* Offer the draft creator the option to store the cardset for everyone/himself only
* Allow users to notify us, the developers, with sets they think should be made permanent
* None of the above - non-fixed sets are always ephemeral

### Card Sets - proposal

Here is CH's current thinking on how storage of card-sets should be handled. It is based on the following facts:

1. Space on Amazon S3, at the scope of "some plain text per draftable set", is cheap; 1 cent per GB.
2. PUT requests to Amazon S3 are pretty cheap; 1 cent per 2000 PUTs.
3. GET Requests to Amazon S3 are very cheap; < 1 cent per 20,000 GETs. But requesting repeatedly through a draft can add up - at one 8-man Magic draft per day, you're looking at ~140,000 GETs per month (8 players * 3 packs * 14 cards * 14 picks)
4. Free database space on heroku is limited, but not tiny; 10,000 rows. A single Magic draft needs only 336 for the cards in boosters.
5. [mtgjson.com](mtgjson.com) and [mtgimage.com](mtgimage.com) exist (and are explicitly freely web-requestable).

So, based on that:

* There shall be a model `Set`, whose rows contain those sets Multidraft has drafted before, and therefore knows about. Each set shall point to a JSON file containing its cards - on mtgjson.com for real Magic sets; as a fixed file under Rails for fixed sets like Agricola; on Amazon S3 for others.
  * A Multiverse `Set` shall be given by its name/multiverse ID **and** its last-modified timestamp.
* There shall be two models, `CardTemplate` and `CardInstance`. The former shall be a _description_ of the card, where the latter shall be a _specific copy_ of the card in a draft somewhere. That is, the former has the card's rules etc, but isn't "physical"; the latter is "physically" involved in a draft, and tells you which `CardTemplate` says what the card looks like.
* `Set` shall be pre-populated with some recent Magic sets (not all, that would eat a lot of rows. Instead, we provide the intelligence to interpret "Magic set with code ONS").
* When a draft is created, its set shall be added to `Set`s if it is not there already. We then pull the linked JSON, and build `CardTemplate`s for each card in the set. (Obviously, for Multiverse sets etc. the JSON shall be constructed or requested, used, and stored on S3)
* `CardTemplate`s get destroyed sometime after they stop being in use for a draft. Probably not _immediately_ after, to a) allow several consecutive drafts without repolling; and b) prevent a malicious user racking up a huge S3 bill by creating and destroying drafts on a script.
* `Set`s do _not_ get destroyed rapidly, to save us repeatedly pushing the same set to S3. They can probably be aged after a somewhat longer time.

As a minor adjunct to all this; we get 1 year free of S3, so we probably want to sign up for it as late as possible in the process. We get everything else working first, _and then_ add S3 persistence.