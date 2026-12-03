Comparing Deep Learning Object Detection Models on Cat Images

PROJECT OVERVIEW

This project uses three pretrained deep learning algorithms from the computer vision domain to detect objects in a set of images, and compares their performance in terms of:
- Time: how long each model takes to process an image
- Objects detected: how many objects (and specifically cats) each model finds
- Probabilities: the confidence score each model assigns to its detections

It also extracts additional image features without deep learning (dominant colors, brightness, contrast, edge density, and cat faces) and explains why they are useful.

All code is in a single Jupyter notebook (object-detection.ipynb), with comments on each step and all printed outputs and charts saved in the file. The main result tables are also saved as CSV files (described below).


MODELS COMPARED

1. YOLOv8n (Ultralytics): a one-stage detector; the smallest and fastest YOLOv8 version.
2. Faster R-CNN with ResNet-50 FPN (torchvision): a two-stage detector that first proposes regions and then classifies them.
3. SSD300 with VGG16 (torchvision): an older one-stage "single shot" detector.

All three models are pretrained on the COCO dataset (80 everyday object classes, including "cat"). The same confidence threshold (0.5) is applied to every model, and each model gets a warm-up run before timing, so the comparison is fair.


IMAGES USED (NOT INCLUDED IN THIS REPOSITORY)

The images are not uploaded to this repository. To reproduce the analysis, collect your own:

- How many: at least 10 images (this analysis used 11).
- Format: JPG or PNG only. WebP, AVIF, and HEIC files will not load, so convert them first (for example, on a Mac: open in Preview, then File > Export > JPEG).
- What type: photos of cats, chosen for variety so the differences between models show up:
    - different fur colors and patterns (tabby, orange, white, gray)
    - kittens and adult cats
    - at least one photo with multiple cats (tests counting)
    - unusual poses (lying upside down, curled up, eyes closed), which are harder to detect
    - other objects or people in the frame (furniture, a hand, a sofa)
    - indoor and outdoor settings, with blurred and busy backgrounds
    - several cats facing the camera (needed for the cat-face detector)
- Where to get them: free-license stock photo sites such as Unsplash (unsplash.com) or Pexels (pexels.com).
- Where to put them: a folder named exactly "images" in the same folder as the notebook.


HOW TO RUN

1. Download or clone this repository.
2. Create a folder named "images" next to the notebook and add your images (see above).
3. Open object-detection.ipynb in Jupyter Notebook (Python 3.9 or newer; developed with Python 3.13).
4. Run the first cell to install the required packages (also listed in requirements.txt), then restart the kernel (Kernel > Restart).
5. Run the remaining cells in order, or use Kernel > Restart & Run All.
   - The pretrained model weights download automatically the first time (a few hundred MB).
   - The code runs on a CPU; a GPU is used automatically if one is available.
   - Running the notebook recreates all four CSV files in the same folder.

Important: use OpenCV version 4 (install with: pip install "opencv-python<5"). The Haar cascade cat-face detector used in Part A(ii) is not included in OpenCV 5.


WHAT THE NOTEBOOK DOES

1. Setup: imports libraries and sets the device and confidence threshold.
2. Load images: finds every JPG and PNG in the images folder.
3. Run the detectors: runs YOLOv8n, Faster R-CNN, and SSD300 on every image and records time, number of objects, number of cats, object labels, and average and maximum confidence.
4. Compare: builds a per-image results table, a summary table by model, and a cats-per-image comparison, and saves each one as a CSV file.
5. Visual check: displays YOLOv8 bounding boxes on sample images.
6. Extra features (no deep learning), saved as a CSV file:
   - Resolution: image size in pixels
   - Dominant colors: k-means clustering of pixel colors (captures fur and background color)
   - Brightness and contrast: the mean and spread of grayscale pixel values
   - Edge density: the share of edge pixels (Canny edge detection), a measure of clutter and sharpness
   - Cat faces: OpenCV's pretrained Haar cascade frontal cat-face detector
7. Color swatches: shows each image next to its three dominant colors.


OUTPUT FILES (CSV)

The notebook saves four CSV files so the results can be opened in Excel or reused in other analyses.

1. detection_results.csv: the full per-image results, with one row for each model on each image (33 rows = 3 models x 11 images). Columns:
   - model: which detector was used
   - image: the image file name
   - time_s: inference time in seconds
   - n_objects: total number of objects detected
   - n_cats: number of cats detected
   - objects: the labels detected, with counts (for example, "cat x1, couch x1")
   - avg_conf: average confidence (probability) of the detections
   - max_conf: highest confidence among the detections

2. detection_summary.csv: one row per model, summarizing performance across all images. Columns:
   - avg_time_s: average inference time per image
   - total_objects: total objects detected across all images
   - total_cats: total cats detected across all images
   - avg_objects_per_image: average number of objects per image
   - avg_confidence: average confidence across images

3. cats_by_image.csv: a side-by-side comparison of how many cats each model detected in each image (rows = images, columns = models). This makes it easy to spot where models disagree, such as missed or over-counted cats.

4. image_features.csv: the Part A(ii) features for each image (one row per image). Columns:
   - image: the image file name
   - resolution: width x height in pixels
   - dominant_colors: the three main colors as hex codes, largest first
   - brightness: mean grayscale value (0 = black, 255 = white)
   - contrast: standard deviation of grayscale values
   - edge_density: share of pixels that are edges (0 to 1)
   - cat_faces: number of frontal cat faces detected


RESULTS SUMMARY

Run on a Mac, CPU only, with 11 cat images (from detection_summary.csv).

YOLOv8n: 0.049 seconds per image on average, 12 objects detected, 10 cats, average confidence 0.730
SSD300: 0.188 seconds per image on average, 13 objects detected, 11 cats, average confidence 0.896
Faster R-CNN: 1.043 seconds per image on average, 22 objects detected, 15 cats, average confidence 0.908

Key findings:
- YOLOv8n was about 20 times faster than Faster R-CNN but had the lowest confidence, and it misclassified an upside-down cat as a "dog."
- Faster R-CNN detected the most objects with the highest confidence, but over-counted cats in some images (visible in cats_by_image.csv).
- SSD300 offered the best balance and was the only model to count the two-cat photo correctly.
- Extra features (from image_features.csv): the cat-face detector found faces in 7 of 11 images (it missed cats that were upside down, had their eyes closed, or were in a group), and edge density clearly separated portrait shots with blurred backgrounds (0.005 to 0.016) from busy indoor scenes (about 0.11).

Why the extra features are useful: dominant colors can auto-tag pet photos by fur color (for example, for adoption sites or pet retailers), brightness and contrast can flag low-quality images before analysis, and face detection plus edge density can help choose well-framed, front-facing photos for listings.


REPOSITORY CONTENTS

- object-detection.ipynb: full code with comments and printed outputs
- requirements.txt: the Python packages needed
- detection_results.csv: per-image results for each model
- detection_summary.csv: summary comparison by model
- cats_by_image.csv: number of cats detected per image by each model
- image_features.csv: extra image features extracted without deep learning


TOOLS AND LIBRARIES

Python, Jupyter Notebook, PyTorch, torchvision, Ultralytics YOLOv8, OpenCV, scikit-learn, pandas, NumPy, Matplotlib
