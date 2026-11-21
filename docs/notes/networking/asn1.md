# ASN.1

<div class="packet-frame-wrapper">
    <table class="packet-frame">
        <colgroup>
            <col style="width: 40px;"/>
            <col span="8" style="width: 12%;"/>
        </colgroup>
        <tr>
            <td></td>
            <td colspan="2">0 - 1</td>
            <td colspan="2">2 - 3</td>
            <td colspan="2">4 - 5</td>
            <td colspan="2">6 - 7</td>
        </tr>
        <tr>
            <td>0</td>
            <td colspan="2">Class</td>
            <td>P/C</td>
            <td colspan="5">Tag number</td>
        </tr>
        <tr>
            <td>1</td>
            <td>OF</td>
            <td colspan="7">Length</td>
        </tr>
        <tr>
            <td>N</td>
            <td colspan="8">Size bit</td>
        </tr>
        <tr>
            <td>N+1</td>
            <td colspan="8">Data</td>
        </tr>
    </table>
</div>
