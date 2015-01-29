# Git
```
git checkout step-1
```
# Add div  
Replace attendee placeholder with a div with an id for styling.
```
<div id="icon"></div> 
```
# Style div as circle
Add styling inside after the open template tag
```
#icon {                                                 
  width: 60px;                                    
  height: 60px;                                   
  background: #000;                               
  border-radius: 30px;                            
} 
```
# Verify
You should now see a black circle on the demo page
# Add paper-shadow dependency
Add the following import link after the polymer.html import.
```
<link rel='import' href='../paper-shadow/paper-shadow.html'/>  
```
# Use paper-shadow
Switch out div tags for paper-shadow tags.
```
<paper-shadow id="icon" z="3"></paper-shadow>
```
# Verify
You should now see a black circle with a shadow on the demo page