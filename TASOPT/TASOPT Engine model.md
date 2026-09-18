

Below is the engine-specific sequence exactly in the order TASOPT executes it in *_size_aircraft!()*. 

## Step 1: Unpack the engine and engine-state arrays

```
parg, parm, para, pare, options, fuse, fuse_tank,
wing, htail, vtail, engine, landing_gear = unpack_ac(ac, imission)
```


At this point TASOPT gets access to 

```engine  → engine model / engine structs
pare    → engine thermodynamic and operating-point data
parg    → global engine quantities such as engine count, fan diameter, engine weight
```

A detailed explanation of ``pare`` is found in [[Engine parameters]]

## Step 2: Initialize engine-related temporary arrays

```time_propsys = 0.0
inite1 = 0

ichoke5 = zeros(iptotal)
ichoke7 = zeros(iptotal)

Tmrow = zeros(ncrowx)
epsrow = zeros(ncrowx)
epsrow_Tt3 = zeros(ncrowx)
epsrow_Tt4 = zeros(ncrowx)
epsrow_Trr = zeros(ncrowx)
```

These provide temporary storage for things such as choking flags and turbine cooling quantities

## Step 3: Extract basic engine parameters

```
neng = parg[igneng]
yeng = parg[igyeng]
HTRf = parg[igHTRf]
rSnace = parg[igrSnace]
```

Most importantly: $$ N_{eng} = neng$$
ad $$y_{eng} = yeng$$

These alter affect per-engine thrust, engine weight per wing, and OEI vertical-tail sizing. 

## Step 4: Set cryogenic-fuel properties in the engine array, if fuel is used

For non-wing fuel 

```
fuel_mix = SaturatedMixture(...)
Tfuel = fuel_mix.liquid.T
ρliq = fuel_mix.liquid.ρ
ρgas = fuel_mix.gas.ρ
hvap = fuel_mix.hvap
```


Then:

```
pare[ieTft, :] .= Tfuel
pare[ieTfuel, :] .= Tfuel
```

So the engine state energy array gets the fuel temperature before engine calculation begin. 

## Step 5: Reset all heat-exchanger states

```resetHXs(pare)
```

This occurs before the initial engine guesses and before the main weight iteration. 

##  Step 6: Create the initial engine-weight guess





