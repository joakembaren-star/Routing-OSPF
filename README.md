# Routing-OSPF
router 1 
Router1> enable
Router1# configure terminal
Router1(config)# router ospf 1
Router1(config-router)# network 192.168.1.0 0.0.0.255 area 0
Router1(config-router)# network 10.10.10.0 0.0.0.3 area 0
Router1(config-router)# exit

router 2 
Router2> enable
Router2# configure terminal
Router2(config)# router ospf 1
Router2(config-router)# network 192.168.2.0 0.0.0.255 area 0
Router2(config-router)# network 10.10.10.0 0.0.0.3 area 0
Router2(config-router)# exit
