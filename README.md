**Archived: NVIDIA AI Workbench is being discontinued.**

This repository is archived and will no longer receive updates or support. To continue using this project outside AI Workbench, follow the migration guidance below.

### Migration Instructions

**You can migrate your projects to containers you manage yourself.**
Use your project configuration to recreate the build and runtime with Docker or Podman.

**Your existing installation may continue working, but you will no longer receive updates or support.**
Future operating system or dependency changes may prevent it from working.

**Some features and workflows will stop working.**

- **Models, Brev and Open In** flows will stop working.
- **New installations, repairs and some project builds** will stop working as downloads and Workbench container images are removed.

> **Warning**
>
> **Complete any new installation or Podman setup before January 8, 2027.**
> Desktop App, CLI and Workbench Podman distribution downloads will be taken offline on that date.

#### Prepare Your Project

**Step One: Back up your project before uninstalling AI Workbench.**

- Copy the full project, including the hidden `.project` directory, uncommitted changes, ignored data and Git LFS content.
- Back up data in named volumes and host mounts separately.
- Keep secret values and agent login state in private storage. These may be stored outside the repository. Keep them out of Git, prompts and logs.

> **Warning**
>
> **On Windows, keep the `NVIDIA-Workbench` WSL distribution until your replacement works.**
> Check from PowerShell which distribution holds your project and container runtime.
> Your project may be in `NVIDIA-Workbench` rather than your default Ubuntu distribution.
> Copy projects, data and secrets before moving to another distribution. Removing `NVIDIA-Workbench` deletes its filesystem.

