# Bookstack-on-Docker For Ubuntu Server
1. Had a lot of problems configuring the network for several cloned templates and the original server I had before. Just decided to stick with one server

2. Spend hours trying to remember my ip but forget I already submitted it in the lab beforehand, and then I remembered to look and found it. After logging in and running the sudo reboot command it loaded all the upgrades on boot

3. Pinged with this command: ping -c 2 1.1.1.1

4. Then took a snap shot:
<img width="577" height="26" alt="Screenshot 2026-12-05 194713" src="https://github.com/user-attachments/assets/71e8db59-9799-4707-8717-ab7da7992de5" />

5. I then sshhed using windows powershell generating a keyfile with no passphrase with this command:ssh-keygen -t ed25519 and adding it to my cloud-init. 

6. I then tested it to see if it would work with this command: ssh -o PubkeyAuthentication=no student@10.30.55.20 and got this output:student@10.30.55.20: Permission denied (publickey).

7. I then create a keyrings folder with permissions:sudo install -m 0755 -d /etc/apt/keyrings

8. Then I download official GPG public signing key over HTTPS so my computer can verify docker packages into the keyring folder with -fS so it wouldnt write an exit code into the file but shows error if it fails: sudo curl -fS https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
Here is what it looks like because I unfortunately ran my powershell in adminstrator: sudo install -m -0755 -d /etc/apt/keyrings                                                         student@realone:~$ sudo curl -fS https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc           % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current                                                                        Dload  Upload   Total   Spent    Left  Speed                                         100  3817  100  3817    0     0  43161      0 --:--:-- --:--:-- --:--:-- 43375

9. As a safeguard we will have this command to allow apt to inspect it for official repo signatures: sudo chmod a+r /etc/apt/keyrings/docker.asc

10. Tells the vm where to find the official packages and links it to the GPG key:echo 'deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu noble stable' | sudo tee /etc/apt/sources.list.d/docker.list

11. Then finally install docker with these commands:sudo apt update -y
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

12. Now we will verify docker and enable auto-start on boot:sudo systemctl enable --now docker
systemctl is-enabled docker
sudo docker run --rm hello-world
docker compose version
sudo usermod -aG docker $USER
Exit 
13. then we make the directory for the bookstack project:  mkdir -p ~/bookstack && cd ~/bookstack

14. Then we launch a temp container that will get removed once we get a key, make sure to save the the base64 key and the next commands key somewhere else quickly but you can exit nano anytime:docker run --rm --entrypoint /bin/bash lscr.io/linuxserver/bookstack:26.09.3 appkey
This is my output:26.09.3: Pulling from linuxserver/bookstack                                                             c5a33eae1dfe: Pull complete                                                                             a1289cb1b2e1: Pull complete                                                                             f6a4c3e338ed: Pull complete                                                                             70f812ec3f05: Pull complete                                                                             6dd2c621127f: Pull complete                                                                             734d7249cdb1: Pull complete                                                                             9d54ebc61246: Pull complete                                                                             90c34420306b: Pull complete                                                                             d32c24e77f6b: Pull complete                                                                             1f3e1e7f5971: Pull complete                                                                             bdef9f2fae38: Pull complete                                                                             44136fa355b3: Download complete                                                                         17195f85737b: Download complete                                                                         fa97d9590e3e: Download complete                                                                         Digest: sha256:b78cfdc9035b4edc0195901fdf655591ddfce7245ebd5e282af5fdbef2fe1220                         Status: Downloaded newer image for lscr.io/linuxserver/bookstack:26.09.3                                base64:izBvv3eWX+2EMjPrS5ePNE1/v0SquTy105TkSgOfvBY=      
15. Then make a database password with this command:openssl rand -hex 20

16. Then open the .env file or environmental file so docker compose can get secrets outside of compose.yaml and store sensitive information:nano ~/bookstack/.env
In it, paste this: TZ=America/Chicago
APP_URL=http://[YOUR_IP_ADDRESS]
APP_KEY=base64:PASTE_YOUR_APP_KEY_HERE
DB_DATABASE=bookstackapp
DB_USERNAME=bookstack
DB_PASSWORD=PASTE_YOUR_HEX_PASSWORD_HERE

17. To make sure no other accounts read or edit that important file other than owner use this command:chmod 600 ~/bookstack/.env


18. Then launch compose.yaml in nano:nano ~/bookstack/compose.yaml

19. Paste this block
    :services:
  db:
    image: mariadb:12.3
    restart: unless-stopped
    environment:
      MARIADB_DATABASE: ${DB_DATABASE}
      MARIADB_USER: ${DB_USERNAME}
      MARIADB_PASSWORD: ${DB_PASSWORD}
      MARIADB_RANDOM_ROOT_PASSWORD: "1"
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - backend
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      retries: 5

  bookstack:
    image: lscr.io/linuxserver/bookstack:26.09.3
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "6875:80"
    environment:
      PUID: "1000"
      PGID: "1000"
      TZ: ${TZ}
      APP_URL: ${APP_URL}
      APP_KEY: ${APP_KEY}
      DB_HOST: db
      DB_PORT: "3306"
      DB_USERNAME: ${DB_USERNAME}
      DB_PASSWORD: ${DB_PASSWORD}
      DB_DATABASE: ${DB_DATABASE}
    volumes:
      - bookstack_config:/config
    networks:
      - frontend
      - backend

