# Instances_Two_sided_DLBP1

## 1. Two-sided disassembly line balancing problem to minimize the number of mated-stations and/or stations

This project contains the generated instances from [1], stored in the `Instances` folder. The benchmark introduces two-sided disassembly lines and considers complex precedence relations in the disassembly process. Interested authors are encouraged to refer to paper [2].

## 2. Two-sided disassembly line balancing problem with sequence-dependent setup times

The setup instances from [3] are stored in `Instances_setup_0.25_variability`, `Instances_setup_0.50_variability`, `Instances_setup_0.75_variability` and `Instances_setup_1.00_variability`. Each folder contains 88 instances. Source files that listed several cycle times were split so that every cycle time is stored as a separate file, named in the same way as the `Instances` folder, for example `P8_36.txt`, `POR8_36.txt` and `P47_98A.txt`. Besides the two-sided disassembly data, each file includes a sequence-dependent setup-time matrix. To gain a more in-depth and thorough understanding of this problem, interested authors are encouraged to refer to paper [3].

## References

[1] Ibrahim Kucukkoc. Balancing of two-sided disassembly lines: Problem definition, MILP model and genetic algorithm approach. *Computers & Operations Research*, 2020, 124: 105064.

[2] Zixiang Li, Ibrahim Kucukkoc, Mukund Nilakantan Janardhanan. New algorithms for two-sided disassembly line balancing problem. In *2nd International Conference on Applied Mathematics in Engineering (ICAME’21)*, Balıkesir, Turkey, 2021.

[3] Zeynel Abidin Çil, Damla Kızılay, Zixiang Li, Hande Öztop. Two-sided disassembly line balancing problem with sequence-dependent setup time: A constraint programming model and artificial bee colony algorithm. *Expert Systems with Applications*, 2022, 203: 117529.

The other instances for the assembly/disassembly line balancing problem in papers by our team are accessible on GitHub at [https://github.com/zixiangliwust?tab=repositories](https://github.com/zixiangliwust?tab=repositories).

---

## Document Index

- [Descriptions of instance set (DOCX)](Descriptions%20of%20instance%20set.docx) — original instance-set description
- [Instances_setup_0.25_variability/](Instances_setup_0.25_variability/) — setup instances with 0.25 variability
- [Instances_setup_0.50_variability/](Instances_setup_0.50_variability/) — setup instances with 0.50 variability
- [Instances_setup_0.75_variability/](Instances_setup_0.75_variability/) — setup instances with 0.75 variability
- [Instances_setup_1.00_variability/](Instances_setup_1.00_variability/) — setup instances with 1.00 variability
- [CHANGELOG.md](CHANGELOG.md) — version history and changelog
- [VERSION](VERSION) — current version
- [LICENSE](LICENSE) — license

**Maintainer:** IISO Team ｜ **Version:** 1.3.0 ｜ **Last Updated:** 2027-01-01
