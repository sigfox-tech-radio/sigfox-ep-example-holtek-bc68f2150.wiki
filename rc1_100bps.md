
Sigfox RF and PROTOCOL Test Report
==================================


**Unabiz**  
 *Product Type :* **Device**  
 *Commercial Name :* **Low Cost Reference Design Holtek**  
 *Model Name :* **LCD-Holtek**  
 *Configuration :* **RC1-UL**  
 *Modem :* **v4.0.0**  
 *Firmware :* **v1.0.rfp**  
 *Sigfox lib/Addon :* **v3.3**

<p align="center">
    <img src="images/rc1_100bps/BOARD.png" height="600"/>
</p>


||Name|Date|
| :---: | :---: | :---: |
|Author|Unabiz|2023-10-03|
|Review|Unabiz||
|Maximum Voltage|Modulated Output Power measured: 10.0dBm<br />Link Budget: ✅NOT_APPLICABLE||

# 1 Introduction


This document shows the results of the RF product qualification for Sigfox RF & PROTOCOL Specification Compliance.
# 2 Test Setup

## 2.1 Device Test Setup Configuration


Device test setup configuration :
|Parameter|Value|
| :---: | :---: |
|Nominal Voltage|+3.0V|
|Minimum Voltage|+2.0V|
|Maximum Voltage|+3.6V|
|Carrier Sense||

## 2.2 Device Configuration settings in RSA

|Parameter|Value|
| :---: | :---: |
|Device ID : ID[0] = 0x98 ... ID[3] = 0xFE | FEDCBA98 |
|Device Private Key : key[0] = 0x01 ... key[15] = 0xEF | 0123456789ABCDEF0123456789ABCDEF |
|Radio Configuration | RC1 |
|RC3 Spectrum Access | NO SELECTED VALUE |
|RC Baudrate (bps) | 100 |
|Message Counter Maximum Value | 4096 |
|Downlink capable | NOT\_SUPPORTED |
|Monarch Capable | NOT\_SUPPORTED |
|Public Key switch capable | NOT\_SUPPORTED |
|Payload Encryption Configuration | No Payload Encryption |
|Payload Encryption Rollover Counter value | 0 |
|Multi Frame Capable | SUPPORTED |
|All Message Types Supported | NOT\_SUPPORTED |
|Frame Type No Payload | SUPPORTED |
|Frame Type Bit (False) | SUPPORTED |
|Frame Type Bit (True) | SUPPORTED |
|Keep Alive Frame Type | NOT\_SUPPORTED |
|1 Byte Frame Type | SUPPORTED |
|2 Bytes Frame Type | SUPPORTED |
|3 Bytes Frame Type | SUPPORTED |
|4 Bytes Frame Type | SUPPORTED |
|5 Bytes Frame Type | SUPPORTED |
|6 Bytes Frame Type | SUPPORTED |
|7 Bytes Frame Type | SUPPORTED |
|8 Bytes Frame Type | SUPPORTED |
|9 Bytes Frame Type | SUPPORTED |
|10 Bytes Frame Type | SUPPORTED |
|11 Bytes Frame Type | SUPPORTED |
|12 Bytes Frame Type | SUPPORTED |
|Oscillator **Aging** for 5 years (ppm) | 3 |
|Oscillator **Temperature** Accuracy (ppm)  | 7 |
|Product's **Population Frequency Accuracy**(ppm) | 10 |
|Minimum Voltage = Nominal Voltage | NOT\_SUPPORTED |
|Maximum Voltage = Nominal Voltage | NOT\_SUPPORTED |

## 2.3 Equipments


The qualification is performed using following Laboratory instrumentation :
|Setup|Equipment|
| :---: | :---: |
|TX Test Setup - DBPSK Modulation Quality|A|
|TX Test Setup - Demodulated Information|A|
|TX/RX Test Setup|NA|
|RX Test Setup|NA|
|TX Test Setup - LBT|NA|
|Monarch Test Setup|NA|

## 2.4 Laboratory Instrumentation

|No.|Equipment|Manufacturer|Serial Number|Last Calibration|Next Calibration|
| :---: | :---: | :---: | :---: | :---: | :---: |
|A| FSV7| Rohde\&Schwarz| 1321.3008k07-103020| 2021-10|  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |
|| | | | |  |

## 2.5 Firmware

