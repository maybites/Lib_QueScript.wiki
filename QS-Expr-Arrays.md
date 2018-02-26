# [[home|QueScript]]/[[{expressions}|QS-Expressions]]/Arrays

Arrays can be instantiated with the ARRAY-function:

   ARRAY(1, 2, 'text1', 'text3', 4.652)

and can contain any number of floats and strings.

It needs to be assigned to a variable, either with a &lt;[[var|QS-var-cmd]]&gt; node:

    <var name="arrayVar">ARRAY(1, 2, 'text1', 'text3', 4.652)</var>

or an &lt;[[expr|QS-expr-cmd]]&gt; node:

    <expr>{:onTheFly = ARRAY(5, 'Paris', 'NY', 4.652)}</expr>

Accessing the Array is done by specifing the indices with the **[]** delimiter:

   <print>onTheFly {onTheFly[0]} {onTheFly[2]}</print> 

It is possible to use variables as indices:

   <que name="que" loop="no">
      <var name="myArray">ARRAY('Zuerich','Vienna', 'Berlin', 'London', 'Madrid', 'Casablanca')</var>
      <while name="while" start="{:index = 0}" repeat="{index lt SIZE(myArray)}" step="index = index + 1">
         <print>Cities to go: {myArray[index]}</print>
      </while>
      <wait anim="while"/>
   </que>

The SIZE-function returns the number of elements inside an Array.

### Note 
You can use the &lt;[[debugger|QS-debugger-cmd]]&gt; node to see the current content of all the nodes. Important: if you place the &lt;[[debugger|QS-debugger-cmd]]&gt; inside an animation node like &lt;[[anim|QS-anim-cmd]]&gt; or &lt;[[while|QS-while-cmd]]&gt; you will see different domains than if you place it outside of it.