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
