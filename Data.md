Hard drives are a method of storing data in a system, it uses a platter divided into tracks and sectors, these pieces of data are read using a "read write head" which is used to induce magnetic currents into the discs.

data is made up of 'blocks' 

if block sizes are large, there may be wasted space with small files

if block sizes are small, large chunks of data take up multiple blocks that can get scattered

as hard drives are made up of moving parts, they break. this is a disadvantage of mechanical hard drives.

SSDs don't use any moving parts, however they do have a service life, they are faster by comparison,

RAID - Redundant array of independent discs, 

RAID 0 - (Striping) blocks of data are placed in independent drives, has the best performance as it basically can write all necessary data through all drives, however it has no fault tolerance.

RAID 1 - (mirroring) data blocks are written to two different drives, if a drive is lost, data is still recoverable
and has somewhat reduced write performance as it has less drives writing new data

RAID 10 or 1+0
a mirrored version of striping

RAID 5 - (parity) striping + parity blocks of data are places on alrenating drives and a parity block is stored aswell, the parity data can be used to recover / rebuild a missing drive
parity blocks are calculated through the XOR operation

there are other raid configs but they are mostly combinations of the other formulas for different use cases

RAID is hot swappable, meaning they can be pulled and replaced while running (if configured to do so) 
this is valuable for servers where downtime is SIN


