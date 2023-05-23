# MIDI Control of LiveScaler

This article focuses on using a MIDI controller to pilot LiveScaler. We will first give a detailed description of the $2$ mappings already provided with LiveScaler : the firs one made for a [4x4 pads](#4x4-pads) controller, and the second one for a [standard MIDI keyboard](#MIDI-keyboard). Then we will detail how you can create your own custom mapping.

## Provided mappings

For now, LiveScaler comes with only two default mappings. Feel free to submit your own custom mapping on this Github to share it with others !

### 4x4 pads

<img src="https://github.com/autonym8/LiveScaler/blob/main/doc/images/Pads-config.svg" width="230" align="right" />

### MIDI keyboard

## Custom mappings

You can create your own custom mapping for any MIDI controller you own by creating a new `.txt`file in LiveScaler's `mappings` subfolder. A good starting point is to use the existing mappings as a template for your own.

You can map any MIDI note to any number LiveScaler commands by first writing the MIDI number of the note you want to use and then a list of all LiveScaler's command it should execute when it's pressed. For instance, if you want to send the affine transformation with $transp = 4$ and $mult = -1$ when you press the $C_4$ note, you should add the following line to your `my-custom-mapping.txt`file.


### Do and hold commands

LiveScaler works in a similar way to a computer keyboard. On a computer keyboard, letters are triggered immediatly, some modifiers like Control or Alt must be hold and some modifiers like Capslock are toggled. In LiveScaler, there are $2$ types of controls :

1. **Do** : Pressing a `do` note immediately "does" something. They can either be used to toggle modifiers or to trigger new transformations.
1. **Hold** : Pressing a `hold` note allows to temporarily modify the state of LiveScaler until this note is released (i.e. until a MIDI note off message is received).

