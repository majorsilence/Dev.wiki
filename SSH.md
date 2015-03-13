# SSH Client Setup
* On linux follow instructions at https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2.
* On windows follows instructions at https://www.digitalocean.com/community/tutorials/how-to-use-ssh-keys-with-putty-on-digitalocean-droplets-windows-users.

Quick tutorial for creating key on client and copying to the server.

Create key
```bash
ssh-keygen -t rsa
```
Copy the key to the server.  Obviously replace the IP with address of you servers.
```bash
ssh-copy-id user@123.45.56.78
```

You can now connect using ssh without a username and password.

# SSH Server
Write me.  I generally have this completely scripted anyway.

Connect to server.  Run commands.  Tunnel.