uto Generated Documentation for dvr.py
***************************************

This program was written as an implementation following Citation:
Colbert, D. T.;  Miller, W. H. A Novel Discrete Variable
Representation for Quantum-Mechanical Reactive Scattering via the
S-Matrix Kohn Method. J. Chem. Phys. **1992**, 96, 1982–1991.
http://doi.org/10.1063/1.462100. Designed to take a relaxed scan of a
1-d or 2-d potential energy surface and return the eigenvalues from
this surface. It additionally has the functionality to save and plot
the wavefunctions of these surfaces.

dvr.H_array(pts=[5], coordtype=['r'], mass=[0.5], qmin=[1.0], qmax=[2.0], V=[], mweq=True)

   Generate the 2d array to be solved by some method.

   Args:

      pts (list of int): The number of points in each dimension
      coordtype (list of str): (dict values r, phi, theta)
      mass (list of float): the reduced mass for each dimension given in amu, converted to atomic units here. For angular coordinates this is a moment of inertia in units of amu * bohr^2.
      qmin (list of float): the minimum q value for each dimension
      qmax (list of float): the maximum q value for each dimension
      V (list of float): The potential energy surface values

   Returns:

   2d numpy array that can be solved for eigenvalues and functions.
   the Kinetic Energy Array (dimensionality = 2) : see Eq A6a and A6b
   of JCP 96, 1982 (1992): note constants are defined in constants
   module globally earlier. The Hamiltonian has been converted to
   atomic units, e.g. H  =   - [1/(2 am)] d^2/dx^2 + v(x)

dvr.H_array_1d(pts=5, coordtype='r', mass=0.5, qmin=1.0, qmax=2.0)

   calculates single coordinate 2d array necessary for
   multidimensional coordinate array generation

   Args:

      pts (int): The number of points
      coordtype (str): (dict values r, phi, theta)
      mass (float): the reduced mass for each dimension given in amu, converted to atomic units here. For angular coordinates this is a moment of inertia in units of amu * bohr^2.
      qmin (float): the minimum q value for each dimension
      qmax (float): the maximum q value for each dimension

   Returns:

   2d Kinetic Energy Array (dimensionality = 2) for this dimension
   alone : see Eq A6a and A6b of JCP 96, 1982 (1992): note constants
   are defined in constants module globally earlier The Hamiltonian
   has been converted to atomic units, e.g. H  =   - [1/(2 am)]
  d^2/dx^2 + v(x)

dvr.H_array_petsc(pts=[5], coordtype=['r'], mass=[0.5], qmin=[1.0], qmax=[2.0], V=[], numeig=6, printpetsc=False)

   Petsc based solver

   Args:

      pts (list of int): The number of points in each dimension
      coordtype (list of str): (dict values r, phi, theta)
      mass (list of float): the reduced mass for each dimension given in amu, converted to atomic units here. For angular coordinates this is a moment of inertia in units of amu * bohr^2.
      qmin (list of float): the minimum q value for each dimension
      qmax (list of float): the maximum q value for each dimension
      V (list of float): The potential energy surface values
      numeig (int): The number of eigenvalues to calculate
      printpetsc (bool): If true, print petsc information

   Returns: a numpy array (np.float64) of eigenvalues

dvr.constants(CODATA_year=2010)

   CODATA constants used in program and other global defintions
   including number of points and numpy datatype for reals
dvr.jacobi(A, b, N=25, x=None)

   Solves the equation Ax = b via the Jacobi iterative method.

dvr.loadeigen(eigfile='tmp.eig.h5', eigenvectoplot=1)

   load numpy arrays to plot eigenvectors and potential

dvr.mwspace(coordtype='r', rlen=1.0, mass=1.0, pts=2)

   Check massweighted spacing

dvr.openandread(filename)

   Opens a file and returns the lines. Upon UnicodeDecodeError will
   try latin1 encoding and return those lines. Encodes all lines as
   utf8 and strips linebreaks before returning

dvr.plot1dfit(x0, y0, xgrid, yfit, block=True, legend=['Points', 'Fit'], title='Fit Potential')

   1 dimensional ploting function

dvr.plot2d(x, y, z, wavenumber=False, wavenumbercutoff=10000, angular=False, norm=False, block=False, legend=True, includegrid=False, title='2d filled contour plot', save='tmp.pdf')

   Flat x,y,z as input 2d plot

dvr.plot2dgrid(x, y, z, wavenumber=False, wavenumbercutoff=10000, angular=False, norm=False, block=False, legend=True, includegrid=False, title='2d filled contour plot', save='tmp.pdf')

   2d grids in with their corresponding z, e.g. np.shape
   (x_dim_len,y_dim_len) for x, y, and z

class dvr.potential

   The Potential Energy Surface (PES) Class stores all information
   associated with a single PES.

   calcfreqminusactualfreq(c)

      minimization function for fitfundamental function

   fit1dpot()

      Analytical 1d fit. The functional form doesn't work well here
      for wags, although it does work well for torsions.

   fitfundamental()

      Fits reduced mass to desired frequencies

   printeigenvals()

      Prints first half the eigenvalues, based on the conclusions of
      Colbert and Miller for the range of valid eigenvalues

   readpotential(inp)

      A parser that reads the input potential energy surface.

      Args:
         inp: A text input file

      Returns:
         Nothing.

      Readpotential parses a textfile input and stores the relevant
      input options, along with the potential energy surface, within
      the Potential class.

         ! or # at the begining of a line will comment out a line,

      causing parser to ignore the line entirely | minimum input |
      type | mass | units | q1, q2, ... Energy [PES, ordered by qn
      changing first, then q(n-1), q1 changes the slowest] | Input
      keywords | types:  angular_2pi , radial , angular_pi (1 per
      dimension of potential on a single line) | mass =  float (1 per
      dimension of potential) : reduced mass (or moment of intertia)
     to use | bohr: use bohr for radial coordinates | angstrom: use
      angstrom for radial coordinates | plotit integer [number of
      eigenvalues to print] : plot the potential into pdfs | preplot
      integer [number of wavenumbers desired for potential] (repeated
      per number of plots desired): interactive feature to plot before
      solving potential | minpos  =  float (1 per dimension of
      potential) : position of minimum for reduced mass fit | harmonic
      =   float (1 per dimension of potential) : harmonic frequency to
      fit reduced mass to | emin  =  float : subtracts this value from
      the entire potential | printderiv :prints the derivitives |
      petsc integer [number of eigenvalues to solve for]: use PETSC
      rather than mkl for solution, should be used with MPI | Keywords
      still under development | fiteigval float (repeat per number of
      eigenvals to fit to) :eigenvalue desired to fit to | fiteignum
      integer (repeat per number of eigenvals to fit to) : eigenvalue
      solution number for fitting | All other lines should have | rest
      of lines should just have potential

   solve()

      Spline fit and solve the potential energy surface. Currently
      implemented for 1d and 2d.

   spline1dpot()

      1d cubic spline and solve.

   xlsx()

      Writes potential into a xlsx file 'tmp.xlsx' in directory

dvr.return1dsplinemin(x, y)

   Returns the minimum from a spline function

dvr.return2dspline(c, spline, dx, dy)

   Returns value of 2d spline, for requested derivitive

dvr.return2dsplinetotder(c, spline, dx, dy)

   Returns value of 2d spline, for sum of dx = 1 and dy=1. Ignores dx
   dy args (because of scipy.minimize behavior for jacobian