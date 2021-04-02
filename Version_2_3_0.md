# What's new in v2.3.0

Fixes have been added for the following issues, listed in order of importance.

Thorough details for all items follow afterward, in order of discovery.

## Critical Bugs

* Stack overflow every moongate jump.
* Stack overflow using Ztats during combat.
* Stack overflow using Z-down spell at bottom of dungeon.
* Stack underflow if characters attempt to take different exits from dungeon room.
* Morning after inn wakes sleeping characters with invalid status 'A'.

## Other Errors

* Cannot talk to the healer in Serpent's Hold castle.
* Enemy strength for non-monsters was calculated wrong.
* Completion of skull quest grants awards to wrong area of memory.
* NPC questions worded as humility tests were not flagged to affect virtue: Browning, Aristotle, Santayana, Slysam.
* Following advice from cycle 1 at shrine of sacrifice mistakenly awards honor points.
* Trainer improperly initializes "Idle" cheat.

## Cosmetic Mistakes

* Katrina prints both excuses if virtue is too low ("Thou art not humbleexperienced enough").
* Ztats display of 3-part key is truncated if you have bell or book but not candle.
* Spells cast by healer shopkeepers are supposed to have the display inversion effect.
* Spelling, capitalization, and grammar.
* Added more disassembly to fix text issues that can't be patched in place.

## Enhancements

* Additional torch brightness level in dungeon, full white as in original game.
* Trainer for fair buy-back prices.
* Documented zero-page flag "last_meditated".

***
# CRASH: stack overflow in moongate

## Symptom
Entering a moongate allocates memory on the stack that it does not release. Eventually the stack may run out of space, resulting in a crash.

## Analysis
The moongate subroutine at $8676 first checks whether a moongate is present in the target tile. If not, it returns with RTS, but if so, it teleports and continues with JMP $621E (cmd_done), leaking the return address on the stack. The special shrine teleport also leaks in the same way.

It is correct to treat this as the tail section of a proper subroutine, rather than always exiting via JMP, because movement by galloping horse needs to call it twice. For example, the disassembly for moving west is shown here:

```
.C:444d  A5 24       LDA $24    ; horse_mode
.C:444f  F0 06       BEQ $4457  ; if not galloping, skip extra move
.C:4451  20 8D 44    JSR $448D
.C:4454  20 4B 08    JSR $084B  ; j_update_view
.C:4457  20 8D 44    JSR $448D
.C:445a  4C 1E 62    JMP $621E  ; cmd_done
```
Game design further dictates that the second call be skipped if the first call enters a moongate. Rather than patching code for all four directional movements to conditionally branch, it is simpler to just patch the common moongate routine to pop and discard the return address before JMP when teleporting.

## Fix
After the routine determines there is a moongate, it is committed to teleporting and we know it must exit with JMP instead of RTS. The next step, which determines whether it is a gate-to-gate jump or entry into a shrine, can be re-written to use 3 fewer bytes, making room for the stack pop.

Since not every phase pair is possible (Trammel is never 3 when Felucca is 6, for example), we find that `Trammel * 2 + Felucca == 12` if and only if both are 4.
```
ORIGINAL
.C:867b  A5 22       LDA $22    ;moon_phase_trammel
.C:867d  C9 04       CMP #$04
.C:867f  D0 1A       BNE $869B
.C:8681  A5 23       LDA $23    ;moon_phase_felucca
.C:8683  C9 04       CMP #$04
.C:8685  D0 14       BNE $869B  ;gate_to_gate

PATCHED
.C:867b  68          PLA
.C:867c  68          PLA
.C:867d  EA          NOP
.C:867e  A5 22       LDA $22    ;moon_phase_trammel
.C:8680  0A          ASL A      ;implicit CLC because phase < 8 always
.C:8681  65 23       ADC $23    ;moon_phase_felucca
.C:8683  C9 0C       CMP #$0C   ;only eq when both phases are 4
.C:8685  D0 14       BNE $869B  ;gate_to_gate
```

