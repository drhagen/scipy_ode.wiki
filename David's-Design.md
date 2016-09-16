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

## Step returns spline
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
    """

    def step():
        """Advance the solver by a single step

        Returns
        -------
        A spline (or similar callable ``(t) -> y``) which provides the 
        solution to the system between the last point and the current point.
        """
```

## Dense output upon request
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
    direction : [1, -1]
        The direction of integration, that is, whether ``t`` increases or decreases
        from ``t0``.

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

    def step(t_crit=None):
        """Advance the solver by a single step

        Parameters
        ----------
        t_crit : float, optional
            If supplied, the solver should not advance past ``t_crit`` 
            in this step. This can be used in case of a known singularity
            or point at which parameters to the right-hand side function
            need to be changed before continuing integration.

        Raises an exception to indicate integration failure.
        """

    def solution():
        """Return an object representing the solution for the current step"""
```