sh mkdir -p -v outputs

set design_name corea


## Defind the library files
set target_library "../../../library/adk.db"
set link_library "../../../library/adk.db $target_library"
read_db $target_library

# Bus naming style for Verilog 
set bus_naming_style {%s[%d]}

# Read input design files 
source ../2.insert_edt_occ/${design_name}.dc_shell_import_script

# Synthesize the top module  
elaborate ${design_name}
set_size_only [get_cells tessent_persistent_cell_* -hier -filter {is_hierarchical==false}] -all_instances 
link

# Check design for inconsistencies 
check_design

# Timing specification 
create_clock -period 10 -waveform {0 5} clka 
create_clock -period 10 -waveform {0 5} clkb 


# Avoid assign statements in the synthesized netlist. 
set_fix_multiple_port_nets -feedthroughs -outputs -buffer_constants

# Compile design 
uniquify
compile -map_effort medium

# Report design results for TOP design 
report_area > outputs/${design_name}_dc_script_report.out
report_constraint -all_violators -verbose >> outputs/${design_name}_dc_script_report.out
report_timing -path full -delay max >> outputs/${design_name}_dc_script_report.out
report_reference >> outputs/${design_name}_dc_script_report.out

write -f verilog -hierarchy -o outputs/${design_name}_top_gate.v

sh rm *.syn *.pvl *.mr

exit