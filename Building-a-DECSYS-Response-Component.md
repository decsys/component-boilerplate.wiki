So you want to make a Response Component for the DECSYS Survey Platform? Great! You're in the right place.

# Getting Started

This guide will build a multi-checkbox component as an example of the process, but you're welcome to follow along with the general steps, and customise the actual component name, code etc. as you desire.

## 1. First things first, let's make a new folder for your component.

Approach this how you normally would; here's a few suggestions:

- Create a new empty GitHub repository and clone it.
- `mkdir checkboxes-component`

## 2. Next, we'll need this boilerplate.

Either clone it, or download a zip from the GitHub page, then copy the contents into your new project's folder.

## 3. Customise the Component Name and Icon

Most of the boilerplate code is deliberately very generic and doesn't need changing.

For simple components, there are very few files you'll need to modify.

Let's start by adjusting the name and icon for our component.

### `package.json`

Open up the `package.json`. Much of this file is simply dependencies of your component and configuration for the component build process. If you're familiar with npm you'll be comfortable with what's going on, but if not, don't be scared, we only care about a few fields:

- `name` - this is the name of your project, for `npm`'s benefit. There are some character restrictions, such as no whitespace, so we tend to stick with the convention `<name>-component`. For this example, let's use `checkboxes-component`.
- `componentName` - Ah, this is the friendly name of your component, as seen by the Platform, and used in the built filename. You can use anything that most filesystems would be happy making a file called. Let's just use `Checkboxes`.
- `version` - Here you can version your component, using [**Semantic Versioning**](https://semver.org/). `0.1.0` is a fine version for just starting out at.
- `description` - isn't used by the Platform at this time, but it's good to give a short summary here for anyone looking at your code.
- `author` - This is you! Take credit for your hard work in the form `Full Name <email@example.com>`

That's it for in here, unless you plan on getting your hands dirty with **scripts** or **dependencies**. We'll not be doing any of that in this guide, though.

### `src/metadata.js`

Inside the `src/` folder is where all the actual code that makes up your component lives.

`index.js` should be left alone unless you want to change the structure of the project folder drastically.

`metadata.js` is for, well, component metadata. Right now, that only consists of the **Icon** that should be used for your component inside the Survey Platform.

You can use any SVG React Component as an Icon, but the boilerplate comes with [`styled-icons`](https://styled-icons.js.org/) as a dependency, so you can pick and choose from that wide set of existing icon components.

# Examining a Response Component

## Structure
Let's take a look in the `src/` folder at what makes up our component.

- `index.js` - the entry point for the build process, shouldn't need changing, basically ever.
- `metadata.js` - specifies the **Icon** to use for the component.
    - **Must** provide `icon` as a named export.
- `Component.js` - the actual code for a top level React Component.
    - Also, sets some further metadata properties to exports from the `Component.props.js` file.
        - `params` - The Parameters for the Component that can be configured by the UI in the Survey Platform.
        - `propTypes` - React PropTypes for all props for the Component.
        - `defaultProps` - React Prop Defaults.
- `Component.props.js` - Contains a specification for all the React Props the Component can receive.
    - The DECSYS `param-types` library is used to help specify Parameters for the Component.
    - **Must** provide named exports for `params`, `propTypes`, `defaultProps`.
- `Component.stories.js` - Contains [StoryBook](https://storybook.js.org/) stories for the top level React Component.
    - These are like functioning visual tests of our component.

As you can see, `Component.js` and `Component.props.js` are directly linked. You don't have to use the `.props.js` pattern with `param-types` for your Component's props, as long as your Component has the `params`, `propTypes` and `defaultProps` properties.

If you want to add any other components, that make up your final exported component, feel free to do so as you would normally in React. We recommend using a `components/` directory for them.

## Stories

`.stories.js` comes with a single story that renders your top level component as is.

Let's start by running Storybook for the component that's already in the boilerplate.

We'll need to make sure all our dependencies are installed. This is after all a JavaScript project with a `package.json`.

On your favourite command line:
1. Change to the project directory, containing the `package.json`
    - e.g. `cd ~/checkboxes-component`
1. `npm install`
1. `npm run storybook`

Give it a while to build, then it should pop open a tab in your favourite browser with a preview of the component.

Storybook will hot reload as you make changes, so we recommend keeping it open while you're developing.

Also, Storybook is configured to load all `.stories.js` files it finds in the `src/` folder. So if you add any other component files, you can give them their own `.stories.js` files, with their own stories, to ensure they behave as you expect.

## Props

So let's take a look at `Component.js`, and spend a moment talking about Props.

```js
const Component = ({ label, text, logResults }) => {}
```

`Component.js` is written as a functional React component, and the one in the boilerplate gets 3 props.

If we look inside `Component.props.js` we'll gain some insight into one of our props:

```js
// Specify Configurable Parameters
const params = {
  label: ParamTypes.string("label", "Enter some text")
};
```

So, `label` is a Configurable Parameter prop. It's been configured using `param-types` and will show up in the Platform's Survey Editor. This is one type of prop that a Component will be passed by the platform: its `params`.

Another type is its results. If there is any previous response stored for a component when it is loaded, it can be passed the values from that response, so it displays the previous response. In the boilerplate component, `text` is an example of a results prop. Since it's not configured in the UI, it's not defined in `params`.

The final type of prop is a Platform API prop. The Survey Platform passes a few API methods down to any Response Component it renders, should the Component care to use them. `logResults` is an API method which allows the component to log results data with the Platform.

The Platform documentation lists all API Methods it currently exposes, but to give you an idea, here are a few:

- `logResults` - logs data as a results submission for this Response Component
- `logEvent` - logs some payload data as a Response Component custom event
- `setNextEnabled` - sets whether the `Next` button on the page is enabled (`true`) or disabled (`false`).
    - Some of the built in components use this to prevent a participant proceeding until they have supplied an answer.

# Writing a Response Component

Finally, let's get onto the meat of the thing: actually making a Response Component.

We're going to build our Component from the bottom up, as is common in React.

So, we're going to need a `components/` folder.

- `mkdir components` (inside `src/`)

And let's add a new file `LabelledCheckbox.js`. This component will simply represent a checkbox, with a label.

