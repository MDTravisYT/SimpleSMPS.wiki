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

## Playing a sound
 * SMPS has three buffers, all three being a single byte. This byte you move into it corresponds to the sound ID you want.
   * `sound_ram+buf1`
   * `sound_ram+buf2`
   * `sound_ram+buf3`
 * Move a byte corresponding to the sound ID you'd like to play into one of these buffers. This should play a sound.
   * `$80` - `$9F` is music. Two music tracks cannot play on top of each other, and always plays at the start of the song if poked.
   * `$A0` - `$CF` are sound effects. These can play over music tracks, and can play on top of each other given if they use different channels.
   * `$D0` - `$DF` are "back" sound effects. These are special sound effects with that can be effected differently from normal sound effects. What was mentioned with sound effects before apply here too, but they are not effected by the "stop sound effect" command (see next section).
   * `$E0` - (You name it!) are "utility" sounds. These aren't standard sound effects, but instead commands you can play. The existing commands are documented in the next section. 

## Stopping a sound
 * By default, SMPS has three commands for stopping sounds, all assigned to sound IDs.
   * `$E0` stops all sound effects, and fades out the currently playing music track.
   * `$E1` stops all sound effects except back sound effects.
   * `$E2` stops all back sound effects, but keeps standard sound effects playing.
   * You can define more "utility sounds" at `utltb` in `cnt.asm`.

## Don't like where the RAM is?
 * You can change where SMPS's RAM is at by changing `sound_ram` in `eq.lib`. By default, it ls located at $D300.