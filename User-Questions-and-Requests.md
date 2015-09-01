**Q:** In the gridded source input files, there is a reference to the file *meanrjb.bin* located in the
bin directory. I do not see this file or directory in the GitHub repository?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*A:** The file [getmeanrjf.v2.f](https://github.com/usgs/nshmp-haz-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/blob/master/src/util/getmeanrjf.f) should be compiled and used to create the various &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;meanrjb' distance correction tables that are required when processing gridded source &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;. They are not stored in the GitHub repository.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Answered by Peter Powers (pmpowers@usgs.gov) on 6/10/15) 

**Q:** In the USGS source code for the 2014 NSHM, there is a *bin2ascii* utility program.
Is there a program to go the other way (*ascii2bin*)?

**A:** There is no *ascii2bin* program. Essentially, all you need to do is store the relevant
activity matrix in a 1D vector and write it using "putbuf2" from the iosubs library. 
(Answered by Steve Harmsen (harmsen@usgs.gov) on 8/3/15)