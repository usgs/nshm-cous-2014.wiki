**Q:** In the USGS source code for the 2014 NSHM, there is a bin2ascii utility program.
Is there a program to go the other way (ascii2bin)?

**A:** There is no ascii2bin program. Essentially, all you need to do is store the relevant
activity matrix in a 1D vector and write it using "putbuf2" from the issues library. 
(Answered by Steve Harmsen (harmsen@usgs.gov) on 8/3/15)