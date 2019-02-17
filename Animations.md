# List of Animations

* [Blink](#Blink)
* [CenterToSide](#CenterToSide)
* Fade
* SideToCenter
* SideToSide
* Static

## Blink
LEDs cycle trought colors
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
LEDs flow from the center of the Strip to the edges on both sides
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
- **duration**: number of updates it takes to completely cover all LEDs
- **colors**: array containing the different colors