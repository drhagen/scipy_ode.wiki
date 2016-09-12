This is a design draft for an ordinary differential equation solver implemented as a class. Each specific solver should be a subclass of `OdeSolver` and this page specifies what interface and features each specific solver should have.

Constructor
-----------

```Python
def __init__(fun, t0, y0, t_crit, store='none', **options):
    """
    Parameters
    ----------
    fun : callable
        Right hand side of the ODE system.
    t0 : float
        Initial time.
    y0 : array_like
        Initial state.
    t_crit : float
        Boundary time --- the integration won't continue beyond it. It also
        determines the direction of the integration.
    store : {'none', 'state', 'spline'}
        What to store in the object during the integration:

          * 'none': don't store anything.
          * 'state': store times and corresponding state vectors.
          * 'spline': store everything required to compute a continuous
             solution including state vectors.

        Default is 'none'.
    **options
        Other options specific to a solver.
    """
```

`t_crit` might be replaced by `direction` which specifies the direction of integration. If there are no reasons to have `t_crit` except setting the direction I can see that `direction` will be more natural.


Single integration step
-----------------------
```Python
def step(self, max_step=np.inf, events=None):
    """Make a single integration step.

    The step size is determined by ODE solver internally.

    Parameters
    ----------
    max_step : float
        Maximum allowed step size.
    events : list of callable
        Events. Specification is the same as was in `solve_ivp` except that
        `terminal` attribute is not handled.

    Returns
    -------
    t : float
        New time.
    y : ndarray
        New state.
    t_prev : float
        Previous time.
    spline : callable
        Continuous solution defined over [t_prev, t].
    t_events : ndarray
        Elements correspond to events from `events`. Each element is either
        time when an event occured or ``np.nan`` if an event didn't occur
        during [t_prev, t].
    """
```
`t_prev` is returned to make it convenient to evaluate `spline` also I suspect that in multi-step methods `t_prev` might be not the last time reached by the solver. Perhaps it can be a better way.


Integration over interval
-------------------------

```Python
def integrate(self, t, events=None):
    """Integrate over an interval.

    The integration starts from the current time.

    Parameters
    ----------
    t : float or array_like with shape (n_points,)
        If float, it determines the end point of the integration. 
        If array_like, the last element determines the end point of the
        integration, but the solution will be computed for all other values
        in `t` as well. Values of `t` must be sorted and located relative to
        the current time according to the integration direction.
    events : list of callable or None, optional
        Events. Specification is the same as was in `solve_ivp`.
    
    Returns
    -------
    t : float or ndarray
        Same values of `t` passed to the method. But if a termination event
        occured it will contain only values before this event.
    y : ndarray, shape (n,) or (n, n_points)
        Solution at `t`.
    t_events : list of ndarray or None
        Specification is the same as was in `solve_ivp.`
    """
    pass
```

Continuous solution
-------------------
```Python
def spline(self, t):
    """Compute solution at any point.
        
    This function can be called only if ``store='spline'`` was passed to
    the constructor.

    Parameters
    ----------
    t : array_like
        Times of interest.

    Returns
    -------
    y : ndarray, shape (n, n_points)
        Solution at `t`. For values of `t` outside of the already covered
        interval it will be filled by ``np.nan``.
    """
    pass
```

Class attributes
----------------
```Python
"""
Attributes
----------
t_current : float
    Current time.
y_current : ndarray, shape (n,)
    Current state.
t : ndarray, shape (n_points) or None
    Stored values of time. If ``store='none'`` was passed to the 
    constructor it will be None.
y : ndarray, shape (n, n_points) or None
    Stored states corresponding to `t`. If ``store='none'`` was passed to
    the constructor it will be None.
"""
```