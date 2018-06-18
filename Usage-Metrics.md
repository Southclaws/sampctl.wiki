sampctl routinely collects anonymous usage metrics to help direct development focus. The information collected does not include:

- Scripts
- File names
- Username
- Computer information
- `build` names
- `runtime` names

Information does include:

- The name of the command used
- Some flags (not including those that contain information, such as `--buildFile`)
- A unique identifier

You may opt out of metrics tracking by setting `metrics` to `false` in `~/.samp/config.json`.