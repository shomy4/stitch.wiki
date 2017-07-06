# Stitch App

## Short Description

Stitch is application used for stitching aerial images. This application can be considered to be prototype as it is still in it's infancy stage.

## Practical Usage

The aim of stitching aerial images is to establish current state of terrain which has its usage in construction, agriculture, for the needs of Real Estate Cadaster and so on.

## Process of stitching 

Process of stitching consists of several stages.
* Feature detection
* Feature description
* Registration
* Alignment
* Blending

### Feature detection

First step of stitching is detection of features of interest. This means finding those pixels in image which are most distinguishable from it's neighbours.
There are several interesting algorithms for this purpose as [SIFT](https://en.wikipedia.org/wiki/Scale-invariant_feature_transform), [SURF](https://en.wikipedia.org/wiki/Speeded_up_robust_features), [ORB](https://en.wikipedia.org/wiki/Oriented_FAST_and_rotated_BRIEF) and so on. This application supports usage of all named algorithms.

### Feature description

After features of interest have been detected, they should be described so later they can be matched across different images.(This is often done in the same step as feature detection).

### Registration

Image registration involves matching features in a set of images or using direct alignment methods to search for image alignments that minimize the sum of absolute differences between overlapping pixels. Even after matching features across images, there can still be some outliers(false matches) which must be eliminated in order to successfully stitch image.To estimate a robust model from the data [RANSAC](https://en.wikipedia.org/wiki/Random_sample_consensus) method is used.







