### 1. Run SSH server
Run a job with ssh server following [this tutorial](https://github.com/rebryk/neurox/wiki/Attach-to-job-using-SSH).

### 2. Enable port forwarding
```
$ neuro model debug --localport 1489 <JOB_ID>
```
In this example, the remote port will be on `localhost:1489`.

### 3. Install PyCharm Professional
[Download](https://www.jetbrains.com/pycharm/download/) and install PyCharm Professional to be able to debug on the platform using a remote interpreter.

### 4. Setup deployment
Create your PyCharm project and open **"Tools > Deployment > Configuration..."**:
![Image 1](https://habrastorage.org/webt/od/de/av/oddeavwxyb7jj5jhnmhlwrb-d8c.png)

Add new `SFTP` server:
![Image 2](https://habrastorage.org/webt/ri/mz/-2/rimz-2ivhsrw1napuav2ntuo0lc.png)

Specify the server parameters. Note that we should you `1489` port in our example:
![Image 3](https://habrastorage.org/webt/ch/jd/zg/chjdzg6bu4ynji36krptecys9cu.png)

Use `ssh-add` command to add [SSH private keys](https://www.ssh.com/ssh/identity-key) into the SSH authentication agent:
```
$ ssh-add
```
```
Identity added: /Users/rebryk/.ssh/id_rsa
```

Click **"Test Connection"** to verify that everything works:
![Image 4](https://habrastorage.org/webt/-s/ql/lq/-sqllqzkrsqhef8vdnxv1uv9g_m.png)

Open **"Mappings"** tab. As soon as you save or create a file in your local path, it will be copied to the **“Deployment path”** on your remote server.:
![Image 5](https://habrastorage.org/webt/kw/0f/ak/kw0fak21tjazf_qf0dcj41cbo4c.png)

Now we are finished with the preferences, click on **“OK”**, and then click **“Tools > Deployment > Automatic Upload”** and confirm that it is checked:
![Image 6](https://habrastorage.org/webt/ou/kj/p0/oukjp00u2s0ohg4zu7huc7biobi.png)

### 5. Setup Python interpreter
Open **"PyCharm > Preferences... > Project Interpreter"** and add a new SSH interpreter. 
Select `Move this server to IDE settings` option:
![Image 7](https://habrastorage.org/webt/na/wy/md/nawymdgofnpvd3on7pjjchsx99u.png)
![Image 8](https://habrastorage.org/webt/mc/og/xn/mcogxnnxxr2tptwikpltftd36f0.png)

Click **"Next"** and specify the path to the Python interpreter on the remote host and click **"Finish"**:
![Image 9](https://habrastorage.org/webt/db/ei/ym/dbeiymdcnkc_0or-twjny-jot_q.png)