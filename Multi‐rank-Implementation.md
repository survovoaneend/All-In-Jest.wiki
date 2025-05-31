A small guide to those attempting to implement Multi-ranks into their mods
> Note: these do not currently affect cards called by is_face

## Patcher:  
You will want to add these to a lovely patch  
I recommend not editing or changing these directly  

<details>
<summary>Click to show patch code</summary>

<pre><code class="language-lua">[[patches]]
[patches.pattern]
target = "main.lua"
pattern = "if (love.system.getOS() == 'OS X' ) and (jit.arch == 'arm64' or jit.arch == 'arm') then jit.off() end"
position = "before"
match_indent = true
payload = '''
-- __NFS_READ_MULTI_RANK_PATCHED__
local function patch_text(txt)
    txt = txt:gsub(
        "([%w_.#]+):get_id%(%s*%)%s*%%%s*([%w_.%(%)#]+)%s*==%s*([%w_.%(%)#]+)",
        "ids_op(%1, \"mod\", %2, %3)"
    )

    for _, op in ipairs({">=", "<=", "~=", "==", ">", "<"}) do
        local esc = op:gsub("([%^%$%(%)%%%.%[%]%*%+%-%?])", "%%%1")

        txt = txt:gsub(
            "([%w_.#]+):get_id%(%s*%)%s*" .. esc .. "%s*([%w_.#]+):get_id%(%s*%)",
            "ids_op(%1, \"" .. op .. "\", %2:get_id())"
        )

        txt = txt:gsub(
            "([%w_.#]+):get_id%(%s*%)%s*" .. esc .. "%s*([%w_.#]+)",
            "ids_op(%1, \"" .. op .. "\", %2)"
        )
    end

    -- separate for brackets
    txt = txt:gsub(
        "([%w_.#]+%b[]):get_id%(%s*%)%s*%%%s*([%w_.%(%)]+)%s*==%s*([%w_.%(%)]+)",
        "ids_op(%1, \"mod\", %2, %3)"
    )

    for _, op in ipairs({">=", "<=", "~=", "==", ">", "<"}) do
        local esc = op:gsub("([%^%$%(%)%%%.%[%]%*%+%-%?])", "%%%1")

        txt = txt:gsub(
            "([%w_.#]+%b[]):get_id%(%s*%)%s*" .. esc .. "%s*([%w_.#]+%b[]):get_id%(%s*%)",
            "ids_op(%1, \"" .. op .. "\", %2:get_id())"
        )

        txt = txt:gsub(
            "([%w_.#]+%b[]):get_id%(%s*%)%s*" .. esc .. "%s*([%w_.%(%)]+)",
            "ids_op(%1, \"" .. op .. "\", %2)"
        )
    end

    return txt
end

local orig = package.searchers or package.loaders
table.insert(orig, 1, function(modname)
    local path = modname:gsub("%.", "/")..".lua"
    if path:lower():match("misc_functions%.lua") then
        return "\n\t[patched loader skipped: misc functions]"
    end
    if not love.filesystem.getInfo(path) then
        return "\n\t[patched loader skipped]"
    end
    local ok, txt = pcall(love.filesystem.read, path)
    if not ok or not txt then
        return "\n\t[patched loader skipped]"
    end
    local fixed, err = load(patch_text(txt), path)
    if not fixed then error(err) end
    return fixed
end)

[[patches]]
[patches.pattern]
target = '=[SMODS _ "src/loader.lua"]'
pattern = "SMODS.Mods = {}"
position = "before"
payload = '''
-- __NFS_READ_MULTI_RANK_PATCHED__
local function patch_text(txt)
    txt = txt:gsub(
        "([%w_.#]+):get_id%(%s*%)%s*%%%s*([%w_.%(%)#]+)%s*==%s*([%w_.%(%)#]+)",
        "ids_op(%1, \"mod\", %2, %3)"
    )

    for _, op in ipairs({">=", "<=", "~=", "==", ">", "<"}) do
        local esc = op:gsub("([%^%$%(%)%%%.%[%]%*%+%-%?])", "%%%1")

        txt = txt:gsub(
            "([%w_.#]+):get_id%(%s*%)%s*" .. esc .. "%s*([%w_.#]+):get_id%(%s*%)",
            "ids_op(%1, \"" .. op .. "\", %2:get_id())"
        )

        txt = txt:gsub(
            "([%w_.#]+):get_id%(%s*%)%s*" .. esc .. "%s*([%w_.#]+)",
            "ids_op(%1, \"" .. op .. "\", %2)"
        )
    end

    -- separate for brackets
    txt = txt:gsub(
        "([%w_.#]+%b[]):get_id%(%s*%)%s*%%%s*([%w_.%(%)]+)%s*==%s*([%w_.%(%)]+)",
        "ids_op(%1, \"mod\", %2, %3)"
    )

    for _, op in ipairs({">=", "<=", "~=", "==", ">", "<"}) do
        local esc = op:gsub("([%^%$%(%)%%%.%[%]%*%+%-%?])", "%%%1")

        txt = txt:gsub(
            "([%w_.#]+%b[]):get_id%(%s*%)%s*" .. esc .. "%s*([%w_.#]+%b[]):get_id%(%s*%)",
            "ids_op(%1, \"" .. op .. "\", %2:get_id())"
        )

        txt = txt:gsub(
            "([%w_.#]+%b[]):get_id%(%s*%)%s*" .. esc .. "%s*([%w_.%(%)]+)",
            "ids_op(%1, \"" .. op .. "\", %2)"
        )
    end

    -- insert other_patch_text additions here

    return txt
