Jon Snow Autodrive Tests

2016-04-02

Speed, Requested distance, Measured distance
(measured to nearest quarter-inch)
<pre>
0.95, 100, 75.00
0.90, 100, 73.25
0.85, 100, 48.75
0.85, 100, 48.50
0.80, 100, 50.00
0.80, 100, 49.00
0.75, 100, 48.25
0.75, 100, 48.00
0.70, 100, 48.00
0.70, 100, 48.00
0.65, 100, 48.00
0.65, 100, 48.00
0.60, 100, 48.00
0.60, 100, 47.75
0.55, 100, 48.50
0.55, 100, 48.00
0.50, 100, 47.50
0.50, 100, 47.50
0.45, 100, 47.75
0.45, 100, 47.75 (despite reducing the Speed value, robot continues to go pretty fast - what's going on?)
0.40, 100, 47.50
0.40, 100, 47.25
0.35, 100, 48.00
0.35, 100, 48.00 (switch to new battery, this one is now reading below 12.00V)
0.95, 100, 75.00 (so the code changes are doing *something*)
0.95, 100, 74.00
0.85, 100, 72.00
0.85, 100, 71.50
0.80, 100, 70.00
0.80, 100, 70.50
0.75, 100, 69.25
0.75, 100, 69.00
0.70, 100, 69.00 (now robot seems to be moving slower with lower speed parameter)
0.70, 100, 69.00
0.65, 100, 66.50 (skipped a trial where the robot hesitated)
0.65, 100, 66.50
0.60, 100, 64.50
0.60, 100, 65.00 (robot is now moving very slowly)
0.55, 100, 64.00 (lost the robot communication after this trial)
0.55, 100, 50.00 (now robot is back to being speedy - and another emergency stop condition)
0.55, 100, 64.50 (after re-deploy, robot is barely creeping)
0.55, 100, 64.00
0.55, 100, 64.00
0.50, 100, 00.00 (no movement)
</pre>