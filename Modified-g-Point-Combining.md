Currently, the merged K and P in an iteration are defined in terms of the existing (i.e. at the time of the iteration) values as:
Ki = wi * ki + wi+1 * ki+1
Pi = Pi + Pi+1
where the normalized (i.e. wi + wi+1 =1) weights are defined in terms of the existing weights as:
wi  = i / (i + i+1) and wi+1  = i+1 / (i + i+1)

We choose the g-points involved in the winning trial as before.

Define a modified merged K’ as
K’i = (wi+w) * ki + (wi+1-w) * ki+1
where w is set as a fraction x of the larger weight wi :
w = x * wi
Write w = n * x0 * wi.
(The Planck merger is unchanged from above.)

Call the winning trial K0, which has corresponding cost function CF0. (We now drop the subscript i denoting the trial.) If CF0 represents a non-trivial (to be defined) increase in the overall CF, we evaluate two variations on the winning trial K0 (corresponding cost function CF0) :  K-1 and K1, where Kn, w = n * x0 * wi.
Let’s choose x0 = 0.05 for our first attempts at this.

We end up with three pairs of points:  (n=-1,CF-1), (n=0,CF0), (n=1,CF1).
----------------
Label these (x1,y1),(x2,y2), (x3,y3).

The minimum of the parabola through those points is 
xmin = [x32 * (y2-y1) + x22 * (y1-y3) + x12 * (y3-y2)] / {2 * [x3*(y2-y1) + x2*(y1-y3) + x1*(y3-y2)]}

Compute nmin = xmin /0.05. 
(This may need some experimentation.) If nmin is outside of the range +-1, then the final winning trial will use the K that yields the lowest of the three CFs above. 
If n is in the range +-1, then run a variation with nmin= xmin /0.05. 
If the resulting change in CF (between the CF for xmin and the CF before this iteration) is negative or a trivial positive, then terminate and the final result of this trial will use nmin.
If the resulting CF is greater than the other three, then the final winning trial will use the K that yields the lowest of the three CFs above. 
Check some sort of convergence criterion (tbd).
Choose the three points with lowest three CFs out of the four candidate points.
Repeat  the steps below -------


