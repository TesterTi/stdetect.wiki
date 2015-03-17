## Initialising Analysis

Once the parameters and the training data described previously have been set the spectrogram analysis can be started. To do this, first ensure that the mex files have been compiled on your system, to do this, change the current directory to the root directory of the toolbox and enter `make`; that the path structure is in Matlab's current directory listing by entering `setpaths`; and that the textfile 'path.txt' contains the path to the directory in which the data set is stored (used for training).

Next ensure that a spectrogram is loaded by entering

    spectrogram = load_Spectrogram(file_to_be_loaded);

and the analysis can be initialised using the analyse_Spectrogram function. This function takes the following inputs 

	result = analyse_Spectrogram(spectrogram, transformation, range, parameter_values);

the bare minimum that is needed start the function is

	result = analyse_Spectrogram(spectrogram, 'pca');

which will call the analysis with the default parameter settings. If you would like to change the parameter values then they need to be changed as described in [http://code.google.com/p/stdetect/wiki/AlgorithmParameters?ts=1288102019&updated=AlgorithmParameters AlgorithmParameters] and then passed to the function, such as

	result = analyse_Spectrogram(spectrogram, 'pca', [], p);

To perform the detection on a small time frame of the spectrogram use:

	result = analyse_Spectrogram(spectrogram, 'pca', [start end], p);

where start is the position (in pixels) at which to start the spectrogram analysis and end is the position to end the analysis.

The output of analyse_Spectrogram, result, is a binary matrix the size of the input spectrogram which contains 1s at points of detection and 0s otherwise. The graphical user interface outputs the time and the type of source detected to the user (the graphical display can be turned on or off using the 'gui' variable in analyse_Spectrogram.m.