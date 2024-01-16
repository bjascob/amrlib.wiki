### Introduction
The amrlib `parse_xfm` module is designed to train and then run inference on sequence-to-sequence style transformer models trained to convert an English sentence to an AMR graph. There are several released models that use this same code module including `parse_xfm_bart_large`, `parse_xfm_bart_base` and `parse_t5`.  See [amrlib-models](https://github.com/bjascob/amrlib-models) for links to download the trained models.

There is no technical paper on the models other than this wiki. For specifics on how to use the code see [ReadTheDocs/training](https://amrlib.readthedocs.io/en/latest/training/). 

### Concept
Sequence to Sequence (aka encoder-decoder) transformers models are often used for translating from one language to another. Here we can take advantage of them to translate from an English sentence to a text string version of an AMR graph. There is very little that is AMR specific to the process. We are simply taking a pretrained transformer and fine-tuning it to translate from English to AMR, the same way you would fine-tune one to translate from English to German.

The only thing that is specific to AMR, is the way that the graphs are converted to a text string. The AMR corpus itself has the graphs represented as strings and in theory, this format could be used directly. However, it turns out that the corpus format is a little complicated and simplifying it a bit leads to better outcomes. The format amrlib uses is very close to the original but removes extra spaces, linefeeds and changes the way enumerations are represented. When serializing the graphs it does a depth-first recursion which, I believe, is the way they are serialized for the corpus. If you want to know more, feel free to look at the code at https://github.com/bjascob/amrlib/blob/master/amrlib/models/parse_xfm/penman_serializer.py

The training and inference code takes care of converting into and out of this format so the fact that it's happening is invisible to the user. 

It may be worth noting that the transformer models tend to produce some small errors in their output such as missing or extra parenthesis. The deserialization code attempts reconstruct the graphs as best it can and can usually correct for small errors. If the errors are too large and it is unable to properly construct a graph, it will return None for that output. Setting num_beams higher than 1 in inference can fix this issue as it gives the code a few different output possibilities to work with.

### AMR-2 vs AMR-3
There are no models trained on AMR-2. AMR-3 contains all of AMR-2 plus corrections and additional graphs. This means there isn't much reason to train on it. When you are looking at parsing scores in the literature, be sure to look at which set they are using. AMR-3 has a more challenging test set and tends score a point or so lower than the older AMR-2 test set.
