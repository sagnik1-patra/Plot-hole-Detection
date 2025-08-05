Plothole Detection using Deep Learning
This project uses a Convolutional Neural Network (CNN) to classify road images as either Normal or containing Potholes. The dataset contains labeled images divided into two categories:

 normal: images of normal roads

 potholes: images of roads with potholes

The trained model is saved as:
C:\Users\sagni\Downloads\Plothole Detection\model.h5

 Dataset Structure
nginx
Copy
Edit
Plothole Detection/
│
├── normal/              # Normal road images
├── potholes/            # Pothole road images
└── model.h5             # Trained CNN model
 How to Use
1. Clone this repo
bash
Copy
Edit
git clone https://github.com/your-username/plothole-detection.git
cd plothole-detection
2. Install requirements
bash
Copy
Edit
pip install tensorflow opencv-python matplotlib
3. Run the Prediction Notebook
Open Plothole_Prediction.ipynb in Jupyter Notebook

Run the cells to:

Train the model (optional if using model.h5)

Predict potholes on random 50 images

Test user-supplied image for pothole presence

4. Provide an image path
To test a specific image:

python
Copy
Edit
img_path = r"C:\Users\sagni\Downloads\Plothole Detection\test_image.jpg"
 Results
Below is a snapshot of the Safety Map, showing the predicted outputs:

![Output Screenshot](safety_map.png)


 Model Architecture
Input: 128x128 RGB images

Layers: Conv2D → MaxPooling → Dropout → Dense

Optimizer: Adam

Loss: Binary Crossentropy

 Accuracy
Achieved high training accuracy (over 90%) on balanced dataset

Evaluated using validation split

📬 Contact
For questions, please contact Sagnik Patra
