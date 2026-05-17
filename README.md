# LSTM Sequence Model Architecture
Customer support messages are first preprocessed and converted into padded numerical sequences using tokenization. These fixed-length input sequences are then passed into the LSTM-based sequence model for sentiment classification.

## 1. Input Sequence
The cleaned customer messages are converted into numerical token sequences using a tokenizer. Padding and truncation are applied so that all sequences have the same fixed length before being passed to the model.

Example: "service was very good"

[12, 45, 8, 67, 0, 0, 0...]

## 2. Embedding Layer
The embedding layer converts integer word indices into dense numerical vectors. This helps the model learn semantic relationships and contextual meaning between words.

Example: Word index ---> Dense vector representation

12 ---> [0.21, -0.44, 0.87, ...]

The embedding layer used:

Input vocabulary size: 5000
Output embedding dimension: 128

## 3. Recurrent / Sequence Layer
An LSTM layer is used as the sequence processing layer. The LSTM processes text sequentially and maintains memory of important previous words using internal memory cells and gating mechanisms. This helps the model understand contextual dependencies in customer messages.

The model uses:

LSTM layer with 64 units
## 4. Output Layer
The final dense output layer uses Softmax activation to classify customer messages into sentiment categories:

Positive
Neutral
Negative
The output layer contains 3 neurons corresponding to the 3 sentiment classes.

## 5. Loss Function
The model uses sparse categorical crossentropy loss because the target labels are integer encoded multi-class categories.

## 6. Evaluation Metric
Accuracy is used as the primary evaluation metric to measure the percentage of correctly classified customer messages.


# Task 6: Attention and Transformer Reflection

## 1. Why RNNs Struggle with Long-Term Dependencies
Traditional RNNs struggle with long-term dependencies because information from earlier words gradually becomes weaker as sequences become longer. During backpropagation, gradients may vanish or explode, making it difficult for the model to retain important contextual information from earlier parts of the sequence.

## 2. How LSTMs Help with ?
LSTMs improve sequence learning by using memory cells and gating mechanisms that control which information should be remembered, updated, or forgotten. This helps the model preserve important long-term contextual information and reduces the vanishing gradient problem commonly seen in traditional RNNs.

## 3. What Attention Solves in Sequence-to-Sequence Tasks
Attention mechanisms help models focus on the most relevant parts of the input sequence while generating predictions. Instead of relying only on the final hidden state, attention allows the model to dynamically assign importance to different words or tokens, improving performance in tasks such as translation and text generation.

## 4. Why Transformers Are Important in Modern NLP and Generative AI?
Transformers are important because they process entire sequences in parallel using self-attention mechanisms, making training faster and more effective for large datasets. Transformers can capture long-range dependencies more efficiently than RNNs and LSTMs, which is why they are widely used in modern NLP systems and generative AI models such as ChatGPT, BERT, and GPT architectures.