volumes:
  db_data:
  bookstack_config:

networks:
  frontend:
  backend:
    internal: true


21.Normally, I would start off with another command however I would like to explain this, it is a two-container BookStack stack with pinned image tags(which locks a build to an unchanging image version so nothing unexpected breaks it), an isolated internal database network, startup healthchecks, persistent named volumes(you probably know but it will not delete the data even if the container has critical issues stopping it), and an automatic restart.

22. For this command, it is used to make sure compose.yaml and .env is verified without printing credentials:docker compose config --quiet

23. Then run this command pull the pinned images,to create frontend/backend networks, create named volumes, and start both containers in backround: docker compose up -d

24. Then to open it on the browser paste this address:http://[YOUR_IP_ADDRESS]

25. Login with admin@admin.com with password as the password, then go to my account to change both your username and password.

26. Then reboot to test the docker and bookstack containers work as intended:sudo reboot

27. After ssh back into the vm, use this command to go into bookstack directory and check containers: cd ~/bookstack && docker compose ps

28. Then use this command to search for password authentication settings:sudo grep -rn "PasswordAuthentication" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/

29.  Use this command to disable both password and challenge response password prompts:printf "PasswordAuthentication no\nKbdInteractiveAuthentication no\n" | sudo tee /etc/ssh/sshd_config.d/01-key-only.conf
My output:PasswordAuthentication no                                                                              KbdInteractiveAuthentication no

30. This command checks the ssh authentication files for any syntax errors:sudo sshd -t
Will be normal if it displays nothing.

31. This command shows what effective options are left:sudo sshd -T | grep passwordauthentication

32. Then finally try to log in without any ssh keys: ssh -o PubkeyAuthentication=no student@10.30.55.20
Here is my output:student@10.30.55.20: Permission denied (publickey)

33. We are going to implement a firewall that blocks all inbound traffic unless explicitly allowed:sudo ufw default deny incoming

34. We are doing opposite for outgoing traffic:sudo ufw default allow outgoing

35. After enabling  the firewall we will want to keep its connection from our ssh with this command through port 22 inbound:sudo ufw allow 22/tcp

36. For this port, we will enable it for the sake of the firewall being able to connect to bookstacks web interface:sudo ufw allow 6875/tcp

37. Now enable the firewall on reboot: sudo ufw enable

38. to see status of firewall in short form use this command:sudo ufw status verbose
This was my output: Default: deny (incoming), allow (outgoing), deny (routed)                                              New profiles: skip                                                                                                                                                                                            To                         Action      From                                                            --                         ------      ----                                                            22/tcp                     ALLOW IN    Anywhere                                                        6875/tcp                   ALLOW IN    Anywhere                                                        22/tcp (v6)                ALLOW IN    Anywhere (v6)                                                   6875/tcp (v6)              ALLOW IN    Anywhere (v6)

39. Use this command to install ubuntu's unintended-upgrades package to auto download security patches:sudo apt install -y unattended-upgrades

40. Use this command to fix anything related to the system itself and to make sure every setup prompt gives you a choice(press yes):sudo dpkg-reconfigure -plow unattended-upgrades

41. To make sure you can control the schedule of auto downloads, use this command:cat /etc/apt/apt.conf.d/20auto-upgrades

42. Simulates a hypothetical update run showing what is tested and what packages could be updated:sudo unattended-upgrade --dry-run --debug | tail -n 20

43. For this final stretch, list all docker volumes with this command:docker volume ls

44. Create a backup script by first opening the file:nano ~/backup-bookstack.sh

45. Then paste this:#!/usr/bin/env bash
set -euo pipefail

STACK_DIR="$HOME/bookstack"
BACKUP_DIR="$HOME/backups"
TIMESTAMP="$(date +%F_%H%M%S)"
ARCHIVE="$BACKUP_DIR/bookstack-${TIMESTAMP}.tar.gz"

mkdir -p "$BACKUP_DIR"
cd "$STACK_DIR"
docker compose stop
sudo tar -czf "$ARCHIVE" -C /var/lib/docker/volumes bookstack_db_data bookstack_bookstack_config
sudo chown "$USER:$USER" "$ARCHIVE"
docker compose start
ls -1t "$BACKUP_DIR"/bookstack-*.tar.gz | tail -n +8 | xargs -r rm -f
echo "Backup complete: $ARCHIVE"

46. Stops both containers to make sure they do not run off different data, and compresses the volumes into a .tar.gz file into ~/backups. It also restarts the containers and auto deletes any archives older than the 7 most recent ones.

47. You can run this command to make the backup able to be executed on your path:chmod +x ~/backup-bookstack.sh