***
# CRASH: stack overflow in Ztats combat

## Symptom
Using the Ztats command during combat allocates memory on the stack that it does not release. Eventually the stack may run out of space, resulting in a crash.

## Analysis
The "Ztats" routine begins at $5CA9, as listed in the alphabetic command table. Like most other commands, it is entered by JMP and exits by JMP $621E (cmd_done).
```
cmd_table[A] $420A:  [...]
cmd_table[Z] $423C:  .WORD $5CA9
.C:5ca9  20 21 08    JSR $0821  ; print following bytes as 0-terminated text
.C:5cac  DA F4 E1 F4 F3 A0 E6 EF F2 AD 00 ; "Ztats for-"
```
During combat, a separate command table is used. This one enters the same routine but at a slightly later point ($5CC8) to skip asking which player. It also enters via JSR to append an epilogue that changes the exit JMP to $7133 (combat_cmd_done), but this logic is flawed in two ways: 1) since Ztats has no RTS, JSR pushes an address that is never popped; 2) since it never returns here, the epilogue is never called.
```
combat_cmd_table[A] $779A:  [...]
combat_cmd_table[Z] $77CC:  .WORD $7CE0
.C:7ce0  20 21 08    JSR $0821  ; print following bytes as 0-terminated text
.C:7Ce3  DA F4 E1 F4 F3 8D 00   ; "Ztats"
.C:7cea  20 C8 5C    JSR $5CC8  ; NEVER RETURNS
.C:7ced  20 45 08    JSR $0845  ; DEAD CODE [1]
.C:7cf0  20 EF 83    JSR $83EF  ; DEAD CODE [2]
.C:7cf3  4C 33 71    JMP $7133  ; DEAD CODE [3]
```
The second flaw is harmless because it turns out this epilogue is unnecessary. The Ztats routine itself calls those two JSR's in its own epilogue, so they are not missed. The regular cmd_done already delegates to combat_cmd_done when it detects combat mode is active.
```
ztats_epilogue:
.C:5e7a  20 69 08    JSR $0869  ; j_clearstatwindow
.C:5e7d  20 45 08    JSR $0845  ; [1]
[...]
.C:5e88  20 EF 83    JSR $83EF  ; [2]
.C:5e8b  4C 1E 62    JMP $621E  ; cmd_done

cmd_done:
.C:621e  20 A8 83    JSR $83A8
.C:6221  A5 1B       LDA $1B    ; game_mode
.C:6223  10 03       BPL $6228  ; high bit set means "combat"
.C:6225  4C 33 71    JMP $7133  ; [3] combat_cmd_done
.C:6228  [...]
```
# Fix
The simplest fix is a one-byte patch to replace JSR with JMP and avoid pushing anything unnecessary onto the stack.
```
.C:7cea  4C C8 5C    JMP $5CC8
```

***
# CRASH: stack underflow in Same Exit check

## Symptom
In a dungeon room, all players must use the "same exit". It is not allowed for one character to exit north if another has already exited west, for example. If that is attempted, the rejection logic unnecessarily releases memory from the stack. Eventually the stack may have nothing left to release, resulting in a crash.

## Analysis
Rejecting a move means "aborting" the command routine. Instead of RTS, which would allow the caller to proceed with the rest of the logic for that command, the rejection pops the return address off the stack and jumps directly to the command's end.

However, the combat movement handler at $7838 is not entered via JSR, and does not exit via RTS at any time. It has multiple exit points for various conditions such as "SLOW PROGRESS", normal movement, or fleeing. Each one exits by JMP $7133 (combat_cmd_done). It is therefore unnecessary and incorrect for the abort to pop anything off the stack. Possibly this logic was leftover from an earlier draft, in which the message display may once have been a JSR subroutine, but this is not the case in the final retail edition.
```
.C:7918  68          PLA
.C:7919  68          PLA
.C:791a  20 21 08    JSR $0821
.C:791d  [...] "All must use the same exit!"
.C:793a  A9 01       LDA #$01
.C:793c  20 54 08    JSR $0854  ; j_playsfx
.C:793f  4C 33 71    JMP $7133  ; combat_cmd_done
```
# Fix
Simply replace both PLA instructions with NOP.
```
.C:7918  EA          NOP
.C:7919  EA          NOP
```

