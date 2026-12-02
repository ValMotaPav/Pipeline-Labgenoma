# 1- Instalando o Anaconda Prompt

Acesse o site:
```
https://www.anaconda.com/download
```

Selecione "skip registration" e faça o download do instalador Miniconda. Abrindo o Instalador, prossiga com a instalação. Ao finalizar, inicie o Anaconda prompt.

__________________________________________


# 2- Configurando o Conda

## 2.1) Acessando o LAD 
```
ssh -J seu.email@nomedoservidor.lad.pucrs.br
```
Exemplo de nome do servidor: pantanal, marfim, etc.

## 2.2) Environments
Environments são "pastas" do Conda contendo versões do Python e pacotes específicos.


### a) Definindo o diretório em que os environments serão armazenados (OPCIONAL):

```
conda config --add envs_dirs /diretorio/dos_envs/conda_envs
```

### b) Criando o environment

```
conda create -n NOME_DO_ENV python=x.xx
```

Selecione "y" e prossiga.


_Dica: especificar a versão do python não é sempre necessário, mas dependendo da pipeline, se usam versões específicas, por isso sempre cheque se a versão está correta!_



### c) Acessando o environment
```
conda activate NOME_DO_ENV
```

_Dica: use ```conda env list``` para ver os environments criados e ```conda env remove --name NOME_DO_ENV``` para deletar um environment indesejado_


## 2.3) Pacotes
Pacotes extendem as possibilidades de programação ao reutilizar código escrito por outras pessoas, de forma que não precise ser construído do zero.

### a) Defina o diretório em que os pacotes serão armazenados (OPCIONAL)
```
conda config --add pkgs_dirs /diretorio/dos_pacotes/conda_pkgs
```

### b) Instalando os pacotes usados no LabGenoma
```
conda install -c conda-forge -c bioconda nomedopacote
```

Exemplos de pacotes que usamos aqui:
```
bowtie2
samtools
bcftools
blast
kraken2
seqtk
minimap2
bwa
fastqc
multiqc
pigz
parallel
bedtools
htslib
pysam
pandas
numpy
matplotlib
jupyterlab
QUAST
fastp
nonpareil
SinleM
Megahit
Maxbin2
Metabat2
Semibin2
CoverM
```
____________________________________________

# 3- Rodando o FastQC
Ideal para: fazer análise de qualidade nas amostras

## 3.1) Criando um diretório no qual será mantido os resultados da análise
```
mkdir fastqc
```

## 3.2) Realizando a análise de qualidade

### a) Para um único arquivo:

```
fastqc diretorio_dos_reads/read_de_interesse.fastq -o fastqc/
```
Em que:
- ```fastqc``` inicia o programa
- ```diretorio_dos_reads/read_de_interesse.fastq``` indica o caminho para o arquivo desejado
- ```-o fastqc/``` indica a pasta em que serão mantidos os resultados

_Obs: caso o arquivo ```read_de_interesse``` seja de tipo ```.fastq.gz``` (comprimido) ao invés de ```.fastq```, não tem problema pois este comando descomprime os arquivos automaticamente_



### b) Para múltiplos arquivos de uma vez:

```
fastqc diretorio_dos_reads/*.fastq -o fastqc/
```

Em que:
- ```*.fastq*``` seleciona todos os arquivos com extensão ```.fastq na pasta```

_Obs: este comando analisa todos os reads em uma pasta, por isso certifique-se dos arquivos nela_


## 3.3) Abrindo o resultado HTML em um navegador

## 3.4) Deletando áreas de baixa qualidade



# 4- Rodando Kraken2
Ideal para: identificar quais organismos estão na amostra

# 5- Rodando o bowtie2
Ideal para: analisar o genoma de um organismo específico na amostra

## 5.1) Baixando o genoma de interesse a partir do NCBI

Primeiro, baixe a ferramenta de datasets do NCBI com o prompt:
  
```
conda install -c conda-forge ncbi-datasets-cli
```

