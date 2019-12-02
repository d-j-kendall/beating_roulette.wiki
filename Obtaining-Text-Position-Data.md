You can extract position data from roulette videos by running inference on the data.

## Prerequisites
* You may need to train specifically annotated data on your specific wheel, see the [training section](https://github.com/dkendall100/beating_roulette/wiki/Training-Yolo-Tutorial)

* The wheel used for this project is an [amazon purchased wheel](https://www.amazon.com/Brybelly-Casino-Deluxe-Roulette-Mahogany/dp/B00WGAK9ZI/ref=sr_1_4?keywords=roulette%2Bwheel&qid=1567563364&s=gateway&sr=8-4&th=1&psc=1)

* You can download these [weights](https://drive.google.com/file/d/1-A07gVaBp2O5nO9MP9bwUZaHqkRVlUzx/view?usp=sharing) or use your own.

* Make sure to checkout `master` on my fork of [Ultralytics YoloV3](https://github.com/dkendall100/yolov3)

## Running Inference
Then run this command on the directory, specific video, or webcam. 
### Command
`python detect.py --data data/br_Ball.data --conf-thres 0.75 --nms-thres 0.2 --cfg cfg/br_roulette_tiny3L.cfg --weights ~/path/to/weights --save-txt --source /path/to/dir/or/file --output /output/file/with/bounding/boxes.MP4`
### With Webcam
If you would like to use the webcam

`--source 0`

## Output Data
Now you will have two files in the specified output directory both with the same name, but different extensions

```
video.MP4
video.MP4.txt
```
### Example Data

```
[{"cls":1,"cnf":"0.99","x":873.5,"y":584.0}]
[{"cls":0,"cnf":"0.95","x":878.0,"y":94.0},{"cls":1,"cnf":"0.97","x":876.5,"y":579.0}]
[{"cls":0,"cnf":"0.54","x":1153.0,"y":809.5},{"cls":0,"cnf":"0.91","x":916.0,"y":118.0},{"cls":1,"cnf":"1.00","x":879.0,"y":574.0}]
[]
```
### Interpreting Data
Empty arrays `[]` imply no detections were made in that frame
* **cls**: 0 and 1 are ball and zero respectivly
* **cnf**: is confidence of class detection
* **x,y**: define center point of generated bounding box