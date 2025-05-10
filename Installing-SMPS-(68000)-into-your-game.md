Notice: This is targets the [VASM Psi-X](https://github.com/NaotoNTP/vasm-psi-x) assembler. You may have to make adjustments to the code if you want to use it with another assembler.
## Installing the driver
* Copy the `SOUND` folder from this repo into your game's source.
* Somewhere at the start of your source, include the following files:
  * `sound/src/tb.lib`
  * `sound/src/eq.lib`
  * `sound/src/mcr.lib`
* Somewhere else in the source (can be anywhere, preferably at the end of the ROM), do the following:
  * Include `sound/sound.s`
  * Be sure it's aligned to a multiple of $1000
    * Easily done by adding `align $1000` above the `sound.s` include.
* Add `vasmz80_psi-x.exe` (located in `TOOL`) to your source, then compile `SOUND/PCM/mddr11.src` with it.
  * An easy way to do this is to include the following at the start of your compile script when you compile your game (be sure to change your `vasmz80_psi-x.exe` to where you put it):
```
cd SOUND/PCM
if not exist OUT mkdir OUT
"../../TOOL/vasmz80_psi-x.exe" -altlocal -altnum -spaces -maxerrors=0 -Fbin -start=0 -o "OUT/mddr11.bin" -L "OUT/mddr11.lst" -Lall "mddr11.src" 2
cd ../..
```
 * If you get no errors, you should now be able to move onto the next step!
   * One you may run into is that `z80ram` is undefined. Define that as being `$A00000`.

## Initializing the driver
 * Where your vertical interrupt code is, add the following line:
   * `jsr sound`
   * The sound driver runs within the vertical interrupt code. This ensures it runs every frame.
 * In your game's initialization code, add the following code:
```
	z80reset_off
	z80bus_on
	z80reset_on
	lea		pcm_top,a0
	lea		Z80RAM,	a1
	move.w	#(pcm_end-pcm_top)-1,	d0
.loadSound
	move.b	(a0)+,	(a1)+
	dbf		d0,		.loadSound
	z80reset_off
	move.w	#$20,	d0
.stall
	dbf		d0,		.stall
	z80reset_on
	z80bus_off
```
 * Compile your game. If there are no issues, you now have SMPS installed!
   * If you get errors about the labels in the above block, change the symbol the label starts with to what your assembler uses.
   * If your game does not boot after executing this, try surrounding your controller initialization code with:
```
	z80bus_on
	z80bus_wait
	(your code)
	z80bus_off
```