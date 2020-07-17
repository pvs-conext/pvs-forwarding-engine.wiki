### [← Home](https://github.com/pvs-conext/pvs-forwarding-engine/wiki/)

## PvS Tutorials
In this page we present three PvS projects that you will have the opportunity to complete:

1. **L2 Switch** - implementation of a single virtual switch in the PvS architecture.
2. **L2 Switch + Router** - implementation of two virtual switches running in parallel in the PvS architecture.
3. **L2 Switch + Router + Firewall** - implementation of three virtual switches running in parallel in the PvS architecture.

### Setup
For completion of these tutorials we consider a setup composed of a machine equipped with both a SUME board and two dual port 10G Smart NIC connected as shown below.

![](https://raw.githubusercontent.com/pvs-conext/pvs-forwarding-engine/master/images/SUME_setup.png)

### Tutorial 1: L2 Switch
In this tutorial you will learn step by step how to build and execute the Layer-2 Switch project in PvS architecture. The switch receives a packet and forwards to the output port specified on the header.   

#### Step by step 
1.  Open the environment variables setup file.
```sh
vi $PVS
```
For more informations about PvS's environment variables, visit the link:
- [PvS: environment variables](https://github.com/pvs-conext/pvs-forwarding-engine/wiki/Getting-Started#environment-variables)
 
2. Change `P4_PROJECT_NAME` environment variable to `l2`:
```sh
...
export P4_PROJECT_NAME=l2
...
```
Then, make sure that new modifications will be saved:
```sh
$ source settings.sh
```
3. For practical purposes, in this tutorial we have already provided you with all necessary files for the building stage of the project.

For more information, visit the link:
- [PvS: building a project](https://github.com/pvs-conext/pvs-forwarding-engine/wiki/Getting-Started#building-a-project---p4-switches-flow)

4. Generate your test data:
```sh
cd $PVS_SCRIPTS
$ ./pvs.py l2 -t
```
**Note:** _You can add `--pp` option in the execution of the command to see the packets._

**Note:** _To also verify the test data of virtual switches individually use `--testdata_all` flag. With his flag `pvs.py` script will run `gen_testdata<switch_name>.py` to each virtual switch, and after will run `gen_testdata<project_name>.py`._   

5. Verify your P4 Code syntax:
```sh
$ ./pvs.py l2 -c
```

6. Run the P4 switch simulation:
```sh
$ ./pvs.py l2 -s
```
**Note:** _You can run `-v` flag to enable the verbose mode in the terminal. The standard output is the log file located at `$P4_PROJECT_DIR/log/`._

7. Run the SUME simulation to virtual switch:

```sh
$ ./pvs.py l2
```

8. Implement your design:

```sh
$  ./pvs.py l2 --imp
```

9. Program the SUME board:

```sh
$  sudo $PVS_PROGSUME
```

### Tutorial 2: L2 Switch + Router
In this tutorial you will learn how to build and execute the L2 Switch + Router project in PvS architecture.

#### Steps
1. Follow steps 1-3 of the L2 Switch tutorial described above, only by changing the project name from `l2` to `l2_router`.

2. Generate your test data:
```sh
cd $PVS_SCRIPTS
$ ./pvs.py l2 router -t
```
**Note:** _You can add `--pp` option in the execution of the command to see the packets._

**Note:** _To also verify the testdata of virtual switches individually use `--testdata_all` flag. With his flag `pvs.py` script will run `gen_testdata<switch_name>.py` to each virtual switch, and after will run `gen_testdata<project_name>.py`._   

3. Verify your P4 Code syntax:

```sh
$ ./pvs.py l2 router -c
```

4. Run the P4 switch simulation:
```sh
$ ./pvs.py l2 router -s
```
**Note:** _You can run `-v` flag to enable the verbose mode in the terminal. The standard output is the log file located at `$P4_PROJECT_DIR/log/`._

5. Run the SUME simulation to all virtual switches:

```sh
$ ./pvs.py l2 router
```

6. Implement your design:

```sh
$  ./pvs.py l2 router --imp
```

7. Programming the SUME board:

```sh
$  sudo $PVS_PROGSUME
```

### Tutorial 3: L2 Switch + Router + Firewall
In this tutorial you will learn how to build and execute the L2 Switch + Router + Firewall project in PvS architecture.

#### Steps
1. Follow steps 1-3 of the L2 Switch tutorial described above, only by changing the project name from `l2` to `l2_router_firewall`.

2. Generate your test data:
```sh
cd $PVS_SCRIPTS
$ ./pvs.py l2 router firewall -t
```
**Note:** _You can add `--pp` option in the execution of the command to see the packets._

**Note:** _To also verify the testdata of virtual switches individually use `--testdata_all` flag. With his flag `pvs.py` script will run `gen_testdata<switch_name>.py` to each virtual switch, and after will run `gen_testdata<project_name>.py`._   

3. Verify your P4 Code sintaxe:

```sh
$ ./pvs.py l2 router firewall -c
```

4. Run the P4 switch simulation: 
```sh
$ ./pvs.py l2 router firewall -s
```
**Note:** _You can run `-v` flag to enable the verbose mode in the terminal. The standard output is the log file located at `$P4_PROJECT_DIR/log/`._

5. Run the SUME simulation to all virtual switches:

```sh
$ ./pvs.py l2 router firewall
```

6. Implement your design:

```sh
$  ./pvs.py l2 router firewall --imp
```

7. Programming the SUME board:

```sh
$  sudo $PVS_PROGSUME
```
