# Locating-Bacterial-Flagellar-Motors-2025

This is my code from the kaggle competition for locating bacterial motors in May 2025. 

Feel free to copy or use as is.

Modifies a swinUNETR medical image segmentation model and maps its outputs to a guassian heatmap.

From this heatmap, I use the maximum value of the distribution (highest probability) as the prediction.
