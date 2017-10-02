Welcome to the Goals development wiki!

## **Lessons learned**
### CSS Pseudo Class for modals
Sunday, October 1, 2017<br>
:before and :after don't work the way I assumed they did. They add the pseudo element as either the last or first child of the parent, they don't actually go before or after the element. 

This was relevant for the "learn more" modal, where I tried using :after to apply a background overlay. I was stumped because the overlay was covering the modal contents. My workaround was to take the absolute positioning and styling of the modal block and apply it to an inner div instead. Then, with the pseudo class still applied to the outer modal block, I used :after to apply the overlay.

### Pseudo class event listeners in Javascript
Sunday, October 1, 2017<br>
Apparently you can't apply event listeners to pseudo elements. That means you can't easily make a modal disappear when the BG is clicked.

### Prepending elements in Javascript
Sunday, October 1, 2017<br>
Javascript has an append child method through .appendChild(newDiv), however there is no equivalent .prependChild(). I learned that it can be achieved with .insertBefore( newDiv, selection.firstChild ).

### Removing classes for multiple elements in Javascript
Sunday, October 1, 2017<br>
Lesson learned: querySelector() only selects one element at a time. Even if you input a query that applies to multiple items, it only grabs the first. The way around that is querySelectorAll(). This will produce an array of values so you have to (annoyingly) loop through the results to perform any desired action. It was relevant when I built a tab toggle, removing active class from all other elements.

### Local server
Sunday, October 1, 2017<br>
The easiest way I've found to run a local server is to install `npm install -g http-server`. Once installed, if already in a directory, a server can be launched with just the command `http-server`. It can also be run with more options: `http-server [path] [options]`
Example: `http-server ~ -p 2380`