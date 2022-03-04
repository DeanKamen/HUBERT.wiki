There are two main resources you should use here.
1. https://www.intel.com/content/www/us/en/docs/programmable/683349/21-4/static-object-libraries.html
2. the tutorial given in <intel quartus install dir>\hls\examples\tutorials\libraries\basic_rtl_library_flow

In the XML file you must enter your own "resource" values. At least for estimation, HLS wil not automatically fill them in if they are blank. Full compilation on Quartus has yet to be tested.

IMPORTANT AND ESOTERIC ERROR:
When writing the header file similar to that found in basic_rtl_library_flow, you MUST include 
`extern "C" {}` 
around your function declarations. Failure to do this causes an error that is like
"myfunction() is undefined" when attempting to compile for FPGAs.