***
# BROKEN: Trainer improperly initializes "Idle" cheat

## Symptom
The "Idle without Pass" option effectively defaults to "Yes" even though it shows "No" in the menu on startup. If you start the game without explicitly setting this value it will behave as if "Yes" had been chosen.

## Analysis
The memory location for this value is uninitialized. Moving the cursor down to that item and pressing "N" will correctly set it to 0. Not doing so leaves it with an undefined value, likely non-zero.

The source code for the trainer only initializes rows 0 through 7 (total 8 items):
```
src/trainer/trainer.s
	ldx #7
	lda #0
:	sta select,x
	dex
	bpl :-
[...]
all:
	ldx #7
	lda #$ff
:	sta select,x
	dex
	bpl :-
```
In reality there are 9 items in the menu. The 9th (Idle without Pass) is neglected.

# Fix
Let the assembler calculate the last row instead of using a fixed value. Change both "ldx" lines above to this:
```
	ldx #ntrainers - 1
```

***
# TEXT: misspellings and mistakes

Several spelling, capitalization, and grammar mistakes were observed and corrected. Some of them include:
* Shrine advice: "to be avioded!" => avoided
* Shop: "sulfer ash" => sulfur
* Shop: "May i interest you" => I
* Pub rumors: "lives near Lock Lake i hear" and "Of nightshade i know but this" => I
* Pub rumor: "For navagation" => navigation
* Pub rumor: "Try in trinsic!" => Trinsic
* Inn: "Unfortunatly, i" => Unfortunately I (optional comma removed to preserve byte count)
* Many places: "avatar" / "quest of the avatar" => Avatar / Quest of the Avatar (consistent with printed manual)

***
# COSMETIC: Both excuses against join

## Symptom
In response to JOIN, Katrina prints both excuses if virtue is too low:
```
Thou art not humbleexperienced enough for me to join thee.
```

## Analysis
There is a single routine for all characters that prints their rejection reasons. The sub-section for Katrina / Humility is lacking RTS, so it continues into the next section intended for Experience. No other characters or virtues have this problem.

This error was present in the retail code, it was not introduced by the reconstructed "talk.s" module.

## Fix
Since code file $78 is already completely recompiled from "src/talk/talk.s" it is a simple matter to add the missing RTS. We don't have to worry about patching in-place or how inserting a byte may shift the surrounding code.

***
# BROKEN: Ztats display of 3-part key

## Symptom
If you have bell or book but not candle, display of the 3-part key is truncated.

## Analysis
The code that skips printing "CANDL" branches too far ahead. It seems likely that this branch targeted the next "local" label when instead it should have targeted a "named" label. (Assuming the assembler that was used for development supported that kind of labeling, the observed pattern fits this guess.)

