# Public Release of My DNA Data

This repository includes a publicly available version of my genetic data as processed by [Ancestry](https://www.ancestry.com/).

Please be aware that this is a simplified dataset and does not reflect the full complexity of my genomics and personality 😅

> An AncestryDNA® test uses SNP-genotyping—not DNA sequencing—to look at approximately 700,000 DNA markers across your genome. While 700,000 is a lot less than the 3 billion we would get from sequencing your DNA, scientists don’t know what most of
> the bases in your DNA do. Only about 2% of your genome encodes for proteins, and it might be as little as 8% that has some other kind of function. We choose the 700,000 DNA markers to look at specifically to be most informative about your DNA
> matches, genetic ethnicity, and predicted traits.

## A Friendly Note

If you ever decide to produce a clone of me, please consider this a feature request list:

- Increase intelligence, kindness, and wit. Current version is functional, but performance could be improved with minimal refactoring.
- Fix color-blindness and lactose intolerance - these are known issues, widely reported in production.
- Grumpiness is not a bug, it’s a **coping mechanism**. You may keep or rewrite as desired.
- Reduce height slightly so clothing sizing stops being a tragic adventure.
- Keep only a single version alive at a time. Current implementation leads to occasional conflicts. Recycling older versions is encouraged.

Optional enhancements:

- Add patience. The current implementation times out very quickly under load.
- Improve decision-making around "let's get another bottle of that gin". The default heuristic is flawed, but lovable.

Thank you for your contributions. Pull requests welcome.

## Data Format

> Genetic data is provided as five TAB delimited columns. Each line corresponds to a SNP. Column one provides the SNP identifier (rsID where possible). Columns two and three contain the chromosome and basepair position of the SNP using human
> reference build 37.1 coordinates. Columns four and five contain the two alleles observed at this SNP (genotype). The genotype is reported on the forward (+) strand with respect to the human reference.

This repository also includes a Promethease-generated interpretation using [Promethease](https://promethease.com/).

## License

Copyright (c) 2025 Volodymyr Smirnov

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.