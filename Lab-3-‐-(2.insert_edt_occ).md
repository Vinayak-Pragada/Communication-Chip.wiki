set_context dft -rtl -design_id rtl2
set_tsdb_output_directory ../tsdb_outdir

read_cell_library ../../../library/adk.tcelllib 
read_verilog ../../../library/mems/SYNC_1R1W_16x8.v -exclude_from_file_dictionary ; ## Excluding the file while writing DC Synth script

## This will automatically read the modified/newly created rtls of mbist + functional
read_design corea -design_id first_insr 
set_current_design corea

## logic_test -> to enable edt/occ insertion
set_dft_specification_requirements -logic_test on

## DFT Signals , source node -> port name in the design
add_dft_signal memory_bypass_en tck_occ_en
add_dft_signal ltest_en int_mode ext_mode
add_dft_signal scan_en test_clock edt_update -source_node {scan_en test_clock edt_update}
add_dft_signal edt_clock shift_capture_clock -create_from_other_signals
add_dft_signal int_ltest_en ext_ltest_en

check_design_rules

## in_wrapper is related to DftSpecification configuration settings and not related to scan_wrapper concept
## clock_intercept_node -> This will tell the location in the design for where to add the occ logic
set spec [create_dft_spec -sri_sib_list {occ edt}]
## Explanation for below parameters used in EDT config:
     ## longest_chain_range  -> min , max range of chain length 
     ## scan_chain_count     -> number of internal scan chains
     ## input_channel_count  -> number of external scan input channels
     ## output_channel_count -> number of external scan output channels

read_config_data -in_wrapper $spec -from_string {
  Occ {
    ijtag_host_interface : Sib(occ);
    Controller(first_occ) {
       clock_intercept_node : clka;
    }
    Controller(second_occ) {
       clock_intercept_node : clkb;
    }
    Controller(third_occ) {
      clock_intercept_node : clkc;
    }
  }
  Edt {
    ijtag_host_interface : Sib(edt);
    Controller(c1) {
      longest_chain_range            : 10, 50;
      scan_chain_count               : 15; 
      input_channel_count            : 2; 
      output_channel_count           : 2;
    }
  }
}


## we are not declaring pre-existing channels port names to edt here, this will done in level4 projects. 

report_config_data $spec
process_dft_specification 
extract_icl

## This create_pattern_spec/process_pattern_spec is not going to generate any patterns for scan/edt/occ since scan insertion is next step. So, the below commands will only re-generate the patterns related to MBIST and JTAG network ( The reason for this : New Sib modules are added in this run)
set spec [create_patterns_spec]
report_config_data $spec
process_patterns_specification
set_simulation_library_sources -v ../../../library/adk.v -y ../../../library/mems/ -extension v

run_testbench_simulations

write_design_import_script -use_relative_path_to . -replace
