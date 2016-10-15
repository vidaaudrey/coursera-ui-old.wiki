
Besides basic css reset, grids and utility classes, there are 3 types of styles:
### 1. Static style
It is handled by [aphrodite][aphrodite] and [airbnb withStyles][with-styles] .
```
export default withStyles(({color, gradient}) => ({
  Avatar: {
    backgroundColor: color.accent,
    color: color.textIcon,
    backgroundColor: color.primary,
    userSelect: 'none',
    display: 'inline-flex',
    alignItems: 'center',
    justifyContent: 'center',
    borderRadius: '50%',
  },
  icon: {
    color: color.primary,
  }
}))(Avatar);
```
### 2. Dynamic style
We need to know the run time props and context before generating the styles, we can use the function to create the inline styles:
```
function getStyles(props, context) {
  const {size, backgroundColor, color} = props;
  return {
    Avatar: {
      backgroundColor: backgroundColor,
      color: color,
      fontSize: size / 2,
      height: size,
      width: size,
    },
    icon: {
      width: size * 0.6,
      height: size * 0.6,
      fontSize: size * 0.6,
      margin: size * 0.2,
    }
  }
}
```
In most cases, we don't need context, as it can be done via [withStyles][with-styles].

### 3. Style overwrites
When we create reusable components, ideally props should be able to control all. But there are certain times we'll need to change the styles. We want to minimize that as much as possible. If you do need to overwrite, use prop 'style' to do so, DON'T use className, as the level of specificity may not be enough, and we also deliberately ignore all className props.

This also assumes that we normally only need to change the root element style of the component (e.g. spacing), not the children elements. If you want to change the children's style as well, it's time to refactor the component to satisfy your needs.


[aphrodite]: https://github.com/Khan/aphrodite
[with-styles]: (https://github.com/airbnb/react-with-styles)
