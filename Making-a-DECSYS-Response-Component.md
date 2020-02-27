Making a Response Component is quite straightforward, especially if you're familiar with React.

All a DECSYS Response Component really is, is a React Component with a few extra metadata properties, bundled into a single file with all its dependencies, that has some ES Module exports.

If you haven't already, you should read [Exploring the boilerplate], so that you know your way around the structure of the boilerplate, and the files we're going to need to change to make our own Response Component.

# Getting Started

There are a few things we'll want to do before we start writing the React code that forms our Response Component.

### 1. Get the boilerplate

First of all, you'll want to start with this boilerplate, by either cloning it or downloading a zip of it, and copying all the files to your new component's empty working directory.

### 2. Set your component metadata

There are some basic bits of metadata, as described in [Exploring the boilerplate], that you'll probably want to change early on.

The main one is your component's name, which you may already have in the name of its working directory, git repository, etc. So you'll want to set `name` and `componentName` appropriately inside `package.json`. You should probably also set `description` while you're there, and set the `author` to yourself.

Here's a snippet of the `package.json` changes for this Guide:

```json
{
  "name": "demo-component",
  "componentName": "Demo",
  "description": "A component for showcasing building a component"
}
```

You may also want to pick an Icon to represent your component.

We'd recommend picking one from [`styled-icons`](https://styled-icons.js.org/), since the boilerplate already has that as a dependency.

> ℹ If you do use Styled Icons, or a similar icon library package, we'd recommend you use **named exports** from a **specific module file** so that when your component is bundled, only the icon that you've used is included, rather than the whole icon library.

Here's the example `src/metadata.js` setting the icon for our new demo component:

```js
import { Smile } from "styled-icons/fa-solid/Smile";
export const icon = <Smile />;
```

You can, of course, change these bits of metadata later.

# Writing a component

To actually write our component, we'll be simply writing a React Component inside `Component.js`.

We'll also modify `Component.props.js` to specify metadata about our Component's Props.

We'll be using StoryBook to test our Component - `Component.stories.js` already has a story which will load our Component with default parameters.

If we want to add any smaller components which we compose into our main Response Component, we should put these in a `components/` directory, and give them their own story files too. We'll do that in this Guide.

## Preparation

Let's get ready to write our component by installing the boilerplate dependencies, and starting Storybook.

Open up your Component's working directory in your favourite JavaScript editor, and open up your favourite terminal and go to the working directory there too.

On the command line:
1. `npm install` - install all the current dependencies
1. `npm run storybook` - start Storybook

You'll see Storybook has loaded the default input component. We're going to replace that.

## Clearing the boilerplate Component

While the boilerplate is a useful reference point, particularly for the relationship between `Component.js` and `Component.props.js`, we can still refer to that code on GitHub. So let's clear out those two files to an empty template we can use to write our own.

### `Component.js`

Simply empty out the contents of the Component function declaration. If you like you could have it return a `<div>` so StoryBook will still render it when you save.

While we've removed most of the props, we've left `logResults` and `setNextEnabled`, as we'll definitely be using them. Most, if not all, Components probably will.

```jsx
import React, { useState, useEffect } from "react";
import * as props from "./Component.props";

// Build a Response Component as a React Functional Component
const Component = ({ logResults, setNextEnabled }) => {
  return <div>Hello, World!</div>
};

// Props metadata - Edit these in `./Component.props.js`
Component.params = props.params;
Component.propTypes = props.propTypes;
Component.defaultProps = props.defaultProps;

export default Component;
```

### `Component.props.js`

Essentially we'll empty out the key/value pairs in the three object declarations, as our Component now takes no props.

The exception, as above, is that we might as well leave `logResults` and `setNextEnabled` as we know we'll be using them.

```js
import PropTypes from "prop-types";
import ParamTypes, { buildPropTypes } from "@decsys/param-types";

// Specify Configurable Parameters
const params = {};

// Specify PropTypes for non-Configurable Props
const staticPropTypes = {
  logResults: PropTypes.func.isRequired,
  setNextEnabled: PropTypes.func.isRequired
};

// Specify Defaults for non-Configurable Props
const staticDefaultProps = {};

// Create merged propTypes, defaultProps
// for Configurable Parameters
// and non-Configurable Props
const { propTypes, defaultProps } = buildPropTypes(
  params,
  staticPropTypes,
  staticDefaultProps
);

export { params, propTypes, defaultProps };
```

