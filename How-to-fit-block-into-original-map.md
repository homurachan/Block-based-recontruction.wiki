As far as we know, the reconstruction map of block after refinement may have a slight disorientation from its original orientation. Sometimes this can be ignored sometimes not. In this page we describe two ways to fit the map of block into its original position.

There are 2 situations. First, you just want to get a rough map, regarding information loss near Nyquist Frequency.
In this case, you can just fit the block into original map using "Fit in Map", then use the "vop resample" command in UCSF Chimera. e.g. "vop resample #1 onGrid #0". Then save the new copy.

However, this fitting method produces significantly loss of information near Nyquist, since Chimera will interpolate the map of block using Trilinear interpolation.

A much more accurate way is to modified the star-file of blocks, by means of orientate the particles, then re-reconstruct.

1. Download https://github.com/homurachan/Block-based-recontruction/blob/master/read_relion_star_rotate_accordingto_chimera_fitting.py
This script can be used for starfile from RELION3.0 or RELION3.1 above.

If the starfile of RELION3.1 cannot be recognized, manually add additional line of "# relion 30001" on the very top of the starfile.

This script was written by M.J. Zhao and D.J. Zhu.

2. Prepare the original model and map of block. We use the "Fit in map" feature in UCSF Chimera. See picture below.
![](https://github.com/homurachan/Block-based-recontruction/blob/master/Fit_maps_step1.png)

3. Run the script. The text file "J003.txt" looks like this:
![](https://github.com/homurachan/Block-based-recontruction/blob/master/Fit_maps_step2.png)

Make sure there was no space or tab in front of/at the end of each line, and there was no empty line in the text.

4. The output file: J003_fit.star is the orientated star. Reconstruct halves maps with "relion_reconstruct --i J003_fit.star --o J003_fit_half1/2.mrc --ctf --subset 1/2". You may use other parameters, but "--ctf" for CTF correction or "--subset 1/2" for split halves are essential most of the time.

5. If there was a significant translation between map of block and original model, the "INT.txt" would tell you. For translation < 1pixel, there was no need to translated new-reconstructed maps.

For larger translation, use 'proc3d' in EMAN, then type "proc3d J003_fit_half1/2.mrc J003_fit_translate_half1/2.mrc trans=X,Y,Z". X,Y,Z is provided in the "INT.txt". We only translate integer pixels in real-space, so there will be no interpretation error here. 
