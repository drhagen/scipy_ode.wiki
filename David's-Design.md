This design is broken into two interfaces. The first interface is the convenience functions. They take a function, an initial condition, and some desired times and return the solution at those times, like most ODE integration functions in other libraries. The second interface is a more flexible but more complicated object-oriented interface. This interface allows users with more complicated needs to control the ODE solving process in more detail. Also by following this interface, new solvers can be easily added and used by the integration functions.

# Convenience functions

Here are three convenience functions that have been requested. Not all of these need to be built in, but they represent the kind of integration that users often do.

```Python
def solve_ivp_complete(fun, y0, t0, tF, method=RungaKutta45, events=None, **options):
    """Solve an ODE system between two points returning the complete solution

    Parameters
    ----------
    fun : callable
        Right-hand side of the system. The calling signature is ``fun(t, y)``.
        Here ``t`` is a scalar, and ``y`` is ndarray with shape (n,). It
        must return an array_like with shape (n,).
    y0 : array_like, shape (n,)
        Initial value of ``y``
    t0 : float
        The initial value of ``t``
    tF : float
        The value of ``t`` at which to stop integration
    method : subclass of ``OdeSolver``, optional
        The solver to use to integrate the system.
    events : callable, list of callables, or None, optional
        Events to track.  If None (default), events won't be tracked. The signature
        is ``event(t,y)``. Additionally each event function might have attributes:
            * terminal: bool
            * direction: float
    options
        Additional keyword options passed to the solver. 

    Returns
    -------
    ``CompleteOdeSolution`` object with the following fields defined:
    __call__ : callable, (t) -> y
        Returns the values of the solution at the times given by ``t``. If ``t`` is a
        scalar, then ``y`` is a vector of shape (n,). If ``t`` is a vector of shape
        (nt,), then ``y`` is a matrix of shape (nt,n). All values in ``t`` must be between
        ``t0`` and ``tF``.
    n : int
        Size of system
    t0, tF : float
        Initial and final time. The final time is the time at which the solver actually
        stopped, whether the final time provided or the time at which a terminal
        event was encountered.
    t_events : array or list of arrays
        If events was callable, this is an array providing the times at which
        the event was detected.
        If events was a list of callables, this is a list of the same length
        where each element is the times at the which the corresponding event
        was detected.
        If events was None, this is None.
    """
```

```Python
def solve_ivp_discrete(fun, y0, t0, ts, method=RungaKutta45, **options):
    """Solve an ODE system returning the solution at particular points

    Parameters
    ----------
    fun : callable
        Right-hand side of the system. The calling signature is ``fun(t, y)``.
        Here ``t`` is a scalar, and ``y`` is ndarray with shape (n,). It
        must return an array_like with shape (n,).
    y0 : array_like, shape (n,)
        Initial value of ``y``
    t0 : float
        The initial value of ``t``
    ts : array_like, shape (nt,)
        The values of ``t`` at which to obtain the solution
    method : subclass of ``OdeSolver``, optional
        The solver to use to integrate the system.
    options
        Additional keyword options passed to the solver. 

    Returns
    -------
    An ndarray shape (nt,n) that is the value of the 
    solution at each requested time point.
    """
```

```Python
def solve_ivp_lazy(fun, y0, t0, t_crit=float('inf'), method=RungaKutta45, **options):
    """Create an object that can lazily compute the solution to an ODE
    system at any point.

    Parameters
    ----------
    fun : callable
        Right-hand side of the system. The calling signature is ``fun(t, y)``.
        Here ``t`` is a scalar, and ``y`` is ndarray with shape (n,). It
        must return an array_like with shape (n,).
    y0 : array_like, shape (n,)
        Initial value of ``y``
    t0 : float
        The initial value of ``t``
    t_crit : float, optional
        The boundary value at which ``fun`` is no longer valid
    method : subclass of ``OdeSolver``, optional
        The solver to use to integrate the system.
    options
        Additional keyword options passed to the solver. 

    Returns
    -------
    A callable with signature ``(t) -> y``. The return value is the solution
    at the requested times. The object internally extends the solution to reach
    any requested time.
    
    """
```

