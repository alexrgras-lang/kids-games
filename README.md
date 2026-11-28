# Kids games

Two small browser games, no build step, no accounts. Progress saves in the browser.

- `/` Sparkle Boutique: adaptive 2nd-grade math (coins, add/subtract, patterns, charts)
- `/words/` Word Quest: weekly spelling list + pre-K sight words; Camila also gets Rescue Math (adaptive, starts at 2nd grade), Luca gets Minecraft Math (pre-K number sense, tap only, numbers to 5 up to 20). Luca's quests run inside a mine: each right answer is a block he smashes for resources, which he spends in a buildable block world (crafting, pickaxe tiers, counting build orders). Camila opens into Pet Rescue Adventure, a handheld-style pixel overworld: every lost animal, locked box and blocked path runs her normal spelling and math jobs until she has earned its hearts. Luca opens into Crystal Quest on the same engine: a cave to explore for eight colored shards and the Great Crystal, with every line of dialog spoken aloud and a block to mine after each right answer

Word Quest progress syncs across computers through Supabase project `kids-games` (mvvjoaluidddzjifxkai). Turn it on in the grown-ups panel; the family code rides in the link as `?sync=CODE`. Schema: `words/sync-setup.sql`.
