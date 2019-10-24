React state is immutable.  What does that mean?  It means it should never be changed.  "But state changes all the time," you say, "That's what makes it so valuable in creating dynamic apps."  Well....yes you are absolutely 100% correct.  From the prospective of the React Components consuming state, it is changing all of the time.  But, from the prospective of those components that are making the changes...sorta kinda not so much.  The way we update state without "mutating" it is quite simple, we return ALL of the state object every time any part of it changes.  Typically a great shorthand for that uses [the spread operator](https://codeburst.io/javascript-es6-the-spread-syntax-f5c35525f754) and react's `setState` method.

```
this.setState(prevState => ({
  ...prevState,
  someKey: newValue,
  someOtherKey: someOtherNewValue,
}));
```