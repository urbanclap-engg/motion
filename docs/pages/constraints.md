# Un'mets
There are certain known limitations to our library feel free to fix it up and raise the change if you want to contribute.

1. we can only scale uniformly if we want to scale in both directions (i.e x and y), the component will scale corresponding to x parameters but in order to scale it in both the directions both parameters need to be passed.

2. we cannot slide any widget diagonally, the widgets can move either horizontally or vertically but moving it in diagonal direction does not work as expected.

3. In case of slide up and down animations, the component creates a space equivalent to its height and then slides depending on the config passed, the height does not animate.