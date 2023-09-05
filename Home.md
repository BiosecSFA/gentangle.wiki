Welcome to the GENTANGLE wiki! 

Here you can find useful links and updated documentation about this tool. For licensing information please see the repository.

## DATANGLE

The [DATANGLE](https://github.com/BiosecSFA/DATANGLE) (DATA for GENTANGLE) repository contains example data for GENTANGLE. The data can be used in examples to quickly run the different entry points on the GENTANGLE Singularity container.

## Singularity container

### Requirements

#### Singularity software
The Singularity container encapsulates all the required dependencies but, of course, you still need [Singularity](https://sylabs.io/singularity/) software to be able to run it. It is usually installed on HPC systems, but an administrator may install it from [source](https://docs.sylabs.io/guides/3.11/admin-guide/admin_quickstart.html#installation-from-source) or from [RPM/DEB packages](https://docs.sylabs.io/guides/3.11/admin-guide/admin_quickstart.html#installation-from-rpm-deb-packages). Additional methods are detailed in the [installation section of the Admin Guide](https://docs.sylabs.io/guides/3.11/admin-guide/installation.html) and quick installation in the [quick installation steps of the User Guide](https://docs.sylabs.io/guides/3.11/user-guide/quick_start.html#quick-installation-steps). 

#### Singularity image download

You can download the image (15GB) from [ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle.sif](ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle.sif).

#### Singularity image inspection (optional)

You may inspect the metadata of the container with the next command:
```
singularity inspect gentangle.sif
```
Container version should be 0.1.1 or higher and build date September 2023 or later.

#### Singularity image verification (optional)

You may verify the PGP signature of the container with the next command:
```
singularity verify gentangle.sif
```

You should see something like the next output:
```
INFO:    Verifying image with PGP key material
[REMOTE]  Signing entity: Jose Manuel Marti (martimartine1@llnl.gov) <jse.mnl@gmail.com>
[REMOTE]  Fingerprint: 33E31B147E97CF7451D93A3C586F7D642537E104
Objects verified:
ID  |GROUP   |LINK    |TYPE
------------------------------------------------
1   |1       |NONE    |Def.FILE
2   |1       |NONE    |JSON.Generic
3   |1       |NONE    |JSON.Generic
4   |1       |NONE    |FS
INFO:    Verified signature(s) from image 'gentangle.sif'
``` 

If the verification fails, check your network and try again. If it keeps failing and your network is OK, try to download again the container. If the verification keeps failing or fails because mismatching signature, please don't continue and contact the authors.
