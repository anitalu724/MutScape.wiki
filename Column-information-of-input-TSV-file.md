# For VCFs as input 
<table border=3>
   <tr>
      <td>Columns</td>
      <td>Descriptions</td>
   </tr>
   <tr>
      <td>NORMAL </td>
      <td>Each matched normal sample name </td>
   </tr>
   <tr>
      <td>TUMOR</td>
      <td>Each tumor sample name </td>
   </tr>
   <tr>
      <td>MuSE </td>
      <td>Paths of MuSE VCF for each sample </td>
   </tr>
   <tr>
      <td>Mutect2</td>
      <td>Paths of Mutect2 VCF for each sample </td>
   </tr>
   <tr>
      <td>SomaticSniper</td>
      <td>Paths of SomaticSniper VCF for each sample </td>
   </tr>
   <tr>
      <td>Strelka2</td>
      <td>Paths of Strelka2 VCF for each sample </td>
   </tr>
   <tr>
      <td>VarScan2</td>
      <td>Paths of VarScan2 VCF for each sample </td>
   </tr>
   <tr>
      <td>Dragen</td>
      <td>Paths of Dragen VCF for each sample </td>
   </tr>
   <tr>
      <td>At Least # CALLS</td>
      <td>Self-defined criteria for further filtering (ex: Given that users enter 2 here, MutScape retains mutations that are identified by at least 2 variant callers) </td>
   </tr>
   <tr>
      <td>At Most # REJECT</td>
      <td>Self-defined criteria for further filtering (ex: Given that users enter 1 here, MutScape discards mutations that are rejected by at most 1 caller) </td>
   </tr>
</table>
🎗️ Users should utilize unfiltered VCFs as inputs when employing the **REJECT** information to filter variants that failed to pass the threshold.

# For MAFs as input
<table border=3>
   <tr>
      <td>Columns</td>
      <td>Descriptions</td>
   </tr>
   <tr>
      <td>MAF</td>
      <td>Paths of MAF for each sample</td>
   </tr>
</table>