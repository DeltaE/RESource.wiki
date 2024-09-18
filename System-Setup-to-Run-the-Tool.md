This tool has been developed to work within Linux Platform therefore it could be run in Linux distributions and also on Windows Sub-system for Linux.
> We have tested it on Ubuntu 20.04.6 (64 bit, GNOME Vr. 3.36.8, Windowing System X11)  and WSL2.

# 1. If ...
your workspace is already in LINUX paradigm, you can skip this step. If your workspace is WINDOWS OS, please follow the steps:

## Step 1.1 : Check if you have WSL in your windows
- Open PowerShell and run the following command:
```console
wsl --list --verbose
```
if it says something like this :
```
NAME      STATE           VERSION
* Ubuntu    Running         2
```
You are good to go for next steps ! 

- If you don't have WSL in your windows, please check this [install wsl on windows](https://learn.microsoft.com/en-us/windows/wsl/install)

Now you can open WSL just by typing "wsl" in your powersell or you can search for ubuntu distribution from your windows startmenu search.

## Step 1.2 : Install a Ubuntu Distribution for your WSL
- You can try windows app store or [Install Ubuntu on WSL2](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#3-download-ubuntu) 

# 2. Package Manager
We have used __Anaconda__ as a package manager and enviorment management. 

## Step 2.1 Install Anaconda in your WSL

- Check [Steps to Install Anaconda on Windows Ubuntu Terminal](https://gist.github.com/kauffmanes/5e74916617f9993bc3479f401dfec7da)

Now you have the test-bed ready for our tool !

# 3. Workflow Management Tool
We will be using __Snakemake__ as our workflow management tool and automation of the sequential run of the scripts.

This step is crucial to be done as first step of installation in your Conda set-up. It is recommended to keep the workflow management tool as a standalone enviroment to avoid conflicts between the dependencies of your scripts and snakamake's own dependencies. 

>The steps are adopted from [snakemake installation](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)

Snakemake's Official installation recommends to use __mamba__ as it handles (resolves) the environment packages better and faster.

## Step 3.1 : Install _mamba_
```
conda install -n base -c conda-forge mamba
```
## Step 3.2 : Install _Snakemake_ as a standalone Environment.

* create _snakemake_ as a fresh enviroment and install from source.

>Pseudo_code: mamba create -c conda-forge -c bioconda -n <your_env_name> snakemake. We have defined our environment name as "_Linking_". hence : 
```
mamba create -c conda-forge -c bioconda -n Linking snakemake
```
* This should create an environment to your Linux/WSL system named as "_Linking_". We will use this environment to run our workflow. We will update this environment with our environment configuration file provided in this repo. Prior to doing this, follow the steps below -

# 4. Lets PULL everything from the Repository to initialize the tool ! 
## Step 4.1 : Clone the Tool Repository
- clone this repository [Bidirectional_Linking_Tool](https://github.com/DeltaE/Bidirectional_Linking_Tool) with bash cmd
  
```console
git clone https://github.com/DeltaE/Bidirectional_Linking_Tool
```

## Step 4.2 : 
Lets update our existing environment "__Linking__" with the configuration file provided in this repo. Please note that, to __update__ environment, you need to have existing environment in the same name. That's why we installed snakemake in the environment named as __Linking__.
- Run the following cmd in WSL/Linux bash. 
```console
conda env update -f env/Linking.yaml
```
* This should update environment to your Linux/WSL system named as "Linking" with all the required packages.

## Step 4.3 : Install Local Package

* Change the Directory to the root folder of this repo i.e. __Bidirectional_Linking_Tool__. Then run the following cmd:

```console

pip install .
```

# 5. Solver
## __CBC__ (open-source)
CBC is our option if you want a free and open-source solver without any license request/registration. CBC can be installed via conda on Linux 
```
conda install -c conda-forge coincbc
```
  >Older Package releases can be found on this [GitHub](https://github.com/coin-or/Cbc).


## __Gurobi__ (free academic license)
<img src="https://github.com/DeltaE/Bidirectional_Linking_Tool/blob/main/concept_graphic/GurobiLogo.jpg" width="30%" height="auto">

  
>(free license for academic purposes, you need an academic official email id to request a license)
  
The installation process is adopted from this [video](https://www.youtube.com/watch?v=OYuOKXPJ5PI). You can follow the video and collect the syntax from here during the steps.

* Step __i__: [Register to Gurobi Portal](https://portal.gurobi.com/iam/register/?target=https%3A%2F%2Fportal.gurobi.com%2Fiam%2Flicenses%2Frequest)
* Step __ii__: Go to gurobi websites's [Downloads > Gurobi-Software](https://www.gurobi.com/downloads/gurobi-software)
Download tar.gz __installation__ file for "__x64 Linux__".
* Step __iii__: Lets do fun (!!??) stuff with bash cmd \.
  
    __a__. open bash and move the tar.gz file to _/opt_ directory. Assuming your donwloaded installer file saved to "_Downloads_" and the name of the file is "_gurobi11.0.0_linux64.tar.gz_"

    ```
    sudo mv ~/Downloads/gurobi11.0.0_linux64.tar.gz /opt
    ```
    __b__. Now your installation file is moved so lets go there by changing directory to "_/opt_"

    ```
    cd /opt
    ```
    __c__. Here we will unzip and extract the installation file materials using the tar cmd
    
    ```
    sudo tar -xzf gurobi11.0.0_linux64.tar.gz
    ```

    __c__. Now we have to set some system variables so that our system knows where to find the gurobi solver files while we call it during our processes. More fun stuff (??!!!) with bash cmd...

    >Careful while copy pating the cmds, one mistake may ruin the process :D 
    
    ```
    export GUROBI_HOME=/opt/gurobi1100/linux64
    export PATH=$GUROBI_HOME/bin:$PATH
    export LD_LIBRARY_PATH=$GUROBI_HOME/lib:"$LD_LIBRARY_PATH"
    ```

    In order for the __environment variables to be set persistently__, __add the three export commands__ above to your ~/.bashrc file (or equivalent).
   
    Now you are ready to set-up the license file !

    __d__. Assuming you registered already to Gurobi portal. Now it's time to REQUEST the license. From the [video](https://www.youtube.com/watch?v=OYuOKXPJ5PI) link we shared ; check carefully from __2:15 mins__ to get through the license key collection and pasting process to bash cmd.

    __e__. !!! __WARNING: You have to be connected to your University Network via direct network connection or vide VPN.__ otherwise the __gurobigetkey__ doesn't hget connected to the license server.

* Step __iv__. Now the final punch to the bash cmd fun :D 
```
conda install -c gurobi gurobi
```