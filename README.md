# Multitasking Optimization via An Adaptive Solver Multitasking Evolutionary Framework (MTEA-SaO)

> [!NOTE]
> **Pure Python** · See the [implementation roadmap for MTEA-SaO and MO-MTEA-SaO](https://github.com/intLyc/pyemt/blob/main/docs/implementations.md#mtea-sao) in [pyemt](https://github.com/intLyc/pyemt).

**Email: int_lyc@cug.edu.cn**

## MATLAB setup

Copy `MTEA_SaO.m` into the [single-objective folder](https://github.com/intLyc/MTO-Platform/tree/master/MTO/Algorithms/Multi-task/Multi-population/MTEA-SaO) and `MO_MTEA_SaO.m` into the [multi-objective folder](https://github.com/intLyc/MTO-Platform/tree/master/MTO/Algorithms/Multi-objective%20Multi-task/Multi-population/MO-MTEA-SaO) in [MToP](https://github.com/intLyc/MTO-Platform). Run `mto_setup` before using the algorithms.

The multi-objective version uses NSGA-II and SPEA2-DE. Both versions limit transfers to available donors and retain complete generations in solver memory.

## Applications

[Sensor Coverage Problem](https://github.com/intLyc/MTO-Platform/tree/master/MTO/Problems/Real-world%20Applications/Sensor%20Coverage%20Problem)

[Parameter Extraction of Photovoltaic Models](https://github.com/intLyc/MTO-Platform/tree/master/MTO/Problems/Real-world%20Applications/Parameter%20Extraction%20of%20Photovoltaic%20Models)

## Reference

```
@Article{Li2022MTEA-SaO,  
  title      = {Multitasking Optimization via an Adaptive Solver Multitasking Evolutionary Framework},  
  author     = {Yanchi Li and Wenyin Gong and Shuijia Li},  
  journal    = {Information Sciences},  
  year       = {2022},  
  issn       = {0020-0255},  
  doi        = {https://doi.org/10.1016/j.ins.2022.10.099},  
}
```
