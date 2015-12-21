#[[home|QueScript]]/[[reference|QS-Reference]]/&lt;debugger&gt;
&lt;debugger vardomain="local|que|global"&gt;

###Simple Example

    <debugger vardomain="local, que, global">

###Attributes
* vardomain = required. specifies which [[variable domain|QS-Expr-Variables]] it should print out to the console.

###Child Commands
* None

###Explained
&lt;debugger&gt; allows in runtime to see all the used Variables, sorted by domains. It only works if the Max message `debug 1` is sent to the QueScript object.