In the following reconstructed disassembly, the miscalculated branch at $60AF jumps to $60DD.
```
display_items:
$6082: AD 0E AB            LDA bell_book_candle
$6085: F0 33               BEQ display_3_part_key
$6087: 20 2D 61            JSR next_line
$608A: AD 0E AB            LDA bell_book_candle
$608D: 29 04               AND #item_flag_bell
$608F: F0 09               BEQ :+
$6091: 20 21 08            JSR j_primm  ;"BELL "
$6094:                     .BYTE $C2,$C5,$CC,$CC,$A0,$00
$609A: AD 0E AB    :       LDA bell_book_candle
$609D: 29 02               AND #item_flag_book
$609F: F0 09               BEQ :+
$60A1: 20 21 08            JSR j_primm  ;"BOOK "
$60A4:                     .BYTE $C2,$CF,$CF,$CB,$A0,$00
$60AA: AD 0E AB    :       LDA bell_book_candle
$60AD: 29 01               AND #item_flag_candle
$60AF: F0 2C               BEQ :+          ;MISCALCULATED BRANCH
$60B1: 20 21 08            JSR j_primm  ;"CANDL"
$60B4:                     .BYTE $C3,$C1,$CE,$C4,$CC,$00
display_3_part_key:
$60BA: AD 0F AB            LDA threepartkey
$60BD: F0 36               BEQ display_horn
$60BF: 20 2D 61            JSR next_line
$60C2: 20 21 08            JSR j_primm  ;"3 PART KEY:"
$60C5:                     .BYTE $B3,$A0,$D0,$C1,$D2,$D4,$A0,$CB
$60CD:                     .BYTE $C5,$D9,$BA,$00
$60D1: AD 0F AB            LDA threepartkey
$60D4: 29 04               AND #key3_flag_truth
$60D6: F0 05               BEQ :+
$60D8: A9 D4               LDA #'T'
$60DA: 20 24 08            JSR j_console_out
$60DD: AD 0F AB    :       LDA threepartkey
$60E0: 29 02               AND #key3_flag_love
$60E2: F0 05               BEQ :+
$60E4: A9 CC               LDA #'L'
$60E6: 20 24 08            JSR j_console_out
$60E9: AD 0F AB    :       LDA threepartkey
$60EC: 29 01               AND #key3_flag_courage
$60EE: F0 05               BEQ display_horn
$60F0: A9 C3               LDA #'C'
$60F2: 20 24 08            JSR j_console_out
display_horn:
$60F5: [...]
```

## Fix
A one-byte patch can be applied to adjust the miscalculated branch, changing 2C to 09.

```
$60AA: AD 0E AB    :       LDA bell_book_candle
$60AD: 29 01               AND #item_flag_candle
$60AF: F0 09               BEQ display_3_part_key  ;FIXED
```

***
# BROKEN: Healer in Serpent's Hold

## Symptom
Trying to talk to the healer in Serpent's Hold castle always results in "Funny, no response."

## Analysis
File id $19 holds the Y-axis coordinate of every shopkeeper in every towne-like location. The healer in Serpent's Hold is at row 18 of the map, but the value in the table is mis-recorded as hexadecimal $0C. This was likely a human clerical error, confusing hex $12 with decimal 12.

## Fix
A one-byte patch can be applied to the data file.
```
patches/319.binpatch
offset(1d) match(0c) replace(12)
```

***
# MISTAKE: Wrong virtue rewarded for donating gold

## Symptom
Meditating for 1 cycle at the shrine of SACRIFICE advises the player to "give thy last gold piece unto the needy". Doing so awards points to HONOR.

## Analysis
Virtues are assigned a consistent sequential numbering sequence throughout the game, and Honor is adjacent to Sacrifice. This seems to be a simple clerical error, possibly confusing 0-based indexing (SACRIFICE = virtue[4]) with 1-based indexing (SACRIFICE = 5th virtue).

## Fix
A one-byte patch can be applied to the file, or an edit can be made in the reconstructed assembly.
```
src/talk/talk.s
give_gold_add_virtue:
	lda	gold + 1
	ora	gold
	bne	@has_gold_left
	lda	#$03
	ldy	#$05   ; <-- change to #$04
	jsr	add_virtue
@has_gold_left:
```

***
# BROKEN: Award for destroying skull

## Symptom
Completing the skull quest produces a congratulatory message, but no other tangible reward.

## Analysis
The intent was apparently to award 10 points to each virtue. Unfortunately the wrong area of memory is incremented; fortunately that area appears otherwise unused, so no other ill effects are observed.

This is clearly a clerical error. Register Y is mistakenly assigned a literal value instead of loading from zero page.
```
src/patchedgame/use_brittania.s
	lda #$07
	sta $6a    ;correct
@next_virtue:
	ldy #$6a   ;MISTAKE
	lda #$10
	jsr inc_virtue
	dec $6a    ;correct
	bpl @next_virtue
```
This error was present in the retail code, it was not introduced by the reconstructed source module.

