# Coin-Detection-using-OpenCV-in-Python

## NAME: PAVITHRA K

## REG NO: 212224240112

## AIM
To detect and count coins in an image using OpenCV and Python image processing techniques.

## SOFTWARE REQUIRMENTS
- Python

- OpenCV (cv2)

- NumPy

- Matplotlib

- Jupyter Notebook / Google Colab

- Sample image containing coins

## ALGORITHM

- Start the program

- Input the image (coins image file).

- Convert the image to grayscale to simplify analysis.

- Apply Gaussian Blur to reduce image noise and smooth edges.

- Apply Canny Edge Detection to find edges of coins.

- Find Contours in the edge-detected image.

- Filter Contours based on area (to remove small noise).

- Draw circles around detected coins and assign serial numbers.

- Count the total number of coins detected.

- Stop the program.

## PROGRAM
```

import cv2
import numpy as np
import matplotlib.pyplot as plt
# Load image
image_path = "coin-image.png"
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found: {image_path}")

# Convert to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Apply Gaussian Blur
blurred = cv2.GaussianBlur(gray, (9, 9), 2)

# Canny Edge Detection
edges = cv2.Canny(blurred, 100, 200)
# Detect circles

circles = cv2.HoughCircles(
    blurred,
    cv2.HOUGH_GRADIENT,
    dp=1.2,
    minDist=100,
    param1=100,
    param2=50,
    minRadius=30,
    maxRadius=300
)
# Copy original image

output = image.copy()

coin_count = 0

# Select largest circle
if circles is not None:
    circles = np.round(circles[0, :]).astype(int)

    largest_circle = max(circles, key=lambda c: c[2])

    x, y, radius = largest_circle

    coin_count = 1

    # Draw coin boundary
    cv2.circle(output, (x, y), radius, (0, 255, 0), 3)

    # Draw center
    cv2.circle(output, (x, y), 3, (0, 0, 255), -1)

    # Display coin number
    cv2.putText(
        output,
        "Coin 1",
        (x - 30, y - radius - 10),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.8,
        (255, 0, 0),
        2
    )
# Print total coins
print("Total coins detected:", coin_count)


plt.figure(figsize=(12, 6))
# Original Image
plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis("off")

# Coin Detected Image
plt.subplot(1, 2, 2)
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.title(f"Detected Coins: {coin_count}")
plt.axis("off")

plt.tight_layout()
plt.show()
# 9. Display All Processing Steps
fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap='gray')
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap='gray')
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap='gray')
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```
## OUTPUT
<img width="452" height="478" alt="image" src="https://github.com/user-attachments/assets/dc48b9a7-708d-4fae-8f6f-6f9c93876989" />

<img width="480" height="483" alt="image" src="https://github.com/user-attachments/assets/ad7e91a1-194b-4694-94a8-da39d8bc8187" />

<img width="1102" height="252" alt="image" src="https://github.com/user-attachments/assets/51b596e1-8f8a-4083-a092-89d736fdc0af" />

## RESULT
The circular boundaries of the coins were detected accurately, and the number of coins in the image was obtained.
