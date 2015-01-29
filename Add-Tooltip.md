# Git
```
$ git checkout step-3
```
# Add core-tooltip to wwc-attendee.html
Add the following import link after the polymer.html import.
```
<link rel="import" href="../core-tooltip/core-tooltip.html"/>
```
# Add core-tooltip tag
Wrap paper-shadow in core-tooltip tags.
```
<core-tooltip label="{{firstName}} {{lastName}}">
  <paper-shadow ... ></paper-shadow>
</core-tooltip>
```
# Verify
You should now name tooltips for all of the attendee circles.

Next [[Add Component Function]]