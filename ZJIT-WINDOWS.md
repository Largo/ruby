# ZJIT on Windows x64 (x64-mingw-ucrt)

ZJIT, the method JIT in `zjit/`, builds and runs on Windows x64 with the
MSYS2 UCRT64 toolchain, alone or together with YJIT (`--enable-yjit
--enable-zjit`, the `libruby.a` combo build). Branch `zjit-windows`, on top of
`yjit-windows` (which provides executable memory via `VirtualAlloc` in
`jit.c` and the mingw Rust-archive linking in `defs/jit.mk`).

## Commits (one topic each)

| Commit | What |
|---|---|
| `zjit: fix LLP64 type mismatches for Windows` | `ID`/`st_data_t` are pointer-width; C `long` args/returns are 32-bit |
| `zjit: support --zjit-dump-disasm=<dir> on Windows` | file handle instead of a unix `RawFd` |
| `zjit: get rb_execution_context_t::thread_ptr's offset from C` | `USE_VM_CLOCK` shifts `ec->thread_ptr` by 8 on Windows |
| `zjit: support the Microsoft x64 calling convention` | the backend/ABI work, see below |
| `zjit: guard the Fixnum range on LLP64` | Fixnums are 31-bit on Windows |
| `zjit: read C long length fields at their width on LLP64` | `RString::len`, `RArray` heap len |
| `zjit: check the VM clock for interrupts on Windows` | JIT loops never yielded the GVL |
| `configure: enable ZJIT on x64-mingw` | `ZJIT_TARGET_OK`, Rust system libs for any Rust JIT |
| `defs/jit.mk: fix the message about localized symbols on mingw` | cosmetic `@echo` bug from the YJIT port |
| `zjit: write debugging output files to the temp dir on Windows` | `--zjit-trace-exits` panicked on the hard-coded `/tmp` |
| `test_zjit_cli.rb: pass child results through a file on Windows` | fd-3 harness limitation, as in `test_yjit.rb` |
| `zjit: run the Rust unit tests on Windows` | test harness must call `ruby_sysinit()` first |

## Calling convention (Microsoft x64 vs System V)

* **C argument registers**: `C_ARG_OPNDS` is RCX, RDX, R8, R9 on Windows.
  Every `CCall` reserves the 32-byte shadow space (`sub rsp, 32` / `add rsp,
  32` around the `call`). Arguments 5 and 6 are pushed (reverse order, padded
  to an even count) by `handle_caller_saved_regs()` after the caller-saved
  register pushes and dropped after the call. `MAX_CCALL_ARGS` (6) replaces
  `C_ARG_OPNDS.len()` as the arity limit in HIR/codegen, so Windows compiles
  exactly the same C calls as Linux.
* **JIT-to-JIT calls** are ZJIT-internal. They now use `JIT_ARG_OPNDS`
  (`CCallData::jit_call`): identical to the C registers on SysV/arm64, and
  RCX, RDX, R8, R9, RSI, RDI on Windows, so direct sends still take up to 6
  register arguments. Entry-block params and the function stub read them.
* **Callee-saved RSI/RDI**: they stay in `ALLOC_REGS` (the allocator treats
  every allocatable register as caller-saved anyway). The entry trampoline
  saves them for its C caller: `JIT_PRESERVED_REGS` moved to the backends and
  is `[CFP, SP, EC, RSI, RDI]` on Windows.
* **`c_callable!`** pinned Rust callbacks (`function_stub_hit`,
  `exit_recompile`, ...) to `extern "sysv64"` on all x86_64; Windows now uses
  `extern "C"`. This was the first crash (`rb_iseq_get_zjit_payload` assert).

## Data model (LLP64)

* Fixnums hold 31 bits (`RUBY_FIXNUM_MAX = LONG_MAX/2`). The fast paths for
  `+ - * <<` and `BoxFixnum` now compare the tagged result against the Fixnum
  bounds (two `cmp`+`j*` to the same side exit). Emits nothing on LP64.
* `RString::len` is loaded with `LoadField` at C-long width and sign-extended
  (`load_sext`, made to always produce 64 bits; `x86_scratch_split` now splits
  `LoadSExt` like `Load` — it had never been used and panicked on spilled
  bases). `gen_array_length` sign-extends the 32-bit heap len before the
  flags test. The inline string allocation stores `len` at C-long width.

## Layout constants baked in from Linux

The bindings (and the `RUBY_OFFSET_*` constants) are generated on Linux. I
checked all 38 of them on Windows with `_Static_assert`s compiled against the
real headers (`/tmp/offcheck` approach: `#include "jit.c"` / `"zjit.c"` plus
asserts). Only two differ, both because `thread_win32.h` defines
`USE_VM_CLOCK`, which inserts `checked_clock` before `fiber_ptr`:
`RUBY_OFFSET_EC_THREAD_PTR` (48 vs 56) and `RUBY_OFFSET_EC_RACTOR_ID` (64 vs
72). ZJIT only uses `thread_ptr` (GC inline allocation fast path, and
`Thread.current`); it now comes from `rb_zjit_runtime_offsets`. Upstream
master removed `USE_VM_CLOCK` (90e729c9bc, 2026-08-28), so this commit and
the VM-clock one only matter on this (Aug 2026) base.

