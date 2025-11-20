### A linux vxlan containerlab example

```
 PC1 --- R1 --- R2 --- R3 --- PC2
           \     |     /
            \----|----/
             Underlay
```

Requires docker and containerlab.

Deploy lab

`containerlab deploy -t clab-vxlan.yml`

Open shell on PC1

`sudo docker exec -it clab-vxlan-lab-pc1 sh`

Teardown

`containerlab destroy -t clab-vxlan.yml`
