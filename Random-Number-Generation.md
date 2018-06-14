RNG in this game is fairly simple. It is not affected by anything outside itself, meaning every single playthrough will have the same exact random sequence in the same order. Therefore, frame # is the main thing that drives it, from a practical perspective.

There are four RNG addresses ($00E4~$00E7), all 4 of which are actually used in places that call RNG rolls, so there is not just one "primary" RNG address to be read, but all 4 are actually read, as well as used for calculation of RNG itself.

The game uses [[Subsystem|Subsystems]] 1 to perform RNG calculations. Here is the code for it:

```  LDX #$00                                  ; $1EDB49 | RNG index
  LDY #$04                                  ; $1EDB4B | RNG loop counter
  LDA $E4,x                                 ; $1EDB4D |\
  AND #$02                                  ; $1EDB4F | | take second to lowest bit
  STA $00                                   ; $1EDB51 | | of $E4 and $E5
  LDA $E5,x                                 ; $1EDB53 | | XOR them together
  AND #$02                                  ; $1EDB55 | |
  EOR $00                                   ; $1EDB57 |/
  CLC                                       ; $1EDB59 |\  if both bits are on or both off,
  BEQ .loop_RNG                             ; $1EDB5A | | carry cleared for rotate
  SEC                                       ; $1EDB5C |/  else carry set for rotate
.loop_RNG:
  ROR $E4,x                                 ; $1EDB5D | rotate right with random carry
  INX                                       ; $1EDB5F |\
  DEY                                       ; $1EDB60 | | rotate all 4 RNG addresses
  BNE .loop_RNG                             ; $1EDB61 |/  $E4~$E7
```
The primary function for changing RNG each frame is the rotate right. Each RNG address gets rotated right once each frame. Since rotate uses the carry bit, this means it is similar to a full 32-bit shift, since the rotate will carry on the last bit that was lopped off of the last rotate.

To introduce a bit of extra randomness into this operation, the carry bit starts either cleared or set based on the result of $E4 and $E5's second lowest bits XOR'd together. As it states in the code comments, if both bits are off or on, the carry starts off at 0, otherwise 1. This bit will get shifted into $E4 to start off the whole operation. Then $E5~$E7 simply takes from the last bit of the previous.

Instances of RNG used in the game:
* Enemy drops
* Eddie drops
* Falling rocks' spawn position in Star Man stage
* Falling crystals' time between spawns in Crystal Man stage
* Mini MET bounce speeds
* All bosses use RNG for AI except: Napalm Man, Gravity Man, Dark Man 1, Dark Man 2