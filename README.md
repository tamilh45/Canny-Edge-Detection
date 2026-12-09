# Canny-Edge-Detection

## Aim:

To implement the Canny Edge Detection algorithm using Python and OpenCV to identify and detect edges, boundaries, and important details in a sample image.

---

## Software Required:
- Anaconda - Python 3.7
- Jupyter Notebook (for interactive development and execution)
---

## Algorithm:

**Step 1:**

Import the required libraries: OpenCV, NumPy and Matplotlib.

**Step 2:**

Read the input image using cv2.imread().

**Step 3:**

Convert the input image into a grayscale image using cv2.cvtColor().

**Step 4:**

Apply Gaussian Blur to remove noise and smooth the image.

**Step 5:**

Apply the Canny Edge Detection algorithm using cv2.Canny().

**Step 6:**

Set suitable lower and upper threshold values (100 and 200).

**Step 7:**

Display the original image and the detected edge image using Matplotlib.

**Step 8:**

Change threshold values to observe their impact on edge detection.

---

## Program:
---

## Developed by 
### Tamil Pavalan M
### 212223110058

```
i) Canny Edge Detection algorithm using Python and OpenCV on a sample image to detect edges and boundaries.

import cv2
import matplotlib.pyplot as plt
img = cv2.imread('myphoto.png',cv2.IMREAD_GRAYSCALE)
blurred =cv2.GaussianBlur(img, (5,5),0)
edges = cv2.Canny(blurred, 50, 150) 
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()

ii)Share the Python code or any other programming language used, and discuss the detected edges.

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Read the input image
image = cv2.imread('myphoto.png')

# Convert BGR image to RGB
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# Convert image to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Apply Gaussian Blur to reduce noise
blur = cv2.GaussianBlur(gray, (5, 5), 0)

# Apply Canny Edge Detection
edges = cv2.Canny(blur, 100, 200)

# Display the results
plt.figure(figsize=(12, 5))

plt.subplot(1, 3, 1)
plt.imshow(image_rgb)
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(gray, cmap='gray')
plt.title('Grayscale Image')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(edges, cmap='gray')
plt.title('Canny Edge Detection')
plt.axis('off')

plt.tight_layout()
plt.show()

iii) Impact of Different Parameter Settings The Canny algorithm mainly uses two threshold values: Lower Threshold and Upper Threshold.

Effect of Different Threshold Values
------------------------------------
Thresholds	Impact on Result
----------------------------
30, 80	    Detects more edges, including noise.
50, 150	    Detects more details with moderate sensitivity.
100, 200	Produces clear and balanced edges.
150, 250	Detects fewer and stronger edges.
200, 300	Detects only prominent edges.
 
```
## Output:

<img width="731" height="426" alt="download" src="https://github.com/user-attachments/assets/767ef341-47d0-49ef-8540-afb4c7af0212" />


<img width="1154" height="500" alt="download" src="https://github.com/user-attachments/assets/b6d084de-2d90-4492-8a39-d275a170b801" />

---

## Result: 
Thus, the Canny Edge Detection algorithm was successfully implemented using Python and OpenCV, and the edges of the input image were detected.

---
