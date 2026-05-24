# 🧠 Pseudocode Alur Sistem Terintegrasi

Dokumen ini menjelaskan rancangan logika pemrograman berbasis *Edge Computing* pada ESP32 untuk mengatur sistem irigasi otonom dan pengawasan daya.

```text
START

========================
INITIALIZATION
========================
init_esp32()

init_sensors():
    soil_moisture
    water_level
    water_flow
    rain_sensor
    temperature_humidity

init_electrical_sensors():
    current_sensor
    voltage_sensor

init_actuators():
    solenoid_valve
    water_gate
    relay_power

init_power_system():
    piezo_module
    energy_storage

connect_wifi()
connect_mqtt()

set_thresholds():
    soil_dry = 30%
    soil_normal = 60%
    water_min = 15 cm
    water_overflow = 40 cm
    max_power = X watt

========================
MAIN LOOP
========================
WHILE system_active

    ------------------------
    CHECK POWER
    ------------------------
    energy = read_energy()
    IF energy < minimum_required THEN
        enter_low_power_mode()
        CONTINUE
    ENDIF

    ------------------------
    READ ENVIRONMENT SENSORS
    ------------------------
    soil = read_soil_moisture()
    water_level = read_water_level()
    water_flow = read_water_flow()
    rain = read_rain_status()
    temp = read_temperature()
    humidity = read_humidity()

    ------------------------
    READ ELECTRICAL DATA
    ------------------------
    current = read_current()
    voltage = read_voltage()
    power = current * voltage

    ------------------------
    ERROR HANDLING
    ------------------------
    IF sensor_error_detected THEN
        publish("ERROR_SENSOR")
        CONTINUE
    ENDIF

    ------------------------
    SEND DATA (MQTT)
    ------------------------
    publish_all_data()

    ------------------------
    IRRIGATION LOGIC
    ------------------------
    IF soil < soil_dry THEN
        IF water_level > water_min THEN
            IF rain == FALSE THEN
                open_valve()
                publish("VALVE_ON")

                WHILE soil < soil_normal
                    soil = read_soil_moisture()
                    delay(5 seconds)
                ENDWHILE

                close_valve()
                publish("VALVE_OFF")
            ELSE
                publish("RAIN_DETECTED")
            ENDIF
        ELSE
            publish("WATER_NOT_AVAILABLE")
        ENDIF
    ELSE
        publish("SOIL_MOIST")
    ENDIF

    ------------------------
    OVERFLOW CONTROL
    ------------------------
    IF water_level > water_overflow THEN
        activate_water_gate()
        publish("OVERFLOW_ALERT")
    ENDIF

    ------------------------
    ELECTRICAL MONITORING
    ------------------------
    IF power > max_power THEN
        publish("OVERLOAD")
        turn_off_relay()
    ENDIF

    IF detect_anomaly(current) THEN
        publish("ELECTRICAL_ANOMALY")
    ENDIF

    ------------------------
    NODE COMMUNICATION
    ------------------------
    send_data_to_other_nodes()

    ------------------------
    DATA LOGGING
    ------------------------
    save_to_database()

    ------------------------
    DELAY
    ------------------------
    delay(5 minutes)

ENDWHILE

END
