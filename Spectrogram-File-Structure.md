## Spectrogram File Structure

The load_Spectrogram function reads the data from a binary spectrogram file. The file should have the following structure:

|| *Data* || *Data Format* ||
|| Spectrogram Size (time x frequency)	|| 2 x uint32 ||
|| Frequency Resolution	|| 1 x float32 ||
|| Time Resolution || 1 x float32 ||
|| Spectrogram Intensity Values || t x f x float32 ||


The output of the load_Spectrogram function is a matlab structure containing the following fields:

  spectrogram<br>
   |------`z_spec`	- a t x f matrix containing the spectrogram intensity values<br>
   |------`t_res`	- the resolution of the spectrogram’s time axis<br>
   |------`f_res`	- the resolution of the spectrogram’s frequency axis<br>
   |------`template`	- a t x f matrix containing the ground truth template<br>
   |------`size`	- a 1 x 2 vector containing the size of the spectrogram<sup>&</sup><br>
   |------`snr`	- the signal-to-noise ratio of the spectrogram<sup>+</sup>.

<sup>&</sup> If there exists a ground truth template file describing the locations of the tracks in the spectrogram it can be loaded using the second input of the load_Spectrogram function, e.g. `spectrogram = load_Spectrogram(file_to_be_loaded, 1)` otherwise this input should be set to 0 and the template field will be empty, e.g. `spectrogram = load_Spectrogram(file_to_be_loaded, 0)`.

<sup>+</sup> This is only available if a ground truth template is loaded with the spectrogram.