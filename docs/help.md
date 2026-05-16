# taf-evidencemodeler Help

EVidenceModeler (EVM) combines ab initio gene predictions and protein or
transcript alignment evidence into weighted consensus eukaryotic gene models.

Usage:
  taf-evidencemodeler --help
  taf-evidencemodeler --version
  taf-evidencemodeler EVidenceModeler --help
  taf-evidencemodeler EVidenceModeler [EVM OPTIONS]
  taf-evidencemodeler helper-command [HELPER OPTIONS]
  taf-evidencemodeler -- [OPTION-LEADING EVM OPTIONS]
  taf-evidencemodeler --compile

TAFFISH wrapper options:
  -h, --help       Show this app help
  -v, --version    Show TAFFISH package/version information
  --compile        Print generated shell code instead of running it
  --               Stop wrapper option parsing and pass following args to the
                   default upstream command, EVidenceModeler

Common examples:
  taf-evidencemodeler EVidenceModeler --help
  taf-evidencemodeler -- --version

  taf-evidencemodeler EVidenceModeler \
    --sample_id sample1 \
    --genome genome.fa \
    --weights weights.txt \
    --gene_predictions gene_predictions.gff3 \
    --protein_alignments protein_alignments.gff3 \
    --transcript_alignments transcript_alignments.gff3 \
    --segmentSize 100000 \
    --overlapSize 10000 \
    --CPU 8

Run the bundled upstream sample:
  mkdir evm-test
  cd evm-test
  taf-evidencemodeler cp -a /opt/evidencemodeler/testing/. .
  taf-evidencemodeler EVidenceModeler \
    --sample_id smalltest \
    --genome genome.fasta \
    --weights weights.txt \
    --gene_predictions gene_predictions.gff3 \
    --protein_alignments protein_alignments.gff3 \
    --transcript_alignments transcript_alignments.gff3 \
    --segmentSize 100000 \
    --overlapSize 10000 \
    --CPU 4

Expected main outputs:
  smalltest.EVM.gff3
  smalltest.EVM.pep
  smalltest.EVM.cds
  smalltest.EVM.bed

Required EVM inputs:
  --sample_id
  --genome
  --weights
  --gene_predictions
  --segmentSize
  --overlapSize

Optional evidence inputs:
  --protein_alignments
  --transcript_alignments
  --repeats
  --terminalExonsFile

Included helper commands:
  ParaFly
  create_weights_file.pl
  partition_EVM_inputs.pl
  write_EVM_commands.pl
  execute_EVM_commands.pl
  recombine_EVM_partial_outputs.pl
  convert_EVM_outputs_to_GFF3.pl
  gff3_file_to_proteins.pl
  gene_gff3_to_bed.pl
  augustus_GFF3_to_EVM_GFF3.pl
  braker_GTF_to_EVM_GFF3.pl
  genomeThreader_to_evm_gff3.pl
  miniprot_GFF_2_EVM_GFF3.py
  BPbtab.pl
  prepare_Jigsaw_formats.pl
  gff3_genes_to_gff2.pl

Command-mode note:
  This is a TAFFISH tool app. The first non-option argument is treated as an
  executable inside the same container. For normal use, spell out the upstream
  command:

    taf-evidencemodeler EVidenceModeler ...
    taf-evidencemodeler create_weights_file.pl -h

  Use "--" mainly when passing option-leading arguments to the default
  EVidenceModeler command:

    taf-evidencemodeler -- --help

Scope:
  EVM combines already generated evidence. This image does not bundle AUGUSTUS,
  BRAKER, SNAP, GeneMark, GenomeThreader, Exonerate, miniprot, PASA, or other
  predictors/aligners. Use their outputs, convert them to EVM-compatible GFF3
  with the included helpers where needed, then run EVidenceModeler.

Legacy helpers:
  Older upstream preparation utilities for BTAB and GFF2/Jigsaw conversion are
  included for compatibility:

    taf-evidencemodeler BPbtab.pl < blast.output > blast.output.btab
    taf-evidencemodeler prepare_Jigsaw_formats.pl -h
    taf-evidencemodeler gff3_genes_to_gff2.pl

  The image includes BioPerl Bio::SearchIO for BPbtab.pl and sets EUK_MODULES
  plus PERL5LIB to the bundled EVM PerlLib directory for older helper scripts.

Platform:
  Native builds are declared for linux/amd64 and linux/arm64. On Apple Silicon,
  Docker or Podman should normally use the arm64 image once published. For
  compatibility testing with an amd64 image:

    TAFFISH_CONTAINER_BACKEND=docker \
    TAFFISH_DOCKER_RUN_ARGS="--platform linux/amd64" \
    taf-evidencemodeler EVidenceModeler --help

Notes:
  Upstream EVidenceModeler 2.1.0 is no longer actively maintained as of 2024.
  This app packages the existing release for reproducible use.

Citation:
  Haas et al. 2008, Genome Biology 9:R7.
  DOI: 10.1186/gb-2008-9-1-r7
  PMID: 18190707
