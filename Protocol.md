On the notation

    data + data     denotes concatenation of data
    
    data | data     denotes data separated with pipe-delimiter (0x7C):
                        data + '|' + data

    data <US> data  denotes data separated with unit separator (0x1F):
                        data + '\x1f' + data

    B16(data)       denotes hexadecimal encoded data
    
    B64(data)       denotes ASCII armored data (encoded using Base64)

    {val1, val2}    the brace expansion denotes multiple interchangeable
                    substrings in data/description

    E(data)         denotes XSalsa20-Poly1305 encrypted data and 
                    contains nonce (24 bytes), ciphertext and MAC 
                    (16 bytes).

TFC handles multiple types of data

    Keys

        Keys are have static length (256-bits) but random content. As 
        keys remain shorter than padded fields, handling them in B16 
        encoded format doesn't introduce problems but makes printing 
        them (if necessary) easier.

    Nicknames, accounts, hash ratchet counters, settings etc.

        These are more or less sensitive information. To hide metadata 
        about length of data field in stored records, the data must be 
        padded. This limits the length of field to 255 bytes, which 
        should be no problem, even with IM-clients where contacts are 
        identified with DHT hashes, e.g. Ricochet.

        In databases where the number of fields per record is static,
        no delimiter between padded data is needed. When the number of
        fields per record can change depending on user's settings, 
        delimiter characters are needed. Depending on length of padding,
        the padding character can be any byte, even a delimiter
        character (FS, GS, RS or US). Easiest way to prevent the risk of
        delimiter collision in such cases is to encode padded data with
        Base64 when writing data to disk and during transfer.

    Imported public keys

        Due to hardware separated, split TCB, key decryption keys and 
        public keys of contacts must be manually typed. To minimize the 
        inconvenience with public keys, Curve25519 ECDHE is used as it
        provides strong security (against classical super computers, not
        large, universal quantum computers capable of running Shor's
        algorithm) with short (32-byte) public keys. The format for
        manually typed keys is Wallet Import Format used in Bitcoin,
        that uses Base58 encoding to minimize length, while removing 
        characters that look alike. WIF also features a 32-byte, SHA256
        based checksum that detects typos in entered key.        

        Store:              B16(key)
        Manual type format: B58(key)


Layer 1: Datagram transmission over serial interface
----------------------------------------------------

Since data transmissions are unidirectional (the behavior is enforced 
with hardware data diodes), there is no way for receiving device to 
notify about transmission errors in received datagram. This is dealt with
by adding Reed-Solomon forward error correction to each sent packet. If 
the error can not be corrected, the receiving program (NH.py or RxM.py) 
will display a warning. In such case, if the error occurred between TxM
and NH of sender, the transmission has to be reissued. If the error 
happens between NH and RxM of recipient, the recipient will have to request 
sender to send the data again. There is no effective solution to this 
problem outside problematic ACK channels, where it's extremely difficult
to prove no covert channels (that enable key exfiltration) exist.

To ensure maximum speed over serial link, a very compact protocol is 
used. The protocol design minimizes the number of delimiter characters
by concatenating static length fields at the beginning of datagram. The
variable length items (sender and recipient accounts for example) 
are joined with unit separator delimiter and appended last. To ensure maximum 
speed, NH.py replaces user account with origin header that 
only tells RxM where packet is coming from: (u=user, c=contact).

The packets used in TFC have following structures

Local key packet

    Protocol version + cipher configuration + packet type + E(local header key + local key + confirmation code) + FEC-data

        The protocol version (1 byte) defines incompatible protocol 
        versions. Since the scheme is new, the numbering starts at '1'.
    
        Cipher configuration (1 byte) future-proofs TFC other cipher 
        configurations. Currently 'N' for NaCl (XSalsa20-Poly1305).
        
        Packet type (1 byte) for local key packet is 'L'.
         
        Local header key (32 bytes) is the hash ratchet counter encryption key.
        
        Local key (32 bytes) is the key used to encrypt commands between TxM and RxM.
        
        Confirmation code (2 bytes) is used to verify Rx.py has decrypted the packet.
        
        FEC-data is data related to forward error correction that is 
        added to transferred packet in blocks (meaning it not only 
        trails the entire transmission, but is located in different 
        parts of the datagram).    


