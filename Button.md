# Button

A button is an object that is used for user input. Functions can be connected to button events, in order for the user to have control over an aspect on the page.

## Properties
 - [Position](#position)
### <a name="position"></a>position (Get/Set)

**Returns the position of the button as a Vector2 value.**

```javascript
Button.position = Vector2.new(0.5, 0.5)
```
Code Sample 1 positions the button to the center of the window.

```javascript
console.log(Button.position)
```
Code Sample 2 prints the position of the button.

***

### size (Get/Set)

**Returns the size of the button as a Vector2 value.**

```javascript
Button.size = Vector2.new(0.1, 0.1)
```
Code Sample 1 sets the size of the button to 10% of the windows width and 10% of the windows height.

```javascript
console.log(Button.size)
```
Code Sample 2 prints the size of the button to the console.

***

### innerColor (Get/Set)
**Returns the color of the button as a Color3 value.**
```javascript
Button.innerColor = Color3.fromRGB(255, 0, 0)
```
Code sample 1 sets the color of the button to red.

```javascript
console.log(Button.innerColor)
```
Code Sample 2 prints the color of the button to the console.