# [[home|QueScript]]/[[reference|QS-Reference]]/&lt;script&gt;
&lt;script&gt;  

### Simple Example

    <script>
        <var name="myVariable">345</var>
        <play name"Start"/>
        <que name="Start" loop="no">
        ....
        </que>
        <que name="Reset" loop="no">
        ....
        </que>
    </script>

### Attributes
* None

### Child Commands
* &lt;[[var|QS-var-cmd]]&gt;
* &lt;[[stop|QS-var-cmd]]&gt;
* &lt;[[play|QS-var-cmd]]&gt;
* &lt;[[que|QS-que-cmd]]&gt;

### Explained
the &lt;script&gt; is the root element of the QueScript-file. 

the * &lt;[[stop|QS-var-cmd]]&gt; node will cause to stop and remove all still running ques. if a name attribute is set, it will only stop the que with the specific name.

the * &lt;[[stop|QS-var-cmd]]&gt; node will start playing the named que upon loading the script.