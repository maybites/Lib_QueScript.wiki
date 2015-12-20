#&lt;track&gt;
&lt;track name="(string)" fadeto="float|[[{expr}|QS-Expressions]])"&gt;

###Simple Example

    <anim name="simpleRamp" duration="5s" fadeout="2s">
        <track name="t1" fadeto="2.">0. 1.</track>
        <send>/address ramp {t1}</send>
    </anim>
    <wait anim="simpleRamp"/>

###Attributes
* name = the name sets the variable name for expressions. assuming the above simple example: the name 't1' translates into two variables: 't1' for use inside the same &lt;anim&gt; node and 'simpleRamp.t1' for use inside the same &lt;que&gt;
* fadeto =  if the &lt;anim&gt; command has defined a fadeout attribute, it will use this value to target the fadeout for this variable.

###Content
A list of numbers or [[{expr}|QS-Expressions]] that signifiy different keys during the animation.

    <track name="t1" fadeto="2.">0. {sin(var * PI)} 56.</track>

###Explained
track is a variable that changes its value over time. the variable can be used by all messages