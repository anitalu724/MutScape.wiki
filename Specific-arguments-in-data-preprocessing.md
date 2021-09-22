#  MutScape specific arguments for data preprocessing
<table cellpadding="8" border="3">
   <tr>
      <td colspan="2">Argument name(s)</td>
      <td >Default value</td>
      <td >Descriptions</td>
      <td >Example</td>
   </tr>
   <tr>
      <td colspan="5" align="center">Required arguments</td>
   </tr>
   <tr>
      <td colspan="2">--file, -f</td>
      <td>NULL</td>
      <td>The relative path of the input TSV file</td>
      <td> -f examples/tsv/testData_vcf.tsv</td>
   </tr>
   <tr>
      <td colspan="2">--output, -o</td>
      <td>NULL</td>
      <td>The path for storing output files. This path must end with a folder.</td>
      <td> -o examples/output</td>
   </tr>
   <tr>
      <td colspan="2">--meta, -m</td>
      <td>NULL</td>
      <td>The path for storing metafiles. This path must end with a folder.</td>
      <td> -m examples/meta</td>
   </tr>
   
   <tr>
      <td colspan="5" align="center">Optional arguments</td>
   </tr>
   <tr>
      <td colspan="2">--reject_accept, -ra</td>
      <td>NULL</td>
      <td>Remove variants in reject list no matter the result of vcf_filter is pass. Always retain variants in accept list no matter which filter sifts them off.</td>
      <td>-ra reject.vcf accept.vcf : The first parameter should enter the path of reject list, and the second parameter should enter the path of accept list. VCF or TSV format are both supported for the reject and accept list.\</td>
   </tr>
   <tr>
      <td colspan="3">--vcf_filter, -vf</td>
      <td colspan="2">VCF filtering will only be implemented when one or more of the following parameters are given</td>
   </tr>
   <tr>
      <td width="70px" rowspan="4">-vf</td>
      <td width="100px">GI</td>
      <td width="140px">[]</td>
      <td width="250px">Select mutations from one or more genomic positions or specific chromosomal regions</td>
      <td width="200px">
      <ul>
          <li>-vf  GI [1,3]  : chromosome 1 and 3</li>
          <li>-vf  GI [2:4]  : chromosome 2-4</li>
          <li>GI "{1: [*,*], 2 : [1, 300000]}"  : chromosome 1 and position 1-300000 in chromosome 2</li>
      </ul>
</td>
   </tr>
   <tr>
      <td>CI</td>
      <td>[]</td>
      <td>Sift valid mutations based on the information from the VCF file
      <ul>
       <li>DP_N : Coverage of the normal</li>
       <li>DP_T : Coverage of the tumor</li>
       <li>AD_N : Number of reads supporting the alternative allele in the normal</li>
       <li>AD_T : Number of reads supporting the alternative allele in the tumor</li>
       <li>AF_N : Fraction of variant supporting reads in the normal</li>
       <li>AF_T : Fraction of variant supporting reads in the tumor</li>
       <li>NLOD : Normal LOD score</li>
       <li>TLOD : Tumor LOD score</li>
      </ul>
      </td>
      <td> -vf  CI "15,15,0,6,0,0.05,8,8"  : Sift mutations with the criteria (total depth of reads in normal>15, total depth of reads in tumor>15, mutant allelic depth in normal=0, mutant allelic depth in tumor≧6,  mutant allelic fraction in normal=0, mutant allelic fraction in tumor≧0.05, normal LOD score≧8, tumor LOD score≧8)</td>
   </tr>
   <tr>
      <td>PA</td>
      <td>0</td>
      <td>Keep or exclude mutations with non-PASS tag</td>
      <td> -vf  PA 1  : exclude; -vf  PA 0  : keep </td>
   </tr>
   <tr>
      <td>AV</td>
      <td>[]</td>
      <td>Discard false-positive calls from FFPE samples with values > a given threshold, which is only for Mutect2 VCF files</td>
      <td> -vf  AV 0.9  : Discard mutations with |(F1R2alt-F2R1alt)/(F1R2alt+F2R1alt)| > 0.9</td>
   </tr>
   <tr>
      <td colspan="2">--vcf2maf, -v2m</td>
      <td>10</td>
      <td>Annotated mutations as common in "FILTER" column of MAFs, which population allele counts across at least one ExAC subpopulation are > defult or a given threshold</td>
      <td> -v2m 8</td>
   </tr>
   <tr>
      <td colspan="3">--maf_filter, -mf</td>
      <td colspan="2">MAF filtering steps will only be implemented when one or more of the following parameters are given</td>
   </tr>
  <tr>
      <td width="50px" rowspan="5">-mf</td>
      <td width="50px">GI</td>
      <td width="100px">[]</td>
      <td width="250px">Select mutations from one or more genomic positions or specific chromosomal regions</td>
      <td width="200px"> -mf  GI [1,3]  : chromosome 1 and 3; GI [2:4]  : chromosome 2-4; GI "{1: [*,*], 2 : [1, 300000]}"  : chromosome 1 and position 1-300000 in chromosome 2</td>
   </tr>
   <tr>
      <td>CI</td>
      <td>[]</td>
      <td>Sift valid muations based on the information in the MAF file</td>
      <td> -mf  CI "15,15,0,6,"  ; Sift mutations with the criteria (total depth of reads in normal>15, total depth of reads in tumor>15, mutant allelic depth in normal=0, mutant allelic depth in tumor≧6) </td>
   </tr>
   <tr>
      <td>TE</td>
      <td>[]</td>
      <td>Exclude non- or low-expressed gene mutations in the specific tissue</td>
      <td> -mf  TE [breast,5]  : exclude low-expressed gene mutations with average expression < 5 in the breast tissue from TCGA samples</td>
   </tr>
   <tr>
      <td>PF</td>
      <td>0</td>
      <td>Filter ‘common_variant’, which annotated by vcf2maf (-v2m)</td>
      <td> -mf  PAC 1  : exclude; -mf  PF 0  : keep</td>
   </tr>
   <tr>
      <td>HY</td>
      <td>inf</td>
      <td>Exclude hypermutators to avoids statistical bias</td>
      <td> -mf  HY 500  ; exclude samples with >500 mutations</td>
   </tr>
</table>