Welcome to the Scan-App-Python wiki!

#Here are some useful python program tips
##### 1. Parse the arguments from command line
Package: argparse

Example:
```python
# Import package
import argparse

# Construct the argument parser
ap = argparse.ArgumentParser()
ap.add_argument("-v","--video",
                help = "Patht o the (optional) video file")
args = vars(ap.parse_args())
video = args['video']
```



