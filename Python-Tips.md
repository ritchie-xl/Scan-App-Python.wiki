Welcome to the Scan-App-Python wiki!

###Here are some useful python programming tips for Generic/Computer Vision purpose
##### 1. Parse the arguments from command line
Package: argparse

Example:
```python
# Import package
import argparse
# Construct the argument parser
ap = argparse.ArgumentParser()
# Add parser options
ap.add_argument("-v","--video",help = "Patht o the (optional) video file")
# Parse the argument
args = vars(ap.parse_args())
# Access the argument's value
video = args['video']
```
#####2. Read and show the image
```python
import cv2
# Load the image path
path = "path/to/the/image"
# Read the image
cv2.imread(path)
# Show the image
cv2.imshow("Original",path)
# Wait for user input to stop  the program
cv2.waitKey(0)
cv2.destroyAllWindowns()
```



