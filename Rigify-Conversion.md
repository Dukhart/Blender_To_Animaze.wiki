Animaze requires a specific naming convention to be followed for its bones that clashes with Blender and Rigify's naming structure.

Blender Style: BlenderName.(T/B).(L/R).###

Animaze Style: **Bip**(L/R)(T/B)AnimazeName#

Running This conversion function will change all the bones from Blender to Animaze Style then updated some specific bones that Animaze looks for to the right names.

example:

 A bone named EyeBrow.T.L.001

 will be named BipLTEyeBrow1