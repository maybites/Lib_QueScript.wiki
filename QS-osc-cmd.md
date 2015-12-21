#[[home|QueScript]]/[[reference|QS-Reference]]/&lt;osc&gt;
&lt;osc sendto="(string)"&gt;/address command arg1 arg2 [[{expr}|QS-Expressions]]&lt;/send&gt;

###Simple Example

    <anim name="simpleRamp" duration="5s" fadeout="2s">
        <track name="t1">0. 1.</track>
        <osc>/animation ramp {t1}</send>
    </anim>
    <osc sendto="master">/animation executed</send>
    <wait anim="simpleRamp"/>

###Attributes
* sendto = if specified, it will add the sendto string to the output list (see below). if not specified, the sendto string will be 'default'

###Child Commands
* None

###Explained
Like all messages, &lt;osc&gt; will create a Max-message that exits at the left outlet of the QueScript Max-object. With the above example it would be a list that looks like this:

    osc default /address ramp 0.
    osc master /animation executed

(if the above animation has just started). 

It is up to the implementing porgrammer to decide what to do with it. It is intended to send it to a 'route' - object to separate the osc from the other messages and then to pass it to a second 'route' to send via UDP it to different servers/ports, where '/address' is interpreted as the osc address-pattern.