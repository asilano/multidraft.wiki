(What models, with what fields, do we need? What controllers? What views?)
(Potentially also, what "user stories"; although that may want another page, or nothing at all)

### Models

```ruby
## The following models now exist in code
# User - a registered account
class User < AR::Base
  # Fields: name
  #         email
  #         # admin - not currently needed
  #         <fields needed for password auth via Devise>
  has_many :authentications
  # has_many :drafters - not yet implemented
  # has_one :settings  - not yet implemented # Includes draft prefs as a nested model, if any exist
end

# Authentication - an per-user OpenID (or similar) login method
class Authentication < AR::Base
  # Fields: provider # i.e. open_id or facebook
  #         uid
  #         nickname # Human readable description, e.g. LiveJournal
  belongs_to :user
end

# CardSet - a collection of card descriptions from which a draft pack may be formed
class CardSet < AR::Base
  # Fields: name
  #         last_modified       # Relevant for versioning multiverse sets
  #         remote_dictionary   # Boolean - set JSON is accessed by HTTP
  #         dictionary_location # URL or local filename of set JSON
  has_many :card_templates

  # Implements prepare_for_draft, which (if needed) fetches and parses the
  # JSON dictionary into the set's CardTemplates
end

# CardTemplate - The rules text etc. of a card. Not a physical card in a draft.
# There would be exactly 1 CardTemplate for (say) Pharika's Cure; there may be
# 0, 1 or more actual Cards using that template in active drafts.
class CardTemplate < AR::Base
  # Fields: name
  #         rarity
  #         fields # Serialised hash of everything else, e.g. mana_cost, text, image_name
  #                # It _may_ be worth making the field an hstore type in postgres
  belongs_to :card_set
end

## The following models are still to be implemented.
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
                            :conditions => {:opened => false},
                            :order => 'pack_order'
  has_many :queued_packs, :class => 'Pack',
                          :conditions => {:opened => true},
                          :order => 'pick_order'  # Picks the player needs to make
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
                   # always belong to a drafter
end

# Parameters - the variables of a draft, as on wiki page "What varies in a draft?"
# Some of these (or partials of these, as templates) should be permanently in the database.
class Parameters < AR::Base
  belongs_to :draft

  # Fields:  type_name ("Magic Booster", "Multiverse Rochester", "Agricola")
  #          pack_types (serialised Hash of player_id to array-of-packs [at least when drafters differ]
  #                      could be simple array of packs [when all drafters match]
  #                      needs to point somehow to the appropriate S3 location.
  #                      May include collation [as in, "{0.125M 0.875R} 3U 10C" or similar]?)
  #          duplicates (Boolean, when all players have same packs. Whether a card can appear twice
  #          simultaneous_open (Boolean, do all players open a pack at once, or is one pack opened
  #                             and finished before the next one?)
  #          opening_order (when simultaneous_open is false, what's the player order for pack opening)
  #          secret_packs (Boolean, can you only see the pack you're picking from)
  #          passing_order (serialised array of number-of-packs entries; each either :left or :right,
  #                         or an array of (relative) seat numbers)
  #          secret_picks (Boolean. True means only you see your picked cards; and you can pick from
  #                        any waiting pack. False means each pick is shown to all players before the
  #                        next pick can be processed) 

  # simultaneous_open, opening_order and secret_packs /may/ all be effectively the same field
  # The definitions of pack_types, simultaneous_open, passing_order may prove mutually exclusive in 
  # problematic ways, although I think we may be alright. Rochester would be: 
  #   pack_types = ["THS", "THS", "THS"]
  #   simultaneous_open = false
  #   opening_order = [1,2,3,4,5,6,7,8]
  #   passing_order = [1,2,3,4,5,6,7,8,8,7,6,5,4,3]
end

# A pack of cards to be picked from.
class Pack < AR::Base
  belongs_to :drafter  # The player who owns the unopened pack; or is next to pick from the
                       # opened pack.
  belongs_to :draft

  # Fields: set  (needs to point to the appropriate S3 location somehow)
  #         opened (Boolean. True implies the pack belongs to the drafter who is next
  #                 to pick from it)
  #         pack_order (order in which the owning player should open his packs)
  #         pick_order (order in which the owning player should pick from his queued packs)

  has_many :cards
end

# An individual card. May be in a pack, waiting to be picked; or simply belong to a drafter
# who has already picked
class Card < AR::Base
  belongs_to :pack     # when not yet picked
  belongs_to :drafter  # when picked

  # Fields: set  (needs to point to the appropriate S3 location somehow)
  #         identifier  (within the set. Could be a name, or a card-code. Whatever the S3 data
  #                      is keyed off)
  # If we do deck-construction, fields such as "in_deck" get added here
end

```
          
***
Below is old.
> (What do we need out of our DB-schema / models?)

> A long time ago, CH put a few initial thoughts up on the potentially-very-useful http://diagrams.seaquail.net. That diagram is now shared with AC (log in with Google, find it from My Diagrams. I assume it collaborates properly).

> It still needs lots of work.

> * Found it. I don't appear to be able to modify it though (it has a big "View Only" wallpaper behind it). --AC
>   * Well, bother. Perhaps not such a great tool here then. Also, indenting on Markdown sucks. --CH