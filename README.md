# Fashion Item Classifier

This project implements a Convolutional Neural Network (CNN) to classify fashion items using the Fashion MNIST dataset. The model is trained to recognize 10 different categories of clothing and accessories.

## Dataset

The project uses the [Fashion MNIST dataset](https://github.com/zalandoresearch/fashion-mnist), which consists of 70,000 grayscale images of 28x28 pixels, divided into 60,000 training images and 10,000 test images. The dataset includes 10 classes:

- 0: T-shirt/top
- 1: Trouser
- 2: Pullover
- 3: Dress
- 4: Coat
- 5: Sandal
- 6: Shirt
- 7: Sneaker
- 8: Bag
- 9: Ankle boot

## Model Architecture

The CNN model consists of the following layers:

- Conv2D (32 filters, 3x3 kernel, ReLU activation)
- MaxPooling2D (2x2 pool size)
- Conv2D (64 filters, 3x3 kernel, ReLU activation)
- MaxPooling2D (2x2 pool size)
- Flatten
- Dense (128 units, ReLU activation)
- Dense (10 units, Softmax activation)

The model is compiled with the Adam optimizer and categorical cross-entropy loss.

## Installation

1. Clone this repository:
   ```
   git clone https://github.com/Himanshu-Vishwakarma-GH/fashion-cnn.git
   cd fashion-cnn
   ```

2. Install the required dependencies:
   ```
   pip install tensorflow numpy
   ```

   Note: TensorFlow will automatically download the Fashion MNIST dataset when the notebook is run.

## Usage

### Running the Notebook

1. Open the `fashion_cnn.ipynb` notebook in Jupyter Notebook or JupyterLab.
2. Run all cells to train the model and save it as `fashion_model.h5`.

### Loading the Pre-trained Model

If you have the saved model file `fashion_model.h5`, you can load it for inference:

```python
from tensorflow.keras.models import load_model

model = load_model('fashion_model.h5')
```

## Training

The model is trained for 5 epochs with a validation set. You can modify the number of epochs in the notebook for better performance.

## Results

After training, the model achieves reasonable accuracy on the Fashion MNIST test set. The exact accuracy may vary depending on the training run.

## Files

- `fashion_cnn.ipynb`: Jupyter notebook containing the complete implementation
- `fashion_model.h5`: Saved trained model (generated after running the notebook)
- `README.md`: This file

## Contributing

Feel free to fork this repository and submit pull requests with improvements.

## License

This project is open-source and available under the MIT License.
