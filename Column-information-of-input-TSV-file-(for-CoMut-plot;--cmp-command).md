#### Column information of input TSV file (for CoMut plot; -cmp command):
##### Input 1
<table>
   <tr>
      <td>Columns</td>
      <td>Descriptions</td>
      <td>Data preparation</td>
      <td>In the detailed format please refer to examples below</td>
   </tr>
   <tr>
      <td>Same Patient</td>
      <td>The path of information for each paired sample</td>
      <td>User-defined TSV file </td>
      <td>examples/test_data/comut/sp.tsv</td>
   </tr>
   <tr>
      <td>Copy Number Alteration </td>
      <td>The path of CNA data for each sample</td>
      <td>User-defined TSV file from the output of CNA calling</td>
      <td>examples/test_data/comut/cna.tsv</td>
   </tr>
   <tr>
      <td>Mutation Type</td>
      <td>The path of mutation types of genes for each sample</td>
      <td>Mutscape output of CoMut plot analysis (-cm)</td>
      <td>examples/test_data/comut/mutation_data.tsv</td>
   </tr>
   <tr>
      <td>Purity </td>
      <td>The path of tumor purity for each sample</td>
      <td>User-defined TSV file from the ouput of purity estimation </td>
      <td>examples/test_data/comut/purity.tsv</td>
   </tr>
   <tr>
      <td>Mutation Signature</td>
      <td>The path of singature contributions for each sample</td>
      <td>Mutscape output of mutational signature analysis (-ms)</td>
      <td>examples/test_data/comut/sig_contribution.tsv</td>
   </tr>
   <tr>
      <td>Mutation Classification</td>
      <td>The path of mutation counts for each sample</td>
      <td>Mutscape output of CoMut plot analysis (-cm)</td>
      <td>examples/test_data/comut/mutation_count.tsv</td>
   </tr>
   <tr>
      <td>Frequency</td>
      <td>The path of mutation frequency of genes for each sample</td>
      <td>User-defined TSV file </td>
      <td></td>
   </tr>
   <tr>
      <td>Whole Genome Doubling</td>
      <td>The path of information of identified WGD samples</td>
      <td>Mutscape output of WGD analysis (-wgdcin)</td>
      <td>examples/test_data/comut/wgd.tsv</td>
   </tr>
</table>

##### Input 2
<table>
   <tr>
      <td>Columns</td>
      <td>Descriptions</td>
      <td>Data preparation</td>
   </tr>
   <tr>
      <td>Copy Number Alteration</td>
      <td>Selected genes of CNAs for Visualization</td>
      <td>Genes according to GISTIC2 or or known cancer gene annotation from other tools</td>
   </tr>
   <tr>
      <td>Mutation Type</td>
      <td>Selected genes of short variants for Visualization</td>
      <td>Genes according to significantly mutated gene detection or known cancer gene annotation from MutScape</td>
   </tr>
   <tr>
      <td>Mutation Signature</td>
      <td>Name of signatures</td>
      <td>User-defined names according to cosine similarity between identified signatures and COSMIC signatures</td>
   </tr>
</table>