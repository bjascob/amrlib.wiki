The existing amrlib uses a T5 transformer model for text generation.  This can be trained in reverse to parse and existing sentence into a graph.  Doing so yields the following results on LDC2020T02
```
7 sents were clipped during tokenization
241 bad generated graphs out of 1891 = 12.7%
SMATCH -> P: 0.829,  R: 0.809,  F: 0.819    (not including bad graphs)
```
The SMATCH score of 82 is about 2 points higher than the current state of the art with the big caveat that roughly 13% of the sentences did not produce well formed graphs and could not be parsed by `penman.decode(graph_string)`  On visual inspection, over half of the poorly formed graphs were simply missing a right-paren and most others looked to have a similarly simple formatting error.

While this shows as a very promising the issue of poorly formed graphs would need to be addressed before it could be included in the library.  Here's some things that could be considered...

* Fix bad graphs using the default penman format
  - Quantify different errors and correct for these before passing to the parser library
  - Create a modified parser library that can handle various errors.
* Consider a simplified graph format that might be more compact and easier to detect/fix errors in.
  - Maybe a different way to represent graphs, such as a list of triples
  - Consider removing the ( variable / concept format of AMR to simplify things.
* Modify the T5 beam search to reject improperly formed graphs
   - Simple approach would be to generate multiple graphs and discard any that don't parse
   - More complicated would be to dig into the beam search code and insert rules that enforce proper graph formatting.
