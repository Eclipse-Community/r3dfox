RUN THESE COMMANDS TO BUILD MISSING FILES THAT WONT WORK WITH NORMAL BULDING

make -C obj-x86_64-pc-linux-gnu/faster \
  /home/artijavoid/Desktop/r3dfox/obj-x86_64-pc-linux-gnu/modules/libpref/init/StaticPrefListAll.h

make -C obj-x86_64-pc-linux-gnu modules/libpref/init/StaticPrefList_memory.h && \
./mach build modules/libpref/export 


then run:
	./mach configure && ./mach build