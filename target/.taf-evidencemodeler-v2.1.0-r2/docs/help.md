taf-evidencemodeler 2.1.0-r2

EVidenceModeler combines ab initio gene predictions plus protein and transcript
alignment evidence into weighted consensus eukaryotic gene models.

Usage:
  taf-evidencemodeler --help
  taf-evidencemodeler --version
  taf-evidencemodeler EVidenceModeler --help
  taf-evidencemodeler EVidenceModeler [EVM OPTIONS]
  taf-evidencemodeler helper-command [HELPER OPTIONS]
  taf-evidencemodeler -- [OPTION-LEADING EVM OPTIONS]
  taf-evidencemodeler --compile

Wrapper options:
  -h, --help       Show this help text
  -v, --version    Show package version
  --compile        Print generated shell code instead of running it
  --               Pass following args to the default EVidenceModeler command

Examples:
  taf-evidencemodeler EVidenceModeler --help
  taf-evidencemodeler -- --version
  taf-evidencemodeler EVidenceModeler --sample_id sample1 --genome genome.fa \
    --weights weights.txt --gene_predictions gene_predictions.gff3 \
    --protein_alignments protein_alignments.gff3 \
    --transcript_alignments transcript_alignments.gff3 \
    --segmentSize 100000 --overlapSize 10000 --CPU 8

Bundled upstream sample:
  mkdir evm-test
  cd evm-test
  taf-evidencemodeler cp -a /opt/evidencemodeler/testing/. .
  taf-evidencemodeler EVidenceModeler --sample_id smalltest \
    --genome genome.fasta --weights weights.txt \
    --gene_predictions gene_predictions.gff3 \
    --protein_alignments protein_alignments.gff3 \
    --transcript_alignments transcript_alignments.gff3 \
    --segmentSize 100000 --overlapSize 10000 --CPU 4

Expected main outputs:
  smalltest.EVM.gff3, smalltest.EVM.pep, smalltest.EVM.cds,
  smalltest.EVM.bed

Required EVM inputs:
  --sample_id, --genome, --weights, --gene_predictions, --segmentSize,
  --overlapSize. Optional evidence includes --protein_alignments,
  --transcript_alignments, --repeats, and --terminalExonsFile.

Included helper commands:
  ParaFly, create_weights_file.pl, partition_EVM_inputs.pl,
  write_EVM_commands.pl, execute_EVM_commands.pl,
  recombine_EVM_partial_outputs.pl, convert_EVM_outputs_to_GFF3.pl,
  gff3_file_to_proteins.pl, gene_gff3_to_bed.pl,
  augustus_GFF3_to_EVM_GFF3.pl, braker_GTF_to_EVM_GFF3.pl,
  genomeThreader_to_evm_gff3.pl, miniprot_GFF_2_EVM_GFF3.py, BPbtab.pl,
  prepare_Jigsaw_formats.pl, gff3_genes_to_gff2.pl.

Command mode:
  The first non-option argument is treated as an executable in the container.
  For normal use, spell out the upstream command:

    taf-evidencemodeler EVidenceModeler ...
    taf-evidencemodeler create_weights_file.pl -h
    taf-evidencemodeler -- --help

Scope:
  EVM combines evidence generated elsewhere. This image does not bundle
  AUGUSTUS, BRAKER, SNAP, GeneMark, GenomeThreader, Exonerate, miniprot, PASA,
  or other predictors/aligners. Use included helpers to convert evidence to
  EVM-compatible GFF3 where needed.

Notes:
  Legacy BTAB and GFF2/Jigsaw helpers are included for compatibility.
  BioPerl Bio::SearchIO, EUK_MODULES, and PERL5LIB are configured for older
  helper scripts. Native image platforms are linux/amd64 and linux/arm64.
  Upstream EVidenceModeler 2.1.0 is no longer actively maintained as of 2024.

Citation:
  Haas et al. 2008, Genome Biology 9:R7.
  doi:10.1186/gb-2008-9-1-r7, PMID:18190707
