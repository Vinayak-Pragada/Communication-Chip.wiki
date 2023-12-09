set_context dft -scan   -design_id gate -hier
set_tsdb_output_directory ../tsdb_outdir

read_cell_library ../../../library/adk.tcelllib 

read_verilog ../3.synthesis/outputs/corea_top_gate.v

read_design corea -design_id rtl2 -icl_only
set_current_design corea


add_black_boxes -auto


set_design_level physical_block
check_design_rules
report_sub_chains
report_clocks
set_wrapper_analysis_options -exclude_ports [get_ports *edt_channel*]
set_wrapper_analysis_options -exclude_ports [get_ports *clk*]
set_wrapper_analysis_options -exclude_ports [get_ports *ijtag*]
set_dedicated_wrapper_cell_options on -ports rst
analyze_wrapper_cells

add_scan_mode int_mode -edt_instances corea_rtl2_tessent_edt_c1_inst
add_scan_mode ext_mode -chain_length 32
analyze_scan_chains
report_scan_chains
report_scan_cells
insert_test_logic

set_context patterns -scan

foreach_in_collection mode_wrapper [get_config_elements Core(corea)/Scan/Mode -part tcd -silent] {
  set mode_name [get_config_value $mode_wrapper -id <0>]
  puts "Mode name found from the above mode_wrapper variable using get_config_elements: $mode_name"
  set mode_type [get_config_value type -in $mode_wrapper]
  puts "Mode type found from the above mode_wrapper variable using get_config_elements: $mode_type"
  import_scan_mode $mode_name
  #In setup mode
  report_clocks
  add_black_boxes -auto
  check_design_rules
      #In Analysis mode
      report_clocks
      if {$mode_type eq "external"} {
        report_scan_cells
        set_attribute_value [get_ports *edt_channel*] -name ignore_for_graybox
        analyze_graybox
        write_design -tsdb -graybox -verbose
      }
  set_system_mode setup
}