Next Word Generator Using RNN
Project Overview
This project implements a next-word prediction and text-generation workflow using Python and TensorFlow/Keras. Given an initial seed phrase, the model predicts a likely next word and repeatedly appends predictions to generate a longer text sequence.

The notebook demonstrates text preprocessing, tokenization, sequence preparation, neural-network training, prediction, and saving the trained model and tokenizer.
Project Workflow
1. Load the quote dataset from qoute_dataset.csv.
2. Convert text to lowercase.
3. Remove punctuation.
4. Tokenize the text using the Keras Tokenizer.
5. Convert text into integer sequences.
6. Create input sequences and next-word target labels.
7. Pad input sequences to a common length.
8. One-hot encode target labels.
9. Build and train a neural network.
10. Predict the next word from a seed phrase.
11. Generate text by repeatedly predicting and appending the next word.
12. Save the trained model and preprocessing objects.
Model Implementation
The notebook currently creates a model with these layers:
- Embedding: learns vector representations for token IDs.
- SimpleRNN: processes the input sequence.
- Dense with softmax: predicts a probability distribution over the vocabulary.
Implementation note: Although the notebook variable is named lstm_model, the recurrent layer in the supplied code is SimpleRNN, not LSTM. The implementation is therefore a SimpleRNN-based next-word generator. Update the model layer and this description if you later replace it with an actual LSTM layer.
Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
Repository Structure
Next-word-Generator/
├── Next_word_Generator_using_RNN.ipynb
├── qoute_dataset.csv
├── README.md
├── requirements.txt
└── .gitignore
The notebook also creates these artifacts when the relevant cells are run:
- lstm_model.h5 — saved trained model
- tokenezer.pkl — saved tokenizer (filename as written in the notebook)
- max_len.pkl — saved maximum sequence length
These generated files are not required to be committed if they can be recreated by running the notebook. If you want to distribute a ready-to-use trained model, include the model and preprocessing artifacts deliberately and document how to load them.
Dataset
The notebook expects a CSV file named qoute_dataset.csv in the notebook's working directory. It reads the text from a column named quote.

The dataset file was not included with the uploaded notebook. Add the dataset to the repository if you have permission to share it, or provide a link and instructions for obtaining it.
Installation
Clone the repository:
git clone https://github.com/<your-github-username>/<your-repository-name>.git
cd <your-repository-name>
Create and activate a virtual environment (optional but recommended):
python -m venv .venv
Windows PowerShell:
.venv\Scripts\Activate.ps1
Install dependencies:
python -m pip install --upgrade pip
pip install -r requirements.txt
How to Run
1. Make sure qoute_dataset.csv is in the expected working directory.
2. Open the notebook in Jupyter Notebook or JupyterLab.
3. Run the cells from top to bottom.
4. Train the model.
5. Set a seed phrase and run the text-generation cells to generate text.
Example Usage
The notebook demonstrates generation from a seed phrase such as:
seed = "i like"

generated_output = generate_text(
    lstm_model,
    tokenizer,
    seed,
    max_len,
    10
)

print(generated_output)
The output depends on the dataset, training process, and model weights; it is not guaranteed to produce grammatically correct or factually reliable text.
Notes and Limitations
- The dataset CSV is required to run the notebook from the beginning.
- The vocabulary size is configured as 10000 in the notebook.
- The notebook uses one-hot encoded target labels, which can consume substantial memory for larger datasets or vocabularies.
- The generated text is based on learned word patterns and may be repetitive or incoherent.
- The notebook currently uses SimpleRNN; the variable name lstm_model does not make it an LSTM architecture.
Author
Sarbajit
