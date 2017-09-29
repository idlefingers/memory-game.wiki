- Create a new component in your src folder called `SuccessMessage` and import it into your Game component

- In the render function of the Game component, you can conditionally render a component using this trick:

```
{condition && <SuccessMessage />}
```
	
^ So if `condition` was `true`, the SuccessMessage component will be rendered.

- Or, you could render an entirely different chunk of JSX, more like this:

```
render() {
	if (condition) {
		return (<div>Your Game</div>)
	} else {
		return (<SuccessMessage />)
	}
}
```