**Step Two: Inventory your project configuration.**
Use `.project/spec.yaml` to identify the base image, container user, GPU and shared-memory requirements, mounts, environment variables, secret names and apps.
See the [AI Workbench Project Specification](https://docs.nvidia.com/ai-workbench/reference/projects/spec).

**Review the files that define your build and startup behavior.**
Read the following files where present:

- `preBuild.bash`, `apt.txt`, `preLanguage.bash`, `requirements.txt` and `postBuild.bash`
- `onStart.bash` and `variables.env`
- The active Compose file

**You can use an AI coding agent to help map these files to a standalone setup.**
Review the generated configuration against your project's requirements.

#### Recreate Your Environment

**Step Three: Set up a container runtime you control.**
Start with the Docker or Podman setup you already use.
Check runtime access, CPU architecture and GPU compatibility on the destination.
For a fresh setup, follow the runtime's current installation instructions.
If you move to a new WSL distribution, configure runtime access there too; it does not inherit the old distribution's setup.

**Step Four: Recreate the build in a Dockerfile or Containerfile.**
Preserve the project's build order, package-manager environment, user permissions and base-image startup behavior.
Choose a compatible base image that will remain available after Workbench images are removed from NGC.
Test dependency and CUDA compatibility when changing images.

**Step Five: Recreate the runtime with scripts or Compose.**
Keep repeatable start and stop commands in your project.

- Mount the project at `/project` and restore the required data mounts.
- Pass environment variables and private secret files explicitly.
- Match GPU and shared-memory settings and preserve file ownership.
- Verify that stopping or replacing a container does not discard project data.

**Step Six: Reconnect each app and Compose service.**
Record how each app starts, stops, reports readiness and exposes its port.
Replace Workbench-provided variables and proxy prefixes with explicit values for your new setup.
Give Compose the environment variables and secrets it needs for variable interpolation.
Verify that JupyterLab, web apps and model services are ready to use after their containers start.

**Step Seven: Update your agent's instructions and configuration.**
Review `AGENTS.md`, `CLAUDE.md`, installed skills, hooks and startup scripts.
Replace directions to use the Desktop App, `nvwb` or Workbench-managed mounts with your new build, restart and Compose commands.
If you retain `.project/spec.yaml`, make sure your instructions explain that you now manage the container yourself.
Check private authentication storage, secret filtering and policy paths before reusing agent configuration.

#### Connect to Remote Environments

**Step Eight: Use NVIDIA Sync to connect to a remote Linux host.**
If you run your project remotely, add or import the host in Sync, then build and run the container on that host through its SSH connection.
Keep remote paths and secrets on the remote host.
Use Sync for IDE access and port tunnels. See the [NVIDIA Sync guide](https://docs.nvidia.com/sync/latest/index.html).

**Configure custom app scripts to start or reach the appropriate container or Compose service.**
Sync does not convert Workbench app definitions.

#### Verify Your Migration

**Step Nine: Test your replacement with AI Workbench stopped.**

- Test a fresh build, project start and stop, file writes, persistent data, secrets and each app.
- Test GPU access and remote reconnection where applicable.
- Check that your workflow uses no `nvwb` commands, Workbench services or retired image downloads.

**Remove old containers and the Workbench proxy only after your replacement works.**
Keep your backups until you have verified the migrated project and its data.

### Develop Utilities and an Agent Skill

**You can ask an agent to help recreate the Workbench workflows you use.**
Use this approach alongside the migration steps above, before removing your existing installation.
While your installation is still available, have the agent read the [CLI reference](https://docs.nvidia.com/ai-workbench/reference/user-interface/cli), explore `nvwb` command help and inspect your project's configuration.
Use your working installation to understand the build, runtime settings and app behavior that your replacement needs to preserve.

**Capture repeatable operations in small utilities you can review and test.**
Ask the agent to create scripts for the operations you need, such as checking runtime access, building the image, starting and stopping containers, or checking app readiness.
Have these utilities use Docker, Podman or Compose directly so they work independently of Workbench.
Give them clear exit codes and structured output that an agent can interpret, and keep secret values out of their output.

**Create a skill that explains how to use your utilities.**
A skill is a reusable set of instructions for your coding agent.
Keep the instructions in plain Markdown and document:

- When to run each utility and what inputs it needs
- How to interpret its output and diagnose failures
- Which project requirements to preserve, including mounts, permissions, GPU settings and app startup behavior
- How to verify the result with Workbench stopped

**Let the agent adapt the workflow while your utilities perform the repeatable steps.**
Test the utilities on your project before relying on the skill, and update your agent's project instructions to use them.

---

# NVIDIA AI Workbench: Introduction
This is an [NVIDIA AI Workbench](https://developer.nvidia.com/blog/develop-and-deploy-scalable-generative-ai-models-seamlessly-with-nvidia-ai-workbench/) example project that provides a short introduction of the cuDF library, a Python GPU-accelerated DataFrame library (built on the Apache Arrow columnar memory format) for loading, joining, aggregating, filtering, and otherwise manipulating data. cuDF also provides a pandas-like API that will be familiar to data engineers & data scientists, so they can use it to easily accelerate their workflows without going into the details of CUDA programming. Users who have [installed AI Workbench](https://www.nvidia.com/en-us/deep-learning-ai/solutions/data-science/workbench/) can get up and running with this project in minutes. 

Have questions? Please direct any issues, fixes, suggestions, and discussion on this project to the DevZone Members Only Forum thread [here](https://forums.developer.nvidia.com/t/support-workbench-example-project-rapids-cudf/278372/1). 

## Project Description
Included in this project are eight tutorial notebooks. The first five are relatively easy to run; the last three (*) may require a low GPU RAM user ( < 16GB) to push the project to heavier hardware to run all of the performance benchmarks. Good news: Workbench makes this easy!  

* [cudf-pandas-demo](./code/cudf-pandas-demo.ipynb): This notebook demonstrates the acceleration that `cudf.pandas` gives over vanilla Pandas. The example runs through loading some data with Pandas and getting some performance numbers, then running the same code again with the `cudf.pandas` plugin to show the speedup that is possible with NVIDIA hardware.

* [10min](./code/10min.ipynb): This is a short introduction to cuDF and Dask-cuDF, geared mainly towards new users.

   _cuDF_ is a Python GPU DataFrame library (built on the Apache Arrow columnar memory format) for loading, joining, aggregating, filtering, and otherwise manipulating tabular data using a DataFrame style API in the style of pandas.

   _Dask_ is a flexible library for parallel computing in Python that makes scaling out your workflow smooth and simple. On the CPU, Dask uses Pandas to execute operations in parallel on DataFrame partitions.

   _Dask-cuDF_ extends Dask where necessary to allow its DataFrame partitions to be processed using cuDF GPU DataFrames instead of Pandas DataFrames. For instance, when you call dask_cudf.read_csv(...), your cluster’s GPUs do the work of parsing the CSV file(s) by calling cudf.read_csv().

   Which libraries do I use? If your workflow is fast enough on a single GPU or your data comfortably fits in memory on a single GPU, you would want to use cuDF. If you want to distribute your workflow across multiple GPUs, have more data than you can fit in memory on a single GPU, or want to analyze data spread across many files at once, you would want to use Dask-cuDF. 
  
* [cupy-interop](./code/cupy-interop.ipynb): This notebook provides introductory examples of how you can use cuDF and CuPy together to take advantage of CuPy array functionality (such as advanced linear algebra operations). 
  
* [missing-data](./code/missing-data.ipynb): In this section, we will discuss missing (also referred to as NA) values in cudf. cudf supports having missing values in all dtypes. These missing values are represented by <NA>. These values are also referenced as “null values”.

* [Introduction_to_Strings](./code/Introduction_to_Strings.ipynb): This notebook shows how to manipulate strings with cuDF DataFrames.

* [Introduction_to_Exploratory_Data_Analysis_using_cuDF](./code/Introduction_to_Exploratory_Data_Analysis_using_cuDF.ipynb): This notebook shows how to perform basic EDA with cuDF DataFrames

* [Introduction_to_Time_Series_Data_Analysis_using_cuDF](./code/Introduction_to_Time_Series_Data_Analysis_using_cuDF.ipynb): This notebook shows how to do EDA on time-series DataFrame with cuDF

* [performance-comparisons](./code/performance-comparisons.ipynb) (*): This notebook compares the performance of cuDF and pandas. The comparisons performed are on identical data sizes. This notebook primarily showcases the factor of speedups users can have when the similar pandas APIs are run on GPUs using cudf. This notebook is written to measure performance on NVIDIA GPUs with _large_ memory. Performance results may vary by data size, as well as the CPU and GPU used.

---
**Important Considerations:**
* The notebook titled ```performance-comparisons.ipynb``` may take a long time to execute on laptop and/or workstation hardware. This is because we are running benchmarks and conducting dataframe operations on massive datasets using both Pandas and cuDF. Feel free to adjust the ```num_rows``` variable as needed. 

* If working locally on a laptop or workstation, also consider pushing this project to heavier hardware (original notebook authors used 2x H100 GPUs) to run this notebook. Good news: NVIDIA AI Workbench makes this push easy! 

---

## System Requirements:
* Operating System: Ubuntu 22.04
* CPU requirements: None, tested with Intel&reg; Xeon&reg; Gold 6240R CPU @ 2.40GHz
* GPU requirements: Any NVIDIA training GPU, tested with NVIDIA A100-40GB
* NVIDIA driver requirements: Latest driver version
* Storage requirements: 40GB

# Quickstart
The notebook(s) in this project were adapted from the RAPIDS cuDF Github repository, which can be found [here](https://github.com/rapidsai/cudf/tree/branch-23.12/notebooks).

If you have NVIDIA AI Workbench already installed, you can use this Project in AI Workbench on your choice of machine by:
1. Forking this Project to your own GitHub namespace and copying the clone link

   ```https://github.com/[your_namespace]/<project_name>.git```
   
2. Opening a shell and activating the Context you want to clone into by

   ```
   $ nvwb list contexts
   
   $ nvwb activate <desired_context>
   ```
   
3. Cloning this Project onto your desired machine by running

   ```
   $ nvwb clone project <your_project_url>
   ```
   
4. Opening the Project by

   ```
   $ nvwb list projects
   
   $ nvwb open <project_name>
   ```
   
5. Starting JupyterLab by

   ```
   $ nvwb start jupyterlab
   ```

6. Navigate to the code directory of the project. Then, open the notebooks provided and begin working through them at your own pace. Happy coding!

---
**Tip:** Use ```nvwb help``` to see a full list of commands. 

---

## Tested On
This notebook has been tested with an NVIDIA A100-40gb GPU and an Intel(R) Xeon(R) Gold 6240R CPU (2.40GHz) on the following version of NVIDIA AI Workbench: ```nvwb 0.2.66 (internal; linux; amd64; go1.18.10; Tue Sep 12 18:50:21 UTC 2023)```

## License
This NVIDIA AI Workbench example project is under the [Apache 2.0 License](https://github.com/NVIDIA/rapids-cudf/blob/main/LICENSE.txt)