end

local real_read = NFS.read
NFS.read = function(path)
    local content = real_read(path)
    if not content or not path:match("%.lua$") then return content end
    return patch_text(content)
end
'''
match_indent = true

[[patches]]
[patches.pattern]
target = '=[SMODS _ "src/loader.lua"]'
pattern = "SMODS.get_optional_features()"
position = "after"
payload = '''
NFS.read = real_read
'''
match_indent = true 
'''
</code></pre>
</details>

***

## Function:
This is required for changing the ranks themselves
```lua
local ids_op_ref = ids_op
function ids_op(card, op, b, c)
  local id = card:get_id() 
  local other_results = false
  if ids_op_ref ~= nil then
    other_results = ids_op_ref(card, op, b, c) 
  end

  local function alias(x)
    return x
  end

  if other_results == true then
    return true
  end

  if op == "mod" then
    return (id % b) == c
  end

  if op == "==" then
    local lhs = alias(id)
    local rhs = alias(b) 
    return lhs == rhs
  end
  if op == "~=" then
    local lhs = alias(id)
    local rhs = alias(b) 
    return lhs ~= rhs
  end

  if op == ">=" then return id >= b end
  if op == "<=" then return id <= b end
  if op == ">" then return id > b end
  if op == "<" then return id < b end

  error("ids_op: unsupported op " .. tostring(op))
end
```
`Card` is self explanatory, `id` is the cards current id, and `b` is the other number that card's id is being compared to.

## Calculations
The alias function is where you will do the calculations to change the rank
```lua
local function alias(x)
  return x
end
```
You will want to check `id == b` for the card to include its own rank in calculations.    

You can check for multiple values by doing something like this `({[11]=true, [12]=true, [13]=true, [14]=true})[b]` which compares to see if `b` is any of the provided values.    

You can also check for anything that the card may have like Enhancements, Abilities, and Suits.

You may notice that i tend to `return 11` in certain cases below, this is because if i do so `id` and the comparing value `b` will be the same.
### Examples:
```lua
local function alias(x)
  local has_invis, has_doc, has_pygm, has_furb = false, false, false, false

  if G.jokers and G.jokers.cards then
    for _, j in ipairs(G.jokers.cards) do
      local k = j.config and not j.debuff and j.config.center_key
      if k == "j_aij_invisible_man" then has_invis = true end
      if k == "j_aij_doctors_note" then has_doc = true end
      if k == "j_aij_pygmalion" then has_pygm = true end
      if k == "j_aij_furbo_e_stupido" then has_furb = true end
    end
  end

  if has_invis and (({[11]=true, [12]=true, [13]=true, [id]=true})[b] and card:is_face()) then -- Face cards count as 11-13 ranks
    return 11
  end

  if has_doc and card:is_suit("Hearts") and not ({[11]=true, [12]=true, [13]=true, [14]=true})[b] then -- Counts as any heart non-face ranks
    return 11
  end

  if has_pygm and ({[12]=true})[b] and SMODS.has_enhancement(card, 'm_stone') and not card.debuff then -- Stone cards count as rank 12
    return 11
  end

  if has_furb then
      if SMODS.has_enhancement(card, 'm_aij_dyscalcular') and not card.debuff then
          if id == b or not ({[12]=true, [13]=true})[b] then
              return 11
          end
      end
  elseif SMODS.has_enhancement(card, 'm_aij_dyscalcular') and not card.debuff then -- Counts as any non-face ranks and non-ace
      if id == b or not ({[11]=true, [12]=true, [13]=true, [14]=true})[b] then 
          return 11
      end
  end


  if card.ability.jest_all_rank and not card.debuff then -- Counts as any rank
    return 11
  end

  return x
end
```


