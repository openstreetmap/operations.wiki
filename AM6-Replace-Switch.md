# AM6 switching of the switches playbook

## Hardware checklist

- Two micro USB cables for the serial consoles, and maybe USB-C to USB dongle
- Rack mount ears
- Four power cables
- Two cross-connect cables (Juniper QFX-QSFP-DAC-1M)
- Two uplink fiber cables
- One ethernet cable, preferably a colour we don't use elsewhere, for the temporary cross-connect
- Two juniper switches :)

## In London

1. Download the running config from the Dublin Junipers and the Amsterdam Ciscos.
2. Adapt the configs of the Dublin Junipers for Amsterdam.
   - Different IP addresses
   - In Amsterdam we only do switching, whereas in Dublin we do routing.
4. Upload the adapted configs to the new Junipers
5. Update the firmware on the new Junipers
6. Check if Cisco port 24 is empty like shown on pictures. On Cisco SW1 and SW2, configure port 24 as a trunk port with all VLANs on it. Configure Junipers the same way.
7. Check if Cisco port 48 is empty like shown on pictures. Configure it as an access port for the public VLAN (no trunking). Configure Junipers the same way.
8. Add website banner announcing the intervention.
9. Post tweet announcing the intervention.

## In Amsterdam: prep

* If it fails: dismount Junipers and pack them up again. Remount and reconnect RPS2300 if necessary.

5. Creating space
    * Update wiki
    * Unplug the RPS2300 (26) and unrack it. Keep the power cables for the Juniper SW2. Remove the special Cisco power cables.
8. Racking the Junipers 
    * SW2 goes to 26 (bottom, where the RPS was)
    * SW1 goes to 27 (top)
9. Connecting Juniper power
    * Invert cables between switches (AB-BA, which you now have stuck in your head):
        * SW1 PSU 1 goes to A5
        * SW1 PSU 2 goes to B5
        * SW2 PSU 1 goes to B6
        * SW2 PSU 2 goes to A6
10. Connect spare Juniper optical SW2 [TODO Port like SW1 upstream] Optical to PP:1625:1131589 port 2

12. Update the wiki again
13. Connect two Juniper serial cables, connect to the console from laptop
    * Check serial console 
14. Connecting Juniper direct connect
    * Check chassis status in console
15. Connect a laptop ethernet to a public vlan access port on Cisco SW1
16. Configure the laptop ethernet with manual IP [TBD]
17. From the laptop, `ping -A 8.8.8.8` - will beep if no response. If you're paranoid, you can use `ping -a` which beeps unless no response is received. !!!Keep ping running!!!
18. Remove the trunk on port 24 on the Junipers

## In Amsterdam: danger zone

16. Post tweet announcing the beginning of the intervention.
13. Connect trunk port configured in London (port 24?) with the same number spare trunk port on Juniper SW1.
    * If ping stops working, disconnect that trunk port again 
15. Connect the laptop ethernet that was connected to the Cisco to a public vlan access port on Juniper SW2. `ping` will beep, then stop beeping when ping response is received again.
    * If ping never comes back, investigate.
17. Switch optical that goes to patch panel from Cisco SW1 to Juniper SW1 [10G port like in Dublin]
    * If ping never comes back, switch optical back, and investigate.
17. One by one, move the OOB ports over from the Ciscos to the Junipers:
    - Ping all IPs before
    - Ping all IPs after 
19. One by one, move the servers over from the Ciscos to the Junipers:
    - Test ping before:
        - with both cables
        - with cable 1
        - with cable 2
    - Configure server for LACP
    - Move cables over
    - Test ping:
        - with both cables
        - with cable 1
        - with cable 2
        - OOB
20. Check monitoring for anything flashing red or any graphs unusually low
21. Ask Tom for a second pair of eyes to check.
22. Ping every server
    - Public IP
    - Internal IP
    - OOB
23. By that point, the only connections on the Ciscos should be the power, cross-connect and console, and all services should be online through the Junipers

## Amsterdam: cleanup

26. Stop `ping -A`
24. Move the Juniper serial cables where we want them (OOB Raspberry?)
25. Unrack and remove power, cross-connect and console cables:
    - Cisco switches (25 and 24)
26. Take pictures of Juniper SW1 and SW2
25. Update wiki. Include pictures.
28. Post tweet celebrating the end of the maintenance.
29. Pack up the old Cisco gear
30. Beer