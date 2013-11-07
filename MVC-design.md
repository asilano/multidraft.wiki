(What models, with what fields, do we need? What controllers? What views?)
(Potentially also, what "user stories"; although that may want another page, or nothing at all)

### Models

```ruby
# User - a registered account
class User < AR::Base
  # Fields: username
  #         email
  #         admin
  #         <fields needed for auth; OpenID/Devise or whatever>
  #         - the existence of the devise_openid_authenticatable gem is probably useful
  has_many :drafters
  has_one :settings  # Includes draft prefs as a nested model, if any exist
end

# Drafter - a participant in a draft
class Drafter < AR::Base
  belongs_to :user
  belongs_to :draft

  # Fields: seat

  has_many :cards  # Picks already made. 
                   # Could be HM :picks if we want to preserve history;
                   # or we could rely on ordering the Card model
  has_one :preferences  # Optional. I rather like how free-dom inherits
                        # user prefs into per-game prefs; but we may
                        # decide against here. Or there may not be any
                        # draft prefs.
  has_many :unopened_packs, :class => 'Pack',
                            :conditions => {:opened => false}
  has_many :queued_packs, :class => 'Pack',
                          :conditions => {:opened => true}  # Picks the player needs to make
  # The above two could be a single has_many :packs, with a scope; but I think I prefer
  # making them two different associations
end

# Draft - oversight of everything related to one draft;
#   owns the drafters, their packs and cards (possibly),
#   and governs the draft's parameters
class Draft < AR::Base
  # Fields: Name
  #         State (waiting, running, deck-building, ended)
  has_many :drafters
  has_one :parameters  # Holds all the stuff that varies per draft
  has_many :packs
  has_many :cards  # Packs and Cards may not be needed, as both should
                   # always belong to a player
end

# Parameters - the variables of a draft, as on wiki page "What varies in a draft?"
class Parameters < AR::Base
  belongs_to :draft

  # Fields:  type_name ("Magic Booster", "Arcunda Rochester", "Agricola")
  #          pack_types (serialised Hash of player_id to array-of-packs [at least when drafters differ]
  #                      could be simple array of packs [when all drafters match]
  #                      needs to point somehow to the appropriate S3 location)

  # ...incomplete...
end

class Pack < AR::Base
end

class Card < AR::Base
end
```
          
***
Below is old.
> (What do we need out of our DB-schema / models?)

> A long time ago, CH put a few initial thoughts up on the potentially-very-useful http://diagrams.seaquail.net. That diagram is now shared with AC (log in with Google, find it from My Diagrams. I assume it collaborates properly).

> It still needs lots of work.

> * Found it. I don't appear to be able to modify it though (it has a big "View Only" wallpaper behind it). --AC
>   * Well, bother. Perhaps not such a great tool here then. Also, indenting on Markdown sucks. --CH