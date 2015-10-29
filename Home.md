# Results Comparison

## Environment
* Ubuntu 14.04.3 LTS
* Linux Kernel 3.19.0-31
* Architecture x86_64
* CPU MHz: 3189,453
* 8 cores
* Compilation: GCC 4.8.4

## Graphs with distances
|DIMACS Instance|Nodes|Arcs|Traditional Queue|Binary Heap|Fibonacci Heap|Boost Library|Cost|
-------------------|----------------|----------------|----------------|----------------|----------------|----------------|----------------|
USA-road-d.NY.gr | 264346 | 733846 | 0,0043 | 0,0044 | **0,0036** | 0,4840 | 20904 |
USA-road-d.BAY.gr | 321270 | 800172 | 0,0273 | **0,0155** | 0,0215 | 0,5675 | 206763 |
USA-road-d.COL.gr | 435666 | 1057066 | 0,8639 | **0,1275** | 0,2067 | 0,7450 | 1035632 |
USA-road-d.FLA.gr | 1070376 | 2712798 | 0,1198 | **0,0541** | 0,0699 | 1,8789 | 427162 |
