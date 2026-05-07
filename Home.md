assembly_summary_refseq.txt を ~/data/ncbi-genomes/ に毎日ダウンロードしている.

真核生物においてreferenceとなっている生物を抜き出し、FASTAファイルをダウンロードするには、
```
$ cat ~/data/ncbi-genomes/assembly_summary_refseq.txt | extract_organisms.pl -er > assembly_summary_refseq.eukaryote_reference
$ cat assembly_summary_refseq.eukaryote_reference | get_faa_files.pl -o faa > download.log 2> download.err
$ gz faa/*.gz
```

# human-mouse

human, mouseのゲノムのIDを抽出するには、

```
$ cat ~/data/ncbi-genomes/assembly_summary_refseq.txt | extract_human_mouse.pl -r | vt
#assembly_accession  bioproject  biosample  wgs_master  refseq_category   taxid  species_taxid  organism_name  infraspecific_name  isolate  version_status  assembly_level  release_type  genome_rep  seq_rel_date  asm_name    asm_submitter                gbrs_paired_asm   paired_asm_comp  ftp_path                                                                              excluded_from_refseq  relation_to_type_material  asm_not_live_date  assembly_type          group                 genome_size  genome_size_ungapped  gc_percent  replicon_count  scaffold_count  contig_count  annotation_provider  annotation_name              annotation_date  total_gene_count  protein_coding_gene_count  non_coding_gene_count  pubmed_id
GCF_000001405.40     PRJNA168    na         na          reference genome  9606   9606           Homo sapiens   na                  na       latest          Chromosome      Patch         Full        2022-02-03    GRCh38.p14  Genome Reference Consortium  GCA_000001405.29  different        https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/405/GCF_000001405.40_GRCh38.p14  na                    na                         na                 haploid-with-alt-loci  vertebrate_mammalian  3099441038   2948318359            41.000000   24              470             35611         NCBI RefSeq          GCF_000001405.40-RS_2024_08  2024-08-23       59715             20078                      22163                  7219534;10508508;10830953;11237011;11780052;12508121;12815422;12853948;14574404;15057823;15057824;15164053;15164054;15372022;15496913;15616553;15772651;15815621;16177791;16421571;16541075;16554811;16572171;16625196;16641997;16710414;18477386
GCF_000001635.27     PRJNA169    na         na          reference genome  10090  10090          Mus musculus   strain=C57BL/6J     na       latest          Chromosome      Major         Full        2020-06-24    GRCm39      Genome Reference Consortium  GCA_000001635.9   identical        https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/635/GCF_000001635.27_GRCm39      na                    na                         na                 haploid                vertebrate_mammalian  2728206152   2654605538            42.000000   21              101             21254         NCBI RefSeq          GCF_000001635.27-RS_2024_02  2024-02-01       50763             22198                      17705                  12954771;19468303;21750661
```

human, mouse のFASTAファイルを、faa/ ディレクトリ内にダウンロードするには、
```
$ cat ~/data/ncbi-genomes/assembly_summary_refseq.txt | extract_human_mouse.pl -r | get_faa_files.pl -o faa
Download: GCF_000001405.40_GRCh38.p14_protein.faa.gz
Download: GCF_000001635.27_GRCm39_protein.faa.gz
$ gz faa/*.gz
```

# HomoloGene
* ヒト、マウス、動物、植物、菌類など、モデル生物を中心に、21生物種の遺伝子が含まれている.
* 44,233 の HomoloGene groupsからなる.

## human
* 18,713 groups for 19,129 genes

## mouse
* 19,032 groups for 21,207 genes

## human-mouse
* 16,766 groups が、ヒトとマウス、両方の遺伝子を含んでいる.

### one-to-one
* 16,482 groups

### not one-to-one
* 284 groups

one-to-many
* 214 groups

many-to-one
* 60 groups

many-to-many
* 10 groups

# NCBI Orthologs
* [16,776 pairs](https://github.com/dbcls/ncbi-orthologs-rdf/blob/main/tsv/human_mouse.tsv): 全て、1対1の対応関係であった
  * __15,679__ pairs は、__HomoloGene__ から変わっていない
  * __112:__ included in one-to-many or many-to-many __HomoloGene__
  * __985:__ new __NCBI Orthologs__ pairs

human 102724828
* This record has been withdrawn by NCBI because the model on which it was based was not predicted in a later annotation.

human 84953
* This record was replaced with[ Gene ID: 9645](https://www.ncbi.nlm.nih.gov/gene/9645)

mouse 100504195
* This record was replaced with[ Gene ID: 320878](https://www.ncbi.nlm.nih.gov/gene/320878)

human
* __NAT1__ ncbigene:9 
* __NAT2__ ncbigene:10

mouse
* __Nat1__ ncbigene:17960
* __Nat2__ ncbigene:17961

### Homologene
* NAT1 - Nat2
* NAT2 - Nat1

### NCBI Orthologs
* NAT1 - Nat1

# Human

```
$ c ~/github/bioal/ncbi-genomes/data/assembly_summary_refseq.txt l extract_organisms.pl human > assembly_summary_refseq.tsv
```

## Human T2T genome
NCBI
```
$ get.file ftp.ncbi.nlm.nih.gov/genomes/all/GCF/009/914/755/GCF_009914755.1_T2T-CHM13v2.0/GCF_009914755.1_T2T-CHM13v2.0_genomic.fna.gz
$ gz GCF_009914755.1_T2T-CHM13v2.0_genomic.fna.gz
$ mkdir t2t
$ go t2t
$ c ../GCF_009914755.1_T2T-CHM13v2.0_genomic.fna l divide_fasta_by_chr.pl &
```
UCSC
```
$ curl -LOR https://hgdownload.soe.ucsc.edu/goldenPath/hs1/bigZips/hs1.fa.gz
$ gz hs1.fa.gz
$ mkdir hs1
$ go hs1
$ c ../hs1.fa l divide_fasta_by_chr.pl &
```
diff
```
$ diff -r t2t hs1
Only in hs1: chrM.fa
```
* UCSCの方にだけ、chrMがある.
* 小文字マスクの場所は、だいぶ違っている。

## Human T2T paralog

The T2Tgenome has now been decoded, allowing accurate identification of paralogs for the first time.

This has made it possible to analyze paranagogous promoters.

```
$ cd ~/data/human/
$ ln -s GCF_009914755.1_T2T-CHM13v2.0_protein.faa chm13
$ diamond.pl chm13 chm13 > log 2> err &
```
dgx1におけるdiamondの所要時間: 6分10秒