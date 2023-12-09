set_context dft -rtl -design_id rtl1
set_tsdb_output_directory ../tsdb_outdir

read_cell_library ../../../library/adk.tcelllib 
read_verilog ../../../library/mems/SYNC_1R1W_16x8.v -exclude_from_file_dictionary

read_verilog ../design/corea.v

set_current_design corea

set_design_level physical_block

add_clocks clka -period 10ns
add_clocks clkb -period 13.2ns
add_clocks clkc -period 14ns

set_dft_specification_requirements -memory_test on

check_design_rules

set_config_value /DefaultsSpecification(user)/DftSpecification/use_rtl_cells off
set_config_value /DefaultsSpecification(user)/DftSpecification/use_synchronizer_cell_with_reset off


set spec [create_dft_spec]

report_config_dat $spec
process_dft_spec
extract_icl

set spec [create_patterns_spec]
report_config_data $spec
process_patterns_specification
set_simulation_library_sources -v ../../../library/adk.v -y ../../../library/mems/ -extension v
run_testbench_simulations