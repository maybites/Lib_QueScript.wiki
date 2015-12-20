this is a complete list where inside the quescript expressions can be used

    <expt>{expr}</expr>

    <anim name="anim1" duration="10s">
        <track name="track1" fadeto="{expr}">0. {expr}</track>
        <send>/sendadress command {expr} {expr}</send>
    </anim>

    <wait until="{expr}"/>

    <wait while="{expr}"/>

    <print>{expr}</print>

    <send>/sendadress {expr}</send>

    <out>{expr}</out>

    <trigger>{expr} {expr}</trigger>

    <while start="{expr}" repeat="{expr}" stop="{expr}"}
    </while>

    <if true={expr}>
        <else>
        </else>
    </if>