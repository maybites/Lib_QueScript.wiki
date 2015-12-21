#[[home|QueScript]]/[[reference|QS-Reference]]/&lt;anim&gt;
&lt;anim name="(string)" duration="[[time|QS-Timestring]]|[[{expr}|QS-Expressions]])" fadeout="[[time|QS-Timestring]]|[[{expr}|QS-Expressions]])" loop="no|normal|palindrome"&gt;

###Simple Example

    <anim name="simpleRamp" duration="5s" fadeout="2s">
        <track name="t1">0. 1.</track>
        <send>/address ramp {t1}</send>
    </anim>
    <wait anim="simpleRamp"/>

###Attributes
* name = required. name of animation
* duration = the duration of the animation. 1)
* fadeout =  the fadeout time of the animation. 1)
* loop = loop mode: no|normal|palindrome

###Child Commands
* &lt;[[track|QS-track-cmd]]&gt;
* &lt;[[keys|QS-keys-cmd]]&gt;
* &lt;[[expr|QS-expr-cmd]]&gt;
* &lt;[[print|QS-print-cmd]]&gt;
* &lt;[[send|QS-send-cmd]]&gt;
* &lt;[[osc|QS-osc-cmd]]&gt;
* &lt;[[out|QS-out-cmd]]&gt;
* &lt;[[if|QS-if-cmd]]&gt;
* &lt;[[play|QS-play-cmd]]&gt;
* &lt;[[stop|QS-stop-cmd]]&gt;
* &lt;[[shutdown|QS-shutdown-cmd]]&gt;
* &lt;[[pause|QS-pause-cmd]]&gt;
* &lt;[[resume|QS-resume-cmd]]&gt;
* &lt;[[debugger|QS-debugger-cmd]]&gt;

###Explained
if &lt;anim&gt; has no loop and has reached its target, it will send an internal anim-message with its name, which can be picked up by a wait message. this way it is possible to let the quescript wait until an anim has finished until it continues.

###Notice 1)
When using [[{expr}|QS-Expressions]] inside 'duration' and 'fadeout', the evaluated number is interpreted as milliseconds.