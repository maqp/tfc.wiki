Welcome to the TFC wiki.

TFC is not a standard encrypted messaging tool that is run on one's everyday computer. For such environments, there already exists more convenient tools, e.g. 
[Ricochet](https://ricochet.im/) and [Signal desktop client](https://signal.org/download/).
TFC can be tested on a single computer, but without the security features that set it apart from all the other tools.

TFC is the first messaging tool designed to be run in hardware configuration that provides strong endpoint security. This security cannot be obtained without the inconvenience of investing in hardware and learning how to operate the system securely. As Bruce Schneier puts it, [security is a process, not a product](https://www.schneier.com/essays/archives/2000/04/the_process_of_secur.html). To understand the caveats and how the security process around TFC works, make sure to read the wiki thoroughly before serious use.


## Table of Contents

[Threat model](https://github.com/maqp/tfc/wiki/Threat-model)<br>
[FAQ](https://github.com/maqp/tfc/wiki/FAQ)<br>

[Security design](https://github.com/maqp/tfc/wiki/Security-design)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[The issue of endpoint security]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Security overview and roles of TFC computers]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Cryptographic pritives and properties]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Master key derivation and protection of data at rest]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Secure communication between Source and Destination Computer]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Adding contact]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[X448 key exchange protocol]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[PSK key exchange protodol]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[End-to-end encrypted group conversations]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Traffic masking and metadata protection]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[File transmission protocols]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Installer one liner design]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Attacks against TFC]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Error tolerance]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Code quality and secure programming practices]()<br>


Hardware<Br>
&nbsp;&nbsp;&nbsp;&nbsp;[Data diode (breadboard)](https://github.com/maqp/tfc/wiki/TTL-Data-Diode-(breadboard))<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Data diode (perfboard)](https://github.com/maqp/tfc/wiki/TTL-Data-Diode-(perfboard))<br>

How to use<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Installation](https://github.com/maqp/tfc/wiki/Installation)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Launching TFC]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Setup master password]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Local key setup]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Launch Onion Service]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[X448 key exchange]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Pre-shared keys]()<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Commands]()<br>

[Update Log](https://github.com/maqp/tfc/wiki/Update-Log)<br>
