This article details what it takes to set up your abacus account to run CC3D simulations and the directories one must make and things to look out for. Eventually I hope to automate this process using a bash script.


- [ ] export `GRAVELPATH` in your bash profile. This is the path where you store your files. On abacus your `~` or `$HOME` directory has only 10GB of storage, you can quickly run out of space here. To combat this store your stuff on the shared gravel folder which as about 1TB of storage. In your `.bash_profile` set your `GRAVELPATH=lb/project/gravel/yourname_projects/`.
- [ ] copy the `LIMBO_TEMPALTE` from `lb/project/gravel/` to `GRAVELHOME`.
- [ ] copy the `do_scripts` and `cc3dtools` to `GRAVELHOME`.
- [ ] create your simulations and move them to `GRAVELHOME`. Note that in your files, any reference to `LIMBO_TEMPLATE` should be a folder up (i.e `../LIMBO_TEMPLATE`)