Depois, acesse o NCBI em
```
https://www.ncbi.nlm.nih.gov
```
Procure pela espécie desejada na barra de pesquisa, e copie o Accession da página de registro. Cada cromossomo e a mitocôndria têm um Accession único, e o conjunto de cromossomos e mitocôndria formará o genoma completo e estará registrado como Accession Assembly. Por exemplo: o Accession da mitocôndria humana é ```NC_012920.1```, enquanto o Accession Assembly genoma humano completo é ```GCF_000001405.40```

### a) Para Accession normal:

No prompt de comando, execute:
```
efetch -db nucleotide -id ACCESSION -format fasta > nome_do_arquivo.fasta
```

...substituindo ```ACCESSION``` pelo código de accession específico.

_Exemplo: DNA mitocondrial humano:_

```
efetch -db nucleotide -id NC_012920.1 -format fasta > homosapiens_mtDNA.fasta
```

### b) Para Accession Assembly:
No prompt de comando, execute:

```
datasets download genome accession ACCESSION
```

...substituindo ```ACCESSION``` pelo código de accession assembly específico, que deve começar com GCF ou GCA.


_Exemplo: genoma humano completo:_

```
datasets download genome accession GCF_000001405.40
```


## 5.2) Construindo o índice
Construir o índice significa criar os arquivos que o Bowtie2 usa para alinhar as leituras rapidamente à sequência de referência. O índice é gerado uma única vez para cada referência. Podemos construir o índice com:

```
bowtie2-build arquivo.fasta nome_do_indice
```

_Exemplo: para o DNA mitocondrial humano que baixamos antes, executaremos:_

```
bowtie2-build homosapiens_mtDNA.fasta homosapiens_mtDNA
```

## 5.3) Realizando o alinhamento

### a) Forma mais básica:
A forma mais básica de realizar o alinhamento é executando o bowtie2 da seguinte forma:

```
bowtie2 \
  -x nome_do_índice \
  -1 amostra_R1.fastq.gz \
  -2 amostra_R2.fastq.gz \
  -S alinhamento.sam
```

Em que:
- ```bowtie2``` executa o programa de alinhamento;
- ```-x nome_do_índice``` indica o índice que será utilizado;
- ```-1 amostra_R1.fastq.gz``` indica o arquivo FASTQ contendo as leituras Forward (Read 1);
- ```-2 amostra_R2.fastq.gz``` indica o arquivo FASTQ contendo as leituras Reverse (Read 2);
- ```-S alinhamento.sam``` define o nome do arquivo de saída.

_Exemplo: para o alinhamento com o índice do DNA mitocondrial humano que fizemos antes, executaremos:_

```
bowtie2 \
  -x homosapiens_mtDNA \
  -1 amostra_R1.fastq.gz \
  -2 amostra_R2.fastq.gz \
  -S homosapiens_mtDNA.sam
```

Após isso, converteremos o .sam para .bam, que é a versão binária e compactada do formato .sam, utilizando:

```
samtools view -bS alinhamento.sam > alinhamento.bam
```


Em que:
- ```samtools view``` manipula arquivos .sam/.bam;
- ```-b``` gera saída em formato .bam;
- ```-S``` informa que a entrada é um arquivo .sam;
- ```alinhamento.sam``` indica o .sam a ser convertido;
- ```> alinhamento.bam``` direciona o arquivo de saída.



### b) Forma mais complexa:

Outros parâmetros do alinhamento podem ser alterados, como por exemplo:

```
bowtie2 \
  -p 16 \
  --very-sensitive--local \
  -D 20 \
  -R 3 \
  -L 3 \
  -N 1 \
  --gbar 1 \
  --mp 3 \
  -x nome_do_índice \
  -1 amostra_R1_1.fastq.gz,amostra_R1_2.fastq.gz,amostra_R1_3.fastq.gz,amostra_R1_4.fastq.gz,amostra_R1_5.fastq.gz \
  -2 amostra_R2_1.fastq.gz,amostra_R2_2.fastq.gz,amostra_R2_3.fastq.gz,amostra_R2_4.fastq.gz,amostra_R2_5.fastq.gz \
| samtools view \
  -b \
  -o alinhamento.bam
```



