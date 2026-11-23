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
            <td>4</td>
            <td colspan="16" class="visual-successor"></td>
            <td colspan="16" class="visual-predecessor">MAC Source</td>
        </tr>
        <tr>
            <td>8</td>
            <td colspan="32"></td>
        </tr>
        <tr>
            <td>12</td>
            <td colspan="32">VLAN Tag (Optional)</td>
        </tr>
        <tr>
            <td>12</td>
            <td colspan="16">Ethernet Type</td>
            <td colspan="16" class="visual-predecessor">Data</td>
        </tr>
        <tr>
            <td>16</td>
            <td colspan="32"></td>
        </tr>
        <tr>
            <td>20</td>
            <td colspan="32">Frame Check Sequence (CRC)</td>
        </tr>
    </table>
</div>

!!! note "VLAN Tag"
    The VLAN Tag is part of the 802.1Q norm about the VLAN specification. It may not be present if the computer is not linked to a VLAN, or if the frame did not get tagged as it did not need to go through any switch.
