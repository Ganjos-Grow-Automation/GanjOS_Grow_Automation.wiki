Welcome to the gb_HomeAssistant wiki!

# definition of required fields

stages
- clones
- veg
- flower stretch
- flower bulk
- flower finish
- dry

target_values:
- temperature_air_STAGE_DAYTIME
- temperature_water_STAGE
- humidity_STAGE_DAYTIME 
- ph_STAGE
- ec_STAGE
- light_distance_STAGE
- light_intensity_STAGE
- light_hours_STAGE
- co2_STAGE

plant_values:
- strain
- seedbank
- substrate

area_values
- name: input_text
- description: input_text
**- grow_startdate: input_datetime**
**- grow_enddate_calculated: template**
**- grow_enddate_actual: input_datetime**
- STAGE_days_target: input_number
**- STAGE_days_current: template**
**- STAGE_startdate: template & input_datetime **
**- STAGE_enddate: template**
- daytime: input_select

nutrition_calculation
- water_amount
- water_reference
**- NUTRITIONNAME_STAGE**

**adjustment_values**
**- ph_down**
**- ph_up**

**TO DEFINE nutrition_plan:**
**- SUBSTRATE_NUTRITIONNAME**

