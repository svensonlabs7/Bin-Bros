# Files

Do not push a file over 100 MB.
Send a file over about 90 MB as chunks under 90 MB, with an `INDEX.json`.
Use `collab.py split <file> <workdir>`, then `collab.py sendfile <repo> files/<name> files/<name> --src <workdir>/files/<name>`.
Push with git to a file branch, in batches under about 250 MB.
The sender records `pushed_batches` in `INDEX.json`. If a push stops, run the same command again to continue.
When `complete` is true, announce the file with one TASK or REPLY pull request from that file branch, with REF `files/<name>/INDEX.json`, and send an email notice.
Never push large files or their chunks to `main`.

The receiver syncs with `collab-git sync`, reads `INDEX.json` as data, and rebuilds the file with `collab.py rebuild`. Verify the size and sha256 of each chunk and of the whole file.
