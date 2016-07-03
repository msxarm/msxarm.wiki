<nowiki>
              +------------------+            +-----------------------+ <br>
              |      ARM         |            |     Application:      | <br>
              |  CORTEX M4 or M7 |        |---|  MSX LUA interpreter  | <br>
              |      CPU         |        |   |                       | <br>
              +------------------+        |   +-----------------------| <br>
                       |                  | <br>
                       |                  | <br>
                       |                  | <br>
|------|      +-----------------------|   |   +--------------------------+ <br>
| RAM  |      | ARM memory protection |   |   |  Z80/R800 processor      | <br>
| 32MB |      |    unit               |-------|  coded in ARM assembly   | <br>
|------|      |      MPU              |       |  80Mhz on Cortex M7      | <br>
   |          +-----------------------+       +--------------------------| <br>
   |                   |                                                                |-------------------| <br>
   |                   |                                                                | Wishbobe          | <br>
   |- [----- "North bridge" internal open WISHBONE bus       -------]  -----------------| PS/2 KB controller|  <br>
                       |                                                                |-------------------| <br>
	               | <br>
                       |------------------------|--------------------------| <br>
                       |                        |                          | <br>
|-----------|  |------------------|   |---------------------|  |-----------------------| <br>
|ZOMBIE ctrl|  |input PIPE (FPGA) |   | outpupt PIPE (FPGA) |  | 4KB RAM shared memory | <br>
|-----------|  |------------------|   |---------------------|  |-----------------------| <br>
                       |                        |                          | <br>
                       |------------------------|--------------------------| <br>
                       | <br>
     [--------original primary slot #1------]   "south bridge" = one of the classic MSX slots <br>
                       | <br>
	    +---------------------------------+ <br>
	    | Your existing MSX 1/2/2+/Turbo R|  <br>
	    +---------------------------------+ <br>
                       | <br>
     [--------original primary slot #2--------]    <br>
                       | <br>
                       | <br>
	      +-----------------------------+ <br>
	      |  Your existing slot expander | <br>
	      +-----------------------------+ <br>
</nowiki>