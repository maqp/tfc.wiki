### Manual key typing
 
Typing long random looking keys is unavoidable, but everything has been done to make this as easy as it can be. The keys use Bitcoin's WIF format which means there are no characters that resemble each other, and the key the user is typing contains a checksum that detects if the user made a typo. 

If after entering the key the program warns about checksum mismatch, the user can press `<up arrow>` to edit previously entered key. Furthermore, unlike in the pictures in the wiki articles that feature the local testing mode, the keys in non-local-testing mode are split into chunks (3 for local keys, 7 for public keys), and they come with a helpful guide of letters A..Q or A..L:

    Local key encryption keys:

     A   B   C   D   E   F   G   H   I   J   K   L   M   N   O   P   Q
    5Ka 52G yNz vjF nM4 2jw Duu rWo 7di zgi Y8g iiy yGd 78L cCx mwQ mWV

    X448 public keys:

       A       B       C       D       E       F       H       H       I       J       K       L
    4EcuqaD ddsdsuc gBX2PY2 qR8hReA aeSN2oh JB9w5Cv q6BQjDa PPgzSvW 932aHio sT42SKJ Gu2PpS1 Za3Xrao