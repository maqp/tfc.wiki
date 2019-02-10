

## Breakdown of the installer one-liner

The article on [installation](https://github.com/maqp/tfc/wiki/Installation) lists three one-liners for the different installation configurations for TFC. 

An example of such one-liner is the local test configuration:

    c='local'; h='20b51fc9aaea3a5493c7cf513a3c875764980ebd33eea2689748761ae697652f'; fp='EA8F38BA674B242E9944845C981370E9725A0FBA': f='tfc_key.asc'; ks='hkp://jirk5u4osbsr34t5.onion'; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && gpg --keyserver $ks --recv $fp && gpg --export -a $fp > $f && if sha256sum $f | grep -Eo '^\w+' | cmp -s <(echo $h); then rm $f && torify wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh $c; else rm $f; echo "ERROR: Signing key had invalid SHA256 hash"; fi; 
    
One-liner is meant to be quick to copy-and-paste, but in itself, it is quite unreadable. Here is the one-liner in 
formatted form:

    c='local'
    h='20b51fc9aaea3a5493c7cf513a3c875764980ebd33eea2689748761ae697652f'
    fp='EA8F38BA674B242E9944845C981370E9725A0FBA'
    f='tfc_key.asc'
    ks='hkp://jirk5u4osbsr34t5.onion'

    while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do
        sleep .5
        echo -ne "\rAPT is busy"
    done &&
    
    sudo apt update &&
    sudo apt install tor -y &&
    
    gpg --keyserver $ks --recv $fp &&
    gpg --export -a $fp > $f &&
    if sha256sum $f | grep -Eo '^\w+' | cmp -s <(echo $h); then
           rm $f &&
           torify wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q &&
           gpg --verify install.sh{.asc,} &&
           bash install.sh $c
        else
            rm $f
            echo "ERROR: Signing key had invalid SHA256 hash"
        fi

And finally, here is thorough explanation of what each line does:

`c='local'` is the installation configuration argument passed to the `install.sh` (the file that installs TFC). It chooses the type of installation. This is the only difference between the three one-liners.

`h='20b51fc9aaea3a5493c7cf513a3c875764980ebd33eea2689748761ae697652f'` is the pinned SHA256 fingerprint of public key. It's essentially the SHA256 hash of the exported, ASCII armored public key. The reason we add this hash is the [stagnation of OpenPGP standardization for v5 fingerprints](https://www.ietf.org/mail-archive/web/openpgp/current/msg08959.html) that was to fix the issue of SHA-1's [weak collision resistance](https://www.theregister.co.uk/2017/02/23/google_first_sha1_collision).

`fp='EA8F38BA674B242E9944845C981370E9725A0FBA'` is the pinned and outdated SHA-1 fingerprint of the public key used as the identifier when downloading the public key from MIT's PGP key server.

`ks='hkp://jirk5u4osbsr34t5.onion'` is the Onion address of the anonymous SKS OpenPGP keyserver. The authenticity of the Onion Service can be verified [here](https://sks-keyservers.net/overview-of-pools.php). The Onion address is also a fingerprint of a key and it must be verified.

`f='tfc_key.asc'` is the name under which TFC public key will be exported.

`while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done` allows the user to enter the sudo password and wait until background installation processes of APT have completed before proceeding.

`&&` between each command means that the next command is only executed if running command did not encounter errors.

`sudo apt update` updates the list of software available via apt package manager.

`sudo apt install tor -y` installs Tor that allows anonymous installation of TFC.

`gpg --keyserver $ks --recv $fp` downloads and imports the public signature verification key for TFC installer from the SKS OpenPGP key server's Onion Service. An error is raised if the key with matching SHA-1 fingerprint is not found. (This starts the race condition against TCB configuration compromise).

`gpg --export -a $fp > $f` exports the downloaded public key for more secure validation with SHA256.

`if sha256sum $f | grep -Eo '^\w+' | cmp -s <(echo $h)` calculates the SHA256 hash of the exported signature verification key, and compares it against the SHA256 fingerprint pinned in this one-liner.

`rm $f` removes the exported key. Because the file is unnecessary from this point onwards, this command is performed regardless of whether the SHA256 hash was valid or not.

`torify wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q` downloads the TFC installer `install.sh` and it's digital signature `install.sh.asc` from GitHub using Tor. `-q` means quiet mode. Error is raised if download fails.

`gpg --verify install.sh{.asc,}` verifies the installer using the digital signature (RSA-4096) and the imported signature verification key. An error is raised if the installer is not authentic.

`bash install.sh $c` executes the installer with desired installation configuration using `bash`.
