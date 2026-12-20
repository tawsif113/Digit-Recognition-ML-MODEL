# Handwritten Digit Recognition

A small TensorFlow/Keras project that trains a neural network to recognize handwritten digits using the MNIST dataset, then runs predictions on local digit images.

## Project contents

- `Digit Recognition.ipynb` — notebook for loading MNIST, preprocessing data, training and evaluating the model, saving it, and predicting digits from local images.
- `digits/` — expected input-image directory for the prediction cell. Add files named `digit1.jpg`, `digit2.jpg`, and so on.

## Requirements

The notebook uses:

- Python 3
- TensorFlow
- NumPy
- OpenCV
- Matplotlib

Install the dependencies in your Python environment:

```bash
python -m pip install tensorflow numpy opencv-python matplotlib
```

## Run the notebook

1. Open `Digit Recognition.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Run the cells in order.
3. The notebook downloads the MNIST dataset through Keras, normalizes the images, and trains a sequential neural network.
4. The trained model is saved as `handwritten.model`.
5. The evaluation cell reloads the saved model and evaluates it against the MNIST test set.

## Model

The network contains:

1. A flattening layer for the 28 × 28 input images.
2. Two fully connected hidden layers with 128 units and ReLU activation.
3. A 10-unit softmax output layer, one class for each digit (0–9).

Training uses the Adam optimizer and sparse categorical cross-entropy loss.

## Recorded notebook results

The notebook currently contains an example run with:

- Training accuracy after 10 epochs: approximately **99.44%**
- Test accuracy: approximately **97.50%**
- Test loss: approximately **0.1151**

These are recorded outputs from the notebook, not a guarantee that every run will produce identical results.

## Predict your own digit images

Create a `digits/` directory beside the notebook and place grayscale or color digit images in it, named sequentially:

```text
digits/
├── digit1.jpg
├── digit2.jpg
└── digit3.jpg
```

The prediction cell reads the first image channel, inverts the image, and passes it to the model. For reliable predictions, prepare images to resemble MNIST inputs: a single centered digit, dark background, light foreground, and a 28 × 28 shape.

> Note: The current notebook's custom-image prediction path does not resize or normalize images to 28 × 28 before inference. You may need to preprocess your images to match the MNIST input format.

## Current limitations

- The notebook is the only implementation; there is no standalone application or automated test suite.
- The custom-image inference cell assumes sequential filenames and a pre-existing `digits/` directory.
- The saved model is generated at runtime and is not included in the repository by default.