Public key packet

    Protocol version + cipher configuration + packet type + B16(public key) + delivery details + FEC-data

        Packet type (1 byte) for public key is 'P'.
        
        Public key (64 bytes) is the Base16 encoded, 256-bit Curve25519 
        ECDHE public value.
    
        When sending public key from TxM to NH, delivery details contains 
        the XMPP-accounts of user and contact separated with unit separator.
        When receiving public key from NH to RxM, delivery details contains 
        the one byte origin header ('u' for user, 'c' for user's contact) 
        and account of the origin.

Message packet

    Protocol version + cipher configuration + 'M' + E(harac) + E(assembly packet) + delivery details + FEC-data

        Packet type (1 byte) for message packet is 'M'.
            
        Harac (8 bytes) is the 64-bit hash ratchet counter value used to 
        synchronize state of hash ratchet in RxM of user and contact.
        Harac is encrypted with the static header encryption key.
        
        Assembly packet (255 bytes) is part of the actual message / file 
        constructed from a series of datagrams sent to contact. Assembly
        packet is encrypted with the forward-secret message key.

        When sending message from TxM to NH, delivery details contains the 
        XMPP-accounts of user and contact separated with unit separator.
        When receiving message from NH to RxM, delivery details contains the
        one byte origin header ('u' for user, 'c' for user's contact) and 
        account of the origin.


Command packet
    
    Protocol version + cipher configuration + packet type + E(harac) + E(assembly packet) + delivery details + FEC-data

        Packet type (1 byte) for command packet is 'C'.
    
        Harac (8 bytes) is the 64-bit hash ratchet counter value used to 
        synchronize state of hash ratchet in TxM and RxM of the user.
        Harac is encrypted with the static local header encryption key.
        
        Assembly packet (255 bytes) is part of the actual command 
        constructed from a series of datagrams sent from TxM to local RxM.
        THe assembly packet is encrypted with the forward secret local key.
        
        When sending command from TxM to NH, delivery details contains 
        string "local" as placeholder for user and account. When receiving
        command from NH to RxM, the origin header will be 'u' for user and
        account will be "local".


Unencrypted packet

    Protocol version + cipher configuration + packet type + unencrypted command + contact

        Packet type (1 byte) for unencrypted command packet is 'U'. These
        commands will be delivered to NH only, so they do not need to be
        encrypted.
    
        Unencrypted command (2 bytes) will be one of the following:
        
            SC: Clear screen of NH.py and IM client
            SR: Reset screen of NH.py and clear IM client screen
            EX: Exit NH.py
    
            Contact is the XMPP-account of contact the window in IM client 
            is cleared.
        

Layer 1: Datagram transmission over IM client
---------------------------------------------

Since the TFC packet in IM is visible to user, a different layout is used
when delivering packets to contact. As the connection between users over
IM client is TCP, delivery of packets can be guaranteed, thus no FEC is
needed.

Public keys

    'TFC' | version number | cipher configuration | packet type | B16(public key)

Messages

    'TFC' | version number | cipher configuration | B64(E(harac)) | B64(E(assembly packet))

        'TFC' is the static string that identifies TFC-protocol to NH.py. 
    
        Version number uses format YYMM e.g. '1610' for October 2016
    
        Base64 ensures safe transmission over the non-8-bit clean IM client        


Layer 2: The assembly packet (255 bytes)
----------------------------------------

The assembly packet has following structure:

    Assembly header + plaintext segment + padding

    The assembly header (1 byte) delivers information about type and 
    assembly stage of plaintext segments. The byte used to identify 
    packets for {message,file,command} are as follows: 

        '{a,A,0}' = Single packet transmission

        '{b,B,1}' = Start of multi-packet transmission

        '{c,C,2}' = Continued multi-packet transmission, 
                    can repeat arbitrary number of times)

        '{d,D,3}' = End of multi-packet transmission, 
                    assemble and process transmission)

        '{e,E,4}' = Cancel multi-packet transmission

        '{f,F,5}' = Noise packet (sent during trickle connection)

    Padding is used to obfuscate the exact length of plaintext.

    To avoid revealing that the amount of data in plaintext assembly 
    packet exceeded 255 bytes, no dummy blocks can be appended. As the 
    algorithm that removes padding looks at the ord() value of the last 
    byte in plaintext segment to determine the length of padding, the 
    last byte must never be part of the actual packet. To fit with 
    assembly header, the maximum length of plaintext segment is 
    therefore limited to 254 bytes.

    When assembled, the segments form the plaintext packet.

Layer 3: Plaintext packet (Any length)
--------------------------------------

The plaintext packet has three packet types: message, file and command. 
Each packet type has it's own, different header and parameter structure.

####Commands

The structure for commands is 

    header <US> parameters

