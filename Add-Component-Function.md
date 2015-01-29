# Git
```
$ git checkout step-4
```
# Add invertColors function to wwc-attendee.html
Add invertColors function to enable switching the background and font colors.
```
Polymer({                                                       
  ready: function() {                                     
      ...                                                                   
  },                                                                                          
  invertColors: function() {                              
    var backgroundColor = this.backgroundColor;     
    this.backgroundColor = this.color;              
    this.color = backgroundColor;                   
  }                                                       
}); 
```
# Move default colors
Move default colors from styles to scripts to ensure they are always set.
```
Polymer({                                                       
  ready: function() {                                     
      ...                                                                   
  },   
  backgroundColor: "#000",                                
  color: "#fff",                                                                                         
  invertColors: function() {                              
      ...                 
  }                                                       
}); 
```
# Add clickable elements to demo.html
Add event handlers before closing body tag to make all wwc-attendee elements call invertColors when clicked.
```
<script>                                                                
  var wwcAttendees = document.querySelectorAll("wwc-attendee")    
  for (var i = 0, len = wwcAttendees.length; i < len; i++) {      
    wwcAttendees[i].addEventListener("click", function(e){  
      e.target.invertColors();                        
    });                                                     
  }                                                               
</script>   
```
# Change cursor to pointer
Style cursor as a pointer for wwc-attendee elements before closing head tag to make it obvious that they are clickable.
```
<style>                                                                 
  wwc-attendee {                                                  
    cursor: pointer;                                        
  }                                                               
</style>    
```
# Verify
You should now be able to click all of the elements to invert their colors.
