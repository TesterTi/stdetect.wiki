## Introduction

The signature database stores information regarding the harmonic relationships between the narrow-band tonals emitted by the sources to be detected. This information is used to enhance detection rates, however, the algorithm can also be used as an individual track detection mechanism. 

## Details

The file `.\@signatureDatabase\database.csv` is an example of a database layout that contains the required fields. 
`analyse_Spectrogram.m`, located in the root directory, is the main detection function; you can specify which signature database is to be loaded in the 3rd line:

     db = signatureDatabase(file_to_be_loaded);

The fields in the signature database are:

Type	= a name corresponding to the signature.
	e.g. 'Type 1'

Fundamental 	= the expected fundamental frequency of the harmonic set in Hz.
	e.g. '120'

Search Range 	= the expected variation around the fundamental frequency (percentage).
	e.g. '10'

Harmonic Set	= multipliers of the fundamental frequency which make up the signature (must start with 1 - corresponding to the fundamental frequency).
	e.g. '1 2 2.5 4 5'

Mask	= a Boolean set which can be used to ignore specific harmonic multipliers in the signature.
		e.g. '1 1 0 1 1'

For example:

|| *Type* || *Fundamental* || *Search Range* || *Harmonic Set* || *Mask* ||
|| Type 1 || 120 || 10 || 1 2 2.5 4 5 || 1 1 1 1 1 ||

If individual tracks, as opposed to a signature, are to be detected, the harmonic set and mask should both be set to 1.