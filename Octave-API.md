## Information for Developers

The VIBes client API for Octave comprises the following parts. A big advantages from the chosen architecture is that communication with the VIBes viewer is handled by the already existing C++ API.

````
  ,--------.  Octave API  ,----------.  VIBes  C++  ,--------------.
  | Octave | ------------ | oct-file | ------------ | VIBes viewer |
  `--------´              `----------´  client API  `--------------´
      |
      |                   ,----------.
      `------------------ | m- files |
      Octave interpreter  `----------´
````

1. Public m-files in the `+vibes` package folder
    * The user calls the functions from this namespace,
      e. g., `vibes.beginDrawing`
    * The function files contain documentation in
      [TexInfo](http://www.gnu.org/software/texinfo/manual/texinfo/) format,
      e. g., use `help vibes.beginDrawing` to read it
    * Checks for the correct number or function arguments
    * [Unit tests](https://www.gnu.org/software/octave/doc/interpreter/Test-Functions.html),
      which are executed as part of the Travis build,
      or by the user, e. g., `test +vibes/beginDrawing`
    * Handling of interval data types from the
      [Octave-Forge interval package](http://octave.sourceforge.net/interval/)
      or from the [INTLAB toolbox](http://www.ti3.tu-harburg.de/rump/intlab/),
      e. g., use `vibes.drawBox (infsup ("[-1, 1]"), infsup ("[-1, 1]"))`
      to draw a square box with *x*,*y* ∈ [-1, 1]
    * The public m-files call the internal `__vibes__` function
2. Private oct-file function `__vibes__`
    * An [oct-file](https://www.gnu.org/software/octave/doc/interpreter/Oct_002dFiles.html)
      is highly efficient, because it is a dynamically loadable object,
      which communicates with Octave directly
    * Input argument checking and error handling
    * Conversion from Octave data types into C++ data types
    * The internal functions in the oct-file call the bundled C++ client API
3. Bundled VIBes client API for C++
    * Conversion from C++ data types into JSON
    * Communication with the VIBes viewer application

Above components are combined in standard [Octave package format](https://www.gnu.org/software/octave/doc/interpreter/Packages.html), such that they can be installed with the `pkg` function inside Octave, which automatically handles compilation of the oct-file and adds the package functions to the path.

Although the VIBes client API for Octave will not run in MATLAB, compatibility with the VIBes client API for MATLAB is intended. It shall be possible that MATLAB applications, which use VIBes, can also run in Octave.