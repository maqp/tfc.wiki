To meet it's security goals, TFC's hardware layout differs from previously existing systems. Thus, the design may at times appear inconvenient or overly complex. This document explains the design rationale of TFC in detail, and compares it against current state of the art protocols such as the Signal protocol.

## The issue of end-point security

All programs from secure messaging tools to operating systems are written by imperfect humans. As writing formal proof of correctness for even the simplest application is a practical impossibility, all programs should be assumed to contain bugs. These bugs can sometimes endanger the security of the system passively (due to eventual erratic behavior), or they can introduce vulnerabilities that can be exploited by attackers with malicious code:

All proper end-to-end encrypted (E2EE) messaging systems store private key(s) exclusively on user's device (endpoint). The holy grail of attacks against E2EE systems is called exfiltration where the sensitive data, namely the private keys or plaintext messages, are stolen from the endpoint. The attack is directed against the [trusted computing base (TCB)](https://en.wikipedia.org/wiki/Trusted_computing_base) of the target system. The overwhelming majority of TCBs are connected to network and compromising them with properly polished exploit is trivial and undetectable.

![](https://www.cs.helsinki.fi/u/oottela/tfcwiki/secdes/1.jpg)

Depending on protocol design of messaging system, the exfiltrated private key can be leveraged in a number of passive and active attacks, that allow decryption messages in transit.

A messaging program can not protect the user by itself. Even if it was somehow perfectly written, it is only a small part of the entire software stack: by compromising for example, a more trusted part of the operating system, all security the messaging tool can provide is lost. The only way to ensure sensitive data can not be stolen from the computer is to patch all vulnerabilities in all of it's programs. Since this is a practical impossibility, computers usually mitigate the issue with personal security products (PSPs). However, [state-level adversaries have been found to test their malware isn't detected by such tools](https://wikileaks.org/vault7/#Grasshopper). As software has it's limitations, hardware configurations have been designed to provide more robust security.

### Moving algorithm and keys to secure environments

One attempt to provide security against exfiltration is to generate and store keys, and handle encryption on a smart card or hardware security module (HSM) -- a reduced TCB. These systems have rigorous security design that greatly reduces the number of vulnerabilities. For example, Google has introduced a prototype for secure messaging with micro-SD card shaped smart card called [Project Vault](http://www.businessinsider.com/googles-project-vault-for-secret-messages-2015-5?r=US&IR=T&IR=T). This is great in the sense that sensitive keys stay protected and that cryptographic implementations can be trusted during runtime. However, despite best efforts by companies, it is extremely difficult to verify there are no vulnerabilities, that governments have not [coerced company to insert backdoors](http://www.reuters.com/article/us-usa-security-rsa-idUSBRE9BJ1C220131220) or that government agencies do not [replace products shipped to customers](http://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/). The major issue is, even if the design of the smart card is perfect in every aspect, it does not guarantee confidentiality of communication: 

![](https://www.cs.helsinki.fi/u/oottela/tfcwiki/secdes/2.jpg)

Plaintext messages are still written using a keyboard connected to the insecure host computer. Thus, if an attacker has compromised the operating system, plaintext messages can be accessed prior to encryption and after decryption. Malware can upload messages in real time, or cache them for later exfiltration. So, while smart cards and HSMs are excellent for e.g. digital signatures, they are not the missing solution for secure messaging.

### Moving cryptographic operations, keys, and plaintext handling to air gapped system

For secure communication, the general recommendation is to use something like 
[PGP](http://curtiswallen.com/pgp/) 
[on](https://www.youtube.com/watch?v=D_xrlAGzQfs) 
[an](https://www.schneier.com/blog/archives/2013/10/air_gaps.html) 
[air gapped](https://thetinhat.com/tutorials/misc/security-tools-journalists.html) 
[system](http://blog.cryptographyengineering.com/2013/03/here-come-encryption-apps.html). 
This is a significant improvement over smart cards, as the entire TCB -- including plaintext IO -- is moved to a computer that can not be reached from network directly. 

The issue with air gap is, the window of opportunity for malware to jump over the air gap never closes.

The coarse overview of the attack is as follows: The attacker first exploits the networked computer with sophisticated malware. Then, the first time an encrypted message is received from contact, the malware spreads to air gapped computer via the ciphertext transmission media, e.g. pen drive. The next time reply is sent to the contact, the malware covertly exfiltrates the private key and any captured key strokes (including the password that protects the private key) using the transmission media to networked computer, and forwards them to the adversary in network.

![](https://www.cs.helsinki.fi/u/oottela/tfcwiki/secdes/3.jpg)

The primary tool for air gapped messaging has always been PGP which is problematic as it lacks forward secrecy: Once the private RSA key is compromised, all past and future messages protected by the key can be decrypted passively. While no examples of malware targeting PGP have yet been found, some malware such as [Stuxnet have already demonstrated the capability to jump over air gaps](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7122176) and [NSA's modular payload UNITEDRAKE with plugins SALVAGERABBIT and GROK](https://theintercept.com/2014/03/12/nsa-plans-infect-millions-computers-malware/) have been written for remote file exfiltration and key logging.

### Expanding on the idea of air gaps

A simple air gap is clearly not enough. However, by carefully evaluating each step of previous example in isolation, a way to secure the end point becomes apparent:

1. The TCB on air gapped computer remains `clean` (which is not the same as `invulnerable` -- it simply means "not `infected`") as long as ciphertexts are only exported, and a `clean` (=separate, never before used) removable media is used every time.

2. If output of ciphertexts is permanently seized, the user can import an arbitrary number of ciphertexts to the air gapped computer. As long as the used removable media is never connected to any system again, no malware that propagates to the air gapped computer has a return channel it can use to exfiltrate keys or plaintexts.

However, a significant problem has now arose. Humans do not communicate in a way where Alice first asks all the questions she will ever ask, and Bob then replies to all of them. Communication is turn-based and by itself, a system based on the two steps above is unusable.

The major discovery and core idea of TFC is the realization that the two steps don't have to happen on the same air gapped computer. The solution is for each endpoint to have three separate computers: A split TCB where one computer only outputs ciphertexts, and another only receives ciphertexts. The third computer acts as a protocol converter that relays ciphertexts between user's air gapped computers and network.

To enable real-time instant messaging on such a system, removable media must be replaced with unidirectional data transmission lines. This assumes asynchronous data transmission over mediums such as UDP packets over Ethernet, or asynchronous serial communication. But how is unidirectionality guaranteed? Running only a listener program on receiver computer is not high assurance: malware that propagates to that system can trivially add sender functionality to establish a return channel. The answer is to remove the return channel on hardware level. This is not easy: features such as auto MDI-X make it impossible to enforce unidirectional UDP transmission over Ethernet. A more simple transmission protocol is required and for that, serial interfaces like RS232 and UART fit perfectly.

##### Trust but verify
While serial interfaces most likely have more than just rule-based limitations on Tx/Rx pin assignment, more assurance should be sought. To guarantee unidirectional behavior, a simple hardware device called data diode is required in between sending and receiving serial interface. Data diode is a device that takes advantage of the laws of physics to limit the direction of data flow. The data diode used in TFC is a slight modification to [the design by the pseudonym Sancho P](https://imgur.com/a/5Cv19). (Earlier data diode designs are based on [the work and paper by Douglas W. Jones and Tom C. Bowersox on RS232 data diodes](http://homepage.cs.uiowa.edu/~jones/voting/diode/RS232tech.pdf).)

![](https://cs.helsinki.fi/u/oottela/tfcwiki/secdes/4.png)

This data diode makes use of two transducers that form a unidirectional gateway. On sender side, depending on whether the output bit is one or zero, the high or low signal from serial interface's Tx-pin turns the LED inside the HCPL7723 optocoupler on and off. The state of the LED is detected by the optocoupler's photodiode, and the reproduced signal is then amplified by the optocoupler's TIA and finally fed into the Rx-pin of receiving serial interface.

This optical gap is guaranteed to be one way, because while LEDs show a weak [photoelectric effect](https://en.wikipedia.org/wiki/Photoelectric_effect), photodiodes (excluding Ternary and quaternary GaAsP photodiodes) do not emit light.

The hardware configuration that combines data diodes with split TCB has impressive security guarantees. It sets a one-time price tag on endpoint security. As long as transmitter computer doesn't output sensitive data (due to programming error or pre-existing malware), the entire system remains secure against **remote** key exfiltration with malware. The malware can not propagate from networked computer to transmitter computer, and malware that propagates to receiver computer is unable to exfiltrate data.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/secdes/5.jpg)

The data diodes in the illustration above are denoted with standard diode symbol: Data can flow through them in forward direction, but not in reverse direction.

## Security overview and roles of TFC computers

### Transmitter module (TxM)

Transmitter program on TxM reads input from user and based on that, encrypts, signs and outputs messages/files/commands. By design TxM requires the capability to output data to network. As malware could easily use the same channel to covertly output sensitive keys and plaintexts, TxM has the requirement to remain `clean`. 

During setup, TxM has similar amount of security against `infection` as all standard end-to-end encrypted tools have throughout their use. Setup of TFC on TxM therefore introduces a race hazard that ends after installer has downloaded all dependencies and programs, and disconnects TxM from network. If TxM wasn't infected during the setup phase, the hardware data diode prevents all inbound traffic and permanently protects TxM from remote compromise. TxM is the only device to have such property, and is therefore the only device trusted to generate private keys for communication (X25519 key pairs and PSKs).

### Receiver module (RxM)

Receiver program on RxM receives, authenticates, decrypts and processes messages, files and commands it receives through serial interface and the data diode. The data diode ensures that infiltrating malware is unable to exfiltrate sensitive keys / plaintexts from RxM. Excluding public keys, all received packets are encrypted and signed with XSalsa20-Poly1305. Because RxM must by design receive data from network, and because serial interface's software stack is with overwhelming probability not `invulnerable`, a determined attacker can with high probability run arbitrary code on RxM.

Because of this, Receiver program is not trusted to generate keys for communication purposes: the key or the entropy used to produce it might have been sent in by the attacker. Additionally, Receiver program might show arbitrary messages that appear to come from a contact. Such an attack is impossible to prevent, but not only are the messages going to be out of context with very high probability, they can most likely be detected by cross-comparing log-file, or by running an extended audit phase where sent and received messages are recorded or observed.

### Network handler (NH)
TFC is designed with the assumption NH is compromised by attacker immediately. As the IM client running on NH only relays public keys and signed ciphertexts, the harsh (and often deserved) critique received by libpurple is **not** a security issue the same way confidentiality of PGP ciphertexts do not depend on whether attacker controls email servers; NH is not part of the TCB, it is part of the ciphertext routing network.

There is however a lot more to security than just encryption. NH is problematic in terms of anonymity: If the device is compromised, any files, hardware IDs, public IP addresses and data collected by sensors such as webcams, microphones and Wi-Fi cards that can be attributed to the user, can reveal user's real life identity to the attacker.

## Cryptographic design

##### Modern ciphers
TFC uses 256-bit XSalsa20-Poly1305 authenticated encryption to protect all communication and persistent data. All variable length data is padded prior to encryption to hide plaintext length. The 192-bit nonce is generated using Linux Kernel's GETRANDOM(0) syscall, that draws entropy from ChaCha20 based CSPRNG. Keys are exchanged over Curve25519 Diffie-Hellman (X25519) or PSKs that like all persistent user data, is encrypted with key derived from password and 256-bit salt using Argon2d when written on disk.

##### Forward secrecy
Forward secrecy is the process of using ephemeral keys to prevent retrospective decryption of intercepted ciphertexts with keys that are compromised from endpoint at some point. TFC provides per-packet forward secrecy with what's called a hash ratchet. Each sent ciphertext is delivered with a value called hash ratchet counter (harac for short). The harac is an eight byte zero-padded bit-string (64-bit counter space lasts for 100 years at rate of 5 billion packets / second) that tells each RxM how many times the initial PSK / key derived from X25519 shared secret has been passed through a hash algorithm or, a chain of hash algorithms in the case of TFC. The entropy of initial key is 256 bits, thus no salt or slow hash functions are necessary.

During transit the hash ratchet counter value is encrypted with a static key called header encryption key (`HEK`) that is either independently generated, or domain-separated from X25519 shared secret using the KDF. Static nature of `HEK` is not a problem as the nonce space is massive (192 bits) and because the plaintext is known to passive eavesdropper. Providing confidentiality to hash ratchet counter is not mandatory, but it might in some cases hide metadata about quantity of communication. Additionally the associated MAC provides security against maliciously altered harac values, that would DoS Receiver program when it thinks it has missed e.g. hundred million messages.

TFC does not use Signal-style double-ratchet (hash-ratchet + Diffie-Hellman ratchet), because it would require user to manually type new public key after every received message; Such protocol would be unusable. TFC does however allow users to re-initialize the ratchet by re-adding the contact. The procedure does not mix in entropy from previous key. This is because depending on packet loss, hash ratchets of TxM/RxM computers might have different states, which in turn would lead to different keys being derived by users. Not even additional persistent, domain-separated static keys for this purpose should be carried across key exchanges, as failure in synchronization of keys from TxM to RxM would desynchronize keys.

##### Endpoint security vs Future secrecy/self-healing keys
Due to lack of Diffie-Hellman ratchet, TFC is unable to provide a property called future secrecy. What it means is, if TFC's private keys are compromised at any point, the adversary can decrypt all messages until user agrees a new key over X25519, or exchanges a new PSK. While Signal avoids this problem by constantly mixing in new entropy, the effectiveness of future secrecy can be questioned: If private keys of Signal are stolen at any point, it's highly likely that the end-point is infected with malware that can exfiltrate all future keys and/or plaintexts to the adversary.

Future secrecy is effective in cases where adversary compromises only a limited set of keys, if decryption attack with keys is only passive, or if MITM attack that leverages the keys seizes at some point. It should be emphasized that weak endpoint security of networked TCBs is not the fault of messaging tools. However, not addressing the issue in documentation's threat model can put users in danger. Future secrecy is by no means a bad thing and having it on networked TCB is great. TFC is unable to provide it, but in turn it can provide what networked TCBs can't -- security against remote data exfiltration.

##### Mixing of key entropy vs initial key security
The future secrecy property in Signal also avoids the issue of using weak keys for extended periods, because new entropy is constantly mixed into Kernel CSPRNG and from there into DH key pairs. TFC is unable to mix in new entropy, and is thus dependent on the security of the initial key. All keys are generated using GETRANDOM(0) syscall, that on modern Linux Kernels (3.17 and newer) block when internal state has less than 128 bits of entropy. TFC's startup routine waits for Kernel's `entropy_avail` counter to indicate pool has at least 512 bits of entropy before any keys are generated. Generated keys can therefore be assumed to be secure even if Transmitter program is run on a live distro. Instead of mandating minimum Kernel version of 3.17, TFC expects 4.8 or later; This ensures both that GETRANDOM(0) syscall is available, and that it utilizes the newer ChaCha20-based compressor. The hash ratchet, GETRANDOM(0) based CSPRNG compression and KDF for subkey generation are all based on what's called the hash chain.

##### Hash chain
TFC hashes data by mixing and chaining SHA3-256, Blake2s and SHA256 digests. The construction of hash is essentially

    def hash_chain(message: bytes) -> bytes:
        d1 = sha3_256(blake2s(sha256(message)))
        d2 = sha3_256(sha256(blake2s(message)))

        d3 = blake2s(sha3_256(sha256(message)))
        d4 = blake2s(sha256(sha3_256(message)))

        d5 = sha256(blake2s(sha3_256(message)))
        d6 = sha256(sha3_256(blake2s(message)))

        d7 = sha3_256(message)
        d8 = blake2s(message)
        d9 = sha256(message)

        # Mixing phase
        x1 = xor(d1, d2)
        x2 = xor(x1, d3)
        x3 = xor(x2, d4)
        x4 = xor(x3, d5)
        x5 = xor(x4, d6)
        x6 = xor(x5, d7)
        x7 = xor(x6, d8)
        x8 = xor(x7, d9)

        return x8

In case where the the hash algorithm or implementation of it is not secure, this construction prevents single hash function that outputs a low entropy digest from compromising the entire construct. It also distributes trust of pre-image resistance on each algorithm. Finally, by creating digests in multiple orders, an individual malicious, stateless hash function is unable to reliably determine what kind of value it should output in order to compromise the mixing phase; A malicious algorithm guessing it's position in construction will eventually cause a key state mismatch.

##### Deniable authentication
Since ciphertexts are signed with symmetric Poly1305-AES MACs (as opposed to digital signatures in e.g. PGP and iMessage), messages in TFC do not include cryptographic proofs about message's authorship; The conversing parties -- Alice and Bob -- are both in possession of the keys they use to sign and verify messages they send each other. This means that Alice can be sure Bob was the sender of the message (because she knows it wasn't her), but also, that Alice can't show the message to third party and prove Bob wrote it, because Alice could also have created the message and the MAC.

##### On MAC publishing
OTR-protocol has an interesting feature: it publishes expired MAC keys after session ends. This allows any third party to forge conversations afterwards. TFC is unable to do this because hash ratchets are deterministic; Even if the Poly1305 MAC keys were domain separated from the normal hash ratchet's message keys, Receiver program of Alice could not notify Transmitter program of Bob which messages it has received. Were MITM attacker Mallory to prevent flow of messages to Alice, the second message from Bob would contain MAC key of first message (the sessions last until next manual key exchange). As stream ciphers are malleable, this would allow Mallory to create an undetectable existential forgery in case she knows the plaintext content of the first message for whatever reason (e.g. high priori-probability or if message is reply to some message displayed by malware on Bob's RxM).

##### No snake oil promises about sender based control
Sender based control is the act of removing decrypted data from the possession of recipient. It is **not** a security feature that protects sender from recipient. Sender based control is a gentlemen's agreement that states sender can edit content of recipient's display or log file. Trying to enforce that rule and advertise it as a security feature for sender is snake oil because having such capability requires software to limit the rights of the recipient. This would require messaging software to be proprietary; TFC is free and open source software (FOSS) for a very good reason: It's much harder for nation states to coerce backdoors into FOSS tools. Because TFC is FOSS, it means any user can trivially edit their Receiver program to not remove the messages asked by the sender (this would probably require commenting out 1..3 lines of code). Secondly, even if TFC was proprietary software, there is no magical crypto dust that makes recipient unable to take a screenshot, or use an external camera to record incoming messages.

TFC does however provide sender based control over **partially** transmitted data. What this means is, all messages and files longer than 254 bytes (when compressed) are sent over multiple assembly packets. The content spread to multiple packets is encrypted with inner layer of XSalsa20-Poly1305, the key of which trails the ciphertext. As long as packet delivery is canceled before the 1..2 last assembly packets that contain the key are sent, the recipient is unable to decrypt the long transmission. This unfortunately makes partial transmissions impossible in cases where for example, a dissident must quickly upload as much of the data as possible before their door gets busted down. Such situations are however likely to be much rarer than those where user realizes they've been sending a large message/file to a wrong recipient.

TFC's command `/whisper` allows user to send message to recipient and request it not to be logged. The request is accepted as long as recipient doesn't change the behavior of their Receiver program. It is meant to be used by conversing parties as a mean to choose what messages are logged, assuming recipient agrees to it. This helps keep some messages off-the-record: Users might for example want to log everything but keys used for decryption of imported files. This might appear counterintuitive, but at no point is this behavior advertised as sender based control, only as a convenience feature.

## Master key derivation
During the initial launch, Transmitter and Receiver programs generate a 256-bit salt. The two programs then prompt user to enter and confirm a master password, that is fed together with salt into Argon2d -- a state of the art PBKDF. The configuration optimizes security by scaling threads to match the CPU, and by increasing memory requirement until key derivation takes at least 3 seconds. The number of Argon2d rounds is fixed to conservative 25. This adds security to passwords against attacker that physically compromises the system, but isn't enough if user has chosen a weak password.

The hash chain digest of the master key is stored together with salt, memory and thread settings into file `{tx,rx}_login_data`. The master key will be derived from password (entered into login screen) and salt every time Transmitter and Receiver programs are launched. Forgetting the password or tampering/deleting the login data file renders all user-data inaccessible. You have been warned. Under the assumption password remains unbreakable by the adversary, encrypted databases help against following problems:

##### Wear leveling:
All data is encrypted before it touches the hard drive: These are increasingly becoming SSDs that don't overwrite data the way magnetic drives do. Additionally, SBCs such as Raspberry Pi also use flash memory cards for persistent storage and have same problems.

##### Physical data exfiltration:
In the case where adversary has not remotely exploited RxM with keylogger that copies TFC master password, physical access where encrypted data is merely exfiltrated means attacker is unable to access sensitive data. Similar protection can also be obtained with Full Disk Encryption (FDE) and by ensuring the encrypted disk is not mounted during off-hours. TFC keeps data secure even when FDE drive is mounted but TFC is not running. 

##### Physical data tampering:
Since data is encrypted with authenticated encryption (XSalsa20-Poly1305), any tampering results in MAC error with correct password. If however the hash or salt in login data has been tampered with, user only gets a warning that the valid password was incorrect.

##### Impersonation:
In situations where TxM and RxM operating systems are left powered on (something user should never do) but TFC master password hasn't been given, encryption of data prevents impersonating as the user.

##### File metadata:
All fields in databases are padded prior to encryption. With groups and contacts, there is a maximum number of contacts, groups and group members (user-adjustable with `/set` command). Database is padded accordingly to hide the content and length of data in fields.

## Secure communication between TxM and RxM

Messaging applications have practically always consisted of two parts: input box and conversation window. In TFC, Transmitter program is essentially the input box (with visible input history and some output) and Receiver program is the conversation window. To decrypt messages from Bob, Receiver program of Alice must have a copy of the symmetric encryption key used by Transmitter program of Bob. To make conversation easy to follow on one screen, messages sent by Alice must also be displayed by her Receiver program. As Receiver program is not trusted to generate symmetric keys, a way to deliver them from her TxM is needed. Additionally Transmitter and Receiver programs need to have a synchronized state (e.g. settings and active conversation window). To maintain that, instead of entering commands into two computers every time, Receiver computer should be managed via Transmitter computer to furthest extent with commands. But how should the commands and symmetric message keys be delivered from TxM to RxM?

Removable media is slow, introduces running a cost and risks data remanence that endangers forward secrecy. Separate data diode enforced channel from TxM to RxM is problematic as serial name (e.g. `/dev/ttyUSB0`) mapping is not persistent. Even with UIDs and dedicated interfaces, users could still mis-configure data diode wiring: TxM might therefore output sensitive data intended for RxM to NH. In such case infected NH and RxM might fool the user into thinking data was correctly sent: TxM can't tell to what device it's outputting data. RxM on the other hand might accept volatile commands from NH as it thinks they came from TxM, and remove PSKs (exchanged over expensive travel) or logs.

Commands and message keys clearly need to be encrypted before delivery and in such case users might as well route them via NH: This greatly simplifies the hardware layout and reduces cost. The symmetric encryption key for this purpose is called `local key`, and it needs to be delivered from TxM to RxM somehow. The key can not be derived from password, because [on average users choose 40 bit passwords](https://www.microsoft.com/en-us/research/publication/a-large-scale-study-of-web-password-habits/) and brute forcing key space would be trivial. Public key cryptography is a bad idea as RxM might have been compromised via NH, and were it to produce a key pair known to Mallory, she could undetectably derive the shared key by combining known RxM private key with TxM's public key. Delivering the key via removable media or trusted serial interface has the same problems as the ones described above regarding message key or command delivery.

The following image describes how local key is delivered from TxM to RxM.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/secdes/6.jpg)

1. TxM generates local key **K<sub>L</sub>**, local header key **K<sub>LH</sub>**, local key encryption key **K<sub>KE</sub>** and one byte long confirmation code **cc**.

2. TxM Encrypts **K<sub>L</sub>**, **K<sub>LH</sub>** and **cc** using **K<sub>KE</sub>** (**||** denotes concatenation).

3. TxM outputs the ciphertext **CT** to RxM via NH.

4. TxM displays **K<sub>KE</sub>** on it's screen. The format is the same as Bitcoin's WIF: Base58 with integrated 8-byte checksum, sliced into even length chunks to help with typing.

5. User types **K<sub>KE</sub>** on RxM.

6. RxM decrypts ciphertext using key decryption key **K<sub>KE</sub>**.

7. If decryption was successful, RxM stores **K<sub>L</sub>** and **K<sub>LH</sub>** to key and contact databases and reveals **cc** to user.

8. User types **cc** to TxM to verify **K<sub>L</sub>** and **K<sub>LH</sub>** have been delivered to RxM. The confirmation code is designed to be as short as possible but complex enough (256 choices) so user does not attempt to brute force it. If **cc** was correct, TxM stores **K<sub>L</sub>** and **K<sub>LH</sub>** to key and contact databases and allows user to add the first contact. (After any contact has been added, a new local key can be created with Transmitter program's command `/localkey`.

#### NH Bypass

By default TFC prompts user to bypass NH before delivering the encrypted local key. This only needs to be done once and is highly recommended to minimize the risk of compromised NH recording ciphertext, and combining it with visually collected key decryption key. It is not necessary however.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/secdes/7.jpg)

The limitations of this type of local key delivery are as follows: compromised USB-to-serial adapters of TxM and RxM might log the ciphertext. RxM might have a hardware key logger, and an attacker with SIGINT tools might be eavesdropping on emissions from serial interface and RxM keyboard. In such case, it's highly likely the adversary will also be able to eavesdrop on plaintexts as they're typed. No assurance can be provided against close-proximity attackers using sophisticated tools and techniques.

## Adding contact
When user adds a contact, Transmitter program first prompts user to enter two accounts: The first one is the XMPP-account of the contact, the second one is the XMPP-account of the user, associated with the contact's account in the IM client. It then asks for a nickname for the contact and finally, what key exchange method to use.

### X25519
The X25519 key exchange is described in the following image:

![](https://cs.helsinki.fi/u/oottela/tfcwiki/secdes/8.jpg)

1. TxM generates an X25519 private key with GETRANDOM(0) syscall and derives a public key from that.

2. The public key is sent to the contact.

3. When contact receives public key they will also initiate key exchange and send their public key to the user.

4. RxM of user displays public key of contact.

5. User manually types the public key of contact to TxM. WIF key format is again used here.

6. TxM derives the X25519 shared secret from private key of user and public key of contact. By default libsodium runs the X25519 shared secret -- that might not be uniformly distributed in the key space -- through a computational extractor, namely a single pass of Salsa20 to produce the final shared key. TFC uses this shared key as a source key, and feeds it together with a public key (counter) and the type of key (context variable), into KDF hash_chain() to derive unidirectional message and header subkeys and fingerprints:

        sender_message_key    = hash_chain(x25519_shared_key + receiver_public_key + b'message_key')
        receiver_message_key  = hash_chain(x25519_shared_key + sender_public_key   + b'message_key')
        sender_header_key     = hash_chain(x25519_shared_key + receiver_public_key + b'header_key')
        receiver_header_key   = hash_chain(x25519_shared_key + sender_public_key   + b'header_key')
        sender_fingerprint    = hash_chain(x25519_shared_key + sender_public_key   + b'fingerprint')
        recipient_fingerprint = hash_chain(x25519_shared_key + receiver_public_key + b'fingerprint')

7. TxM prompts user to establish an end-to-end encrypted call with Signal by Open Whisper Systems and to verify the TFC public key fingerprints. The fingerprints are presented in decimal format to make pronunciation fast and easy on any language. We believe the proper balance between convenience and security is to always display and ask the user to verify the fingerprint, but not force them to do so (user must still enter yes, and they should add some reminder to e.g. contact's nick that fingerprint has not yet been verified). Transmitter program stores the most recent public key fingerprint pair into contact database. Fingerprints can be viewed at any later point with command `/fingerprints`. If MITM is detected during fingeprint comparison, users should select `No [keys did not match]` which aborts the X25519. They should try again later or preferably if they know each other and are able to, meet and exchange PSKs.

    As fingerprints are domain separated public keys, they can not be correlated with public keys without knowing the shared key. To understand the security benefit, assume a scenario where the fingerprints users compare are regular hashes of public keys. In situation where users communicate via Tor Onion Service controlled by adversary, that adversary is able to record the public keys and associate them with the XMPP accounts. However, the adversary has no way to tell who the account belongs to. Now, suppose the adversary is also eavesdropping and transcribing 
(
[1](https://theintercept.com/2015/05/05/nsa-speech-recognition-snowden-searchable-text/),
[2](https://theintercept.com/2015/05/11/speech-recognition-nsa-best-kept-secret/),
[3](https://theintercept.com/2015/06/08/nsa-transcription-american-phone-calls/)
)
calls: They are able to record the spoken fingerprints and associate them with person the phone is registered to. Since fingerprints are hashes, pre-image resistance of hash function prevents adversary from doing a look-up of XMPP based on fingerprint. However, if adversary hashes the public keys first, they can correlate XMPP to fingerprint table with fingerprint to XMPP table and deanonymize the XMPP accounts. Fingerprints in TFC are not so much "domain separated subkeys" but more "keyed hashes of public keys". As adversary does not know the X25519 private key of either contact, they do not know the X25519 shared key, and thus they are unable to derive fingerprint from public key, and correlate XMPP accounts with real life identities of callers.

8. TxM encrypts the contact data, **K<sub>M</sub>** and **K<sub>H</sub>** with local key **K<sub>L</sub>**.

9. TxM then outputs the ciphertext to RxM via NH.

10. RxM decrypts the ciphertext using the local key **K<sub>L</sub>** and stores the contact data, **K<sub>M</sub>** and **K<sub>H</sub>** to its key and contact database.

If one of the users manually adds the public key faster, any message sent by them too is cached until keys have been added. Dropped packets do not cause de-synchronisation of keys; The header key remains static, and it can therefore decrypt the harac that notifies Receiver program about the offset in message key's derivation state. This means both receiving devices can catch up with the Transmitter program's keys. If Receiver program detects dropped packets, it will display notification about missed packets and catches up with the key. It should be noted, that frenemies (malicious contacts) can DoS Receiver computer by sending packets with very large harac values that make Receiver program assume user has missed e.g. 100 million packets. Receiver program will prompt user to verify whether or not they would like to catch up with the purported number of hash ratchet iterations, but it's a hard problem because contact could send multiple packets that are below the set threshold (1000 missed packets). Such attacks should be dealt with by blocking the contact from the IM client, restarting Receiver program and removing the user from TFC.

### Pre-shared keys (PSKs)
X25519 is not future-proof, as quantum computers are making their way (albeit slowly). In future, a universal quantum computer with 1530 qubits will be able to break the key exchange algorithm using Shor's algorithm. This makes retrospective decryption of conversations, encrypted with keys that were agreed using X25519 trivial to break. The choices for post-quantum cryptographic algorithms is limited, and those with good security proofs such as McEliece with Goppa codes have very large (up to 1Mbit long) keys. These keys work fine with traditional platforms, but are infeasibly long to type by hand in systems such as TFC. Until trustworthy post-quantum algorithms with short keys are found, users looking for post-quantum security are stuck with pre-shared symmetric keys.

While PSKs are not practical for all cases (especially if the contact lives across the world), the majority of parties TFC is assumed to be used are close to one another, and have at least occasional face-to-face meetings during which PSKs can be exchanged. PSKs have practically indefinite lifetime, so even an expensive travel to perform key exchange might be worth it. The last thing to consider is key authenticity: The highest assurance against MITM attacks is obtained in physical meetings, and exchange of removable media containing pre-shared keys is even easier than verifying public keys aloud or comparing QR-codes.

The PSK exchange protocol is as follows

![](https://cs.helsinki.fi/u/oottela/tfcwiki/secdes/9_1.jpg)

1. TxM generates message key **K<sub>M</sub>**, header key **K<sub>H</sub>** and salt **S**.

2. TxM prompts the user to enter and confirm a password that will be told to the contact.

3. TxM derives the key encryption key **K<sub>KE</sub>** from the password and the salt **S** with Argon2d.

4. TxM encrypts **K<sub>M</sub>** and **K<sub>H</sub>** using **K<sub>KE</sub>** to create ciphertext **CT<sub>PSK</sub>** and prompts user to insert a `clean` never before used removable media, into which it stores the ciphertext and salt under file name

        <user account>.psk - Give this to <recipient account>

5. TxM encrypts contact data, **K<sub>M</sub>** and **K<sub>H</sub>** using local key **K<sub>L</sub>** to create **CT<sub>RxM</sub>**.

6. TxM outputs **CT<sub>RxM</sub>** to RxM via NH.

7. RxM decrypts **CT<sub>RxM</sub>** using **K<sub>L</sub>** and stores contact data, **K<sub>M</sub>** and **K<sub>H</sub>** to contact and key databases.

8. Users exchange removable media in a physical meeting. The password protecting the PSK should somehow be exchanged before/during/after meeting.

9. User places the removable media of contact to their RxM, issues command `/psk` to their TxM that sends a command to RxM that then opens PSK selection prompt. User then enters the password as told by their contact.

    ### WARNING! If user connects PSK transmission media to their TxM instead of their RxM, all security of that TFC endpoint should be assumed to have been lost permanently.

10. RxM derives the key decryption key **K<sub>KE</sub>** from contact's password and salt.

11. RxM decrypts **CT<sub>PSK</sub>** using key decryption key and stores contact's **K<sub>M</sub>** and **K<sub>H</sub>** to RxM's contact and key databases.

Once the keyfile is imported from removable media, it is overwritten with tool `shred`, and the user is advised to physically destroy the media to ensure no data leaves RxM. This must be done because the contact's removable media might have contained malware that exfiltrated sensitive keys and/or logs. User should assume any device connected to RxM steals all data. Therefore the device must never be returned to contact. **It is the responsibility of the contact to know they can not have their device back.**

##### Ideas for PSK password delivery

* A secret exchanged verbally during meeting where keyfile is delivered.

* A secret or reference to a secret delivered over end-to-end encrypted call (e.g. Signal, the security QR-code of which was scanned during meeting) after verbal verification that no issues occurred during keyfile transport.

* Secret delivered separately (e.g. on a Yubikey). Any mediums used to carry (part of) the password should also be destroyed.

* Passwords should not be included on PSK delivery media itself, as it already contains the 128-bit salt that is essentially the same thing.

## Challenges with end-to-end encrypted group conversations

In TFC, group conversation is nothing but an agreement between multiple users to make their Transmitter program multi-cast message / file to each member of the group, and to create new window to Receiver program to which multiple users are allowed to redirect their private messages to. Redirection is requested by prepending message with a header that contains the window name (happens automatically when group is selected). Window creation, management and selection also happen automatically with encrypted commands whenever user edits members of group and selects between groups and contacts.

If user selects group, any message/file packet sent to a member is encrypted with the key that would be used to send private messages to that contact. Regardless of to how many packets a message or file had to be split, it will be delivered to one contact at a time. While this means some users will receive the message/file sooner, having the ability to send entire data to as many users as possible takes priority over keeping conversation synchronized (for example, were the serial interface to disconnect for a moment, multiple contacts might lose the ability to decrypt the long transmission when a single assembly packet was dropped).

TFC allows users to choose whether members of group are notified about the user adding more contacts to their side of group, or if user is removing members from their side of the group. Removed members by design never get notification about them being removed. If user adds the contact back to group and notifies members about it, only an invitation / has joined message is displayed to that contact.

Messages about leaving the group are gentlemen's agreements. For example, in a group of three members -- Alice, Bob and Charlie -- if Bob leaves the group and sends a notification about it, Alice and Charlie are given a warning that unless they remove Bob from their group, any message they send to group should be assumed to be still readable by Bob. Bob doesn't even have to modify Receiver program to do that. All he needs to do, is join back to the group and not send a notification about it to the contacts; Since groups by design use same keys used in private conversations with the contacts, preventing this kind of 'eavesdropping' would require proprietary software clients which is again a horrible idea.

## Removal of metadata
The types of metadata include at least geolocation, identity of users, information about content, the quantity and schedule of conversation and the structure of communicating network.

As TFC acts as an encryption plugin on top of existing clients, it can not defeat all metadata by itself. The geolocation and identity of users can be hidden by connecting to XMPP-server via Tor network. An additional layer of security can be obtained by connecting into XMPP-server that acts as Tor Onion Service. Content of messages is always encrypted, but hiding the information about maximum length of message (that can reveal e.g. file transmission) and schedule of communication is harder. For this, TFC has a special mode of operation called Traffic masking. 

Traffic masking is enabled by issuing the command `/set traffic_masking True` in Transmitter program, restarting the program and selecting a contact or group for the duration of the session. TxM will then constantly output noise messages to receiving devices of selected contact, or members of the selected group. Because files are sent on background during traffic masking, in addition to maximum length, the type of sent packets, and the quantity and schedule of communication are hidden. The fact packet only contained noise is only revealed after decryption, thus metadata stays hidden even if adversary observes traffic from within NH. (Naturally use of NH for other purposes can indicate the possibility that user was also communicating with TFC at that time). Traffic masking makes an exception to packet output order: when a long message or file is sent to group, each contact will receive multi-packet transmission roughly the same time. This is because to hide the length of message, each member of group must receive one packet at a time. One way to see this is, it would be pointless to send a noise message to all other members while one contact receives the long transmission.

TFC helps user obfuscate the structure of communicating network by allowing user to use different account with each contact. In an ideal situation, a group of five users connect to each other over five Tor Onion Services using accounts so that only one contact is added for each account on each server. Use of TFC will be obfuscated with OTR tunneling. If servers are not co-operating, they will not be able to tell messages are part of group conversation (In the future, depending on how [DP5](http://cacr.uwaterloo.ca/techreports/2014/cacr2014-10.pdf) will be implemented, temporary XMPP-accounts the server sees might only be linkable by knowing a cryptographic key.)

TFC can not hide the identity of the user if their NH can be attributed to them. It is highly recommended user uses a dedicated, unregistered laptop with no persistent memory, runs Tails Live distro, and connects to network via random public access points.

## Traffic masking design

Under the hood, Transmitter program handles traffic masking with five processes: input process, sender process, two instances of noise packet generator processes and a logging process. The input process adds headers and padding to message/file/command assembly packets and places them into either message, file or command queue. The noise processes fill noise queues with noise packets.

Sender process is an infinite loop that loads a boolean value for message, command and file queues' status, and based on the result, picks the highest priority queue that has a 255-byte long block of plaintext data waiting. Selecting the queue with index is constant time (Python is high level language, so guarantees are hard to make). To reduce the attack surface further, the queues are loaded under ConstantTime context manager that returns 100ms later. The actual runtime of function is much shorter on platforms that meet the minimum system requirements of Ubuntu 17.04.

Once a file/message packet is loaded from a queue, it will be multi-casted to recipient/group members specified at the start of the program. The delivery of packet is again done under ConstantTime context manager that obfuscates slight issues with timing (XSalsa20-Poly1305 is a constant time cipher but python code around it is not). To add further security, the Constant time value is altered with random delay specified by Kernel CSPRNG. Between each sent packet, `sender_process` checks under separate constant time context manager if a command is available and either outputs the command or a noise command.

All output packets are forwarded via multiprocessing queue to logging process that will determine whether the packet will be added to the logfile. This prevents issues with IO blocking that might affect sender process and reveal when TFC is being used. If logging for contact is enabled during traffic masking, only sent messages are logged. If the setting `logfile_masking` is also enabled, user's TxM and RxM will log all other sent and received packets as placeholder data, including whispered and group management messages, as welll as file/noise packets.

By enabling setting `multi_packet_random_delay`, a wider range of random delay (loaded from /dev/urandom) can be added to ConstantTime functionality. Due to the uniform nature of randomness, use of traffic masking can be determined with simple statistical analysis, thus it should only be used to defeat simple spam guards used in IM servers.

The Receiver program handles noise packets from all contacts without any alterations to settings. To maintain per-message forward secrecy, Transmitter program will have to re-derive keys between each message. This is troublesome. If NH or RxM of any recipient goes offline for extended periods, catching up with the key state after coming back online might take extended periods. The only existing solution for this is to ensure client uptime. The problem can be mitigated by ensuring RxM has fast CPU and by increasing traffic masking delays. Note that altering the default delay values can uniquely identify communicating parties across of e.g. cycled XMPP accounts.

## Attacks against TFC

### TxM pre-compromise
Compromise of TxM completely undermines the security of TFC. To protect the user, the installer `install.sh` is authenticated with 4096-bit RSA signature the verification key of which is imported from key server based on pinned key fingeprint (embedded to the one-liner used to install TFC). The installer automatically cuts all network connections as soon as all dependencies have been downloaded to minimize the window of opportunity to compromise the system. If user is targeted by a nation state during setup and TxM is compromised, **no security can be achieved**. This is the case for all secure communication tools that are obtained from network. The compromise can however be detected to a limited extent: The amount of .pcap -data to audit is finite, and as TxM never knows what’s on the reception side of the data diode, the receiving end can be plugged into spectrum analyzers. These devices can see hidden signals, because no information is missed: the displayed output is the result of FFT calculations. Since optocouplers are not analogue, analyzing the output from optocoupler's Rx side should also reveal covert channels as any signal that turns the Tx-side LED on enough to activate Rx-side photo diode, will raise the Rx-side V_OUT to VCC (5V).

### RxM remote exploitation
Even though Receiver program does it's best to drop invalid packets and authenticate all ciphertexts prior to decryption and handling, the device has constant window of opportunity to be exploited by a carefully crafted packet. The malware delivered as payload might then show arbitrary messages. These messages are however very likely out of context, as there is no way for adversary to obtain knowledge about the content of plaintexts. Additionally, if the Bob's Receiver program showed forged messages and logging is enabled by both parties, the attack can be detected by cross-comparing TxM side log of Alice with RxM side log of Bob and vice versa. To detect malware that displays different messages than it logs, an extended audit stage -- where messages are either videotaped or observed in real time -- is needed.

### RxM covert channel exfiltration
In cases where RxM is exploited via serial interface, any covert channels (e.g. wireless, optical or mechanical) could be used to exfiltrate data from RxM. For example:

* A nearby smart phone could listen to emitted FM signals 
([GSMem](https://www.usenix.org/node/190937), [AirHopper](https://www.youtube.com/watch?v=2OzTWiGl1rM))

* A nearby smart phone could listen to TxM/RxM keyboards 
([(sp)iPhone](http://www.cc.gatech.edu/~traynor/papers/traynor-ccs11.pdf))

* Heat emissions could leak data from RxM to a nearby device 
([BitWhisper](https://arxiv.org/pdf/1503.07919.pdf))

* Fan sound pitch changes could transmit data from RxM to a nearby device 
([Fansmitter](https://arxiv.org/pdf/1606.05915.pdf))

* All mechanical drives (HDD, CD-drive, floppy/zip/tape drive) could produce sounds 
([CDitter](https://www.anfractuosity.com/projects/cditter/), 
[DiskFiltration](http://arstechnica.com/security/2016/08/new-air-gap-jumper-covertly-transmits-data-in-hard-drive-sounds/))

* Sounds could even be inaudible, e.g. speakers could produce ultrasound 
([O`Malley, Choo](http://aisel.aisnet.org/cgi/viewcontent.cgi?article=1168&context=amcis2014))

* RxM screen / LEDs might blink to a camera of nearby networked device.
([Guri, Hasson, Kedma, Elovici](https://arxiv.org/pdf/1607.03946.pdf))

* Scanners could read commands from blinking light 
([Shamir](http://www.databreachtoday.com/black-hat-keynoter-beware-air-gap-risks-a-7442))

* USB HID devices could exfiltrate data from RxM 
([Veres-Szentkirályi](https://techblog.vsza.hu/posts/Leaking_data_using_DIY_USB_HID_device.html))

* USB cable could be used as an antenna to exfiltrate data from RxM ([USBee](https://thehackernews.com/2016/09/usbee-airgap-computer.html))

* Monitor's LED indicator could exfiltrate data from RxM 
([Sepetnitsky, Guri, Elovici](http://ieeexplore.ieee.org/document/6975588/))

* HDD LEDs could exfiltrate RxM data by blinking 
([LED-it-GO](https://arxiv.org/pdf/1702.06715.pdf))

* If RxM is connected to LAN, infected RxM could exfiltrate keys via router activity lights
([xLED](http://gestaltit.com/exclusive/rich/mind-air-gap-xled/))


### Shoulder surfing
TFC allows users to quickly clear all screens by pressing space button twice, followed by enter. After this, messages can be re-displayed with command `/msg <account>`. If user wishes to clear ephemeral message log, they can issue the command `/reset`. User can enable the setting `double_space_exits` on Transmitter program to enable panic exit functionality that resets all screens and closes TFC (preventing e.g. impersonation and log file access without master password). With the setting on, command `/clear` can still be used to clear TFC screens. The highest protection against physical threats is achieved with `/wipe` command that requires user to confirm the erasure. This overwrites all user data on TxM/RxM/NH, as well as `$HOME/.purple` directory on NH, and powers all three systems down. With full disk encryption and DDR3 memory, this offers sufficient protection against cold boot attacks.

Display clear/reset is disabled on NH and Pidgin during traffic masking because command needs to be transmitted in encrypted form to RxM to prevent NH from figuring out commands are being issued. During traffic masking, the clear command actuation speed depends on command packet queue length. Also depending on delay settings, it might take a while before the screen clearing command is delivered to RxM.


### Malicious file delivery
TFC by default requires user to enable file reception for active contact or members of active group with command `/store on`. Receiver program does it's best to show user what kind of packet is being delivered but this information is gentlemen's agreement and can trivially be spoofed by the sender. GNU/Linux offers robust security and requires user to manually execute the file, but zero days might still cause problems: Malware sent by frenemies can again, cause data loss or make Receiver program show arbitrary messages.

### CT-only attack

TFC uses strong XSalsa20 encryption that provides computational security against decryption without the correct key. Refer to [the documentation](https://cr.yp.to/snuffle.html) of the cipher for more information.

### Existential forgeries

TFC uses state-of-the-art Poly1305-AES algorithm in encrypt-then-MAC approach, that provides computationally secure message integrity and authenticity. Refer to [the documentation](https://cr.yp.to/mac.html) of the MAC algorithm for more information.

### Replay attacks

Receiver program stores the value of latest accepted hash ratchet counter value to contact database and raises replay-attack warning if previous hash ratchet counter value ever repeats. Additionally, as new MAC key is derived for every message, the older authentication and decryption key no-longer exists: Even if the counter could be bypassed, the MAC verification would fail with wrong message key.

### TEMPEST attacks
The average user is unable to provide high assurance EMSEC to their end points against TEMPEST monitoring. Briefly explained, all keyboard and display cables act as weak antennas when electricity is passed through them. By collecting these signals using sophisticated equipment, the attacker is able to log keystrokes, view screen content or steal encryption keys. An active version of this attack, done by illuminating retro-reflector implants, grows the range from “across the street” to more than 10 km. As far as we know, TEMPEST still requires a tasked team; Such attacks are currently virtually impossible to prevent, but fortunately the expense of these attacks grows linearily with the number of targets. Thus, these attacks can be agreed be truly targeted, and to strike the proper balance between individual privacy and collective security.

## Error tolerance

### Serial interface data transmission errors
Transmitter program and nh.py add adjustable Reed-Solomon erasure code to all datagrams sent over serial interface. This allows reconstruction of packet even in the case of significant errors during transmission.

Whereas short transmissions can be trivially resent, long transmissions have to be canceled first. Recipient should notify sender if errors occur between their NH and RxM, so that the sender can restart the transmission. The physical architecture of TFC makes automatic requests for packet re-transmission impossible.

To deal with errors, large files in TFC can be sent with file export command that will encrypt file name and data with random key and output the ciphertext to NH that stores it under random file name The file can then be sent to contact as whole over Pidgin's file transmission feature or [OnionShare](https://onionshare.org) that use TCP to guarantee delivery of data. Recipient can then import the file to RxM. Both users can repeat the export or import in isolation as many times as needed with varying error correction and baudrate settings. Requests to resend file are therefore not necessary.

## Code security

#### Type validation
TFC uses type annotations for mypy static type checking to improve code quality.

#### Error conditions
TFC uses balanced mix of EAFP and LBYL error handling, that in any unrecoverable situation raises CriticalError, that terminates processes and gracefully exits the program. 

#### Pinnned library hashes
TFC installer `install.sh` contains a list of pinned SHA512 hashes for files in TFC's GitHub repository. These include the PIP `requirements*.txt` files that have pinned SHA512 hashes for dependencies. Dependencies downloaded over APT are verified only with associated certificates. Issues with small key sizes and private key security in APT are unfortunately unfixable by us, but TFC downloads APT dependencies first to minimize the reaction time for [MOTS](https://en.wikipedia.org/wiki/Man-on-the-side_attack)/MITM attacks and to minimize the transmission time.

#### PGP signed installer and private key security
TFC installer is PGP-signed using 4096-bit RSA key. This public key's fingerprint will be the root of trust for the project. The private key is generated, and the code is signed with permanently air gapped system to ensure exfiltration security of PGP private key.

#### Unittests
TFC uses Travis CI with unittest coverage report to ensure proper operation. Cryptographic functions are tested with official test vectors.

#### Shell-injection immune code
All `subprocess.Popen()` function with variable data use `pipes.quote()` to prevent shell injection from user's TxM. Functions used in processing received packets from contacts never contain Popen calls.

#### Principle of least privilege
Files accessed with `open(filename, permissions)` have minimal amount of write/overwrite rights.
