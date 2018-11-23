## Optimization Passes

MAO comes with a set of analysis, transformation, and optimization passes. The invocation order is determined by the user via the command line interface, the order in which passes are specified will be the order in which the passes are executed.

Since MAO is a young project, some passes are developed more than others, and some might not make sense at all. In this document, we keep the current status for the various passes.

### ZEE - Zero Extension Elimination

This pass seeks to eliminate redundant zero extensions. It is a local optimization and only operates in a basic block. More.

### REDTEST - Redundant Test Removal

This pass seeks to eliminate redundant 'test' instructions within basic blocks. More.

### REDMOV - Redundant Memory Move Elimination

This pass seeks to remove memory operations within basic blocks. More.

### LOOP16 - Align very tiny loops

This pass seeks to align very tight loops to 16-byte boundaries to avoid incurring an instruction fetch penalty. More.

### NOPKILL - Remove Alignments

This pass seeks to eliminate all nops from a function. More.

### NOPIN - Insert Random Nops

This pass inserts random nops into functions. More.

### BACKBRALIGN - Back Branch Alignment

This pass seeks to align the position of back-edges in 2-deep loop nests, such that the jump instructions reside in different 32-byte aligned block. More.

### PREFNTA - Simple Prefetch Insertion

This pass inserts a prefetch instruction right in front of every memory load and store operation. More.

### INSPREFNTA - Prefetchnta Insertion for Specified Instructions

This pass inserts a prefetchnta instruction right before a list of specified instructions. More.

### SCHEDULER - Instruction Scheduling

This pass scheduled instructions at the basic block level. More.

### ADDADD - Remove Redundant Adds

The pass seeks to eliminate the first add instruction in the following pattern:

       add/sub rX, IMM1
       ...no redef of rX
       add/sub rX, IMM2

More.

### ADD2INC - Convert add|sub 1,reg to inc|dec reg

This pass modifies this single instruction pattern. inc|dec are most likely to run slightly slower on modern x86 architectures, but they have a shorter encoding, which might help for certain other passes. More.

### ADD2INC - Convert inc|dec reg to add|sub 1,reg

This pass modifies this single instruction pattern. inc|dec are most likely to run slightly slower on modern x86 architectures, but these instructions are still commonly used by inline asm sequences.

    More. 

### Comments 
* Comment by azru0512, May 11, 2011

Some passes like ZEE, REDTEST, REDMOV, LOOP16, and NOPKILL need no pulgin. And another passes like NOPIN, BACKBRALIGN, INSPREFNTA, and ADDADD need option "--mao=--plugin=/path/to/plugin/${PASS}.so". I cannot figure out how to run remaining passes, like PREFNTA and SCHED. I have tried every plugin, but didn't work out.

Can someone make a document about which pass come with mao, and which pass come with a plugin? I also note that the plugin name is a little bit misleading. For example, one might think MaoAddAdd?-x86_64-linux.so implies the pass name is AddAdd?. But it turn out the pass name is ADDADD. Is it possible to make the plugin name reflect the corresponding pass name?

* Comment by project member rhu...@google.com, Jan 21, 2012

Now all optimization passes are plugins. They can be loaded via --plugin=..., or all plugins can be preloaded via the new -s option. This should be a lot simpler now!
