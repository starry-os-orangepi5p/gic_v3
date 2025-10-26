# ARM GICv3 Driver for Starry-mix

This is a GICv3 (Generic Interrupt Controller version 3) driver implementation for the Starry-mix operating system, based on the Linux kernel GICv3 driver.

## Overview

The GICv3 is ARM's latest interrupt controller architecture, providing significant improvements over GICv2:

1. **Redistributor Architecture**: Instead of a single CPU interface accessed via MMIO, GICv3 uses redistributors (one per CPU) for per-CPU interrupt management
2. **System Register Access**: The CPU interface is now accessed via system registers (ICC_*) instead of MMIO
3. **Affinity Routing**: Enhanced interrupt routing capabilities using CPU affinity
4. **Extended Interrupt Support**: Support for more interrupt types including LPIs (Locality-specific Peripheral Interrupts)

## Architecture

### Components

1. **GicDistributor** (`GicDistributor`): Manages shared peripheral interrupts (SPIs)
   - Located at a fixed MMIO address
   - Handles interrupts 32-1019 (SPIs)
   - Provides global interrupt configuration

2. **GicRedistributor** (`GicRedistributor`): Manages per-CPU interrupts
   - One redistributor per CPU core
   - Handles interrupts 0-31 (SGIs and PPIs)
   - Consists of two 64KB regions: RD_base and SGI_base

3. **GicCpuInterface** (`GicCpuInterface`): CPU-specific interrupt handling
   - Accessed via ARM system registers (ICC_IAR1_EL1, ICC_EOIR1_EL1, etc.)
   - Provides interrupt acknowledgment and EOI (End of Interrupt)

### Interrupt Types

- **SGI (0-15)**: Software Generated Interrupts
- **PPI (16-31)**: Private Peripheral Interrupts (per-CPU)
- **SPI (32-1019)**: Shared Peripheral Interrupts
- **ESPI (4096+)**: Extended Shared Peripheral Interrupts
- **LPI (8192+)**: Locality-specific Peripheral Interrupts

## Key Differences from GICv2

| Feature | GICv2 | GICv3 |
|---------|-------|-------|
| CPU Interface | MMIO (GICC) | System registers (ICC_*) |
| Per-CPU Management | CPU interface | Redistributor |
| Affinity Routing | Limited | Full support via GICD_IROUTER |
| Security States | 2 groups | Enhanced security model |
| LPI Support | No | Yes (via ITS) |
| Max CPUs | Limited | Scalable |

## Implementation Details

### Register Initialization

1. **Distributor Initialization** (`GicDistributor::init`):
   ```rust
   - Disable distributor (GICD_CTLR = 0)
   - Configure SPIs as Group-1 Non-secure
   - Set default priorities
   - Enable Affinity Routing and Group-1 interrupts
   ```

2. **Redistributor Initialization** (`GicRedistributor::init`):
   ```rust
   - Wake up redistributor (clear GICR_WAKER.ProcessorSleep)
   - Configure SGIs/PPIs as Group-1
   - Set default priorities for local interrupts
   ```

3. **CPU Interface Initialization** (`GicCpuInterface::init`):
   ```rust
   - Set priority mask (ICC_PMR_EL1)
   - Configure EOI mode (ICC_CTLR_EL1)
   - Enable Group-1 interrupts (ICC_IGRPEN1_EL1)
   ```

### Interrupt Handling Flow

1. CPU receives interrupt
2. Read IAR (Interrupt Acknowledge Register) via `ICC_IAR1_EL1`
3. Check for spurious interrupt (ID >= 1020)
4. Invoke registered handler
5. Write EOIR (End of Interrupt) via `ICC_EOIR1_EL1`

### System Register Access

GICv3 uses inline assembly to access ARM system registers:

```rust
// Read IAR
core::arch::asm!("mrs {}, ICC_IAR1_EL1", out(reg) val);

// Write EOIR
core::arch::asm!("msr ICC_EOIR1_EL1, {}", in(reg) irq);

// Write PMR
core::arch::asm!("msr ICC_PMR_EL1, {}", in(reg) val);
```

## Usage

### Initialization

```rust
use arm_gicv3::{GicDistributor, GicRedistributor, GicCpuInterface};

// On primary CPU
let mut gicd = unsafe { GicDistributor::new(GICD_BASE as *mut u8) };
gicd.init();

let mut gicr = unsafe { GicRedistributor::new(GICR_BASE as *mut u8) };
gicr.init();

let gicc = GicCpuInterface::new();
gicc.init();

// On secondary CPUs
let mut gicr = unsafe { GicRedistributor::new(GICR_BASE_FOR_CPU as *mut u8) };
gicr.init();

let gicc = GicCpuInterface::new();
gicc.init();
```

### Interrupt Management

```rust
// Enable an SPI
gicd.set_enable(IRQ_NUM, true);

// Set interrupt priority
gicd.set_priority(IRQ_NUM, PRIORITY);

// Route SPI to specific CPU
gicd.set_spi_route(IRQ_NUM, affinity);

// Handle interrupts
gicc.handle_irq(|irq_num| {
    // Your interrupt handler
    println!("Handling IRQ {}", irq_num);
});
```

## Integration with Starry-mix

The driver is integrated via the `axplat-aarch64-peripherals` crate:

1. **Module**: `platforms/axplat_crates/platforms/axplat-aarch64-peripherals/src/gicv3.rs`
2. **Macro**: `irqv3_if_impl!` for platform integration
3. **Handler Table**: Maintains registered interrupt handlers

### Platform Configuration

In your platform's `lib.rs`:

```rust
#[cfg(feature = "irq")]
axplat_aarch64_peripherals::irqv3_if_impl!(IrqIfImpl);
```

## Memory Map

- **GICD_BASE**: Distributor base address (typically 0xFE600000 for RK3588)
- **GICR_BASE**: Redistributor base address (typically 0xFE680000 for RK3588)
  - Each redistributor occupies 128KB (2 x 64KB regions)
  - CPU N redistributor at: GICR_BASE + (N * 0x20000)

## References

1. [ARM GICv3 Architecture Specification](https://developer.arm.com/documentation/ihi0069)
2. [Linux kernel GICv3 driver](https://github.com/torvalds/linux/blob/master/drivers/irqchip/irq-gic-v3.c)

## Limitations and TODOs

- [ ] Per-CPU GICR access for PPI/SGI enable/disable
- [ ] LPI (Locality-specific Peripheral Interrupt) support
- [ ] ITS (Interrupt Translation Service) support
- [ ] Power management (suspend/resume)
- [ ] NMI (Non-Maskable Interrupt) support
- [ ] Virtualization support (GICv4)

## License

This implementation is based on the Linux kernel GICv3 driver (GPL-2.0) and
adapted for use in Starry-mix.