|No.|Firmware|Manufacturer|Version|
| :---: | :---: | :---: | :---: |
|1 | Radio Signal Analyzer | Sigfox | 3.2.0 |

# 3 Sigfox RF & Protocol Specification version

||Version|
| :---: | :---: |
|Sigfox RF & Protocol Specification|5.1.0|

# 4 Test Environment

|||
| :---: | :---: |
|Sensitivity Uncertainty | +/- 1 dB |
|Temperature Uncertainty | +/- 2 °C |
|Power Measurement Uncertainty | +/- 1 dB |
|Temperature | 25 °C |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |
| |  |

# 5 Sigfox RF & Protocol


All tests are sanctioned by following information:
|Verdict|Info|
| :---: | :---: |
|✖️NOT_TESTED|The test has not been executed|
|✔️PASS|The test has been properly executed and match with the Sigfox specification|
|❌FAIL|The test has not been properly executed and/or does not match with the Sigfox specification|
|🆗INFO|Measurement has been done but it's not a verdict|

# 6 Operational Requirements Results


***[PRS-RFP-001]* : Spectral Occupation Products Population :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS
|Modulation|Type|Frame|Rep bit|Freq|Rssi|Start|Stop|Length|Id|Msg C|Dlk|Data|hmac|crc|
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
|PSK|Data|1|No|10497|10.09|21.674|22.794|1.120|FEDCBA98|448|No|-|OK|OK|
|PSK|Data|1|No|10615|10.13|31.857|32.977|1.120|FEDCBA98|449|No|-|OK|OK|
|PSK|Data|1|No|10678|10.09|42.002|43.122|1.120|FEDCBA98|450|No|-|OK|OK|
|PSK|Data|1|No|10802|10.20|52.185|53.305|1.120|FEDCBA98|451|No|-|OK|OK|
|PSK|Data|1|No|10925|10.13|62.377|63.497|1.120|FEDCBA98|452|No|-|OK|OK|
|PSK|Data|1|No|10987|10.13|72.560|73.680|1.120|FEDCBA98|453|No|-|OK|OK|
|PSK|Data|1|No|11109|10.16|82.734|83.854|1.120|FEDCBA98|454|No|-|OK|OK|
|PSK|Data|1|No|11168|10.24|92.917|94.037|1.120|FEDCBA98|455|No|-|OK|OK|
|PSK|Data|1|No|11290|10.16|103.116|104.236|1.120|FEDCBA98|456|No|-|OK|OK|
  
Number of received frames : 9  
Maximum step frequency error : 124 Hz

***[PRS-RFP-002]* : Operational Frequencies Range :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/FREQUENCY_HOPPING.png" />
</p>
  
Number of received frames : 300  
Frequency range : 153197 Hz

***[PRS-RFP-003]* : Operational Frequencies Distribution :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS  
Number of received frames : 300

***[PRS-RFP-004]* : Static Frequency Tolerance :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS  
Max Measured Static frequency Drift (in ppm) : 0.499925 ppm  
Max Measured Static frequency Drift (in ppm) with aging and temperature : 10.4999 ppm  
Declared Aging for 5 years : 3.00 ppm - Declared Temperature Accuracy: 7.00 ppm - Product's Population Frequency Accuracy Declared: 10.00 ppm - 

<u>*Test Result Vmin Voltage*</u>:  ✔️PASS  
Max Measured Static frequency Drift (in ppm) : 0.778685 ppm  
Max Measured Static frequency Drift (in ppm) with aging and temperature : 10.7787 ppm  
Declared Aging for 5 years : 3.00 ppm - Declared Temperature Accuracy: 7.00 ppm - Product's Population Frequency Accuracy Declared: 10.00 ppm - 

<u>*Test Result Vmax Voltage*</u>:  ✔️PASS  
Max Measured Static frequency Drift (in ppm) : 0.592077 ppm  
Max Measured Static frequency Drift (in ppm) with aging and temperature : 10.5921 ppm  
Declared Aging for 5 years : 3.00 ppm - Declared Temperature Accuracy: 7.00 ppm - Product's Population Frequency Accuracy Declared: 10.00 ppm - 

