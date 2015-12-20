# Welcome To QueScript

QueScript is a Java-based Max External for writing animation scripts. 

It has a rich feature set of commands that allow a unique way of writing complex cue-triggered animations that can be easily implemented into existing max patches.

Lets have a look at a simple example. 

QueScript is XML based, and you can use the internal Max-Text editor or any Suitable editor of your choice (mine is [TextWrangler](http://www.barebones.com/products/textwrangler/)).

    <script>
        <que name="myQue">
            <timer>
            <send>/address list with strings and numbers 0 2.45 56</send>
            <wait timer="5s"/>
            <print>timer has passed</print>
        </que>
    </script>

when plaing 'myQue', QueScript (from now on called 'QS') will start a timer and send a message to the leftmost outlet: 

`send /address list with strings and numbers 0 2.45 56`

then it waits until 5 seconds of the <timer> call have passed and then sends another message to the left outlet:

`print timer has passed`

its up to you what you want to do with those message-lists, but with a simple 'route' object you can use the [[send|send-cmd]] for internal send/receive objects and [[print|print-cmd]] for printing to the console. there are even more [[messages]] to choose from.

However, QS doesnt stop here. There are animation commands that allow you to create simple timelines and loops that can run concurrently. Lets have a look at a simple use of the [[<anim>]] command:



