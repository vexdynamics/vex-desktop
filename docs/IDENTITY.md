# Your identity

In VEX you are a key, not an account. It is made on your computer, and nobody else has it: not VexDynamics, and not the server you use. So nobody can reset it either. **Keep your recovery words, or a backup.**

![The first start](../images/start.png)

## Create a new one

Start VEX, choose *Create new identity*, a name, and a passphrase of at least 10 characters. The passphrase encrypts your key and your messages on this computer. VEX asks for it at each start.

## From the web app

1. Open <https://chat.vexdynamics.com> in the browser where your identity is.
2. Go to *Settings*, *Export identity*. Choose a passphrase for the backup, and *Save backup*. You get a file that ends in `.identity`.
3. Start VEX Desktop and choose *Restore encrypted backup*. Choose the file, or drop it on the window, and enter the passphrase of the backup.

You are now the same person in both, with the same communities. Private communities show what your identity can decrypt. What you have only written in one of them and not yet sent is not in a backup.

*Import existing identity* is a second way, for a private key you copied as text. Prefer the file: a copied key lies readable on the clipboard. VEX clears it from there after importing.

Already set up VEX Desktop with another identity? Each data folder holds one. Rename the [folder](INSTALL.md#your-data) while VEX is closed, and start again.

## Back it up

*Settings*, *Export identity*, *Save backup*. The file has your key and the list of your communities, encrypted with the passphrase you choose. It does not have your messages. Keep it somewhere else than on this computer. It works in the web app too.

Whoever has the file and its passphrase can act as you. If that happens, there is no way to change the key yet: tell the communities you are in.

## Recovery words

*Settings*, *Recovery* shows 24 words that are your identity. Write them on paper, and give them to nobody. With them, *Restore with 24 recovery words* at the first start of VEX on any computer makes you the same person again. Messages are not in them: communities send theirs again, as far as their servers have them.

## More than one device

You can restore the same backup on several devices. If a device should not have your key, choose *Add this computer as a device, without copying your key* at its first start. You can revoke such a device later, under *Settings*, *Identity & devices*.
