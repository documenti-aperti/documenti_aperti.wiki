# python simple image cropper (PySIC)
Project born by intership.

# Objective
The objective was to create a script, which helps users to digitalize a book.<br>
The users only need to scan the pages even with a portable scanner **on an high contrast** background.<br>
With a simple method the script finds the color changing on the axes, from the top and from the bottom then it crosses the data to create a rectangle in which the page should stay. Then it crops the page with a jump (to improve the looks of the output).<br>

# Colors & Algorithm
### cropping
To define a rectangle you only need two points: the top-left one and the bottom-right one.<br>
So I need to find 4 coordinates (two abscissae and two ordinates). A way to solve this problem is to analyze pixel by pixel where the first big color changing appears. One from the top to the bottom, one from the left to the right, and the opposite two. (One from the bottom to the top and one from the right to the left).<br>
The color are written in BGR format thanks to the openCV library.<br>
#### old
The color changing is defined by the **Euclidian distance** [HERE](https://en.wikipedia.org/wiki/Color_difference):<br>
distance = square_root((R0 - R1) ** 2, (B0 - B1) ** 2, (G0 - G1) ** 2).<br>
If the distance is bigger than a certain P I can firmly say that there was a change!<br>
Added the rotation algorithm which recognise if an image is skew.<br>
#### new
Now it do the same thing but in a gray scale format.<br>
### rotating
It also find the image rotation by the "Projection profile method".<br>
By testing several times and findig the best solution, the script detect the skew and correct it.<br>
It load the image in negative grayscale and with scipy and numpy sums it determines if the angle its the correct one.<br>
### reading
The reading script elaborate the images cropped by the cropper script and send them to "tesseract" to get an hOCR file wich contains the text boxes with the relative coordinates.<br>

## Debugging mode
I added a debug mode where you can see the algorithm results.<br>

## Accepted extensions
Pratically all the *openCV* extensions :<br>
".jpeg", ".jpg", ".png", ".tif", ".tiff", ".bmp", ".dib", ".jpe", ".jp2", ".webp", ".pbm", ".pgm", ".ppm", ".sr", ".ras"<br>

## Optimizations
To improve the algorithm velocity and the reduce the effort, when it analyzes the image it reduces its dimensions (with a coefficent K = DIMENSIONS / 500) and after it finds the points it crops the original image from the two points coordinates multiplied by K.<br>
Also the jump is based on the coefficent K.<br>

### CHANGES
#### new v1.1
Removed some bugs to the cropper script, adapted to work on all platform.<br>
It load the images in grey scale so the distance its a simple difference.<br>
Added the Rotation Algorithm.<br>
Added the text output on a .txt.<br>
Fixed some unicode problem.<br>
#### new v1.2
Removed bugs.<br>
Now the reader will not make a txt file but an Hocr to improve the human correction helpness.<br>
Updated Main.py nd Reader.py<br>
Added Build.py to let you run the script easier<br>