Agenda:
1. Understanding Color in computational system (= find the color code for web programming)
2. How to optimize the number of the colors (change the tone, filter and blending)
3. How to check color contrast
4. How to analyze colors (picker)
5. How to experiment with harmonious color schemes
*. How to draw abstract forms (vector, pen tool)

----
### Color code

1) In google chrome, search "color picker"
2) or visit https://www.w3schools.com/colors/colors_picker.asp?color=%23ffab00

RBG code means how much light you will turn on for Red/Blue/Green -- because the LCD display most likely you have in front of you (of your computer) has a grid of LED lamps (each LED has three lights in it). 


![microscopic view of the screen](https://prometheus.med.utah.edu/~bwjones/wp-content/uploads/2010/06/Retina-Display-stack-Display.jpg)


###### image credit from [B.W. Jones' blog](https://prometheus.med.utah.edu/~bwjones/2010/06/apple-retina-display/comment-page-1/#comment-289)

Each color can use 8bit of memory space (2 power of 8 = 256, so if you count from 0, it will get to 255 as the max). RGB(255, 255, 255) means you will turn on all the lamps on. But... honestly RGB is not very intuitive to describe the color -- do you know how to make yellow by RGB code? 

The Hex Code means hexadecimal (0-15, 0, 1, 2, ..., 9, a, b, c, d, e, f = 16 digit system) code. So, simple put, FF means turn the light fully on. 00 means turn off the light. Do it for three lamps RGB, first two for Red, next two for Green, and the third for Blue. #FFFFFF means all three lamps are fully on (so white) -- #000000 means all off (so blue).

These are quite developer/engineer's code -- they didn't seem to mind how the color would look in human eyes, but only care about how much light turn on and off according to the program. 

(oh, CMYK is another code for the printing technician, it gives the printer the information how much ink they need to spray -- Cyan Magenta Yellow and blacK >> we are not interested in this -- but just keep in mind that the color you see on the screen and the color you printed out can be quite different.)

So.. people try to convert the color code more understandable way -- by the color theory. We see colors by three dimensions, hue, saturation, and lightness == HSL, which is quite intuitive. 

HSV stands for Hue-Saturation-Value. The original color has Value 1 (or 100%) and value 0 is for black. (while in HSL, Lightness 0 shows white, 50% shows the original color, and 0 is for black) 

I prefer HSL system, because I can manipulate saturation and lightness independently -- but Adobe system uses HSV. The difference between HSL and HSV is explained well [here](https://en.wikipedia.org/wiki/HSL_and_HSV) with a detailed converting formula. 

Let's try the converter from google. You can pick any color you want on the color space. You can see the spectrum of hue (or flatten ring/ wheel of hue) and the point your choice of hue is. 

When you move the hue slide thumb to red (left end), you can see hue number as 0. It is easy to remember if you recall that the third color people can tell other than white and black was "red" across the culture. Red should be a good point to be the origin of the hue wheel. 

![color wheel](https://www.w3schools.com/colors/pic_rgb_wheel.gif)




