# Fortifying Security with SSH
One subject that stuck with me from Security+ is SSH key-based authentication. Today I woke up and said, I want to make my system more secure and prevent a brute-force attack. So I taught myself how to generate private and public keys with SSH.

## Generate a key pair
ssh-keygen -t ed25519 -C "my-dell-laptop"

-t ed25519 - the "type" of key, where -t means "type of algorithm to use". Ed25519 is the name of a specific cryptographic algorithm (a type of elliptic curve cryptography) used to generate the key pair. It's a name, from what I've learned. Just as how "RSA" is another algorithm name I may see in an older model or tutorial.
Alternatively, I could see "-t rsa -b 4096" in older guides (RSA algorithm, 4096-bit key length).
Ed25519 is the better choice because it is modern, fast, and currently considered very secure (07/11/2026).
*Always use a strong passphrase when generating your key*

## Two files will then be created by default
C:\Users\yourname\.ssh\id_ed25519 (private key - never share) -NEVER SHARE THIS WITH ANYONE-
C:\Users\yourname\.ssh\id_ed25519.pub (public key - safe to share)

## Use ssh-agent so you're not retyping your passphrase constantly. 
(On Windows, ssh-agent runs as a background service.)
Run once, as Administrator, to enable it to start automatically:

Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent

#Then add your key 
ssh-add $env:USERPROFILE\.ssh\id_ed25519

ssh-add: is the tool that talks to ssh-agent (the background service you just started) and says "here's a private key, please unlock it and hold onto it in memory." You give it a passphrase once, and the agent remembers the unlocked key for as long as the agent is running.
$env:USERPROFILE is a short way of typing the whole path

the decrypted private key is held in memory RAM for the duration it's running. MEANING, if the computer shuts off suddenly, that volatile RAM where the agent is holding the key goes POOF. SSH-agent process dies, its memory is cleared, key is gone. So next time you boot up and want to SSH somewhere, you'll need to do the ssh-add command all over again.
AND SO!
I don't have to manually go in powershell and tell the agent to relinquish its duties, BUT if I wanted to do it manually without shutting off the computer:

## Make agent forget the key but stay on duty:
ssh-add -D 

this tells the running agent "forget all the keys you're currently holding but stay online", so the agent is sitting there without a key; just flashed from the light in MIB

## Dismiss the agent entirely:
Stop-Service ssh-agent

this shuts the whole guard down-service stopped, memory cleared, nothing left running unless you "Start-Service ssh-agent" again.

## ANOTHER option:
you could give the agent a timed shift with this syntax:

ssh-add -t 3600 $env:USERPROFILE\.ssh\id_ed25519

where "-t 3600" means "hold this key for 1 hour, then auto-forget it"
