Sending codes in this folder to sam for help debugging/to make sure I'm not crazy with the NPMM results I'm getting.

The problem:
--------------------------------------------------
The primary problem is that in lead_lag_npmm_enso, I'm getting that npmm lags enso, which is the opposite of what we expect. This is even after correcting (in test_signs_npmm) the sign for each member when the SVD is performed. 

On the contrary, NPO leads ENSO. I use the same method for calculating lead-lag for NPO as I do for NPMM, so the problem is likely the data itself rather than the lead-lag calc. 

It is possible that everything is correct and NPMM just isn't strongly correlated to a following ENSO in the future. I have an alternate theory (frequency of NPMM allows the initial conditions for La Nina growth and other feedbacks cause the development). 

However; NPO and NPMM are positively correlated (NPO leads NPMM), and NPO leads ENSO, so NPMM should also lead ENSO.

-------------------------------------------------
The main codes to look at here are test_signs to test if I actually corrected the signs, then lead_lag_npmm_enso to see if the lead/lag corr looks any more like what we expect. I included some other codes, though, that have some other analysis and sanity checks if you wish to use them.

calc_npmm_npo.py: has the original version of npmm index code and npo code as well as lead_lag_corr_member which is the skeletomn of the lead lag code I use for both npmm and npo. You probably don't need this for now but it's here for reference

npmm_enso_corr_map: map of correlatiopn between MAM0 SSTA and D0JF1 SSTA

npmm_spatial: composites of SSTA around NPMM events, also can plot the NPMM pattern saved from the X_MCA

test_signs: debug code to test SVD signs. I'd change it to look at a few members at a time rather than all 15 for quicker debugging bc the full code takes a while and I haven't parallelized yet

The NPMM corrected nc files should theoretically be the NPMM index after ensuring consistent sign. Load these in the other codes so you don't have to calculate npmm index again

npmm_pattern codes save the projected spatial pattern from the MCA/SVD code so you can check consistency across members. They look like they're all the same sign so my correction of the svd signs SHOULD have worked.

