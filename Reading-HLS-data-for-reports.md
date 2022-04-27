There are a few things to note about HLS reports when reading them for information about latency, delay, and area usage.
First is the difference between HLS estimation and Quartus estimation. Quartus estimation is only generated after compiling the project in Quartus.
Both can be found on the summary page of the HLS report. 

![image](https://user-images.githubusercontent.com/41880178/165634626-9657e85b-0232-4df8-b139-ad614633e619.png)

Note that the HLS estimation uses ALUTs while the Quartus estimation uses ALMs. As a rough translation, there are two ALUTs in one ALM. In my paper attached to this project, I simply redefined area*delay as ALMs*delay. The area analysis of system tab shows HLS data, not quartus data. Quartus data is the most valuable, as it includes the cost of the RTL elements, should you compile them.

Second is delay. There are a few elements to consider. Latency of the system is the time from an input x to an output f(x). It can be found as the number of cycles in the schedule viewer tab.
![image](https://user-images.githubusercontent.com/41880178/165635390-726de2cf-9b35-4309-b808-26a0755b06ac.png)

Delay is defined as the time in between the outputs of a pipeline. It can be thought of as throughput. This is typically given as the latency of the longest stage in the pipeline. In HLS, there is an additional paramater for loops called II (initiation interval) which is the number of cycles between instantiations of a loop. Its like a little pipeline within a pipeline. This delay is what is used instead of the latency listed because, like the system, when analyzing throughput, we assume that the pipeline is full.

II can be lowered. Check out the Pragmas on this page. [Loops in HLS](https://www.intel.com/content/www/us/en/docs/programmable/683349/21-4/loop-carried-dependencies-ivdep-pragma.html)