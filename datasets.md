# RNA secondary structure Dataset
RNA secondary structures were downloaded from RNA STRAND Database [Andronescu et al. 2008](#Andronescu2008) for all RNA molecules larger than 30 nucleotides (nt) from all sources. In total 3118 RNA molecules were retrieved with a total of 2,323,909 nt. The average length of RNA sequences was 745 nt and ranged from 30 nt to 4380 nt. TETp4p6 molecule (2R8S entry in RCSB Protein Data Bank and PDB_01255/PDB_00082 entries in RNA STRAND database) was removed from the training data set to be used as a testing dataset of RNN classifiers.

To prepare the RNA sequences for training the classifiers. Each sequence is fragmented into k-mer sub-sequences and the corresponding class DS/SS from the molecule secondary structure is assigned for the nucleotide in the middle of k-mer sub-sequence. Multiple training dataset of different k-mer sizes (k = [11,13,15,17,19,21]) were constructed for each k-classifier. the following table ‎ lists the number of fragments in the constructed training set for different values of k after removing any fragment with ambiguous nucleotide characters.
Table ‎5.2 Total number of sequence fragments for each k-classifier training dataset.

| k |Number of k-mer fragments|File Name|
|---|:---:|---|
11|2241023|[data/dataset_pdb_11.zip](https://github.com/Gabaldonlab/rnnXna/raw/master/data/dataset_pdb_11.zip)
13|2231952|[data/dataset_pdb_13.zip](https://github.com/Gabaldonlab/rnnXna/raw/master/data/dataset_pdb_13.zip)
15|2223094|[data/dataset_pdb_15.zip](https://github.com/Gabaldonlab/rnnXna/raw/master/data/dataset_pdb_15.zip)
17|2214442|[data/dataset_pdb_17.zip](https://github.com/Gabaldonlab/rnnXna/raw/master/data/dataset_pdb_17.zip)
19|2206045|[data/dataset_pdb_19.zip](https://github.com/Gabaldonlab/rnnXna/raw/master/data/dataset_pdb_19.zip)
21|2197824|[data/dataset_pdb_21.zip](https://github.com/Gabaldonlab/rnnXna/raw/master/data/dataset_pdb_21.zip)

# Melting Temperature (Tm) Dataset
A synthetic dataset was constructed by selecting short oligonucleotide DNA sequences of 32-nucleotides from the human genome. In total unrepeated 2.5 million fragments were randomly selected, then for each oligonucleotide the melting temperature we calculated using primer3 tool [Untergasser et al. 2012](#Untergasser2012) with the default parameter which are 0mM divalent cations, 0mM dNTPs concentration,  50mM monovalent cations, 50nM concentration of DNA strands and  thermodynamic parameters from [SantaLucia 1998](#SantaLucia1998). The dataset was divided into a training dataset used for training and cross validation of size 2 million and a testing dataset of 0.5 million that was never used in training nor cross validation.  The TM dataset can be downloaded [here](https://github.com/Gabaldonlab/rnnXna/raw/master/data/dataset_tm_32.zip)


***
<a name="Andronescu2008">Andronescu, Mirela, Vera Bereg, Holger H. Hoos, and Anne Condon. 2008. "RNA STRAND: the RNA secondary structure and statistical analysis database."  BMC Bioinformatics 9:340. doi: 10.1186/1471-2105-9-340.</a>

<a name="Untergasser2012">Untergasser, Andreas, Ioana Cutcutache, Triinu Koressaar, Jian Ye, Brant C. Faircloth, Maido Remm, and Steven G. Rozen. 2012. "Primer3—new capabilities and interfaces."  Nucleic Acids Research 40 (15):e115-e115. doi: 10.1093/nar/gks596</a>

<a name="SantaLucia1998">SantaLucia, J., Jr. 1998. "A unified view of polymer, dumbbell, and oligonucleotide DNA nearest-neighbor thermodynamics."  Proc. Natl. Acad. Sci. U. S. A. 95 (4):1460-1465. doi: 10.1073/pnas.95.4.1460.</a>
