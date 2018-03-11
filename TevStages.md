## ColorInA-D
* ColorPrev < Use Color Value from previous TEV stage
* AlphaPrev < Use Alpha Value from previous TEV stage
* C0        < Use the Color Value from the Color/Output Register 0
* A0        < Use the Alpha value from the Color/Output Register 0
* C1        < Use the Color Value from the Color/Output Register 1
* A1        < Use the Alpha value from the Color/Output Register 1
* C         < Use the Color Value from the Color/Output Register 2
* A2        < Use the Alpha value from the Color/Output Register 2
* TexColor  < Use the Color value from Texture
* TexAlpha  < Use the Alpha value from Texture
* RasColor  < Use the color value from rasterizer
* RasAlpha  < Use the alpha value from rasterizer
* One 
* Half
* Konst
* Zero

## ColorOP, AlphaOP
* Add
* Sub
* Comp_R8_GT
* Comp_R8_EQ
* Comp_GR16_GT
* Comp_GR16_EQ
* Comp_BGR24_GT,
* Comp_BGR24_EQ
* Comp_RGB8_GT
* Comp_RGB8_EQ
* Comp_A8_EQ
* Comp_A8_GT

## ColorBias, AlphaBias
* Zero
* AddHalf
* SubHalf

## ColorScale, AlphaScale
# Scale_1
# Scale_2
# Scale_4
# Divide_2

## ColorClamp, AlphaClamp
If true, the output will be clamped to the interval [0, 1]

## ColorRegId, AlphaRegId
* TevPrev
* TevReg0
* TevReg1
* TevReg2

## AlphaInA-D
* AlphaPrev       // Use the Alpha value form the previous TEV stage
* A0              // Use the Alpha value from the Color/Output Register 0
* A1              // Use the Alpha value from the Color/Output Register 1
* A2              // Use the Alpha value from the Color/Output Register 2
* TexAlpha        // Use the Alpha value from the Texture
* RasAlpha        // Use the Alpha value from the rasterizer
* Konst
* Zero

