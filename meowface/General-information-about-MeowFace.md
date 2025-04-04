## Camera direction

Ideally, the camera should be looking exactly at you and in Android MeowFace previews, your face should take up as much space as possible. Experiment and you will find a good position for yourself and don't forget to calibrate the module and the Android MeowFace App.

## Experimental Optimizations Checkbox

You can enable this feature, although it may increase the load on your phone.

# Parameters (Facial muscles)
## Match the name of the parameter with your face.

To match the parameter names from MeowFace to your face, visit [this site](https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation). It contains all the parameters that are available in the Android MeowFace App, but note that instead of the `_R` or `_L` suffix, the site will specify the `Right` or `Left` suffix. 

You can also check out the conversion table from ARKit to VRCFT and then see how that would look in an avatar.
- [Сonversion table from ARKit to VRCFT](https://docs.vrcft.io/docs/tutorial-avatars/tutorial-avatars-extras/compatibility/arkit)
- [Unified Expressions Preview](https://docs.vrcft.io/docs/tutorial-avatars/tutorial-avatars-extras/unified-blendshapes)

## Disabling the parameter

Set any negative value in the `Weight` field, in which case VRCFT will not accept any values from this parameter. When the parameter is disabled, the last recorded value will be frozen. To avoid freezing the parameter in an undesired position, you can set `Weight` to 0 and then set it to any negative value or simply restart VRCFT.

## `Max` field

Leave the default value (Max: 1.0). This is not a strict rule, but the MeowFaceVRCFTInterface module has its limitations, and all parameter values greater than 1.0 will be set to 1.0.