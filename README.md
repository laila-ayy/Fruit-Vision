# Fruit-Vision
FruitVision is a computer vision based fruit identificatio n and quality assessment intended to make
fruit identification and visual quality grading more accessible to consumers. The system combines
computer vision and deep learning with a nutritional-information module. A user can capture a fruit
image using a smartphone camera or select an image from the device gallery. The application is
designed to identify one of five supported fruit categoriesapple, banana, mango, papaya and tomato
 The machine-learning workflow was developed in Python using TensorFlow/Keras in Kaggle.
The system uses a twostage model architecture, where the first model identifies the fruit and rejects unr
ecognized categories, while the second model evaluates its quality and assigns an appropriate grade.The
notebook reports 100% fruit-identification accuracy on a 254-image test split and 87.01% qualityclassification accuracy on a separate 254-image test split. These figures are dataset-specific and should
be interpreted with the class distribution and split methodology in mind.
The trained models were exported to TensorFlow Lite, and the notebook verifies that both interpreters
can be loaded. The Android client is described by the project team as Kotlin-based and intended to
support offline model inference. Nutritional information is obtained through an API-backed data
source. The project demonstrates a practical integration of mobile computing, transfer learning and
consumer-facing nutritional information, while recognising that image-only grading cannot establish
internal fruit quality or food safety.
