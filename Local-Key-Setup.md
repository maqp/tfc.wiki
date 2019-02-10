### 5. Setup local key

In TFC, Transmitter Program needs to share data securely to the Receiver Program. This is done by encrypting the data with what is called the `local key`. Local key will be delivered to Receiver Program automatically during the first setup, and at any later point when the user chooses to enter the `/localkey` command.

Local key is the most important key to keep secret because it protects all encryption keys that protect the communication. Because this key needs to be delivered from Transmitter to Receiver Program via the Networked Computer (that might be compromised), it needs protection. The protection is done by encrypting the local key with another key called `key encryption key`. This key must be manually typed into Receiver Program's prompt. 

#### WARNING! The key the user sees is the **secret** `key encryption key`. If anyone who has e.g. hacked Networked Computer can steal the encrypted local key AND see this key, they can decrypt all user's communications. It is therefore very important to make sure the user is in a safe physical environment when they perform the local key setup.
 

### Manual key typing
 
Typing long random looking keys is unavoidable, but everything has been done to make this as easy as it can be. The keys use Bitcoin's WIF format which means there are no characters that resemble each other, and the key the user is typing contains a checksum that detects if the user made a typo. If after entering the key the program warns about checksum mismatch, the user can press `<up arrow>` to edit previously entered key. Furthermore, unlike in the pictures in the wiki articles that feature the local testing mode, the keys in non-local-testing mode are split into chunks (3 for local keys, 7 for public keys), and they come with a helpful guide of letters A..Q or A..L:

    Local key encryption keys:

     A   B   C   D   E   F   G   H   I   J   K   L   M   N   O   P   Q
    5Ka 52G yNz vjF nM4 2jw Duu rWo 7di zgi Y8g iiy yGd 78L cCx mwQ mWV

    X448 public keys:

       A       B       C       D       E       F       H       H       I       J       K       L
    4EcuqaD ddsdsuc gBX2PY2 qR8hReA aeSN2oh JB9w5Cv q6BQjDa PPgzSvW 932aHio sT42SKJ Gu2PpS1 Za3Xrao

The user must type the local key decryption key to the Receiver program.

![](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/local_key/1.png)
[Entering the local key encryption key](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/local_key/1.png)

Once the local key has been decrypted, the Receiver Program will reset the terminal (to hide the key decryption key) and display the user a [confirmation code]().

![](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/local_key/3.png)
[Entering the confirmation code](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/local_key/1.png)

After typing the confirmation code, Transmitter Program will also reset the terminal, which completes the local key setup. If this was the initial setup, Transmitter Program will proceed to let the user add the first contact. Otherwise it returns to the active conversation.
