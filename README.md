# NLP-
Practices


Language modeling is a fundamental task in Natural Language Processing (NLP) that aims to
estimate the probability distribution over sequences of words. A well-trained language model
is capable of predicting the next token given a context, and serves as a core component in
applications such as machine translation, text generation, speech recognition, and information
retrieval.
Historically, statistical approaches such as n-gram language models have been widely used
due to their simplicity and interpretability. However, these models suffer from inherent limita-
tions, including data sparsity and an inability to capture long-range dependencies. With the
advancement of deep learning, neural language models based on recurrent and convolutional
architectures have demonstrated substantial improvements in both predictive performance and
text generation quality.
This report presents a comparative study of three language modeling approaches: a Trigram
Language Model as a statistical baseline, a Recurrent Neural Network (RNN) based Language
Model, and a Convolutional Neural Network (CNN) based Language Model. All models were
trained and evaluated on the same text corpus under identical preprocessing conditions to
ensure a fair comparison.
The evaluation is conducted using both quantitative and qualitative criteria. Quantitatively,
model performance is assessed using perplexity on validation and test sets. Qualitatively, gen-
erated text samples are analyzed in terms of coherence, grammatical correctness, repetition,
and lexical diversity. In addition, an interpretability analysis based on gradient-based token
importance is performed to examine how individual context tokens influence next-word predic-
tions.
The objective of this work is to analyze the strengths and limitations of each modeling
approach, understand their behavior in practical language generation tasks, and assess the
impact of architectural choices such as weight tying on model performance.