## Fix
A one-byte patch can be applied to the file, or an edit can be made in the reconstructed assembly above.
```
.C:8ada  A0 6A       LDY #$6A  ;MISTAKE
.C:8ada  A4 6A       LDY $6A   ;FIX
```

***
# BROKEN: Humility questions

## Symptom
While talking with an NPC, if you answer certain questions with too much pride you will be penalized in the virtue of humility. Yet there are other questions that seem deliberately worded as humility tests for which no penalty is applied.

## Analysis
The data files for character dialogue show that each character has at most one question they may ask you. The data format also stores a flag to indicate whether that question should be treated as a humility test. (Spoiler alert: all such questions are worded such that answering "yes" is always the prideful response. This simplifies the code design. So when in doubt, answer "no"!)

Four of the questions that are _not_ flagged as virtue tests are worded in a way that is strongly consistent with other questions that _are_. Given the presence of other types of data mistakes in the original dialogue data that were repaired in the Remastered edition v2.2.1, it feels rational to "fix" these four as well.

As evidence, here are comparisons of those four with similar ones:
* NOT flagged as humility tests
  * **Browning**: "Hast thou never lied?" (yes) "That seems unlikely!"
  * **Aristotle**: "Art thou honorable at all times?" (yes) "That is impressive."
  * **Santayana**: "Dost thou always tread the right path?" (yes) "Doubtful!"
  * **Slysam**: "Art thou a thief?" (yes) "Oh, I'd better watch out!"
* ARE flagged as humility tests
  * **Sir Hrothgar**: "Art thou the most valiant of souls?" (yes) "This is not likely!"
  * **Flamis**: "Hast thou always been just?" (yes) "Unlikely."
  * **Estro**: "Hast thou never committed *any* crime!?" (yes) "I believe thou art boasting a lie!"
  * **Diane**: "Art thou the most loving person?" (yes) "Doubtful!"
  * **Slim**: "Art thou always humble?" (yes) "Doubtful."
  * **Silver John**: "Art thou a pirate?" (yes) "Good matey!"

I debated whether Slysam was actually a mistake or intentional. Comparing to Silver John though (a character in the same towne), it seems written in the same spirit of bragging that your player is as tough as he is.

## Fix
Since the Remastered edition has altered the talk routines, the fix is best applied to the JSON-format data file rather than the original binary files.

In each of the four cases above, change the following value from 'false' to 'true'.
```
src/talk/talk.json
        "humility_question": true, 
```

***
# CRASH: stack overflow in Z-down spell

## Symptom
Casting this spell when the player is already at the bottom level of a dungeon allocates memory on the stack that it does not release. Eventually the stack may run out of space, resulting in a crash.

## Analysis
All exit conditions from this command handler lead to either JMP $41A7 (done) or JMP $4EB9 (failed), except in the case identified above in which JSR $4EB9 is erroneously used.

This seems like another simple clerical error.

## Fix
The correct fix is a one-byte patch to replace JSR with JMP.
```
.C:4dfc  20 B9 4E    JSR $4EB9  ;MISTAKE
.C:4dfc  4C B9 4E    JMP $4EB9  ;FIX
```

***
# BROKEN: data tables for foe strength in combat

## Symptom
When fighting against non-monsters, such as townsfolk or guards, their strength data is wrong. For some foe types it's not off by much, but in others the difference is dramatic:
* Toughness of paladins and shepherds are swapped
* Children and jesters are as tough as cyclops
* Beggars are as tough as liches

