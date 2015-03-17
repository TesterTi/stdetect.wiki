## Introduction

The central active contour algorithm is implemented as a mex file and therefore requires a C compiler to be installed. This is not a problem if you are using the 32-bit version of Matlab as one is included by default. Nevertheless, the 64-bit version of Matlab does not include a C compiler and, if you are using this version, you need to install Microsoft Visual Studio C++ to compile some of the functions included in the package.  

## Details

Development and testing has been performed using Matlab 2008a/2008b/2009a/2010a (and it is expected to work in lower versions) and Microsoft Visual Studio 2005/2008/Visual C++ 2008 Express Edition. If Microsoft Visual Studio is not available, Microsoft Visual C++ 2008 Express Edition can be obtained free of charge from the Microsoft website (see below). The following instructions describe configuring Matlab 2009b to use the correct Microsoft Visual Studio compiler. For other versions of Matlab and Microsoft Visual Studio see http://www.mathworks.com/support/compilers/previous_releases.html.

Microsoft Visual Studio 2005/2008

  1.	Install Microsoft Visual Studio 2005/2008.
  2.	Start Matlab, at the command prompt type `mex -setup`.
  3.	When prompted “Would you like mex to locate installed compilers “y/n” enter “y”.
  4.	You will be presented with a numbered list of installed compilers. Enter the number corresponding to “Microsoft Visual C++ 2008” or “Microsoft Visual C++ 2005” depending on which is installed.
  5.	You will then be asked to verify your choices, enter “y”.

Microsoft Visual C++ 2008 Express Edition

  1.	Download and install Microsoft Visual C++ 2008 Express Edition from http://www.microsoft.com/express/vc/.
  2.	Download and install the Microsoft Windows SDK from http://msdn.microsoft.com/en-us/windows/bb980924.aspx.
  3.	Place the following files in `C:\Program Files\MATLAB\2009a\bin\win64\mexopts\`

     `.\setup\64-bit \msvc90freeengmatopts.bat`

     `.\setup\64-bit \msvc90freematopts.bat`

     `.\setup\64-bit \msvc90freematopts.stp`.

  4.	Replace the following files in  `C:\Program Files\Microsoft Visual Studio 9.0\VC\bin\`

     `.\setup\64-bit\vcvars32.bat`

     `.\setup\64-bit \vcvarsx86_amd64.bat`

     `.\setup\64-bit\vcvars64.bat`

  5.	Start Matlab and enter the following environment variables at the command prompt:

     `setenv('MSSdk','C:\Program Files\Microsoft SDKs\Windows\v6.1')`

     `setenv('VS90COMNTOOLS','C:\Program Files\Microsoft Visual Studio 9.0\Common7\Tools')`

  6.	Type `mex –setup`.
  7.	When prompted “Would you like mex to locate installed compilers “y/n” enter “y”.
  8.	You will be presented with a numbered list containing the compilers located. Enter the number corresponding to “Microsoft Visual C++ 2008 Express Edition”.
  9.	You will then be asked to verify your choices, enter “y”. 
Additional information can be found at www.mathworks.com/matlabcentral/fileexchange/22689. 

For the remainder of this user guide it is assumed that the current Matlab directory is set to `.\system\` and that the paths have been initialised by entering `setpaths` at the command prompt.