48. Use this command to make 2 backups with some seconds in between: ~/backup-bookstack.sh
sleep 4
~/backup-bookstack.sh
This is what it looks like on my end:✔ Container bookstack-bookstack-1 Stopped                                                         4.3s ✔ Container bookstack-db-1        Stopped                                                         0.2s[+] start 2/2                                                                                           ✔ Container bookstack-db-1        Healthy                                                        10.9s ✔ Container bookstack-bookstack-1 Started                                                         0.4sBackup complete: /home/student/backups/bookstack-2026-12-06_073542.tar.gz

49.To list the backups do this:ls -lh ~/backups
Here are mine:-rw-r--r-- 1 student student 3.3M Dec  6 07:35 bookstack-2026-12-06_073521.tar.gz                      -rw-r--r-- 1 student student 3.3M Dec  6 07:35 bookstack-2026-12-06_073542.tar.gz 

50. Then we will simulate losing everything with this command:cd ~/bookstack && docker compose down -v

51. Confirm deleted volumes: docker volume ls
Heres my output: DRIVER    VOLUME NAME

52. This command will rebuild the containers, networks and volumes without resuming them:docker compose up --no-start
Heres my output:Network bookstack_backend         Created                                                       0.1s ✔ Network bookstack_frontend        Created                                                       0.1s ✔ Volume bookstack_bookstack_config Created                                                       0.0s ✔ Volume bookstack_db_data          Created                                                       0.0s ✔ Container bookstack-db-1          Created                                                       0.1s ✔ Container bookstack-bookstack-1   Created

53. This command restores the path to the latest tar archive:LATEST=$(ls -1t ~/backups/bookstack-*.tar.gz | head -n 1)

54. Verify the file too:echo "Restoring from: $LATEST"
heres my output: /home/student/backups/bookstack-2026-12-06_074421.tar.gz

55. Then start the docker again with: docker compose start

56. List db and bookstack to see how healthy it is:docker compose ps
Heres my output: NAME                    IMAGE                                   COMMAND                  SERVICE     CREATED         STATUS                    PORTS                                                          bookstack-bookstack-1   lscr.io/linuxserver/bookstack:26.09.3   "/init"                  bookstack   3 minutes ago   Up 36 seconds             443/tcp, 0.0.0.0:6875->80/tcp, [::]:6875->80/tcp               bookstack-db-1          mariadb:12.3                            "docker-entrypoint.s…"   db          3 minutes ago   Up 57 seconds (healthy)   3306/tcp                                                      


This was before restoration:
<img width="2502" height="1163" alt="Screenshot 2026-12-06 014337" src="https://github.com/user-attachments/assets/049f8012-b7c8-4f8b-aa87-cdf37149a120" />


This was after restoration:
<img width="2512" height="1330" alt="Screenshot 2026-12-06 015424" src="https://github.com/user-attachments/assets/93936393-ab77-47b4-954f-9b909dc93084" />


Proof of backup:
<img width="2127" height="625" alt="Screenshot 2026-12-06 015657" src="https://github.com/user-attachments/assets/6102312c-b9b1-42d2-956a-5be3f7515a67" />


These are the sources I used:
Docker Engine on Ubuntu (Official Installation Guide): [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)

Docker Compose File Reference: [https://docs.docker.com/reference/compose-file/](https://docs.docker.com/reference/compose-file/)

Docker Packet Filtering and Firewalls (ufw bypass behavior): [https://docs.docker.com/engine/network/packet-filtering-firewalls/](https://docs.docker.com/engine/network/packet-filtering-firewalls/)

LinuxServer.io BookStack Container Documentation: [https://docs.linuxserver.io/images/docker-bookstack/](https://docs.linuxserver.io/images/docker-bookstack/)

LinuxServer.io BookStack Image Tags (Docker Hub): [https://hub.docker.com/r/linuxserver/bookstack/tags](https://hub.docker.com/r/linuxserver/bookstack/tags)

BookStack Official Documentation: [https://www.bookstackapp.com/docs/](https://www.bookstackapp.com/docs/)

MariaDB Official Docker Image & Healthcheck Docs: [https://hub.docker.com/_/mariadb](https://hub.docker.com/_/mariadb)

Ubuntu 24.04 LTS Server Documentation — Firewall (ufw): [https://ubuntu.com/server/docs/how-to/security/firewalls/](https://ubuntu.com/server/docs/how-to/security/firewalls/)

Ubuntu 24.04 LTS Server Documentation — Automatic Updates (unattended-upgrades): [https://ubuntu.com/server/docs/how-to/software/automatic-updates/](https://ubuntu.com/server/docs/how-to/software/automatic-updates/)

OpenSSH sshd_config Manual (Include, KbdInteractiveAuthentication, first-match-wins): [https://man.openbsd.org/sshd_config](https://man.openbsd.org/sshd_config)

Course Lecture Slides (CYB 3353, University of Tulsa): Project 2 Kickoff (FA26) and Docker Compose (FA26), referencing UNIX and Linux System Administration Handbook (ULSAH), Chapter 25.
