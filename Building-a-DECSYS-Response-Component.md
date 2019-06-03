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

You can use any SVG React Component as an Icon, but the boilerplate comes with [`styled-icons`](https://styled-icons.js.org/) installed, so you can pick and choose from that wide set of existing icon components.

# Writing a Response Component
