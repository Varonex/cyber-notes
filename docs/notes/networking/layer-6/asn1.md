# Abstract Syntax Notation 1 (ASN.1)

Abstract Syntax Notation 1 (ASN.1) is a format to send data on the network.

!!! note "Format"
	ASN.1 is a common format used in some protocols.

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
            <td>2<br/>to<br/>N+1</td>
            <td colspan="8">Size byte(s)</td>
        </tr>
        <tr>
            <td>N+2</td>
            <td colspan="8">Data</td>
        </tr>
    </table>
</div>

| Field        | Length  | Description                                                                                | Value                                                                                                                     |
| ------------ | ------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Tag          | 2b      | Tag class : identifier scope.                                                              | `00`: Universal.<br>`01`: Application.<br>`10`: Context-specific.<br>`11`: Private.                                       |
| Type         | 1b      | Indicates if the data is a primitive type or constructed (custom).                         | `0`: Primitive.<br>`1`: Constructed.                                                                                      |
| Tag value    | 5b      | Datatype number (`0` to `30`; `31` / `0x1F` unlocks extra tag bytes).                      | `0x02`: Integer.<br>`0x03`: Bit string.<br>`0x04`: Octet string.<br>`0x06`: OID.<br>`0x10`: Sequence.                     |
| Overflow     | 1b      | Determines whether or not the length overflows 7 bits (happens when the length is >= 128). | `0`: No overflow.<br>`1`: Did overflow.                                                                                   |
| Length       | 7b      | Short-form data size, or number of subsequent bytes encoding the size.                     | `Overflow = 0`: Size.<br>`Overflow = 1`: Number of size byte(s) to read.<br><br>`0b0000000` and `0b1111111` are reserved. |
| Size byte(s) | Varying | Bytes aggregation that describes the size altogether.                                      | Big endian.                                                                                                               |
| Data         | Varying | Data segment.                                                                              | Data segment.<br><br>Integers must be prepended by `0x00` as they are signed (to keep the positive sign if >= 128).       |
