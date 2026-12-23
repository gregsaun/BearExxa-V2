# BearExxa V2 CAD Files

Here is the file structure for CAD files shared.

## Native CAD Files

We are using Autodesk Fusion as CAD software.

### File bearexxa_assembly.f3z

This is the main design file containing the full assembly of every parts except for the optional parts 'mmu_ercf' and 'reverse_bowden'.

By default the `e_body` component in this assembly is configured to show a motor with 13 teeth gear and the standard Bondtech gears (non-IDGA). However, this design can generate all variations : *e_body_13t* (default), *e_body_idga_13t*, *e_body_17t* and *e_body_idga_17t*.

#### e_body versions

The design `e_body` has a parameter called 'num_motor_teeth' to adjust the body size according to the motor gear size. It is set to 13 teeth by default.

To generate the *e_body_17t* you have to set the parameter 'num_motor_teeth' to '17' and unsuppressed the group (of features) called 'modify_body_for_17t'.

The *e_body_idga_13t* is already present by the component `e_body_idga_00t` but hidden, click on the eye on its left to make it visible. If you want to generate *e_body_idga_17t* you simply repeat the steps in the previous paragraph and make the component `e_body_idga_00t` visible.

#### x_carriage versions

The component `x_carriage` has a parameter called 'num_motor_teeth' to adjust the body size according to the motor gear size. It is set to 13 teeth by default. to obtain the *x_carriage_17t* you just have to set this parameter to '17'.

#### optional part x_end_idler_tensioner_mk3_smooth

You will find it in the `x_end_idler` design but hidden, click on the eye on its left to make it visible.


### File optional_parts/e_body_mmu_assembly.f3z

Contains all parts of the MMU design. It is compatible with both 13t and 17t motor gear versions.

The design `e_fs_chimney_mmu_assembly` has a parameter 'pcb_height' to set the size of the chimney according to the motor gear size. By default it is for 13 teeth but you can set it to 'pcb_height_for_17t' to get the 17 teeth motor gear.

### Files optional_parts/reverse_bowden/*.f3z

Contains all optional parts for a reverse bowden setup.

### File tools/tool_ptfe_cutter.f3d

This the tool to cut the PTFE tube at the right length.


## STEP Files

Those files are provided for interroperability but are not the native source files.

The file bearexxa_assembly.step contains all parts for the 13t motor gear version except for the optional parts 'mmu_ercf' and 'reverse_bowden'. Note that some components are hidden but you can make them visible by clicking on the eye their left.

The folder `motor_with_17t_step` contains the parts specific to the 17t motor gear version.

  > [!NOTE] The STEP files are in the design orientation and not in the print orientation.