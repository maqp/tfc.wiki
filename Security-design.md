To provide increased security, the hardware layout used differs from previously existing systems. Thus, the design may at times appear inconvenient or overly complex. This document explains the design rationale of TFC in detail, and compares it with current state of the art protocols such as Signal's double-ratchet.

## The issue of end-point security

All programs from secure messaging tools to operating systems are written by imperfect humans. As writing formal proof of correctness for even the simplest application is a practical impossibility, all programs should be assumed to contain bugs. These bugs can sometimes endanger the security of the system passively (eventual erratic behavior), or they can introduce vulnerabilities that can be exploited by attackers with malicious code in an attempt to subvert the security:

All proper end-to-end encrypted (E2EE) messaging systems store private key(s) exclusively on user's device (end-point). The holy grail of attacks against E2EE systems is called exfiltration where the sensitive data, namely the private encryption key(s) or plaintext message(s) are stolen from the end-point. The attack is directed against the [trusted computing base (TCB)](https://en.wikipedia.org/wiki/Trusted_computing_base) of that system. The overwhelming majority of TCBs are connected to network and compromising them with properly polished exploit is trivial and undetectable.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/securitydesign/1.gif)

Depending on system, the exfiltrated private key can be leveraged in a number of passive and active attacks, that allow the attacker to decrypt messages in transit.

