### [← Home](https://github.com/pvs-conext/pvs-forwarding-engine/wiki/)

## Installation in Ubuntu 16.04 and Ubuntu 18.04
1. Create a folder named *projects* in your user's directory and navigate into that new directory:
```sh
$ mkdir ~/projects
$ cd ~/projects
```
2.  Clone the pvs-forwarding-engine repository within the *projects* folder:
```sh
$ git clone https://github.com/pvs-conext/pvs-forwarding-engine.git
$ cd pvs-forwarding-engine
$ git pull --tags
```
3.  Add these lines in your environment variables file: `vi ~/.bashrc`

```sh
export PVS=~/projects/pvs-forwarding-engine/src/scripts/settings.sh
source $PVS
```
**Note:** _The `PVS` environment variable contains the path to variables setting file._

4. Update the environment variables file:

```sh
$ source ~/.bashrc
```

### setup_SUME.sh 
*setup_SUME.sh* script allows you to install dependencies required such as Vivado and SDNet to run a PvS project. Moreover, this script set up environment variables and install required packets.

**Important:** Before you run *setup_SUME.sh* script be sure you have downloaded Xilinx SDNet Compiler's 2018.2 version and Vivado 2018.2. Also, We recommend you do not download Vivado 2018.2.x update versions. 

For more information, please visit the links:
- [P4->NetFPGA - Getting Started](https://github.com/NetFPGA/P4-NetFPGA-public/wiki/Getting-Started)
- [Vivado 2018.2 download page](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/archive.html)
- [SDNet download page ](https://www.xilinx.com/support/documentation-navigation/development-tools/software-development/sdnet.html#download)

**Important:** In that point is necessary that you have a Xilinx License to associate to your `XILINXD_LICENSE_FILE` environment variable created within *~/.bashrc* during execution of *setup_SUME.sh*.

For more information, read step 2 of the link:
- [P4->NetFPGA - Getting Started](https://github.com/NetFPGA/P4-NetFPGA-public/wiki/Getting-Started)


5. Install dependencies with *setup_SUME.sh* script.
```sh
$ sudo $PVS_SCRIPTS/tools/setup_SUME.sh
```
When running the script you will see interaction messages that allow you to install and setup the main resources to execute a PvS project:
- Vivado 2018.2 installation
![](https://raw.githubusercontent.com/pvs-conext/pvs-forwarding-engine/master/images/vivado_install_screenshot.png)
- SDNet 2018.2 installation
![](https://raw.githubusercontent.com/pvs-conext/pvs-forwarding-engine/master/images/sdnet_install_screenshot.png)
- Setup environment variables
![](https://raw.githubusercontent.com/pvs-conext/pvs-forwarding-engine/master/images/env_var_screenshot.png)
- Required auxiliary packets
![](https://raw.githubusercontent.com/pvs-conext/pvs-forwarding-engine/master/images/req_packets_screenshot.png)

If all steps went well, you will see a complete installation message.
![](https://raw.githubusercontent.com/pvs-conext/pvs-forwarding-engine/master/images/installation_complete_screenshot.png)

6. Make the library and install the SUME driver:
```sh
$ $PVS_MAKE_LIBRARY
$ $PVS_INSTALL_DRIVER
```
### Environment Variables
 `PVS` environment variable contains the path to variables settings file named *settings.sh*. This script export all environment variables used for a PvS project. 

We recommend that you read the section about the topic in P4-NetFPGA repository:
- [P4-NetFPGA: environment variables](https://github.com/NetFPGA/P4-NetFPGA-public/wiki/Getting-Started#environment-variables)

Below we highlight some of important ones:

`$P4_PROJECT_NAME` - The name of project currently being used.

`$P4_PROJECT_DIR` - Directory of project currently being used.

`$SUME_FOLDER` - Localization of P4VBox directory.

`$PVS`  - File of environment variables used on P4VBox project.

`$PVS_SCRIPTS` - Localization of scripts directory used on P4VBox project.

`$PVS_NEWPROJ` - Localization of the script that creates a new P4 project.

`$PVS_MAKE_LIBRARY` - Localization of the script that builds the SUME hardware library cores and some software required to acess registers.

`$PVS_PROGSUME` - Localization of the script that loads the virtual switch bitfile and registers in SUME. 

`$PVS_INSTALL_DRIVER` - Localization of the script that builds and load the SUME drivers 


### P4_PROJECT_DIR Directory Description
Please, visit the link bellow to obtain more information about P4_PROJECT_DIR Directory Description:
- [P4-NetFPGA: P4_PROJECT_DIR Directory Description](https://github.com/NetFPGA/P4-NetFPGA-public/wiki/Getting-Started#p4_project_dir-directory-description)

### Creating a new PvS-FE project
For create  a new PvS-FE project open your terminal and add the line: 

```sh
$ $PVS_NEWPROJ <project_name>
```

Change *settings.sh* script located at `PVS` with the correct project name: `vi $PVS`

```sh
...
export P4_PROJECT_NAME=<project_name>
...
```

Then update the environment:

```sh
$ source $PVS
```
- **Warning:** _We recommend that you change the `P4_PROJECT_NAME` to the name of your new project. However, if you prefer don't do that you must add the flag `-name <project_name>` on executions of _pvs.py_ script in "Running the Project - P4 switches Flow" section bellow_.

### Building a project - P4 switches Flow
Enter in the project folder to create virtual switches:
```sh
$ cd $P4_PROJECT_DIR
```
Write:

-   The virtual switch in P4 code (.p4), for example, on `src/` folder.
-   The commands file `commands_<name_p4_switch>.txt` with switch tables.
-   The script generator for data test on `testdata/` folder.

**Warning:** _each switch must have a test data generation script named `gen_testdata_<switch_name>.py` and your project must have your own test data generation script named `gen_testdata_<project_name>.py`_.

### Running the Project - P4 switches Flow
Generate your test data:

```sh
cd $PVS_SCRIPTS
$ ./pvs.py <virtual_switch_0> <virtual_switch_1> ... <virtual_switch_N> -t
```
**Note:** _You can add `--pp` option in the execution of the command to see the generated packets._

**Note:** _To also verify the test data of virtual switches individually use `--testdata_all` flag. This flag will run `gen_testdata<switch_name>.py` to each virtual switch, and after will run `gen_testdata<project_name>.py`._   


Verify your P4 Code syntax:

```sh
$ ./pvs.py <virtual_switch_0> <virtual_switch_1> .. <virtual_switch_N> -c
```

Run the P4 switch simulation:

```sh
$ ./pvs.py <virtual_switch_0> <virtual_switch_1> .. <virtual_switch_N> -s
```

**Note:** _You can run `-v` flag to enable verbose mode in the terminal. The standard output is the log file located at `$P4_PROJECT_DIR/log/`._

Run the SUME simulation to all virtual switches:

```sh
$ ./pvs.py <virtual_switch_0> <virtual_switch_1> .. <virtual_switch_N>
```

Implement your design:

```sh
$  ./pvs.py <virtual_switch_0> <virtual_switch_1> .. <virtual_switch_N> --imp
```

Programming the SUME board:

```sh
$  sudo $PVS_PROGSUME
```
#### Tips

We recommend that you read the tips section on P4-NetFPGA wiki:

- [P4-NetFPGA Tips](https://github.com/NetFPGA/P4-NetFPGA-public/wiki/Getting-Started#tips)
