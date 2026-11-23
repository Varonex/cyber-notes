# Ethernet (802.3)

<div class="packet-frame-wrapper">
    <table class="packet-frame">
        <colgroup>
            <col style="width: 40px;"/>
            <col span="32" style="width: 3%;"/>
        </colgroup>
        <tr>
            <td></td>
            <td colspan="8">0 - 7</td>
            <td colspan="8">8 - 15</td>
            <td colspan="8">16 - 23</td>
            <td colspan="8">24 - 31</td>
        </tr>
        <tr>
            <td>0</td>
            <td colspan="32">MAC Destination</td>
        </tr>
        <tr>
            <td>1</td>
            <td colspan="16" class="visual-successor">(MAC Destination)</td>
            <td colspan="16" class="visual-predecessor">MAC Source</td>
        </tr>
        <tr>
            <td>2</td>
            <td colspan="32">(MAC Source)</td>
        </tr>
        <tr>
            <td>3</td>
            <td colspan="32">VLAN Tag (Optional)</td>
        </tr>
        <tr>
            <td>4</td>
            <td colspan="16">Ethernet Type</td>
            <td colspan="16">Data</td>
        </tr>
        <tr>
            <td>5<br/>to<br/>N</td>
            <td colspan="32">(Data)</td>
        </tr>
        <tr>
            <td>N+1</td>
            <td colspan="32">Frame Check Sequence (CRC)</td>
        </tr>
    </table>
</div>

!!! note "VLAN Tag"
    The VLAN Tag is part of the 802.1Q norm about the VLAN specification. It may not be present if the computer is not linked to a VLAN, or if the frame did not get tagged as it did not need to go through any switch.
