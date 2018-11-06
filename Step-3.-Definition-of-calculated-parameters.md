The calculation of lcoe requires the calculation of the total investment cost that grid extension to a particular settlement implies. This consequently depends on the type and length of transmission and distribution lines required to cover the demand in each location. Below follows a brief description of the key parameters used for the sizing of the grid network.

**average_load:** Total consumption in a settlement divided by hours in a year (kW)

<a href="http://www.codecogs.com/eqnedit.php?latex=AverageLoad&space;=&space;\frac{people&space;*&space;AccessTarget&plus;&space;ProductiveDemand}{8760}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?AverageLoad&space;=&space;\frac{people&space;*&space;AccessTarget&plus;&space;ProductiveDemand}{8760}" title="AverageLoad = \frac{people * AccessTarget+ ProductiveDemand}{8760}" /></a>
-------------------------------------------------------------------------------------------------------------------------
**peak_load:** Total consumption in the settlement divided by the base to peak load ratio (kW)

<a href="http://www.codecogs.com/eqnedit.php?latex=PeakLoad&space;=&space;\frac{AvergeLoad}{BaseToPeakLoad}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?PeakLoad&space;=&space;\frac{AvergeLoad}{BaseToPeakLoad}" title="PeakLoad = \frac{AvergeLoad}{BaseToPeakLoad}" /></a>
-------------------------------------------------------------------------------------------------------------------------
**no_of_service_transf:** The number of service required in order to cover electricity demand in each settlement. 

<a href="http://www.codecogs.com/eqnedit.php?latex=NoOfServiceTransf&space;=&space;\left&space;\lceil&space;max\left&space;\{&space;\frac{Smax}{TransformerType},\frac{TotalNodes}{MaxNodesPerTransformer},\frac{ClusterArea}{MaxTranformerArea}&space;\right&space;\}&space;\right&space;\rceil" target="_blank"><img src="http://latex.codecogs.com/gif.latex?NoOfServiceTransf&space;=&space;\left&space;\lceil&space;max\left&space;\{&space;\frac{Smax}{TransformerType},\frac{TotalNodes}{MaxNodesPerTransformer},\frac{ClusterArea}{MaxTranformerArea}&space;\right&space;\}&space;\right&space;\rceil" title="NoOfServiceTransf = \left \lceil max\left \{ \frac{Smax}{TransformerType},\frac{TotalNodes}{MaxNodesPerTransformer},\frac{ClusterArea}{MaxTranformerArea} \right \} \right \rceil" /></a>

where:

<a href="http://www.codecogs.com/eqnedit.php?latex=Smax&space;=&space;\frac{PeakLoad}{PowerFactor}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?Smax&space;=&space;\frac{PeakLoad}{PowerFactor}" title="Smax = \frac{PeakLoad}{PowerFactor}" /></a>

<a href="http://www.codecogs.com/eqnedit.php?latex=MaxTranformerArea&space;=&space;\pi&space;*&space;LVLineMaxLength^{2}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?MaxTranformerArea&space;=&space;\pi&space;*&space;LVLineMaxLength^{2}" title="MaxTranformerArea = \pi * LVLineMaxLength^{2}" /></a>
-------------------------------------------------------------------------------------------------------------------------
**LV_km:** Kilometers of LV network needed to cover peak load; depends on the unit length described above

<a href="http://www.codecogs.com/eqnedit.php?latex=LVkm&space;=&space;clusterLVLinesLength&space;&plus;&space;TransformerLVLinesLength" target="_blank"><img src="http://latex.codecogs.com/gif.latex?LVkm&space;=&space;clusterLVLinesLength&space;&plus;&space;TransformerLVLinesLength" title="LVkm = clusterLVLinesLength + TransformerLVLinesLength" /></a>

where:

<a href="http://www.codecogs.com/eqnedit.php?latex=clusterLVLinesLength&space;=&space;\frac{2}{3}&space;*&space;clusterRadius&space;*&space;NoOfServiceTransf" target="_blank"><img src="http://latex.codecogs.com/gif.latex?clusterLVLinesLength&space;=&space;\frac{2}{3}&space;*&space;clusterRadius&space;*&space;NoOfServiceTransf" title="clusterLVLinesLength = \frac{2}{3} * clusterRadius * NoOfServiceTransf" /></a>