## Thread fairness (VM clock)

On this base the Windows timer thread only increments `vm->clock`; the
interpreter's `RUBY_VM_INTERRUPTED_ANY()` turns a change into a timer
interrupt. JIT code only tested `ec->interrupt_flag`, so a JIT-compiled loop
never released the GVL (measured: the main thread woke only after the whole
JIT loop finished). ZJIT's interrupt check now also compares `vm->clock`
with `ec->checked_clock`; on a tick it calls `rb_zjit_vm_clock_ticked()`,
which raises the timer interrupt only when another thread of the ractor
exists, so single-threaded loops don't side-exit (and continue interpreted)
every 100 ms.

**YJIT has the same bug on `yjit-windows`** (not fixed here):
`make btest RUN_OPTS=--yjit-call-threshold=1` times out in
`bootstraptest/test_thread.rb:306` (`Thread.new { while true; ... end }`,
[ruby-dev:34492]). Fix would mirror the ZJIT one in `gen_check_ints`.

## Test results

Windows 11 VM, MSYS2 UCRT64, gcc 16, rustc 1.99, combined YJIT+ZJIT release
build (`--enable-yjit --enable-zjit`). Linux: x86_64, rustc 1.85,
`--enable-zjit=dev --enable-yjit`.

| Suite | Windows | Linux |
|---|---|---|
| differential script (`fib`, `+ - * <<` across 2^30/2^31/2^32 both signs, arrays embedded/heap, strings, blocks/procs, 4-7 arg methods, optional/kw args, builtins, exceptions/throw) — thresholds 1, 2, default, `--zjit-disable-hir-opt`, `--zjit-inline-threshold=0` | byte-identical to interpreter | identical |
| `make btest RUN_OPTS=--zjit-call-threshold=2` (all of bootstraptest, incl. test_yjit.rb) | **PASS 2054/2054** | PASS 2060/2060 |
| same with `--zjit-inline-threshold=0` | **PASS 2054/2054** | PASS 2060/2060 |
| `make btest RUN_OPTS=--yjit-call-threshold=1` (same binary) | 2048/2049, 1 timeout `test_thread.rb:306` = pre-existing YJIT starvation, see above | PASS 2057/2057 |
| `test/ruby/test_zjit_cli.rb` + `test/ruby/test_yjit.rb` | **166 tests, 8264 assertions, 0 F, 0 E**, 1 skip | same |
| `test/ruby` with `RUN_OPTS=--zjit-call-threshold=1` | 10958 tests, 1 F, 1 E (both pre-existing, below) | 11068 tests, 0 F, 0 E |
| ZJIT Rust unit tests (`make zjit-test`, nextest) | **1639 passed**, 22 failed, 14 skipped (of 1661) | **1663 passed**, 14 skipped |

