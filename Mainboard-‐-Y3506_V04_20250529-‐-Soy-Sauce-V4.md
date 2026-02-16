Notes from Rul

I can't remember too well, but I think most importantly, what I did was in the dtb:

comment this lines of UHS :
```
sd-uhs-sdr12;
sd-uhs-sdr25;
sd-uhs-sdr50;
sd-uhs-sdr104;
```

lower this frequency to avoid timeouts: 
```
max-frequency = <0x8f0d180>;
To
max-frequency = <0x2faf080>;
```

and force a more stable voltage for the card: 
```
regulator-min-microvolt = <0x1b7740>; (1.8V)
regulator-max-microvolt = <0x2dc6c0>;(3.0V)
```
to:
```
regulator-min-microvolt = <0x325aa0>; (3.3V)
regulator-max-microvolt = <0x325aa0>; (3.3V)
```