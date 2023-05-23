# MIDI Control of LiveScaler

This article focuses on using a MIDI controller to pilot LiveScaler. We will first give a detailed description of the $2$ mappings already provided with LiveScaler : the firs one made for a [4x4 pads](#4x4-pads) controller, and the second one for a [standard MIDI keyboard](#MIDI-keyboard). Then we will detail how you can create your own custom mapping.

## Provided mappings

For now, LiveScaler comes with only two default mappings. Feel free to submit your own custom mapping on this Github to share it with others !

### 4x4 pads

<p align="center">
<img src="https://github.com/autonym8/LiveScaler/blob/main/doc/images/Pads-config.svg" width="60%"/>
</p>
 
* $I,ii,iii,IV,V,vi,vii$ : the 2 central columns allow to trigger the transformations that send a major scale which tonic is equal to the anchor to the corresponding degree. For instance, if the anchor is $C$, a $C$ major chord will be transformed respectively to $C, Dm, Em, F, G Am, Bm$.
* $Hist$ : LiveScaler keeps a history of previous transformations. It works on the same principle as a standard software history : $--$ + $Hist$ is the equivalent of $Ctrl/Cmd$ + $Z$ and $++$ + $Hist$ is the equivalent of $Ctrl/Cmd$ + $Y$. 

  * $--$ + $Hist$ : To trigger the previous transform, hold $--$ and then trigger it by playing $Hist$. Combining $--$ with $2$, $3$ and $4$ allow to trigger older transforms (respectively jumps of $-2$,  $-3$ and $-4$ in the history). Combining $Hist$ with $++$ allows to come back in the history.
* \LSpp, \LSmm : applique  $\tau = \tau + 1$ (resp. $\tau = \tau - 1$). En pratique, combiner la touche $++$ (resp. $--$) avec une des transformations des colonnes centrales, on transpose cette transformation d'un demi-ton vers le haut (resp. vers le bas). 
* \LSMm : applique $\tau = \tau + 5\mu $ et $\mu = -\mu$.  En pratique, combiner \LSMm avec une des transformations centrales permet de passer d'une transposition à une inversion et réciproquement : combiner \LSMm avec \LSI $~$ (resp. \LSii, \LSiii, \LSIV, \LSV, \LSvi, \LSvii) donnera la transformation \LSi $~$ (resp.  \LSII, \LSIII, \LSiv, \LSv, \LSVI, \LSVII) et réciproquement. 
* \LStwo, \LSthree, \LSfour : applique $\mu = 2\mu$ (resp. $\mu = 3\mu$, $\mu = 4\mu$). On obtient ainsi les modes à transposition limitée décrits précédemment.
* \LSMod : en combinant \LSMod avec une des transformations, on indique à LiveScaler qu'on souhaite moduler l'harmonie de notre morceau vers cette nouvelle gamme. 


### MIDI keyboard

## Custom mappings

You can create your own custom mapping for any MIDI controller you own by creating a new `.txt`file in LiveScaler's `mappings` subfolder. A good starting point is to use the existing mappings as a template for your own.

You can map any MIDI note to any number LiveScaler commands by first writing the MIDI number of the note you want to use and then a list of all LiveScaler's command it should execute when it's pressed. For instance, if you want to send the affine transformation with $transp = 4$ and $mult = -1$ when you press the $C_4$ note, you should add the following line to your `my-custom-mapping.txt`file.


### Do and hold commands

LiveScaler works in a similar way to a computer keyboard. On a computer keyboard, letters are triggered immediatly, some modifiers like Control or Alt must be hold and some modifiers like Capslock are toggled. In LiveScaler, there are $2$ types of controls :

1. **Do** : Pressing a `do` note immediately "does" something. They can either be used to toggle modifiers or to trigger new transformations.
1. **Hold** : Pressing a `hold` note allows to temporarily modify the state of LiveScaler until this note is released (i.e. until a MIDI note off message is received).

