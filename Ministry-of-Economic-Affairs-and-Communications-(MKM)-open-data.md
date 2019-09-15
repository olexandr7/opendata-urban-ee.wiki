According to [MKM](https://www.mkm.ee/et/avaandmed), all the open data sets should be accessible on [opendata.riik.ee](https://opendata.riik.ee/en/andmehulgad/?organization=majandus-ja-kommunikatsiooniministeerium-mkm)

### Registry of Economic Activities

|Details|Values|
| --- | --- |
|Dataset storage| [Avaandmed_ettevotjad](https://mtr.mkm.ee/opendata/avaandmed_ettevotjad.xml)|
|Dataset description|[MTR](https://www.riha.ee/Infos%C3%BCsteemid/Vaata/mtr)| 
|Dataset schema| [Schema](https://mtr.mkm.ee/avaandmed/schema)| 
|Data format|.xml|
|Temporality|NA|
|Refresh rate|NA|



### Estonian National Register of Buildings

The purpose of maintaining the register is to gather, store and disclose information on buildings under construction and in use. The data are mainly provided by local authorities and maintained by the Ministry of Economic Affairs and Communications.

**Description**: EHR offers multiple denormalized datasets that could be merged together using provided ER diagrams.

**Datasets list**: Addresses, Building and address relationship, Building and cadastre relationship,  Building uses, 
Components of building, Space form of building, Building access points, Building technical specifications, Buildings, 
Classifications of the building register (KL), Authorized buildings, Premises authorized for construction and use, 
Energy markings for the building, Consumables (KL), Cadastral units, KL technical data

|Details|Values|
| --- | --- |
|Dataset storage| [Ehitisregistri_avaandmed (->go to Aruanded)](https://avaandmed.ehr.ee/)| 
|Dataset description|[EHR](https://www.riha.ee/Infos%C3%BCsteemid/Vaata/ehr)| 
|Dataset schema| [Avaandmed - seoste kirjeldus](https://avaandmed.ehr.ee/VL_Aruanded_1_TDM.pdf)| 
|Dataset schema| [Ehitus- ja kasutusloa saanud ehitised](https://avaandmed.ehr.ee/VL_Aruanded_2_ehitised_TDM.pdf)| 
|Dataset schema| [Ehitus- ja kasutusloa saanud ruumid](https://avaandmed.ehr.ee/VL_Aruanded_3_ruumid_TDM.pdf)| 
|Data format|.csv|
|Temporality|from 1994|
|Refresh rate|daily|

## Road Administration (Maanteeamet)

### [Traffic Management Information System](https://www.liiklusvalve.ee/Users/Tara)

The purpose of the Traffic Management Information System (JVIS) is the electronic storage, systematization, exchange of reports between the relevant authorities and the preparation of reports and analyses based on these data. The data providers in the information system are the Police and Border Guard Board, the Labor Inspectorate, the Road Administration and the Ministry of Economic Affairs and Communications.

|Details|Values|
| --- | --- |
|Dataset storage| [JVIS avaandmed](https://www.liiklusvalve.ee/report/cvs)|
|Dataset description| [JVIS Guide](https://www.liiklusvalve.ee/avaandmed/struktuur.pdf)| 
|Dataset schema|...|
|Data format|.csv|
|Temporality|from 2011|
|Refresh rate|quarterly|


### Road Traffic Accident Database (MALIS)

**Fileds**: Case No; Date; Vehicles; Persons; Fatal; Injured; County; Municipality; Settlement; Bus Attendance; Cyclist Attendance; Truck Attendance; Lon; Lat; [2]; Lighting [1]; Lighting [2]; Road Type [1]; Road Type [2]; Road No.; Road km; GPSX; GPSY; Settlement; Street; Crossing Street; House No; ]; Road element [2]; Road structure [1]; Road structure [2]; Curvature of the road;

|Details|Values|
| --- | --- |
|Dataset storage| [MALIS avaandmed](https://github.com/maanteeamet/opendata/tree/master/MALIS)|
|Dataset schema| NA|
|Dataset description|[MALIS](https://www.riha.ee/Infos%C3%BCsteemid/Vaata/malis)|
|Classifiers - brakes and emissions| [LIIKLUSREGISTER](https://github.com/maanteeamet/opendata/tree/master/LIIKLUSREGISTER) 
|Data model|...|
|Data format|.csv|
|Temporality|NA|
|Refresh rate|NA, once so far|


### [Public Transport Information System ÜTRIS](https://www.mnt.ee/et/uhistransport/uhistranspordi-infosusteem)

**Description**: Open dataset contains 7 files - agency.txt, calendar.txt, calendar_dates.txt, feed_info.txt, routes.txt
stop_times.txt, stops.txt, trips.txt

|Details|Values|
| --- | --- |
|Dataset storage| [peatus.ee](http://www.peatus.ee/gtfs/)|
|Dataset schema| [General Transit Feed Specification](https://developers.google.com/transit/gtfs/reference)|
|Dataset description|...|
|Data format|.txt|
|Temporality|NA|
|Refresh rate|NA|
