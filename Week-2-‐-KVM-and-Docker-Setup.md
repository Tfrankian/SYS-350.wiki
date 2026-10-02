----------------------------------------------------------------
SECTION 1: CREATE AND DOCUMENT KVM VM
----------------------------------------------------------------

Download the Ubuntu Server 22.04 ISO
```bash
sudo wget -P /var/lib/libvirt/images/ https://releases.ubuntu.com/22.04/ubuntu-22.04.5-live-server-amd64.iso
```

Confirm the ISO downloaded (~2.0G)
```bash
sudo ls -lh /var/lib/libvirt/images/
```

Confirm the default network is active (provides virbr0)
```bash
sudo virsh net-list --all
```

Create the VM with virt-install
```bash
sudo virt-install \
  --name ubuntu-server \
  --ram 4096 \
  --vcpus 4 \
  --disk path=/var/lib/libvirt/images/ubuntu-server.qcow2,size=40,format=qcow2 \
  --cdrom /var/lib/libvirt/images/ubuntu-22.04.5-live-server-amd64.iso \
  --os-variant ubuntu22.04 \
  --network bridge=virbr0 \
  --graphics vnc,listen=127.0.0.1,port=-1 \
  --boot uefi
```

----------------------------------------------------------------
SECTION 2: KVM VM LIFECYCLE MANAGEMENT
----------------------------------------------------------------

Check state (should show "running")
```bash
sudo virsh list --all
```

Graceful shutdown (ACPI)
```bash
sudo virsh shutdown ubuntu-server
```

Verify state — rerun until it shows "shut off"
```bash
sudo virsh list --all
```

Start the VM
```bash
sudo virsh start ubuntu-server
```

Verify state (should show "running")
```bash
sudo virsh list --all
```

----------------------------------------------------------------
SECTION 3: KVM VM SNAPSHOTS AND RECOVERY
----------------------------------------------------------------

Shut down the VM before snapshotting
```bash
sudo virsh shutdown ubuntu-server
```

Confirm "shut off"
```bash
sudo virsh list --all
```

Create a named snapshot
```bash
sudo virsh snapshot-create-as --domain ubuntu-server --name "pre-change" --description "Clean state before test changes"
```

Verify the snapshot exists
```bash
sudo virsh snapshot-list ubuntu-server
```

Start the VM
```bash
sudo virsh start ubuntu-server
```

Inside the VM console, create a test file
```bash
echo "after snapshot" > ~/revert.txt
```

Inside the VM console, confirm the file exists
```bash
ls -l ~
```

Inside the VM console, shut down
```bash
sudo shutdown now
```

Back on the host, confirm "shut off"
```bash
sudo virsh list --all
```

Revert to the snapshot
```bash
sudo virsh snapshot-revert ubuntu-server --snapshotname "pre-change"
```

Start the VM
```bash
sudo virsh start ubuntu-server
```

Inside the VM console, confirm the file is gone (total 0 = restored)
```bash
ls -l ~
```

Delete the snapshot when finished
```bash
sudo virsh snapshot-delete ubuntu-server --snapshotname "pre-change"
```

Confirm the snapshot is gone
```bash
sudo virsh snapshot-list ubuntu-server
```

----------------------------------------------------------------
SECTION 4: CREATE AND RUN DOCKER CONTAINER
----------------------------------------------------------------

Install Docker
```bash
sudo apt install -y docker.io docker-compose-v2
```

Create the web root directory
```bash
sudo mkdir -p /data/nginx/html
```

Create a web page to serve through the volume
```bash
echo "<h1>Hello from Trevor's container</h1>" | sudo tee /data/nginx/html/index.html
```

Pull the nginx image
```bash
sudo docker pull nginx:latest
```

Run the container with port mapping (-p) and volume (-v)
```bash
sudo docker run -d --name web-server -p 8080:80 -v /data/nginx/html:/usr/share/nginx/html:ro nginx:latest
```

Verify it is running (STATUS "Up", PORTS 0.0.0.0:8080->80/tcp)
```bash
sudo docker ps
```

Confirm the page is served
```bash
curl http://localhost:8080
```

Stop the container
```bash
sudo docker stop web-server
```

Verify it stopped cleanly (Exited (0))
```bash
sudo docker ps -a
```

Start it again
```bash
sudo docker start web-server
```

Verify it is running (Up)
```bash
sudo docker ps
```

----------------------------------------------------------------
SECTION 5: DOCKER SNAPSHOT AND RECOVERY
----------------------------------------------------------------

Run a container
```bash
sudo docker run -d --name blehhh -p 8081:80 nginx:latest
```

Write data inside the container
```bash
sudo docker exec blehhh sh -c 'echo "<h1>idk what to write</h1>" > /usr/share/nginx/html/index.html'
```

Confirm the data is served
```bash
curl http://localhost:8081
```

Commit the container to a new image
```bash
sudo docker commit blehhh blehhh:v1
```

Verify the image exists
```bash
sudo docker images
```

Stop the original container
```bash
sudo docker stop blehhh
```

Remove the original container
```bash
sudo docker rm blehhh
```

Confirm it is gone
```bash
sudo docker ps -a
```

Recreate the container from the saved image
```bash
sudo docker run -d --name blehhh-restored -p 8081:80 blehhh:v1
```

Verify it is running
```bash
sudo docker ps
```

Confirm the data survived (same page as before)
```bash
curl http://localhost:8081
```