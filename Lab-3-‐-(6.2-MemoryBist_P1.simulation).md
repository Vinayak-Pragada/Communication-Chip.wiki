# vsim -c -lib dut_work -L dut_work -do "run -all; exit" "+nowarnTFMPC" "+NEWPATH=./patterns_directory" MemoryBist_P1_configuration 
# Start time: 13:12:56 on Oct 01,2022
# ** Note: (vsim-3812) Design is being optimized...
# //  Questa Sim-64
# //  Version 2022.2_1 linux_x86_64 May 19 2022
# //
# //  Copyright 1991-2022 Mentor Graphics Corporation
# //  All Rights Reserved.
# //
# //  QuestaSim and its associated documentation contain trade
# //  secrets and commercial or financial information that are the property of
# //  Mentor Graphics Corporation and are privileged, confidential,
# //  and exempt from disclosure under the Freedom of Information Act,
# //  5 U.S.C. Section 552. Furthermore, this information
# //  is prohibited from disclosure under the Trade Secrets Act,
# //  18 U.S.C. Section 1905.
# //
# Loading work.MemoryBist_P1_configuration(fast)
# Loading work.TB(fast)
# Loading work.cgand(fast)
# Loading work.clock_or02(fast)
# Loading work.sffr(fast)
# Loading work.sffs(fast)
# Loading work.nor02_2x(fast)
# Loading work.clock_mux21(fast)
# Loading work.dff(fast)
# Loading work.nlatch(fast)
# Loading work.nck_dffr(fast)
# Loading work.nck_dff(fast)
# Loading work.ao32(fast)
# Loading work.ao22(fast)
# Loading work.oai22(fast)
# Loading work.oai222(fast)
# Loading work.oai321(fast)
# Loading work.aoi21(fast)
# Loading work.oai32(fast)
# Loading work.aoi22(fast)
# Loading work.oai21(fast)
# Loading work.nor02ii(fast)
# Loading work.or03(fast)
# Loading work.nand02_2x(fast)
# Loading work.buf02(fast)
# Loading work.inv02(fast)
# Loading work.sff(fast)
# Loading work.nck_sffr(fast)
# Loading work.nck_sff(fast)
# Loading work.xnor2(fast)
# Loading work.and02(fast)
# Loading work.nck_sffs(fast)
# Loading work.nand02(fast)
# Loading work.and03(fast)
# Loading work.oai322(fast)
# Loading work.nand03(fast)
# Loading work.nand03_2x(fast)
# Loading work.oai221(fast)
# Loading work.nand04(fast)
# Loading work.dffr(fast)
# Loading work.latch(fast)
# Loading work.nor03_2x(fast)
# Loading work.nor04(fast)
# Loading work.nor03(fast)
# Loading work.ao21(fast)
# Loading work.clock_inv01(fast)
# Loading work.or04(fast)
# Loading work.nor02(fast)
# Loading work.aoi32(fast)
# Loading work.and04(fast)
# Loading work.oai33(fast)
# Loading work.aoi321(fast)
# Loading work.aoi221(fast)
# Loading work.aoi222(fast)
# Loading work.aoi332(fast)
# Loading work.ao221(fast)
# Loading work.aoi322(fast)
# Loading work.aoi33(fast)
# Loading work.xor2_2x(fast)
# Loading work.nor04_2x(fast)
# Loading work.oai422(fast)
# Loading work.cgand(fast__1)
# Loading work.clock_mux21(fast__1)
# Loading work.dffr(fast__1)
# Loading work.buf02(fast__1)
# Loading work.buf04(fast)
# Loading work.fadd1(fast)
# Loading work.hadd1(fast)
# Loading work.xor02(fast)
# Loading work.or02(fast)
# Loading work.mux21(fast)
# Loading work.inv01(fast)
# run -all
# Found New Path ./patterns_directory
# 
# Loading ./patterns_directory/MemoryBist_P1.v.po.name
# 
# Loading ./patterns_directory/MemoryBist_P1.v.0.vec
# 
# 100ns: Pattern_set run_time_prog_initial_settings
# 400ns: Pattern_set run_time_prog
# 400ns:  Setting up MemoryBist controller corea_rtl1_tessent_mbist_c1_controller_inst
# 400ns:  Releasing asynchronous reset
# 400ns:  Setting TCK_MODE to 0
# 400ns: Start clock monitoring on:  corea_rtl1_tessent_mbist_c2_controller_inst.BIST_CLK
# 400ns: Start clock monitoring on:  corea_rtl1_tessent_mbist_c1_controller_inst.BIST_CLK
# 521.200ns: Clock monitoring passed: corea_rtl1_tessent_mbist_c1_controller_inst.BIST_CLK.  Period = 10.000000ns as expected (within 1.00% margin of 10.000000ns) 
# 560.000ns: Clock monitoring passed: corea_rtl1_tessent_mbist_c2_controller_inst.BIST_CLK.  Period = 13.200000ns as expected (within 1.00% margin of 13.200000ns) 
# 5500ns:  Enabling reduced address simulation
# 14400ns:  Setting up MemoryBist controller corea_rtl1_tessent_mbist_c2_controller_inst
# 14400ns:  Releasing asynchronous reset
# 14400ns:  Setting TCK_MODE to 0
# 18000ns:  Enabling reduced address simulation
# 29600ns:  Checking GO is FAIL before execution
# 29600ns:  Checking DONE is FAIL before execution
# 29600ns:  Checking GO is FAIL before execution
# 29600ns:  Checking DONE is FAIL before execution
# 38500ns:  Checking GO is PASS after execution completion
# 38500ns:  Checking DONE is PASS after execution completion
# 38500ns:  Checking GO is PASS after execution completion
# 38500ns:  Checking DONE is PASS after execution completion
# 43700ns:  Checking GO_ID bits are PASS
# 55100ns:  Checking GO_ID bits are PASS
# 
# Simulation finished at time 66601
# Number of miscompares            =           0
# Number of 0/1 compares           =         225
# Number of Z compares             =           0
# 
# No error between simulated and expected patterns
# 
# ** Note: $finish    : ./patterns_directory/MemoryBist_P1.v(1532)
#    Time: 66602 ns  Iteration: 0  Instance: /TB
# End time: 13:12:57 on Oct 01,2022, Elapsed time: 0:00:01
# Errors: 0, Warnings: 0