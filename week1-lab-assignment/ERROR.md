/mnt/f/igny/igny-kalam-soc-vp >> export CRUCIBLE_ENV=kalam-vp
export PYTHONDONTWRITEBYTECODE=1
export BUILD="$PWD/../igny-kalam-soc-vp-build"

igny run cmake --build "$BUILD" -j8
igny run vp/kalam_vp.py run "$BUILD/fw/week1_arith.elf" --preset lt --build "$BUILD" --set views.alu_adder=shadow --set views.br_cmp=shadow
-- KALAM_SDK_INCLUDE=/home/pv_sudharson/Crucible/tools/systemc/3.0.2/systemc/include
-- KALAM_SYSTEMC_LIBRARY=/home/pv_sudharson/Crucible/tools/systemc/3.0.2/systemc/lib/libsystemc.so.3.0.2
-- KALAM_CCI_LIBRARY=/home/pv_sudharson/Crucible/tools/systemc/3.0.2/systemc/lib/libcci.so.1.0.2
-- Executing Verilator...
Verilator command: "/home/pv_sudharson/Crucible/tools/cmake/4.4.5/cmake/bin/cmake -E env VERILATOR_ROOT=/home/pv_sudharson/Crucible/tools/verilator/5.052/verilator/share/verilator /home/pv_sudharson/Crucible/tools/verilator/5.052/tool_bin/verilator --compiler gcc --prefix V_kalam_br_cmp --Mdir /mnt/f/igny/igny-kalam-soc-vp-build/rtl/CMakeFiles/kalam_rtl_br_cmp.dir/V_kalam_br_cmp.dir --make json --top br_cmp --threads 1 --cc -Wall --no-timing /mnt/f/igny/igny-kalam-soc-vp-build/rtl/core_block_lint.vlt /mnt/f/igny/igny-kalam-soc-vp/rtl/pkg/rv32i_pkg.sv /mnt/f/igny/igny-kalam-soc-vp/rtl/core/week1/br_cmp.sv /home/pv_sudharson/lab_1/dksf-mentor/dksf-week1/rtl/comparator.sv"
Output:
%Warning-UNUSEDSIGNAL: /home/pv_sudharson/lab_1/dksf-mentor/dksf-week1/rtl/comparator.sv:9:24: Signal is not used: 'a'
                                                                                             : ... note: In instance 'br_cmp.u_student'
    9 |   input  logic [W-1:0] a,
      |                        ^
                       ... For warning description see https://verilator.org/warn/UNUSEDSIGNAL?v=5.052
                       ... Use "/* verilator lint_off UNUSEDSIGNAL */" and lint_on around source to disable this message.
%Warning-UNUSEDSIGNAL: /home/pv_sudharson/lab_1/dksf-mentor/dksf-week1/rtl/comparator.sv:10:24: Signal is not used: 'b'
                                                                                              : ... note: In instance 'br_cmp.u_student'
   10 |   input  logic [W-1:0] b,
      |                        ^
%Warning-UNUSEDSIGNAL: /home/pv_sudharson/lab_1/dksf-mentor/dksf-week1/rtl/comparator.sv:11:24: Signal is not used: 'is_signed'
                                                                                              : ... note: In instance 'br_cmp.u_student'
   11 |   input  logic         is_signed,
      |                        ^~~~~~~~~
%Error: Exiting due to 3 warning(s)

CMake Error at /home/pv_sudharson/Crucible/tools/verilator/5.052/verilator/share/verilator/verilator-config.cmake:447 (message):
  Verilator command failed (return code=1)
Call Stack (most recent call first):
  cmake/KalamVerilator.cmake:117 (verilate)
  rtl/CMakeLists.txt:36 (kalam_add_combinational_rtl)


-- Configuring incomplete, errors occurred!
make: *** [Makefile:1680: cmake_check_build_system] Error 1
Run failed: Process exited with a non-zero status (2).
Full output: /home/pv_sudharson/.ignytion/.crucible/workspaces/default-14b90d10/runs/20261225-135611-3e1f11/stdout.log
kalam-vp: REFUSED cannot read /mnt/f/igny/igny-kalam-soc-vp/../igny-kalam-soc-vp-build/fw/week1_arith.elf: No such file or directory
Script failed (exit code 2) (log: 
/home/pv_sudharson/.ignytion/.crucible/workspaces/default-14b9
0d10/runs/20261225-135614-455a13/stdout.log)
/mnt/f/igny/igny-kalam-soc-vp >>
