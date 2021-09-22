## Arguments for analysis and visualization
<table border=3>
   <tr>
      <td width="350">Argument name(s)</td>
      <td width="135">Default value</td>
      <td>Descriptions</td>
      <td>Example</td>
   </tr>
   <tr>
      <td colspan="4" align="center">Required arguments</td>
   </tr>
   <tr>
      <td>--output, -o</td>
      <td>NULL</td>
      <td>The path for storing output files. This path must end with a folder.</td>
      <td> -o examples/output</td>
   </tr>
   <tr>
      <td>--picture, -p</td>
      <td>NULL</td>
      <td>The path for storing output images. This path must end with a folder.</td>
      <td> -p examples/pic</td>
   </tr>
   <tr>
      <td colspan="4" align="center">Optional arguments</td>
   </tr>
   <tr>
      <td>--file, -f</td>
      <td>NULL</td>
      <td>The relative path of the input MAF file</td>
      <td> -f examples/test_data/maf/TCGA_test.maf</td>
   </tr>
   <tr>
      <td>--significantly_mutated_gene, -smg</td>
      <td>False </td>
      <td>Implement significantly mutated gene detection for input cohort</td>
      <td> -smg</td>
   </tr>
   <tr>
      <td>--known_cancer_gene_annotaiton, -kcga</td>
      <td>False </td>
      <td>Annotate known cancer gene in MAFs</td>
      <td> -kcga</td>
   </tr>
   <tr>
      <td>--tumor_mutation_burden, -tmb</td>
      <td>[]</td>
      <td>Calculate tumor mutation burden for each sample and generate a summary table</td>
      <td> -tmb 60456963  ;  the value indicates the sequencing taget region</td>
   </tr>
   <tr>
      <td>--comut_analysis, -cm</td>
      <td>False </td>
      <td>Summarize mutation counts and mutation types of genes for each sample</td>
      <td> -cm</td>
   </tr>
   <tr>
      <td>--comut_plot, -cmp</td>
      <td>[]</td>
      <td>Generate CoMut plot for input cohort</td>
      <td> -cmp examples/tsv/comut.tsv examples/tsv/comut_info.tsv 0 comut.pdf  :  input of CoMut plot and ouput of the figure with selected format </td>
   </tr>
   <tr>
      <td>--mutational_signature, -ms</td>
      <td>[]</td>
      <td>Estimate optimal number of sinatures, extract mutational signatures for input cohort, and perform visualization</td>
      <td>Two types of methods to implement estimation.
        <ol>
          <li>Signature refitting</li>
            <p>-ms 0 "[SBS1, SBS5, SBS40, SBS87]" : The parameter enter a list of COSMIC signatures.</p>
          <li>NMF
            <ul>
              <li>-ms 1 "[2,9,10]"  :  (step 1) Estimate optimal number of mutational signatures (2-9) with 10 epoch; </li>
              <li>-ms 2 "[3]"  : (step 2) Generate plots  according to extracted 3 mutational signatures</li>
            </ul>
          </li>
        </ol>
      </td>
   </tr>
   <tr>
      <td>--hrd_score, -hrd</td>
      <td>[]</td>
      <td>Calculate HRD score for each sample, generate a summary table,  and perform visualization</td>
      <td> -hrd examples/tsv/hrd.tsv grch37  : enter the summarized CNAs of input cohort with information of  genome reference that users employed</td>
   </tr>
   <tr>
      <td>--wgd_cin, -wgdcin</td>
      <td>NULL</td>
      <td>Calculate CIN level for each sample, identify WGD cohort, generate a summary table, and perform visualization</td>
      <td> -wgdcin examples/tsv/hrd.tsv  : enter the summarized CNAs of input cohort </td>
   </tr>
   <tr>
      <td>--hcw_comparison, -hcwc</td>
      <td>[]</td>
      <td>Comparison of HRD score, CIN level and WGD for each sample with different timing. The example is the data for a cohort of patients before and after treatment.</td>
      <td> -hcwc examples/tsv/hcw_comparison.tsv grch37  : enter the summarized CNAs of input cohort with information of  genome reference that users employed</td>
   </tr>
   <tr>
      <td>--oncokb_annotator, -oncokb</td>
      <td>[]</td>
      <td>Annotate actionable mutation(drug) and perform visualization</td>
      <td> -oncokb ../oncokb-annotator/  [your_oncokb_token]   4   examples/test_data/oncokb/clinical_input.txt  : enter the path of oncokb-annotator, your personal API token of  OncoKB,  choose evidence levels (4 for Level 1-4, 3 for Level 1-3, etc.) for visualization, and the path of  clinical data of input cohort </td>
   </tr>
</table>