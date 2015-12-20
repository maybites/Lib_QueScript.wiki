#&lt;keys&gt;
&lt;keys timing="rel|abs"&gt;

###Simple Example

    <anim name="simpleRamp" duration="5s" fadeout="2s">
        <keys>0.8</keys>
        <track name="t1" fadeto="2.">0. {expr} 1.</track>
        <send>/address ramp {t1}</send>
    </anim>
    <wait anim="simpleRamp"/>

###Attributes
* timing =  if the &lt;anim&gt; command has defined a fadeout attribute, it will use this value to target the fadeout for this variable.

###Content
A list of numbers or [[{expr}|QS-Expressions]] that signifiy different key times during the animation.

    <keys timing="rel">0.8</track>

this example defines three key values: 

* 0.
* [[{expr}|QS-Expressions]] evaluated in realtime
* 10.5

the &lt;anim&gt; will create a linear interpolation between those values according to its normalized time. normalized time it is a factor of the &lt;anim&gt; duration.

if no &lt;keys&gt; object exists, &lt;anim&gt; will distribute the three key values evenly inside the duration. if the duration is 8s:

* value = 0. -> normalized time = 0.  -> at 0s  
* value = {expr} -> normalized time = 0.5 -> at 4s  
* value = 10.5 -> normalized time = 1.0 -> at 8s  

however, this distribution can be manually defined by the < [[keys]|QS-keys-cmd] > cmd

###Explained
track is a variable that changes its value over time. the variable can be used by all [[{expr}|QS-Expressions]]