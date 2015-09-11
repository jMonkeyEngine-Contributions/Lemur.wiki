Lemur and its modules have many uses.  The best attempt has been made to organize the docs into sections based on the type of user.  If you are interested in just using one or two of the Lemur modules in your own project then check out the Modules Documentation (under construction).  Otherwise, read the general usage documentation that follows.

Table of Contents
=================
* [API Javadoc](#api-javadoc)
* [Getting Started](#getting-started)
* [Terms](#terms)
* [GUI Element Overview](#gui-element-overview)
    * [Positioning and Size](#positioning-and-size)
    * [Base Element Class Hierarchy](#base-element-class-hierarchy)
    * [Panel ](#panel) 
    * [Container](#container)
    * [Label](#label)
    * [Button](#button)
    * [TextField](#textfield)
* [Composite GUI Elements](#composite-gui-elements)
    * [Slider](#slider)
    * [ProgressBar](#progressbar)
    * [ListBox](#listbox-proto)
    * [TabbedPanel](#tabbedpanel)
    * [RollupPanel](#rolluppanel)
    * [GridPanel](#gridpanel-proto)
    * [ActionButton](#actionbutton-proto)
* [Containers and Layouts](#containers-and-layouts)
* [Styling](#styling)
* [Custom GUI Elements](#custom-gui-elements)
* [Custom Components](#custom-components)

# API Javadoc

It's always worth becoming familiar with the project javadocs and keeping these links handy:
* [Lemur API javadoc](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/)
* [LemurProto API javadoc](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/LemurProto/)

The API documentation is generated as part of the latest Lemur release and may have more up to date and specific information than these documentation pages contain.

# Getting Started

For information on downloading the proper jars, including them in your project, and creating a simple test app to check your installation, see the [Getting Started](https://github.com/jMonkeyEngine-Contributions/Lemur/wiki/Getting-Started) documentation.

# Terms
Because many terms are highly overloaded in our environment, I will list some terms and their specific semantic meaning throughout this documentation.

* **GUI Element**: this is the main type of 'component' in a user interface.  It includes panels, buttons, sliders, etc..  Some frameworks call this a "component" but that word gets confusing in other contexts and Lemur uses component for another specific case.  So if you see the term "GUI Element" you know we are referring to the minimum user-facing interface 'thing'.  Sometimes the documentation will just say "element".
* **Component**: GUI Elements are typically made up of layers of components called a Component Stack.

# GUI Element Overview

The main Lemur set of GUI elements is organized as a simple class hierarchy extending JME's Spatial but this is mostly for convenience.  Each Spatial subclass is simply a setup of a regular spatial that provides setters/getters for GUI element attributes as well as convenience constructors.  Underneath, it's just a Spatial with a GuiControl.  GuiControl is what gives it the component stack and parent/child relationships necessary for layouts.  All of these GUI elements attempt to be a 'best practice' example of how to use the underlying Lemur modules to make new GUI elements.  It's probably worth studying the code if you ever intend to write your own elements.

### Positioning and Size

In OpenGL and jMonkeyEngine, the lower left corner of the screen is 0,0.  In UI layouts, this is often a painful translation to make all the time.  Lemur chooses to compromise by having GUI elements positioning in standard OpenGL space but otherwise grow and layout as if 0,0 is in the upper left.

![Element Expansion](http://i.imgur.com/OjnC7mo.png)

So all GUI elements are positioned by their upper left corner and their size causes them to grow down and right.  Furthermore, in Containers, added children also grow down as one would expect in a user interface.

### Base Element Class Hierarchy

![Class Hierarchy](http://i.imgur.com/gM8Meis.png)

## Panel 
This the base class for all of the standard GUI elements.  It supports the following properties (thus all other components also support these properties):
* **background**: The background component for this element such as a QuadComponent.
* **border**: The border component for this element.  The border is 'underneath' the background.
* **insets**: The Insets3f value for this element which controls how far in the border component is pushed in from the outer laid out sides. (the same as margin in CSS).
* **insetsComponent**: Overrides the insets value with a component that sits under the border component and can provide dynamic insets capability.  Defaults to InsetsComponent if the insets property is set.
* **alpha**: Sets the alpha for any ColoredComponents in the component stack and also recurses to any child elements.  This can be used to fade in/out a whole hierarchy of GUI elements.

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/com/simsilica/lemur/Panel.html)

## Container
Extends Panel to provide child layout support.  Any of the standard layouts (BorderLayout, SpringLayout, etc.) can be used or any custom GuiLayout implementation.  Layout-specific constraints can be passed as part of the addChild() call to pass information about where and how the element might go in the layout.

Properties:
* **layout**: the layout used by this container.

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/com/simsilica/lemur/Container.html)

## Label
Extends Panel to provide text and icon display.  Includes three additional components in the component stack for text, shadow, and icon.

Properties:
* **text**: the text that will be displayed in the label.
* **icon**: an icon layer that can be any component but will typically be an IconComponent.
* **font**: sets the font used to render the text.
* **fontSize**: sets the font size of the rendered text.
* **textVAlignment**: sets the vertical alignment of the text inside the element area.  One of: VAlignment.Top, VAlignment.Bottom, or VAlignment.Center.
* **textHAlignment**: sets the horizontal alignment of the text inside the element area.  One of: HAlignment.Left, HAlighnment.Right, or HAlignment.Center.
* **color**: sets the text color.
* **shadowColor**: sets the shadow color.  Defaults to 'null' indicating that there will be no shadow.
* **shadowOffset**: sets the 3D offset of the shadow text from the main text.  This can be used to position the shadow to look farther or closer to the text as needed.  It can also be used to move the shadow above the text which when combined with the shadowColor can be used to make a bevel highlight instead.  Defaults to Vector3f(1,-1,-1).

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/com/simsilica/lemur/Label.html)

## Button
Extends a Label to provide click and button action support.  This includes automatic text color change for mouse fly-over.

Action commands can be registered to receive notification for different button events.  An addClickCommands() method provides convenience support for registering 'click' listeners.  Otherwise, commands can be registered to be notified for the following actions: ButtonAction.Down, ButtonAction.Up, ButtonAction.Click, ButtonAction.HighlightOn, and ButtonAction.HighlightOff

Includes all of Label's properties in addition to the following:
* **enabled**: if set to false, the button will not notify button action commands.  No visible state change is enacted when the button is disabled (yet).
* **pressed**: (read only) returns true if the button is currently being pressed (Down received but no Up yet.)
* **highlighOn**: (read only) returns true if the button is in HighlightOn state, ie: the mouse is hovering over the button.

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/com/simsilica/lemur/Button.html)

## TextField
Allows single or multiline entry from the user if the text field is clicked.  Also supports specific key-map actions for what to do for tab, enter, etc. by adding entries to the actionMap.

Properties:
* **text**: the entered text value for the TextField.  It can also be set in code to change the value.
* **font**: sets the font used to render the text.
* **fontSize**: sets the font size of the rendered text.
* **textVAlignment**: sets the vertical alignment of the text inside the element area.  One of: VAlignment.Top, VAlignment.Bottom, or VAlignment.Center.
* **textHAlignment**: sets the horizontal alignment of the text inside the element area.  One of: HAlignment.Left, HAlighnment.Right, or HAlignment.Center.
* **color**: sets the text color.
* **singleLine**: sets whether this element is a single line or multiline text entry field. Defaults to true.
* **preferredWidth**: sets the preferred width of the text field when used in layouts.

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/com/simsilica/lemur/TextField.html)

# Composite GUI Elements
These are documented separately because they compose a set of elements together to form a more complex element.  Typically, these use only the previously documented [Base Elements](#base-element-class-hierarchy).  The documentation here will differ a little since it will also notate what the style element IDs are for the children as that becomes extremely important when tweaking custom styles.

In most cases, the composite elements also provide direct access to their children for direct configuration when styling is not enough or isn't desired.  See the javadoc for child getters as they are not documented here.

## Slider
Presents an adjustable value to the user as a sliding button with increment/decrement buttons at each end.  The slider can either by x-axis aligned or y-axis aligned.  (Z-axis alignment is not yet supported.)

![Sliders](http://i.imgur.com/Zzuf7l6.png)  
_Example of x-axis and y-axis sliders in 'glass' style._

The slider gets the value it displays by watching a RangedValueModel object and sets edited values by setting them back to that model.  DefaultRangedValueModel provides default support for the observability required but developers are free to write their own RangedValueModel implementation that directly talks to their data model objects if necessary.

Properties:
* **model**: The RangedValueModel object that provides access to the value that the slider displays/edits.  The default value is a DefaultRangedValueModel set from 0 to 100.
* **delta**: The amount to adjust the value up or down when the increment and decrement buttons are used.

For styling, each nested element's style element ID is based on the element ID used when creating the slider.  By default this is "slider".  The relative IDs are as follows:
* **.up.button**: In y-axis orientation, this is the increment button.
* **.down.button**: In y-axis orientation, this is the decrement button.
* **.left.button**: In x-axis orientation, this is the decrement button.
* **.right.button**: In x-axis orientation, this is the increment button.
* **.thumb.button**: The button that slides to change the value.
* **.range**: The background of the area between the increment and decrement buttons.

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/com/simsilica/lemur/Slider.html)

## ProgressBar
Presents a changing progress value as a bar that fills as the value reaches 100% of some bounded range.  The component can also optionally display the value itself and/or other text super-imposed over the progress bar.

![Progress](http://i.imgur.com/fWGlcHT.png)  
_Example of ProgressBar with a message using the 'glass' style._

The progress value can be set directly on the ProgressBar which internally keeps a RangedValueModel.  Alternately, callers are free to provide their own RangedValueModel as appropriate.

Properties:
* **progressPercent**: The progress value as a value between 0 and 1.0. This delegates directly to the ProgressBar's RangedValueModel.
* **progressValue**: The raw value relative to the range.  This delegates directly to the ProgressBar's RangedValueModel.
* **model**: The RangedValueModel that the progress bar uses as a display value.  Defaults to a DefaultRangedValueModel set for 0 to 100.
* **message**: The text that is displayed over the progess area.

For styling, each nested element's style element ID is based on the element ID used when creating the slider.  By default this is "progress".  The relative IDs are as follows:
* **.container**: The actual style element ID of the progress bar itself.  Note: it is not a Container but a Panel the name is semantic with respect to it's relationship to the other child elements.
* **.label**: The label that displays the progress message.
* **.value**: The Panel that grows/shrinks to show the progress value within the .container.

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/com/simsilica/lemur/ProgressBar.html)

## ListBox (proto)

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/LemurProto/com/simsilica/lemur/ListBox.html)

## TabbedPanel

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/com/simsilica/lemur/TabbedPanel.html)

## RollupPanel

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/Lemur/com/simsilica/lemur/RollupPanel.html)

## GridPanel (proto)

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/LemurProto/com/simsilica/lemur/GridPanel.html)

## ActionButton (proto)

[See also: _javadoc_](http://jmonkeyengine-contributions.github.io/Lemur/javadoc/LemurProto/com/simsilica/lemur/ActionButton.html)

# Containers and Layouts

# Styling

# Custom GUI Elements

# Custom Components