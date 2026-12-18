# Images & volumes

Work with Glance images and Cinder block storage: upload images, create and
attach volumes, and take snapshots.

## Images

### List images

```bash
openstack image list
```

### Show the details of an image

```bash
openstack image show <image>
```

### Upload an image from a file

```bash
openstack image create <image> --disk-format qcow2 --container-format bare --file <file.qcow2>
```

### ⚠ Delete an image

```bash
openstack image delete <image>
```

!!! warning "Destructive"
    The image leaves the Glance catalog. Instances already booted from it keep
    running, but no new instance or volume can be created from it.

## Volumes

### Create a volume from an image

```bash
openstack volume create <volume> --image <image>
```

### List volumes

```bash
openstack volume list
```

### Create an empty volume

```bash
openstack volume create <volume> --size <size>
```

The size is in gibibytes.

### Attach a volume to a server

```bash
openstack server add volume <server> <volume>
```

### Detach a volume from a server

```bash
openstack server remove volume <server> <volume>
```

### Snapshot a volume

```bash
openstack volume snapshot create <snapshot> --volume <volume>
```

### ⚠ Delete a volume

```bash
openstack volume delete <volume>
```

!!! warning "Destructive"
    Every byte on the volume is destroyed and cannot be recovered.