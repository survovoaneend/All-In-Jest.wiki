## Contexts
Detailed here is a list of all contexts that are sent to calculate functions by this mod, as well as a unique identifier to use to reference them. As each context is sent to different areas, use the following logic statement to make sure you are calculating in the intended area.
```lua
if context.aij_before_before and context.scoring_name == 'High Card' then -- Triggers before evaluating played hand and check if it would've been 'High Card'
```
---
### Main Scoring Loop
This context is used right before the poker hand is set, mainly used to make changes to said poker hand.
```lua
if context.aij_before_before then 
{ 
    full_hand = G.play.cards,
    scoring_hand = fake_scoring_hand, 
    scoring_name = fake_text, 
    poker_hands = fake_poker_hands,
    aij_before_before = true,
}
```
---
This context is used right before the scores are set, can be used to change or reset total_chips, chips, or mult.
```lua
if context.all_in_jest and context.all_in_jest.before_after then 
{ -- these are outside of all_in_jest so just have context come before ex: 'context.full_hand'
    full_hand = G.play.cards,
    scoring_hand = scoring_hand, 
    scoring_name = text, 
    poker_hands = poker_hands,
    total_chips = math.floor(hand_chips*mult),
    all_in_jest = {
        before_after = true,
    }
}
```
---
This context triggers right before an edition triggers.
```lua
if context.all_in_jest and context.all_in_jest.calculating_edition then 
{
    area = card.area,
    edition = card.edition,  
    other_card = card,
    calculating_edition = true,
}
```
---
This context is used right after cards would have been drawn, this is triggered regardless of weather cards were actually drawn.
```lua
if context.all_in_jest and context.all_in_jest.drew_cards then 
{
    drew_cards = true,
}
```
---
### Other Contexts
This context is triggers whenever a joker with an ability is used.
```lua
if context.all_in_jest and context.all_in_jest.using_ability then 
{
    area = card.from_area,
    card = card,
    using_ability = true,
}
```
---
This context is used whenever a cards suit is changed.
```lua
if context.all_in_jest and context.all_in_jest.suit_changed then 
{
    new_suit = new_suit,
    old_suit = self.base.suit,  
    other_card = self,
    suit_changed = true,
}
```
---
This context triggers right before using a consumable.
```lua
if context.all_in_jest and context.all_in_jest.before_using_consumeable then 
{
    area = area,
    consumeable = self, 
    before_using_consumeable = true,
}
```
---
This context is used whenever a tag is created, can be used to duplicate tags.
```lua
if context.all_in_jest and context.all_in_jest.tag_added then 
{
    tag = _tag, 
    duplicate_tag = _tag.config.jest_tag_duplicate_trigger -- Checks whether the created tag is a duplicate 
    tag_added = true,
}
```
---
This context is triggered whenever the current ante changes.
```lua
if context.all_in_jest and context.all_in_jest.ease_ante then 
{
    mod = mod, -- The amount of antes, usually 1
    ease_ante = true,
}
```
---
This context is triggered whenever money changes.
```lua
if context.jest_money_earned then 
{
    jest_earned_amount = to_big(mod),
    jest_earned_sign = sign, -- Weather it increases or decreases, usually "+" or "-"
    jest_money_earned = true,
}
```
---
This context is triggered whenever a joker is destroyed or sold.
```lua
if context.jest_destroying_or_selling_joker then 
{
    jest_destroyed_joker = self,
    jest_destroying_or_selling_joker = true,
}
```
---
This context is triggered whenever a joker is destroyed and not sold.
```lua
if context.jest_destroying_card then 
{
    jest_destroyed_joker = self,
    jest_destroying_card = true,
}
```
---
This context is used whenever shop starts, usually used for adding stuff or changing initial stuff in shop.
```lua
if context.entering_shop then 
{
    entering_shop = true,
}
```
---
This context is used whenever cashing out.
```lua
if context.cashing_out then 
{
    cashing_out = true,
}
```