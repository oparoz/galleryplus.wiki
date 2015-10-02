# WARNING - BETA QUALITY

## Create thumbnails

* for a user
* for some users
* for all users
* for a specific path. This includes mounted shares

### Arguments

* `user_id` will rescan all files of the given user(s) located in the files folder and create thumbnails of visual media files

### Options

* `--all` will rescan all files folders of all known users and create thumbnails of visual media files
* `--path, -p` limit rescan to this path, eg. --path="/alice/files/Holidays", the user_id is determined by the path and the user_id parameter and --all are ignored
* `--quiet, -q` suppress output
* `--regenerate, -r` forces the re-generation of thumbnails

Some examples of use:
* `$ sudo -uwww-data ./occ gallery:create-thumbnails --all`
* `$ sudo -uwww-data ./occ gallery:create-thumbnails admin`
* `$ sudo -uwww-data ./occ gallery:create-thumbnails --path=/admin/files/client\ sync/`
* `$ sudo -uwww-data ./occ gallery:create-thumbnails --path=/admin/files/mount_name/`

### Results

```
+---------+-------+------------------+--------------+-----------------+--------------+------------+
| Folders | Files | Supported images | New previews | Failed previews | Elapsed time | Total size |
+---------+-------+------------------+--------------+-----------------+--------------+------------+
| 3       | 14    | 14               | 12           | 2               | 00:00:25.4   | 3.06M      |
+---------+-------+------------------+--------------+-----------------+--------------+------------+
Last scanned file /admin/files/vanilla81/sub1/sub2/1280px-Beach_in_pula_(croatia).JPG
+----------------------------------------------+
| List of failed previews                      |
+----------------------------------------------+
| /admin/files/vanilla81/corrupt.jpg           |
| /admin/files/vanilla81/testimage-corrupt.jpg |
+----------------------------------------------+
```

## Delete thumbnails

Very useful to cleanup after a user leaves the instance. My Gallery+ demo instance had 3.7GB of thumbnails at one point. It can quickly add up

* for a user
* for some users
* for all users
* for a specific path. This includes mounted shares

### Arguments

* `user_id` will delete all thumbnails of visual media files for the given user(s)

### Options

* `--all` will delete all thumbnails of visual media files
* `--path, -p` limit scope to this path, eg. --path="/alice/files/Holidays", the user_id is determined by the path and the user_id parameter and --all are ignored
* `--cache, -c` clear cache only
* `--quiet, -q` suppress output

Some examples of use:
* `$ sudo -uwww-data ./occ gallery:delete-thumbnails --all`
* `$ sudo -uwww-data ./occ gallery:delete-thumbnails admin`
* `$ sudo -uwww-data ./occ gallery:delete-thumbnails --path=/admin/files/client\ sync/`
* `$ sudo -uwww-data ./occ gallery:delete-thumbnails --path=/admin/files/mount_name/`


### Results

```
+--------------+--------------------+-----------------+--------------+-------------+
| Images found | Deleted thumbnails | Failed deletion | Elapsed time | Space saved |
+--------------+--------------------+-----------------+--------------+-------------+
| 10           | 10                 | 0               | 00:00:00.4   | 7.90M       |
+--------------+--------------------+-----------------+--------------+-------------+
```
