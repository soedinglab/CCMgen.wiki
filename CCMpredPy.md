# CCMpredPy

Learn a markov random field coupling model from a multiple sequence alignment.

```bash
ccmpred.py [options] alnfile matfile
```

`alnfile` is an input multiple sequence alignment to learn couplings from.

`matfile` is an output sum coupling matrix file.

## Options

 * **MSA format** (`--aln-format <format>`): Specify which format to parse input alignments in. Supports all [BioPython Bio.SeqIO file formats](http://biopython.org/wiki/SeqIO#File_Formats) plus `psicov`.
 * **Number of iterations** (`--num-iterations <n>`): The maximum number of iterations to optimize the MRF model for.

### Raw Potential Options

 * **Initial potentials** (`--init-from-raw <rawfile>`): Load initial parameters from a raw coupling file and start optimizing from there
 * **Flatfile raw output** (`--write-raw <rawfile>`): Write out raw coupling potentials in a flat file format (you probably want to use the MessagePack format instead since it's more compact)
 * **MessagePack raw output** (`--write-msgpack <rawfile`): Write out raw coupling potentials in a compact binary MessagePack representation

### Sequence Weighting Options

 * **'Simple' weighting** (`--wt-simple`): Use simple sequence weights calculated as $w_n = \frac{1}{1 + ID_n}$ where ID<sub>n</sub> is the number of other sequences in the MSA with 80% sequence identity to sequence n).
 * **Uniform weights** (`--wt-uniform`): Assign $w_n = 1$ to all sequences.

### Regularization Options

 * **L<sub>2</sub> regularization** (`--reg-l2 <λsingle> <λpair_factor>`): Set the coefficients $\lambda_{single}$ and $\lambda_{pair}$ for the $L_2$ regularization. For an alignment with $L$ columns, use $\lambda_{pair} = L \times \lambda_{pairfactor}$.

## Examples

### Simple example

Recover couplings for `data/1atzA.fasta` and write summed score matrix to `data/1atzA.noapc.mat` and raw coupling potentials to `data/1atzA.braw.gz`:

```bash
ccmpred.py data/1atzA.fasta \
	data/1atzA.noapc.mat \
	--write-msgpack data/1atzA.braw.gz
```




# Example Usage via Command Line

Print available command line options:

	python PATH/TO/LOCAL/INSTALL/ccmpred/scripts/run_ccmpred.py -h
	
or

    ccmpred -h
	

Per default (`--ofn-pll`) CCMpredPy maximizes the pseudo-likelihood to obtain couplings. Results differ slightly from the C implementation of [CCMpred](https://github.com/soedinglab/CCMpred) due to the following modifications:
- single potential regularization prior is centered at ML estimate of single potentials v*
- single potentials are initialized at v*
- regularization strength lambda_v = 10 in order to achieve comparable results to C implementation of [CCMpred](https://github.com/soedinglab/CCMpred)
- slight modification in the conjugate gradient optimizer compared to [libconjugrad](https://bitbucket.org/soedinglab/libconjugrad.git) used in [CCMpred](https://github.com/soedinglab/CCMpred)