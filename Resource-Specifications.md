# Knowns
Assume, Weight=Mass (Acceleration due to Gravity is neglected)

## Length Of Hopper

 Length of hopper(l)=0.248m
 Breadth of hopper(b)=0.321m
 Height of hopper(h)=0.0005m

 Weight of Hopper
 Volume=l*b*h=0.000039m^3

 Weight=volume*density of steel
       =0.000039*7.9
       =0.0003081Kg

## Length Of Small Hopper

 Length of small hopper(l)=0.07m
 Breadth of small hopper(b)=0.014m
 Height of small hopper(h)=0.0023m

 Weight of Small Hopper
 Volume=l*b*h    
       =0.000022m^3

 Weight=volume*density of steel
       =0.00022*7.9
       =0.0001738Kg

## Length of Upper Pinion
 
 Length of upper pinion(l)=0.3m
 Breadth of upper pinion(b)=0.025m
 Height of upper pinion(h)=0.47m
 
 Weight of upper pinion
 Volume=l*b*h
       =0.000034m^3

 Weight=volume*density of steel
       =0.000034*7.9
       =0.0002686Kg

## Weight of Spur Gear

 Total Weight=Weight of hopper+weight of small hopper+weight of upper pinion+weight of scrap+weight of gear
             =0.000398+0.0001738+0.000268
             =0.3462Kg

 Total force on the motor
 Force=Coefficient of friction*mass*gravity
      =0.2*0.34*9.8
      =0.66Kg
      =0.66*9.8
      =6.4N

 Torque of the motor is
 Torque=force*displacement*factor of safety
       =6.4*0.015*1.5
       =0.144Nm
       =0.144/9.8*100
       =1.46Kg/cm

# Power Calculations

|*Sl.no|Component |Quantity |Current |Total current|
|----------|---------|--------|-------------|----|
|1.|Aurdino Mega 2560|1|400mA|0.4A|
|2.|300rpm DC Motor|1|300mA|0.36A|

Total Current=0.76A

Power=V*I
     =12V*0.76A
     =13.44W
            


# Embodied Energy Calculation:

|*Sl.NO|Consumables|Length(m)|Width(m)|Thickness(m)|Volume(m<sup>3</sup>)|Weight(kg)|Quantity|Total Volume(m<sup>3</sup>)|Total weight(kg)|Unit embodied energy MJ/m<sup>3</sup>|Unit embodied energy MJ/KG|Total embodied energy*|
|------|-----------|-------------|---------|----------|-----------|----------|-----------|-----------|-----------|-----------|----------|---------|
|1.|Acrylic sheet|0.35|0.20|0.10|0.007|0.47|2|0.014|0.94|-|117|109.98|
|2.|Foam Sheet|0.35|0.20|0.10|0.007|0.434|6|0.0042|2.604|-|85.5|222.642|
|3.|L-Clamp|-|-|-|-|0.025|1|-|0.025|-|153|3.825|
|4.|Hopper|0.248|0.321|0.0005|0.000039|0.000308|1|0.000039|1.5|-|8.9|13.35|
|5.|Small Hopper|0.07|0.14|0.0023|0.000022|0.0001738|1|0.000022|0.75|-|8.9|6.675|
|6.|Upper Pinion|0.3|0.025|0.0047|0.000035|0.0002686|1|0.000035|0.295|-|8.9|2.6255|
|7.|Spur Gear|-|-|Teeth 36|-|0.2955|1|-|0.295|-|8.9|2.625|
|Total||||||||||||361.3625




