set_context patterns 
set_tsdb_output_directory ../tsdb_outdir

read_cell_library ../../../library/adk.tcelllib 

read_design corea -design_id gate -view interface
set_current_design corea

set spec [create_patterns_spec]
report_config_data $spec
process_patterns_specification

set_simulation_library_sources -v ../../../library/adk.v -y ../../../library/mems/ -extension v
run_testbench_simulations 
 