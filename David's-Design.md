This design is broken into two interfaces. The first interface is the user-facing integration functions. They take a function, an initial condition, and some desired times and return the solution at those times, like most ODE integration functions in other libraries. The second interface is developer-facing object-oriented interface. By following this interface, new integration functions can be written on top of the existing solvers. Also by following this interface, new solvers can be easily added and used by the integration functions.

# Convenience functions

```
def solve_ivp_complete(fun, y0, t0, tF, method=RungaKutta45, events-None, **options):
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
    tF : float
        The value of ``t`` at which to stop integration
    method : subclass of ``OdeSolver``, optional
        The class of solver to use to integrate the system.
    events : callable, list of callables or None, optional
        Events to track.  If None (default), events won't be tracked. Additionally 
        each event function might have attributes:
            * terminal: bool
            * direction: float
    options
        Additional keyword options passed to the solver. 

    Returns
    -------
    ``OdeSolution`` object with the following fields defined:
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