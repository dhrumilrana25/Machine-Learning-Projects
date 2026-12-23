![Machine learning projects](cover.svg)

# Machine learning projects

Five experiments in classification, computer vision and desktop automation. Start with Iris for a short classification notebook, or jump to the camera demos if you want to see a model interact with a live feed.

## Choose an experiment

| Project | What to look for | Input |
| --- | --- | --- |
| [Iris classification](Iris%20Flower%20Classification/Iris_Flower_Classification.ipynb) | Compare support vector classification, logistic regression and a decision tree on the same flowers. | [Iris CSV](Iris%20Flower%20Classification/Iris%20Flower%20-%20Iris.csv) |
| [Spam detection](Spam%20Email%20Detection/Spam_Email_Detection.ipynb) | Follow text through tokenization, stemming and TF–IDF. Compare Gaussian, multinomial and Bernoulli Naive Bayes. | [Mail CSV](Spam%20Email%20Detection/mail_data.csv) |
| [Handwritten digits](Neural%20Network%20for%20Handwritting/Neural_Network_%28Handwritten_Recognition_%29.ipynb) | Train a dense Keras network and compare validation performance over 25 epochs. | MNIST via Keras |
| [Hand volume control](GestureControl/VolumeUpDown.py) | Turn the distance between hand landmarks into volume key presses. | Webcam and system audio |
| [Object detection](Object%20Detection/real_time_object_detection.py) | Inspect how OpenCV turns YOLOv3 outputs into labeled boxes. | Webcam and external weights |

## Run the notebooks

In a fresh Python environment, start JupyterLab from the repository root.

```sh
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn
python -m jupyter lab
```

Open each notebook in its original folder so relative CSV paths resolve.

* **Spam detection** also needs `nltk`. Run the tokenizer download cell. If NLTK asks for `punkt_tab`, download that resource in the same environment. Compare the printed confusion matrices because the final summary table uses fixed numbers.
* **Handwritten digits** also needs `tensorflow`. The first call to `keras.datasets.mnist.load_data()` downloads the dataset.

For a stricter spam benchmark, split messages before fitting TF–IDF. The current notebook fits the vocabulary before splitting, so the test text influences feature selection.

## Run the camera demos

Both scripts use the default webcam and a local display. Press **Esc** with the preview window focused to quit.

**Volume control** sends real system volume key presses every time it detects a hand. Start with low volume and use a MediaPipe version that exposes `mp.solutions.hands`.

```sh
python -m pip install opencv-python mediapipe pyautogui
python GestureControl/VolumeUpDown.py
```

**Object detection** requires a matching `yolov3.weights` file from the model publisher. Place it next to the included [configuration](Object%20Detection/yolov3.cfg) and [class names](Object%20Detection/coco.names). The script loads YOLOv3 even though the directory also contains MobileNet files.

```sh
python -m pip install opencv-python numpy
cd "Object Detection"
python real_time_object_detection.py
```

---

[Dhrumil Rana](https://github.com/dhrumilrana25) · [Portfolio](https://dhrumilrana25.github.io/) · [More projects](https://dhrumilrana25.github.io/#projects)
