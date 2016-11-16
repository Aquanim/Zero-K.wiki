# Zero-K Sea Fork

## Sonar

* All units produced by the Ship, Amphibious and Hovercraft factories have sonar equal to their vision range. (If you find one where that isn't the case, it's a bug. I will certainly have missed _something_.)
* Urchin and Ultimatum also have sonar equal to their vision range.
* Vulture has sonar equal to its jamming radius (700).
* Commanders have 300 sonar and 500 sight range. This is likely to get fixed for consistency's sake later.
* Other units and structures do not (or should not) have sonar. Notably this includes Gauss, Aspis and Eraser.
* Sonar Station has been owled and will later be removed.

In principle, being underwater is a lot like radar jamming, except that you are also invisible to non-Urchin structures and most fliers.

## Ship Factory

Ship Factory has been substantially reworked. I've also taken the opportunity to remove a lot of conflicts with TA unit names (though some renames are just for consistency with reroles).

### Constructor
Mariner is mostly unchanged.

### Scout
Skeeter is renamed to Cutter. Otherwise it is mostly unchanged. However, the rest of sea has changed around it and Skeeter is potentially quite good now.

### Raider
Hunter is now a torpedo-boat raider; it is much cheaper, smaller and faster, but is individually weaker in combat and no longer has area-of-effect.

Typhoon is renamed to Corsair; it is a little cheaper and faster, and armed with shotguns instead of machineguns. However its toughness has been reduced.

### Submarine
Snake is renamed to Seawolf; it fills the same role as before, with a few numbers tweaks.

Serpent has been removed.

### Skirmisher
Enforcer is renamed to Siren; its weight has been _significantly_ reduced, and it now functions more like a standard skirmisher. It fires weak guided missiles from long range (in particular it outranges Urchin, Scalpel, Defender and Stinger).

### Riot / Assault
Warden (a new unit based on the Daimyo model) has a sonic gun with some area-of-effect which is effective against lighter-weight surface and underwater targets. It also has a mini-Impaler missile for attacking statics. It is quite slow.

### Artillery
Crusader is renamed to Cavalier; it is more expensive, more resilient, has slightly improved range and fires a little more often. It no longer has a depth charge sidearm (although it still appears on the model for now).

### Anti-Air
Shredder is renamed to Zephyr but otherwise mostly unchanged.

### Transport
Surfboard is mostly unchanged (for now).

## Other Unit Changes

### Striders
The sea striders are a work in progress.

### Amphibious Factory
Sonar on all units; otherwise no changes yet.

### Hovercraft Factory
Sonar on all units; otherwise no changes yet.

### Urchin
Range has been reduced a little.

### Ultimatum
Sonar range increased.

### Sonar Station
Heavily owled. Don't build it. It will be removed later.

## Future Plans

* bug fixes
* Implement a new unit with non-standard mechanics (ideally something which could only be done in a shipfac) and sea-to-land capability for the missing slot in Shipyard. Possibly a light-weight carrier.
* Fiddle with Surfboard in some way. Straight-up giving it hovercraft pathing with no other changes makes me nervous, a Warrior moving at 100 elmo/s sounds potentially busted.
* Fiddle with Claymore to make it less ridiculous; this is likely to impact land-based combat though so it's not entirely within my domain to make changes here.
* Find an interesting implementation of Reef and Leviathan. Warlord might want some numbers tweaks but its fundamental design seems fine. Leviathan may appropriate some of the role previously held by Serpent.
* Ultimatum/Eraser/Aspis might eventually lose water pathing. No clear answer to that yet.
* Contemplate changes to Amph and Hover's behaviour in/on water. However, there doesn't seem to be anything that obviously needs fixing in the wake of the sonar change.
* More design and balance testing, especially in teams games since water comes up more often in that context.