***[PRS-RFP-010]* : DBPSK Modulation :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS
|Modulation|Type|Frame|Rep bit|Freq|Rssi|Start|Stop|Length|Id|Msg C|Dlk|Data|hmac|crc|
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
|PSK|Data|1|No|10434|10.00|12.159|14.239|2.080|FEDCBA98|424|No|AAAAAAAAAAAAAAAAAAAAAAAA|OK|OK|
|PSK|Data|1|No|10418|9.99|14.394|16.474|2.080|FEDCBA98|425|No|AAAAAAAAAAAAAAAAAAAAAAAA|OK|OK|
|PSK|Data|1|No|10412|10.00|16.629|18.709|2.080|FEDCBA98|426|No|AAAAAAAAAAAAAAAAAAAAAAAA|OK|OK|


<u>*Test Result Vmin Voltage*</u>:  ✔️PASS
|Modulation|Type|Frame|Rep bit|Freq|Rssi|Start|Stop|Length|Id|Msg C|Dlk|Data|hmac|crc|
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
|PSK|Data|1|No|10676|8.60|119.237|121.317|2.080|FEDCBA98|421|No|AAAAAAAAAAAAAAAAAAAAAAAA|OK|OK|
|PSK|Data|1|No|10669|8.53|121.472|123.552|2.080|FEDCBA98|422|No|AAAAAAAAAAAAAAAAAAAAAAAA|OK|OK|
|PSK|Data|1|No|10666|8.54|123.707|125.787|2.080|FEDCBA98|423|No|AAAAAAAAAAAAAAAAAAAAAAAA|OK|OK|


<u>*Test Result Vmax Voltage*</u>:  ✔️PASS
|Modulation|Type|Frame|Rep bit|Freq|Rssi|Start|Stop|Length|Id|Msg C|Dlk|Data|hmac|crc|
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
|PSK|Data|1|No|10514|10.51|7.320|9.400|2.080|FEDCBA98|427|No|AAAAAAAAAAAAAAAAAAAAAAAA|OK|OK|
|PSK|Data|1|No|10493|10.41|9.555|11.635|2.080|FEDCBA98|428|No|AAAAAAAAAAAAAAAAAAAAAAAA|OK|OK|
|PSK|Data|1|No|10487|10.45|11.790|13.870|2.080|FEDCBA98|429|No|AAAAAAAAAAAAAAAAAAAAAAAA|OK|OK|


***[PRS-RFP-011]* : Phase Measurement :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/PHASE_NOM.png" />
</p>
  
RMS : 1.14166 $^{\circ}$  
Peak : -5.47452 $^{\circ}$

<u>*Test Result Vmin Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/PHASE_MIN.png" />
</p>
  
RMS : 1.0842 $^{\circ}$  
Peak : -9.19597 $^{\circ}$

<u>*Test Result Vmax Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/PHASE_MAX.png" />
</p>
  
RMS : 1.13369 $^{\circ}$  
Peak : -4.26053 $^{\circ}$

***[PRS-RFP-012]* : Extra Symbols Before The First Sigfox Bit Of The Frame :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/RAMP_UP_NOM.png" />
</p>
  
Measured extra symbol : 1.00729 symbols

<u>*Test Result Vmin Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/RAMP_UP_MIN.png" />
</p>
  
Measured extra symbol : 1.00885 symbols

<u>*Test Result Vmax Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/RAMP_UP_MAX.png" />
</p>
  
Measured extra symbol : 1.00833 symbols

***[PRS-RFP-013]* : Extra Symbols After The Last Sigfox Bit Of The Frame :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/RAMP_DOWN_NOM.png" />
</p>
  
Measured extra symbol : 0.876042 symbols

<u>*Test Result Vmin Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/RAMP_DOWN_MIN.png" />
</p>
  
Measured extra symbol : 0.876042 symbols

<u>*Test Result Vmax Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/RAMP_DOWN_MAX.png" />
</p>
  
Measured extra symbol : 0.876042 symbols

***[PRS-RFP-014]* : TX Max Symbol Duration :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/BIT_RATE_NOM.png" />
</p>
  
Maximum error : 0.0521105 \%

<u>*Test Result Vmin Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/BIT_RATE_MIN.png" />
</p>
  
Maximum error : 0.0521105 \%

<u>*Test Result Vmax Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/BIT_RATE_MAX.png" />
</p>
  
Maximum error : 0.0521105 \%

***[PRS-RFP-015]* : Max TX Baudrate Cumulated Error :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/CUMULATED_ERROR_NOM.png" />
</p>
  
