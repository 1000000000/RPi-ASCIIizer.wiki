Currently one of the largest issues plaguing the ASCIIization portion of this program is speed (or, rather, lack thereof). This page is for ideas on improving the speed, measurements of the speed of the program, and other stuff related to the resolution of this problem.

---

### Ideas:

1. Skip redundant tiles in tileset (IMPLEMENTED)
2. Instead of using tileset image load the tileset from a NumPy file (IMPLEMENTED)
3. Change the way that the data is organized in the tileset: instead of having 256 8x6 arrays that represent the tiles, have 48 arrays of size 256 that represent a single pixel in each of the tiles (i.e. the first one would contain info on which tiles have the (0,0) pixel on or off) (IMPLEMENTED)

---

### Data (not done on Pi):

#### Commit [accc51e](https://github.com/1000000000/RPi-ASCIIizer/commit/accc51e32cac9e83cea3ed0af65626bdeeeb4fec):

| asciize() | getSimilarity() | asciize() without getSimilarity() |
|-----------|-----------------|-----------------------------------|
| 24.569 s  | 24.251 s        | 0.318 s                           |
| 25.182 s  | 24.849 s        | 0.333 s                           |
| 24.448 s  | 24.136 s        | 0.312 s                           |
| 24.027 s  | 23.706 s        | 0.321 s                           |
| 24.451 s  | 24.118 s        | 0.333 s                           |

##### Averages:
| asciize() | getSimilarity() | asciize() without getSimilarity() |
|-----------|-----------------|-----------------------------------|
| 24.5354 s | 24.212 s        | 0.3234 s                          |

#### Commit [46750d7](https://github.com/1000000000/RPi-ASCIIizer/commit/46750d781d61e7bd995c247bcb6f25ad7ecf84af):

| asciize() | getSimilarity() | asciize() without getSimilarity() |
|-----------|-----------------|-----------------------------------|
| 23.445 s  | 23.107 s        | 0.338 s                           |
| 23.605 s  | 23.259 s        | 0.346 s                           |
| 23.387 s  | 23.045 s        | 0.342 s                           |
| 23.644 s  | 23.296 s        | 0.348 s                           |
| 23.682 s  | 23.341 s        | 0.341 s                           |

##### Averages:
| asciize() | getSimilarity() | asciize() without getSimilarity() |
|-----------|-----------------|-----------------------------------|
| 23.5526 s | 23.2092 s       | 0.343 s                           |

##### Changes (from commit [accc51e](https://github.com/1000000000/RPi-ASCIIizer/commit/accc51e32cac9e83cea3ed0af65626bdeeeb4fec))
| asciize() | getSimilarity() | asciize() without getSimilarity() |
|-----------|-----------------|-----------------------------------|
| -0.9828 s | -1.0024 s       | +0.0196 s                         |

#### Commit [2eaab85](https://github.com/1000000000/RPi-ASCIIizer/commit/2eaab857bd69410882e5386bf60ad2e363f3619d):

Note that getSimilarity() was removed in this commit.

| asciize() |
|-----------|
| 0.815 s   |
| 0.810 s   |
| 0.833 s   |
| 0.854 s   |
| 0.801 s   |

##### Averages:
| asciize() |
|-----------|
| 0.8226 s  |

##### Changes (from commit [accc51e](https://github.com/1000000000/RPi-ASCIIizer/commit/accc51e32cac9e83cea3ed0af65626bdeeeb4fec))
| asciize()  | asciize() without getSimilarity() |
|------------|-----------------------------------|
| -23.7128 s | +0.4992 s                         | 

##### Changes (from commit [46750d7](https://github.com/1000000000/RPi-ASCIIizer/commit/46750d781d61e7bd995c247bcb6f25ad7ecf84af))
| asciize()  | asciize() without getSimilarity() |
|------------|-----------------------------------|
| -22.7300 s | +0.4796 s                         | 