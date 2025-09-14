# LLM Next Word Prediction

This project implements a language model for next word prediction using PyTorch. The model is trained on a dataset of text to learn the patterns and structures of language, enabling it to predict the next word in a given context.

## Project Structure

- **LLM_Train_Test_Pred_For_Next_Word_Prediction.ipynb**: A Jupyter Notebook containing the implementation for training and testing the language model. It includes code for data loading, model definition, training, and evaluation.
  
- **the-verdict.txt**: This file contains the raw text data used for training the language model.

- **README.md**: Documentation for the project, including an overview, setup instructions, and usage guidelines.

## Setup Instructions

1. **Clone the Repository**: 
   ```bash
   git clone <repository-url>
   cd llm-next-word-prediction
   ```

2. **Install Dependencies**: 
   Make sure you have Python and pip installed. Then, install the required packages:
   ```bash
   pip install torch tiktoken
   ```

3. **Download the Dataset**: 
   Ensure that `the-verdict.txt` is present in the project directory. This file contains the text data for training.

## Usage Guidelines

1. Open the Jupyter Notebook `LLM_Train_Test_Pred_For_Next_Word_Prediction.ipynb` in your Jupyter environment.

2. Follow the instructions in the notebook to load the data, train the model, and evaluate its performance.

3. You can modify the training parameters and model architecture as needed to experiment with different configurations.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.