Maximum error : -0.00155979 \%

<u>*Test Result Vmin Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/CUMULATED_ERROR_MIN.png" />
</p>
  
Maximum error : 0.000398597 \%

<u>*Test Result Vmax Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/CUMULATED_ERROR_MAX.png" />
</p>
  
Maximum error : -0.000885771 \%

***[PRS-RFP-016]* : Power Spectral Density For Class 0 And 1 :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/SPECTRUM_FULL_dBc_NOM.png" />
</p>
  
 

<p align="center">
    <img src="images/rc1_100bps/POWER_SPECTRAL_DENSITY_dBc_NOM.png" />
</p>


<u>*Test Result Vmin Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/SPECTRUM_FULL_dBc_MIN.png" />
</p>
  
 

<p align="center">
    <img src="images/rc1_100bps/POWER_SPECTRAL_DENSITY_dBc_MIN.png" />
</p>


<u>*Test Result Vmax Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/SPECTRUM_FULL_dBc_MAX.png" />
</p>
  
 

<p align="center">
    <img src="images/rc1_100bps/POWER_SPECTRAL_DENSITY_dBc_MAX.png" />
</p>


***[PRS-RFP-017]* : Power Spectral Density For Class 2 And 3 :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/SPECTRUM_FULL_dBc_NOM.png" />
</p>
  
 

<p align="center">
    <img src="images/rc1_100bps/POWER_SPECTRAL_DENSITY_Class_2_3_dBc_NOM.png" />
</p>


<u>*Test Result Vmin Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/SPECTRUM_FULL_dBc_MIN.png" />
</p>
  
 

<p align="center">
    <img src="images/rc1_100bps/POWER_SPECTRAL_DENSITY_Class_2_3_dBc_MIN.png" />
</p>


<u>*Test Result Vmax Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/SPECTRUM_FULL_dBc_MAX.png" />
</p>
  
 

<p align="center">
    <img src="images/rc1_100bps/POWER_SPECTRAL_DENSITY_Class_2_3_dBc_MAX.png" />
</p>


***[PRS-RFP-018]* : Transitional Frequency Dynamic Drift :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_NOM.png" />
</p>


<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_HZ_PER_S_NOM.png" />
</p>
  
Maximum measured drift : -6.85911 Hz/s

<u>*Test Result Vmin Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_MIN.png" />
</p>


<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_HZ_PER_S_MIN.png" />
</p>
  
Maximum measured drift : -3.80455 Hz/s

<u>*Test Result Vmax Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_MAX.png" />
</p>


<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_HZ_PER_S_MAX.png" />
</p>
  
Maximum measured drift : -11.4396 Hz/s

***[PRS-RFP-019]* : Established Frequency Dynamic Drift :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_NOM.png" />
</p>


<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_HZ_PER_S_NOM.png" />
</p>
  
Maximum measured drift : -11.1421 Hz/s

<u>*Test Result Vmin Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_MIN.png" />
</p>


<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_HZ_PER_S_MIN.png" />
</p>
  
Maximum measured drift : -7.02172 Hz/s

<u>*Test Result Vmax Voltage*</u>:  ✔️PASS

<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_MAX.png" />
</p>


<p align="center">
    <img src="images/rc1_100bps/DYNAMIC_FREQUENCY_DRIFT_HZ_PER_S_MAX.png" />
</p>
  
Maximum measured drift : -14.8143 Hz/s

***[PRS-RFP-020]* : GFSK 600bps :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-021]* : Sigfox Link Budget :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-030]* : AES :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS  


***[PRS-RFP-031]* : Frequency Storage :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS  
 : 9

