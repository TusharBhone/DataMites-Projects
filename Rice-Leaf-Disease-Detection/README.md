# Rice Leaf Disease Detection using CNN

DataMites Certified Data Scientist capstone (PRCP-1001).

## Project overview

This project uses a convolutional neural network to classify rice leaf images into three disease categories:

- Bacterial leaf blight
- Brown spot
- Leaf smut

The notebook covers image analysis, preprocessing, a basic CNN, an augmented CNN, model comparison and final test evaluation.

## Dataset

The [UCI Rice Leaf Diseases dataset](https://archive.ics.uci.edu/dataset/486/rice+leaf+diseases) contains 120 photographs, 40 for each disease. The images match the class names and counts described by DataMites. The original DataMites ZIP was unavailable for a file-by-file comparison.

Source: Shah, J., Prajapati, H., & Dabhi, V. (2017). Rice Leaf Diseases [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5R013. Licensed under CC BY 4.0.

## Technologies

Python, NumPy, pandas, Matplotlib, Pillow, scikit-learn and TensorFlow/Keras.

## How to run

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload RiceLeaf.ipynb.
3. Choose Runtime → Run all. If the dataset download fails, upload your rice+leaf+diseases.zip using the Files panel.
4. Review the results and download the executed notebook.

The notebook uses the actual dataset for its saved analysis and split outputs. CNN results are generated when the training cells run.

## Project structure

- RiceLeaf.ipynb — Complete analysis and CNN experiment.
- README.md — Project overview.
- requirements.txt — Required Python libraries.

The dataset and trained model are excluded from the GitHub folder. Running the notebook saves the selected model as rice_leaf_model.keras.

## Limitations

This experiment covers a small collection of images with three disease labels. More independent field photos are needed before real-world use.