Note that the final declaration at the bottom, which calls `buildPropTypes()`, is left intact.

You should never need to change this, but at the end of the day, it is just plain JavaScript.

If you save both these files, Storybook should hot-reload the component, and simply display "Hello World!".

## Add a lower level component

Since this is React, let's build our (simple) component out of (even simpler) building blocks. We're going to add a very basic, but styled, `<Button>` component, which we will use in our final Response Component.

As ever, we are just writing React here really, so this should feel familiar. Though in the case of this Button, it will be a Styled Component.

### Add `components/Button.js`

You can structure your `src/` directory however you wish, but we recommend any components depended on by the top level export go in a `components/` directory.

Make a `components/` directory now, and then a `Button.js` file.

Our `Button.js` is going to be very simple, and look like the following:

```js
import styled from "styled-components";
import PropTypes from "prop-types";

const Button = styled.button`
  color: ${({ textColor }) => textColor};
`;
Button.propTypes = {
  textColor: PropTypes.string
};

export default Button;
```

Let's just go over the sections of this. This isn't a Guide on [Styled Components](https://www.styled-components.com/), so you can refer to their website for more information.

1. First we import `styled`, and also `PropTypes`, since we're going to specify our component's prop types in the same file, as is common.
1. We use the `styled` helper to set our button to a styled version of React's built-in DOM `<button>` component.
    - `const Button = styled.button``; `
1. We then apply our style by writing CSS inside the backticks. In this case we are setting one CSS property (`color`) and we're setting it to one of our component's props - `textColor`.
    - `color: ${({ textColor }) => textColor};`
1. We also specify `propTypes`, as you normally would.
1. Then we export our component from this file.

It's worth noting that our Styled Component will pass on any other props as normal to React's `<button>`, such as `onClick`.

### Add stories for our `Button`

Now let's see what our new Button component does! Hopefully it works.

Create a new file inside `components/` called `Button.stories.js`.

This isn't a Guide on writing StoryBook stories, so we'll just briefly talk about the code:

```jsx
import React from "react";
import { action } from "@storybook/addon-actions";
import Button from "./Button";

export default {
  title: "Button",
  component: Button
};

const actions = {
  onClick: action("Button clicked")
};

export const Basic = () => <Button {...actions}>Hello</Button>;

export const Red = () => (
  <Button textColor="red" {...actions}>
    Hello
  </Button>
);
```

We import the following:
- `React` so we can write `JSX`
- `action` which provides callbacks that log messages inside the Storybook UI. We'll use this for testing `onClick`.
- `Button` - the Button component we just wrote.

Our stories file is written using Storybook's [Component Story Format](https://storybook.js.org/docs/formats/component-story-format/).

So, we define a **default** export, which consists of metadata to tell Storybook how to present out stories:
- `title` which is a Friendly label for grouping these stories inside Storybook's UI
- `component` - the we are writing stories for: in this case `Button`.

Then we define two stories (all named exports from a `stories` file are considered to be stories):
- A `Basic` one in which we've passed no custom params (other than an `onClick` action to provide logging).
- A `Red` one in which we also pass our `textColor` prop

Save this file, and check the StoryBook tab in your browser. You shouldn't even need to rerun StoryBook for it to pick up the new file, and add your Button stories to the UI. See how the `Red` story has red text.

## Write the top level Component

Now we have an essential `Button` component to depend on, let's write our actual DECSYS Response Component.

- We're going to have a counter, and a button that increments the counter.
- The Survey Admin can set the color of the button.
- The User can press the button as many or few times as they like, including not at all.
- The Component should log a Result of the current count every time the button is pressed.
- The Component should be able to resume from a previous counter result

With this in mind, I think we should pretty quickly get an idea of the props and state we require, as well as depending on our Button component. So let's get started.

### The Component

Here's our `Component.js` now.

```jsx
// ...

import Button from "./components/Button";

// Build a Response Component as a React Functional Component
const Component = ({ textColor, count: initialCount, logResults, setNextEnabled }) => {
  const [count, setCount] = useState(initialCount);
  useEffect(() => {
    logResults({count});
    setNextEnabled(true);
  }, [count]);

  const handleClick = () => setCount(count + 1);

  return (
    <>
      <h1>{count}</h1>
      <Button textColor={textColor} onClick={handleClick}>
        Increment the Counter
      </Button>
    </>
  );
};

// ...
```

We've imported our new `Button`, and we're also using React's `useState` and `useEffect` hooks (which should still be imported from the boilerplate code).

We've got 4 props:
- `textColor` - This will have been configured in the UI, and we'll want to pass it onto our 
Button
- `count` - This will be the previously stored results count - we've renamed it to `initialCount` so as not to conflict with our local `count` state.
- `logResults` - as previously passed into the boilerplate, this is an API Method from the Survey Platform.
- `setNextEnabled` - as previously passed into the boilerplate, this is an API Method from the Survey Platform.

We've declared a local state variable `count` to track the current count, initialised to `initialCount`.

We've declared an effect to log the `count` as a result, whenever it changes. Note that the `logResults` payload **must** be an object, not just the raw value of `count`. This effect also enables the Next Button, because we've decided it's acceptable for Participants to proceed without ever clicking our button.

We've added a click handler to increment the `count`. Note that we could move `setNextEnabled` to here if we wanted Participants to always click the button at least once.

Finally, we render the current value of the `count`, and the Button, with both `textColor` and `handleClick` passed through.

Save the file, and have a look at StoryBook.

Your Component's story should now be showing the Button, but no counter. This is because our local `count` state is currently `undefined`. Indeed, if you click the button, the `h1` will report `NaN` as we try to perform math on nothing.

Let's fix it by sorting out our Component's props spec.

### Props

So, let's fix our Component's Props spec. We need to specify that `textColor` is going to be a Parameter inside the Platform's Editor UI. We also want to provide a default value for `count` in case none is passed.

Update `Component.props.js` to look like the following:

```js
// ...

// Specify Configurable Parameters
const params = {
  textColor: ParamTypes.string(
    "Increment Button Text Color (CSS value)",
    "black"
  )
};

// Specify PropTypes for non-Configurable Props
const staticPropTypes = {
  count: PropTypes.number,
  logResults: PropTypes.func.isRequired,
  setNextEnabled: PropTypes.func.isRequired
};

// Specify Defaults for non-Configurable Props
const staticDefaultProps = {
  count: 0
};

// ...
```

Here we can see that we've set `textColor` to be a Parameter, and we've specified that:
- it will be a `string`
- it should appear in the UI with the label `Increment Button Text Color (CSS value)`
- it should default to `"black"`

We've also specified PropTypes for the props we take that **aren't** Parameters

Finally, we've specified a default value for the `count` prop. A nice default `0` should solve our functionality problems from before.

### Testing

Save the file and head back to Storybook. The Component should be functioning as expected.

As you click the counter, you should notice that `logResults` has been configured to log actions in Storybook.

Let's add another story, to prove that `textColor` and `count` are working.

`Component.stories.js` should now read:

```jsx
// ...

export const Basic = () => <Component {...actions} />;

export const ColoredButtonTextAndInitialCount = () => (
  <Component {...actions} textColor="green" count={7} />
);
```

Here, we've removed the `text` prop from the default story, as that was for the boilerplate component.

Then we've added a new story which specifies both `textColor` and a new initial `count`. Save, and check StoryBook.

Everything should work as expected.

## Building

Now we've written our Component, and confirmed it works how we expect in our development environment, let's build it and try it in the Survey Platform.

On the command line:
1. `npm run build` - This will build your component into a single file containing its dependencies, inside a `dist/` folder.

Now you'll need to copy your built file and put it in an instance of the Platform:

1. Get the Platform by downloading the [latest release](https://github.com/decsys/decsys/releases).
1. Copy your built file (the one ending `.js`) from inside `dist/`
1. Paste it into `Decsys/components/` wherever you unzipped the Platform to. It should be next to the default components like `Ellipse` and `FreeText`.
1. Run the platform.
1. Create a Survey.
1. Choose your new Component as the Response Component.
1. Configure it and watch the preview work.

All done!

[Exploring the boilerplate]: (https://github.com/decsys/component-boilerplate/wiki/Exploring-the-boilerplate)