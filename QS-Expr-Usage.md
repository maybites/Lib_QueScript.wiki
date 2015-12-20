this is a complete list where inside the quescript expressions can be used

&lt;[[expt|QS-expt-cmd]]&gt;
    <expt>{expr}</expr>

&lt;[[anim|QS-anim-cmd]]&gt;  
&lt;[[track|QS-track-cmd]]&gt;
    <anim name="anim1" duration="{expr}" fadeout="{expr}">
        <track name="track1" fadeto="{expr}">0. {expr}</track>
        <send>/sendadress command {expr} {expr}</send>
    </anim>

&lt;[[expr|QS-expr-cmd]]&gt;  
    <expr>{expr}</expr>

&lt;[[wait|QS-wait-cmd]]&gt;  
    <wait until="{expr}"/>

&lt;[[wait|QS-wait-cmd]]&gt;  
    <wait while="{expr}"/>

&lt;[[print|QS-print-cmd]]&gt;  
    <print>{expr}</print>

&lt;[[send|QS-send-cmd]]&gt;  
    <send>/sendadress {expr}</send>

&lt;[[out|QS-out-cmd]]&gt;  
    <out>{expr}</out>

&lt;[[osc|QS-osc-cmd]]&gt;  
    <osc>{expr}</osc>

&lt;[[trigger|QS-trigger-cmd]]&gt;  
    <trigger>{expr} {expr}</trigger>

&lt;[[while|QS-while-cmd]]&gt;  
    <while start="{expr}" repeat="{expr}" stop="{expr}"}
    </while>

&lt;[[if|QS-if-cmd]]&gt;  
    <if true={expr}>
        <else>
        </else>
    </if>

###Usage Examples

    <expr>{global = if(global==0, 45, global)}</expr>
Allows to execute expressions. Since it is also possible to assign variables inside expressions, more complex algorithmic constructions are possible.

    <anim name="anim1" duration="10s" fadeout="2s">
        <track name="t1" fadeto="{log(global)}">0. {global}</track>

&lt;[[track|QS-track-cmd]]&gt; in combination with &lt;[[anim|QS-anim-cmd]]&gt; creates two variables that changes its value over time, from the first set value (0) to the last set value ({global}) in 10 seconds.

the name of the first variable is t1 and can only be used inside the &lt;[[anim|QS-anim-cmd]]&gt; command.
the name of the second variable is anim1.t1 and can be used inside the &lt;[[que|QS-que-cmd]]&gt; command (as soon as the &lt;[[anim|QS-anim-cmd]]&gt; node was executed)

        <send>/sendadress command {t1} {anim1.t1}</send>

this &lt;[[send|QS-send-cmd]]&gt; command references the created values and creates a send message.

    </anim>

    <wait until="{anim1.t1 > (var_1 / 2)}"/>

the &lt;[[wait|QS-wait-cmd]]&gt; command waits until the value of the variable anim1.t1 is greater than half of val_1. If this &lt;[[wait|QS-wait-cmd]]&gt; command was right after the &lt;[[anim|QS-anim-cmd]]&gt; command, it would wait for 5s before the script carries on, because it takes the &lt;[[anim|QS-anim-cmd]]&gt; command 10 seconds to reach var_1 for the variable anim1.t1. 