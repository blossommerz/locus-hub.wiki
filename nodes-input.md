<!-- breadcrumb -->
[Home](Home) > Input

< Previous: [Overview](node-library) | Next: [Slider](node-slider) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/nodes-input.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Input nodes</h1>

*The Input category of the node palette.*

<p align="center"><a href="images/diagrams/nodes-input-family.png"><img src="images/diagrams/nodes-input-family.png" width="100%" alt="A node graph. On the left, three source nodes stacked top to bottom: a Slider named Radius (handle at 60) with a number output, a Toggle switched on (true) with a boolean output, and a Button with a press control and a trigger output. The Slider's number wire feeds the Radius input of a Circle: Center Radius node; the Circle's region output feeds Rotate's Geometry; the Toggle's boolean wire feeds Rotate's Add OG input; Rotate's output feeds a Preview and a Crossing Census; the Button's trigger wire feeds Crossing Census's Calculate input."></a></p>

*Input nodes are where values enter a node graph. Each produces one kind of value - a Slider or Number gives a **number**, a Toggle gives a **true/false**, a Button gives a **trigger** - which you wire into a matching input downstream. Above: a Slider drives a circle's radius, a Toggle flips Rotate's Add OG, and a Button fires Crossing Census's Calculate.*

Add these from **Input** in the node menu. Each links to its own page.

<img src="images/icons/node-slider.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Slider](node-slider)** - a number source you can plug into many inputs.

<img src="images/icons/node-number.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Number](node-number)** - a number constant; click its value to type a new one.

<img src="images/icons/node-text.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Text](node-text)** - a text-string source; double-click to type. Feeds string inputs like Select by Pattern's Pattern.

<img src="images/icons/node-toggle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Toggle](node-toggle)** - a true/false source; wire it into a boolean input like Add OG.

<img src="images/icons/node-color.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Color](node-color)** - an RGBA color source; outputs the color as a vector.

<img src="images/icons/node-random.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Random](node-random)** - a seeded random number, the random cousin of Slider.

<img src="images/icons/node-button.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Button](node-button)** - emits a pulse when pressed; wire it into a trigger input to run that node.

< Previous: [Overview](node-library) | Next: [Slider](node-slider) >
