The parameters which control the detection process are stored in a class called 'snake_param', the default settings are initialised automatically when the 'analyse_Spectrogram' function is called. These values are derived using synthetic data and therefore may not work with the real data. They can be changed by initialising an instance of the 'snake_param' class in the workspace (or a script), such as
	
     p = snake_param;

and passing the object to the `analyse_Spectrogram` function when initialising the analysis ([http://code.google.com/p/stdetect/wiki/InitialisingAnalysis InitialisingAnalysis]). The following describes changing parameters relevant to the detection process. To change the default values edit the file './snake_param/snake_param.m'.

The amount of force that pushes the snake along is controlled by the parameter WalkRate and can be changed using the following command

   p = set(p, 'WalkRate', value);

where value is a real number between 0 and 1, the default value is 0.41.

If the scaling (and perhaps translation) parameters are tuned appropriately and the snake is still missing a signature then `WalkRate` can be reduced. In the opposite case, the snake is detecting too many signatures, this can be increased. 

The snake has internal energies which control the shape of the track that the snake can model; these also give some noise invariance properties. There are two versions of these included, the first is taken from the original active contour algorithm and the second is the more up-to-date Perrin energy (recommended). These are changed through the command

    p = set(p, ‘InternalEnergy', option);

where option = ‘original’
               ‘perrin’ (default).


The amount of influence that these energies have on the snake is controlled by the parameters α and β for the original case and β for the Perrin case, these are changed through

	p = set(p, parameter, value); 

where parameter = ‘Beta’
                  ‘Alpha’ 
      value is a real number between 0 and 1.

The values which have been used in experimentation are α = 0.1 and β = 0.2 for ‘original’ and β = 0.2 for ‘perrin’ - these are the default values.

The influence of that the external energy (the information taken from the spectrogram) is controlled by the parameter γ, this can be adjusted through:
	p = set(p, ‘Gamma’, value);
where value is a real number between 0 and 1.

The value used in experimentation is γ = 1 as this derives the maximum amount of information from the spectrogram. This value is recommended and is the default, however, under conditions where there is a large amount of noise the value could be reduced (this has not been tested).

The length of the snake, the amount of time steps integrated when performing a detection at a single time step, can be controlled through the SnakeLength parameter:

	p = set(p, ‘SnakeLength’, value);

where value must be a positive integer and 20 is the default value. The longer the snake is the more reliable the detection. However, this also increases the detection lag.



The size of the window (in pixels) that the external energy uses to calculate the local presence of a feature is controlled by two parameters WindowHeight and WindowWidth. These are set via the commands

	p = set(p, ‘WindowHeight’, value);

	p = set(p, ‘WindowWidth’, value);

where value must be a positive odd integer, the default values are WindowHeight = 21 and WindowWidth = 3. The higher the values the more information that is integrated in the external energy and this results in more reliable detections. However, regarding the height parameter, detection will not be possible within the points in which the window falls out of the spectrogram. For example, if the window is set to a height of 21 pixels, detection will not be possible in the top and bottom 10 pixels of the spectrogram (the window is centred on each snake point).