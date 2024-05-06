# Table of contents

1. [About](#about)
2. [Transformer](transformer)
3. [Llama](#llama)

## About

This wiki page was created with the purpose of storing the knowledge and research about the model architecture, cooperation, and their application in real-life projects.

## Transformer

### Why do we need Transformer while already had the RNN or LSTM?

To my own research, since the RNN, LSTM,.. unit stores the hidden state of the previous token, then forwards to the next unit. This architecture works well with the short token list (short sentence) since the longer the sentence is, the more "loss" the hidden state is. So the last token in the sentence hardly has any relation with the first token instead that should be. (Gradient Vanishing)

The attention head appears as a solution for this problem, with 3 matrix Q, K, V and the equation it is easy to show the relation of each token with the rest.

### Architecture

![image](https://github.com/QuocThai-254/llama3_finetuned_dataset/assets/79305331/928e4997-c989-43ca-80ed-cf8d48880775)

The Transformer is created by adding the positional embedding for each token since maybe there are some tokens that appear many times in a sentence but in different locations, they have different meanings. Adding the positional embedding helps to perform the token in a better way.

Nx means this block repeats N times with N being the length of the sentence. This block is the combination of the multi-head attention and some fully-connected feed-forward layers. About the self-attention ( or expand to multi-head attention) will not be indicated in this page.

### Application

Since the Transformer model has 2 parts: encoder and decoder, for each specific kind of task there are many approaches for us.

For the Classification, Text Generation task: only use the encoder since this part helps to extract the features of the sentence that is the signature to classify them to each other. 

For the Translation or mask sentence: both encoder and decoder are used for by taking the input sentence to train and provide a suitable result.

## Llama

### Why do we need Llama?

Since the positional embedding just provides the fixed distance to represent the difference between 2 tokens, but if we add some tokens to the head or tail of the sentence. The token still has the same meaning but there will change in the vector embedding. The rotary positional embedding helps to solve this problem, the distance between 2 tokens will not change.

![image](https://github.com/QuocThai-254/llama3_finetuned_dataset/assets/79305331/9b582347-6e37-46e0-a79b-2926f05730f6)

### Architecture

![3478c5cb-6296-4fa5-9a3c-03291bb3b013](https://github.com/QuocThai-254/llama3_finetuned_dataset/assets/79305331/e414e0c8-2ff7-451f-812e-853e0b7e9a51)

Basically, the architecture of Llama is nearly the same as the Transformer, there are some changes in Norm and the activation function. But the vital change is in the attention head, with the help of rotary positional embedding and RV Cache multi-head attention. Since this is the mostly used for the text generation task, Llama only pay attention to generate the next token so using the RV cache method helps to save the memory as well as the calculation time.

### Application

Definitely it is used for the text generation task such as chatbot. 

# References
[Llama architecture explained](https://www.youtube.com/watch?v=Mn_9W1nCFLo&t=2609s)

[Rotary position embedding](https://www.youtube.com/watch?v=o29P0Kpobz0&t=546s)