This plugin is using PlaceholderAPI to communicate to other plugins.

## Getting the Name of a position
```yaml
%leaderboard_<leaderboard name>_name_<position #>%
```

## Getting the Value of a position
```yaml
%leaderboard_<leaderboard name>_value_<position #>%
```

## Getting your position
```yaml
%leaderboard_<leaderboard name>_position_self%
```

## Getting your value
```yaml
%leaderboard_<leaderboard name>_value_self%
```

# Example
```yml
  lines:
  - "&a&lBlocks Broken"
  - "{fast}&b&l#1 &7%leaderboard_blocks-broken_name_1%: &f%leaderboard_blocks-broken_value_1%"
  - "{fast}&b&l#2 &7%leaderboard_blocks-broken_name_2%: &f%leaderboard_blocks-broken_value_2%"
  - "{fast}&b&l#3 &7%leaderboard_blocks-broken_name_3%: &f%leaderboard_blocks-broken_value_3%"
  - "{fast}&b&l#3 &7%leaderboard_blocks-broken_name_4%: &f%leaderboard_blocks-broken_value_4%"
  - "{fast}&b&l#3 &7%leaderboard_blocks-broken_name_5%: &f%leaderboard_blocks-broken_value_5%"
  - "{fast}&b&l#3 &7%leaderboard_blocks-broken_name_6%: &f%leaderboard_blocks-broken_value_6%"
  - "{fast}&b&l#3 &7%leaderboard_blocks-broken_name_7%: &f%leaderboard_blocks-broken_value_7%"
  - "{fast}&b&l#3 &7%leaderboard_blocks-broken_name_8%: &f%leaderboard_blocks-broken_value_8%"
  - "{fast}&b&l#3 &7%leaderboard_blocks-broken_name_9%: &f%leaderboard_blocks-broken_value_9%"
  - "{fast}&b&l#3 &7%leaderboard_blocks-broken_name_10%: &f%leaderboard_blocks-broken_value_10%"
  - ''
  - '{fast}&b&lYOUR POSITION: &7#%leaderboard_blocks-broken_position_self% (&f%leaderboard_blocks-broken_value_self%&7)'
```