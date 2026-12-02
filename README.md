# SoundImpact
Identifying Object Materials Using Impact Sounds and Machine Learning
CSI 5170/4170  
Oakland University, Fall 2026

## About the Project
For this project, I wanted to see if machine learning could identify what an object is made of just by listening to the sound it makes when dropped. I focused on three materials: metal, plastic, and wood.

## Dataset
I collected my own dataset using 24 different household objects, with 8 objects for each material. Each object was dropped 10 times, giving me a total of 240 sound samples. I separated the recordings into individual audio clips and extracted audio features using Librosa.

## Machine Learning
I used K-Nearest Neighbors (KNN) and Random Forest to classify the sounds. I tested both algorithms with basic audio features and then with MFCCs added to see if they made a difference. I used 75% of the objects for training and validation and 25% for testing. The objects in the test set were not used during training.

## Results

| Model | Test Accuracy |
|---|---:|
| Baseline | 33.33% |
| KNN (Basic) | 45.00% |
| Random Forest (Basic) | 46.67% |
| KNN (Basic + MFCC) | 45.00% |
| Random Forest (Basic + MFCC) | 65.00% |

Random Forest with MFCCs had the highest test accuracy. Wood was the easiest material to identify, while metal and plastic were often confused with each other. The results could potentially be improved by collecting more objects and recording in a more controlled environment.

## Files
- `raw_audio/` - Original recordings
- `processed_audio/` - Individual sound clips
- `models/` - Saved machine learning models
- `results/` - Results and graphs
- `SoundImpact.ipynb` - Project notebook
- `metadata.csv` - Dataset information
- `features.csv` - Extracted audio features

## How to Run
Install the required libraries:

`pip install numpy pandas matplotlib librosa soundfile scipy scikit-learn imageio-ffmpeg joblib jupyter`

Open `SoundImpact.ipynb` in Jupyter Notebook or VS Code and run the cells in order.
## Dataset License

CC BY 4.0
