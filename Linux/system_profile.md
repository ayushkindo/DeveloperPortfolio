# Linux workstation

Fill in the second column from the workstation used for the live demonstration.

| Component | Specification |
| --- | --- |
| CPU model and physical cores | Run `lscpu`. Record Model name and cores per socket × sockets. |
| Total and available RAM | Read the total and available columns of the Mem row in `free -h`. |
| Primary storage size and type | Use `lsblk -o NAME,SIZE,TYPE,ROTA,MOUNTPOINTS`. Find the disk containing the root filesystem. For virtual storage, record the physical type as unknown unless verified on the host. |
| Operating system and kernel | Read PRETTY_NAME in `/etc/os-release` and the kernel release in `uname -a`. |

## Binary Number Representation

| Division | Quotient | Remainder |
| --- | ---: | ---: |
| 75 ÷ 2 | 37 | 1 |
| 37 ÷ 2 | 18 | 1 |
| 18 ÷ 2 | 9 | 0 |
| 9 ÷ 2 | 4 | 1 |
| 4 ÷ 2 | 2 | 0 |
| 2 ÷ 2 | 1 | 0 |
| 1 ÷ 2 | 0 | 1 |

Reading the remainders from bottom to top gives **1001011₂**.

**110101₂** = 1 × 2⁵ + 1 × 2⁴ + 0 × 2³ + 1 × 2² + 0 × 2¹ + 1 × 2⁰ = 32 + 16 + 4 + 1 = **53₁₀**.

Digital circuits use binary because they can reliably distinguish two voltage ranges and use them to represent 0 and 1.

## Capture the live terminal output

Run this block from the repository root on the Linux workstation. Inspect the resulting file for private paths or process arguments before publishing.

```bash
{
  printf '$ ls -la ~\n'; ls -la ~
  printf '\n$ ps aux | head -10\n'; ps aux | head -10
  printf '\n$ df -h\n'; df -h
  printf '\n$ free -h\n'; free -h
} > Linux/commands_output.txt
```