## Analysis
For non-monster foes, calculation of the index into the strength data table is missing a divide-by-two.
```
Wrong:  (TYPE & $1F)     + $24
Right:  (TYPE & $1F) / 2 + $24
```
Detailed code analysis is below, but first let's see a comparison of the correct index and intended strength values with the wrong index and resulting values. (Note that everything below "shepherd" overruns the bounds of the data table, pulling values from whatever memory comes after it.)
```
GOOD     BAD
(24) 70  (24) 70 MAGE
(25) 30  (26) 60 BARD
(26) 60  (28) 60 FIGHTER
(27) 40  (2A) 90 DRUID
(28) 60  (2C) 80 TINKER
(29) 80  (2E) 30 PALADIN
(2A) 90  (30) 20 RANGER
(2B) 30  (32) 80 SHEPHERD
(2C) 80  (34) C9 GUARD
(2D) 30  (36) 8A MERCHANT
(2E) 30  (38) 86 BARD
(2F) 30  (3A) 8C JESTER
(30) 20  (3C) C4 BEGGAR
(31) 20  (3E) 90 CHILD
(32) 80  (40) A0 BULL
(33) FF  (42) A8 LORD BRITISH
```

The code routine that calculates table index from any foe type is shown here; the accumulator is used for both input and output. For visual reference of expected input values, have a look at "src/tiles/tiles.png". Foe type is an index into that sprite sheet. It must be divided by the number of animation sprites for that foe to be converted into a sequential index; for example, a "NIXIE" has only 2 animation variants, while an "ORC" has 4.

All non-monster types are less than $80 and take the initial BPL branch here.
```
.C:7d9b  10 0C       BPL $7DA9  ; TILE < $80
.C:7d9d  29 7F       AND #$7F
.C:7d9f  4A          LSR A
.C:7da0  C9 08       CMP #$08
.C:7da2  90 04       BCC $7DA8
.C:7da4  4A          LSR A
.C:7da5  18          CLC
.C:7da6  69 04       ADC #$04
.C:7da8  60          RTS
.C:7da9  29 1F       AND #$1F   ; TILE & $1F
.C:7dab  18          CLC
.C:7dac  69 24       ADC #$24   ; (TILE & $1F) + $24
.C:7dae  60          RTS
```
All non-monster types also have 2 animation frames, but the required division by 2 is absent in that code branch.

# Fix
Fortunately a little clever math can fix this logic with a small, in-place, 2-byte patch to addresses $7DAA-$7DAB.

We need to insert an LSR instruction to divide by 2. If we can guarantee that the lowest bit is 0, LSR will take care of setting up the CLC condition and we can eliminate that instruction. Luckily the prior instruction is an AND, so with a small adjustment to its operand we can indeed make that guarantee.
```
.C:7d9b  10 0C       BPL $7DA9  ; TILE < $80
.C:7d9d  29 7F       AND #$7F
.C:7d9f  4A          LSR A
.C:7da0  C9 08       CMP #$08
.C:7da2  90 04       BCC $7DA8
.C:7da4  4A          LSR A
.C:7da5  18          CLC
.C:7da6  69 04       ADC #$04
.C:7da8  60          RTS
.C:7da9  29 1E       AND #$1E   ; clear low bit to 0
.C:7dab  4A          LSR A      ; divide by 2 and also shift that 0 into the Carry flag
.C:7dac  69 24       ADC #$24
.C:7dae  60          RTS
```

***
# LOGIC: buy-back prices are somewhat inconsistent

## Symptom
Most things can be sold for half their buy value, but some sell for less. Maces in particular have no resale value at all. 

## Analysis
This is a debatable fix. The wording in the printed manual strongly suggests that the erratic values were discovered during testing, but rather than change the code to make the formula consistent, they instead embraced it as flavor for world-building and edited the lore to account for it:
> The weapon shops also offer liberal trade-ins on used equipment, although if thy axe is greatly notched from battle, do not expect much for it.
> — _The History of Brittania as told by Kyle the Younger_

I'm not entirely convinced it was intentional, though. Had the manual called attention to "mace" rather than "axe", or if maces were not reduced completely to zero, I'd probably have assumed it was deliberate and not bothered investigating at all; but as it stands it feels to me like a lazy mistake. So rather than taking a firm stance on whether this pricing scheme should be considered as canon or as a flaw, I implemented this modification as an optional trainer so the player may choose for themselves.

