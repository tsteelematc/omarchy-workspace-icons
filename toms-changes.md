# Tom's Changes

## Summary

- Empty persistent workspaces keep their numbers in order; occupied workspaces show app icons.
- New empty, non-persistent workspaces trail occupied icon groups.
- App icons are slightly dimmed, with small dots between icons; a thin line sits under multi-icon groups, with the active-workspace dot overlaid.
- Workspace separators were removed. The active number stays in the normal foreground color.
- Workspace occupancy uses Hyprland's live toplevel model, with the helper data as a fallback.

## Prompts

1. `can we mess around here with this plugin, thinking i want numbers if no apps running, if apps then icons, but not both, and a subdued active workspace indicaator, maybe just dots under, or lines, but not red or whatever it is, or do i need to fork, clone, b, b, blah`
2. `active dot not theme accent color, and don't make the number that color rather keep number white, also when super + 1, should go to that workspace even if app there, it seems to create new numbered empty workspace, also lets try getting rid of separators to take up less space, maybe dots between multiple icons in same workspace to "see" that, give it a try and i will look, don't worry about activating, b, b, blah`
3. `hmm, not in my running version`
4. `it is showing for me, just not with your recent changes`
5. `better, can we easily dim the icons somehow, opacity someting on top of everything, and need better way to see combined icons, maybe line across combined on top`
6. `line only when more than one icon in workspace`
7. `can line be higher above icons, but this seems workable`
8. `even higher if possible, right now super + 7 should be new number at end, but gets put before last icon, mathy math must be off by one : - O`
9. `with 1 empty, 7 should be the last one, but it is putting a new workspace named seven, so maybe not accounting for empty worksapces properly`
10. `regression, now 1 3 at end, take a look at revamping logic`
11. `and what if we put thin line below icons, so active dot would show on top of it, in other words, combined line and active workspace drawn together as needed`
12. `can you fork this into tsteelematc and make a commit with, also include an toms-changes.md file with my prompts and a brief brief summary of your changes`
