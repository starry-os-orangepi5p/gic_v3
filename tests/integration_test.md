# GICv3 Driver Integration Test Guide

This document describes how to test the GICv3 driver implementation using rstiny.

## Test Overview

The GICv3 driver tests are implemented in:
- **Location**: `starry-mix/module-local/axplat-opi5p/rstiny/src/test/gicv3_test.rs`
- **Integration**: Automatically runs via `rstiny` test binary

## Test Cases

### 1. Distributor Initialization Test
- **Purpose**: Verify GIC Distributor structure creation
- **What it tests**:
  - Constructor works correctly
  - Structure is properly initialized

### 2. Redistributor Initialization Test
- **Purpose**: Verify GIC Redistributor structure creation
- **What it tests**:
  - RD_base and SGI_base addresses are correct (64KB offset)
  - Structure is properly initialized

### 3. CPU Interface Initialization Test
- **Purpose**: Verify CPU interface structure creation
- **What it tests**:
  - System register interface is available
  - Structure initialization

### 4. Distributor Register Access Test
- **Purpose**: Verify register offsets match ARM GICv3 spec
- **What it tests**:
  - GICD_CTLR at 0x0000
  - GICD_ISENABLER at 0x0100
  - GICD_ICENABLER at 0x0180
  - GICD_IPRIORITYR at 0x0400
  - GICD_IROUTER at 0x6000

### 5. Interrupt Enable/Disable Test
- **Purpose**: Verify enable/disable API
- **What it tests**:
  - Enable writes to GICD_ISENABLER
  - Disable writes to GICD_ICENABLER

### 6. Interrupt Priority Test
- **Purpose**: Verify priority configuration API
- **What it tests**:
  - Priority written to GICD_IPRIORITYR correctly

### 7. SPI Routing Test
- **Purpose**: Verify SPI affinity routing
- **What it tests**:
  - Affinity written to GICD_IROUTER
  - 64-bit affinity value handling

### 8. IAR/EOIR Test
- **Purpose**: Verify interrupt handling flow
- **What it tests**:
  - ICC_IAR1_EL1 read for acknowledgment
  - ICC_EOIR1_EL1 write for end-of-interrupt

## Building and Running Tests

### Build the Test Binary

```bash
cd starry-mix/module-local/axplat-opi5p/rstiny
cargo build --target aarch64-unknown-none-softfloat
```

### Run on Hardware

1. **Load the binary onto target**:
   ```bash
   # Copy to TFTP server or SD card
   cp target/aarch64-unknown-none-softfloat/debug/rstiny /path/to/boot/
   ```

2. **Boot on Orange Pi 5 Plus**:
   ```
   # In U-Boot
   fatload mmc 0:1 0x0a100000 rstiny
   dcache flush
   dcache off
   go 0x0a100000
   ```

3. **Expected Output**:
   ```
   Hello, ArceOS!
   Logging initialized. This is an info message.

   ==================================================
     Starting GICv3 Driver Test Suite
   ==================================================

   [Test 1] Running: Distributor initialization test
     ✓ GIC Distributor structure created successfully
     Test result: PASSED

   [Test 2] Running: Redistributor initialization test
     ✓ GIC Redistributor structure created successfully
     ✓ RD_base: 0xfe680000
     ✓ SGI_base: 0xfe690000
     Test result: PASSED

   ... (more tests)

   ==================================================
     GICv3 Test Results Summary
   ==================================================
   Total tests: 8
   Passed: 8 ✓
   Failed: 0 ✗

   ✓ All tests passed!
   ==================================================
   ```

## Hardware Integration Test

For testing with actual hardware interrupts, uncomment the hardware test in `main.rs`:

```rust
// Uncomment to test with real hardware:
test::run_gicv3_hardware_test();
```

This will:
1. Initialize GIC with real hardware addresses
2. Enable a test SPI
3. Configure priority and routing
4. Verify configuration was written correctly

### Hardware Test Addresses (RK3588)

- **GICD Base**: 0xFE600000
- **GICR Base**: 0xFE680000 (CPU 0)
  - Each CPU: GICR_BASE + (CPU_ID * 0x20000)

## Test Execution Flow

```
main.rs
  ├─> test::run_allocator_tests()
  ├─> test::run_all_gpio_tests()
  └─> test::run_all_gicv3_tests()
        ├─> GicV3TestSuite::new()
        ├─> run_all_tests()
        │     ├─> test_distributor_initialization()
        │     ├─> test_redistributor_initialization()
        │     ├─> test_cpu_interface_initialization()
        │     ├─> test_distributor_register_access()
        │     ├─> test_interrupt_enable_disable()
        │     ├─> test_interrupt_priority()
        │     ├─> test_spi_routing()
        │     └─> test_iar_eoir()
        └─> print_results()
```

## Adding New Tests

To add a new test case:

1. **Add test method** to `GicV3TestSuite`:
   ```rust
   fn test_new_feature(&mut self) {
       let test_name = "New feature test";
       info!("\n[Test N] Running: {}", test_name);

       let mut passed = true;
       let mut error_msg = None;

       // Your test code here

       self.results.push(TestResult::new(test_name, passed, error_msg));
   }
   ```

2. **Call it** in `run_all_tests()`:
   ```rust
   pub fn run_all_tests(&mut self) {
       // ... existing tests
       self.test_new_feature();
       self.print_results();
   }
   ```

## Debugging

### Enable Verbose Logging

Set log level to trace in `utils/logging.rs`:
```rust
log::set_max_level(log::LevelFilter::Trace);
```

### Check Register Values

For hardware testing, read back registers after write:
```rust
gicd.set_enable(64, true);
let is_enabled = gicd.is_enabled(64); // Add this method
assert!(is_enabled, "IRQ 64 should be enabled");
```

## Continuous Integration

The tests are designed to:
- ✓ Compile without errors
- ✓ Run structure/API tests without hardware
- ✓ Run hardware tests on actual target

For CI/CD:
1. Run `cargo check` for compilation
2. Run basic tests in QEMU (if available)
3. Run hardware tests on physical board

## References

- [ARM GICv3 Architecture Specification](https://developer.arm.com/documentation/ihi0069)
- [Linux GICv3 Driver](https://github.com/torvalds/linux/blob/master/drivers/irqchip/irq-gic-v3.c)
- [RK3588 Technical Reference Manual](https://rockchip.fr/RK3588%20TRM/Rockchip%20RK3588%20TRM%20Part1%20V1.0-20220303-EN.pdf)
