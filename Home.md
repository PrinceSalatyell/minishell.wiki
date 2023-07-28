# Introduction

The is_puppet_base modules includes the following backup related classes:

* **is_puppet_base::sync** - allows for fetching the contents of a  remote directory and synchronizing a local directory with those contents: requires an SSH key exchange to be performed previously
* **is_puppet_base::backup_base** - backs up a local directory into N daily compressed tarballs of that directory
* **is_puppet_base::backup_base_rsync** - backups up a local directory into N snapshots of that directory (implemented with rsync + hard links for space efficiency)

All theses classes use cron to ensure execution.

# Examples 

## Synchronizing two different directories from the same server

```
# IPBrick: shared folders
is_puppet_base::sync { 'ipbrick01':
  localdir   => $mydir,
  localuser  => $myuser,
  remotedir  => '/home3/_shares',
  remoteuser => 'root',
  hour       => '21',
  minute     => '0',
  hostlist   => 'ipbrick.CUSTOMER.TLD:2253'
}

# IPBrick: user accounts (including keypassx backups)
# we need the suffix paramter to avoid colision with the above sync
is_puppet_base::sync { 'ipbrick01_accounts':
  localdir   => $mydir,
  suffix     => '_accounts', 
  localuser  => $myuser,
  remotedir  => '/home1/_accounts',
  remoteuser => 'root',
  hour       => '20',
  minute     => '0',
  hostlist   => 'ipbrick.CUSTOMER.TLD:2253'
}
```

## Synchronizing the same directory from multiple servers

```
is_puppet_base::sync { 'sync01':
  localdir   => $mydir,
  localuser  => $myuser,
  remotedir  => '/var/www',
  remoteuser => 'backups',
  hour       => '23',
  minute     => '0',
  hostlist   => 'issues.CUSTOMER.TLD:22 apoio.CUSTOMER.TLD:22 news.CUSTOMER.TLD:22'
}

```
## Backing up a local directory to tarball based snapshots

```

is_puppet_base::backup_base_rsync { 'precious_data':
  basedir     => '/home/data/myprecious',
  prefix      => '',
  backdir     => '/home/backups/tarball/myprecious',
  user        => $myuser,
  hour        => '04',
  minute      => '0',
  ndays       => 30,
  compression => true,
}
```

## Backing up a local directory to rsync based snapshots

```

is_puppet_base::backup_base_rsync { 'precious_data_r':
  basedir     => '/home/data/myprecious',
  prefix      => '',
  backdir     => '/home/backups/rsnapshot/myprecious',
  user        => $myuser,
  hour        => '04',
  minute      => '0',
  ndays       => 30,
}


```