##Example Detections

A number of example spectrograms are included which will allow you to start an analysis and extract some results. To perform these analyses enter the following:

Vertical and Oblique track detection

    setpaths;
    spectrogram = load_Spectrogram('./examples/ip_test_data_P1_V_1_4.5_6.dat', 1);
    result_v = analyse_Spectrogram(spectrogram, 'pca');

Sinusoidal Track detection

    spectrogram = load_Spectrogram('./examples/ip_test_data_P1_S20_5_7_9.dat', 1);
    result_sin = analyse_Spectrogram(spectrogram, 'pca');

Matlab figures are included in the './examples' directory of what the output should look like.