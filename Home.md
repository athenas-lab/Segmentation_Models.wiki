Visual Segmentation groups the pixels of an image or points in a 3D point cloud based on the object classes. Visual segmentation includes image segmentation, video segmentation, and 3D (point cloud) segmentation. Segmentation models typically output one or more masks, along with the class predictions, depending on the type of segmentation. 

## Types of Segmentation

  - ### Semantic segmentation (SS)

Semantic segmentation involves per-pixel classification where a single mask is output for each image and each pixel in output map is labeled with a class label that indicates the most likely class that the pixel in the original image belongs to. The classification may be binary (foreground/background) in which case the masks are binary, or in the case of multi-class classification, typically RGB masks are output. Deep learning models for semantic image segmentation are typically trained in a supervised manner through loss functions, such as, binary cross-entropy (in case of binary classes), categorical cross-entropy, and dice loss. 

  - ### Instance segmentation (IS)

Instance segmentation models distinguish between instances of the same class. Since the number of instances may vary in each image, pixel classification is not suitable since it outputs a single mask and assigns a static label to each pixel. Hence, most of the IS models generate multiple masks per image and predict the class that the region in the mask belongs to. IS can be regarded as an extension of object detection and as such, object detection models like DETR can be extended to include a segmentation head that predicts the mask for each bounding box output by the detection module. IS models are typically trained with a combination of classification loss and mask loss.

  - ### Panoptic segmentation

Combines semantic and instance segmentation. 

## Segmentation Models
- ### [Image Segmentation](https://github.com/athenas-lab/Segmentation_Models/wiki/2.-Image-Segmentation)

- ### Video Segmentation
Video segmentation models output temporal masks, which requires tracking the objects across frames of the video.

- ### Point Cloud Segmentation
3D segmentation models group points based on the classes. 



