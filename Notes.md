
## Hacks
1. In order for the [Storybook Info Addon][storybook-addon-info] to display the correct proptype table, we hoisted the propTypes and defaultProps:
```
WithStyles.propTypes = WrappedComponent.propTypes;
WithStyles.defaultProps = WrappedComponent.defaultProps;
```

2. 



[storybook-addon-info]:https://github.com/kadirahq/react-storybook-addon-info
