# SEC-DIP-19AI406-License-Plate-Detection-
## Aim
To detect the license plate of a vehicle using Python and OpenCV without using the Haar Cascade classifier.
## Software Required
1. Python 3.x
2. Jupyter Notebook
3. OpenCV library
4. Matplotlib library
## Algorithm
1. Start the program.
2. Import OpenCV and Matplotlib libraries.
3. Read the input vehicle image.
4. Convert the image into grayscale.
5. Apply bilateral filtering to reduce noise.
6. Apply Canny edge detection to identify edges.
7. Find contours in the image.
8. Identify rectangular regions using contour approximation.
9. Draw a green rectangle around the detected plate region.
10. Crop and save the detected license plate.
11. Display the original and detected images.
12. Stop the program.
## Code



## Name: Mahema A
## Department: AIDS


```

# Step 1: Import libraries
import cv2
import matplotlib.pyplot as plt

# Step 2: Read input image
img = cv2.imread("image1.png")

if img is None:
    print("Image not found!")

else:
    # Step 3: Convert to grayscale
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

    # Step 4: Apply bilateral filter
    filtered = cv2.bilateralFilter(gray, 11, 17, 17)

    # Step 5: Apply edge detection
    edges = cv2.Canny(filtered, 30, 200)

    # Step 6: Find contours
    contours, _ = cv2.findContours(
        edges,
        cv2.RETR_TREE,
        cv2.CHAIN_APPROX_SIMPLE
    )

    # Step 7: Sort contours by area
    contours = sorted(
        contours,
        key=cv2.contourArea,
        reverse=True
    )

    # Step 8: Find rectangular plate region
    detected = img.copy()
    plate_found = False

    for contour in contours:
        approx = cv2.approxPolyDP(
            contour,
            0.02 * cv2.arcLength(contour, True),
            True
        )

        if len(approx) == 4:
            x, y, w, h = cv2.boundingRect(approx)
            ratio = w / float(h)

            if 2.0 < ratio < 6.0 and w > 80:
                cv2.rectangle(
                    detected,
                    (x, y),
                    (x+w, y+h),
                    (0, 255, 0),
                    3
                )

                plate = img[y:y+h, x:x+w]
                cv2.imwrite("detected_plate.jpg", plate)

                plate_found = True
                print("License plate detected!")
                break

    if not plate_found:
        print("No plate detected. Try another image.")

    # Step 9: Display results
    plt.figure(figsize=(12, 5))

    plt.subplot(1, 2, 1)
    plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
    plt.title("Original Image")
    plt.axis("off")

    plt.subplot(1, 2, 2)
    plt.imshow(cv2.cvtColor(detected, cv2.COLOR_BGR2RGB))
    plt.title("Detected Plate")
    plt.axis("off")

    plt.show()
```
## Output

<img width="1920" height="1080" alt="Screenshot (407)" src="https://github.com/user-attachments/assets/b7fe5abd-e693-4aae-91a1-b5a83961d206" />




5. Result
Thus, the license plate detection was successfully performed using Python and OpenCV through image processing techniques without using a Haar Cascade XML file.

