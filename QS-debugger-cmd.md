#[[home|QueScript]]/[[reference|QS-Reference]]/&lt;debugger&gt;
&lt;debugger vardomain="local|que|global"&gt;

###Simple Example

    <debugger vardomain="0">

###Attributes
* vardomain = specifies which [[variable domain|QS-Expr-Variables]] it should print out to the console, where 0 = lowest domain (the domain this &lt;debugger&gt; command resides)
* name = gives the debug message an identifier.

###Child Commands
* None

###Explained
&lt;debugger&gt; allows in runtime to see all the used Variables, sorted by domains. It only works if the Max message `debug 1` is sent to the QueScript object.
