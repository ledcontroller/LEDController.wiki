* [Blink](#Blink)
* [CenterToSide](#CenterToSide)
* Fade
* SideToCenter
* SideToSide
* Static

## Blink
LEDs cycle trough colors
```json
{
    "token": "SUPERSECRETCODE",
    "animation": {
        "duration": 1000,
	"colors": [
	    {"r": 255, "g": 0, "b": 0, "a": 0.25},
	    {"r": 0, "g": 255, "b": 0, "a": 0.25},
	    {"r": 0, "g": 0, "b": 255, "a": 0.25}
	]
    }
}
```
- **duration**: number of updates the color is shown
- **colors**: array containing the different colors

## CenterToSide
LEDs flow from the center of the Strip to the edges of the strip
```json
{
    "token": "SUPERSECRETCODE",
    "animation": {
        "duration": 1000,
	"colors": [
	    {"r": 255, "g": 0, "b": 0, "a": 0.25},
	    {"r": 0, "g": 255, "b": 0, "a": 0.25},
	    {"r": 0, "g": 0, "b": 255, "a": 0.25}
	]
    }
}
```
- **duration**: number of update-cycles it takes to completely cover all LEDs
- **colors**: array containing the different colors