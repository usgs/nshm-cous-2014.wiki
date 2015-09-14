**Q:** In the grid source input files, there is a reference to the file *meanrjb.bin* located in the
bin directory. I do not see this file or directory in the GitHub repository?

**A:** The file [getmeanrjf.v2.f](https://github.com/usgs/nshmp-haz-fortran/blob/master/src/util/getmeanrjf.f) should be compiled and used to create the various 'meanrjb' distance correction tables that are required when processing grid sources. They are not stored in the GitHub repository.  
(Answered by Peter Powers (pmpowers@usgs.gov) on 6/10/15) 

**Q:** In the USGS source code for the 2014 NSHM, there is a *bin2ascii* utility program.
Is there a program to go the other way (*ascii2bin*)?

**A:** There is no *ascii2bin* program. Essentially, all you need to do is store the relevant
activity matrix in a 1D vector and write it using "putbuf2" from the iosubs library. 
(Answered by Steve Harmsen (harmsen@usgs.gov) on 8/3/15)

**Q:** Why are the number of records in the Charleston agrid files (e.g. [agrid_char_l.2013.ssc](https://github.com/usgs/nshmp-haz-fortran/blob/master/conf/CEUS/gridded/GR_DOS/agrid_charl_l.2013.ssc)) higher than the box limit listed in the Charleston input files?

**A:** The Charleston agrids have longer headers than other agrid files. The header is 896 bytes long and basically replicates the information in the input files. The long header is indicated by the 20 in line 11 of the Charleston input files (e.g. [CEUSchar_2014_l.ssc67.in](https://github.com/usgs/nshmp-haz-fortran/blob/master/conf/CEUS/gridded/CEUSchar_2014_l.ssc67.in)). (Answered by Peter Powers (pmpowers@usgs.gov) on 8/27/15)

**Q:** Can users interpolate the amplification factors for any desired period/frequency? If yes, is it a simple linear interpolation?

**A:** The USGS does not have any guidance on how to extend the GMMs we use and you should contact the author/developer of the GMM directly. (Answered by Peter Powers (pmpowers@usgs.gov) on 9/9/15)