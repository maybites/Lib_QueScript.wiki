#[[home|QueScript]]/[[reference|QS-Reference]]/&lt;debugger&gt;
&lt;debugger vardomain="2"&gt;

###Simple Example

    <debugger vardomain="2">

###Attributes
* vardomain = specifies which [[variable memory|QS-Expr-Variables]] it should print out to the console, where 0 = lowest sub-node memory (the memory of the sub-node this &lt;debugger&gt; command resides)
* name = gives the debug message an identifier.

###Child Commands
* None

###Explained
&lt;debugger&gt; allows in runtime to see all the used Variables, sorted by structural node memory. It only works if the Max message `debug 1` is sent to the QueScript object.
