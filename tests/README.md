# GICv3 Driver Tests

This directory contains test documentation for the GICv3 driver.

## Test Structure

```
starry-mix/
├── module-local/
│   ├── gic_v3/                          # GICv3 driver crate
│   │   ├── src/
│   │   │   ├── lib.rs                   # Main driver implementation
│   │   │   └── regs.rs                  # Register definitions
│   │   ├── tests/
│   │   │   ├── README.md                # This file
│   │   │   └── integration_test.md      # Test guide
│   │   └── README.md                    # Driver documentation
│   │
│   └── axplat-opi5p/
│       └── rstiny/                      # Test application
│           ├── src/
│           │   ├── main.rs              # Main entry point
│           │   └── test/
│           │       ├── mod.rs           # Test module
│           │       ├── allocator.rs     # Memory tests
│           │       ├── gpio_test.rs     # GPIO tests
│           │       └── gicv3_test.rs    # GICv3 tests ✓
│           └── Makefile                 # Build system
```

## Quick Start

### Build Tests

```bash
cd starry-mix/module-local/axplat-opi5p/rstiny
export TARGET=aarch64-unknown-none-softfloat
export MODE=release
make all
```

### Output Files

- `../target/aarch64-unknown-none-softfloat/release/rstiny` - ELF executable (203 KB)
- `../target/aarch64-unknown-none-softfloat/release/rstiny.bin` - Raw binary (85 KB)
- `../target/aarch64-unknown-none-softfloat/release/rstiny.uimg` - U-Boot image
- `../target/aarch64-unknown-none-softfloat/release/rstiny_asm.txt` - Disassembly

### Test Cases Included

1. ✓ Distributor initialization test
2. ✓ Redistributor initialization test
3. ✓ CPU Interface initialization test
4. ✓ Distributor register access test
5. ✓ Interrupt enable/disable test
6. ✓ Interrupt priority test
7. ✓ SPI routing/affinity test
8. ✓ IAR/EOIR interrupt handling test

### Running on Hardware

See [integration_test.md](integration_test.md) for detailed instructions on:
- Loading the test binary
- Running tests on Orange Pi 5 Plus
- Interpreting test output
- Hardware integration testing

## Test Implementation

The tests follow the rstiny test pattern:

```rust
pub struct GicV3TestSuite {
    results: Vec<TestResult>,
}

impl GicV3TestSuite {
    pub fn run_all_tests(&mut self) {
        // Run each test
        self.test_distributor_initialization();
        self.test_redistributor_initialization();
        // ... more tests

        // Print results
        self.print_results();
    }
}
```

Each test:
1. Creates test name and status variables
2. Performs validation (structure creation, API calls)
3. Records pass/fail status
4. Pushes result to results vector

## Continuous Integration

The tests are designed to compile and run without actual hardware:
- ✓ Compiles successfully
- ✓ Runs structure/API verification tests
- ✓ Can run hardware tests when deployed to target

## Adding New Tests

To add a new test:

1. Add test method to `GicV3TestSuite` in `gicv3_test.rs`
2. Call it from `run_all_tests()`
3. Rebuild and test

See [integration_test.md](integration_test.md) for detailed examples.

## Test Coverage

| Component | Coverage |
|-----------|----------|
| GicDistributor | ✓ Init, Enable/Disable, Priority, Routing |
| GicRedistributor | ✓ Init, Wake, SGI/PPI config |
| GicCpuInterface | ✓ Init, IAR/EOIR, System registers |
| Register Definitions | ✓ Offsets verified against ARM spec |

## References

- [Integration Test Guide](integration_test.md)
- [GICv3 Driver README](../README.md)
- [ARM GICv3 Specification](https://developer.arm.com/documentation/ihi0069)
