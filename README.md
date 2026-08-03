# 1- Instalando o Anaconda Prompt
### Acesse o site
``` https://www.anaconda.com/download ```

__________________________________________

# 2- Configurando o Conda

### a) Acesse o LAD
```ssh seu.email@pantanal.lad.pucrs.br```

### b) Crie um environment
```conda create -n NOMEDOENV```

### c) Acesse o environment
```conda activate NOMEDOENV```

_Dica: use ```conda env list``` para ver os environments criados_

_Dica: use ```conda env remove --name nome_do_ambiente``` para deletar um environment indesejado_


### d) Instale os pacotes necessários
```
conda install -c conda-forge -c bioconda \
bowtie2 \
samtools \
bcftools \
blast \
kraken2 \
seqtk \
minimap2 \
bwa \
fastqc \
multiqc \
pigz \
parallel \
bedtools \
htslib \
pysam \
pandas \
numpy \
matplotlib \
jupyterlab \
-y
```
____________________________________________

# 3- Rodando o bowtie2


```
```
