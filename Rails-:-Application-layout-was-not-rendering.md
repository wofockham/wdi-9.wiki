### Problem 
once I start running any pages, the page will display but it doesn't seem to render any layout code. It seemed like it was turned off.

### Reason
In the root page,I had used a method called Initialize which was causing the problem It was overridden in my controller and thus the layout was ignored 

### solution
 renamed the Initialize method to set_variable and then the Layout was generated. 

check 
*** http://stackoverflow.com/questions/3920748/will-initialize-break-the-layout-settings-in-rails 
for more details 
