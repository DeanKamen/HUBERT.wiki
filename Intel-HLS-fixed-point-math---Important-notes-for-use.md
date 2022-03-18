# Where #
ac_fixed and the corresponding ac_int and ac_float seem to be owned by Siemens as of the writing of this wiki. Intel has wrapped this library so it can be used in Intel HLS. 

Siemens documentation [here](https://github.com/hlslibs/ac_types/blob/master/pdfdocs/ac_datatypes_ref.pdf) 

Intel documentation [here](https://www.intel.com/content/www/us/en/develop/documentation/oneapi-fpga-optimization-guide/top/optimize-your-design/resource-use/data-types-and-operations/var-prec-fp-sup/declare-and-use-the-ac-data-types/declare-the-ac-fixed-data-type.html) and [here](https://www.intel.com/content/www/us/en/docs/programmable/683349/21-3/pro-edition-header-files.html#pry1548359145988__hls_ac_fixed.h)

The second link has the path of the "tutorials" intel gives you in your Quartus/HLS installation. Its really just an example of how to call the template types, and tells you virtually nothing about how to use it. Visit Siemens for that information.

# How #
When implementing this, we typically want values from -1 to 1. According to Siemens, this requires a specific fixed-point call.
![image](https://user-images.githubusercontent.com/41880178/159038202-b34b8009-9758-4837-9914-232d030cf0ac.png)
If we were okay with excluding -1 and 1, we could have all but 1 bit for the fractional part. If 1 and -1 must be represented, we need all but two bits for the fractional part.

A simple typedef you will see in my code is...

typedef fixed ac_fixed<16, 14, true> which is how I am representing a 16 bit fixed point number that ranges from [-2, 2] not inclusive
There are other options to this typedef, which include settings on how the datatype responds to rounding and overflow, but I do not intend to get that much in detail.

This type can be casted to other types very easily, and has functions that do this as well. All is detailed in the Siemens document

Because we will be doing multiplication, the types will switch often. According to Siemens...
![image](https://user-images.githubusercontent.com/41880178/159082742-b2cb9605-f0a1-455d-bc82-48228efe0f64.png)
Which means that we will have to find a way to capture this new type. Does the "auto" type work? not sure yet, will test...

The built in way to determine this new type would be contained in this example below:
![image](https://user-images.githubusercontent.com/41880178/159083140-2098d0ca-4201-4346-94dd-11dcf759204f.png)
And finding the type for an operation a*b +c would be
![image](https://user-images.githubusercontent.com/41880178/159083360-954175b5-d42a-4087-9bdd-6ac083c63d2d.png)
 