| Command description           | Header | Parameters                                                                                  |
|-------------------------------|--------|---------------------------------------------------------------------------------------------|
| Change file reception         |   CF   | {E, D, e \<US\> account, d \<US\> account}                                                      |
| Change logging                |   CL   | {E, D, e \<US\> {account,group}, d \<US\> {account,group}}                                      |
| Change nick                   |   CN   | account \<US\> new nick                                                                       |
| Change notification privacy   |   CP   | {E, D, e <US> account, d \<US\> account}                                                      |
| Remove contact                |   CR   | account                                                                                     |
| Exit program                  |   EX   | None                                                                                        |
| Add member(s) to group        |   GA   | group_name \<US\> account \<US\> ... \<US\> account                                               |
| Create new group, add members |   GC   | group_name \<US\> account \<US\> ... \<US\> account                                               |
| Remove group / member(s)      |   GR   | group_name {,\<US\> account \<US\> ... \<US\> account}                                            |
| Add new contact (ECDHE)       |   KE   | account \<US\> nickname \<US\> B16(ld-key) \<US\> B16(ld-hkey) \<US\> B16(rx-key) \<US\> B16(rx-hkey) |
| Add new PSK (for reception)   |   KR   | account                                                                                     |
| Add new PSK (for sending)     |   KT   | account \<US\> nickname \<US\> B16(ld-key) \<US\> B16(ld-hkey)                                    |
| Log file display / export     |   LF   | account \<US\> {d=display,e=export}                                                           |
| Local key installation ACK    |   LI   | None                                                                                        |
| Show window activity          |   SA   | None                                                                                        |
| Clear screen                  |   SC   | None                                                                                        |
| Reset screen                  |   SR   | None                                                                                        |
| Select window                 |   WS   | Window name(={account,group,'local'})                                                       |


####Messages

All plaintext messages in TFC contain a header that specifies details
about how the message should be displayed.

When user makes changes to group configuration, to help other users sync
the state of the their group, TxM can optionally send related
contacts an automated message. There is however no way to verify such 
message that e.g. signifies other members that the user has left the 
group (i.e. is no longer displaying messages in their chat window) was 
not arbitrarily generated, or that the user did not re-enable group 
message display without notifying members about it. The only way for 
contacts to ensure the user is not reading messages sent to group, is to
personally remove the user from their group.

The structure for messages is

    header <US> parameters

| Message description          | Header | Parameters                                    |
|------------------------------|--------|-----------------------------------------------|
| Private message to contact   |   p    | message/file packet                           |
| Message to group window      |   g    | group name \<US\> plaintext message             |
| Invitation to group          |   i    | group name \<US\> account \<US\> ... \<US\> account |
| Add new member to group      |   a    | group name \<US\> account \<US\> ... \<US\> account |
| Remove member from group     |   r    | group name \<US\> account \<US\> ... \<US\> account |
| Exit group                   |   e    | group name                                    |

With group invitation packet, providing a list of accounts 
that contain other members of group, is optional.

With group add/remove member/remove group commands, sending
a message about the action to the group, is optional.


Layer 4: Wrapped multi-packet transmissions
-------------------------------------------

####Commands
When sending multi-packet commands, the command is concatenated with
SHA3-256 hash of the sent command. This ensures in cases where one or
more missing append-packets cause final command to be rejected when the
calculated hash does not match the original.


####Messages
When user sends multi-packet messages, the plaintext packet is first 
compressed and then encrypted inside XSalsa20-Poly1305 ciphertext, the
key of which is concatenated to ciphertext. This allows user 
sender-based control over partially transmitted data. As long as user 
cancels packet before last 1-2 packets*, recipient can't decrypt initial
packets until all packets have been delivered.

*If transmission is canceled just before the last packet, the 
second-to-last packet might contain large enough part of the key to 
allow recipient to brute force the rest and decrypt the entire message.


####Files

Received files have following structure

    'p' <US> file_name <US> file_size <US> est_delivery_time <US> B64(nonce + XSalsa20(K_f, compression(file_data)) + tag + K_f))

File data is first compressed, and then encrypted with an inner layer 
as was the case with long messages. Afterwards the ciphertext and 
trailing key are Base64 encoded, and headers related to file delivery 
are prepended to file data. This makes it possible to inform recipient 
what kind of file is being received (all details can be spoofed by 
sender), and the sender retains control until all data has been 
received. The 'p' header signifies that this is not a group event: Even
if user would send a file to group, that would be essentially be just
multi-casting of the file to each member individually.