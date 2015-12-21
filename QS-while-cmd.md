#[[HOME|QueScript]]/[[Reference|QS-Reference]]/&lt;while&gt;
&lt;while name="(string)" start="[[{expr}|QS-Expressions]]" repeat="[[{expr}|QS-Expressions]]" step="[[{expr}|QS-Expressions]])" &gt;

###Simple Example

    <while name="whileLoop" start="{??whilevar = 0}" repeat="{whilevar lt 100}" step="{whilevar = (whilevar + 1)}">
        <if true="{whilevar lt 50}">
            <print>inside while below 50: {whilevar}</print>
            <else>
                <print>inside while above 50: {whilevar}</print>
            </else>
        </if>
    </while>
    <wait anim="whileLoop"/>

###Attributes
* name = if name is set, &lt;while&gt; will sends an anim-message once the loop has exited (repeat == false). this message can be caught by a &lt;wait anim="whileLoop"/&gt; cmd.
* start = if used, its [[{expr}|QS-Expressions]] is evaluated first. Usefull to create a local variable inside the loop.
* repeat =  required. its [[{expr}|QS-Expressions]] has to be true (&gt;= 1) to go into the loop
* step = if used, its [[{expr}|QS-Expressions]] is after a loop. Usefull to increment a local variable inside the loop.

###Child Commands
* < [[expr|QS-expr-cmd]] >
* < [[print|QS-print-cmd]] >
* < [[send|QS-send-cmd]] >
* < [[osc|QS-osc-cmd]] >
* < [[out|QS-out-cmd]] >
* < [[if|QS-if-cmd]] >
* < [[debugger|QS-debugger-cmd]] >

###Explained
the &lt;while&gt; cmd defines an loop like structure for an animation and works like 'while' or 'for' in classical langauges 

###Notice
the start-attributes expression {??whilevar = 0} sets the variable 'whilevar' to 0. the questionmarks at the beginning of the variable name indicate that if the variable doesnt exist yet, the script will create the 'whilevar' variable in the local variable domain. the <while> node (like the <anim> node) have a separate local variable domain to the <que>. this way you can create variables that dont interfere with each other.