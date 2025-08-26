# SDU SE DECO LAB

## Network Diagram

```mermaid
architecture-beta
    group default(cloud)[default]
    group managed(internet)[managed]
    group trusted(internet)[trusted]
    group untrusted(internet)[untrusted]
    
    group projectx(internet)[Project X]
    group projecty(internet)[Project Y]
    group projectz(internet)[Project Z]

    service gateway(internet)[UDM PRO] in default
    service agg(internet)[Agg Switch] in managed
    service switch(internet)[48 Switch] in managed
    service flex(internet)[Flex Switch] in managed
    service y7pro(internet)[U7 Pro] in managed


    service sdu_pc_01(server)[sdu_pc_01] in trusted
    service sdu_pc_02(server)[sdu_pc_02] in trusted
    service sdu_pc_03(server)[sdu_pc_03] in trusted



    

```

## Wired Network

```mermaid
architecture-beta
    group network(cloud)[Network]
    group nucs(server)[Compute Mid]
    group rpi(server)[Compute Small]
    group compute(server)[Compute Big]
    group gpunodes(server)[GPU nodes]
    group storagenode(server)[Storage node]

    service gateway(internet)[UDM PRO] in network
    service agg(internet)[Agg Switch] in network
    service switch(internet)[48 Switch] in network
    service flex(internet)[Flex Switch] in network



    
    service asus_p53_01(server)[asus_p53_01] in nucs
    service asus_p53_02(server)[asus_p53_02] in nucs
    service asus_p53_03(server)[asus_p53_03] in nucs
    service asus_p53_04(server)[asus_p53_04] in nucs
    service asus_p53_05(server)[asus_p53_05] in nucs
    service asus_p53_06(server)[asus_p53_06] in nucs



    service rpi_01(server)[rpi_01] in rpi
    service rpi_02(server)[rpi_02] in rpi
    service rpi_03(server)[rpi_03] in rpi
    service rpi_04(server)[rpi_04] in rpi
    service rpi_05(server)[rpi_05] in rpi
    service rpi_06(server)[rpi_06] in rpi
    service rpi_07(server)[rpi_07] in rpi
    service rpi_08(server)[rpi_08] in rpi
    service rpi_09(server)[rpi_09] in rpi


    service build_gpu_01(server)[build_gpu_01] in gpunodes
    service build_gpu_02(server)[build_gpu_02] in gpunodes
    
    service build_storage_01(disk)[build_storage_01] in storagenode
    
    service build_compute_01(server)[build_compute_01] in compute
    service build_compute_02(server)[build_compute_02] in compute
    service build_compute_03(server)[build_compute_03] in compute
    
    gateway:R -- L:agg
    agg:R -- L:switch
    agg:T -- B:flex

    switch:B -- T:asus_p53_01
    switch:B -- T:asus_p53_02
    switch:B -- T:asus_p53_03
    switch:B -- T:asus_p53_04
    switch:B -- T:asus_p53_05
    switch:B -- T:asus_p53_06
    
    switch:B -- T:rpi_01
    switch:B -- T:rpi_02
    switch:B -- T:rpi_03
    switch:B -- T:rpi_04
    switch:B -- T:rpi_05
    switch:B -- T:rpi_06
    switch:B -- T:rpi_07
    switch:B -- T:rpi_08
    switch:B -- T:rpi_09

    agg:B -- T:build_gpu_01
    agg:B -- T:build_gpu_02
    
    agg:B -- T:build_storage_01

    agg:B -- T:build_compute_01
    agg:B -- T:build_compute_02
    agg:B -- T:build_compute_03


```
<!-- 

service bottom_gateway(internet)[WAN Gateway 2] in network
    junction junctionCenter
    junction junctionRight

    left_disk:R -- L:junctionCenter
    top_disk:B -- T:junctionCenter
    bottom_disk:T -- B:junctionCenter
    junctionCenter:R -- L:junctionRight
    top_gateway:B -- T:junctionRight
    bottom_gateway:T -- B:junctionRight -->