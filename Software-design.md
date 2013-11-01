(At a lower level, what will the various bits of software do?)

First off, what technology are we looking at using? The obvious would be:
* Rails v3.x
* Ruby 1.9
* probably using jQuery and SCSS
* potentially using Compass
* hosted on heroku cedar

Why? We're both familiar with it to some extent. Why not Rails 4, the new shiny? Or Ruby 2, the new shiny? Well, for one - I'm pretty much stuck with Windows, which means RailsInstaller is by far the easiest way to get set up; and that only has 3.x and 1.9 at the moment. --CH

I'm certainly happy with all that. I'd also be developing from Windows for the most part, and I prefer simpler setups to less-simple ones, so sticking with what's supported by RailsInstaller is fine by me. --AC

### Card sets
Card sets which are fixed (e.g. real Magic sets; Agricola sets; 7 Wonders) could be stored as part of the codebase (although, obviously, it'd take a bit of space to store all of Magic's 13,000 and counting cards).
:The "and counting" is relevant. It's not just a consideration of space, but also maintenance overhead, for the 5-6 times per year when new cardsets are released. --AC

Card sets which are *not* fixed - primarily Multiverse sets, which can be edited on Multiverse while a Multidraft is taking place (but also any sets created on the fly, if we allow users to fully specify the card set at draft creation) - will need to be stored somewhere for (at least) the duration of the draft. 

Heroku does not allow you to save files to its filesystem. Options therefore include
* in database
* somewhere else, maybe an Amazon S3 account *(I believe this is the recommended practice for uploaded files)*

We should also consider whether non-fixed cardsets should be stored for subsequent use (possibly for a limited time). Options here include
* Automatically store all non-fixed cardsets for future use
* Offer the draft creator the option to store the cardset for everyone/himself only
* Allow users to notify us, the developers, with sets they think should be made permanent
* None of the above - non-fixed sets are always ephemeral

:A potentially relevant consideration is what to show as card images. Multiverse currently supports requests in the form http://multiverse.heroku.com/cards/2278/mockup which are designed for rendering in popup tooltip divs (which is where my AJAX requests for mouseover on intra-Multiverse links go). However, that assumes you have Multiverse's CSS already applying on the current page. And of course this will retrieve the latest version of the card, which may have changed since the draft began. This might be desirable for early playtests (cf MaRo "I redesigned him while the ability was on the stack"), but probably isn't in general. 
:An alternative would be, at draft creation time, I could instead render images of all the cards in the set, using something like [CutyCapt](http://cutycapt.sourceforge.net/) or [WKHTMLtoPDF](https://code.google.com/p/wkhtmltopdf/). These will then be produced as PDF or PNG images and so fall into the "where to store files" considerations above. --AlexChurchill