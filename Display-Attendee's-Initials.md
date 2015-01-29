# Git
```
$ git checkout step-1
```
# Pass params in demo.html
Add additional wwc-attendee tags in the body with different names passed in.
```
<section>                                                               
  <h1>Name Combinations</h1>                                      
  <wwc-attendee firstName="Sheena"></wwc-attendee>                
  <wwc-attendee firstName="John" lastName="Doe"></wwc-attendee>   
  <wwc-attendee lastName="Smith"></wwc-attendee>                  
</section>  
```
# Add name bindings to wwc-attendee.html
Replace the polymer-element with one including the firstName and lastName attributes.
```
<polymer-element name="wwc-attendee" attributes="firstName lastName">   
```
# Add initials to the icons HTML
Add functionality to calculate and set the attendee's initials based on the names inside the ready function.
```
Polymer({
  ready: function() {
    this.$.icon.innerHTML = getInitials(this.firstName, this.lastName);
    function getInitials(firstName, lastName) {     
      var initials = "";                      
      if(firstName) {                         
        initials += firstName.charAt(0);
      }                                       
      if(lastName) {                          
        initials += lastName.charAt(0); 
      }                                       
      return initials.toUpperCase();          
    }   
  }
});
```
# Add text styling
Add the following css to the #icon block
```
#icon {
  ...
  color: #fff;
  font-family: sans-serif;
  font-size: 20px;
} 
```
# Use Polymer layout flags
Center the text by replacing the paper-shadow tags with the following
```
<paper-shadow id="icon" z="3" layout horizontal center center-justified></paper-shadow>
```
# Verify
You should now see 3 black circles with the appropriate initials on the [demo](http://localhost:8000/wwc-attendee/demo.html) page.

Next [[Add Style Configurations]]