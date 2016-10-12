# OpenAppHack (OAH)

[![Join the chat at https://gitter.im/openapphack/openapphack](https://badges.gitter.im/openapphack/openapphack.svg)](https://gitter.im/openapphack/openapphack?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

Openapphack(OAH) is an opensource application aggregrator.

Simplifies experimenting with opensource application . OpenAppHack projects can be used for testing and rapid prototyping of opensource solutions . OpenAppHack projects can also be run on low cost RPI cluster

The broader purpose is to provide a simplified path for full stack developers to quickly get started on opensource applications and experiment freely on deciding which opensource applications should be considered for building an opensource solution.

### Index

- [What is OpenAppHack Project?](https://github.com/openapphack/openapphack#what-is-openapphack-vm-project)
- [Openapphack subprojects and repositories ](https://github.com/openapphack/openapphack#openapphack-subprojects-and-repositories )
 - [Openapphack Template Projects](https://github.com/openapphack/openapphack#openapphack-template-projects)
 - [Openapphack Extension Projects](https://github.com/openapphack/openapphack#openapphack-extension-projects)
- [Openapphack PI Cluster](https://github.com/openapphack/openapphack#openapphack-pi-cluster)

### What is OpenAppHack Project?

An openapphack project is a git repository derived from one of the openapphack vm or cluster project templates

Openapphack and its subprojects help aggregate ,validate and test github repositories that derived from  openapphack-vm, openapphack-cluster, openapphack-pi-vm, openapphack-pi-cluster repositories

Openapphack also enables end to end automation of application deployment which can be leveraged for prototyping and distributed deployment of opensource applications . 

Openapphack uses opensource tools for provisioning , code authoring and scaffolding.

The project templates are

- openapphack-vm  : Template used for setting up a single openapphack vm. 
- openapphack-pi-vm :Template used for setting up a single openapphack vm on RPI's.
- openapphack-cluster : Template used for setting up multi or  load balanced/ HA cluster for the application.
- openapphack-pi-cluster : Template used for setting up multi or  load balanced /HA cluster on openapphack RPI cluster.

All openapphack projects github repositories must follows a naming convention and github repository names must end with either an xxx-vm, xxx-pi-vm ,xxx-pi-cluster or xxx-cluster to be picked up by the openapphack for analysis and testing.  

Openapphack-vms/clusters leverages vagrant, ansible ,yeoman,virtualbox and docker for automation. 

***


### Openapphack subprojects and repositories 

**Openapphack core projects**

[**oah-shell(oah)**](https://github.com/openapphack/oah-shell) : Shell for openapphack.. 

[**oah-launcher(oah-app)**](): Openapphack Launcher 

[**oah-stats**](https://github.com/openapphack/openapphack-stats) : The repository that will be updated periodically with test results and details from validated openapphack-vm/clusters.. 

#### **Openapphack Environments**

[**oah-vm**](https://github.com/openapphack/oah-vm) : The repository from which all oah-xxx-vm repos are derived. 

[**oah-cluster**](https://github.com/openapphack/oah-cluster) : The repository from which all oah-xxx-cluster repos are derived.. 

[**oah-pi-vm**](https://github.com/openapphack/oah-pi-vm) : The repository from which all oah-xxx-pi-vm repos are derived. 

[**oah-pi-cluster**](https://github.com/openapphack/oah-pi-cluster) : The repository from which all oah-xxx-pi-cluster repos are derived.. 

##### **OAH Extension Projects**

This includes the various git repositories 

- oah-XXXX-launcher-plugins(oah-launcher-plugins),
- ansible-role-oah-XXXX (oah-ansible-roles),
- oah-XXXX-vm (oah-vms),
- oah-XXXX-cluster (oah-clusters),
- oah-XXXX-recipes (oah-recipes),
- oah-XXXX-pi-cluster (oah-pi-clusters),
- oah-XXXX-pi-vm (oah-pi-vms)

#### **OAH developer tools**


[**generator-oah**](https://github.com/openapphack/generator-oah) : Yeoman generator to generate openapphack vms/clusters , would be reorganized under oah-tools.. 

***
### Openapphack(OAH) PI Cluster

An oah-pi-cluster can be used to test your OpenAppHack pi/vm/cluster projects

![Image of a DIY openapphack pi cluster](https://cloud.githubusercontent.com/assets/8347838/15924963/ab4d9504-2e52-11e6-8e04-c58c2bcb0fb2.png)

### Contributing to this project

You can start contributing to this project by joining in on any of the openapphack projects mentioned above.

#### How do you start your openapphack project?

This section is currently being revamped as openapphack project is being reorganized to enable greated community participation.

Please join the community @ https://groups.google.com/forum/#!forum/openapphack , to know more about the project. 

If you have any questions/suggestions please email to [openapphack-queries@googlegroups.com](mailto:openapphack-queries@googlegroups.com) 

#### Interested in going the extra mile : 

If you want to contribute to the development of openapphack main project please do take a look at the [issues](https://github.com/openapphack/openapphack/issues)

You can get details on the branching model that will be followed [here] (http://nvie.com/posts/a-successful-git-branching-model/) , 


## License

This project is licensed under the MIT open source license.

## Credits

Still compiling this.. Lot of Folks to thank, we are standing on the shoulders of a lot of excellent programmers and a lot of opensource projects.

here is a [list](https://github.com/openapphack/openapphack/wiki/Opensource-Projects-that-got-us-where-we-are-,-and-keeps-us-inspired-to-do-more..).. 



