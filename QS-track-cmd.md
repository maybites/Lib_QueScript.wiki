#&lt;track&gt;
&lt;track name="(string)" fadeto="float|[[{expr}|QS-Expressions]])"gt;

###Simple Example

    <anim name="simpleRamp" duration="5s" fadeout="2s">
        <track name="t1" fadeto="2.">0. 1.</track>
        <send>/address ramp {t1}</send>
    </anim>
    <wait anim="simpleRamp"/>

###Attributes
* name = the name sets the variable name for expressions. the name 't1' for example translates into two variables: 
** t1 for use inside the same <anim> node 
** anim_node_t1 for use inside the same <que>
* fadeto =  the fadeto value

###Explained
track is a variable that changes its value over time. the variable can be used by all messages