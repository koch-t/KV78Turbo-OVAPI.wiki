# Documentatie OVapi

OVapi is een REST API voor actuele reisinformatie in het stad/streekvervoer van Nederland.

### Timingpointcode
Een timingpointcode is analoog aan een haltebord, elk geel haltebord in Nederland heeft een uniek nummer. Het zogenaamde TimingPointCode. 
Het opvragen van passages bij OVapi gaat door een request te maken voor kv78turbo.ovapi.nl/tpc/$tpc voor $tpc. 
Meerdere haltes is ook mogelijk, deze dienen komma gescheiden te worden opgegeven, bijvoorbeeld kv78turbo.ovapi.nl/tpc/$tpc1,$tpc2,$tpc3

**Uitvoer**
`{

    "074111": {
        "Passes": {
            "GVB_95104_5_621_0": {
                "TransportType": "TRAM", //TransportType TRAM|BUS|BOAT|TRAIN|METRO
                "DestinationName50": "A'veen Binnenhof", //Naam bestemming in 50 karakters
                "Longitude": 4.8688099, //Breedtegraad WGS84
                "TimingPointCode": "074111", //Timingpointcode van halte
                "WheelChairAccessible": "UNKNOWN", //Toegangkelijkheid voor rolstoelen UNKNOWN|ACCESSIBLE|INACCESSIBLE
                "LineName": "A'veen Binnenhof - Centraal Station", //Naam van lijn
                "ExpectedDepartureTime": "2012-06-02T00:09:12", //Verwachte vertrektijd in ISO8601
                "UserStopOrderNumber": 19, //Geeft aan hoeveelste stop van route
                "TimingPointName": "De Boelelaan/VU", //Naam van halte
                "LinePlanningNumber": "5", //Systeemlijnnummer
                "TimingPointDataOwnerCode": "ALGEMEEN", //Dataintegrator
                "TimingPointTown": "Amsterdam", //Plaatsnaam van halte
                "UserStopCode": "074111", //TimingPointCode voor intern gebruik
                "JourneyStopType": "INTERMEDIATE", //indicatie fase in route START|INTERMEDIATE|LAST 
                "TargetDepartureTime": "2012-06-02T00:09:12", //Geplande vertrektijd in ISO8601
                "ExpectedArrivalTime": "2012-06-02T00:08:54", //Verwachte aankomsttijd in ISO8601
                "IsTimingStop": false, //Tijdhalte. Indien true, mag er niet te vroeg vertrokken worden.
                "DataOwnerCode": "GVB", //Eigenaar van data. Voor enumeraties zie BISON tabel E1
                "FortifyOrderNumber": 0, //Indicatie of dit een versterkingsrit is.
                "JourneyNumber": 621, //Ritnummer
                "LocalServiceLevelCode": "95104", //Geldigheidsvector, wijst naar geldigheid.
                "LineDirection": "2", //Rijrichting.
                "Latitude": 52.3345478, //Lengtegraad halte, WGS84
                "LinePublicNumber": "5", //Lijnnummer wat word gebruikt naar passagiers.
                "DestinationCode": "AVN", //Bestemmingscode voor intern gebruik.
                "OperationDate": "2012-06-01", //Dag in dienstregeling.
                "SideCode": "-", //Perron
                "ProductFormulaType": 0, //Productformula van lijn, zoals R-NET, Zie BISON tabel E10
                "StopAreaCode": null, //Verwijst naar gebied
                "TripStopStatus": "PLANNED", //Indicatie status PLANNED|UNKNOWN|DRIVING|PASSED|CANCEL
                "TargetArrivalTime": "2012-06-02T00:08:54" //Geplande aankomsttijd in ISO8601
            },
            "GVB_95104_5_617_0": { … },
            "GVB_95104_5_636_0": { … },
            "GVB_95104_5_625_0": { … },
            "GVB_95104_5_613_0": { … },
            "GVB_95104_5_631_0": { … }
        },
        "GeneralMessages": { }, //Onbekend
        "Stop": { //Metadeta van gevraagde halte.
            "Longitude": 4.8688099, //Breedtegraad WGS84
            "Latitude": 52.3345478, //Lengtegraad WGS84
            "TimingPointName": "De Boelelaan/VU", //Naam halte
            "StopAreaCode": null, //StopAreaCode zou de primary key moeten zijn voor complete halte
            "TimingPointTown": "Amsterdam" //Plaatsnaam
        }
    }
}`
### StopAreaCode
Een stoparea is een verzameling van timingpointcodes ronde dezelfde plek. Het opvragen van passages bij OVapi gaat door een request te maken voor kv78turbo.ovapi.nl/stopareacode/$stopareacode voor $stopareacode. Meerdere stopareacodes gaat middel van een komma gescheiden url, bijvoorbeeld. kv78turbo.ovapi.nl/stopareacode/$stopareacode1,$stopareacode2,$stopareacode3
Uitvoer is een dicationary met de timingpoints in de stoparea

`{

    "schns": {
        "57330620": { //uitvoer gelijk aan timingpointcode
            "Passes": { … }
        },
        "57332108": { … },
        "57332107": { … },
        "57330221": { … },
        "57330224": { … },
        "57330630": { … }
    }

}`

###