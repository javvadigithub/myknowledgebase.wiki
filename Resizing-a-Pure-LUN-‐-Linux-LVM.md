# Resizing a Pure LUN - Linux LVM

1. Resize the LUN on the storage array (Pure in this case).  Bedrock should do this.
2. Rescan your block devices on the Linux host:

    ```
    for object in /sys/block/*/device/rescan; do echo 1 > $object; done
    ```
3. Resize the matching multipath map

    ```
    [root@prod-artifactory-01 ( ) ~]# multipathd -k
    multipathd> show maps
    name                              sysfs uuid                             
    3624a93704ccc877b3751412e00029c9a dm-4  3624a93704ccc877b3751412e00029c9a
    multipathd> resize map 3624a93704ccc877b3751412e00029c9a
    ok
    multipathd> quit
    [root@prod-artifactory-01 ( ) ~]# multipath -l
    3624a93704ccc877b3751412e00029c9a dm-4 PURE    ,FlashArray      
    size=2.0T features='0' hwhandler='0' wp=rw
    `-+- policy='queue-length 0' prio=0 status=active
      |- 14:0:0:1 sdc 8:32 active undef running
      |- 16:0:0:1 sdd 8:48 active undef running
      |- 13:0:0:1 sdb 8:16 active undef running
      `- 15:0:0:1 sde 8:64 active undef running
    ```


4. Resize your PV

    ```
    pvresize /dev/mapper/3624a93704ccc877b3751412e00029c9a
    ```


5. Verify the PV was resized

    ```
    [root@prod-artifactory-01 ( ) ~]# pvs
      PV                                            VG            Fmt  Attr PSize  PFree  
      /dev/mapper/3624a93704ccc877b3751412e00029c9a vgartifactory lvm2 a--  <2.00t 512.00g
    ```


6. Verify available space in the VG

    ```
    [root@prod-artifactory-01 ( ) ~]# vgs
      VG            #PV #LV #SN Attr   VSize  VFree  
      os              1   4   0 wz--n- 39.53g  25.50g
      vgartifactory   1   1   0 wz--n- <2.00t 512.00g
    ```


7. Extend your Logical Volume

    ```
    lvextend -l +100%FREE /dev/vgartifactory/lvartifactory
    ```


8. Resize your FileSystem

    ```
    resize2fs /dev/mapper/vgartifactory-lvartifactory


<!-- Docs to Markdown version 1.0β17 -->