A messaging program can not protect the user by itself. Even if it was somehow perfectly written, it is only a small part of the entire software stack: by compromising for example, a more trusted part of the operating system, all security the messaging tool can provide, is lost. The only way to ensure sensitive keys and plaintexts can not be stolen from the computer is to patch all vulnerabilities from all of it's programs. Since this is a practical impossibility, different hardware configurations have been designed to overcome the issues with software. One common mitigation is use of personal security products (PSPs), but [state-level adversaries have been found to test their malware isn't detected by PSPs](https://wikileaks.org/vault7/#Grasshopper).

### Moving algorithm and keys to secure environments

One attempt to provide security against exfiltration is to generate and store keys and handle encryption on a smart card or hardware security module (HSM), a reduced TCB. These systems have rigorous security design that greatly reduces the number of vulnerabilities. For example, Google has introduced a prototype for secure messaging with micro-SD card shaped smart card called [Project Vault](https://www.youtube.com/watch?v=V6qrQzn8uBo#t=8m18s). This is great in the sense that long term keys stay secure and that cryptographic processes can generally be trusted. However, despite best efforts by companies, it is extremely difficult to guarantee governments do not [coerce them to insert backdoors](http://www.reuters.com/article/us-usa-security-rsa-idUSBRE9BJ1C220131220) or [replace products shipped to customers](http://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/). The major issue is, even if the TCB is perfect in every aspect, it does not guarantee confidentiality of communication: 

![](https://cs.helsinki.fi/u/oottela/tfcwiki/securitydesign/2.gif)

Plaintext messages are still written using a keyboard connected to the insecure host computer. Thus, if an attacker has compromised the operating system, plaintext messages can be accessed prior to encryption and after decryption. So while smart cards and HSMs are excellent for e.g. digital signatures, they are not the missing solution for secure messaging.

### Moving cryptographic operations, keys, and plaintext handling to airgapped system

For secure communication, the general recommendation is to use something like [PGP](http://curtiswallen.com/pgp/) [on](https://www.youtube.com/watch?v=D_xrlAGzQfs&feature=youtu.be) [an](https://www.schneier.com/blog/archives/2013/10/air_gaps.html) [airgapped](https://thetinhat.com/tutorials/misc/security-tools-journalists.html) [system](http://blog.cryptographyengineering.com/2013/03/here-come-encryption-apps.html). This is a significant improvement over smart cards, as the entire TCB is moved to a computer that can not be reached from network directly. 

The issue with airgap is, the window of opportunity for malware to jump over the airgap never closes.

The coarse overview of the attack is as follows: The attacker first exploits the networked computer with sophisticated malware. Then, the first time an encrypted message is received from contact, the malware spreads to airgapped computer via the ciphertext transmission media. The next time reply is sent to the contact, the malware covertly exfiltrates the private key and any captured key strokes (including the password protecting the private key) using the transmission media to networked computer, and onwards to the adversary in network.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/securitydesign/3.gif)

The primary tool for airgapped messaging has always been PGP. The biggest issue with PGP is it lacks forward secrecy: Once the private key is compromised, all past and future messages protected by the key can be decrypted passively. While no examples of such malware has yet been found, some malware such as [Stuxnet have already demonstrated the capability to jump over airgaps](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7122176) and [modular payload UNITEDRAKE with plugins SALVAGERABBIT and GROK](https://theintercept.com/2014/03/12/nsa-plans-infect-millions-computers-malware/) have been written for remote file exfiltration and key logging.

### Expanding on the idea of airgaps

A simple airgap is clearly not enough. However, by carefully evaluating each step of previous example in isolation, a way to secure the end point becomes apparent:

1. The TCB on airgapped computer remains `clean` (which is not the same as `invulnerable` -- it simply means "not `infected`") as long as ciphertexts are only exported, and a `clean` (=separate, never before used) removable media is used every time.

2. If output of ciphertexts is permanently seized, the user can import an arbitrary number of ciphertexts to the airgapped computer. As long as the used removable media is never connected to any system again, no malware that propagates to the airgapped computer has a return channel it can use to exfiltrate keys or plaintexts.

A significant problem however has now arose. Humans do not communicate in a way where Alice first asks all the questions she will ever ask, and Bob then replies to all of them. Communication is turn-based and by itself, a system based on the two steps above is unusable. 

The major discovery and core idea of TFC is the realization that the two steps don't have to happen on the same airgapped computer. The solution is for each endpoint to have three separate computers: one that only outputs ciphertexts, one that only receives ciphertexts, and one that acts as a protocol converter, and that exchanges ciphertexts between the airgapped computers of user, and the networked computers of each communicating party.

To enable real-time instant messaging on such a system, removable media must be replaced with unidirectional data transmission line. This assumes asynchronous data transmission over mediums such as UDP packets over Ethernet, or asynchronous serial communication. But how is unidirectionality guaranteed? Running only a listener program on receiver computer is not high assurance: malware that propagates to that system can trivially add sender functionality to establish a return channel. The answer is to remove the return channel on hardware level. This is not easy: features such as auto MDI-X make it impossible to enforce unidirectional UDP transmission over Ethernet. A more simple transmission path is required, and for that, serial interfaces like RS232 and UART fit perfectly.

##### Trust but verify
While serial interfaces most likely have more than just rule-based limitations on Tx/Rx pin assignment, more assurance should be sought. To guarantee unidirectional behavior, a simple hardware device called data diode is required in between sending and receiving serial interface. Data diode is a device that takes advantage of the laws of physics to limit what direction the data can flow. The data diode design (below) used in TFC is based on [the paper by Douglas W. Jones and Tom C. Bowersox on RS232 data diodes](http://homepage.cs.uiowa.edu/~jones/voting/diode/RS232tech.pdf). 

![](https://cs.helsinki.fi/u/oottela/tfcwiki/securitydesign/4.png)

Depending on the design, the sender side of the data diode has one or two LEDs that turn on depending on whether Tx-pin of serial interface outputs high or low signal (one or zero). 

The state of each LED is detected by a separate phototransistor, that controls flow of current from an independent power source such as battery or power supply to Rx-pin of receiving device's serial interface. This optical gap is guaranteed to be one way, because while the LEDs show a weak [photoelectric effect](https://en.wikipedia.org/wiki/Photoelectric_effect), photodiodes (excluding Ternary and quaternary GaAsP photodiodes) do not emit light.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/securitydesign/5.png)

The security provided by this hardware configuration is impressive, and it sets a one-time price to endpoint security. As long as transmitting computer doesn't output sensitive data (due to programming error or malware), the entire system remains secure against **remote** key exfiltration with malware. The malware can not propagate from networked computer to transmitter computer, and malware that propagates to receiver computer is unable to exfiltrate data.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/securitydesign/6.gif)

## Security overview and roles of TFC computers

### Transmitter module (TxM)

Transmitter program on TxM reads input from user and based on that, encrypts, signs and outputs messages/files/commands. By design TxM requires the capability to output data to network. As malware could easily output sensitive keys and plaintexts there as well, TxM has the requirement to remain `clean`. 

During setup, TxM has similar amount of security against `infection` as all standard end-to-end encrypted tools have throughout their use. Setup of TFC on TxM therefore introduces a race hazard that ends after installer disconnects TxM from network after all dependencies and programs has been downloaded. If TxM wasn't infected during the setup phase, the hardware data diode prevents all inbound traffic and permanently protects TxM from remote compromise. TxM is the only device to have such property, and is therefore the only device trusted to generate private keys for communication (Curve25519 ECDHE key pairs and XSalsa20-Poly1305 PSKs).

### Receiver module (RxM)

RxM authenticates, decrypts and processes received messages, files and commands that are received through the hardware data diode. The data diode ensures that infiltrating malware is unable to export sensitive keys / plaintexts from RxM. Excluding public keys, all received packets are encrypted and signed with XSalsa20-Poly1305. Because RxM must by design receive data from network, and because serial interface stack is with overwhelming probability not `invulnerable`, a determined attacker can with high probability run arbitrary code on RxM.

Because of this, Receiver program is not trusted to generate keys for communication purposes: the key or the entropy used to produce it might have been sent in by the attacker. Additionally, Receiver program might show arbitrary messages that appear to come from a contact. Such attack is impossible to prevent, but not only are displayed messages going to be out of context with very high probability, they can most likely be detected by cross-comparing log-files or by running an extended audit phase where sent and received messages are recorded or observed.

### Network handler (NH)
TFC is designed with the assumption NH is compromised by attacker immediately. As the IM client running on NH only relays public keys and signed ciphertexts, the harsh (and often deserved) critique received by libpurple is **not** a security issue the same way PGP-encrypted messages don't become less secure when transferred over email server under control of an active attacker; NH is not part of the TCB, it is part of the ciphertext routing network.

There is however a lot more to security than just encryption, so NH is problematic in terms of anonymity: If the device is compromised, any files, hardware IDs, public IP addresses and data collected by sensors such as webcams, microphones and Wi-Fi cards that can be attributed to the user, can reveal user's real life identity to the attacker.

## Cryptographic design

##### Modern ciphers
TFC uses 256-bit XSalsa20-Poly1305 authenticated encryption to encrypt all communication and persistent data. All variable length data is padded prior to encryption to hide plaintext length. The 192-bit nonce is generated using Kernel CSPRNG (/dev/urandom) that's based on ChaCha20 since Linux Kernel 4.8.

##### Forward secrecy
Forward secrecy is the process of using ephemeral keys to prevent retrospective decryption of intercepted ciphertexts with keys that are compromised from endpoint at some point. TFC provides per-packet forward secrecy with what's called a hash ratchet. Each sent ciphertext is delivered with a value called hash ratchet counter (harac for short). The harac is an eight byte zero-padded bit-string (64-bit counter space lasts for 100 years at rate of 5 billion packets / second) that tells each RxM how many times the initial PSK / key derived from ECDHE shared secret has been passed through hash algorithm, or a chain of hash algorithms in the case of TFC. The entropy of initial key is 256 bits, thus no salt or computational slowdown with e.g. password-based key derivation functions are necessary.

During transit the hash ratchet counter value is encrypted with an independent, static key called header encryption key (`HEK`) that is either independently generated, or domain-separated from ECDHE shared secret using the KDF. Static nature of `HEK` is not a problem as the nonce space is massive (192 bits) and because the plaintext is known to passive eavesdropper. Providing confidentiality to hash ratchet counter is not mandatory, but it might in some cases hide metadata about quantity of communication. Additionally the associated MAC provides security against maliciously altered harac values, that would DoS Receiver program when it thinks it has missed e.g. hundred million messages.

TFC does not use Signal-style double-ratchet (hash-ratchet + Diffie-Hellman ratchet), because it would require user to manually type new public key after every received message; Such protocol would be unusable. TFC does however allow users to re-initialized the ratchet by re-adding the contact. The procedure does not mix additional entropy to previous key. This is because depending on packet loss, hash ratchets of TxM/RxM computers might have different states, which in turn would lead to different keys being derived by users. Not even additional and persistent, domain-separated keys for this purpose should be carried across key exchanges, as failure in synchronization of keys from TxM to RxM would desynchronize keys.

##### Endpoint security > Future secrecy/self-healing keys
Due to lack of Diffie-Hellman ratchet, TFC is unable to provide a property called future secrecy. What it means is, if TFC's private keys are compromised at any point, the adversary can decrypt all messages until user agrees a new key over ECDHE, or exchanges a new PSK. While Signal avoids this problem by constantly mixing in new entropy, the effectiveness of future secrecy can be questioned: If private keys of Signal are stolen at any point, it's highly likely that the end-point is infected with malware that can exfiltrate all future keys and/or plaintexts to the adversary.

Future secrecy is effective in cases where adversary compromises only a limited set of keys, or if MITM attack seizes at some point. While weak endpoint security of networked TCBs is not fault of messaging tools, not addressing the issue in threat model can put users in danger. Future secrecy is by no means a bad thing and having it on networked TCB is great. TFC is unable to provide it, but in turn it can provide what networked TCBs can't -- security against remote data exfiltration.

##### Mixing of key entropy vs initial key security
The future secrecy property in Signal also avoids the issue of using weak keys for extended periods, because new entropy is constantly mixed into Kernel CSPRNG and from there into DH key pairs. TFC is unable to mix in new entropy, and is thus dependent on the security of initial key. The source for generated keys is /dev/urandom for X25519 keys and GETRANDOM(0) syscall for all other keys, that both on modern Linux Kernels (3.18 and newer) block when internal state has less than 128 bits of entropy. TFC's startup routine waits for Kernel's `entropy_avail` counter to indicate at least 512 bits of entropy before any keys are generated. Generated keys can therefore be assumed to be secure even if Transmitter program is run on live distro. The loaded keys are fed through what's called the hash chain.

##### Hash chain
TFC hashes data by mixing and chaining SHA3-256, Blake2s and SHA256 digests. In case where the the hash algorithm or implementation of it is not secure, this construction prevents single hash function that outputs a low entropy digest from compromising the entire construct. It also distributes trust of pre-image resistance on multiple algorithms. Finally, by creating digests in multiple orders, an individual malicious, stateless hash function is unable to reliably determine what kind of value it should output in order to compromise the mixing phase; A malicious algorithm guessing it's position in construction will eventually cause a key state mismatch.

##### Deniable authentication
Since the messages are signed with symmetric Poly1305-AES MACs (as opposed to digital signatures in e.g. PGP and iMessage), messages in TFC do not include cryptographic proofs about message's authorship; The conversing parties -- Alice and Bob -- are both in possession of the keys they use to sign and verify messages they send each other. This means that Alice can be sure Bob was the sender of the message (because she knows it wasn't her), but but also, that Alice can't show message to third party and prove Bob wrote the message, because Alice could also have created the message and the MAC.

##### On MAC publishing
OTR-protocol has an interesting feature: it publishes expired MAC keys after session ends. This allows any third party to forge conversations afterwards. TFC is unable to do this because hash ratchet is deterministic. Even if the MAC keys were domain separated from the normal hash ratchet, Receiver program of Alice could not notify Transmitter program of Bob which messages it has received. Were MITM attacker Mallory to prevent flow of messages to Alice, the second message from Bob would contain MAC key of first message (the sessions last until next manual key exchange). As stream ciphers are malleable, this would allow Mallory to create an undetectable existential forgery in case she knows the plaintext content of the first message for whatever reason (e.g. high priori-probability or message displayed by malware on RxM).

##### No snake oil promises about sender based control
Sender based control is the act of removing decrypted data from the possession of recipient. It is **not** a security feature that protects sender from recipient. Sender based control is a gentlemen's agreement that states sender can edit content of recipient's display or log file. Trying to enforce that rule and advertise it as a security feature for sender is snake oil because having such capability requires software to limit the rights of the recipient. This would require messaging software to be proprietary; TFC is free and open source software (FOSS) for a very good reason: It's much harder for nation states to coerce backdoors into FOSS tools. Because TFC is FOSS, it means any user can trivially edit their Receiver program not to remove the messages asked by the sender (this would probably require commenting out 1..3 lines of code). Secondly, even if TFC was proprietary software, there is no magical crypto dust that makes recipient unable to take a screenshot, or use an external camera to record incoming messages.

TFC does however provide sender based control over **partially** transmitted data. What this means is, all messages and files longer than 254 bytes are sent over multiple packets. The content of these packets is encrypted with a second layer of XSalsa20-Poly1305 the key of which is derived from `/dev/urandom` (whitened with hash chain). The key is then appended to the inner layer of ciphertext. This means that as long as packet delivery is canceled before the 1..2 last assembly packets that contain the inner decryption key are sent, the recipient is unable to decrypt the long transmission. This unfortunately makes partial transmissions impossible in cases where for example, a dissident must quickly upload as much of the data as possible before their door gets busted down. Such situations are however likely to be much rarer than those where user realizes they've been sending a large message/file to a wrong recipient.

## Master key derivation
During the initial launch, Transmitter and Receiver programs generate 256-salt from /dev/urandom (whitened with hash chain). The two programs then prompt user to enter and confirm a master password. They then determine the number of rounds for Argon2i by hashing the master password and salt until key derivation time is at least 3000ms. The Argon2i scales according to system performance by taking into account the number of available threads and free RAM. This adds security to passwords against attacker that physically compromises the system, but isn't enough if user has chosen a weak password.

The hash chain digest of the master key is stored together with salt, memory and iteration count into file `.{tx,rx}_login_data`. The master key will be derived from password (entered into login screen) and salt every time Transmitter and Receiver programs are launched. Forgetting the password, tampering or deleting the login data file renders all user-data unaccessible. You have been warned. Under the assumption password remains unbreakable by the adversary, encrypted databases help against following problems:

##### Wear leveling:
All data is encrypted before it touches the hard drive: These are increasingly becoming SSDs that don't overwrite data the way magnetic drives do. Additionally, SBCs such as Raspberry Pi also use flash memory cards for persistent storage that have same problems.

##### Physical data exfiltration:
In the case where adversary has not remotely exploited RxM with keylogger that copies TFC master password, physical access where encrypted data is merely exfiltrated means attacker is unable to access sensitive data. Similar protection can also be obtained with Full Disk Encryption (FDE) and by ensuring the encrypted disk is not mounted during off-hours. TFC keeps data secure even when FDE drive is mounted but TFC is not running. Since data is encrypted with authenticated encryption (XSalsa20-Poly1305), any tampering can be detected as authentication of encrypted data fails with correct password.

##### Impersonation:
In situations where TxM and RxM operating systems are left powered on (something user should never do) but when TFC master password hasn't been given, encryption of data prevents impersonating as the user.

##### File metadata:
All fields in databases are padded prior to encryption. With groups and contacts, there is a maximum number of contacts, groups and group members (user-adjustable with `/set` command). Database is padded accordingly to hide the content and length of data in fields.

## Secure communication between TxM and RxM

Messaging applications have practically always consisted of two parts, input box and conversation window. In TFC, Transmitter program is essentially the input box (with visible input history and some output) and Receiver program the conversation window. To decrypt messages from Bob, Receiver program of Alice must have a copy of the symmetric encryption key used by Transmitter program of Bob. To make conversation easy to follow, messages sent by Alice must also be displayed by her Receiver program. As Receiver program is not trusted to generate symmetric keys, a way to deliver them from her TxM is needed. While `clean` removable media could be used for this purpose, data remanence would endanger forward secrecy, and add a running cost to TFC.

Additionally, to synchronize the state between Transmitter and Receiver program (e.g. active conversation window), instead of entering commands into two computers every time, Receiver computer should be managed via Transmitter computer to furthest extent with commands. But how should the commands and symmetric message keys be sent to RxM?

One option would be to add a separate, trusted serial interface between TxM and RxM through which unencrypted sensitive data could flow. This is however a bad idea, because the serial interfaces are most likely USB-to-serial adapters. The name mappings (e.g. /dev/ttyUSB0) of these devices change unpredictably when Transmitter and Receiver programs start, and/or if the devices are disconnected momentarily. Even if the device names could be hard-coded, user might accidentally connect wrong serial interfaces to data diodes:

These misconfigurations could lead to an event where TxM would output sensitive data to NH instead of RxM. In such case infected NH and RxM could fool the user and route data to RxM nonetheless. If user doesn't understand compromise has happened, they might rearrange serial interfaces when they realize messages are not reaching contact. This would completely compromise the security of communication.

Another major issue is misconfiguration of RxM side serial interfaces or serial cables: NH could send volatile commands (that only TxM is allowed to send) to RxM that could delete PSKs exchanged e.g. over long and expensive travel.

The best way to eliminate these problems is to send both keys and commands to RxM in encrypted format. This requires an additional key (called `local key` in TFC). This is great, but a bootstrapping problem arises: how is the `local key` delivered to RxM? 

Removable media would have one-time cost, but is again risky from the perspective of data remanence: The local key key can decrypt all encrypted keys transferred to RxM via NH (it should always be assumed attacker is sitting on NH and recording everything).

One option would be to require user to connect TxM directly to RxM via TxM-side data diode for the period of local key delivery, but if user fails to bypass NH, NH and RxM could again fool user and not notify user about infected NH being in the middle; TxM can't tell where it's outputting local key. What's worse, as TxM only outputs via one channel, user won't detect their mistake.

What about agreeing with the local key using public key cryptography? This also is a bad idea, as RxM can not be assumed to be `clean`. Mallory could exploit RxM so that it creates a known X25519 key pair. She could then combine the known private key of Receiver program with public key of Transmitter program output to RxM via NH, and derive the shared secret (local key). There would be no easy way for user to detect such attack.

Delivering unencrypted local key over a separate, trusted serial interface between TxM and RxM again causes issues with serial interface and/or cable mapping where NH and RxM fool user, or RxM accepts malicious key from NH.

The only secure choice left is to deliver the local key in an encrypted form via same serial link (NH can be bypassed for extra security but is not critical). But this only moves the problem: how should the key that encrypts the encrypted local key be delivered to RxM?

To solve the problem, the implicitly trusted TxM generates three keys: (1) the local key, (2) local header encryption key (used to encrypt local key's hash ratchet counter), and (3) a key encryption key (KEK). Transmitter computer generates all three keys by whitening 256-bit blocks from `/dev/urandom` with hash chain.

The 256-bit local key and header key are then encrypted with 256-bit KEK, and the encrypted ciphertext is then sent to RxM. When encrypted local keys are received, Receiver program prompts user to enter the key decryption key (KDK) which is the same as KEK. The KDK is displayed on Transmitter program's screen, and it is manually typed into RxM.

If NH is not bypassed, the attacker on NH must also acquire the password by shoulder surfing. If NH is bypassed, it's much harder for the shoulder surfer to obtain the ciphertext the KDK is decrypting as it never touches NH or serial hardware connected to it.

To reduce the time a shoulder surfer has available, Transmitter program by default halts itself twice and waits for any user input before continuing. These pauses allow the user to bypass and re-connect NH without haste.

The limitations of this approach are as follows: compromised USB-to-serial adapters of TxM and RxM might log the ciphertext. RxM might have a hardware key logger, and an attacker with SIGINT tools might be eavesdropping on emissions from serial interface and RxM keyboard. In such case, it's highly likely the adversary will be able to also eavesdrop on plaintexts as they're typed. No assurance can be provided against close-proximity attackers using sophisticated tools and techniques.

Why not derive the KEK/KDK from password?
[On average, users choose 40 bit passwords](https://www.microsoft.com/en-us/research/publication/a-large-scale-study-of-web-password-habits/). So it is highly likely the brute forcing of local key will be trivial. It is therefore better to force users to type a strong, ~truly random 256-bit key despite the inconvenience. To make typing easier, keys are imported in Bitcoins Wallet Import Format (WIF), that are short, have no characters that resemble each other, and that comes with integrated 32-bit checksum that detects typos. The encoding is variable length and length of encoded KDK varies between 48 and 50 chars. Based on length, the key is split into even length groups of 8, 9 or 10 chars. If the user mistypes the KDK, they can press `<up arrow>` and edit the previously typed KDK.

How does Transmitter program know that Receiver program has successfully received the encrypted local key and that user decrypted it? How is the process kept in sync?

The solution is to have Transmitter program require proof from the user. It does this by concatenating what's called a confirmation code (a Kernel CSPRNG spawned, independent two-hexadecimal string) to the local keys as they're sent to RxM, that is displayed by Receiver program once user has successfully decrypted the local keys with KDK. User must then type the confirmation code to Transmitter program. In a case where there's a transmission error with local key delivery (e.g. data diode was loose during NH bypass), user can send the local key packet again to RxM by typing `resend` instead of the device code. The length of confirmation code was chosen to be as short as possible, but complex enough (256 choices) to make user realize they're doing something wrong if they need to try to guess it.

The local key is decrypted successfully, and it is stored inside encrypted contact database. Once the local key has been installed, user can start adding contacts.

(After contacts have been added, in case user wants to setup new local key, they can enter command `/localkey` on Transmitter program to restart the local key bootstrapping process.

## Adding contact
When user adds a contact, Transmitter program first prompts user to enter two accounts: The first one is the XMPP-account of the contact, the second one is the XMPP-account of the user, associated with the contact's account. It then asks for a nickname for the contact and finally, what key exchange method to use.

### X25519
Transmitter program generates X25519 private key from /dev/urandom and derives a public key from that. The public key is sent via networked computers and network to recipient's RxM, that changes the encoding from Base16 to WIF (Base58 + checksum). When both users have sent their public keys to each other, they both manually type the public key in WIF format to Transmitter program. 

Once a valid public key is given, Transmitter program asks users to establish an end-to-end encrypted call with Signal by Open Whisper Systems and to verify the TFC public key fingerprints. The public keys are presented in decimal format to make pronunciation fast and easy on any language. We believe the proper balance between convenience and security is to always ask the user to verify the fingerprint, but not force them to do so (user must still enter yes and set some reminder to e.g. nick that fingerprint has not been verified). Transmitter program stores the most recent public key fingerprint pair into contact database, and they can be viewed at any later point with command `/fingerprints`.

The security is affected also by the wording on why public key fingerprints need to be verified. Currently popular tools are not clear on that. Wickr and WhatsApp say fingerprint verification is optional. Wickr has a horrible explanation of fingerprints ("verifying friends are who they say they are"). Signal talks about identities which is much better, but it still lacks proper explanation: users might assume identity of recipient is correct because their friend next to them is receiving messages. TFC uses the wording "To verify the public key was not swapped during delivery" that's as clear as possible but without getting too technical.

##### MITM handling
If MITM is detected during fingeprint comparison, users should select `No [keys did not match]` which aborts the X25519. They should try again later or preferably if they know each other, meet and exchange PSKs.

Following the key verification, Transmitter program derives the shared secret from user's own X25519 private key and recipient's public key. This shared secret is combined with six independent salts in hash chain to derive four domain separated symmetric keys and two fingerprints:

    tx_key = hash_chain(dh_ssk + rx_pk + b'message_key')
    rx_key = hash_chain(dh_ssk + tx_pk + b'message_key')
    tx_hek = hash_chain(dh_ssk + rx_pk + b'header_key')
    rx_hek = hash_chain(dh_ssk + tx_pk + b'header_key')
    tx_fp  = hash_chain(dh_ssk + tx_pk + b'fingerprint')
    rx_fp  = hash_chain(dh_ssk + rx_pk + b'fingerprint')

In order for Receiver program to display and log readable format of conversation, it will need a copies of the of the message and header keys. These keys are sent to RxM together with contact's XMPP account name and nick, encrypted with the local key. Transmitter and Receiver programs then both store the account data, settings and counters into contact database, encrypted with master key.

If one of the users manually adds the public key faster, any message sent by them too early is not decryptable by the contact. Dropped packets do not cause de-synchronisation of keys however; The header encryption key remains static, and it can therefore decrypt the harac that notifies Receiver program about the offset in message key's derivation state. This means both receiving devices can catch up with the Transmitter program's keys. If Receiver programs detects dropped packets, they will display notification about missed packets and catch up with the key. It should be noted, that frenemies (malicious contacts) can DoS Receiver computer by sending packets with very large harac values that make Receiver computer assume user has missed e.g. 100 million packets. Receiver program will prompt user to verify whether or not they would like to catch up with the purported number of hash ratchet iterations, but it's a hard problem because contact could send multiple packets that are below the set threshold. Such attacks should be dealt with by blocking the user from IM client, restarting Receiver program and removing the user from TFC.

### Pre-shared keys (PSKs)
X25519 is not future-proof, as quantum computers are making their way (albeit slowly). In future, a universal quantum computer with 1530 qubits will be able to break the key exchange using Shor's algorithm. This makes retrospective decryption of conversations, encrypted with keys that were agreed using X25519 trivial to break. The choices for post-quantum cryptographic algorithms is limited, and those with good security proofs such as McEliece with Goppa codes have very large (up to 1Mbit long) keys. These keys work fine with traditional platforms, but are are infeasibly long to type by hand in systems such as TFC. Until post-quantum algorithms with short keys are found, users are stuck with pre-shared symmetric keys.

While PSKs are not practical for all cases (especially if the contact lives across the world), the majority of parties TFC is assumed to be used by are assumed to be close to one another, and to have at least occasional face-to-face meetings during which PSKs can be exchanged. PSKs have practically indefinite lifetime, so even an expensive travel to perform key exchange might be worth it. The last thing to consider is key authenticity: The highest assurance against MITM attacks is obtained in physical meetings, and exchange of removable media containing pre-shared keys is even easier than verifying public keys aloud or comparing QR-codes.

PSK consists of three keys: message key, header key and salt that are generated by whitening 256-bit values from `/dev/urandom` with hash chain. Next, the Transmitter computer asks user to enter and repeat a passphrase that protects the PSKs. PSK is encrypted with XSalsa20-Poly1305, the encryption key of which is derived from the passphrase and salt with Argon2i. Parameters for this KDF instance are single thread, 128MB of memory and 16 rounds. This should work regardless of recipient's hardware and be relatively slow to combat brute force. Finally, Transmitter program prompts user to select a `clean` never before used removable media for PSK delivery, into which the PSK ciphertext will be stored as

    <user account>.psk - Give this to <recipient account>

Prior to key exchange rendezvous the contact must also have generated a key for the user. The passphrase protecting the PSK should somehow be exchanged before/during/after meeting. When users return to their clients, they connect the removable media to their **RxM** and issue command `/psk` to Transmitter computer, that sends an encrypted command to Receiver program, that in turn prompts user to select path to keyfile and once it's selected, to enter the PSK decryption passphrase. If the ciphertext can be authenticated and decrypted with the resulting key, the plaintext (rx-key and rx-hek) are added to Receiver program's contact database. 

## WARNING! If user connects PSK transmission media to their TxM instead of their RxM, all security of that TFC endpoint should be assumed to be lost permanently.

Once the keyfile is imported from removable media, it is overwritten with tool `shred`, and the user is advised to physically destroy the media to ensure no data leaves RxM. This must be done because the contact's removable media might have contained malware that exfiltrated sensitive keys. User should assume any device connected to RxM steals all data. Therefore the device must never be returned to contact. It is the responsibility of the contact to know they can't have their device back.

##### Ideas for PSK password delivery

* A secret exchanged verbally during meeting where keyfile is delivered

* A secret or reference to a secret delivered over end-to-end encrypted call (e.g. Signal, the fingerprint of which has been verified) after verbal verification that no issues occurred during keyfile transport.

* Secret delivered separately (e.g. on a Yubikey). Any mediums used to carry (part of) the password should also be destroyed.

* Passwords should not be included on PSK delivery media itself, as it already contains the 256-bit salt that is essentially the same thing.

## Challenges with End-to-end encrypted group conversations

TFC offers the users a possibility to establish group conversations. In TFC, group conversation is nothing but an agreement between multiple users to make the Transmitter program of each group participant multicast messages to multiple recipients, and to create new window to Receiver program to which multiple users are allowed to redirect their private messages to. Redirection is done by prepending message with a header that contains the window name (happens automatically when group is selected). Window creation, management and selection also happen automatically with encrypted commands whenever user edits members of group and selects between groups and contacts.

If user selects group, any message/file is sent to each member encrypted with the key that would be used to send private messages to that contact. If messages or files longer than one packet are sent to group, the message is sent to one contact at a time. While it means some users will receive the message/file sooner, having the ability to send entire data to as many users as possible has priority over keeping conversation synchronized (for example, were the serial interface to disconnect for a moment, multiple contacts might lose the ability to decrypt the long transmission when a single assembly packet was dropped).

TFC gives user a choice on whether members of group are notified about user adding more contacts, or if user is removing members from their side of the group. Removed members by design never get notification about them being removed.

Messages about leaving the group are gentlemen's agreements. Therefore in a group of Alice, Bob and Charlie, if Bob leaves the group and sends a notification about it, Alice and Charlie are given a warning that unless they remove Bob from their group, any message they send to group should be assumed to be still readable by Bob. Bob doesn't even have to modify Receiver program to do that. All he needs to do is join back to group and not send a notification about it to the contacts; Since groups by design use keys established between individual contact pairs, preventing this kind of 'eavesdropping' would require additional key exchanges or proprietary software clients which is again a horrible idea.

## Removal of metadata
The types of metadata include at least geolocation, identity of users, information about content, the quantity and schedule of conversation and the structure of communicating network.

As TFC acts as an encryption plugin on top of existing clients, it can not defeat all metadata by itself. The geolocation and identity of users can be hidden by connecting to XMPP-server via Tor network. An additional layer of security can be obtained by connecting into XMPP-server that acts as Tor hidden service. Content of messages is always encrypted, but hiding the information about maximum length of message (that can reveal e.g. file transmission) is harder. TFC features a special configuration called trickle connection (the equivalent of traffic flow confidentiality in IPSec), where the TxM constantly outputs noise messages to receiving devices of contact or members of a group. Because files are sent inside the trickle packets, in addition to maximum length, the type of sent packets, and the quantity and schedule of communication are hidden. The fact packet was noise is only revealed after decryption, thus metadata stays hidden even if adversary exploits NH. 

TFC helps user in obfuscating the structure of communicating network by allowing user to use different account with each contact. In an ideal situation, a group of five users connect to each other over five Tor hidden service XMPP servers using accounts so that only one contact is added for each account on each server. Use of TFC will be obfuscated with OTR tunneling. If servers are not co-operating, they will not be able to tell messages are part of group conversation (In the future, depending on how DP5 will be implemented, temporary XMPP-accounts the server sees might only be linked by knowing a cryptographic key.)

TFC can not hide the identity of user if NH can be attributed to them. Use of dedicated (unregistered) laptop with no persistent memory, running Tails Live distro, and that connects to network via random public access point is recommended.

## Trickle connection design

Trickle connection is enabled by issuing command `/set trickle_connection True` in Transmitter program, restarting the program and selecting a contact or group for the trickle session. The Receiver program handles noise packets from all contacts without any alterations to settings. To maintain per-message forward secrecy, Transmitter program will have to rederive keys between each message. This is troublesome. If NH or RxM of recipient of any participating user goes offline for extended periods, catching up with the key state after coming back online might take extended periods. The only existing solution for this is to ensure client uptime. The problem can be mitigated by ensuring Receiver program is running on fast hardware and that delays used in trickle connection are high. Note that altering the trickle connection delays can uniquely identify communicating parties regardless of XMPP accounts.

Under the hood, Transmitter program handles trickle connection with five processes: input process, sender process, two instances of noise packet generator processes and a logging process. The input process adds headers and padding to message/file/command assembly packets and places them into either message, file or command queue. The noise packet generator processes fill noise packet or noise command queues.

Sender process is an infinite loop that loads a boolean value for message/command/file queue, and based on the result, picks a queue from list that is guaranteed to have 255 bytes long block of plaintext data. Selecting the queue with index is constant time (Python is high level language, so guarantees are hard to make). To reduce the attack surface further, the queues are loaded under ConstantTime context manager that returns 100ms later. The actual runtime of function is much shorter.

Once a file/message packet is loaded from a queue, it will be multi-casted to recipient/group members specified at the start of the program. The delivery of packet is again done under ConstantTime context manager that obfuscates slight issues with timing (XSalsa20-Poly1305 is a constant time cipher but python code around it is not). To add further security, the Constant time value is altered with random delay specified by Kernel CSPRNG. Between each sent packet, `sender_process` checks under separate constant time context manager if a command is available and either outputs the command or a noise command.

All output packets are forwarded via multiprocessing queue to logging process that will determine whether the packet will be added to logfile. This prevents issues with IO blocking that might affect sender process and reveal when TFC is being used.

By enabling setting `long_packet_rand_d`, a wider range of random delay (loaded from /dev/urandom) can be added to ConstantTime functionality. Due to the uniform nature of randomness, use of trickle connection can be determined with simple statistical analysis, thus it should only be used to defeat simple spam guards used in IM servers.

## Attacks against TFC

### TxM pre-compromise
Compromise of TxM completely undermines the security of TFC. To protect the user, the installer `install.sh` is authenticated with 4096-bit RSA signature the verification key of which is imported from key server based on pinned key fingeprint that is embedded to the one-liner. The installer automatically cuts all network connections as soon as all dependencies have been downloaded to minimize the window of opportunity to compromise the system. If user is targeted by a nation state during setup and TxM is compromised, **no security can be achieved**. This is the case for all secure communication tools that are obtained from network. The compromise can however be detected to limited extent: The amount of .pcap -data to audit is finite, and as TxM never knows what’s on the reception side of the data diode, the receiving end can be plugged into spectrum analyzers. These devices can see hidden signals, because no information is missed: the displayed output is the result of FFT calculations. Since optocouplers are not analogue, analyzing the output from optocoupler's Rx side should also reveal covert channels as any signal that turns the Tx-side LED on enough to activate Rx-side photo diode, will raise the Rx-side V_OUT to VCC (5V).

### RxM remote exploitation
Even though Receiver program does it's best to drop invalid packets and authenticate all ciphertexts prior to decryption and handling, the device has constant window of opportunity to be exploited by a carefully crafted packet. The malware delivered as payload might then show arbitrary messages. These messages are however very likely out of context, as there is no way for adversary to obtain knowledge about the content of plaintexts. Additionally, if the Bob's Receiver program showed forged messages and logging is enabled by both parties, the attack can be detected by cross-comparing TxM side log of Alice with RxM side log of Bob and vice versa. To detect malware that displays different messages than it logs, an extended audit stage -- where messages are either videotaped or observed in real time -- is needed.

### RxM covert channel exfiltration
In cases where RxM is exploited via serial interface, any covert channels (e.g. wireless, optical or mechanical) could be used to exfiltrate data from RxM. For example:

* A nearby smart phone could listen to emitted FM signals ([GSMem](https://www.usenix.org/node/190937), [AirHopper](https://www.youtube.com/watch?v=2OzTWiGl1rM))
* A nearby smart phone could listen to TxM/RxM keyboards ([(sp)iPhone](http://www.cc.gatech.edu/~traynor/papers/traynor-ccs11.pdf))
* Heat emissions could leak data from RxM to a nearby device ([BitWhisper](https://arxiv.org/pdf/1503.07919.pdf))
* Fan sound pitch changes could transmit data from RxM to a nearby device ([Fansmitter](https://arxiv.org/pdf/1606.05915.pdf))
* All mechanical drives (HDD, CD-drive, floppy/zip/tape drive) could produce sounds ([CDitter](https://www.anfractuosity.com/projects/cditter/), [DiskFiltration](http://arstechnica.com/security/2016/08/new-air-gap-jumper-covertly-transmits-data-in-hard-drive-sounds/))
* Sounds could even be inaudible, e.g. speakers could produce ultrasound ([O`Malley, Choo](http://aisel.aisnet.org/cgi/viewcontent.cgi?article=1168&context=amcis2014))
* RxM screen / LEDs might blink to a camera of nearby networked device. ([Guri, Hasson, Kedma, Elovici](https://arxiv.org/pdf/1607.03946.pdf))
* Scanners could read commands from blinking light ([Shamir](http://www.databreachtoday.com/black-hat-keynoter-beware-air-gap-risks-a-7442))
* USB HID devices could exfiltrate data from system ([Veres-Szentkirályi](https://techblog.vsza.hu/posts/Leaking_data_using_DIY_USB_HID_device.html))
* USB cable could be used as an antenna to exfiltrate data ([USBee](https://thehackernews.com/2016/09/usbee-airgap-computer.html))
* Monitor's LED indicator could exfiltrate data ([Sepetnitsky, Guri, Elovici](http://ieeexplore.ieee.org/document/6975588/))
* HDD LEDs could exfiltrate the data by blinking ([LED-it-GO](https://arxiv.org/pdf/1702.06715.pdf))


### Shoulder surfing
TFC allows users to quickly clear all screens by pressing space button twice, followed by enter. After this, messages can be returned with command `/msg <account>`. If user wishes to clear ephemeral message log, they can issue the command `/reset`. Finally user can enable the setting `double_space_exits` on Transmitter program to enable panic exit functionality. With the setting on, command `/clear` can still be used to clear TFC screens.

Display clear/reset is disabled on NH and Pidgin during trickle connection because command needs to be transmitted in encrypted form to RxM to prevent NH from figuring out commands are being issued. During trickle connection, the command packet containing the clear command will depend on command packet queue length. Also depending on delay settings, it might take a while before the screen clearing command is delivered to RxM.

### Malicious file delivery
TFC by default requires user to enable file reception for group/contact(s) with command `/store on`. Receiver program does it's best to show user what kind of packet is being delivered but this information is gentlemen's agreement and can trivially be spoofed by the sender. GNU/Linux offers robust security and requires user to manually execute the file, but zero days might still cause problems: Malware sent by frenemies can again, cause data loss or make Receiver program show arbitrary messages.

### CT-only attack

TFC uses strong XSalsa20 encryption that provides computational security against decryption without the correct key. Refer to [documentation](https://cr.yp.to/snuffle.html) of the cipher for more information.

### Existential forgeries

TFC uses state-of-the-art Poly1305-AES algorithm in encrypt-then-MAC form, that provides computationally secure message integrity and authenticity. Refer to [documentation](https://cr.yp.to/mac.html) of the MAC algorithm for more information.

### Replay attacks

Receiver program stores the value of latest accepted hash ratchet counter value to contact database and raises replay-attack warning if previous hash ratchet counter value ever repeats. Additionally, as new MAC key is derived for every message, the older authentication and decryption key no-longer exists: Even if the counter could be bypassed, the MAC verification would fail with wrong key.

### TEMPEST attacks
The average user is unable to provide high assurance EMSEC to their end points against TEMPEST monitoring. Briefly explained, all keyboard and display cables act as weak antennas when electricity is passed through them. By collecting these signals using sophisticated equipment, the attacker is able to log keystrokes and view screen content. An active version of this attack, done by illuminating retro-reflector implants, grows the range from “across the street” to more than 10 km. As far as we know, TEMPEST still requires a tasked team; Currently, such attacks are virtually impossible to prevent, but fortunately the expense of these attacks grows linearily with the number of targets. Thus, these attacks can be agreed be truly targeted, and to strike the proper balance between individual privacy and collective security.

## Error tolerance

### Serial interface data transmission errors
Transmitter program and nh.py add adjustable Reed-Solomon erasure code to all datagrams sent over serial interface. This allows reconstruction of packet even in the case of significant errors during transmission.

Whereas short transmissions can be trivially resent, long transmissions have to be canceled first. Recipient should notify sender if errors occur between their NH and RxM, so that the sender can restart the transmission. The physical architecture of TFC makes automation of packet re-transmission impossible. While not currently implemented, would users experience major issues, packets could be sent e.g. using (3,1) repetition code. The larger the file, the more likely it is that an unrecoverable transmission error will occur. Large files in TFC can be sent with `/fe` file export command. This will automatically compress data, encrypt it using a random key, and output the ciphertext to NH. User can then manually send the encrypted file to contact using e.g. Pidgin file transmission feature or [OnionShare](https://onionshare.org). Recipient must then import the file using `/fi` file import command and enter the file decryption key the recipient has manually sent to contact over TFC.

## Code security

#### Type validation
TFC uses type annotations for mypy static type checking and is developed on PyCharm IDE that enables type-checking during development.

#### Error conditions
TFC uses balanced mix of EAFP and LBYL error handling, that in any unrecoverable situation raises CriticalError, that terminates processes and gracefully exits the program. 

#### Pinnned library hashes
TFC installer (install.sh) contains a list of pinned SHA256 hashes for files in TFC's GitHub repository. These include the PIP `requirements*.txt` files that have pinned SHA512 hashes for dependencies. Dependencies downloaded over APT are verified only with associated certificates. Issues with small key sizes and private key security in APT are unfortunately unfixable by us, but TFC downloads APT dependencies first to minimize the reaction time for [MOTS](https://en.wikipedia.org/wiki/Man-on-the-side_attack)/MITM attacks and to minimize the transmission time.

#### PGP signed installer and private key security
TFC installer (install.sh) is PGP-signed using 4096-bit RSA key. This public key's fingerprint will be the root of trust for the project. The private key is generated, and the code is signed with permanently airgapped system to ensure exfiltration security of PGP private key.

#### Unittests
TFC uses Travis CI with unittest coverage report (work in progress) to ensure proper operation. Cryptographic functions are tested with official test vectors where available (unfortunately Argon2 bindings do not allow all inputs for KAT test).

#### Shell-injection immune code
All `subprocess.Popen()` function calls load their variables via `pipes.quote()` to prevent shell injection from user's TxM. Functions used in processing received packets from contacts never contain Popen calls.

#### Principle of least priviledge
Files accessed with open(filename, permissions) have minimal amount of write/overwrite rights.
