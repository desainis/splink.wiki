# Linux
1. Ensure `gpg` is installed on your Linux distribution.
2. Copy our public key above to a file. We decided to name our public key `public_key`.
3. Import our public key by: `gpg --import public_key`
4. Encrypt your credentials as json by: `gpg --armor --recipient splink-setup@splink.com --encrypt secrets.json`
5. In slack type `splink setup` and click the Google Cloud Platform.
6. Input the **encrypted** message and click submit.

# Mac OSx
1. Ensure `gpg` is installed on your OSx machine.
2. Copy our public key above to a file. We decided to name our public key `public_key`.
3. Import our public key by: `gpg --import public_key`
4. Encrypt your credentials as json by: `gpg --armor --recipient splink-setup@splink.com --encrypt secrets.json`
5. In slack type `splink setup` and click the Google Cloud Platform.
6. Input the encrypted message and click submit.

# Windows
1. Use the GPG software of your choice. In this case, we're using GPG4win.
2. Generate a Public / Private Key pair upon launching the program.
3. Copy our public key below to a text file. (e.g. `public_key`)
4. Import our public key from by clicking the "Import" button and selecting the file from above. 
5. On GPG4win there is a "Clipboard" button that provides a text editor
6. Copy and paste your the authentication credentials for the respective API of your Google Cloud Platform service account and click `Encrypt`. 
7. Choose the public key you imported in step 4
8. Enter your passphrase if prompted
9. Copy the encrypted message (or armor) and save it for the next steps. 
10. In slack type `splink setup`
11. Click "Google Cloud Platform"
12. Paste your **encrypted** credentials from Step 9 and click submit.   
 
<details>
<summary>Splink - GPG Public Key</summary>

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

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
FkaHV9aIFYKdouhNwNobiUcQdig/KAOPYQ==
=oaoH
-----END PGP PUBLIC KEY BLOCK-----
```

</details>