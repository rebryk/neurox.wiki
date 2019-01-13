### 1. Install Neuromation CLI
First of all, you need to install Neuromation CLI:
```shell
$ pip3 install --upgrade neuromation==0.1.6 -i https://user_ro:k3f4f26bakm9x28r2444bqxv6@devpi.dev.neuromation.io/testuser/dev
```

Run `neuro` to verify that it works. Expected output:
```
    ◣
    ▇ ◣
    ▇ ◥ ◣
  ◣ ◥   ▇
  ▇ ◣   ▇
  ▇ ◥ ◣ ▇
  ▇   ◥ ▇    Neuromation Platform
  ▇   ◣ ◥
  ◥ ◣ ▇      Deep network training,
    ◥ ▇      inference and datasets
      ◥
Usage:
  neuro [options] COMMAND

Options:
  -u, --url URL         Override API URL [default: https://platform.staging.neuromation.io/api/v1]
  -t, --token TOKEN     API authentication token (not implemented)
  --verbose             Enable verbose logging
  -v, --version         Print version and exit

Commands:
  model                 Model training, testing and inference
  job                   Manage existing jobs
  store                 Storage operations
  image                 Docker container image operations
  config                Configure API connection settings
  completion            Generate code to enable completion
  share                 Resource sharing management
  help                  Get help on a command
```

### 2. Specify Neuromation API URL
```
$ neuro config url https://platform.staging.neuromation.io/api/v1
```

### 3. Specify Neuromation API token
```shell
$ neuro config auth <TOKEN>
```

### 4. Specify path to RSA private key
```
$ neuro config id_rsa ~/.ssh/id_rsa
```