- ```bowtie2``` executa o programa de alinhamento;
- ```p 16``` indica o número de núcleos do processador, no caso, 16 núcleos. O valor comum é entre 4 e 32 núcleos. Quanto maior o número, mais rápido o alinhamento (desde que a máquina tenha esses núcleos disponíveis);
- ```--very-sensitive``` aumenta a sensibilidade do alinhamento;
- ```--local``` realiza alinhamento local, ou seja, permite ignorar pequenas regiões no início ou no final da leitura que não alinham à referência e é utilizado quando as leituras podem conter adaptadores, bases de baixa qualidade nas extremidades ou pequenos trechos que não pertencem ao genoma de referência. Ambos estes comandos podem ser utilizados individualmente;
- ```-D 20``` controla quantas tentativas, no caso 20, o Bowtie2 faz para encontrar um alinhamento melhor antes de desistir. Um valor maior é mais sensível, e um valor menor é mais rápido. O valor comum é entre 15 e 20 tentativas;
- ```-R 3``` permite que o Bowtie2 tente novos pontos de reseeding quando encontra regiões repetitivas. O valor comum é de 2 a 5. Quanto maior, maior a chance de encontrar alinhamentos difíceis, mas maior é o tempo de execução;
- ```-L 3``` define o comprimento da seed, que é um pequeno trecho da leitura usado para iniciar a busca, no caso 3, que é um valor pequeno. O valor comum é de 20 a 22. Seeds muito pequenas aumentam bastante o tempo de processamento e podem gerar muitos alinhamentos falsos, mas fazem sentido em situações muito específicas, como alinhar fragmentos muito curtos;
- ```-N 1``` define o número de mismatches permitidos na busca da seed, no caso 1. Por exemplo, se a referência é ATGCC e a leitura é ATACC, existe uma diferença, mas a seed ainda será aceita. O valor comum é de 0 a 1;
- ```--gbar 1``` controla a criação de gaps perto das pontas das leituras, um valor pequeno permite gaps mais próximos das extremidades. O valor padrão é 4;
- ```--mp 3``` define a penalidade para mismatches, quanto maior a penalidade mais rigoroso fica o alinhamento. O valor comum é de 2 a 6;
- ```-x nome_do_índice``` define o índice a ser utilizado;
- ```-1 amostra_R1_1.fastq.gz,amostra_R1_2.fastq.gz,amostra_R1_3.fastq.gz...``` indica o arquivo FASTQ contendo as leituras Forward (Read 1). No caso, estão sendo utilizadas múltiplas amostras, por isso cada uma é separada por vírgulas;
- ```-2 amostra_R2_1.fastq.gz,amostra_R2_2.fastq.gz,amostra_R2_3.fastq.gz...``` indica o arquivo FASTQ contendo as leituras Reverse (Read 2). No caso, estão sendo utilizadas múltiplas amostras, por isso cada uma é separada por vírgulas;
- ```|``` O | envia a saída do Bowtie2 diretamente para outro programa, sem criar um arquivo intermediário. Como teríamos que transformar o arquivo .sam em .bam após o alinhamento, o | será o início do comando para fazer esse processo em uma etapa só:
- ```samtools view / -b``` envia a saída do Bowtie2 (arquivo .sam) diretamente para o samtools, que o transforma em .bam;
- ```-o alinhamento.bam``` define o nome do arquivo .bam

## 5.4) Ordenando e criando o índice do .bam

A maioria das ferramentas de análise e estatísticas, que realizaremos no próximo passo, exige que o BAM esteja ordenado por posição genômica. Por isso, executaremos:

```
samtools sort alinhamento.bam -o alinhamento.sorted.bam
```

Após isso, criaremos o índice do .bam utilizando:

```
samtools index alinhamento.sorted.bam
```

Que criará um arquivo ```alinhamento.sorted.bam.bai```.

O índice permite acessar rapidamente uma região do genoma sem ler todo o arquivo, e é indispensável para programas como: IGV, bcftools, GATK, FreeBayes, samtools tview.

## 5.5) Estatísticas e visualização do alinhamento


# 6- Rodando Kelpie
