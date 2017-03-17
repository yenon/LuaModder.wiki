screen is an API to access content of the screen. 

    wrapScreen(<ScreenNumber>)
Wraps the screen given as an argument (starts with 0)

    screen.poll()
Updates the cached screenshot on which the other commands are performed on.

    screen.pixelAt(x,y)
Returns r,g and b of the Pixel at position (x,y).

    screen.readString(x,y,width,height[,scale])
Tries to read a section of the screen in a Rectangle defined by x,y,width and height. Scale is the amount of upscaling applied to the Rectangle before feeding it to Tesseract, which increases success rate (default: 3)

    screen.readNumber(x,y,width,height[,scale])
Tries to read only Numbers. Beware that this will malfunction if there is any other character except one of these "0123456789,.". Otherwise it behaves the same as readString.