The purpose of this component is to allow for length of pull (google it) functionality for your stocks along with the ability to fold/unfold. You can collapse and extend a stock like you can on an M4 as well as fold/unfold your stock like on an under folding AK

![image](https://github.com/SneakyKittyGameDev/SKGSFExample/assets/29245429/a51f3a6d-939d-4142-97c9-b0a0065f0335)

# Details Panel
## Initialize
### Can Be Folded
This option allows you to be able to fold/unfold the stock when true, if false this functionality is ignored.
### Can Be Affected By Offset
This option ties hand in hand with the attachment system out of the box. The firearm component will bind to the attachment component of the stock automatically. When you extend or collapse the stock, it will automatically set the offset in the stock component.
### Unfolded Length Of Pull
This is the length of pull for when the stock is unfolded.
### Folded Length Of Pull
This is the length of pull for when the stock is Folded. For example, on an under folding AK the Unfolded Length Of Pull might be 0 but the Folded Length Of Pull might be -3.


# Functions