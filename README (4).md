# Cisco Packet Tracer network labs

Two networking exercises built in Cisco Packet Tracer while studying networking, both saved in one file: a four-router serial chain used to work with OSPF and floating static routes, and a six-router network with two LANs.

## Files

- `hybrid-network.pkt` - the Packet Tracer file with both exercises and the device configurations. Open it in Cisco Packet Tracer.
- `topology.png` - the full six-router network, with both LANs and the servers.
- `floating-static-route.png` - the four-router chain, with the path annotations and the floating static route.
- `ospf-routes.png` - the same chain, with the OSPF routes in place.

## Part 1: OSPF and floating static routes (four routers)

Four 1941 routers in a line, with a laptop at each end.

- r1 has 10.0.0.0/24 on GigabitEthernet0/0 (10.0.0.1), with a laptop at 10.0.0.2.
- r1 and r2 are joined by three parallel serial links: 11.0.0.0/24, 12.0.0.0/24 and 13.0.0.0/24. r1 is .1 and r2 is .2 on all three.
- r2 reaches r3 over 14.0.0.0/24 (14.0.0.1 and 14.0.0.2).
- r3 and r4 are joined by three parallel serial links: 15.0.0.0/24, 16.0.0.0/24 and 17.0.0.0/24, with r3 at .1 and r4 at .2.
- r4 has 18.0.0.0/24 on GigabitEthernet0/0 (18.0.0.1), with a laptop at 18.0.0.2.

The exercise is about choosing between the three parallel paths: the canvas labels them first, second and third path, and a floating static route is configured for the /24 networks.

## Part 2: six-router network with two LANs

Six routers chained r1 to r6, with a LAN at each end.

- r1 to r2 on 15.0.0.0/24, r2 to r3 on 12.0.0.0/24, r3 to r4 on 11.0.0.0/24, r4 to r5 on 13.0.0.0/24, r5 to r6 on 14.0.0.0/24.
- LAN on r1: 10.0.0.0/24 with three PCs (10.0.0.8, 10.0.0.9, 10.0.0.11) and a mail server at 10.0.0.10.
- LAN on r6: 192.168.1.0/24 with two PCs (192.168.1.2 and 192.168.1.3).
- The canvas labels this exercise "routing ospf", and a note on it lists a mail server and a web server at www.cisco.com.

## Routing tables

Captured `show ip route` output from the four routers in the serial chain. The saved copy of the output ends partway through each table.

### r1

```
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
* - candidate default, U - per-user static route, o - ODR
P - periodic downloaded static route
Gateway of last resort is not set
10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C 10.0.0.0/24 is directly connected, GigabitEthernet0/0
L 10.0.0.1/32 is directly connected, GigabitEthernet0/0
11.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C 11.0.0.0/24 is directly connected, Serial0/0/0
L 11.0.0.1/32 is directly connected, Serial0/0/0
12.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C 12.0.0.0/24 is directly connected, Serial0/1/0
L 12.0.0.1/32 is directly connected, Serial0/1/0
13.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C 13.0.0.0/24 is directly connected, Serial0/1/1
L 13.0.0.1/32 is directly connected, Serial0/1/1
```

### r2

```
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
* - candidate default, U - per-user static route, o - ODR
P - periodic downloaded static route
Gateway of last resort is not set
10.0.0.0/24 is subnetted, 1 subnets
S 10.0.0.0/24 [5/0] via 12.0.0.1
11.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C 11.0.0.0/24 is directly connected, Serial0/0/0
L 11.0.0.2/32 is directly connected, Serial0/0/0
12.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C 12.0.0.0/24 is directly connected, Serial0/1/0
L 12.0.0.2/32 is directly connected, Serial0/1/0
13.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C 13.0.0.0/24 is directly connected, Serial0/1/1
L 13.0.0.2/32 is directly connected, Serial0/1/1
14.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
```

### r3

```
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
* - candidate default, U - per-user static route, o - ODR
P - periodic downloaded static route
Gateway of last resort is not set
10.0.0.0/24 is subnetted, 1 subnets
S 10.0.0.0/24 [1/0] via 14.0.0.1
11.0.0.0/24 is subnetted, 1 subnets
S 11.0.0.0/24 [1/0] via 14.0.0.1
12.0.0.0/24 is subnetted, 1 subnets
S 12.0.0.0/24 [1/0] via 14.0.0.1
13.0.0.0/24 is subnetted, 1 subnets
S 13.0.0.0/24 [1/0] via 14.0.0.1
14.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C 14.0.0.0/24 is directly connected, Serial0/0/1
L 14.0.0.2/32 is directly connected, Serial0/0/1
15.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
```

### r4

```
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
* - candidate default, U - per-user static route, o - ODR
P - periodic downloaded static route
Gateway of last resort is not set
10.0.0.0/24 is subnetted, 1 subnets
S 10.0.0.0/24 [1/0] via 15.0.0.1
11.0.0.0/24 is subnetted, 1 subnets
S 11.0.0.0/24 [1/0] via 15.0.0.1
12.0.0.0/24 is subnetted, 1 subnets
S 12.0.0.0/24 [1/0] via 15.0.0.1
13.0.0.0/24 is subnetted, 1 subnets
S 13.0.0.0/24 [1/0] via 15.0.0.1
15.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C 15.0.0.0/24 is directly connected, Serial0/0/0
L 15.0.0.2/32 is directly connected, Serial0/0/0
16.0.0.0/8 is variably subnetted, 2 subnets, 2 masks

```

