## 11. PSK

### When to use PSK

PSK provides post-quantum security and is recommended in cases where users know and trust each other and where they can meet. PSK should never be used with strangers or contacts who might be malicious.

### The PSK Key exchange

#### 1. Exchange TFC accounts

TFC accounts should be exchanged using some [Authenticated channel](https://en.wikipedia.org/wiki/Secure_channel). An authenticated (and preferrably confidential) channel should also be used to agree on the date and location for exchanging the PSK file.

#### 2. Select the key exchange

Enter the contact's TFC account, nick and select `PSK` as the key exchange method.


![](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/5.png)
[Selecting PSK as the key exchange](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/5.png)

---

#### 3. Create a password for the PSK

PSK needs to be protected during transit, so Transmitter Program prompts the user to enter and confirm a password that needs to be delivered to the contact through some secret channel (e.g., during/after key exchange meeting). 

The password should be strong to ensure an attacker who manages to make a copy of the encrypted PSK cannot access it. Next, the user must select the directory for removable media to store the PSK in. 


![](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/7.png)
[Enter and confirm password that protects the PSK](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/7.png)

---

#### 4. Select location for the PSK file

For this step, the user needs a removable media that is entered into their Source Computer. To protect the user, this removable media **must come from a sealed packaging**. The user must then choose the removable media as the directory for the PSK in the GUI prompt.

#### Note: It is unsafe for contact to return the removable media so do not expect to get it back.


![](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/9.png)
[Choose a removable media for the PSK](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/9.png)

---

#### 5. Exchange PSKs

The users must then meet in person, and exchange the PSK transmission media. During transport extreme care must be taken to ensure no adversary gains access to the PSK transmission media.

---

#### 6. Insert the removable media to Destination Computer.

After the meeting, the user must insert the removable media of the contact to their Destination Computer (the one that runs Receiver Program).

#### WARNING! If the user accidentally connects the contact's PSK transmission media to their Source Computer instead of their Destination Computer, all security of their TFC endpoint should be assumed to have been lost permanently.

#### WARNING! If the PSK transmission media contains e.g. a covert transmitter, it might leak data on Destination Computer in real time. The user should never trust PSKs from contacts they don't personally know and trust. Always use X448 in such situations.

---

#### 7. Import PSK to Receiver Program

To import the PSK, the user must first select the contact, and then enter the command `/psk` to their Transmitter Program. The command will open a file selection prompt on Receiver Program. They must select the protected PSK file from the contacts transmission media.

 
![](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/15.png)
[Selet PSK file on Receiver Program](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/15.png)

 ---
 
 #### 8. Enter the password
 
The user must then enter the password given to them by their contact to decrypt the contact's PSK.

![](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/16.png)
[Enter and confirm password that protects the PSK](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/16.png)

---

#### 9. Enter the confirmation code

Once Receiver Program has decrypted the PSK file, it will display the user the [confirmation code](https://github.com/maqp/tfc/wiki/Confirmation-Code) that must be written to the Transmitter Program's prompt. (This code is only required to verify the user has indeed imported the PSK, so Transmitter Program knows to remove the trailing "No contact key" label from the key exchange type (PSK) when viewing contact details with `/names`.)

![](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/18.png)
[Enter confirmation code](https://www.cs.helsinki.fi/u/oottela/wiki/how_to_use/psk/18.png)

This completes the key exchange, but there's one more thing to do:

---

#### 10. Destroy the PSK transmission media

### WARNING! Do not skip this step

#### Always assume the PSK transmission media received from contact steals sensitive data from Destination Computer. Never give the media back to the contact. It is the responsibility of the contact to know they cannot have their device back. As the Receiver Program's warning instructs, destroy the transmission media to ensure no data escapes the Destination Computer.

Receiver Program overwrites the PSK on the removable device after keys have been imported. This is however not a strong guarantee. Physically destroy the removable media by hammering/drilling/angle grinding the memory chips, [The Guardian style](https://media.ccc.de/v/camp2015-6799-how_to_destroy_a_laptop_with_top_secrets#t=1627).


