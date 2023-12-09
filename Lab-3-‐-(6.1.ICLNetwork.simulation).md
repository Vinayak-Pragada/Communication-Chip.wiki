# vsim -c -lib dut_work -L dut_work -do "run -all; exit" "+nowarnTFMPC" "+NEWPATH=./patterns_directory" ICLNetwork_configuration 
# Start time: 13:12:52 on Oct 01,2022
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
# Loading work.ICLNetwork_configuration(fast)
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
# Loading ./patterns_directory/ICLNetwork.v.po.name
# 
# Loading ./patterns_directory/ICLNetwork.v.0.vec
# 
# 100ns: Pattern_set corea
# 400ns:  Activate selection of the following scan muxes:
# 400ns:   corea_rtl2_tessent_sib_sri_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 400ns:   corea_rtl1_tessent_sib_sti_inst.scan_in_mux, selection 1: sib, ltest_en = 2'bxx -> scan_in_mux = ijtag_si
# 500ns:  Scan in verification pattern to the following scan registers:
# 500ns:   corea_rtl1_tessent_sib_sti_inst.sib, load value = 0
# 500ns:   corea_rtl2_tessent_sib_sri_inst.sib, load value = 1
# 1000ns:  Scan out verification pattern from the following scan registers:
# 1000ns:   corea_rtl1_tessent_sib_sti_inst.sib, expected value = 0
# 1000ns:   corea_rtl2_tessent_sib_sri_inst.sib, expected value = 1
# 1600ns:  Activate selection of the following scan muxes:
# 1600ns:   corea_rtl2_tessent_sib_sri_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 1600ns:   corea_rtl2_tessent_sib_occ_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 1600ns:   corea_rtl2_tessent_sib_edt_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 1600ns:   corea_rtl1_tessent_sib_sti_inst.scan_in_mux, selection 1: sib, ltest_en = 2'bxx -> scan_in_mux = ijtag_si
# 1700ns:  Scan in verification pattern to the following scan registers:
# 1700ns:   corea_rtl1_tessent_sib_sti_inst.sib, load value = 0
# 1700ns:   corea_rtl2_tessent_sib_edt_inst.sib, load value = 0
# 1700ns:   corea_rtl2_tessent_sib_occ_inst.sib, load value = 1
# 1700ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], load value = 01100111
# 1700ns:   corea_rtl2_tessent_sib_sri_inst.sib, load value = 1
# 3200ns:  Scan out verification pattern from the following scan registers:
# 3200ns:   corea_rtl1_tessent_sib_sti_inst.sib, expected value = 0
# 3200ns:   corea_rtl2_tessent_sib_edt_inst.sib, expected value = 0
# 3200ns:   corea_rtl2_tessent_sib_occ_inst.sib, expected value = 1
# 3200ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], expected value = 01100111
# 3200ns:   corea_rtl2_tessent_sib_sri_inst.sib, expected value = 1
# 4800ns:  Activate selection of the following scan muxes:
# 4800ns:   corea_rtl2_tessent_sib_sri_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 4800ns:   corea_rtl2_tessent_sib_occ_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 4800ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = scan_in
# 4800ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = scan_in
# 4800ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = scan_in
# 4800ns:   corea_rtl2_tessent_sib_edt_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 4800ns:   corea_rtl1_tessent_sib_sti_inst.scan_in_mux, selection 1: sib, ltest_en = 2'bxx -> scan_in_mux = ijtag_si
# 4900ns:  Scan in verification pattern to the following scan registers:
# 4900ns:   corea_rtl1_tessent_sib_sti_inst.sib, load value = 1
# 4900ns:   corea_rtl2_tessent_sib_edt_inst.sib, load value = 0
# 4900ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.sib, load value = 0
# 4900ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.sib, load value = 0
# 4900ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.sib, load value = 0
# 4900ns:   corea_rtl2_tessent_sib_occ_inst.sib, load value = 1
# 4900ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], load value = 01100111
# 4900ns:   corea_rtl2_tessent_sib_sri_inst.sib, load value = 1
# 6700ns:  Scan out verification pattern from the following scan registers:
# 6700ns:   corea_rtl1_tessent_sib_sti_inst.sib, expected value = 1
# 6700ns:   corea_rtl2_tessent_sib_edt_inst.sib, expected value = 0
# 6700ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.sib, expected value = 0
# 6700ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.sib, expected value = 0
# 6700ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.sib, expected value = 0
# 6700ns:   corea_rtl2_tessent_sib_occ_inst.sib, expected value = 1
# 6700ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], expected value = 01100111
# 6700ns:   corea_rtl2_tessent_sib_sri_inst.sib, expected value = 1
# 8600ns:  Activate selection of the following scan muxes:
# 8600ns:   corea_rtl2_tessent_sib_sri_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 8600ns:   corea_rtl2_tessent_sib_occ_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 8600ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = from_scan_out
# 8600ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = scan_in
# 8600ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = scan_in
# 8600ns:   corea_rtl2_tessent_sib_edt_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 8600ns:   corea_rtl1_tessent_sib_sti_inst.scan_in_mux, selection 1: sib, ltest_en = 2'bxx -> scan_in_mux = ijtag_si
# 8700ns:  Scan in verification pattern to the following scan registers:
# 8700ns:   corea_rtl1_tessent_sib_sti_inst.sib, load value = 1
# 8700ns:   corea_rtl2_tessent_sib_edt_inst.sib, load value = 1
# 8700ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.sib, load value = 1
# 8700ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.sib, load value = 1
# 8700ns:   corea_rtl2_tessent_occ_clkc_inst.tdr[4:0], load value = 00011
# 8700ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.sib, load value = 0
# 8700ns:   corea_rtl2_tessent_sib_occ_inst.sib, load value = 1
# 8700ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], load value = 01100111
# 8700ns:   corea_rtl2_tessent_sib_sri_inst.sib, load value = 1
# 11000ns:  Scan out verification pattern from the following scan registers:
# 11000ns:   corea_rtl1_tessent_sib_sti_inst.sib, expected value = 1
# 11000ns:   corea_rtl2_tessent_sib_edt_inst.sib, expected value = 1
# 11000ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.sib, expected value = 1
# 11000ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.sib, expected value = 1
# 11000ns:   corea_rtl2_tessent_occ_clkc_inst.tdr[4:0], expected value = 00011
# 11000ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.sib, expected value = 0
# 11000ns:   corea_rtl2_tessent_sib_occ_inst.sib, expected value = 1
# 11000ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], expected value = 01100111
# 11000ns:   corea_rtl2_tessent_sib_sri_inst.sib, expected value = 1
# 13400ns:  Activate selection of the following scan muxes:
# 13400ns:   corea_rtl2_tessent_sib_sri_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 13400ns:   corea_rtl2_tessent_sib_occ_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 13400ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = scan_in
# 13400ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = from_scan_out
# 13400ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = scan_in
# 13400ns:   corea_rtl2_tessent_sib_edt_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 13400ns:   corea_rtl1_tessent_sib_sti_inst.scan_in_mux, selection 1: sib, ltest_en = 2'bxx -> scan_in_mux = ijtag_si
# 13500ns:  Scan in verification pattern to the following scan registers:
# 13500ns:   corea_rtl1_tessent_sib_sti_inst.sib, load value = 1
# 13500ns:   corea_rtl2_tessent_sib_edt_inst.sib, load value = 1
# 13500ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.sib, load value = 1
# 13500ns:   corea_rtl2_tessent_occ_clkb_inst.tdr[4:0], load value = 00111
# 13500ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.sib, load value = 0
# 13500ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.sib, load value = 0
# 13500ns:   corea_rtl2_tessent_sib_occ_inst.sib, load value = 1
# 13500ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], load value = 01100111
# 13500ns:   corea_rtl2_tessent_sib_sri_inst.sib, load value = 1
# 15800ns:  Scan out verification pattern from the following scan registers:
# 15800ns:   corea_rtl1_tessent_sib_sti_inst.sib, expected value = 1
# 15800ns:   corea_rtl2_tessent_sib_edt_inst.sib, expected value = 1
# 15800ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.sib, expected value = 1
# 15800ns:   corea_rtl2_tessent_occ_clkb_inst.tdr[4:0], expected value = 00111
# 15800ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.sib, expected value = 0
# 15800ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.sib, expected value = 0
# 15800ns:   corea_rtl2_tessent_sib_occ_inst.sib, expected value = 1
# 15800ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], expected value = 01100111
# 15800ns:   corea_rtl2_tessent_sib_sri_inst.sib, expected value = 1
# 18200ns:  Activate selection of the following scan muxes:
# 18200ns:   corea_rtl2_tessent_sib_sri_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 18200ns:   corea_rtl2_tessent_sib_occ_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 18200ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = scan_in
# 18200ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = scan_in
# 18200ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = from_scan_out
# 18200ns:   corea_rtl2_tessent_sib_edt_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 18200ns:   corea_rtl1_tessent_sib_sti_inst.scan_in_mux, selection 1: sib, ltest_en = 2'bxx -> scan_in_mux = ijtag_si
# 18300ns:  Scan in verification pattern to the following scan registers:
# 18300ns:   corea_rtl1_tessent_sib_sti_inst.sib, load value = 1
# 18300ns:   corea_rtl2_tessent_sib_edt_inst.sib, load value = 1
# 18300ns:   corea_rtl2_tessent_occ_clka_inst.tdr[4:0], load value = 01111
# 18300ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.sib, load value = 0
# 18300ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.sib, load value = 0
# 18300ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.sib, load value = 0
# 18300ns:   corea_rtl2_tessent_sib_occ_inst.sib, load value = 1
# 18300ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], load value = 01100111
# 18300ns:   corea_rtl2_tessent_sib_sri_inst.sib, load value = 1
# 20600ns:  Scan out verification pattern from the following scan registers:
# 20600ns:   corea_rtl1_tessent_sib_sti_inst.sib, expected value = 1
# 20600ns:   corea_rtl2_tessent_sib_edt_inst.sib, expected value = 1
# 20600ns:   corea_rtl2_tessent_occ_clka_inst.tdr[4:0], expected value = 01111
# 20600ns:   corea_rtl2_tessent_occ_clka_inst.tdr_sib.sib, expected value = 0
# 20600ns:   corea_rtl2_tessent_occ_clkb_inst.tdr_sib.sib, expected value = 0
# 20600ns:   corea_rtl2_tessent_occ_clkc_inst.tdr_sib.sib, expected value = 0
# 20600ns:   corea_rtl2_tessent_sib_occ_inst.sib, expected value = 1
# 20600ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], expected value = 01100111
# 20600ns:   corea_rtl2_tessent_sib_sri_inst.sib, expected value = 1
# 23000ns:  Activate selection of the following scan muxes:
# 23000ns:   corea_rtl2_tessent_sib_sri_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 23000ns:   corea_rtl2_tessent_sib_occ_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 23000ns:   corea_rtl2_tessent_sib_edt_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 23000ns:   corea_rtl1_tessent_sib_sti_inst.scan_in_mux, selection 1: sib, ltest_en = 2'bxx -> scan_in_mux = ijtag_si
# 23100ns:  Scan in verification pattern to the following scan registers:
# 23100ns:   corea_rtl1_tessent_sib_sti_inst.sib, load value = 0
# 23100ns:   corea_rtl2_tessent_edt_c1_tdr_inst.tdr[0:0], load value = 0
# 23100ns:   corea_rtl2_tessent_sib_edt_inst.sib, load value = 0
# 23100ns:   corea_rtl2_tessent_sib_occ_inst.sib, load value = 1
# 23100ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], load value = 01100111
# 23100ns:   corea_rtl2_tessent_sib_sri_inst.sib, load value = 1
# 24700ns:  Scan out verification pattern from the following scan registers:
# 24700ns:   corea_rtl1_tessent_sib_sti_inst.sib, expected value = 0
# 24700ns:   corea_rtl2_tessent_edt_c1_tdr_inst.tdr[0:0], expected value = 0
# 24700ns:   corea_rtl2_tessent_sib_edt_inst.sib, expected value = 0
# 24700ns:   corea_rtl2_tessent_sib_occ_inst.sib, expected value = 1
# 24700ns:   corea_rtl2_tessent_tdr_sri_ctrl_inst.tdr[7:0], expected value = 01100111
# 24700ns:   corea_rtl2_tessent_sib_sri_inst.sib, expected value = 1
# 26400ns:  Activate selection of the following scan muxes:
# 26400ns:   corea_rtl2_tessent_sib_sri_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 26400ns:   corea_rtl1_tessent_sib_sti_inst.scan_in_mux, selection 0: sib, ltest_en = 2'b10 -> scan_in_mux = ijtag_from_so
# 26400ns:   corea_rtl1_tessent_sib_mbist_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 26500ns:  Scan in verification pattern to the following scan registers:
# 26500ns:   corea_rtl1_tessent_sib_mbist_inst.sib, load value = 1
# 26500ns:   corea_rtl1_tessent_sib_sti_inst.sib, load value = 0
# 26500ns:   corea_rtl2_tessent_sib_sri_inst.sib, load value = 1
# 27100ns:  Scan out verification pattern from the following scan registers:
# 27100ns:   corea_rtl1_tessent_sib_mbist_inst.sib, expected value = 1
# 27100ns:   corea_rtl1_tessent_sib_sti_inst.sib, expected value = 0
# 27100ns:   corea_rtl2_tessent_sib_sri_inst.sib, expected value = 1
# 27800ns:  Activate selection of the following scan muxes:
# 27800ns:   corea_rtl2_tessent_sib_sri_inst.scan_in_mux, selection 0: sib = 1'b0 -> scan_in_mux = ijtag_si
# 27800ns:   corea_rtl1_tessent_sib_sti_inst.scan_in_mux, selection 0: sib, ltest_en = 2'b10 -> scan_in_mux = ijtag_from_so
# 27800ns:   corea_rtl1_tessent_sib_mbist_inst.scan_in_mux, selection 1: sib = 1'b1 -> scan_in_mux = ijtag_from_so
# 27800ns:   corea_rtl1_tessent_mbist_bap_inst.fromBistMux_0, selection 1: sib_0, BIST_SETUP_tdr[1], ChainBypassMode = 3'bxxx -> fromBistMux_0 = sib_1
# 27800ns:   corea_rtl1_tessent_mbist_bap_inst.fromBistMux_1, selection 1: sib_1, BIST_SETUP_tdr[1], ChainBypassMode = 3'bxxx -> fromBistMux_1 = tdr[0]
# 27900ns:  Scan in verification pattern to the following scan registers:
# 27900ns:   corea_rtl1_tessent_mbist_bap_inst.tdr[15:0], load value = 0111100001111111
# 27900ns:   corea_rtl1_tessent_mbist_bap_inst.sib_1, load value = 0
# 27900ns:   corea_rtl1_tessent_mbist_bap_inst.sib_0, load value = 1
# 27900ns:   corea_rtl1_tessent_sib_mbist_inst.sib, load value = 1
# 27900ns:   corea_rtl1_tessent_sib_sti_inst.sib, load value = 0
# 27900ns:   corea_rtl2_tessent_sib_sri_inst.sib, load value = 1
# 30300ns:  Scan out verification pattern from the following scan registers:
# 30300ns:   corea_rtl1_tessent_mbist_bap_inst.tdr[15:0], expected value = 0111100001111111
# 30300ns:   corea_rtl1_tessent_mbist_bap_inst.sib_1, expected value = 0
# 30300ns:   corea_rtl1_tessent_mbist_bap_inst.sib_0, expected value = 1
# 30300ns:   corea_rtl1_tessent_sib_mbist_inst.sib, expected value = 1
# 30300ns:   corea_rtl1_tessent_sib_sti_inst.sib, expected value = 0
# 30300ns:   corea_rtl2_tessent_sib_sri_inst.sib, expected value = 1
# 
# Simulation finished at time 32801
# Number of miscompares            =           0
# Number of 0/1 compares           =         233
# Number of Z compares             =           0
# 
# No error between simulated and expected patterns
# 
# ** Note: $finish    : ./patterns_directory/ICLNetwork.v(1386)
#    Time: 32802 ns  Iteration: 0  Instance: /TB
# End time: 13:12:54 on Oct 01,2022, Elapsed time: 0:00:02
# Errors: 0, Warnings: 0