***[PRS-RFP-032]* : Message Counter Storage :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS
|Modulation|Type|Frame|Rep bit|Freq|Rssi|Start|Stop|Length|Id|Msg C|Dlk|Data|hmac|crc|
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
|PSK|Data|1|No|57578|10.15|64.162|65.282|1.120|FEDCBA98|445|No|-|OK|OK|
|PSK|Data|2|No|61964|10.06|65.818|66.938|1.120|FEDCBA98|445|No|-|OK|OK|
|PSK|Data|3|No|22836|10.06|67.475|68.595|1.120|FEDCBA98|445|No|-|OK|OK|
|PSK|Data|1|No|-52047|10.25|88.083|89.203|1.120|FEDCBA98|446|No|-|OK|OK|
|PSK|Data|2|No|16241|10.08|89.740|90.860|1.120|FEDCBA98|446|No|-|OK|OK|
|PSK|Data|3|No|9949|10.10|91.397|92.517|1.120|FEDCBA98|446|No|-|OK|OK|
|PSK|Data|1|No|-64749|10.20|112.807|113.927|1.120|FEDCBA98|447|No|-|OK|OK|
|PSK|Data|2|No|15075|10.05|114.464|115.584|1.120|FEDCBA98|447|No|-|OK|OK|
|PSK|Data|3|No|-61955|10.11|116.121|117.241|1.120|FEDCBA98|447|No|-|OK|OK|


***[PRS-RFP-033]* : Public Key Switch :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-034]* : Number Of Frames Per Message In Single Frame Uplink Mode :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-034]* : Number Of Frames Per Message In Multi Frames Uplink Mode :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS  


***[PRS-RFP-035]* : Legacy Uplink :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS
|Modulation|Type|Frame|Rep bit|Freq|Rssi|Start|Stop|Length|Id|Msg C|Dlk|Data|hmac|crc|
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
|PSK|Data|1|No|-73977|10.05|10.099|11.219|1.120|FEDCBA98|430|No|-|OK|OK|
|PSK|Data|2|No|72071|9.88|11.756|12.876|1.120|FEDCBA98|430|No|-|OK|OK|
|PSK|Data|3|No|25437|9.96|13.413|14.533|1.120|FEDCBA98|430|No|-|OK|OK|
|PSK|Bit|1|No|-43824|10.09|32.575|33.695|1.120|FEDCBA98|431|No|BitState=False|OK|OK|
|PSK|Bit|2|No|58278|9.87|34.232|35.352|1.120|FEDCBA98|431|No|BitState=False|OK|OK|
|PSK|Bit|3|No|-47072|9.93|35.889|37.009|1.120|FEDCBA98|431|No|BitState=False|OK|OK|
|PSK|Bit|1|No|13732|10.05|55.091|56.211|1.120|FEDCBA98|432|No|BitState=True|OK|OK|
|PSK|Bit|2|No|17690|9.97|56.748|57.868|1.120|FEDCBA98|432|No|BitState=True|OK|OK|
|PSK|Bit|3|No|-51468|9.95|58.404|59.524|1.120|FEDCBA98|432|No|BitState=True|OK|OK|
|PSK|Data|1|No|57557|9.95|77.601|78.801|1.200|FEDCBA98|433|No|40|OK|OK|
|PSK|Data|2|No|64200|9.88|79.338|80.538|1.200|FEDCBA98|433|No|40|OK|OK|
|PSK|Data|3|No|8595|9.89|81.075|82.275|1.200|FEDCBA98|433|No|40|OK|OK|
|PSK|Data|1|No|12026|10.04|100.374|101.814|1.440|FEDCBA98|434|No|4041|OK|OK|
|PSK|Data|2|No|67493|10.00|102.352|103.792|1.440|FEDCBA98|434|No|4041|OK|OK|
|PSK|Data|3|No|51316|10.10|104.330|105.770|1.440|FEDCBA98|434|No|4041|OK|OK|
|PSK|Data|1|No|-3481|9.98|123.850|125.290|1.440|FEDCBA98|435|No|404142|OK|OK|
|PSK|Data|2|No|45886|9.96|125.828|127.268|1.440|FEDCBA98|435|No|404142|OK|OK|
|PSK|Data|3|No|-26994|9.90|127.806|129.246|1.440|FEDCBA98|435|No|404142|OK|OK|
|PSK|Data|1|No|4088|9.96|147.323|148.763|1.440|FEDCBA98|436|No|40414243|OK|OK|
|PSK|Data|2|No|48878|10.01|149.302|150.742|1.440|FEDCBA98|436|No|40414243|OK|OK|
|PSK|Data|3|No|1998|9.93|151.280|152.720|1.440|FEDCBA98|436|No|40414243|OK|OK|
|PSK|Data|1|No|73423|9.98|170.823|172.583|1.760|FEDCBA98|437|No|4041424344|OK|OK|
|PSK|Data|2|No|-48599|10.01|173.123|174.883|1.760|FEDCBA98|437|No|4041424344|OK|OK|
|PSK|Data|3|No|-75397|10.01|175.423|177.183|1.760|FEDCBA98|437|No|4041424344|OK|OK|
|PSK|Data|1|No|-13552|9.91|195.258|197.018|1.760|FEDCBA98|438|No|404142434445|OK|OK|
|PSK|Data|2|No|50094|10.07|197.558|199.318|1.760|FEDCBA98|438|No|404142434445|OK|OK|
|PSK|Data|3|No|76763|9.92|199.858|201.618|1.760|FEDCBA98|438|No|404142434445|OK|OK|
|PSK|Data|1|No|-1|9.92|219.723|221.483|1.760|FEDCBA98|439|No|40414243444546|OK|OK|
|PSK|Data|2|No|-49085|10.01|222.023|223.783|1.760|FEDCBA98|439|No|40414243444546|OK|OK|
|PSK|Data|3|No|48017|10.00|224.323|226.083|1.760|FEDCBA98|439|No|40414243444546|OK|OK|
|PSK|Data|1|No|-54381|9.85|244.172|245.932|1.760|FEDCBA98|440|No|4041424344454647|OK|OK|
|PSK|Data|2|No|33743|10.06|246.472|248.232|1.760|FEDCBA98|440|No|4041424344454647|OK|OK|
|PSK|Data|3|No|1757|9.97|248.772|250.532|1.760|FEDCBA98|440|No|4041424344454647|OK|OK|
|PSK|Data|1|No|57316|9.91|268.617|270.697|2.080|FEDCBA98|441|No|404142434445464748|OK|OK|
|PSK|Data|2|No|50468|9.98|271.239|273.319|2.080|FEDCBA98|441|No|404142434445464748|OK|OK|
|PSK|Data|3|No|-61050|9.95|273.860|275.940|2.080|FEDCBA98|441|No|404142434445464748|OK|OK|
|PSK|Data|1|No|-63902|9.86|294.041|296.121|2.080|FEDCBA98|442|No|40414243444546474849|OK|OK|
|PSK|Data|2|No|68410|10.13|296.662|298.742|2.080|FEDCBA98|442|No|40414243444546474849|OK|OK|
|PSK|Data|3|No|-43229|9.92|299.284|301.364|2.080|FEDCBA98|442|No|40414243444546474849|OK|OK|
|PSK|Data|1|No|-62254|9.86|319.441|321.521|2.080|FEDCBA98|443|No|404142434445464748494A|OK|OK|
|PSK|Data|2|No|14576|10.11|322.072|324.152|2.080|FEDCBA98|443|No|404142434445464748494A|OK|OK|
|PSK|Data|3|No|71701|9.98|324.703|326.783|2.080|FEDCBA98|443|No|404142434445464748494A|OK|OK|
|PSK|Data|1|No|2382|9.86|344.906|346.986|2.080|FEDCBA98|444|No|404142434445464748494A4B|OK|OK|
|PSK|Data|2|No|-56896|10.10|347.537|349.617|2.080|FEDCBA98|444|No|404142434445464748494A4B|OK|OK|
|PSK|Data|3|No|34652|9.94|350.168|352.248|2.080|FEDCBA98|444|No|404142434445464748494A4B|OK|OK|
  
