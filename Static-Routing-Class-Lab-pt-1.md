Brief Overview of Lab
-

In this lab, we were tasked with find out some limitations of routers that are not directly connected by configuring simple static routes. 


Static Route Reference:
- 

- Enter config mode:

    - You must go to config mode if you want to start static routing. 
      
      In order to do this, you must type in the CLI: 
    
    ```enable``` then  ```config t```

- For this specific router (R1), we want to enter the addresses in the CLI:
    ```ip route 192.168.30.0 255.255.255.0 10.10.20.2```

    and

    ```ip route 192.168.10.0 255.255.255.0 10.10.10.2```

- This provides routes to Network 3 and Network 1 respectively

- For R2's CLI, enter:
   
    ```ip route 192.168.10.0 255.255.255.0 10.10.20.1```
   
    and
    
    ```ip route 10.10.10.0 255.255.255.0 10.10.20.1```

    and 
  
    ```ip route 192.168.20.0 255.255.255.0 10.10.20.1```

- For R3's CLI, enter:

    ```ip route 10.10.20.0 255.255.255.0 10.10.10.1```

    and

    ```ip route 192.168.20.0 255.255.255.0 10.10.10.1```


Finding the Static and Direct Connections:
- 

-Type ```exit``` in the CLI to get out of config mode, then type ```show ip route``` to figure out all of the connections the in each router. 