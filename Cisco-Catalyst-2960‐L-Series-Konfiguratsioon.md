### 1. Switch konfiguratsioon

Switchile konfigureerisin nii, et...

1. lisasin VLAN 1 IP addressi 192.168.1.3, mis on kasutatud üldiseks halduseks ja tegin VLAN 124, mis on kasutatud proxmox'i laborite jaoks

2.1 Switchil portid 1-22 kasutasin käsku `switchport mode access` mis sunnib Cisco Switchi porti käsitsi töötama juurdepääsupordina ja keelab püsivalt dünaamilise _trunk_'i läbirääkimised (DTP). 

2.2 Portide 1-18 kasutasin ka käsku `switchport access VLAN 1`, et need seadmed mis on ühendatud portidesse 1-18 oleksid eraldatud teistes seadmetest mis on teises VLAN-is. 

2.3 Portide 19-22 kasutasin käsku 'switchport access VLAN 124' et need seadmed mis on ühendatud portidesse 19-22 oleksid eraldatud teistes seadmetest mis on teises VLAN-is. 

3. Pordid 23-24 kasutasin käsku `switchport mode trunk` mis konfigureerib switchi liidese, mis toimib trunk pordina, võimaldades neil vedada liiklust mitme VLAN-i (virtuaalse lokaalvõrgu) jaoks ühe füüsilise lingi kaudu ja siis kasutasin `Switchport trunk allowed 1,124` see käsk piirab või kohandab, milliseid VLAN-e saab saata ja vastu võtta liiklust trunk ühenduse kaudu.

4. Panin switchile peale 15 kohalise parooli 

### 2. Switch konfiguratsioon

1. lisasin VLAN 80 et kasutada porte 1-10 avaliku IP jaoks

2.1 Switchil portid 1-10 kasutasin käsku `switchport mode access` mis sunnib Cisco Switchi porti käsitsi töötama juurdepääsupordina ja keelab püsivalt dünaamilise _trunk_'i läbirääkimised (DTP).

2.2 Portide 1-10 kasutasin ka käsku `switchport access VLAN 80`, et need seadmed mis on ühendatud portidesse 1-10 oleksid eraldatud teistes seadmetest mis on teises VLAN-is.

3. Pordid 23-24 kasutasin käsku `switchport mode trunk` mis konfigureerib switchi liidese, mis toimib trunk pordina, võimaldades neil vedada liiklust mitme VLAN-i (virtuaalse lokaalvõrgu) jaoks ühe füüsilise lingi kaudu ja siis kasutasin `Switchport trunk allowed 1` see käsk piirab või kohandab, milliseid VLAN-e saab saata ja vastu võtta liiklust trunk ühenduse kaudu.