Number of expected frames : 45  
Number of received frames : 45

***[PRS-RFP-036]* : Uplink Encrypted Payload :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-037]* : Downlink Legacy :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-038]* : Downlink Encrypted Payload :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-040]* : Number Of Uplink Frame In Single Frame Bidirectional Mode :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-040]* : Number Of Uplink Frame In Multi Frames Bidirectional Mode :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-041]* : Carrier Center Frequencies In Bidirectional Mode :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-050]* : TX Interframe Timing In Uplink Mode :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS  
Minimum measured interframe : 0.536698 s  
Maximum measured interframe : 0.551042 s

***[PRS-RFP-051]* : TX Repeat Iimeout :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-052]* : TX Interframe Timing In Bidirectional Mode :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-053]* : RX Start Of Listening :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-054]* : RX End Of Listening :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-055]* : RX To Confirmation Control Message Timing :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-060]* : RC Determination From Monarch Signal At High Power Level :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-061]* : Link Budget On Monarch Signal :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-062]* : Robustness To High Power Level Interferer For Monarch Signal :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-063]* : Robustness To Low Power Level Interferer For Monarch Signal :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-070]* : Modulated Conducted Output Power :**

<u>*Test Result Vnom Voltage*</u>:  🆗INFO  
Minimum Measured output power : 9.98955 dBm  
Maximum Measured output power : 10.0009 dBm

