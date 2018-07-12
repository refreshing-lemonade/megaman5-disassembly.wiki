# Spawn Positions
![](https://i.imgur.com/iHuoosZ.png)  
This graphic (credit to BaronHaynes for making) depicts spawning possible positions and odds. The brighter the Wily, the more likely he is to spawn at that particular spot.

Wily Capsule spawning first performs an RNG roll to determine height:

```
  LDA $E4                                   ; $04A45D |\
  ADC $E5                                   ; $04A45F | | Wily capsule RNG roll
  STA $E6                                   ; $04A461 | | for next spawn Y position
  AND #$07                                  ; $04A463 | | out of 0-7 (8 poss.)
  TAY                                       ; $04A465 |/
  LDA wily_capsule_spawn_y_pos,y            ; $04A466 |\ random index into Y table
  STA $0378,x                               ; $04A469 |/ -> Wily capsule Y position
```

It is an even 1/8 chance except there is one duplicate at the highest row ($38) which skews the odds for spawning:

```
; possible Y positions capsule spawns at
wily_capsule_spawn_y_pos:
  db $38, $48, $58, $68, $78, $88, $98, $38 ; $04A612 |
```

To determine which X position, the game first decides a range of X values to choose from based on the Y value that was already picked. Based on this table:

```
; indexed with Y position >> 4
; this table restricts the range of RNG indices
; for X spawning based on Y position
; generally speaking, lower spawns have more
; restricted X possibilities
wily_capsule_spawn_x_modulus:
  db $07, $07, $07, $07, $03, $03, $01      ; $04A622 |
```

We can see that the 4 highest spawns have full range 0-7 (8 total values), the next 2 are restricted to 0-3 (4 total values), and the lowest height is 50/50. The possible X values are:

```
; possible X positions capsule spawns at
wily_capsule_spawn_x_pos:
  db $30, $D0, $50, $B0, $70, $90, $50, $B0 ; $04A61A |
```

This means the highest 4 spawns have a bias toward X position $50 and $B0 (mid-right and mid-left), whereas the lower spawns have no bias; they either select a clean 1/4 chance between $30, $D0, $50, and $B0, or simply a 50/50 between $30 and $D0 (far left and far right).