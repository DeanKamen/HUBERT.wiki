# Documenting my process for installing/updating my Intel HLS version.
Basic tutorial is found here (21.4) [Intel HLS installation guide](https://www.intel.com/content/www/us/en/docs/programmable/683680/21-4/downloading-the-pro-edition.html).

You should always go with the latest installation as support is best there. There is nothing currently in the code that depends on what version of Intel HLS we are on.

I will be talking about the nuances of following this tutorial. In my installation, I put Quartus on a different hard drive than my operating system.
When downloading this [link](https://www.intel.com/content/www/us/en/software-kit/706105/intel-quartus-prime-pro-edition-design-software-version-21-4-for-windows.html?), I like to do the multiple file download with just the Cyclone10GX device support, and the HLS compiler from the additional software tab. Otherwise the program is monstrous in size.

They keep changing the way you're supposed to install it, but its generally: 1. Have all of the big tar files in one directory (just 2 for Quartus and Cyclone10GX), and then 2. run the HLS installation EXE once installed.

For convenience I do two things. 1. I have a CMD that starts in the hubert directory and 2. I put D:\Applications\intel_quartus\21.4\hls in my environment variables so that I can call init_hls from anywhere.

To test if the installation works:

1. Launch a cmd and run the init_hls bat file in the hls folder. It should be all green.
2. type in the command "devenv /useenv" to launch a Visual Studios 2017 session with environment variables correctly assigned. Visual studios solutions need to be set up with the proper options according to the User guide, however, OpenCL-HUBERT.sln should open up and compile properly.
3. "build.bat" calls the i++ command. Use this to test if your installation can compile the OpenCL-HUBERT project.

To start a new project, follow [THIS](https://www.intel.com/content/www/us/en/docs/programmable/683131/20-1/using-with-microsoft-visual-studio-on.html) tutorial


