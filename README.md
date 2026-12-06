# Bookstack-on-Docker
1. Had a lot of problems configuring the network for several cloned templates and the original server I had before. Just decided to stick with one server

2. Spend hours trying to remember my ip but forget I already submitted it in the lab beforehand, and then I remembered to look and found it. After logging in and running the sudo reboot command it loaded all the upgrades on boot

3. Pinged with this command: ping -c 2 1.1.1.1

4. Then took a snap shot:
<img width="577" height="26" alt="Screenshot 2026-12-05 194713" src="https://github.com/user-attachments/assets/71e8db59-9799-4707-8717-ab7da7992de5" />

5. I then sshhed using windows powershell generating a keyfile with no passphrase with this command:ssh-keygen -t ed25519 and adding it to my cloud-init. 

6. I then tested it to see if it would work with this command: ssh -o PubkeyAuthentication=no student@10.30.55.20 and got this output:student@10.30.55.20: Permission denied (publickey).

7. I then create a keyrings folder with permissions:sudo install -m 0755 -d /etc/apt/keyrings

8.
