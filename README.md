# tufts-ood-blender-renderer
Open OnDemand app to render animations using Blender on a HPC cluster using GPUs.  The form accepts the path to a Blender file, an output directory, and the HPC resources to use.  Once started, the render job progress can be monitored via the session view in the Open OnDemand Dashboard.

<img width="935" height="871" alt="Blender Render App Screenshot" src="https://github.com/user-attachments/assets/7f139851-882c-459a-8410-9b8d3c8b3228" />

# Features
- Supports Single and Multi node, Multi GPU rendering
- Allows selection of frames to render
- Automatically blocks multiple renderers and cleans up failed frame files
- Supports GPU Model, Parition and QOS selection
- Detects and warns about Out of Memory (OOM) errors

## Requirements

### Compute Node Software

* Blender 4.0+
* CUDA 11.7+
* modules 

### Open OnDemand
* Open OnDemand 4.0+
* Slurm

## App Installation 
Please see the [References section](#software-installation) below for instructions on how to install the software that is launched by this App.

### 1. Clone the repository
```bash
# Batch Connect / Passenger apps:
cd /var/www/ood/apps/sys

# Widgets / Dashboards — check OOD docs for the correct path

git clone https://github.com/TuftsRT/tufts-ood-blender-renderer
cd tufts-ood-blender-renderer

# Pin to a release (recommended)
git checkout v1.0.0
```

### 2. Configure for your site

To use this Open OnDemand app you need to have CUDA and Blender available.  This app assumes the use of modules, and includes the names/version for our cluster.  Update these as needed in the form.yml.erb file, version: can be set to include the modules for one or more version of Blender.

Note: `modtree/deprecated` is proprietary to our cluster, and can be removed.

Also set the value of cluster: to the proper name for your site.

### 3. Partition, GPU and QOS discovery partials

The form builds its partition, GPU type, cores, memory and hours fields from live Slurm data (`scontrol` / `sinfo`) using two shared files bundled with this app:

| File | Purpose |
|------|---------|
| `resource_discovery.erb` | Queries Slurm and generates the partition, GPU type, cores, memory and hours form fields. |
| `partition_qos.rb` | Partition and Slurm QOS rules: which partitions are public or lab-owned, and which `--qos` each job is submitted with. |

`form.yml.erb` and `submit.yml.erb` look for each file in the site-wide partials directory first, and fall back to the copy in this app's directory if it is not there:

```
/etc/ood/config/apps/dashboard/batch_connect/partials/
```

Choose one of the following:

**Option A: Use the bundled copies (simplest).** Do nothing. The app uses `partition_qos.rb` and `resource_discovery.erb` from its own directory. Edit them in place for your site (see below). Note that your edits will need to be carried forward when you pull new versions of the app.

**Option B: Install them site-wide (recommended if you run several apps that use them).** Copy them into the OOD partials directory so that every app shares one copy, and your site's edits live outside the app's git checkout:

```bash
sudo mkdir -p /etc/ood/config/apps/dashboard/batch_connect/partials
sudo cp partition_qos.rb resource_discovery.erb /etc/ood/config/apps/dashboard/batch_connect/partials/
```

When a file exists in `/etc/ood/...`, the bundled copy of that file is ignored. Each file is checked separately, so you can install one site-wide and use the bundled copy of the other.

#### Site-specific rules in `partition_qos.rb`

**The bundled `partition_qos.rb` contains Tufts' partition and QOS rules. You will almost certainly need to edit it for your cluster.** Submitting with a QOS that does not exist on your cluster will cause Slurm to reject the job. The values to review are:

| Method | Tufts value | Meaning |
|--------|-------------|---------|
| `public_partitions` | `batch gpu preempt blackwell` | Shared partitions. **Every other partition a user can see is treated as a lab (owned) partition.** |
| `fixed_qos` | `preempt => preempt` | Partitions that always submit with a specific QOS. |
| `lab_qos` | `normal-contrib` | QOS used for every lab partition. Return `nil` to submit without `--qos`. |
| `no_interactive_partitions` | `preempt blackwell` | Public partitions where "Request priority start" (`--qos=interactive`) is not allowed. |

The resulting submit rules at Tufts are:

- `preempt` → `--qos=preempt`
- lab partitions → `--qos=normal-contrib`
- `blackwell` → no `--qos`
- `batch`, `gpu` → `--qos=interactive` if "Request priority start" is checked, otherwise no `--qos`

If your site does not use QOS at all, make `fixed_qos` return `{}`, `lab_qos` return `nil`, and list all of your partitions in `public_partitions` and `no_interactive_partitions`; no `--qos` will then be added to jobs.

`resource_discovery.erb` also has two Tufts-specific defaults near the top, `@always_shown_partitions` and `@mixed_use_partitions` (both `%w[preempt]`), which control which partitions are always listed and which offer a "None (CPU only)" GPU choice. Edit them there, or set them in `form.yml.erb` before the partial is loaded.

#### What `form.js` does

`form.js` runs in the browser on the app's launch form. It is a generic companion to `resource_discovery.erb`: it reads the Slurm data that the partial embeds in the page and keeps the form fields consistent as the user changes them. It does not normally need site edits.

**Partition and GPU-aware fields.** On page load, and whenever the partition or GPU type changes:

| Function | What it does |
|---|---|
| `repopulateGpuTypesForPartition` | Rebuilds the GPU type list to show only the GPUs in the selected partition. On partitions with no GPUs it hides the GPU field and submits a blank value. |
| `updateGpuAvailabilityWarning` | Shows a dismissible warning if the chosen GPU type has no free nodes right now. |
| `updateNumGpusForPartition` | Sets the limit on a GPU count field, or hides it for CPU-only choices. This app has no GPU count field, so it does nothing here. |
| `updateCoresForPartition` | Sets the maximum cores for the partition and GPU, lowers the current value if it is over, and updates the help text. |
| `updateMemoryForPartition` | Does the same for memory (MB converted to GB and rounded down, so it never offers more than a node has). |
| `updateHoursForPartition` | Does the same for hours, using the partition's time limit. |


### 4. Verify

<!-- Batch Connect: -->
No OOD restart is needed (Batch Connect apps are detected automatically). Visit your OOD dashboard and look for **[App Name]** under **Interactive Apps > [Category]**.

## Troubleshooting

Most errors will be clear if you review the output.err and output.log files.  Typical issues are the input file or output folder paths being wrong, or not being able to load or find the Blender software.  The output.log file includes debugging information such as the nodes allocated, GPU info, which nodes are rendering which frames.

### Tasks or Job ends abruptly, Out of Memory OOM

The most common failure end users will see is that their Open On Demand app will end with "Killed" messages in the log files.  If running multiple tasks they will be killed individually, but the job will end when they are all killed.  Each frame in a Blender file can take a different amount of memory, if the Blender app uses more than was allocated in Slurm, Slurm will kill the task.  The form will monitor for these errors and warn the user if it sees "Killed" log messages.  It also displays the "Peak memory per frame" it has seen so far to assist with future job specification.

### Warning: File written by newer Blender binary (###.##), expect loss of data!

This is a mismatch between the version of the Blender software running on the cluster, and the version that created the Blender input file you are using.  Results will be mixed, but it is best to update the Blender software to be compatible.

### Failure when restarting a render into the same output folder

The app prevents multiple jobs from rendering into the same output folder at the same time by using a .lock file.  In hard crash situations this .lock file may remain after the job ends.  It is safe to remove if you have no running jobs and get this error.  For reference the contents of the .lock is the Job ID of the slurm job that created it, so you can use squeue to confirm the job is no longer running before deletion.

```
Error: /cluster/path/output/folder/.lock exists, exiting.  It is only safe to run 1 copy of this per output folder at a time.
If no other render job is writing to this folder, delete the .lock file and resubmit.
```

## Contributing

Contributions are welcome. To contribute:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/my-improvement`)
3. Submit a pull request with a description of your changes

For bugs or feature requests, [open an issue](https://github.com/TuftsRT/tufts-ood-blender-renderer/issues).

This app is part of the [OOD Appverse](https://ondemand.connectci.org/affinity-groups/ood-appverse). Join the [Appverse Affinity Group](https://ondemand.connectci.org/affinity-groups/ood-appverse) to connect with other contributors.

## License

[MIT License](LICENSE)
