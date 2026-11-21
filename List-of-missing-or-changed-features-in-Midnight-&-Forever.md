## Any DogTag using `FractionalHP:Short` or `FractionalMP:Short` will no longer function in 12.0.

  * Reasoning: HP/MP are secret values in Midnight, and Fractional tags included both Current and Max HP as a string separated by a `/`, which cannot be fed into the new Abbreviate APIs to shorten them since the string isn't just a single number.
  * The fix: build the same string via `[[HP:Short] '/' [MaxHP:Short]]` or similar [like this](https://github.com/parnic/ice-hud/blob/6fa91a445781c14aaf6a0d8062950049ac7dc194/modules/PlayerHealth.lua#L38) (see line 38). Note that several modules previously defaulted to using Fractional:Short tags, but all defaults have been updated as in the above example, so if you never customized the tags you should not be affected and will receive the fix automatically.

## All CC, Invuln, and custom buff/debuff modules have been disabled in 12.0.

**Note: Absorb modules were also disabled in the initial 12.0-compatible release of IceHUD, but were added back in v1.16.16.**

  * Reasoning: all of these modules depended on in-combat buff/debuff application events and tests which is all unknowable/secret information in Midnight.

## Heal Prediction and Absorb indicators on the player health bar have been disabled in 12.0.

### **Incoming heals and absorbs on the player health bar are back in IceHUD v1.17.31! See explanation below for previous versions.**

  * Reasoning: this information is still available from the game in a reduced form, but requires a rework from the previous solutions due to all bars having to be converted into StatusBars.
  * The fix: it should be possible to re-enable these features as stacking anchored StatusBars instead of their previous implementation, but they were simply disabled in the interest of time to get a new version of IceHUD published before the 12.0 patch. There is a possibility of their return at some point when I have enough time (or someone submits a pr 🙏).

## Low-threshold HP/MP flashing has been disabled in 12.0.

  * Reasoning: HP/MP values are secret and cannot be inspected to trigger specific behavior at specific values.
  * The fix: it is possible to create curves that accept secret data and return secret colors that can be applied, so it is theoretically possible to have a low _color_, but I don't know of a way to reimplement the _flashing_ portion of this feature given the new constraints.

## The Stagger module has been disabled in 12.0.

### **Stagger is back in IceHUD v1.16.16! See explanation below for previous versions.**

  * Reasoning: I don't main a Monk and don't have a good enough understanding of Stagger to spend the time on this specific module.
  * The fix: Stagger values are secret in Midnight, but there may be methods of getting the same information out with some refactoring of the code.

## The Roll the Bones module has been disabled in 12.0.

  * Reasoning: this relied on in-combat buff information which is no longer available in Midnight. RtB itself was also reworked by Blizzard such that it applies a 30 second buff on a 45 or 60 second cooldown, which means the previous value that the module brought of trying to ensure consistent buff uptime is moot, so there was no sense in attempting to retain functionality.

## The Slice and Dice module isn't completely accurate in 12.0.

  * Reasoning: information about SnD being applied to the player is a secret during combat in Midnight. Since we _can_ check when the player casts a spell/uses an ability without Secret limitations, we can use that information to infer that SnD has been applied at a strength equivalent to the last-known amount of combo points the player had. There is also a talent that applies SnD refreshes based on specific finishers being used; we attempt to mimic that behavior using the same method as SnD being applied, but the game logic is subtilely different than what's implemented in IceHUD.
  * The fix: IceHUD's behavior is _close_ to the game's, and the specific cases where it differs have so far not felt significant enough to warrant further refinement of the algorithm. If it proves to be problematic, more work can be put into mimicking the game, but it will always be a guess as long as buff info remains secret. Ultimately SnD is a nice-to-have QoL-style module useful for 1/13th of the classes in the game, so time/effort must be prioritized accordingly.

## GlobalCoolDown options for displaying differently based on the length of spell being cast and additional lag tolerance settings have been removed in 12.0.

  * Reasoning: the information required to enable these features is now secret.

## Bar reverse/inverse fill behaviors have been disabled in 12.0.

### **These behaviors are back in IceHUD v1.17.31 using an alternative custom implementation! See explanation below for previous versions.**

  * Reasoning: all bars had to be converted to a different type of frame internally in order to support displaying Secret information. This type of frame has a bug in its reverse-fill behavior with non-uniform textures like IceHUD uses where the texture "slides in" from the top rather than "revealing" when inverted.
  * The fix: [this bug](https://github.com/parnic/wow-statusbar-reversefill/blob/main/main.lua) has been reported to Blizzard in the hopes that they fix the behavior on their end. If they do, the reverse/inverse toggles can be re-enabled, but it's entirely dependent on whether Blizzard sees the report and chooses to fix their bug.