Because this entire project is meant to teach myself OpenCV and OCR, I will be updating this as I go. Explaining how something works helps me better understand what is going on. It also might help me not forget what this is in the future.

## Initial Image Processing
Images should first be converted to gray-scale. A [Gaussian blur](https://en.wikipedia.org/wiki/Gaussian_blur) is a way to [smooth an image](https://docs.opencv.org/master/d4/d13/tutorial_py_filtering.html) and is added to reduce detail and image noise which helps with edge detection. [Adaptive thresholding](https://homepages.inf.ed.ac.uk/rbf/HIPR2/adpthrsh.htm) is added to further held find the edges of the sudoku grid. Adaptive threshold bases the changes on the pixels around it while binary threshold is a uniform change across the entire image. 

![Gray-scale, Gaussian, Adaptive threshold](https://github.com/ottter/sudoku/blob/master/images/readme/gray-gaus-adaptivethres.png)
(Left to right: Gray-scale, Gaussian blur, Adaptive threshold)

`img = cv2.dilate(img, kernel=np.array([[0, 0, 0], [0, 1, 0], [0, 0, 0]], np.uint8), iterations=1)`

Dilation is also in the code, but not used. I did not notice much of an improvement when adding it to the example image. I decided to leave it there just in case it is useful later on. Creating a larger `+`-shaped array causes the example images I used to look a bit strange. Some of the other solvers I looked at had toggles for dilation, which I might consider.

## Finding Contours
[Contours](https://docs.opencv.org/3.3.0/d4/d73/tutorial_py_contours_begin.html) help find the largest uninterrupted edges within the image. Because of the shape of the Sudoku grid, this is pretty straight forward. Below are two methods I found that accomplish this. It is too soon to tell which will end up being better, but it can be seen in the uncropped image, the left method picks up a secondary puzzle while the right only shows the largest contour found.
`    img = cv2.cvtColor(img, cv2.COLOR_GRAY2RGB)
    img = cv2.drawContours(img, contours, -1, (0, 0, 255), 3)`

![contours](https://github.com/ottter/sudoku/blob/master/images/readme/contours.png)

![largest contour block](https://github.com/ottter/sudoku/blob/master/images/readme/largest-block.png)

## Warping the contour
After determining the largest contour, it will grab the coordinates of the four corners and use that to warp the image to appear like it is looking straight on. 

`matrix = cv2.getPerspectiveTransform(corner1, corner2)` &
`output = cv2.warpPerspective(original, matrix, (width,height))`

This way it will be able to easily read the numbers in the puzzle. [images/sudoku-1](https://github.com/ottter/sudoku/blob/master/images/sudoku-1.jpg) picks up the bottom corner of the first row for some reason which I will have to figure out at some point.

![Warped image](https://github.com/ottter/sudoku/blob/master/images/readme/original-final.png)


