Currently, the merged K and P in an iteration are defined in terms of the existing (i.e. at the time of the iteration) values as:

> _K<sub>i</sub> = w<sub>i</sub> * k<sub>i</sub> + w<sub>i+1</sub> * k<sub>i+1</sub>_
>
> _P<sub>i</sub> = P<sub>i</sub> + P<sub>i+1</sub>_

where the normalized (i.e. _w<sub>i</sub> + w<sub>i+1</sub> = 1_) weights are defined in terms of the existing weights as:
_w<sub>i</sub>  = &omega;<sub>i</sub> / (&omega;<sub>i</sub> + &omega;<sub>i+1</sub>)_ and _w<sub>i+1</sub>  = &omega;<sub>i+1</sub> / (&omega;<sub>i</sub> + &omega;<sub>i+1</sub>)_

We choose the _g_-points involved in the winning trial as before.

Define a modified merged _K’_ as:

> _K’<sub>i</sub> = (w<sub>i</sub>+&Delta;w) * k<sub>i</sub> + (w<sub>i+1</sub>-&Delta;w) * k<sub>i+1</sub>_

where _&Delta;w_ is set as a fraction _x_ of the larger weight _w<sub>i</sub>_:

> _&Delta;w = x * w<sub>i</sub>_

Write _&Delta;w = n * x<sub>0</sub> * w<sub>i</sub>_ (The Planck merger is unchanged from above.)

Call the winning trial _K<sub>0</sub>_, which has corresponding cost function _CF<sub>0</sub>_. (We now drop the subscript _i_ denoting the trial.) If _CF<sub>0</sub>_ represents a non-trivial (to be defined) increase in the overall _CF_, we evaluate two variations on the winning trial _K<sub>0</sub>_ (corresponding cost function _CF<sub>0</sub>_) :  _K<sub>-1</sub>_ and _K<sub>1</sub>_, where _K<sub>n</sub>_, _&Delta;w = n * x<sub>0</sub> * w<sub>i</sub>_.

Let’s choose _x<sub>i</sub> = 0.05_ for our first attempts at this.

We end up with three pairs of points:  _(n=-1, CF-1)_, _(n=0, CF<sub>0</sub>)_, _(n=1, CF<sub>1</sub>)_.

Label these _(x<sub>1</sub>, y<sub>1</sub>)_, _(x<sub>2</sub>, y<sub>2</sub>)_, and _(x<sub>3</sub>, y<sub>3</sub>)_.

The minimum of the parabola through those points is 
_x<sub>min</sub> = [x<sub>3</sub><sup>2</sup> * (y<sub>2</sub>-y<sub>1</sub>) + x<sub>2</sub><sup>2</sup> * (y<sub>1</sub>-y<sub>3</sub>) + x<sub>1</sub><sup>2</sup> * (y<sub>3</sub>-y<sub>2</sub>)] / {2 * [x<sub>3</sub> * (y<sub>2</sub>-y<sub>1</sub>) + x<sub>2</sub> * (y<sub>1</sub>-y<sub>3</sub>) + x<sub>1</sub> * (y<sub>3</sub>-y<sub>2</sub>)]}_

Compute _n<sub>min</sub> = x<sub>min</sub> / 0.05_. (This may need some experimentation.) 

1. If _n<sub>min</sub>_ is outside of the range +-1, then the final winning trial will use the K that yields the lowest of the three CFs above. 
2. If n is in the range +-1, then run a variation with _n<sub>min</sub> = x<sub>min</sub> / 0.05_. 
3. If the resulting change in CF (between the CF for _x<sub>min</sub>_ and the CF before this iteration) is negative or a trivial positive, then terminate and the final result of this trial will use _n<sub>min</sub>_.
4. If the resulting CF is greater than the other three, then the final winning trial will use the K that yields the lowest of the three CFs above. 

Check some sort of convergence criterion (TBD).

Choose the three points with lowest three CFs out of the four candidate points.

Repeat the steps below...


