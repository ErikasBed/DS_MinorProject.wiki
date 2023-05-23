# Manual Tuning
There are a few different ways to approach manually tuning a PID controller, but a popular one appears to be the following:
1. Start with Kp, Ki, and Kd at 0.
1. Increase Kp until steady-state error is very low.
1. Increase Ki until steady-state error is removed entirely.
1. Increase Kd until oscillations are removed.
This method above works well for many systems but many people have better luck with other methods.  
Manning PID controllers manually require a little bit of experience, but this knowledge is rudimentary to learn.

 This is a table from the Wikipedia article on PID controllers that characterize how an increase in each term affects the system to get you started.
Finding reasonable starting values for Kp
Finding a good value for Kp to begin with can be very helpful.  To do this you must know the maximum output of your system and the units that you are using to measure your system.  
# Effect of each term on the controller's performance

<html>
<body>
<!--StartFragment--><div data-slate-void="true" data-key="4fa615be048a433fb6fec63b71f616e9"><div><div class="css-175oi2r r-1ro0kt6 r-16y2uox r-1wbh5a2"><div class="view_SggA- flex_jZskO blockWrapper_y0Ubs"><div data-rnwr1490-1777fci="true" data-rnwr700-1777fci="true" class="css-175oi2r r-1ro0kt6 r-16y2uox r-1wbh5a2 r-18u37iz r-1777fci"><div class="css-175oi2r r-1ro0kt6 r-16y2uox r-1wbh5a2"><div class="css-175oi2r"><div class="css-175oi2r"><div data-key="4fa615be048a433fb6fec63b71f616e9" class="r-1oszu61 r-1xc7w19 r-1phboty r-1yadl64 r-deolkf r-6koalj r-1mlwlqe r-eqz5dr r-1q142lx r-crgep1 r-ifefl9 r-bcqeeo r-t60dpp r-bnwqim r-417010 r-1yzf0co r-95jzfe r-1l7z4oj"><div data-block-content="4fa615be048a433fb6fec63b71f616e9" class="r-1oszu61 r-1xc7w19 r-1phboty r-1yadl64 r-deolkf r-6koalj r-eqz5dr r-crgep1 r-ifefl9 r-bcqeeo r-t60dpp r-bnwqim r-417010 r-1ro0kt6 r-16y2uox r-1wbh5a2"><div class="css-175oi2r"><div class="css-175oi2r r-150rngu r-18u37iz r-16y2uox r-1wbh5a2 r-lltvgl r-buy8e9 r-1sncvnh r-1yadl64"><div class="css-175oi2r r-eqz5dr r-1udh08x r-bnwqim">

arameter | Rise time | Overshoot | Settling time | Steady-state error | Stability
-- | -- | -- | -- | -- | --
Kp | Decrease | Increase | Small change | Decrease | Degrade
Ki | Decrease | Increase | Increase | Eliminate | Degrade
Kd | Little change | Decrease | Decrease | Theoretically no change | Improve if Kd is already low

</div></div><div class="css-175oi2r r-1p0dtai r-1tymxbh r-na6qhi r-wwqw7s r-u8s1d r-ipm5af r-92ng3h r-633pao"></div></div></div></div></div></div></div></div></div></div></div></div><!--EndFragment-->
</body>
</html>

The end result of PID gains 
Kp = 3, Ki = 0.5, Kd = 0.5