sudo dnf install realmd sssd oddjob oddjob-mkhomedir samba-common-tools adcli krb5-workstation
realm discover suat.local
realm join --user=suat.gungor-adm suat.local

this is how to join a realm everything else worked perfectly when fallowing the lab
