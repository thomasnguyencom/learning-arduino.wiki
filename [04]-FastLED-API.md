FastLED 3.1
http://fastled.io/docs/3.1/

# Modules
## CHSV, CRGB, and Color Correction/Temperature

CHSV : struct
Representation of an HSV pixel
* Hue : uint8_t
* Saturation : uint8_t
* Value (brightness) : uint8_t

HSVHue : enum
Enumerations
* HUE_RED = 0
* HUE_ORANGE = 32
* HUE_YELLOW = 64
* HUE_GREEN = 96, 
* HUE_AQUA = 128
* HUE_BLUE = 160
* HUE_PURPLE = 192
* HUE_PINK = 224

CRGB : struct
Representation of RGB pixel
* Red
* Green
* Blue


CRGB :: HTMLColorCode : enum
Enumerations
* Red =0xFF0000
* Orange =0xFFA500
* Yellow =0xFFFF00
* Green =0x008000
* Blue =0x0000FF
* Indigo =0x4B0082
* Violet =0xEE82EE

ColorTemperature : enum
Enumeration
* Tungsten40W = 2600 Kelvin
* Tungsten100W = 2850 Kelvin
* Halogen = 3200 Kelvin
* CarbonArc = 5200 Kelvin
* HighNoonSun = 5400 Kelvin
* DirectSunlight = 6000 Kelvin
* OvercastSky = 7000 Kelvin
* ClearBlueSky = 20000 Kelvin
* UncorrectedTemperature = Uncorrected temperature 0xFFFFFF

LEDColorCorrection : enum
Enumeration
* TypicalSMD5050 - typical values for SMD5050 LEDs
* Typical8mmPixel - typical values for 8mm "pixels on a string" also for many through-hole 'T' package LEDs
* UncorrectedColor - uncorrected color

## Color Utility Functions
Variety of functions for working with color, palettes, and leds.
### Classes
TRGBGradientPaletteEntryUnion : union
CHSVPalette16 : class
CHSVPalette32 : class
CHSVPalette256 : class
CRGBPalette16 : class
CRGBPalette32 : class
CRGBPalette256 : class

### Enumerations
TGradientDirectionCode : enum
Enumerations
* FORWARD_HUES
* BACKWARD_HUES
* SHORTEST_HUES
* LONGEST_HUES

TBlendType : enum
Enumerations
* NOBLEND =0
* LINEARBLEND =1
