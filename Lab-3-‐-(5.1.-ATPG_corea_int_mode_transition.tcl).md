set_context patterns -scan
set_tsdb_output_directory ../../../tsdb_outdir

read_cell_library ../../../../../library/adk.tcelllib 
read_verilog ../../../../../library/mems/SYNC_1R1W_16x8.v -exclude_from_file_dictionary

read_design corea -design_id gate
set_current_design corea

set_current_mode edt_transition_intest -type internal
import_scan_mode int_mode -fast_capture_mode on

add_black_boxes -mod SYNC_1R1W_16x8 
add_input_constraints -hold
add_output_masks -all

check_design_rules

report_clocks

report_core_instances

set_fault_type transition

set_external_capture_options -pll_cycles 5 [lindex [get_timeplate_list] 0]

create_patterns 

write_tsdb_data -replace

system mkdir -p -v simulations

write_patterns ./simulations/corea_int_mode_serial.v   -verilog -serial -replace -parameter_list {SIM_TOP_NAME serial_TB SIM_KEEP_PATH 1}
write_patterns ./simulations/corea_int_mode_parallel.v -verilog -parallel -replace -parameter_list {SIM_TOP_NAME parallel_TB SIM_KEEP_PATH 1}

