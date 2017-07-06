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
```clojure
(defn detect-keypoints
  [mat algo]
  (let [fd (FeatureDetector/create algo)
        keypoints (MatOfKeyPoint.)]
    (.detect fd mat keypoints)
    keypoints))

```

```

### Feature description

After features of interest have been detected, they should be described so later they can be matched across different images.(This is often done in the same step as feature detection).

### Registration

Image registration involves matching features in a set of images or using direct alignment methods to search for image alignments that minimize the sum of absolute differences between overlapping pixels. Even after matching features across images, there can still be some outliers(false matches) which must be eliminated in order to successfully stitch image.To estimate a robust model from the data [RANSAC](https://en.wikipedia.org/wiki/Random_sample_consensus) method is used. This method calculates [Fundamental matrix](https://en.wikipedia.org/wiki/Fundamental_matrix_%28computer_vision%29) which is used to relate points from one image to another image.

```clojure

(defn calculate-homography [img-a img-b]
  (let [algos {:surf {:extractor DescriptorExtractor/SURF :detector FeatureDetector/SURF}
               :orb {:extractor DescriptorExtractor/ORB :detector FeatureDetector/ORB}
               :sift {:extractor DescriptorExtractor/SIFT :detector FeatureDetector/SIFT}
               :harris-orb {:extractor DescriptorExtractor/BRIEF :detector FeatureDetector/ORB}}
        matchers {:flann DescriptorMatcher/FLANNBASED, :brute DescriptorMatcher/BRUTEFORCE}
        algo (algos :surf)
        extractor (DescriptorExtractor/create (:extractor algo))
        matcher (DescriptorMatcher/create (matchers :flann))
        img-a-g (blur (convert-to-gray img-a) 5.0)
        img-b-g (blur (convert-to-gray img-b) 5.0)
        kp-a (detect-keypoints img-a-g (:detector algo))
        kp-b (detect-keypoints img-b-g (:detector algo))
        desc-a (Mat.)
        desc-b (Mat.)
        matches (MatOfDMatch.)]
    (.compute extractor img-a kp-a desc-a)
    (.compute extractor img-b kp-b desc-b)
    (.match matcher desc-a desc-b matches)
    (let [good (good-matches matches)
          img-matches (Mat.) 
          good-list (.toList good)
          kp-a-vec (kp-vec kp-a)
          kp-b-vec (kp-vec kp-b)
          good-matches-vec (map #(to-map %) good-list)
          img-points-list-a (map #(.pt (get kp-a-vec (:queryIdx %) )) good-matches-vec)
          img-points-list-b (map #(.pt (get kp-b-vec (:trainIdx %) )) good-matches-vec)
          matK1 (MatOfPoint2f.)
          matK2 (MatOfPoint2f.)]
      (.fromList matK1 img-points-list-a)
      (.fromList matK2 img-points-list-b)

      (Calib3d/findHomography   matK1 matK2 Calib3d/RANSAC 10))))



```
###







