## Overview
- [**mod_lticontainer**](https://github.com/moodle-fumihax/mod_autoattendmod.git) is a module that supports the setting of LTI custom parameters in Moodle.
    - v1.2.0 (10/07/2022)  support of multi Moodle Hosts
    - v1.3.0 (19/07/2022)  support of JupyterHub API
    - **v1.4.0** (27/08/2023) support of REST
- Used in combination with [**LTIContainerSpawner**](https://github.com/jupyter-fumihax/lticontainerspawner.git)
    - It is useless unless used in combination with LTIContainerSpawner.

* See also Wiki
    * [**Moodle + JupyterHub**](https://gitlab.nsl.tuis.ac.jp/iseki/lticontainerspawner/-/wikis/Moodle-+-JupyterHub)
    * [**LTIContainerSpawner**](https://gitlab.nsl.tuis.ac.jp/iseki/lticontainerspawner/-/wikis/md/LTIContainerSpawner)

<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/4e4348d6-5145-44a0-90d1-5a6f434862fc" width="65%">

- Note: Since **the xmlrpc function was removed** from the core in Moodle 4.1.5 or later, **REST** is now used for communication with ltictr_proxy and Moodle.

## Functions
- **LTI custom parameters** configuration support.
- Communicates with Docker/Podman hosts. (container_rsock.sh)
    - Get the name of the container image.
    - Remote creation (this function is off by default) and remote deletion of volumes.

## Install
- Login to the Moodle host and work as root.
```
# cd [Moodle Path]/mod
# git clone https://github.com/moodle-fumihax/mod_lticontainer.git lticontainer
# mv mod_lticontainer lticontainer
# chown -R [Effective user of the www server].[Effective group of www servers] lticontainer

Log in to Moodle as admin user
```

## Module Settings
### Settings of LTIContainerSpawner module（**"Over View"** Tab -> **Edit settings** ）
#### Settings of Container and LTI
- **JupyterHub (container host) URL**
    - URL to connect to upyterHub.
        - ex.) https://castor5.nsl.tuis.ac.jp:443
- **Container system**
    - Select the container system to be used from Docker or Podman. (Select the one installed on your Moodle host)
- **Container user**
    - Specify a user to communicate with mod_lticontainer on a host running Docker or Podman.
    - This user must be able to read and write to Docker or Podman sockets, and must be able to ssh in from a Moodle host.
- **Password of container user**
    - The password for the **Docker/Podman user** using ssh from the Moodle host.
- **JupyterHub API Token**
    - The same value as the **api_token** in the JupyterHub configuration file (jupyterhub_lticontainer_config.py). At least 8 characters are required.
- **Show custom parameters**
    - If Yes, the current LTI custom parameters will be displayed at the bottom of the **LTI Edit** screen. 
- **Image name filter words**
    - Filtering of the container image name displayed in **Container image** on the **LTI Edit** screen.
    - If some strings of names are specified, only the container image names that contain them are shown (**AND selected**). If none of the names are specified, all container image names are displayed.
    - If a minus sign (**-**) is added to the beginning of a string, the container image name containing the string is not displayed (**OR selected**). This specification takes precedence over the display specification.
- **Does mod_lticontainer create Docker volumes ?**
    - Specify whether or not to create the Docker volume when the configuration is saved.
    - Systematically, either Yes or No is acceptable.

#### Settings of Dashboard and Charts
- **Use Dashboard function**
- **REST Token for the Web services**
  - Token key for acquiring user data (using Server/Web service) in Dashboard. See the bottom of this page for the key generation method.
- **Time period of Real Time Charts (s)**
- **Time period of Any Time Charts (s)**
- **Max users in Bar chart**
- **Max code cells in Bar chart**
- **Max users in Line chart** 


###  Moodle (LMS) Host side
- The effective user of a WWW server must be able to write to its home directory. (Because it is necessary to write ssh configuration data).
    - If the file is not writable, "The web server process does not have write access to its own home directory. Please check the permissions" error message is displayed.
    -Ex. In the case of Apache, the user apache must have write permission to /var/www.
- If you are using a Docker host, you will need to have at least **docker-ce-cli/docker-cli** installed on the Moodle host.
- If you are using a Podman host, you will need to have at least **podman-remote** installed on your Moodle host.
-  For CentOS 7, the **openssh-askpass** package is required.

### Docker/Podman Host side
- Group users should be able to read and write to UNIX socket files.
    - The remote control user must be a member of the UNIX socket file group (to access the UNIX socket file).
- No login shell is required for remote control users.

### container_rsock.sh
- Shell script for remote control of Docker/Podman.
- Connect a UNIX socket file from the Moodle host to the Docker/Podman host using ssh port forwarding.
- Docker/Podman host must have a user who can log in via ssh login.
    - The user must be able to read and write Docker/Podman UNIX socket files.
    - The simplest way to do this is to give read/write permissions to a group of UNIX socket files and put the user in that group.
    - A connection check script **check_rsock.sh** is also provided.
        - ex）./check_rsock.sh docker jupyterhub.hogebar.jp docker pass_of_docker images 
    - **Troubleshooting (Podman)**
      - On CentOS, Rocky Linux, it reverts back to the original (root.root) once set.
      - `chown -R podman /var/run/podman/`, if the user name is podman.   

### Setting of a token to use the Server/Web service
1. Login as an admin user, "**Site administration**" -> "**General**" 
    1. Click on "**Advanced features**"
    2. Check the "**Enable web services**"
2. "**Site administration**" -> "**Server**" -> "**Web services**" -> "**External services**"
    1. See the "**JupyterHub Notebook Logs**" record.
    1. Click on "Authorised users" under "**JupyterHub Notebook Logs**"
1. Select an appropriate user (a user in the teacher role) and make him/her  "**Authorised users**".
1. Go back to the "**Web services**" menu and select "**Manage tokens**".
1. Click on "**Add**".
    1. Enter the user name you have just selected in "**Username/User id**".
    1. Select "**JupyterHub Notebook Logs**" as the service.
    1. Click on "**Save changes**".
1. If you go back to "**Manage tokens**", you will find that a token for the user has been created, and you can copy it.
1. Set to token to "**Settings of Dashboard and Charts**" / "**REST Token for Web services**" of mod_lticontainer setting display.
2. After completing the settings, save them once in LTI Edit. **If the settings are not saved, you will not be reflected in LTI**.


### Unsupported
#### Moodle with CentOS7
- **openssh-askpass** package is required.
- Install docker because the --url option is not available in podman-remote.

#### Moodle 3.9.0 and below
- Under Moodle 3.9.0, the column for storing custom parameters in the lti plugin is VARCHAR(255), so if the custom parameter exceeds 255 bytes, writing to the database will fail.
- If you really want to work with 3.9.0 or lower, convert the **instructorcustomparameters** column to **longtext** by the following command.
  - **`alter table mdl_lti modify column instructorcustomparameters longtext;`**


## Operation (Tab)
### Over View
- Show current settings
- **Edit settings** to go to the settings page.
### Dashboard
- To use the Dashboard function, you need to execute **ltictr_proxy**.
<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/8319005a-12ce-47c7-b179-d973a4a78b64" width="70%">

### Charts
- To use the Charts function, you need to execute **ltictr_proxy**.
#### Real Time Charts
- Default period time is 90 minutes.
<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/c46795b2-d5df-4473-b790-5a294cddb6fb" width="60%">

#### Any Period Time Charts
- Default period time is 7 days.
<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/00180b43-0553-4d93-bcd2-cbc89429e2ad" width="60%">

<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/55fecf1b-5d6d-4a19-87fd-c35e56c5082b" width="60%">

### LTI Connections
- List of LTI connections (instances of external tools) under your control
- Click **Edit settings** to go to the screen where you can specify the connections you want to remove from the control.
- Click on the displayed LTI Name to display **LTI Edit**.

### Docker Volumes
- A list of the volumes used by the JupyterHub host (only the volumes used in the course) and their deletion.
- Personal volume is not controlled.
- The volume name shown here is an abbreviated name.
    - Full name of the volume: **lms_[ vol | sub | prs ]\_[Volume Name]\_[Course ID]\_[FQDN of Moodle]**
    - Ex. **lms_vol_abc_98_el.mml.tuis.ac.jp**

### JuoyterHub User
- If a user can no longer log in to JupterHub with **500:Internal Server Error** error message, select the this tab and delete the user entry. The ordinary users can delete their own entries. 

### LTI Edit
- Rewrite the custom parameters of the LTI (external tool) instance.
    - Normally, you only rewrite the data in the DB.
    - カThe custom parameters are sent when you actually login to JupyterHub.
    - It is also possible to configure the Docker volume to be created when the data is updated. 

* LTI custom parameter setting screen
<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/52b67680-a8b0-4f47-bc51-c8ff5fb5e77d">

#### Accessible users
- Relative to LTI custom parameter **lms_users**.
- Specify the user who can mount the volume described in the Volume section.
- The user should write their Moodle username, separated by commas (,) or spaces.
- By default (blank), not all users can mount the volume.
- An asterisk (**\***) indicates that the volume can be mounted by all users.

#### Teachers 
- Relative to LTI custom parameter **lms_teachers**.
- Specify the teachers of the course. The specification is the same as **lms_user**.
- Note that the owner of **Task volume** and **Submit volume** may be removed from the teacher group if the teacher membership is changed during the process.
- **Teacher's privilege**.
    - Teachers are not affected by the control of the volume mount (can be mounted all volumes in any case).
    - Teachers can read and write in **Task volume**, **Submit volume** and can delete files in these volumes.
        - Students are not allowed to write on the **Task volume**.
        - Students are only allowed to access files in the **Submit volume** if they have made their own copy of the file in this volume. 
            - If the teacher copies the files in the Submit volume, it can be accessed by the students. 
    - If the access name of a volume is prefixed by a minus sign (**-**), only the teacher will be linked for access (the link will be made with the name with the **-** removed).
        - Used when you do not want students to be able to access the site via a link (not for security reasons, but to reduce confusion for students)
        - When using **Personal volume**, it is convenient to use the same volume name by specifying the link name with minus in **Task volume**.
    - Teachers can use the **sudo** command in a container even if the **GRANT_SUDO** environment variable is **no**.


#### Container image
- Relative to LTI custom parameter **lms_image**.
- Specify the container image to launch. The default is the image specified in the configuration file.
- If you choose an image other than Jupyter Lab/Notebook, the system will die with high probability.
    - It is possible to filter the container image name to be displayed by **Image name filter words** in the module configuration.

#### Default URL
- Relative to LTI custom parameter **lms_defurl**.
- Specify whether you want to access Lab or Notebook. The default is the URL specified in the configuration file.
- If Lab is specified, a 404 not found will occur if the container image to be launched does not support Lab.

#### CPU Limit
- Relative to LTI custom parameter **lms_cpulimit**.
- The maximum number of CPUs in the container. 

#### Memory Limit 
- Relative to LTI custom parameter **lms_memlimit**.
- The memory limit in the container.

#### Volume section
- The **Task volume** and **Submit volume** are mounted when a user accesses JupyterHub (with permission).
    - The way to write the accessible (mountable) users is the same as **lms_users** (Accessible users). However, by default (blank), all users are accessible.
    - The individual accessible users specified here take precedence over **lms_users** (Accessible users).
    - You can also use asterisks (**\***), but there is no point in doing so. You can leave it blank.
    - By default, the moment someone accesses jupyterHub and logs in, the volume is created (if it doesn't exist) and mounted.
        - You can change the timing of volume creation in the module configuration **Does mod_lticontainer create Docker volumes?**.
- **Personal volume** does not actually mount the volume, but uses the user's home area (or part of it).
    - Use it as a personal (course-specific) work area, as each user can use a different area.
- Mounted volumes (including personal volumes) can be accessed by symbolic links with access names.
    - Useful for volume reuse.
    - For each LTI connection (instance) of the cource, the directory shown to the user can be changed.
        - The mount points remain intact when the volume is removed, and do not look good. It is better to hide them under a dot (.) directory (.volumes by default)
- To remove the volume mount from the custom parameters, create an entry without an access name.
    - As for Personal Volume, be aware that if you remove it from a custom parameter, you may forget that it exists (you can check this by looking in your own directory)
- Specifying the Volume Name
    - Only lower case letters and numbers are allowed. (snake case)
    - The same volume name can be specified for all three types of volumes (vol, sub, prs).
- About Access Name
    - Kanji designation possible.
    - A only dot (.) is specified, the link is created with the full name of the volume.
    - If you create an entry without an access name, it will be removed from the custom parameters.
    - If the access name of a volume is prefixed by a minus sign (**-**), only the teacher will be linked for access (- will be deleted and linked)

##### Task volume
- Relative to LTI custom parameter **lms_vol_[displayed name]=[access name]: [accessible user]**.
- A volume for presenting tasks. Writable by the teacher, but read-only by the students.
- Can be deleted in the Volumes tab.
- Permissions: rwxrwsr-x, Owner: the first teacher to access, Group: teachers

##### Submit volume 
- Relative to LTI custom parameter **lms_sub_[displayed name]=[access name]: [accessible user].
- A volume for collecting assignments. The teacher can read (write and delete: only the owner can do this) but the students can only submit (write) assignments and access (read and delete) their own submissions.
- However, if the teacher has copied the file in the Submit volume, the students can access it.
- Can be deleted in the Volumes tab.
- Permissions: rwxrwsrwt, Owner: the first teacher to access, Group: teachers

##### Personal volume
- Relative to LTI custom parameter **lms_prs_[displayed name]=[access name]: [accessible user].
- This is a directory that is permanently created on the user's dedicated volume.
- Only the user himself can access it.
- Task volumes and Submit volumes can be deleted from the Volumes tab, but once created, they can only be deleted by the system administrator (root) or user.
- **If you create a Task volume with the same name (volume name) as the Task volume, the contents of the Task volume will be copied here when the container starts. ** (overwriting is not allowed)
    - The main purpose is to distribute teaching materials (assignments).
    - It is cumbersome to handle, but powerful (I think) when used well.
- If the authorized user does not have a name, no operation is performed on the directory. (The directory itself exists.)
    - Links are not made from access names.
    - If the name is the same as the Task volume (volume name), no copy is made.

#### Other custom parameters
- **lms_sessionifo** 
    - The instance ID of this module and the ID of the corresponding LTI connection (external tool) instance are automatically set. ex. lms_sessionifo=6,13
    - There is nothing for the user to worry about. This data is actually sent to the [**Ltictr_Proxy**](https://gitlab.nsl.tuis.ac.jp/iseki/lticontainerspawner/-/wikis/md/Ltictr_Proxy) .
- **lms_iframe**
    - iframe support. Automatically set.
    - It works without setting the host_url, but the default host_url is a bit lax for security reasons. Set the actual URL if you can. 
    - Cannot be used if the host Python version is less than 3.7 (jupyterhub error).
        - The reason is tornado cannot handle the samesite of the cookie.
            - Error messages in jupyterhub：http.cookies.CookieError: Invalid attribute 'samesite' 
        - Some web browsers may not be able to use it.
    - If you want to try the iframe feature, you need to uncomment the following three lines in the configuration foul.
        ```python
        # if you charenge to show iframe, uncomment bellow 3 lines.
        #if sys.version_info >= (3, 8) :
        #   cookie_options = { "SameSite": "None", "Secure": True }
        #   c.JupyterHub.tornado_settings["cookie_options"] = cookie_options
        ```
- Custom parameters that are not currently used (but implemented).
    - lms_option: Command options.
- It has no effect on any custom parameters other than those used by this module.

#### Display of LTI Custom Parameters
- Select Yes for **Show custom parameters** in the module settings to display the current LTI custom parameters.

## Example of usage
#### Creating assignments
1. Settings
    - Accessible Users : **Blank**
    - Teachers : Your username
    - Container image : Image for use in assignments
    - Use one Task volume, one Submit volume, and one Personal volume.
        - The volume name should be the same for all volumes.
        - Task volume : Access name with a minus sign (**-**) at the beginning. Accessible Users should be **your username**.
        - Submit volume : Volume for collecting issues. Give an appropriate access name. Accessible Users should be left **Blank**.
        - Personal volume : Volume for student's work. Give an appropriate access name. Accessible Users should be left **Blank**.
1. Log in to JupyterHub.
1. The materials created in the Task volume will be automatically copied to the student's Personal volume when the student logs in to JupyterHub.

#### Publication of issues
1. Settings
    - Accessible users : Change to **\***
    - Task volume : Change the Accessible Users to **Blank**. Task volume is not shown to students.

#### Implementation and submission of assignments (Students)
1. Students will use the files in their Personal volume to complete the assignment.
2. If the assignment file is corrupted, or if the student wishes to start over, he/she should delete or rename the assignment file and log JupyterHub in again.
3. To submit, copy the assignment file to the designated Submit volume.
    - The **submit** command automatically appends the user name to the file name and copies the file into the Submit volume.
        - Example: !submit kadai-1.ipynb

#### Issue Collection
1. Closing an Issue
    - To close an assignment, enter your **username or the grading teacher's username** in the Accessible Users field of the Submit volume.
        - Only the grading teacher will be able to access the Submit volume.
    - The **extract** and **tocsv** commands can be used for grading.

## Reference
### Presentation
- [Moodle Moot 2022](https://moodlejapan.org/course/view.php?id=89), Slide：[Moodle_JupyterHub.pdf](uploads/437b4e14fd3a3440bf4e2d9b001ce4c7/Moodle_JupyterHub.pdf) (19/2/2022)

### Paper
- "[Moodle and JupyterHub Integration
by LTI Custom Parameters](https://moodlejapan.org/pluginfile.php/17442/mod_resource/content/1/proceedings2022.pdf)", Fumikazu Iseki and Masanori Urano, PROCEEDINGS OF MOODLEMOOT JAPAN 2022 ANNUAL CONFERENCE, pp.20-25, 7/22/2022



