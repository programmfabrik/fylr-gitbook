---
description: >-
  This section describes how to integrate the hotfolder.
---
Assuming you use a docker-compose.yml file and your hotfolder will be located at `/srv/fylr/_hotfolder`:


1. Create on your fylr instance the directory and change its permissions. The user permissions must be the same as the one your fylr runs.
```bash
mkdir /srv/fylr/_hotfolder
chown 1000 /srv/fylr/_hotfolder
```

2. Map the folder into the fylr container.
   
docker-compose.yml:
```yaml
services:
  fylr:
    volumes:
      - "/srv/fylr/_hotfolder:/fylr/_hotfolder"
```

3. Set `webDAVHotfolderPath` in your fylr.yml. Note this path is inside the container.
 
 ```yaml
 fylr:
   services:
     api:
       webDAVHotfolderPath: "/fylr/_hotfolder"
 ```

 4. Recreate your fylr container.

 5. Visit the fylr frontend and activate the hotfolder:

![Image](../../.gitbook/assets/fylr-integration_activate-hotfolder.png)

## Several fylr on one database

From fylr **6.36.0** every fylr that runs on the same database serves the hotfolder, and one of them at a time imports the files. Mount one shared directory, such as an NFS volume, into every fylr and set `webDAVHotfolderPath` to it in each fylr.yml. Each fylr writes a file `.fylr-backend-<backend id>` into the directory; a fylr that does not see the file of another running fylr a minute after it started to check logs a warning naming that fylr, which means the two do not share the directory.
