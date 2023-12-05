#//	
#//	 ---  |   |     /\       ----   ----               /|
#//	|   | |   |    /  \    |      |                   / |          
#//	|_ _| |- -|   /    \    ----  |----   ========      |
#//	|     |   |  /------\       | |       ========      |          
##//	|     |   | /        \  ----   ----               __|__


### context "dft rtl" tells the tool to enter into RTL insertion mode, design_id tells to create a seperate directory in tsdb for this particular below insertion steps. -design_id <your custom name for this insertion , for example first_insertion> 
set_context dft -rtl -design_id first_insr

## specify the output directory where you want to dump the outputs of mbist insertion
set_tsdb_output_directory ../tsdb_outdir

## provide the design files and library files 
read_cell_library ../../library/adk.tcelllib

read_verilog ../../library/mems/SYNC_1R1W_16x8.v -exclude_from_file_dictionary -verbose

read_verilog ../design/corea.v -verbose

## Elaborate the design
set_current_design corea

# set the design level to either chip, physical_block or sub_block
# chip - Design top module  is at chip level 
# physical block - Design top module  is at block level -> It is considered as a block for both logical - DFT and PD
# Sub block - Design top module  is at block level -> It is considered as a block only logical - DFT and not by PD team.
set_design_level physical_block

## declare the clocks and constraints 
add_clocks 0 clka -period 10ns
add_clocks 0 clkb -period 13.2ns
##add_clocks 0 clkc -period 14ns
report_clocks

set_dft_specification_requirements -memory_test on

#//	
#//	 ---  |   |     /\       ----   ----            ----
#//	|   | |   |    /  \    |      |                     |   
#//	|_ _| |- -|   /    \    ----  |----   ========   __/
#//	|     |   |  /------\       | |       ========  |       
#//	|     |   | /        \  ----   ----              ------

## DFT Signals
#add_dft_signal ltest_en int_mode ext_mode tck_occ_en int_ltest_en ext_ltest_en // should be enabled if we go for wrappers in scan
add_dft_signal ltest_en
add_dft_signal scan_en   -source_node scan_en
add_dft_signal shift_capture_clock -source_node test_clock


check_design_rules



#//	
#//	 ---  |   |     /\       ----   ----            ----
#//	|   | |   |    /  \    |      |                     |   
#//	|_ _| |- -|   /    \    ----  |----   ========   __/
#//	|     |   |  /------\       | |       ========     \      
#//	|     |   | /        \  ----   ----             ____|


##create a template of the settings for MBIST / JTAG insertion - which can be editable. 
create_dft_specification

report_config_data 

### This command will start inserting the mbist/sib network logic ( hardware implementation)
process_dft_specification


## Till above command, tool will be in insertion state, giving below command will make the tool to shift to setup state
extract_icl ;## This will write out the final ICL file and SDC constraints for the top level design module. 




#//	
#//	 ---  |   |     /\       ----   ----              /
#//	|   | |   |    /  \    |      |                  / |      
#//	|_ _| |- -|   /    \    ----  |----   ========  |__|__
#//	|     |   |  /------\       | |       ========     |      
#//	|     |   | /        \  ----   ----                |

#create_patterns_spec
set spec1 [create_patterns_specification]

report_config_data $spec1 

## This will start creating the patterns which are required for mbist/sib network 
process_patterns_specification


## This command will prepare the RTL file list to be read in synthesis tool ( DC supportive)
write_design_import_script -use_relative_path_to . -replace

#//	
#//	 ---  |   |     /\       ----   ----             ---- 
#//	|   | |   |    /  \    |      |                 |       
#//	|_ _| |- -|   /    \    ----  |----   ========  |___
#//	|     |   |  /------\       | |       ========      |      
#//	|     |   | /        \  ----   ----             ____|


## We can invoke the simuation tool via mentor tessent inorder to perform simulations in same shell/session.

## if we want to provide any additional library files which are in verilog format that are supported in simulator
set_simulation_library_sources -v ../../library/adk.v -y ../../library/mems -extension v

report_simulation_library_sources

## This command will create the  setup/compilation/simulation command files automatically supported by all tools and also exceutes them
#run_testbench_simualtions -<options> ; default it will write questa supportive files
run_testbench_simulations
