
 Root<br>
   |------@signatureDatabase - object that stores the database of source signatures to be searched for.<br>
   |------@snake_param - object that stores the parameters for the active contour.<br>
   |-----------line_detection - contains the low-level line detection methods.<br>
   |----------------bar - contains the bar detector described in Chapter 3.<br>
   |----------------nayar - contains the Nayar feature detection method described in Chapter 3.<br>
   |----------------pca - contains the PCA detector described in Chapter 3 (and used as the active contour's external energy).<br>
   |----------------classifier - contains the training method for the Gaussian which is fitted to the PCA output.<br>
   |------metrics - contains the metrics used in Chapter 3 and 5.<br>
   |------snake - contains the active contour algorithm described in Chapter 4 and evaluated in Chapter 5.<br>
   |------test_scripts - scripts for running the experiments described in the thesis (as described above).<br>
   |------utils - various functions that are used by the methods.<br>