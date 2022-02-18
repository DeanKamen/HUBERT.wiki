Goal of this tutorial: Explain how to test the result of a function (in C) with the result of the model (in python)

In the C code, there are lines that look like this

![image](https://user-images.githubusercontent.com/41880178/154730227-8cdf28d8-82bb-42fe-9e7d-bd9193157006.png)

eq() is the equivalence function. It takes two matrices and compares them. In this case, softmax_int_exp_IP is actually an intermediary result from the python program.

To generate one of these matrices  from the python program- we do the following.

1. Modify the python code in the file  …/I-BERT/fairseq/quantization/utils/quant_modules.py
I have modified helper functions in https://github.com/DeanKamen/I-BERT-for-HUBERT
The particular one being used is np_to_h.py written by  Guarav Singh. Once this is included at the top of our python code…

![image](https://user-images.githubusercontent.com/41880178/154730311-5a371386-c497-47f6-965e-6f4ccfc6b787.png)


 
Then we can use export_header to generate a header file filled with the matrix we need.
For example, I am using export_header here to export the matrix “exp_int” and name the file its exported to “softmax_b4_act.h”. When using this function, we must add the “.cpu().detach().numpy()” to get rid of errors.






2. Replace that file on the server thats running I-BERT (skip this step if running locally)
I use winSCP to interface with kia09





3.  On kia09, from the IBERT for HUBERT repo, run the script at …/I-BERT/test-module.py
This step simulates the inference step of IBERT and will call the export_header code you just put into quant_modules.py
You can find the resulting header file at the top level of /I-BERT/

4.  Now insert this file into your visual studios project by copying the .h file to \OpenCL-HUBERT\OpenCL-HUBERT\constant_headers. Go into the file hierarchy and say “include file in project”.

5.  Add the header into the file that you are testing (it will only work for one file at a time careful of naming conflicts)


And then you can call the eq() function


When running your program eq() will spit out places where exp.matrix and softmax_b4_act differ. It uses LHS and RHS. Here we can see that exp.matrix is the LHS and the softmax_b4_act is the RHS.

If eq() spits out nothing into the console as you pass it, CONGRATS! The two matrices are the same and you have verified that fact.

