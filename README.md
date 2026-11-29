# Networking
<img width="900" height="500" alt="Screenshot 2026-11-29 172320" src="https://github.com/user-attachments/assets/515292b9-0efd-44d2-abbd-202dc4b10e05" />
# ROUTER 1 CONFIGURATION
R1#
!
hostname R1
!
spanning-tree mode pvst
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
!
interface GigabitEthernet0/0
 no ip address
 duplex auto
 speed auto
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.1 255.255.255.0
!
interface Serial0/3/0
 ip address 10.10.0.2 255.255.255.252
 clock rate 2000000
!
interface Serial0/3/1
 ip address 10.10.4.1 255.255.255.252
 ip ospf 1 area 0
 clock rate 2000000
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 network 10.10.4.0 0.0.0.3 area 0
 network 10.10.0.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 network 11.11.11.11 0.0.0.0 area 0
 network 0.0.0.0 255.255.255.255 area 0
!
end

R1#  

