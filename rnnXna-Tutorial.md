# Introduction


rnnXna provides a simple command interface to train RNN models from input sequences. The tool has a training mode, and a prediction mode that uses previously trained models. To train a new model the tool accepts an input file in csv/tsv format where a short sequence is listed with the corresponding class (for classification models) or an associated score or property value e.g. melting temperatures (for regression models). The tool exposes some control parameters to configure the model such as number of layers, option to add drop out layers to minimize overfitting, number of iterations in the training, etc. For prediction, the tool accepts a simple text/csv file containing input sequences for prediction or a fasta file with a long input sequence, that will be divided into k-mers to perform the prediction step.

```bash
# Command 1 : training model 
> rnnXna train -i traing_data.csv -o rnn_model 

# Command 2 : perform prediction on new data
# new data can be csv file or fasta file 
> rnnXna predict --model rnn.model --fasta input_sequences.fasta 

# Command 3 : perform cross- validation  
> rnnXna train -i traing_data.csv --cv 5 --lstm-layers 2
```

## Network overview
Recurrent neural network (RNN) models have shown promising results in machine translation, speech recognition and computational biology. Here, we propose the use of RNN models for a wide class of regression and classification problems involving DNA and RNA sequences.

The recurrent neural network structure is constructed with N(default=2) Long Short-Term Memory (LSTM) [Hochreiter and Schmidhuber 1997](#HochreiterSchmidhuber1997) layers and one fully connected neural network layer (Dense layer). LSTM is used as it overcomes the problem of long-term dependency in normal RNN and resolves vanishing/exploding gradients. Sequences fragments used for input in the network are represented by a binary vector in which each nucleotide character is represented by 4-binary one-hot encoding vector [Rodríguez et al. 2018](#Rodriguez2018), and final input vector size for a k-mer sequence fragment is n = 4*k. The input vectors are fed to the first hidden LSTM layer which consists of 4*n LTMS cells. The output of the first LSTM layer is then propagated to the second LSTM layer with half the size of the first one, then to a dense layer. For classification models a sigmoid activation function is used in the final dense layer. However, for regression models a linear activation function is used in the final dense layer. 

Training the RNN classifier is performed using Adam optimizer [Kingma and Ba 2015](#KingmaBa2015) with a binary cross entropy as the loss function. However, regression model training is performed using root mean square prop optimizer (RMSprop) [Tieleman and Hinton 2012](#TielemanHinton2012) with mean squared error (MSE) as the loss function. For comparison performance an ANN was constructed for the classification model by replacing LSTM layers in RNN model with dense layers with 4*n and 2*n units in the first and second layers, respectively. The configuration of number of LSTM layer and number of cells can be adjust from the cmd-line interface.

# rnnXna Installation
Installation of the rnnXna can be achieved by using Anaconda or miniconda environment manager. The user is only required to have Anaconda installed (see the manual for [Anaconda or Miniconda](https://conda.io/docs/user-guide/install/linux.html) installation steps), which will efficiently manage all dependencies required for tool. rnnXna requires python 3.6 or later versions, hence we highly recommend our users to run it in a separate environment with python 3.6 or later to avoid potential conflicts with previous python versions.

Once conda is set up, the user can install rnnXna simply by:

```shell
## create environment for python 3.7 as example 
conda create -n py37 python=3.7
 
## activate the new environment 
source activate py37

## install rnnXna
conda install -c gabaldonlab rnnxna
```

Creating new environment is optional if you already have a running environment that can be used.
To check if the installation was successful, simply type ```rnnXna -h``` which should print the help page of the tool.

## Using GPU
If GPU is available on your machine and you want to use a hardware accelerator, you can use GPU package instead.
Simply run the following command and it will use the gpu backend instead.  
```
## install rnnXna-gpu
conda install -c gabaldonlab rnnXna-gpu
## Once installed you can run rnnXna with the --gpu option
rnnXna train --gpu [other arguments] 
```
There is no different between the two version functionality, only the gpu dependency are installed in the later case.
If you already installed rnnXna and you want to use the gpu option, you can instead just run :
```
## install tensorflow-gpu
conda install  tensorflow-gpu
```
which will replace the installed tensorflow with a gpu version.
You might need to make sure that your gpu is supported and the required driver and software are installed. Please refer to [Troubleshooting page](https://github.com/Gabaldonlab/rnnXna/wiki/Troubleshooting) if you have problem using GPU as hardware accelerator.
# Examples
The required input format is tsv(tab delimiter file) with two columns (DNA/RNA sequence and corresponding (Class/Value)) similar to the following example. The first column contains the sequences' fragments and the second column contains the corresponding class (DS for double-stranded and SS for single-stranded)
```csv
ACCAGGUUGAUUCUGCCUG	SS
CCAGGUUGAUUCUGCCUGG	DS
CAGGUUGAUUCUGCCUGGC	DS
AGGUUGAUUCUGCCUGGCG	DS
GGUUGAUUCUGCCUGGCGU	SS
GUUGAUUCUGCCUGGCGUG	DS
UUGAUUCUGCCUGGCGUGG	DS
UGAUUCUGCCUGGCGUGGA	DS
GAUUCUGCCUGGCGUGGAU	DS
AUUCUGCCUGGCGUGGAUG	DS
UUCUGCCUGGCGUGGAUGC	SS
UCUGCCUGGCGUGGAUGCU	DS
CUGCCUGGCGUGGAUGCUA	DS
UGCCUGGCGUGGAUGCUAG	DS
GCCUGGCGUGGAUGCUAGU	DS
CCUGGCGUGGAUGCUAGUC	DS
CUGGCGUGGAUGCUAGUCU	DS
UGGCGUGGAUGCUAGUCUC	DS
GGCGUGGAUGCUAGUCUCA	DS
GCGUGGAUGCUAGUCUCAU	DS
CGUGGAUGCUAGUCUCAUA	DS
GUGGAUGCUAGUCUCAUAG	SS
UGGAUGCUAGUCUCAUAGG	DS
GGAUGCUAGUCUCAUAGGU	DS
GAUGCUAGUCUCAUAGGUU	DS
AUGCUAGUCUCAUAGGUUA	DS
UGCUAGUCUCAUAGGUUAA	DS
```

In Case of regressions' models, the input will be similar, however the second column will contains a continues variable. As an example the following samples:
```
CCUAACCCUAACCCUAACCCUAACCCUAACCC	70.097904
UAACCCUAACCCUAACCCUAACCCUAACCCUA	68.082334
CUAACCCUAACCCUAACCCUAACCCCUAACCC	70.097904
UAACCCUAAACCCUAAACCCUAACCCUAACCC	68.983985
ACCCCAACCCCAACCCCAACCCUAACCCCUAA	79.598217
CCCUAACCCUAACCCUACCCUAACCCUAACCC	71.38854
UAACCCUAACCCUAACCCUAACCCCUAACCCC	71.561924
CCCUCGCGGUACCCUCAGCCGGCCCGCCCGCC	91.897752
CGGGUCUGACCUGAGGAGAACUGUGCUCCGCC	81.589761
UUCAGAGUACCACCGAAAUCUGUGCAGAGGAC	73.472675
``` 
## Basic usage of the tool

### Training new model
To train a model on the sample input descried above, simply run :
```bash
rnnXna train -i path/to/dataset.csv -o path/to/outputFolder --prefix myModel 
```
The output folder will contain :  
* `myModel.model` which is the result model after training, which can be used later for prediction.  
*  plot of the training loss function and accuracy over the course of training (epochs). 
### Cross validation to asses model performance
You can use the tool to perform cross validation before continue with building the final model. In this mode, rnnXna will split the input data set into training and test datasets (according to `--cv-k` parameter). Which will use the test dataset for validation.
```bash
rnnXna train -i path/to/dataset.csv -o path/to/outputFolder --prefix myModel --cv-k 5

```
the output folder will contain:
* different `myModel_fold_K.model` for each split of the data, which the model fitted on the training dataset.
* plot of the training loss function and accuracy as before but for each fold.
* performance plot of (ROC, AUC, or MSE, etc ) for each model over the test dataset.

### New prediction
```bash
rnnXna predict -m path/to/rnn.model -o path/to/outputFolder --prefix newPred --csv path/to/inputFile.csv
```

## Using GPU/TPU
If you installed the GPU version and need to specify the `--gpu` argument as the following command : 
```bash
rnnXna train -i path/to/dataset.csv -o path/to/outputFolder --prefix myModel --cv-k 5 --gpu
```
In addition you can install rnnXna in Google Colab and used it within the notebook, only supply the `--tpu` argument instead. The following section describe how to use rnnXna within Colab.

# Run rnnXna on Google Colab (GPU or TPU)

First select a hardware accelerator from Edit -> Notebook settings, and select a GPU or TPU accelerator based on availability.
Please note you need to perform the following steps each time you connect to a new runtime in Colab.
Clone rnnXna repository in side a notebook's cell, Note that commands begin with `!` exclamation mark to indicate run bash command. 
```cell
!git clone https://github.com/Gabaldonlab/rnnXna.git
```

Setup up the tool, you do need to install other dependency as they already installed in the current runtime. Note:  that `rnnXna/src/setup.py` is the default path once you clone the repo. If you have different path supply yours.
```
## install rnnXna into the current runtime
!pip install -e rnnXna/src/```

```cell
!rnnXna train -i path/to/dataset.csv -o path/to/outputFolder --prefix myModel --cv-k 5 --tpu
```

Here is an example of colab notebook [rnnXna Notebook](https://colab.research.google.com/drive/1xJ9BLKIVjmCgOvLUmcyvTHnp3Aj1M74V?usp=sharing)

# References
* <a name="HochreiterSchmidhuber1997">Hochreiter, S., and J. Schmidhuber. 1997. "Long short-term memory."  Neural Comput. 9 (8):1735-1780. doi:10.1162/neco.1997.9.8.1735</a>
* <a name="KingmaBa2015">Kingma, Diederik P., and Jimmy Ba. 2015. "Adam: A Method for Stochastic Optimization." 3rd International Conference on Learning Representations, ICLR 2015, San Diego, CA, USA, May 7-9, 2015, Conference Track Proceedings, 2015.</a>
* <a name="Rodriguez2018">Rodríguez, Pau, Miguel A. Bautista, Jordi Gonzàlez, and Sergio Escalera. 2018. "Beyond one-hot encoding: Lower dimensional target embedding."  Image and Vision Computing 75:21-31. doi: 10.1016/j.imavis.2018.04.004.</a>
* <a name="TielemanHinton2012">Tieleman, T., and G. Hinton. 2012. "Lecture 6.5 - RmsProp: Divide the gradient by a running average of its recent magnitude."</a>
