Currently, the merged K and P in an iteration are defined in terms of the existing (i.e. at the time of the iteration) values as:

> K<sub>i</sub> = w<sub>i</sub> * k<sub>i</sub> + w<sub>i+1</sub> * k<sub>i+1</sub>
>
> P<sub>i</sub> = P<sub>i</sub> + P<sub>i+1</sub>

where the normalized (i.e. w<sub>i</sub> + w<sub>i+1</sub> = 1) weights are defined in terms of the existing weights as:
w<sub>i</sub>  = &omega;<sub>i</sub> / (&omega;<sub>i</sub> + &omega;<sub>i+1</sub>) and w<sub>i+1</sub>  = &omega;<sub>i+1</sub> / (&omega;<sub>i</sub> + &omega;<sub>i+1</sub>)

We choose the _g_-points involved in the winning trial as before.

Define a modified merged K’ as:

> K’<sub>i</sub> = (w<sub>i</sub>+&Delta;w) * k<sub>i</sub> + (w<sub>i+1</sub>-&Delta;w) * k<sub>i+1</sub>

where &Delta;w is set as a fraction x of the larger weight w<sub>i</sub>:

> &Delta;w = x * w<sub>i</sub>

Write &Delta;w = n * x<sub>0</sub> * w<sub>i</sub> (The Planck merger is unchanged from above.)

Call the winning trial K<sub>0</sub>, which has corresponding cost function CF<sub>0</sub>. (We now drop the subscript i denoting the trial.) If CF<sub>0</sub> represents a non-trivial (to be defined) increase in the overall CF, we evaluate two variations on the winning trial K<sub>0</sub> (corresponding cost function CF<sub>0</sub>) :  K<sub>-1</sub> and K<sub>1</sub>, where K<sub>n</sub>, &Delta;w = n * x<sub>0</sub> * w<sub>i</sub>.

Let’s choose x<sub>i</sub> = 0.05 for our first attempts at this.

We end up with three pairs of points:  (n=-1, CF-1), (n=0, CF<sub>0</sub>), (n=1, CF<sub>1</sub>).

Label these (x<sub>1</sub>, y<sub>1</sub>),(x<sub>2</sub>, y<sub>2</sub>), and (x<sub>3</sub>, y<sub>3</sub>).

The minimum of the parabola through those points is 
xmin = [x<sub>3</sub><sup>2</sup> * (y<sub>2</sub>-y<sub>1</sub>) + x<sub>2</sub><sup>2</sup> * (y<sub>1</sub>-y<sub>3</sub>) + x<sub>1</sub><sup>2</sup> * (y<sub>3</sub>-y<sub>2</sub>)] / {2 * [x<sub>3</sub> * (y<sub>2</sub>-y<sub>1</sub>) + x<sub>2</sub> * (y<sub>1</sub>-y<sub>3</sub>) + x<sub>1</sub> * (y<sub>3</sub>-y<sub>2</sub>)]}

Compute n<sub>min</sub> = x<sub>min</sub> /0.05. (This may need some experimentation.) 

1. If n<sub>min</sub> is outside of the range +-1, then the final winning trial will use the K that yields the lowest of the three CFs above. 
2. If n is in the range +-1, then run a variation with n<sub>min</sub> = x<sub>min</sub> / 0.05. 
3. If the resulting change in CF (between the CF for x<sub>min</sub> and the CF before this iteration) is negative or a trivial positive, then terminate and the final result of this trial will use n<sub>min</sub>.
4. If the resulting CF is greater than the other three, then the final winning trial will use the K that yields the lowest of the three CFs above. 

Check some sort of convergence criterion (tbd).

Choose the three points with lowest three CFs out of the four candidate points.

Repeat the steps below...


