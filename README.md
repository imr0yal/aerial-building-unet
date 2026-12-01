# Building Segmentation from Aerial Images (U-Net)

A U-Net (TensorFlow/Keras) that labels each pixel of an aerial image as building or background, trained on the Inria Aerial Image Labeling dataset (not included).

- About 7,500 image tiles of 384x384 pixels, 10% held out for validation, trained on GPU with early stopping (10 epochs).
- Validation pixel accuracy about 95.8%.
- Mean IoU 0.866 on held-out images (IoU is the main metric because background pixels dominate).

Based on a taught lab session; the training, evaluation and thresholding were run on my own data subset.

## Run

Download the dataset from https://project.inria.fr/aerialimagelabeling/, update the paths in the notebook, and run all cells. Outputs are cleared.
