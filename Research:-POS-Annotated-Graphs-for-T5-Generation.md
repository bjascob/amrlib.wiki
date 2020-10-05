Typical AMR graphs don't have any information on word tense associated with them.  This means that when the T5 generator, generates a sentence, it has no way of knowing the proper tense to put the words in and can only make them internally consistant.  This can be changed by using word alignments to connect graph nodes and edges to their part-of-speech tags and then tagging the graph with the POS tags.

To do this, take the aligned graph nodes such as `watch-01~e.11` and replace the alignment portion with their associated POS tag, ie.. `watch-01~VBG`.

If the generator is then trained on these modified graphs and tested, the resulting BLEU score goes up to 55 from what was a BLEU of 43 under similar conditions without the POS tags.