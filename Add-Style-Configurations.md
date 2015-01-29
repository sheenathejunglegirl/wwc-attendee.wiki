# Git
```
git checkout step-2
```
# Pass params in demo.html
Add additional wwc-attendee tags in the body with different names passed in.
```
<section>
  <h1>Background Colors</h1>
  <wwc-attendee firstName="Sheena" backgroundColor="#9b1bb0"></wwc-attendee>
  <wwc-attendee firstName="John" lastName="Doe" backgroundColor="#88c440"></wwc-attendee>
  <wwc-attendee lastName="Smith" backgroundColor="#f6402c"></wwc-attendee>
</section>

<section>
  <h1>Font Colors</h1>
  <wwc-attendee firstName="Sheena" color="#ffc100"></wwc-attendee>
  <wwc-attendee firstName="John" lastName="Doe" color="#00bbd5"></wwc-attendee>
  <wwc-attendee lastName="Smith" color="#eb1460"></wwc-attendee>
</section>
```
# Add name bindings to wwc-attendee.html
Replace the polymer-element with one including the color attributes.
```
<polymer-element name='wwc-attendee' attributes='firstName lastName backgroundColor color'>  
```
# Add styling to the icon id
Add functionality to set the icon background and font color inside the ready function.
```
this.$.icon.style.backgroundColor = this.backgroundColor;
this.$.icon.style.color = this.color;
```
# Verify
You should now see 6 additional circles with variations in font and background colors on the demo page.