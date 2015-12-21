#[[home|QueScript]]/[[reference|QS-Reference]]/&lt;timer&gt;
&lt;timer/&gt;

###Simple Example

    <timer/>
    <wait timer="1m:20s"/>

###Attributes
* None

###Child Commands
* None

###Explained
&lt;timer&gt; resets the parent &lt;[[que|QS-que-cmd]]&gt;'s internal timer. 

The timer can be used by the &lt;[[wait|QS-wait-cmd]]&gt;. It also creates a &lt;[[{expr} Variable|QS-Expr-Variables]]&gt; inside the que-domain called '$TIMER'. Its value is milliseconds since the last call.
