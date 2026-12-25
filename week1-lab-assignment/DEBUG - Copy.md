# Debug log - Week 1

Copy the block below for every bug. Replace every <...> with your own words.

## Bug 1: <short title>
Date: <date>    Block: <name>    Found by: <checker / lint / pair / me>
Symptom: <what you saw, with the FAIL line or warning>
Hypothesis: <what you thought was wrong, before looking>
Root cause: <what was actually wrong>
Fix: <what you changed>
Proof: <which check now passes and would catch it again>
Lesson: <one line you will remember>



/mnt/f/igny/igny-kalam-soc-vp >> igny run make -C fw BUILD="$BUILD/fw"
igny run cmake -S . -B "$BUILD" \
  -DKALAM_RTL_SRC_alu_adder="rtl/core/week1/alu_adder.sv;$HOME/lab_1/dksf-mentor/dksf-week1/rtl/adder.sv" \
  -DKALAM_RTL_SRC_br_cmp="rtl/core/week1/br_cmp.sv;tests/core_blocks/student/comparator.sv"
igny run cmake --build "$BUILD" -j8
igny run vp/kalam_vp.py run "$BUILD/fw/week1_arith.elf" --preset lt --build "$BUILD" --set views.alu_adder=shadow --set views.br_cmp=shadow
make: Entering directory '/mnt/f/igny/igny-kalam-soc-vp/fw'
make: Nothing to be done for 'all'.
make: Leaving directory '/mnt/f/igny/igny-kalam-soc-vp/fw'
-- KALAM_SDK_INCLUDE=/home/pv_sudharson/Crucible/tools/systemc/3.0.2/systemc/include
-- KALAM_SYSTEMC_LIBRARY=/home/pv_sudharson/Crucible/tools/systemc/3.0.2/systemc/lib/libsystemc.so.3.0.2
-- KALAM_CCI_LIBRARY=/home/pv_sudharson/Crucible/tools/systemc/3.0.2/systemc/lib/libcci.so.1.0.2
-- Configuring done (5.5s)
-- Generating done (22.5s)
-- Build files have been written to: /mnt/f/igny/igny-kalam-soc-vp-build
[  1%] Built target kalam_iss
[  2%] Built target kalam_ip_engine
[  3%] Built target riscv_rsp
[  3%] Built target kalam_ip_spim_core
[  4%] Built target kalam_ip_i2cm_core
[  5%] Built target kalam_ip_i2cs_core
[  6%] Built target riscv_rsp_tcp
[  6%] Generating CMakeFiles/kalam_rtl_alu_adder.dir/V_kalam_alu_adder.dir/V_kalam_alu_adder_copy.cmake
G1_HEADERS_PINNED 181 SystemC/CCI headers
[  6%] Built target kalam_wrapper_headers
[  6%] Generating CMakeFiles/kalam_rtl_br_cmp.dir/V_kalam_br_cmp.dir/V_kalam_br_cmp_copy.cmake
[ 11%] Built target kalam_rtl_alu_adder
[ 12%] Building CXX object rtl/CMakeFiles/kalam_rtl_br_cmp.dir/__/adapters/verilator/br_cmp.cpp.o
G1_HEADERS_PINNED 181 SystemC/CCI headers
[ 12%] Built target kalam_ip_binding_headers
G1_HEADERS_PINNED 181 SystemC/CCI headers
[ 12%] Built target kalam_memory_headers
[ 17%] Built target kalam_rtl_alu
[ 18%] Built target gpio_datasheet_test
G1_HEADERS_PINNED 181 SystemC/CCI headers
[ 18%] Built target kalam_cpu_debug_headers
[ 19%] Built target counters_datasheet_test
G1_HEADERS_PINNED 181 SystemC/CCI headers
[ 19%] Built target kalam_simctl_integration_headers
[ 20%] Built target simctl_datasheet_test
[ 25%] Built target kalam_rtl_imm_gen
G1_HEADERS_PINNED 181 SystemC/CCI headers
[ 25%] Built target kalam_decoder_headers
[ 26%] Built target spim_core_engine_test
[ 27%] Built target spim_datasheet_test
[ 27%] Building CXX object rtl/CMakeFiles/kalam_rtl_br_cmp.dir/CMakeFiles/kalam_rtl_br_cmp.dir/V_kalam_br_cmp.dir/V_kalam_br_cmp.cpp.o
[ 28%] Built target i2cm_core_engine_test
[ 29%] Built target i2cm_datasheet_test
[ 29%] Built target i2cs_core_engine_test
[ 30%] Built target i2cs_datasheet_test
G1_HEADERS_PINNED 181 SystemC/CCI headers
[ 30%] Built target kalam_debug_session_headers
[ 31%] Built target rsp_frame_test
[ 32%] Built target rsp_schema_test
[ 33%] Built target rsp_session_test
[ 34%] Building CXX object rtl/CMakeFiles/kalam_rtl_br_cmp.dir/CMakeFiles/kalam_rtl_br_cmp.dir/V_kalam_br_cmp.dir/V_kalam_br_cmp___024root__0.cpp.o
[ 35%] Built target rsp_transport_test
[ 36%] Built target rsp_synthetic_server
[ 36%] Building CXX object rtl/CMakeFiles/kalam_rtl_br_cmp.dir/CMakeFiles/kalam_rtl_br_cmp.dir/V_kalam_br_cmp.dir/V_kalam_br_cmp__ConstPool__0__Slow.cpp.o
[ 37%] Built target kalam_ip_view
[ 37%] Building CXX object rtl/CMakeFiles/kalam_rtl_br_cmp.dir/CMakeFiles/kalam_rtl_br_cmp.dir/V_kalam_br_cmp.dir/V_kalam_br_cmp___024root__Slow.cpp.o
[ 38%] Built target kalam_ip_gpio_core
[ 39%] Built target kalam_ip_counters_core
KALAM_RTL_HEADERS_PINNED
[ 39%] Built target kalam_ksb_master_headers
[ 40%] Building CXX object rtl/CMakeFiles/kalam_rtl_br_cmp.dir/CMakeFiles/kalam_rtl_br_cmp.dir/V_kalam_br_cmp.dir/V_kalam_br_cmp___024root__0__Slow.cpp.o
[ 40%] Building CXX object rtl/CMakeFiles/kalam_rtl_br_cmp.dir/CMakeFiles/kalam_rtl_br_cmp.dir/V_kalam_br_cmp.dir/V_kalam_br_cmp__Syms__Slow.cpp.o
[ 41%] Built target kalam_ip_memory_core
[ 42%] Built target kalam_ip_ksb_decoder_core
KALAM_RTL_HEADERS_PINNED
[ 42%] Built target kalam_rtl_probe_headers
[ 43%] Built target kalam_ip_simctl_core
KALAM_RTL_HEADERS_PINNED
[ 43%] Built target kalam_ksb_test_headers
[ 44%] Built target kalam_wrapper_test
[ 45%] Built target kalam_ip_spim
[ 46%] Built target kalam_ip_i2cm
[ 47%] Linking CXX static library libkalam_rtl_br_cmp.a
[ 48%] Built target gpio_core_engine_test
[ 48%] Built target counters_core_engine_test
[ 49%] Built target kalam_ip_i2cs
[ 50%] Built target memory_core_engine_test
[ 51%] Built target ip_bus_helper_test
[ 52%] Built target ksb_decoder_core_engine_test
[ 53%] Built target simctl_core_engine_test
[ 54%] Built target spim_views_test
[ 55%] Built target i2cm_views_test
[ 56%] Built target i2cs_views_test
[ 57%] Built target spi_loopback_test
[ 58%] Built target i2c_regs_test
[ 58%] Built target kalam_ip_gpio
[ 59%] Built target kalam_ip_counters
[ 60%] Built target kalam_ip_memory
[ 62%] Built target kalam_rtl_br_cmp
KALAM_RTL_HEADERS_PINNED
[ 62%] Built target kalam_ksb_rtl_headers
[ 63%] Built target kalam_ip_ksb_decoder
[ 64%] Built target kalam_ip_simctl
[ 65%] Built target kalam_ip_binding_test
[ 66%] Linking CXX executable kalam_rtl_core_blocks_test
[ 66%] Linking CXX executable kalam_rtl_alu_imm_test
[ 67%] Building CXX object tests/rtl/pins/CMakeFiles/kalam_ksb_master.dir/kalam_ksb_master-generated/main.cpp.o
[ 68%] Built target kalam_memory_test
[ 69%] Built target gpio_lt_test
[ 70%] Built target gpio_ut_params_test
[ 71%] Built target gpio_identity_default_test
[ 71%] Building CXX object tests/rtl/CMakeFiles/kalam_rtl_probe.dir/kalam_rtl_probe-generated/main.cpp.o
[ 72%] Building CXX object tests/ip/gpio/CMakeFiles/gpio_identity_variant_test.dir/identity_test.cpp.o
[ 73%] Built target counters_views_test
[ 74%] Built target memory_views_test
[ 75%] Built target ksb_decoder_views_test
[ 76%] Built target simctl_views_test
[ 77%] Built target kalam_ksb_test
[ 78%] Built target kalam_debug_binding
[ 78%] Built target kalam_rtl_core_blocks_test
[ 79%] Built target kalam_cpu_debug_test
G1_HEADERS_PINNED 181 SystemC/CCI headers
[ 79%] Built target kalam_vp_sim_headers
[ 79%] Linking CXX static library libkalam_ksb_master.a
[ 80%] Built target kalam_rtl_alu_imm_test
[ 81%] Built target kalam_simctl_integration_test
[ 82%] Built target kalam_decoder_test
[ 83%] Built target kalam_platform_debug_session
[ 84%] Built target kalam_gdb_driver
[ 85%] Built target kalam_debug_session_test
[ 85%] Linking CXX static library libkalam_rtl_probe.a
[ 85%] Linking CXX executable kalam-vp-sim
[ 85%] Linking CXX executable gpio_identity_variant_test
[ 89%] Built target kalam_ksb_master
[ 90%] Building CXX object tests/rtl/pins/CMakeFiles/kalam_ksb_rtl.dir/rtl.cpp.o
[ 98%] Built target kalam_rtl_probe
[ 99%] Building CXX object tests/rtl/CMakeFiles/kalam_rtl_test.dir/main.cpp.o
[ 99%] Built target gpio_identity_variant_test
[ 99%] Linking CXX executable kalam_rtl_test
[ 99%] Linking CXX executable kalam_ksb_rtl
[ 99%] Built target kalam_rtl_test
[100%] Built target kalam-vp-sim
[100%] Built target kalam_ksb_rtl
kalam-vp: REFUSED cannot read /mnt/f/igny/igny-kalam-soc-vp/../igny-kalam-soc-vp-build/fw/week1_arith.elf: No such file or directory
Script failed (exit code 2) (log: 
/home/pv_sudharson/.ignytion/.crucible/workspaces/default-14b9
0d10/runs/20261225-135921-e2c47d/stdout.log)
/mnt/f/igny/igny-kalam-soc-vp >> 