The Rust tests run on Windows with `--enable-yjit --enable-zjit=dev_nodebug`
(`dev` turns on `RUBY_DEBUG`, and a RUBY_DEBUG build of `vm_sync.c` doesn't
compile on Windows — unrelated; YJIT is needed because the `yjit`
dev-dependency's C helpers must link on PE) and MSYS2's
`mingw-w64-ucrt-x86_64-cargo-nextest`. The 22 failures all encode LP64/System
V assumptions, not bugs: 13 `backend::x86_64` tests snapshot disassembly with
System V registers (`mov edi, 1` vs `mov ecx, 1`, `FrameSetup ... r12` vs
`... r12, rsi, rdi`); 3 codegen tests pass `2**62-1`, a Bignum on Windows,
and so side-exit by design; 5 HIR folding snapshots and
`value_from_fixnum_in_range` use 63-bit Fixnum bounds. Making them
platform-aware is left for upstreaming.

The two Windows `test/ruby` problems are not ZJIT's: `TestYJITExitLocations`
errors with "wrong file descriptor (3)" without any JIT (same fd-3 harness
issue, not fixed in that file), and `TestThreadConditionVariable#
test_condvar_timed_wait` (a 0.3 s wait returns after ~0.2 s) also fails with
the plain interpreter (2 of 2 runs) and with YJIT.

Thread fairness probe (thread spinning in a JIT-compiled `while` loop, main
thread `sleep 0.01`): before the VM-clock commit the main thread woke only
after the spinning thread finished (533 ms); after it, after ~180 ms, as with
the interpreter.

### Benchmarks (best of 5, ms, same binary, `--{z,y}jit-call-threshold=2`)

Accumulators are masked to stay Fixnums: on Windows Fixnums are 31-bit, so
an unmasked `s += i` over 30M iterations is Bignum arithmetic and every JIT
falls back to the interpreter-speed Bignum path.

| workload | Win interp | Win ZJIT | Win YJIT | Linux interp* | Linux ZJIT* | Linux YJIT* |
|---|---:|---:|---:|---:|---:|---:|
| fib(30) | 345 | **27** | 37 | 249 | 16 | 16 |
| while loop 30M | 3643 | **83** | 109 | 1515 | 54 | 69 |
| ivar/attr 5M | 1426 | **65** | 121 | 1105 | 45 | 65 |
| array aref 5M | 943 | **52** | 59 | 394 | 35 | 39 |
| string << 2M | 684 | 277 | 231 | 483 | 177 | 175 |
| 6-arg calls 5M | 1639 | 380 | 119 | 920 | 324 | 53 |

\* Linux is a different (faster) machine and a ZJIT `dev` build, so compare
ratios, not absolute times. The ZJIT/YJIT ratios match across platforms,
including ZJIT's slower 6-argument calls, which isn't Windows-specific.
Script: `bench_zjit.rb`, reproduced at the end of this file.

## Known remaining issues / not done

* **YJIT thread starvation on Windows** (pre-existing on `yjit-windows`):
  see "Thread fairness". YJIT's `gen_check_ints` needs the same VM-clock
  check; branching around a C call is more delicate in YJIT's register
  allocator, so I left it.
* The two VM-clock-related commits only apply to bases with `USE_VM_CLOCK`
  (removed upstream in 90e729c9bc); drop them when rebasing past that.
* `--zjit-perf` still writes `/tmp/perf-<pid>.map` (a Linux `perf`
  convention); harmless no-op on Windows.
* 22 Rust unit tests with System V / 63-bit Fixnum expectations fail on
  Windows (see above).
* A `RUBY_DEBUG` (`--enable-zjit=dev`) build doesn't compile on Windows
  (`vm_sync.c`: no member `sched`), independent of ZJIT.
* Exits from JIT code continue in the interpreter for the rest of the frame
  (no OSR) on every platform; on Windows Fixnum overflow happens at 2^30, so
  code that is Fixnum-only on Linux may exit there.

## Reproducing

```bash
# in the VM (UCRT64 login shell)
cd ~/zjit/src && ./autogen.sh && mkdir -p ../b && cd ../b
../src/configure --disable-install-doc --with-out-ext=readline,pty,syslog \
    --with-baseruby=/c/Ruby-devkit/bin/ruby --enable-zjit   # YJIT is auto-enabled
make -j3 miniruby && make btest RUN_OPTS=--zjit-call-threshold=2
make -j3 -k && make test-all TESTS="../src/test/ruby/test_zjit_cli.rb ../src/test/ruby/test_yjit.rb"
# Rust tests: configure --enable-yjit --enable-zjit=dev_nodebug in another dir, then
pacman -S --needed mingw-w64-ucrt-x86_64-cargo-nextest
make -j3 libminiruby.a && make zjit-test
```

## bench_zjit.rb

```ruby
# Usage: ruby [--zjit|--yjit] bench_zjit.rb  -- prints best-of-5 ms per workload
def fib(n) = n < 2 ? n : fib(n - 1) + fib(n - 2)
def loop_sum(n) = (i = 0; s = 0; while i < n; s = (s + i) & 0xFFFFFF; i += 1; end; s)
class Pt; def initialize(x, y) = (@x = x; @y = y); attr_reader :x, :y; def dist2 = @x * @x + @y * @y; end
def ivars(n) = (i = 0; s = 0; pt = Pt.new(3, 4); while i < n; s = (s + pt.dist2 + pt.x) & 0xFFFFFF; i += 1; end; s)
def arr(n) = (a = Array.new(1000) { _1 }; s = 0; i = 0; while i < n; s = (s + a[i & 511] + a.length) & 0xFFFFFF; i += 1; end; s)
def strs(n) = (s = +""; n.times { |i| s << "ab"; s.bytesize }; s.bytesize)
def m6(a, b, c, d, e, f) = a + b + c + d + e + f
def args6(n) = (i = 0; s = 0; while i < n; s = (s + m6(i & 1023, 1, 2, 3, 4, 5)) & 0xFFFFFF; i += 1; end; s)
W = {
  "fib(30)" => -> { fib(30) },
  "while loop 30M" => -> { loop_sum(30_000_000) },
  "ivar/attr 5M" => -> { ivars(5_000_000) },
  "array aref 5M" => -> { arr(5_000_000) },
  "string << 2M" => -> { strs(2_000_000) },
  "6-arg calls 5M" => -> { args6(5_000_000) },
}
W.each do |name, w|
  2.times { w.call } # warm up / compile
  best = 5.times.map { t = Process.clock_gettime(Process::CLOCK_MONOTONIC); w.call; Process.clock_gettime(Process::CLOCK_MONOTONIC) - t }.min
  puts format("%-16s %8.0f", name, best * 1000)
end
```
