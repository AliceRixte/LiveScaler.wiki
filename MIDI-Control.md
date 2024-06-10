# MIDI Control of LiveScaler

This article focuses on using a MIDI controller to pilot LiveScaler. We will first give a detailed description of the $3$ mappings already provided with LiveScaler : two of them are made for a [4x4 pads](#4x4-pads) controller, and the second one for a [standard MIDI keyboard](#MIDI-keyboard). Then we will detail how you can create your own custom mapping.

## Provided mappings

For now, LiveScaler comes with three mappings. Feel free to submit your own custom mapping on this Github to share it with others !

### 4x4 pads

In this mapping, the lower left corner of the 4x4 pads must correspond to the middle $C$ (which correspond to $60$, i.e. $C4$ in MIDI).

<p align="center">
<img src="https://github.com/autonym8/LiveScaler/blob/main/doc/images/Pads-config.svg" width="60%"/>
</p>
 
* $I,ii,iii,IV,V,vi,vii$ : the 2 central columns allow to trigger the transformations that send a major scale which tonic is equal to the anchor to the corresponding degree. For instance, if the anchor is $C$, a $C$ major chord will be transformed respectively to $C, Dm, Em, F, G Am, Bm$.
* $Hist$ : LiveScaler keeps a history of previous transformations. It works on the same principle as a standard software history : $--$ + $Hist$ is the equivalent of $Ctrl/Cmd$ + $Z$ and $++$ + $Hist$ is the equivalent of $Ctrl/Cmd$ + $Y$. 

  * $--$ + $Hist$ : To trigger the previous transform, hold $--$ and then trigger it by playing $Hist$. Combining $--$ with $2$, $3$ and $4$ allow to trigger older transforms (respectively jumps of $-2$,  $-3$ and $-4$ in the history). 
  * $++$ + $Hist$ : This behaves in a similar way to $--$+ $Hist$, except it allows to advance in the history (like $Ctrl$ + $Y$).
* $++$ , $--$: Combining $++$ (resp. $--$) with one of the transformations of the central columns will transpose this transformation of one semi-tone (resp. $-1$ semi-tone).
* $M\leftrightarrow m$ : Combining $M\leftrightarrow m$ with one of the transformations of the central columns allows to get the minor or major version of this transformation. For instance, $M\leftrightarrow m 
 I$ will trigger the transformation $i$. Similarly, combining $M\leftrightarrow m$ with $ii$, $iii$, $IV$, $V$,$vi$, $vii$ will trigger respectively the transformations $II$, $III$, $iv$, $v$, $VI$, $VII$. 
* $2$, $3$, $4$ : Combining $2$, $3$, $4$ with a transformation will multiply the $mult$ parameter of this transformation by $2$, $3$ or $4$. This allows to reach modes of limited transpositions.
* $Mod$ : Combining $Mod$ wit a transformation tells LiveScaler that we want to modulate in this new transformation. This allows for instance to change the tonality.


### MIDI keyboard

There are two MIDI keyboard mappings, one for major scales and the other one for minor scales. They are identical except for the range C4 - B4 (see below).

* C1 - C2 : Multiplier holders : hold the key in combination with other transform to use the associated multiplier : 
  * C1  : `Mult 0`
  * C#1 : `Mult -1`
  * D1  : `Mult 1`
  * D#1 : `Mult -2`
  * E1  : `Mult 2`
  * F1  : `Mult 3`
  * F#1 : `Mult -3`
  * G1  : `Mult 4`
  * G#1 : `Mult -4`
  * A1  : `Mult 5`
  * A#1 : `Mult -5`
  * B1  : `Mult 6`
  * C2  : `Mult 12`
* C#2 - B2 : Miscellanious 
  * C#2 : History : trigger previous scale
  * D2 : `Hist`
  * D#2 : History : trigger next scale
  * E2, F2  : $M\leftrightarrow m$ 
  * : $M\leftrightarrow m$ (this is here twice on the white keys as it is often used)
  * F#2, G#2, A#2 : `Mod` (this is here three times on the black keys as it is often used)
  * F2, G2 : Nothing mapped to avoid mistakes
* C3 - B3 : Custom scales. All the black keys are set to  `custom 0` (which always bypasses the custom track system, use this if you don't want to use custom scale). The white keys are set to custom from $1$ to $7$. This was made to be used with the mode custom maps provided with LiveScaler (i.e. `I ionian`, `ii dorian`, and so on ...)
  * C#3, D#3, F#3, G#3, A#3 : `Custom 0`
  * C3 : `Custom 1`
  * D3 : `Custom 2`
  * E3 : `Custom 3`
  * F3 : `Custom 4`
  * G3 : `Custom 5`
  * A3 : `Custom 6`
  * B3 : `Custom 7`
* C4 - B4 : Affine scales for major scales
  * C4 : `I`
  * C#4 : $++$ + `I`
  * D4 : `ii`
  * D#4 : $++$ + `ii`
  * E4 : `iii`
  * F4 : `IV`
  * F#4 : $++$ + `IV`
  * G4 : `V`
  * G#4 : $++$ + `V`
  * A4 : `vi`
  * A#4 : $++$ + `vi`
  * B4 : `vii`
* C4 - B4 : Affine scales for minor scales
  * C4 : `I`
  * C#4 : $++$ + `I`
  * D4 : `II`
  * D#4 : $++$ + `iii`
  * E4 : `iii`
  * F4 : `IV`
  * F#4 : $++$ + `IV`
  * G4 : `V`
  * G#4 : $++$ + `V`
  * A4 : `vi`
  * A#4 : $++$ + `vi`
  * B4 : `vii`



### Custom - 4x4 pads

This mapping allows to be able to send any transformation with LiveScaler to the cost of having to hit more keys. In practice, this is not a very intuitive mapping, but it serves as a show case of how to use the `flexible` command for custom mappings.

Like the 4x4 pads mapping, the lower left corner must correspond to the middle $C$ (which correspond to $60$, i.e. $C4$ in MIDI).

<p align="center">
<img src="https://github.com/autonym8/LiveScaler/blob/main/doc/images/Pads-config-custom.svg" width="60%"/>
</p>

In this mapping, the $4$ pads to the top allow to switch between Transposition, Anchor, Multiplicator and Custom. Hitting these pads do nothing to the MIDI, but allow change the input mode. The LiveScaler-Conductor GUI provides some feedback to whhich mode is currently activated.

The three rows below allow to specify the coefficient for the current selected mode. The coeddicient in the figure from above hold only for the Transposition, Anchor and Custom modes. For Anchor, $0$ correspond to $C$, $1$ corresponds to C#, and so on. The custom number correspond to the custom file selected in the drop down menu within the LiveScaler-Conductor GUI.

There is one exception for multiplicators : when the Mult mode is activated, here is how the three lower rows are organised : 

<p align="center">
<img src="https://github.com/autonym8/LiveScaler/blob/main/doc/images/Pads-config-mult.svg" width="60%"/>
</p>

## Custom mappings

You can create your own custom mapping for any MIDI controller you own by creating a new `.txt`file in LiveScaler's `mappings` subfolder. A good starting point is to use the existing mappings as a template for your own.

You can map any MIDI note to any number LiveScaler commands by first writing the MIDI number of the note you want to use and then a list of all LiveScaler's command it should execute when it's pressed. For instance, if you want to send the affine transformation with $transp = 4$ and $mult = -1$ when you press the $C_4$ note, you should add the following line to your `my-custom-mapping.txt`file.


### Do and hold commands

LiveScaler works in a similar way to a computer keyboard. On a computer keyboard, letters are triggered immediatly, some modifiers like Control or Alt must be hold and some modifiers like Capslock are toggled. In LiveScaler, there are $2$ types of controls :

1. **Do** : Pressing a `do` note immediately "does" something. They can either be used to toggle modifiers or to trigger new transformations.
1. **Hold** : Pressing a `hold` note allows to temporarily modify the state of LiveScaler until this note is released (i.e. until a MIDI note off message is received).

