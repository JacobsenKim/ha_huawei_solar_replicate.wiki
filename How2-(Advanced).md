# I have Huawei Solar integrationen on target, can i do this?

Yes you can do this, here is how2.

###################################################################################################

 !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING

 !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING

 !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING !!! WARNING

 # If install on top of huawei solar, sensors will look like this

###################################################################################################

 - 'sensor.inverter_input_power_2'
 - 'sensor.inverter_input_power_2_2'
 - 'sensor.power_meter_active_power_2'
 - 'sensor.power_meter_active_power_2'
 - 'sensor.power_meter_consumption_2'
 - 'sensor.battery_charge_discharge_power_2'
 - 'sensor.battery_state_of_capacity_2'
 - 'sensor.power_meter_exported _2'
 - 'sensor.battery_day_charge_2'
 - 'sensor.battery_day_discharge_2'
 - 'sensor.inverter_daily_yield_2'

# Energy dash:

 If you deaktivate huawei solar, and want to get Energy dash to work 100% you need to turn off price, delete the 3 sensors listet here below, then restart and setup this package then add price in Energy dash.

 sensor.power_meter_exported_compensation
 sensor.power_meter_consumption_cost
 sensor.power_meter_exported

# Solution:

Deaktivate huawei solar and delete the sensors listet below (before restart) in /developer-tools/state (remember Ctrl+F5), then install this package and restart.

 If you want to go back to huawei solar, then remove the line we add in configuration.yaml, restart HA, delete the sensors, restart, aktivate huawei solar.

##########################################################################

 # Replica sensors =

 sensor.inverter_input_power (from the Huawei Solar integration)

 sensor.inverter_input_power_2 (from the Huawei Solar integration)

 sensor.inverter_active_power (from the Huawei Solar integration)

 sensor.power_meter_active_power (from the Huawei Solar integration)

 sensor.power_meter_consumption (from the Huawei Solar integration)

 sensor.battery_charge_discharge_power (from the Huawei Solar integration)

 sensor.battery_state_of_capacity (from the Huawei Solar integration)

 sensor.power_meter_exported (from the Huawei Solar integration)

 sensor.battery_day_charge (from the Huawei Solar integration)

 sensor.battery_day_discharge (from the Huawei Solar integration)

 sensor.inverter_daily_yield  (from the Huawei Solar integration)