The inconsistency is caused by oversimplified math logic. Each byte of the 4-digit Binary-Coded-Decimal (BCD) price is halved independently without carry. Thus a 2500 value item will sell for 1200 rather than 1250. Since maces are bought for 100, this renders their sale price as 0.

## Fix
It might be possible to develop a clever in-place fix, but since I have already reconstructed a functional assembly module for the entire weapons shop in order to fix some textual mistakes that needed room for additional bytes, it is simplest to just add a few instructions to honor the carry flag.

```
src/patchedgame/shop_weapons.s
	lda price,y
	jsr decode_bcd_value
	lsr 
	php       ;FIX preserve carry flag
	jsr encode_bcd_value
	sta payment
	lda price + 1,y
	jsr decode_bcd_value
	plp       ;FIX restore carry flag
	bcc :+    ;FIX
	adc #$63  ;FIX add 100
:	lsr 
	jsr encode_bcd_value
	sta payment + 1
```
Fortuitously, all items in the armour shop have the same sale value for both variations of the formula. Since no other shops have a buy-back policy, only the weapons patch above is needed.

***
# BROKEN: Healer shop spells should invert view

## Symptom
In most circumstances, a spell cast will invert the main view of the display as a visual effect, whether the spell is cast by the player or a monster. When shop healers cast purchased spells, the sound is heard but the display does not invert.

## Analysis
The code does attempt to invert the view. However, the wrong area of memory is bit-inverted for the duration of the spell. The graphics table providing addresses for each bitmap line is consulted for the LO byte twice, instead of LO and HI. Character row 1 begins at $2140 (HI=21, LO=40) but the inversion routine mis-calculates it as $4040 (LO LO). It adds 8 to begin in column 1; so instead of inverting bytes in screen space ($2148 - $3AF7) it affects program space ($4048 - $59F7).

This flaw is unlikely to cause a crash, though. The inversion logic is reversible (simple EOR with $FF) and it is restored before execution returns to that area of memory; I don't believe any interrupts jump into there either. The only observable impact is that the player name inverts but the main view does not.

This variant of the routine also inverts one extra column than necessary, including the right-side border of the view. While both this routine and its twin in the primary subroutine section of memory ($0800) end their horizontal loops at $8b, the primary one begins at $08 while the broken one bakes that offset into the zero-page pointer and begins counting at $00. This divergence seems unintentional. It was probably never caught simply because the broken effect was never visible during testing.

## Fix
Both flaws require only one byte each to repair.
```
$8E71: A9 16               LDA #$16
$8E73: 85 70               STA $70
$8E75: AD 08 E0            LDA $E008  ;correct
$8E78: 18                  CLC 
$8E79: 69 08               ADC #$08
$8E7B: 85 7E               STA ptr1
$8E7D: AD 08 E0            LDA $E008  ;should be $E0C8
$8E80: 69 00               ADC #$00
$8E82: 85 7F               STA ptr1 + 1
$8E84: A0 00               LDY #$00
$8E86: B1 7E               LDA (ptr1),Y
$8E88: 49 FF               EOR #$FF
$8E8A: 91 7E               STA (ptr1),Y
$8E8C: C8                  INY 
$8E8D: C0 B8               CPY #$B8   ;should be #$B0
```

This could easily be done as a binary patch to the original program. However, since I've already replaced the entire 372.prg with reconstructed assembly to make room for textual corrections, this can also be fixed in "src/patchedgame/shop_healer.s".

***
# BROKEN: "A is for Zombie"

## Symptom
Any character that is already sleeping (with status 'S') before resting at an inn acquires the undefined status 'A' upon waking. This effectively removes them from play.

## Analysis
Status code 'A' might be a relic from an earlier design when the opposite of Sleeping could have been Awake. This is pure conjecture, but it seems plausible that "Awake" was changed mid-development to "Good" as a more general term for neither sleeping, poisoned, nor dead.

