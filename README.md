# loot-maxing

Bash script that drops random loot with ARPG-style names and rarity colors. Bash practice project.

## Run

```bash
./new-loot 10
```

The number is how many items to drop. Needs bash 4+ (Linux or WSL).

## Rarity

| Rarity | Rule |
| --- | --- |
| Common | no mods |
| Uncommon | at least one mod |
| Magic | prefix + both suffixes |
| Rare | both suffixes of the same element |
| Epic | all three mods of the same element |
