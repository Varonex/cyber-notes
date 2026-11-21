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
            <td colspan="2">Tag</td>
            <td>Type</td>
            <td colspan="5">Tag value</td>
        </tr>
        <tr>
            <td>1</td>
            <td>Overflow</td>
            <td colspan="7">Length</td>
        </tr>
        <tr>
            <td>2<br/>to<br/>N</td>
            <td colspan="8">Size byte(s)</td>
        </tr>
        <tr>
            <td>N+1</td>
            <td colspan="8">Data</td>
        </tr>
    </table>
</div>
