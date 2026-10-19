# MOSFET Short Circuit

## Symptoms
- Drain-source short (low resistance between D-S)
- Visible burn mark or crater on die surface
- Protection circuit tripping
- System shutdown or damage to other components

## Possible Causes
1. **Overvoltage** — Vds exceeding breakdown voltage
2. **Gate Oxide Breakdown** — ESD damage, overvoltage on gate
3. **Thermal Runaway** — Excessive power dissipation, insufficient cooling
4. **Avalanche Breakdown** — Inductive load switching without snubber
5. **Manufacturing Defect** — Gate oxide pinhole, contamination

## RCA Methods
- Curve tracer analysis (Id-Vds, Id-Vgs)
- Decapsulation and die inspection
- Transient waveform capture during switching
- 5-Why from failure to circuit/protection root cause

## Related Resources
- [MOSFET Short Circuit Guide](https://8d.wiki/failure-cases/pcb/mosfet-short-circuit/)
- [PCB Cold Solder](https://8d.wiki/failure-cases/pcb/pcb-cold-solder/)
