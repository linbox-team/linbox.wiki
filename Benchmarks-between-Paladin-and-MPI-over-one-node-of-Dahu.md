
## 500 x 500 over 32 cores for 100 bits


### Sequential

UserTime: 69.392 RealTime: 69.5579 Bitsize: 51480.7 -i 3 -q -1 -n 500 -b 100 -s 1562679163 -d "Sequential"

### MPI

UserTime: 12.624 RealTime: 13.0545 Bitsize: 51477.8 -i 3 -q -1 -n 500 -b 100 -s 1562678836 -d "Distributed"


### MPI+Paladin

UserTime: 8.688 RealTime: 6.21385 Bitsize: 51479.3 -i 1 -q -1 -n 500 -b 100 -s 1562680654 -d "Combined" <br/>
UserTime: 7.232 RealTime: 6.29603 Bitsize: 51479.3 -i 1 -q -1 -n 500 -b 100 -s 1562680654 -d "Combined" <br/>
UserTime: 9.196 RealTime: 6.40234 Bitsize: 51479.3 -i 1 -q -1 -n 500 -b 100 -s 1562680654 -d "Combined" <br/>


### Paladin

UserTime: 278.3 RealTime: 44.9286 Bitsize: 51479.3 -i 3 -q -1 -n 500 -b 100 -s 1562678965 -d "Paladin"