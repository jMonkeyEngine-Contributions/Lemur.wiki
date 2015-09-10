# Documentation

Lemur and its modules have many uses.  The best attempt has been made to organize the docs into sections based on the type of user.  If you are interested in just using one or two of the Lemur modules in your own project then check out the Modules Documentation (under construction).  Otherwise, read the general usage documentation that follows.

## API Javadoc

It's always worth becoming familiar with the project javadocs and keeping these links handy:
* [Lemur API javadoc](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/)
* [LemurProto API javadoc](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/LemurProto/)

The API documentation is generated as part of the latest Lemur release and may have more up to date and specific information than these documentation pages contain.

## Getting Started

For information on downloading the proper jars, including them in your project, and creating a simple test app to check your installation, see the [Getting Started](https://github.com/jMonkeyEngine-Contributions/Lemur/wiki/Getting-Started) documentation.

## Terms
Because many terms are highly overloaded in our environment, I will list some terms and their specific semantic meaning throughout this documentation.

* **GUI Element**: this is the main type of 'component' in a user interface.  It includes panels, buttons, sliders, etc..  Some frameworks call this a "component" but that word gets confusing in other contexts and Lemur uses component for another specific case.  So if you see the term "GUI Element" you know we are referring to the minimum user-facing interface 'thing'.  Sometimes the documentation will just say "element".
* **Component**: GUI Elements are typically made up of layers of components called a Component Stack.

## GUI Element Overview

The main Lemur set of GUI elements is organized as a simple class hierarchy extending JME's Spatial but this is mostly for convenience.  Each Spatial subclass is simply a setup of a regular spatial that provides setters/getters for GUI element attributes as well as convenience constructors.  Underneath, it's just a Spatial with a GuiControl.  GuiControl is what gives it the component stack and parent/child relationships necessary for layouts.  All of these GUI elements attempt to be a 'best practice' example of how to use the underlying Lemur modules to make new GUI elements.  It's probably worth studying the code if you ever intend to write your own elements.

#### Base Element Class Hierarchy

![Class Hierarchy](http://i.imgur.com/SEMp8Fa.png)

### Panel
This the base class for all of the standard GUI elements.  It supports the following properties (thus all other components also support these properties):
* **background**: The background component for this element such as a QuadComponent.
* **border**: The border component for this element.  The border is 'underneath' the background.
* **insets**: The Insets3f value for this element which controls how far in the border component is pushed in from the outer laid out sides. (the same as margin in CSS).
* **insetsComponent**: Overrides the insets value with a component that sits under the border component and can provide dynamic insets capability.  Defaults to InsetsComponent if the insets property is set.
* **alpha**: Sets the alpha for any ColoredComponents in the component stack and also recurses to any child elements.  This can be used to fade in/out a whole hierarchy of GUI elements.

### Container

### Label

### Button

### TextField

## Composite GUI Elements

## Containers and Layouts

## Styling

## Custom GUI Elements

## Custom Components