### Introduction
The amrlib `parse_xfm` module is designed to train and then run inference on sequence-to-sequence style transformer models that are fine-tuned to convert an English sentence to an AMR graph. There are several released models that use this same code module including `parse_xfm_bart_large`, `parse_xfm_bart_base` and `parse_t5`.  See [amrlib-models](https://github.com/bjascob/amrlib-models) for links to download the trained models.

There is no technical paper on the models other than this wiki. For specifics on how to use the code see [ReadTheDocs/training](https://amrlib.readthedocs.io/en/latest/training/). 

### Process
Sequence to Sequence (aka encoder-decoder) transformers models are often used for translating from one language to another. Here we can take advantage of them to translate from an English sentence to a text string version of an AMR graph. There is very little that is AMR specific to the process. We are simply taking a pretrained transformer and fine-tuning it to translate from English to AMR, the same way you would fine-tune one to translate from English to German.

The only thing that is specific to AMR, is the way that the graphs are converted to a text string. The AMR corpus itself has the graphs represented as strings and in theory, this format could be used directly. However, it turns out that the corpus format is a little complicated and simplifying it a bit leads to better outcomes. The format amrlib uses is very close to the original but removes extra spaces, linefeeds and changes the way enumerations are represented. When serializing the graphs it does a depth-first recursion which, I believe, is the way they are serialized for the corpus. If you want to know more, feel free to look at the code at [penman_serializer.py](https://github.com/bjascob/amrlib/blob/master/amrlib/models/parse_xfm/penman_serializer.py).

The training and inference code takes care of converting into and out of this format so the fact that it's happening is invisible to the user. 

It may be worth noting that the transformer models tend to produce some small errors in their output such as missing or extra parentheses. The deserialization code attempts reconstruct the graphs as best it can, and will usually be able to correct for small errors. If the errors are too large and it is unable to properly construct a graph, it will return None for that output. Setting `num_beams` higher than 1 in inference can fix this issue, as it gives the code a few different output possibilities to work with.

### Choice of transformer models
The `parse_xfm` module is setup to handle any `Huggingface/transformers` pretrained model that loads with `AutoModelForSeq2SeqLM.from_pretrained()`. There are a number of these types of models on the [Huggingface models](https://huggingface.co/models) site, but Bart and T5 are the most commonly used and Bart-large has shown to best for the parse task. In my experiments, I have tried several other models, including T5-large (which has about 3X the params of Bart-large) and have not found any that beat the Bart-large model.

Recently, decoder-only models such as GPT-X, Chat-GPT, Llama, etc.. have become very popular. The `parse_xfm` code is not setup to fine-tine these types of models. However, I have tried fine-tuning several of them with different code, and the results are generally worse than a Bart model. Admittedly, the only way I can fine-tune a 7B size LM is to use something like QLoRA and this can cause some quality degradation. Maybe in the future one of these models will show improved scores, but for now Bart-large seems to be the best pretrained model available for this task.

### AMR-2 vs AMR-3
There are no models trained on AMR-2. AMR-3 contains all of AMR-2 plus corrections and additional graphs. This means there isn't much reason to train on it. When you are looking at parsing scores in the literature, be sure to look at which set they are using. AMR-3 has a more challenging test set and tends score a point or so lower than the older AMR-2 test set.
