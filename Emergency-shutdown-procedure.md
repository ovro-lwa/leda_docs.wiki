In the event of a major storm or other emergency, all systems should be switched off. If there is time (and power), then the system should be shutdown gracefully:

1. ARX should set front end electronics power to OFF:
    ```
    cd ~/leda_server/control/arx_control
    ./arx_apply_config.py config/config_off
    ```

2. All servers are shutdown via IPMI:
    ```
    cd ~/leda_server/control/server_control
    ./ipmi_off.py -a         # switches off ledaovro1-11 only
    ./ipmi_off.py ledaovro12
    ./ipmi_off.py europa1
    ./ipmi_off.py europa2
    ./ipmi_off.py (ASTM machines)
    ```

3. Roaches should be shutdown:
    
    ```
    cd ~/leda_server/control/server_control
    ./shutdown_roaches.py
    ```

4. Shutdown the headnode `sudo shutdown now`

After this, it should be OK to switch off the breakers to completely power down the shelter.