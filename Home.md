This is the documentation for "nbody_kerr.py", otherwise known as the Orbit Integrator for Numerical Kerr Solutions (OINKS).

Here I run through a simple use case and a brief overview of my methods.

## Prerequisites
OINKS relies on the following non-default packages and programs:
* NumPy
* MatPlotLib
* AstroPy
* FFmpeg

The first two are standard in any scientific Python installation, while the AstroPy is readily gotten with a `pip install 'astropy'`

FFmpeg is a command-line tool which can be downloaded at [https://www.ffmpeg.org/](https://www.ffmpeg.org/)

Additionally, OINKS requires the external files (included here in the oinks directory) numpy128.py and ThesisTools.py.

## oinks.OrbitalSystem
For the sake of this documentation, I assume the following preamble for any Python code:

    import nbody_kerr as oinks
    import numpy as np
    import matplotlib.pyplot as plt
    from astropy.io import fits
    import ThesisTools as tt

There is only one object in OINKS, oinks.OrbitalSystem, which sets up some initial conditions, and then includes methods for updating the state vector, writing the output to disk, and plotting the result.

### Initializing
The parameters for initializing oinks.OrbitalSystem are

* **Nparticles**, _int_: The number of particles in this integration.  This argument is optional only if `init_state` is specified below.
* **M**, _float_: The mass of the central body, currently unitless.  _Default: 1_
* **a**: The spin of the central body.  Can be a constant between 0 and 1 (non-inclusive) or a function of time. _Default: 0_
* **dt**, _float_: The time step to be used in the integration _Default: 0.01_
* **interaction**, _string_:  The particle-particle interaction.  Can be None, ClassicalNBody.  GRNBody is in progress.  _Default: ClassicalNBody_
* **collisions**, _bool_: Should the particles collide?  Can be True or False.  If the interaction is None, it's an elastic collision, otherwise inelastic.
* **masses**, _arr_: A numpy array of shape (Nparticles) giving the mass for each particle.  If not specified, each particle is given a mass of 0.001.  Currently particle mass is not scaled whatsoever to central body mass.
* **init_state**, _arr_:  A numpy array of shape (Nparticles,2,2) giving the phase space for each particle.  The array looks like this:  `[[[x1,y1],[vx1,vy1]],[[x2,y2],[vx2,vy2]]]`.  If this is specified, Nparticles is inferred from its length.  If this is not specified, the particles are given a random location and velocity according to the process given below.
* **save_dir**, _string_: Where should the data be saved?  _Default: current directory_

### Output
For outputting integration data and plots, oinks.OrbitalSystem creates a few directories.  In the location specified in the `save_dir` parameter, it creates a directory `nbody_<particle_number>_<iteration>` where `<particle_number>` is the initially specified number of particles and `<iteration>` is an integer determined from how many other folders already exist with the name `nbody_<particle_number>`.

In this directory the code creates a directory called "data" into which all the data is stored.

**Data output**

Data is written to disk at every thousandth timestep, a number I arrived at as what my dinky laptop was able to handle at a time.  The output file is named by the last timestep outputted.  (By way of a non-lethal indexing error in the naming code, the last output file is always named one _less_ than the last timestep.  I don't really care enough to fix it.)


The output format is FITS, a decision which I think I should defend.  There are a few main reasons I decided to go with FITS:

1. It has a built-in structure for metadata.  This is super helpful for storing constants of the integration in the output file for later referencing.
2. There is a pre-built infrastructure in AstroPy for reading and writing FITS which works seamlessly with NumPy arrays.  AstroPy's FITS I/O is really robust and easy to use.
3. I have a lot of experience with FITS from astronomical data analysis.

So, I could have just gone with CSV output, which NumPy does nicely already, but then how do I store the metadata?  In a header to the CSV?  Alright, but then I need to write extra code to handle that, and reading it in isn't as seamless.  Or, I could do it as an external file, but that seems like an awful waste when I can just plop it into a primary header, and be sure that the metadata is always attached to the data.

**Plot Output**

OINKS currently only outputs plots of position space for each time step, and then combines these to make a movie.  Alongside the `data` directory, a directory called `movie` is made.  Within this is a directory called `frames` where the individual frames are stored in PNG format.  These are then combined into an MP4 movie which is saved in `movie`.

### Small Example

Here's how to do an integration of 1000 particles around a static central body with random initial conditions for 2000 timesteps and then make a movie of the output.

    sim1 = oinks.OrbitalSystem(1000, M = 1)
    sim1.TimeEvolve(2000, comments = "This is an example")
    sim1.movie()

Now, let's compare the output of `sim1` to an integration of the same initial conditions, but where we turn off the particle-particle interactions:

    sim1_init_state = sim1.init_state
    sim2 = oinks.OrbitalSystem(M = 1, init_state = sim1_init_state, interaction = None)
    sim2.TimeEvolve(2000, comments = "This is a second example")
    sim2.movie()
