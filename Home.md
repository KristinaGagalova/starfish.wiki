Welcome to the starfish wiki!

This is a list of errors I found in Starfish, to start troubleshooting the tool

Error messages in gff:
1. Remove extra `_` in names
```
error: Bsoro_WAI2406_003851-T1 ... is being parsed into >2 components using separator '_'
Make sure ALL gene feature names are formatted like <genomeID><separator><featureID>
```
2. Name= in mRNA
Include Name field that contains the ID only of the gene
```
[Mon Jul 28 00:00:58 2025] error: Bsoro_WAI2406_003851-T1 on line BsoroWAI2406_CM017979 funannotate   mRNA    222294  226495  .       -       .       ID=Bsoro_WAI2406_003851-T1;Parent=Bsoro_WAI2406_003851;product=hypothetical protein;Dbxref=PFAM:PF00248;;Name=Bsoro_WAI2406_003851-T1 in /home/kgagalova/filetransfer/hgt-results/starfish/gff3/Bsoro_WAI2406.fixed.gff3 is being parsed into >2 
```
3. Syntax error
[issue HERE](https://github.com/egluckthaler/starfish/issues/6) - update the version of starfish. Funny but the version wont show it's changed with `starfish -h` but it will update
