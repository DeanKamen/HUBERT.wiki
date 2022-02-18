How to compile an FPGA system with HLS on RedHat linux by Hunter Messner

The purpose of this tutorial is to show you the idiosyncrasies of using the Intel Quartus HLS compiler assuming you have it installed.

1.  Download your code onto the computer via github or similar. This code should have a makefile in the topmost directory specifying which .cpp files you want to compile. The makefile I use is pasted at the end of this document for reference. On windows machines you need a build.bat file that is really quite similar. Examples for both of these files can be found in <intelQuartus directory>/hls/tutorials/…  jump around and see what you need.

2.  Next you need to launch a shell 
a> With Modelsim on the path. Do this with “export PATH=$PATH:~/intelFPGA_pro/21.2/modelsim_ase/bin/”
b> And run init_hls found in <intelQuartus directory>/version/hls/
Just run “bash <intelQuartus directory>/21.2/hls/init_hls.sh”

3.  Now you can compile. First you should do “make test-x86-64” to have some errors with the C code itself pop out before attempting an fpga compile

4.  Finally, compile with “make test-fpga” to do a real compile of HLS. This will allow you to view resource estimates in the “prj_name.prj” directory created where you compiled. If you click on the Quartus directory, you will find the project file needed for Quartus to compile. 

5.  Go ahead and compile with Quartus, HLS has done its job
