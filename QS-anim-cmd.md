#&lt;anim&gt;
&lt;anim name="(string)" duration="[[time|QS-Timestring]]|[[{expr}|QS-Expressions]])" fadeout="[[time|QS-Timestring]]|[[{expr}|QS-Expressions]])" loop="no|normal|palindrome"&gt;

###Simple Example

    <anim name="simpleRamp" duration="5s" fadeout="2s">
        <track name="t1">0. 1.</track>
        <send>/address ramp {t1}</send>
    </anim>
    <wait anim="simpleRamp"/>

###Attributes
* name = required. name of animation
* duration = the duration of the animation in milliseconds
* fadeout =  the fadeout time of the animation in milliseconds
* loop = loop mode: no|normal|palindrome

###Child Commands
* < [[track|QS-track-cmd]] >
* < [[keys|QS-track-cmd]] >
* < [[expr|QS-expr-cmd]] >
* < [[print|QS-print-cmd]] >
* < [[send|QS-send-cmd]] >
* < [[osc|QS-osc-cmd]] >
* < [[out|QS-out-cmd]] >
* < [[if|QS-if-cmd]] >
* < [[debugger|QS-debugger-cmd]] >

###Explained
if &lt;anim&gt; has no loop and has reached its target, it will send an internal anim-message with its name, which can be picked up by a wait message. this way it is possible to let the quescript wait until an anim has finished until it continues.