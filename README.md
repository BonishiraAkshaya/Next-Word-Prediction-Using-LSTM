# Next-Word Prediction Using LSTM

## Project Overview

This project implements a next-word prediction system using a Long Short-Term Memory (LSTM) network. The model learns word sequence patterns from a text corpus and predicts the next word based on the given input.

## Objective

- Understand text preprocessing and tokenization.
- Learn word sequence patterns using LSTM.
- Predict the next word for a given sentence.
- Evaluate model performance using accuracy and loss.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- TensorFlow
- Keras
- Scikit-learn
- Jupyter Notebook

## Dataset

The dataset contains 20 sentences related to Artificial Intelligence, Machine Learning, Deep Learning and technology.

- Total sentences: 20
- Vocabulary size: 76
- Generated sequences: 115
- Maximum sequence length: 9
- Training sentences: 16
- Validation sentences: 4

## Implementation Steps

1. Import the required libraries.
2. Load the text corpus.
3. Convert text into lowercase.
4. Perform tokenization and vocabulary creation.
5. Generate input sequences and target labels.
6. Apply sequence padding.
7. Split the training and validation data.
8. Build and compile the LSTM model.
9. Train the model using EarlyStopping.
10. Implement next-word prediction.
11. Visualize accuracy and loss.
12. Explain the mathematical working of LSTM gates.

## Model Architecture

| Layer | Configuration |
|-------|---------------|
| Input | Padded word sequences |
| Embedding | 64 dimensions |
| LSTM | 128 units |
| Dropout | 0.2 |
| Dense | Vocabulary size |
| Activation | Softmax |

## Training Configuration

| Parameter | Value |
|-----------|-------|
| Optimizer | Adam |
| Loss Function | Sparse Categorical Cross-Entropy |
| Maximum Epochs | 100 |
| Completed Epochs | 22 |
| Batch Size | 32 |
| Validation Split | 20% of sentences |
| EarlyStopping Patience | 15 |

## Model Performance

| Metric | Training | Validation |
|--------|----------|------------|
| Accuracy | 20.43% | 9.09% |
| Loss | 4.2793 | 4.3268 |

The model shows limited learning and signs of overfitting due to the small dataset.

## Test Sentences

The model generates three words for each of the following input sentences:

- Artificial intelligence is
- Machine learning is
- Deep learning uses
- Python is a
- Neural networks are
- Natural language processing

## Bonus Features

- Top-3 next-word suggestions.
- Display of predicted word probabilities.
- Custom user input.
- Generation of multiple words.

## Mathematical Understanding

The notebook includes equations and explanations for:

- Forget Gate
- Input Gate
- Candidate Cell State
- Cell State Update
- Output Gate
- Hidden State

## How to Run

1. Download or clone the repository.
2. Install the required libraries.

```bash
pip install numpy pandas matplotlib tensorflow scikit-learn jupyter
```

3. Open the Jupyter Notebook.
4. Run all cells in sequence.
5. Enter a custom sentence to generate the next words.

## Limitations

- The dataset contains only 20 sentences.
- The model learns limited word patterns.
- Predictions may be incorrect for unfamiliar sentences.
- Validation results are limited by the small dataset and shared vocabulary.

## Future Improvements

- Use a larger text corpus.
- Compare Simple RNN and LSTM models.
- Experiment with different LSTM units.
- Implement multiple LSTM layers.

## Conclusion

The LSTM model was developed for next-word prediction. Text preprocessing, sequence generation, model training and evaluation were completed.

Top-3 word suggestions and custom user input were also implemented. Using a larger dataset may improve prediction quality.

## Author

Bonishira Akshaya
