## Introduction

The toolbox contains a number of low-level feature detection algorithms which do not integrate a priori information regarding the track structure and are therefore applicable without any further effort (except to determine appropriate parameter values).


## Details

A number of low-level track detection methods have been included in the toolbox, to execute these follow the instructions below. As these are low-level algorithms they do not use a priori information regarding harmonic structure and can therefore be applied to spectrograms without using the signature database (outlined below). The input spectrogram should be in the structure described in the section [[Spectrogram File Structure|Spectrogram File Structure]].

An example spectrogram can be loaded by entering the following:
	
	spectrogram = load_Spectrogram('./examples/ip_test_data_P1_V_1_4.5_6.dat', 1);

### Fixed-Scale Bar Detection

	detection = run_bardetection(spectrogram, length, threshold);

where `length` is the length of the filter and `threshold` is the threshold value to be applied (proportional to the values within the spectrogram).

### Multi-Scale Bar Detection

	detection = run_bardetection(spectrogram, length, threshold);

as fixed-length bar detection but `length` can be a vector, i.e. `length = [5, 7, 9, 11]`.

### PCA Detection

	detection = run_pca(spectrogram, threshold);

where `threshold` is between 0 and 1 (the most effective range is likely to be a very small number i.e. < 0.1). Note that this is a machine learning technique that requires a training set. This is provided as synthetic spectrograms but this may not be applicable to general problems and, therefore, it may be necessary to provide training data for specific applications (see [[Training Data|Training Data]]), which requires ground truth data in the form of binary images specifying track locations (see examples in `./examples/templates`).

### Nayar detection

	detection = run_nayar(spectrogram, windowsize, threshold);

where `windowsize` is the size of the line segments to detect and `threshold` is typically a value between 0 and 14 (but could be higher).