# Solver interface

There are several competing designs for the underlying solver interface. 

## Step returns interpolator
```Python
class OdeSolver:
    """
    Parameters
    ----------
    fun : callable
        Right-hand side of the system. The calling signature is ``fun(t, y)``.
        Here ``t`` is a scalar, and ``y`` is ndarray with shape (n,). It
        must return an array_like with shape (n,).
    y0 : array_like, shape (n,)
        Initial value of ``y``
    t0 : float
        The initial value of ``t``
    t_crit : float
        The boundary value at which ``fun`` is no longer valid

    Attributes
    ----------
    t : float
        The current time of the solver
    y : float
        The current state of the solver
    t_last : float
        The beginning of the current step
    y_last : float
        The value at the beginning of the current step
    """

    def step():
        """Advance the solver by a single step

        Returns
        -------
        A spline (or similar callable ``(t) -> y``) which provides the 
        solution to the system between the last point and the current point.


        Raises an exception to indicate integration failure.
        """
```

## Interpolator from last step upon request
```Python
class OdeSolver:
    """
    Parameters
    ----------
    fun : callable
        Right-hand side of the system. The calling signature is ``fun(t, y)``.
        Here ``t`` is a scalar, and ``y`` is ndarray with shape (n,). It
        must return an array_like with shape (n,).
    y0 : array_like, shape (n,)
        Initial value of ``y``
    t0 : float
        The initial value of ``t``
    t_crit : float
        The boundary value at which ``fun`` is no longer valid

    Attributes
    ----------
    t : float
        The current time of the solver
    y : float
        The current state of the solver
    t_last : float
        The beginning of the current step
    y_last : float
        The value at the beginning of the current step
    """

    def step():
        """Advance the solver by a single step

        Raises an exception to indicate integration failure.
        """

    def interpolator():
        """Dense solution for last step

        Returns
        -------
        A spline (or similar callable ``(t) -> y``) which provides the 
        solution to the system between the last point and the current point.
        """
```

## States record how much past state they need
```Python
class OdeSolver:
    """
    Parameters
    ----------
    fun : callable
        Right-hand side of the system. The calling signature is ``fun(t, y)``.
        Here ``t`` is a scalar, and ``y`` is ndarray with shape (n,). It
        must return an array_like with shape (n,).
    y0 : array_like, shape (n,)
        Initial value of ``y``
    t0 : float
        The initial value of ``t``
    t_crit : float
        The boundary value at which ``fun`` is no longer valid

    Attributes
    ----------
    t : float
        The current time of the solver
    y : float
        The current state of the solver
    state : OdeState
        An object with at least the following attributes, plus whatever
        other state is needed for interpolation for this solver:
        t : float
        y : float
        n : integer
            The number of past states required to interpolate between this
            time and the previous time.
    """

    def step():
        """Advance the solver by a single step

        Raises an exception to indicate integration failure.
        """

    def interpolator(states):
        """Dense solution within the supplied states

        Parameters
        ----------
        states: a list of states obtained from contiguous steps

        Returns
        -------
        A spline (or similar callable ``(t) -> y``) which provides the 
        solution to the system between the last point and the earliest point
        for which there are enough states to satisfy ``n`` of that state.
        """
```

# Dense output objects

The solvers generally take steps that are not related to the points where the user wishes to evaluate the function. Although it may be possible to use `t_crit` to arrange to have the solver stop at a point of interest to the user, this is likely to be an inefficient way to evaluate the solution at many points. Solvers therefore make available dense output objects that allow evaluation of the solution at arbitrary points within a step. Here is a proposed interface for these objects:

```Python

class DenseOutputStep:
    """Solution object within a single step

    This is a callable object that allows evaluation of the solution
    of a differential equation at any point within an interval. It
    also allows evaluation outside the interval, but since it is
    generally a high-order polynomial, this extrapolation may behave
    rather wildly.

    This particular class is an abstract base class intended to
    specify the interface of such objects. The interface as a callable
    is intended to match, insofar as possible, that of the functions
    in `scipy.interpolate`.

    Attributes
    ----------
    t_min : float
        Minimum `t` value where this represents the solution
    t_max : float
        Minimum `t` value where this represents the solution
    tol : float
        Local error estimate with which the solution was created
    shape : tuple of integers
        Shape of the solution at a single point
    """

    def __call__(self, t):
        """Evaluate the solution

        Parameters
        ----------
        t : float or array of floats
            Values at which to evaluate the solution

        Returns
        -------
        solution : array of floats
            Solution values. If the input array `t` has shape
            `t_shape`, then the output will have shape
            `t_shape + self.shape`.
        """

    def derivative(self, t, der):
        """Evaluate a derivative of the solution

        Parameters
        ----------
        t : float or array of floats
            Values at which to evaluate the solution
        der : integer
            Derivative to compute; 0 means the function itself

        Returns
        -------
        solution : array of floats
            Solution derivative values. If the input array `t` 
            has shape `t_shape`, then the output will have shape
            `t_shape + self.shape`.
        """

    def derivatives(self, t, der):
        """Evaluate many derivatives of the solution

        This may be more efficient or more convenient than repeatedly
        calling the derivative method.

        Parameters
        ----------
        t : float or array of floats
            Values at which to evaluate the solution
        der : integer
            Highest derivative to compute

        Returns
        -------
        solution : array of floats
            Solution derivative values. If the input array `t` 
            has shape `t_shape`, then the output will have shape
            `der + 1 + t_shape + self.shape`.
        """
```

There is also a need for a container object holding many of the above objects and providing an interface that lets them be treated as a single callable function object. Here is a proposed interface for them:

```Python
class OdeSolution:
    """Callable object representing the solution to an ODE

    This is a callable object that allows evaluation of the solution
    of a differential equation at any point (possibly restricted to 
    an interval). 

    Attributes
    ----------
    tol : float
        Local error estimate with which the solution was created
    shape : tuple of integers
        Shape of the solution at a single point
    """

    @property
    def ts(self):
        """Sorted array of step endpoints"""

    def __call__(self, t):
        """Evaluate the solution

        Parameters
        ----------
        t : float or array of floats
            Values at which to evaluate the solution

        Returns
        -------
        solution : array of floats
            Solution values. If the input array `t` has shape
            `t_shape`, then the output will have shape
            `t_shape + self.shape`.
        """

    def derivative(self, t, der):
        """Evaluate a derivative of the solution

        Parameters
        ----------
        t : float or array of floats
            Values at which to evaluate the solution
        der : integer
            Derivative to compute; 0 means the function itself

        Returns
        -------
        solution : array of floats
            Solution derivative values. If the input array `t` 
            has shape `t_shape`, then the output will have shape
            `t_shape + self.shape`.
        """

    def derivatives(self, t, der):
        """Evaluate many derivatives of the solution

        This may be more efficient or more convenient than repeatedly
        calling the derivative method.

        Parameters
        ----------
        t : float or array of floats
            Values at which to evaluate the solution
        der : integer
            Highest derivative to compute

        Returns
        -------
        solution : array of floats
            Solution derivative values. If the input array `t` 
            has shape `t_shape`, then the output will have shape
            `der + 1 + t_shape + self.shape`.
        """
```

If `OdeSolution` objects are to be constructed all at once, on a fixed interval, then they should raise ValueError when evaluated outside it. In this case the array `ts` can be constructed once and for all and `ts` need not be a property (though the array should not be changed). If they are constructed lazily, then they contain two Solver objects (going up and down in `t`) and evaluation functions may trigger stepping one or both Solver objects. Calling evaluation with `inf` or `-inf` should result in `NaN`.  