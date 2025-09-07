# POEM GENERATOR
## 1. Introduction
In this project, I implement a text generation program that generates Vietnamese poetry based on an input line provided by the user. The program works as follows:
-Input: A line of Vietnamese poetry (user-provided)
-Output: n subsequent lines of poetry (n is adjustable)

The poetry generation model is built using a transformer architecture with both encoder and decoder components.

![image](assets/transformer.png)

## 2. Dataset
### 2.1. Collect data
For poetry data, there are many websites that compile Vietnamese and international poetry. In this project, I collect Vietnamese poetry from the website thivien.net, a large site dedicated to compiling various genres of Vietnamese poetry.

### 2.2. Prepare data
After completing the collection of a certain amount of data, I proceed to process the collected dataset to align with the Input/Output requirements of the transformer model

This is the computational flow of the transformer model. The Input Embedding is the embedding vector of the input line of poetry, and the Output Embedding is a shifted version of the corresponding labeled line.

![image](assets/a.png)

Similar to other text-related tasks, I also perform data normalization, including lowercasing, stripping, and removing punctuation. Additionally, the input data for the transformer model requires two special tokens, <start> and <end>, which I add at the beginning and end of each data point.
-Identify X and y: I split each poem into two variables, X and y, since the model generates the next line from a given line. When iterating through a poem with n lines, X contains the current line and y contains the next line.
-Tokenization: To train the model, I convert the lines into vectors where each word is represented by its index in the vocabulary (words not in the vocabulary are encoded as <oov>).
-Padding: I ensure that all input/output sequences have the same length by using the pad_sequences() function.

![image](assets/b.png)
## 3. Build model
- Define PositionalEncoding layer

![image](assets/c.png)

- Define Self-attention based layers: BaseAttention, CrossAttention, GlobalSelfAttention, CausalSelfAttention
- Define FeedForward Network Layer
- Define Transformer Encoder Block:

![image](assets/d.png)

- Define Transformer Decoder Block:

![image](assets/e.png)

- Define Transformer Model
- Declare transformer model: Initialize the model along with some hyperparameters
  + N_LAYERS: number of transformer encoder-decoder block
  + D_MODEL: embedding dims of token is performed in transformer
  + D_FF: number of nodes in hidden layer of Feedforward Network layer
  + N_HEADS: number of head in multi-head attention layers
  + DROPOUT_RATE: the dropout rate in the Dropout() layers within the transformer
  + VOCAB_SIZE: size of vocabulary

## 4. Training and evaluate

![image](assets/output.png)

## 5. Results 

![image](assets/output2.png)




