(What models, with what fields, do we need? What controllers? What views?)
(Potentially also, what "user stories"; although that may want another page, or nothing at all)

### Models

    class User < AR::Base
      # Fields: username
      #         email
      #         admin
      #         <fields needed for auth; OpenID/Devise or whatever>
      has_many :drafters
      has_one :settings  # Includes draft prefs as a nested model, if any exist
    end

    class Drafter < AR::Base
      belongs_to :user
      belongs_to :draft
      has_many :cards  # Picks already made. 
                       # Could be HM :picks if we want to preserve history;
                       # or we could rely on ordering the Card model
      has_one :preferences  # Optional. I rather like how free-dom inherits
                            # user prefs into per-game prefs; but we may
                            # decide against here. Or there may not be any
                            # draft prefs.
      has_many :unopened_packs, :class => 'Pack'
      has_many :queued_packs, :class => 'Pack'  # Picks the player needs to make

    end

    class Draft < AR::Base
      # Fields: Name
      has_many :drafters
      has_one :parameters  # Holds all the stuff that varies per draft
      # ... incomplete ...
    end
          
***
Below is old.
> (What do we need out of our DB-schema / models?)

> A long time ago, CH put a few initial thoughts up on the potentially-very-useful http://diagrams.seaquail.net. That diagram is now shared with AC (log in with Google, find it from My Diagrams. I assume it collaborates properly).

> It still needs lots of work.

> * Found it. I don't appear to be able to modify it though (it has a big "View Only" wallpaper behind it). --AC
>   * Well, bother. Perhaps not such a great tool here then. Also, indenting on Markdown sucks. --CH