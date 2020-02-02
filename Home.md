Welcome to the TFC wiki.

TFC is not a standard encrypted messaging app that is run on one's everyday computer. For such environments, there already exists more convenient tools, e.g. 
[Ricochet](https://ricochet.im/) and [Signal desktop client](https://signal.org/download/).
TFC can be tested on a single computer, but without the security features that set it apart from all the other tools.

TFC is the first messaging tool designed to be run in hardware configuration that provides strong endpoint security. This security cannot be obtained without the inconvenience of investing in hardware and learning how to operate the system securely. As Bruce Schneier puts it, [security is a process, not a product](https://www.schneier.com/essays/archives/2000/04/the_process_of_secur.html). To understand the caveats and how the security process around TFC works, make sure to read the wiki thoroughly before serious use.


## Table of Contents

[Threat model](https://github.com/maqp/tfc/wiki/Threat-model)<br>
[FAQ](https://github.com/maqp/tfc/wiki/FAQ)<br>

[Security design](https://github.com/maqp/tfc/wiki/Security-design)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[The issue of endpoint security](https://github.com/maqp/tfc/wiki/Security-design#the-issue-of-endpoint-security)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Security overview and roles of TFC computers](https://github.com/maqp/tfc/wiki/Security-design#security-overview-and-roles-of-tfc-computers)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Cryptographic design](https://github.com/maqp/tfc/wiki/Security-design#cryptographic-design)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Master key derivation and protection of data at rest](https://github.com/maqp/tfc/wiki/Security-design#master-key-derivation-and-data-at-rest)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Secure communication between Source and Destination Computer](https://github.com/maqp/tfc/wiki/Security-design#secure-communication-between-source-and-destination-computer)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Adding contact](https://github.com/maqp/tfc/wiki/Security-design#adding-contact)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[X448 key exchange protocol](https://github.com/maqp/tfc/wiki/Security-design#x448-1)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[PSK key exchange protocol](https://github.com/maqp/tfc/wiki/Security-design#pre-shared-keys-psks)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[End-to-end encrypted group conversations](https://github.com/maqp/tfc/wiki/Security-design#end-to-end-encrypted-group-conversations)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Traffic masking and metadata protection](https://github.com/maqp/tfc/wiki/Security-design#removal-of-metadata)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[File transmission protocols](https://github.com/maqp/tfc/wiki/Security-design#file-transmission)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Attacks against TFC](https://github.com/maqp/tfc/wiki/Security-design#attacks-against-tfc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Error tolerance](https://github.com/maqp/tfc/wiki/Security-design#error-tolerance)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Code quality and secure programming practices](https://github.com/maqp/tfc/wiki/Security-design#code-quality-and-security)<br>


Hardware Data Diode<Br>
&nbsp;&nbsp;&nbsp;&nbsp;[Breadboard version](https://github.com/maqp/tfc/wiki/TTL-Data-Diode-(breadboard)) (Easy)<br> 
&nbsp;&nbsp;&nbsp;&nbsp;[Perfboard version](https://github.com/maqp/tfc/wiki/TTL-Data-Diode-(perfboard)) (Intermediate)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[PCB version](https://github.com/maqp/tfc/wiki/TTL-Data-Diode-(PCB)) (Advanced)

How to use<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Installation](https://github.com/maqp/tfc/wiki/Installation)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Launching TFC](https://github.com/maqp/tfc/wiki/Launching-TFC)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Setup master password](https://github.com/maqp/tfc/wiki/Master-Password)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Local key setup](https://github.com/maqp/tfc/wiki/Local-Key-Setup)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Launch Onion Service](https://github.com/maqp/tfc/wiki/Onion-Service-Setup)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[X448 key exchange](https://github.com/maqp/tfc/wiki/X448)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Pre-shared keys](https://github.com/maqp/tfc/wiki/PSK)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Commands](https://github.com/maqp/tfc/wiki/Commands)<br>

[Update Log](https://github.com/maqp/tfc/wiki/Update-Log)<br>