In the final design, status 'A' has no meaning. Such a player is neither dead nor alive; the subroutine that checks "is alive" looks explicitly for status 'G', 'S', or 'P'. That player cannot be hurt because damage routines only affect alive players. They don't even appear in combat because only alive players are placed on the field. Neither will the presence of a zombie prevent a TPK (total party kill) event, since that code also checks if any players are alive.

The zombie player cannot be brought back to normal by any mundane magic; the spells for "Awake", "Cure", and "Resurrect" check for 'S', 'P', and 'D' status, respectively. Only a visit to Lord British will restore this player to status 'G', since that routine affects all players except those that are dead (status 'D') ... and zombies are not dead.

## Fix
The inn should replace 'S' status with 'G' instead of 'A'. This is simple to achieve with a 1-byte patch.
```
patches/373.binpatch
offset(0275) match(c1) replace(c7)
```

***
# IMPROVEMENT: Brighter torch

## Symptom
The dungeons appear brighter in the original game. They are somewhat dimmer in the Remastered edition v2.2.1.

## Analysis
In the original game, all cells in the main view area have foreground color white ($1) while a torch or light spell is active. They go instantly black ($0) upon expiration of the light source.

The remaster adds an "aging" table for light sources to take advantage of the 3 grey levels ($b, $c, $f) present in the Commodore's 16-color palette. The foreground color depends on how much time is left before the light expires. The original white is absent from this table, however. This seems to me a natural 4th level of brightness that should be included.

In assigning light-grey ($f) the new role as "early warning" of impending light expiration, I chose to let it linger twice as long as the darker greys. This does have the effect of signaling expiration sooner than previously, but makes the acceleration of darkness feel more urgent.

## Fix
The table was introduced in a new source module with the remastered edition. Changing it to include white is trivial.
```
src/patchedgame/dungeon.s
light_color:

OLD:    .byte $b0, $c0, $f0, $f0, $f0, $f0, $f0, $f0 [...]

NEW:    .byte $b0, $c0, $f0, $f0, $10, $10, $10, $10 [...]
```

***
# DISCARDED: Auto-resurrect the main player

## Symptom
If you ask Lord British for health, and your main player (first slot) is dead, Lord British does not resurrect you. Yet there is code to suggest he should.

## Analysis
It is unclear whether this code was deliberately abandoned or accidentally neglected. Either way, it is dormant and impossible to reach.
```
$8812: A9 01       LDA #$01
$8814: 85 54       STA currplayer
$8816: 20 2D 08    JSR j_get_stats_ptr
$8819: A0 45       LDY #$45      ; <--- what?
$881B: B1 7E       LDA (ptr),Y
$881D: C9 C4       CMP #'D'
$881F: D0 3C       BNE @alive
$8821: A9 C7       LDA #'G'
$8823: 91 7E       STA (ptr),Y
$8825: 20 30 08    JSR j_printname
$8828: 20 21 08    JSR j_primm
$882B: [...]       .BYTE "THOU SHALT LIVE AGAIN!"
```
The index value $45 makes no sense. It points to the 6th letter of the player name in the 3rd slot. It should instead be $12 to point to the status of player 1. Imagination fails me to understand how $45 ended up there.

This code is unreachable without cheating because the name of player 3 can never coincidentally have a 'D' as the 6th letter. None of the recruitable characters have a 'D' there. The only name you have arbitrary control over is slot 1, and the game prohibits reordering to move that player out of that slot. If however you were to use a saved game editor and put a "RICARDO" in slot 3, asking Lord British for HEALING would change his name to "RICARGO" and display the above message using the player name from slot 1, without actually resurrecting anyone.

I'm inclined to believe this feature was deliberately abandoned. There is evidence of other abandoned or unfinished messages in the code, such as the unused "GO AWAY!" response when talking with a hostile or reluctant NPC. Since resurrection can be purchased at any healer for a reasonable price that can be earned with roughly six combat victories, it doesn't seem necessary to re-balance the game by reviving or repairing this feature.

## Fix
Declined. Left as is.
