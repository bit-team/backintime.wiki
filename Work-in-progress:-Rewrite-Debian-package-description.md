# The original text

_Description_: simple backup/snapshot system (common files)

 Back In Time is a framework for rsync and cron for the purpose of
 taking snapshots and backups of specified folders. It minimizes disk space use
 by taking a snapshot only if the directory has been changed, and hard links
 for unmodified files if it has. The user can schedule regular backups using
 cron.

# New versions
## @buhtz - 2023-02-21
Back In Time is an easy to use backup tool for files and folders.
The disk space use is minimized because hard links are used
for unmodified files. Backup jobs can be scheduled.