<a href="http://www.codecogs.com/eqnedit.php?latex=TransformerLVLinesLength&space;=&space;\frac{2}{3}&space;*&space;TransformerRadius&space;*&space;TotalNodes" target="_blank"><img src="http://latex.codecogs.com/gif.latex?TransformerLVLinesLength&space;=&space;\frac{2}{3}&space;*&space;TransformerRadius&space;*&space;TotalNodes" title="TransformerLVLinesLength = \frac{2}{3} * TransformerRadius * TotalNodes" /></a>

and 

<a href="http://www.codecogs.com/eqnedit.php?latex=clusterRadius&space;=&space;\left&space;(\frac{clusterArea}{\pi}&space;\right&space;)^{\frac{1}{2}}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?clusterRadius&space;=&space;\left&space;(\frac{clusterArea}{\pi}&space;\right&space;)^{\frac{1}{2}}" title="clusterRadius = \left (\frac{clusterArea}{\pi} \right )^{\frac{1}{2}}" /></a>

<a href="http://www.codecogs.com/eqnedit.php?latex=TransformerRadius&space;=&space;(&space;\frac{\frac{clusterArea}{NoOfServiceTransf}}{\pi})^{\frac{1}{2}}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?TransformerRadius&space;=&space;(&space;\frac{\frac{clusterArea}{NoOfServiceTransf}}{\pi})^{\frac{1}{2}}" title="TransformerRadius = ( \frac{\frac{clusterArea}{NoOfServiceTransf}}{\pi})^{\frac{1}{2}}" /></a>

-------------------------------------------------------------------------------------------------------------------------
**max_MV_load:** Theoretical load that MV lines can transfer and still be competitive against HV lines

**LV_line_unit:** The unit length of each LV network; it depends on the type of LV line available, peak load and number of demand nodes in the settlement.

**LV_area_limit:** Total area that each LV network can cover based on its nominal characteristics; based on this value we estimate how many LV networks are needed for the peak demand to be covered

**LV_capacity_limit:** Load that each LV network can cover based on its nominal characteristics; based on this value we estimate how many LV networks are needed for the peak demand to be covered

**No_of_LV_lines:** Number of LV networks necessary by comparing capacity and area limitations

**No_of_MV_lines:** Number of MV lines necessary by comparing capacity and area limitations; if peak load is very high or distance of settlement from the existing grid network is above a specified limit (e.g. 50 km) then no MV lines are used; the algorithm selects HV lines instead.

**MV_km:** Kilometers of MV network needed to cover peak load; depends on the unit length described above
No_of_MV_LV_subs: Number of MV to LV substations are needed to cover peak load; this is based on the type of substations and to the km of MV lines needed. 

**No_of_HV_lines:** Number of HV lines necessary by comparing capacity and area limitations; if peak load is relatively low or distance of settlement from the existing grid network is below a specified limit (e.g. 50 km) then no HV lines are used; the algorithm selects MV lines instead.

**HV_km:** Kilometers of HV network needed to cover peak load; depends on the unit length described above

**No_of_HV_LV_subs:** Number of HV to LV substations are needed to cover peak load; this is based on the type of substations and to the km of HV lines needed. 

**total_investment_cost:** The aggregate of all the system components multiplied with their relative unit costs

**lcoe:** The levelized cost of electricity. The LCOE by a specific source represents the final cost of electricity given by a power plant over its life time and is calculated with the following equation:

<a href="https://www.codecogs.com/eqnedit.php?latex=LCOE=&space;\sum_{t=1}^{n}\left[I_t&plus;\left(OM\right)_t&plus;F_t)/(1&plus;r)^t)/\sum_{t=1}^{n}\left[E_t/(1&plus;r)^t\right]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?LCOE=&space;\sum_{t=1}^{n}\left[I_t&plus;\left(OM\right)_t&plus;F_t)/(1&plus;r)^t)/\sum_{t=1}^{n}\left[E_t/(1&plus;r)^t\right]" title="LCOE= \sum_{t=1}^{n}\left[I_t+\left(OM\right)_t+F_t)/(1+r)^t)/\sum_{t=1}^{n}\left[E_t/(1+r)^t\right]" /></a>

where, n is the lifetime of the wind power system. It is the investment cost for a power plant in year (t). O&Mt are the operation and maintenance costs in ($/kWh) in year (t). Ft is the fuel expenditures in ($/kWh) in year (t). Et is the electricity generated in (kWh) in year (t), r is the discount rate.