<u>*Test Result Vmin Voltage*</u>:  🆗INFO  
Minimum Measured output power : 8.52631 dBm  
Maximum Measured output power : 8.59639 dBm

<u>*Test Result Vmax Voltage*</u>:  🆗INFO  
Minimum Measured output power : 10.406 dBm  
Maximum Measured output power : 10.5066 dBm

***[PRS-RFP-071]* : UUT Temperature Level :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-072]* : UUT Voltage Level :**

<u>*Test Result Vnom Voltage*</u>:  ✅NOT_APPLICABLE  


***[PRS-RFP-073]* : IQ Wave Record :**

<u>*Test Result Vnom Voltage*</u>:  ✔️PASS  

# 7 Tracability Matrix

|Ref|Requirement|Voltage|Verdict|
| :--- | :--- | :--- | :--- |
|[PRS-RFP-001]|Spectral Occupation Products Population|Vnom<br>|✔️PASS<br>|
|[PRS-RFP-002]|Operational Frequencies Range|Vnom<br>|✔️PASS<br>|
|[PRS-RFP-003]|Operational Frequencies Distribution|Vnom<br>|✔️PASS<br>|
|[PRS-RFP-004]|Static Frequency Tolerance|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-010]|DBPSK Modulation|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-011]|Phase Measurement|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-012]|Extra Symbols Before The First Sigfox Bit Of The Frame|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-013]|Extra Symbols After The Last Sigfox Bit Of The Frame|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-014]|TX Max Symbol Duration|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-015]|Max TX Baudrate Cumulated Error|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-016]|Power Spectral Density For Class 0 And 1|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-017]|Power Spectral Density For Class 2 And 3|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-018]|Transitional Frequency Dynamic Drift|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-019]|Established Frequency Dynamic Drift|Vnom<br>Vmin<br>Vmax<br>|✔️PASS<br>✔️PASS<br>✔️PASS<br>|
|[PRS-RFP-020]|GFSK 600bps|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-021]|Sigfox Link Budget|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-030]|AES|Vnom<br>|✔️PASS<br>|
|[PRS-RFP-031]|Frequency Storage|Vnom<br>|✔️PASS<br>|
|[PRS-RFP-032]|Message Counter Storage|Vnom<br>|✔️PASS<br>|
|[PRS-RFP-033]|Public Key Switch|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-034]|Number Of Frames Per Message In Single Frame Uplink Mode|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-034]|Number Of Frames Per Message In Multi Frames Uplink Mode|Vnom<br>|✔️PASS<br>|
|[PRS-RFP-035]|Legacy Uplink|Vnom<br>|✔️PASS<br>|
|[PRS-RFP-036]|Uplink Encrypted Payload|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-037]|Downlink Legacy|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-038]|Downlink Encrypted Payload|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-040]|Number Of Uplink Frame In Single Frame Bidirectional Mode|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-040]|Number Of Uplink Frame In Multi Frames Bidirectional Mode|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-041]|Carrier Center Frequencies In Bidirectional Mode|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-050]|TX Interframe Timing In Uplink Mode|Vnom<br>|✔️PASS<br>|
|[PRS-RFP-051]|TX Repeat Iimeout|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-052]|TX Interframe Timing In Bidirectional Mode|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-053]|RX Start Of Listening|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-054]|RX End Of Listening|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-055]|RX To Confirmation Control Message Timing|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-060]|RC Determination From Monarch Signal At High Power Level|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-061]|Link Budget On Monarch Signal|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-062]|Robustness To High Power Level Interferer For Monarch Signal|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-063]|Robustness To Low Power Level Interferer For Monarch Signal|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-070]|Modulated Conducted Output Power|Vnom<br>Vmin<br>Vmax<br>|🆗INFO<br>🆗INFO<br>🆗INFO<br>|
|[PRS-RFP-071]|UUT Temperature Level|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-072]|UUT Voltage Level|Vnom<br>|✅NOT_APPLICABLE<br>|
|[PRS-RFP-073]|IQ Wave Record|Vnom<br>|✔️PASS<br>|
