# dayout-cities

City data packs for the **Dayout** iPhone app. With a city's pack, Dayout computes walking, driving and public transit routes on the iPhone itself and runs private searches, without sending anyone what you search for or where you go.

## What's here

- `catalog.json`: the list of available cities. The app reads it from
  `https://raw.githubusercontent.com/toorulalo/dayout-cities/main/catalog.json`.
  Each city lists its files with their size and SHA-256; the app verifies every file before installing it.
- `catalog.signed`: the same list with a signature (Ed25519). Dayout 1.0 and later read this one and refuse a list that is not signed by the app's maker; `catalog.json` stays for reading.
- One folder per city (`mexico-city/`), with:
  - `walk.bin`: walking street network
  - `drive.bin`: driving street network
  - `places.bin`: places and streets for private search
  - `transit.json`: public transit (when the city has open GTFS data that may be redistributed)
- A file sits at `<city>/<first 8 hex digits of its SHA-256>/<file>`, so a file never changes under its address: a rebuilt file gets a new address and the catalog points to it. The first cities published keep their files directly in `<city>/`.

556 cities, 7.97 GB in total; 88 include public transit. Every pack has `walk.bin`, `drive.bin` and `places.bin`.

### North America (163)

| City | Country | Size | Transit |
|------|---------|------|---------|
| Acapulco (`acapulco`) | MX | 4.6 MB | no |
| Aguascalientes (`aguascalientes`) | MX | 7.4 MB | no |
| Albuquerque (`albuquerque`) | US | 17.6 MB | no |
| Anaheim & Orange County (`anaheim`) | US | 31.5 MB | no |
| Anchorage (`anchorage`) | US | 5.2 MB | no |
| Aruba (`aruba`) | AW | 1.5 MB | no |
| Atlanta (`atlanta`) | US | 52.6 MB | no |
| Austin (`austin`) | US | 27.7 MB | yes |
| Baltimore (`baltimore`) | US | 27.7 MB | no |
| Barbados (`barbados`) | BB | 3.5 MB | no |
| Boise (`boise`) | US | 12.6 MB | no |
| Boston (`boston`) | US | 49.9 MB | yes |
| Buffalo & Niagara Falls (`buffalo`) | US | 18.8 MB | no |
| Calgary (`calgary`) | CA | 23.8 MB | no |
| Campeche (`campeche`) | MX | 1.5 MB | no |
| Cancún (`cancun`) | MX | 4.6 MB | no |
| Celaya (`celaya`) | MX | 4.2 MB | no |
| Charleston (`charleston`) | US | 8.1 MB | no |
| Charlotte (`charlotte`) | US | 34.5 MB | no |
| Chetumal & Bacalar (`chetumal`) | MX | 1.4 MB | no |
| Chicago (`chicago`) | US | 64.4 MB | yes |
| Chihuahua (`chihuahua`) | MX | 7.5 MB | no |
| Chilpancingo (`chilpancingo`) | MX | 2.0 MB | no |
| Cincinnati (`cincinnati`) | US | 27.6 MB | no |
| Ciudad Juárez & El Paso (`ciudad-juarez`) | MX | 21.4 MB | no |
| Ciudad Obregón (`ciudad-obregon`) | MX | 2.3 MB | no |
| Ciudad Victoria (`ciudad-victoria`) | MX | 2.1 MB | no |
| Ciudad del Carmen (`ciudad-del-carmen`) | MX | 0.7 MB | no |
| Cleveland (`cleveland`) | US | 29.4 MB | yes |
| Coatzacoalcos (`coatzacoalcos`) | MX | 3.2 MB | no |
| Colima (`colima`) | MX | 3.5 MB | no |
| Columbus (`columbus`) | US | 28.2 MB | no |
| Cuernavaca (`cuernavaca`) | MX | 11.9 MB | no |
| Culiacán (`culiacan`) | MX | 5.6 MB | no |
| Curaçao (`curacao`) | CW | 2.6 MB | no |
| Dallas–Fort Worth (`dallas`) | US | 63.8 MB | no |
| Denver (`denver`) | US | 62.0 MB | no |
| Detroit (`detroit`) | US | 64.2 MB | yes |
| Durango (`durango`) | MX | 4.1 MB | no |
| Edmonton (`edmonton`) | CA | 20.8 MB | no |
| Ensenada (`ensenada`) | MX | 2.7 MB | no |
| Fort Lauderdale (`fort-lauderdale`) | US | 33.8 MB | no |
| Guadalajara (`guadalajara`) | MX | 24.2 MB | no |
| Guanajuato (`guanajuato`) | MX | 2.1 MB | no |
| Guatemala City (`guatemala-city`) | GT | 11.8 MB | no |
| Halifax (`halifax`) | CA | 4.8 MB | no |
| Hamilton (`hamilton`) | CA | 10.2 MB | no |
| Hartford (`hartford`) | US | 11.4 MB | yes |
| Havana (`havana`) | CU | 6.7 MB | no |
| Hermosillo (`hermosillo`) | MX | 5.4 MB | no |
| Honolulu (`honolulu`) | US | 6.9 MB | no |
| Houston (`houston`) | US | 63.6 MB | no |
| Huatulco (`huatulco`) | MX | 0.4 MB | no |
| Indianapolis (`indianapolis`) | US | 33.8 MB | no |
| Irapuato & Salamanca (`irapuato`) | MX | 4.2 MB | no |
| Ixtapa-Zihuatanejo (`zihuatanejo`) | MX | 1.1 MB | no |
| Jacksonville (`jacksonville`) | US | 19.0 MB | no |
| Kansas City (`kansas-city`) | US | 32.2 MB | no |
| Kingston (`kingston`) | JM | 3.6 MB | no |
| La Paz, Baja California Sur (`la-paz-mx`) | MX | 1.7 MB | no |
| Las Vegas (`las-vegas`) | US | 29.4 MB | yes |
| León (`leon`) | MX | 10.3 MB | no |
| Los Angeles (`los-angeles`) | US | 59.6 MB | yes |
| Los Cabos (`los-cabos`) | MX | 2.5 MB | no |
| Los Mochis (`los-mochis`) | MX | 1.9 MB | no |
| Louisville (`louisville`) | US | 17.9 MB | no |
| Managua (`managua`) | NI | 5.5 MB | no |
| Manzanillo (`manzanillo`) | MX | 1.6 MB | no |
| Matamoros & Brownsville (`matamoros`) | MX | 5.4 MB | no |
| Maui (`maui`) | US | 2.2 MB | no |
| Mazatlán (`mazatlan`) | MX | 2.6 MB | no |
| Memphis (`memphis`) | US | 15.7 MB | no |
| Mexicali (`mexicali`) | MX | 6.5 MB | no |
| Mexico City (`mexico-city`) | MX | 61.8 MB | yes |
| Miami (`miami`) | US | 12.1 MB | yes |
| Milwaukee (`milwaukee`) | US | 28.7 MB | no |
| Minneapolis–Saint Paul (`minneapolis`) | US | 53.7 MB | no |
| Monclova (`monclova`) | MX | 2.4 MB | no |
| Montego Bay (`montego-bay`) | JM | 1.1 MB | no |
| Monterrey (`monterrey`) | MX | 26.6 MB | no |
| Montreal (`montreal`) | CA | 52.9 MB | no |
| Morelia (`morelia`) | MX | 7.3 MB | no |
| Mérida (`merida`) | MX | 9.2 MB | no |
| Nashville (`nashville`) | US | 20.2 MB | no |
| Nassau (`nassau`) | BS | 2.0 MB | no |
| New Orleans (`new-orleans`) | US | 9.2 MB | no |
| New York (`new-york`) | US | 65.6 MB | yes |
| Nogales (`nogales`) | MX | 2.0 MB | no |
| Norfolk & Virginia Beach (`norfolk`) | US | 16.2 MB | yes |
| Nuevo Laredo & Laredo (`nuevo-laredo`) | MX | 5.5 MB | no |
| Oakland & East Bay (`oakland`) | US | 20.1 MB | yes |
| Oaxaca (`oaxaca`) | MX | 6.4 MB | no |
| Oklahoma City (`oklahoma-city`) | US | 18.9 MB | no |
| Omaha (`omaha`) | US | 12.2 MB | no |
| Orizaba & Córdoba (`orizaba`) | MX | 3.7 MB | no |
| Orlando (`orlando`) | US | 23.4 MB | yes |
| Ottawa (`ottawa`) | CA | 19.5 MB | no |
| Pachuca (`pachuca`) | MX | 5.8 MB | no |
| Panama City (`panama-city`) | PA | 6.0 MB | no |
| Philadelphia (`philadelphia`) | US | 57.0 MB | no |
| Phoenix (`phoenix`) | US | 57.9 MB | no |
| Piedras Negras (`piedras-negras`) | MX | 1.9 MB | no |
| Pittsburgh (`pittsburgh`) | US | 24.1 MB | no |
| Playa del Carmen & Cozumel (`playa-del-carmen`) | MX | 2.1 MB | no |
| Port of Spain (`port-of-spain`) | TT | 3.1 MB | no |
| Portland (`portland`) | US | 35.9 MB | no |
| Providence (`providence`) | US | 11.1 MB | no |
| Puebla (`puebla`) | MX | 14.7 MB | no |
| Puerto Escondido (`puerto-escondido`) | MX | 0.8 MB | no |
| Puerto Vallarta (`puerto-vallarta`) | MX | 3.5 MB | no |
| Punta Cana (`punta-cana`) | DO | 1.6 MB | no |
| Quebec City (`quebec`) | CA | 9.3 MB | yes |
| Querétaro (`queretaro`) | MX | 12.2 MB | no |
| Raleigh–Durham (`raleigh`) | US | 29.8 MB | no |
| Reno (`reno`) | US | 8.1 MB | no |
| Reynosa & McAllen (`reynosa`) | MX | 13.4 MB | no |
| Richmond (`richmond`) | US | 20.1 MB | no |
| Riverside & San Bernardino (`riverside`) | US | 17.5 MB | no |
| Sacramento (`sacramento`) | US | 24.9 MB | yes |
| Salt Lake City (`salt-lake-city`) | US | 28.7 MB | no |
| Saltillo (`saltillo`) | MX | 5.7 MB | no |
| San Antonio (`san-antonio`) | US | 25.3 MB | no |
| San Cristóbal de las Casas (`san-cristobal`) | MX | 2.2 MB | no |
| San Diego (`san-diego`) | US | 26.5 MB | yes |
| San Francisco (`san-francisco`) | US | 10.2 MB | yes |
| San Jose, California (`san-jose`) | US | 37.2 MB | no |
| San José, Costa Rica (`san-jose-cr`) | CR | 9.9 MB | no |
| San Juan (`san-juan`) | PR | 12.1 MB | no |
| San Luis Potosí (`san-luis-potosi`) | MX | 8.5 MB | no |
| San Miguel de Allende (`san-miguel-de-allende`) | MX | 1.9 MB | no |
| San Pedro Sula (`san-pedro-sula`) | HN | 4.3 MB | no |
| San Salvador (`san-salvador`) | SV | 7.2 MB | no |
| Santiago de los Caballeros (`santiago-do`) | DO | 4.7 MB | no |
| Santo Domingo (`santo-domingo`) | DO | 11.8 MB | no |
| Savannah (`savannah`) | US | 10.7 MB | no |
| Seattle (`seattle`) | US | 49.7 MB | yes |
| St. Louis (`st-louis`) | US | 31.3 MB | yes |
| Tampa Bay (`tampa`) | US | 35.1 MB | no |
| Tampico (`tampico`) | MX | 3.1 MB | no |
| Tapachula (`tapachula`) | MX | 2.4 MB | no |
| Tegucigalpa (`tegucigalpa`) | HN | 4.1 MB | no |
| Tehuacán (`tehuacan`) | MX | 2.6 MB | no |
| Tepic (`tepic`) | MX | 3.1 MB | no |
| Tijuana (`tijuana`) | MX | 10.5 MB | no |
| Tlaxcala (`tlaxcala`) | MX | 5.8 MB | no |
| Toluca (`toluca`) | MX | 14.2 MB | no |
| Toronto (`toronto`) | CA | 32.6 MB | yes |
| Torreón (`torreon`) | MX | 8.1 MB | no |
| Tucson (`tucson`) | US | 19.9 MB | no |
| Tulum (`tulum`) | MX | 0.5 MB | no |
| Tuxtla Gutiérrez (`tuxtla-gutierrez`) | MX | 4.2 MB | no |
| Uruapan (`uruapan`) | MX | 2.0 MB | no |
| Valladolid & Chichén Itzá (`valladolid-mx`) | MX | 1.0 MB | no |
| Vancouver (`vancouver`) | CA | 35.3 MB | no |
| Veracruz (`veracruz`) | MX | 5.2 MB | no |
| Victoria (`victoria`) | CA | 5.0 MB | yes |
| Villahermosa (`villahermosa`) | MX | 2.9 MB | no |
| Washington, D.C. (`washington`) | US | 59.9 MB | no |
| West Palm Beach (`west-palm-beach`) | US | 20.9 MB | no |
| Winnipeg (`winnipeg`) | CA | 12.3 MB | no |
| Xalapa (`xalapa`) | MX | 4.3 MB | no |
| Zacatecas (`zacatecas`) | MX | 3.2 MB | no |
| Zamora (`zamora`) | MX | 2.2 MB | no |

### South America (56)

| City | Country | Size | Transit |
|------|---------|------|---------|
| Arequipa (`arequipa`) | PE | 6.9 MB | no |
| Asunción (`asuncion`) | PY | 12.1 MB | no |
| Bariloche (`bariloche`) | AR | 1.3 MB | no |
| Barranquilla (`barranquilla`) | CO | 5.4 MB | no |
| Belo Horizonte (`belo-horizonte`) | BR | 20.5 MB | yes |
| Belém (`belem`) | BR | 4.5 MB | no |
| Bogotá (`bogota`) | CO | 23.7 MB | no |
| Brasília (`brasilia`) | BR | 17.8 MB | no |
| Bucaramanga (`bucaramanga`) | CO | 4.0 MB | no |
| Buenos Aires (`buenos-aires`) | AR | 41.2 MB | yes |
| Cali (`cali`) | CO | 9.3 MB | no |
| Campinas (`campinas`) | BR | 14.6 MB | no |
| Caracas (`caracas`) | VE | 6.0 MB | no |
| Cartagena (`cartagena`) | CO | 3.9 MB | no |
| Cochabamba (`cochabamba`) | BO | 10.2 MB | yes |
| Concepción (`concepcion`) | CL | 4.5 MB | no |
| Cuenca (`cuenca`) | EC | 5.1 MB | no |
| Curitiba (`curitiba`) | BR | 15.1 MB | no |
| Cusco (`cusco`) | PE | 3.0 MB | no |
| Córdoba, Argentina (`cordoba-ar`) | AR | 7.8 MB | no |
| Cúcuta (`cucuta`) | CO | 3.4 MB | no |
| Florianópolis (`florianopolis`) | BR | 6.1 MB | no |
| Fortaleza (`fortaleza`) | BR | 13.2 MB | no |
| Goiânia (`goiania`) | BR | 12.5 MB | no |
| Guayaquil (`guayaquil`) | EC | 8.1 MB | no |
| Iguazu Falls (`iguazu`) | BR | 3.1 MB | no |
| La Paz (`la-paz`) | BO | 12.7 MB | yes |
| La Plata (`la-plata`) | AR | 3.0 MB | no |
| La Serena & Coquimbo (`la-serena`) | CL | 3.4 MB | no |
| Lima (`lima`) | PE | 32.0 MB | no |
| Manaus (`manaus`) | BR | 6.0 MB | no |
| Mar del Plata (`mar-del-plata`) | AR | 2.5 MB | no |
| Maracaibo (`maracaibo`) | VE | 5.4 MB | no |
| Medellín (`medellin`) | CO | 12.0 MB | no |
| Mendoza (`mendoza`) | AR | 5.6 MB | no |
| Montevideo (`montevideo`) | UY | 5.7 MB | no |
| Natal (`natal`) | BR | 6.5 MB | no |
| Pereira & Coffee Region (`pereira`) | CO | 7.4 MB | no |
| Porto Alegre (`porto-alegre`) | BR | 11.5 MB | yes |
| Punta del Este (`punta-del-este`) | UY | 1.4 MB | no |
| Quito (`quito`) | EC | 14.3 MB | no |
| Recife (`recife`) | BR | 11.7 MB | no |
| Rio de Janeiro (`rio-de-janeiro`) | BR | 15.7 MB | yes |
| Rosario (`rosario`) | AR | 5.5 MB | no |
| Salta (`salta`) | AR | 3.3 MB | no |
| Salvador (`salvador`) | BR | 9.6 MB | no |
| San Miguel de Tucumán (`tucuman`) | AR | 3.3 MB | no |
| Santa Cruz de la Sierra (`santa-cruz`) | BO | 9.9 MB | no |
| Santa Marta (`santa-marta`) | CO | 1.6 MB | no |
| Santiago (`santiago`) | CL | 28.7 MB | no |
| Santos & Guarujá (`santos`) | BR | 2.5 MB | no |
| São Paulo (`sao-paulo`) | BR | 42.5 MB | no |
| Trujillo (`trujillo`) | PE | 3.7 MB | no |
| Valencia, Venezuela (`valencia-ve`) | VE | 4.9 MB | no |
| Valparaíso (`valparaiso`) | CL | 6.6 MB | no |
| Vitória (`vitoria`) | BR | 6.7 MB | no |

### Europe (151)

| City | Country | Size | Transit |
|------|---------|------|---------|
| A Coruña (`a-coruna`) | ES | 5.2 MB | no |
| Alicante (`alicante`) | ES | 10.4 MB | no |
| Amsterdam (`amsterdam`) | NL | 13.1 MB | yes |
| Antwerp (`antwerp`) | BE | 9.6 MB | no |
| Athens (`athens`) | GR | 17.8 MB | yes |
| Barcelona (`barcelona`) | ES | 15.2 MB | yes |
| Bari (`bari`) | IT | 5.1 MB | no |
| Basel (`basel`) | CH | 11.0 MB | no |
| Belfast (`belfast`) | GB | 10.9 MB | no |
| Belgrade (`belgrade`) | RS | 13.0 MB | yes |
| Bergen (`bergen`) | NO | 9.9 MB | yes |
| Berlin (`berlin`) | DE | 52.8 MB | yes |
| Bern (`bern`) | CH | 10.8 MB | no |
| Bilbao (`bilbao`) | ES | 12.2 MB | yes |
| Birmingham (`birmingham`) | GB | 32.1 MB | no |
| Bologna (`bologna`) | IT | 6.9 MB | no |
| Bordeaux (`bordeaux`) | FR | 15.5 MB | no |
| Bratislava (`bratislava`) | SK | 10.3 MB | no |
| Bremen (`bremen`) | DE | 10.4 MB | no |
| Brighton (`brighton`) | GB | 6.0 MB | no |
| Bristol (`bristol`) | GB | 18.8 MB | no |
| Brno (`brno`) | CZ | 8.9 MB | no |
| Bruges & Ghent (`bruges`) | BE | 12.3 MB | no |
| Brussels (`brussels`) | BE | 29.1 MB | yes |
| Bucharest (`bucharest`) | RO | 11.0 MB | no |
| Budapest (`budapest`) | HU | 15.3 MB | yes |
| Cambridge (`cambridge`) | GB | 6.7 MB | no |
| Cardiff (`cardiff`) | GB | 10.3 MB | no |
| Catania (`catania`) | IT | 6.0 MB | no |
| Chișinău (`chisinau`) | MD | 9.2 MB | no |
| Cluj-Napoca (`cluj`) | RO | 3.1 MB | no |
| Cologne (`cologne`) | DE | 28.8 MB | yes |
| Copenhagen & Malmö (`copenhagen`) | DK | 26.2 MB | no |
| Cork (`cork`) | IE | 9.8 MB | yes |
| Cádiz & Jerez (`cadiz`) | ES | 4.9 MB | yes |
| Córdoba (`cordoba`) | ES | 2.6 MB | no |
| Dresden (`dresden`) | DE | 15.6 MB | yes |
| Dublin (`dublin`) | IE | 18.1 MB | yes |
| Dubrovnik (`dubrovnik`) | HR | 0.9 MB | no |
| Düsseldorf (`dusseldorf`) | DE | 38.8 MB | yes |
| Edinburgh (`edinburgh`) | GB | 15.8 MB | no |
| Eindhoven (`eindhoven`) | NL | 12.4 MB | yes |
| Faro & Algarve (`faro`) | PT | 7.9 MB | no |
| Florence (`florence`) | IT | 5.6 MB | yes |
| Frankfurt (`frankfurt`) | DE | 29.2 MB | yes |
| Gdańsk (`gdansk`) | PL | 17.6 MB | yes |
| Geneva (`geneva`) | CH | 12.0 MB | no |
| Genoa (`genoa`) | IT | 6.3 MB | no |
| Glasgow (`glasgow`) | GB | 21.9 MB | no |
| Gothenburg (`gothenburg`) | SE | 18.6 MB | no |
| Gran Canaria (`gran-canaria`) | ES | 8.8 MB | no |
| Granada (`granada`) | ES | 8.9 MB | no |
| Hamburg (`hamburg`) | DE | 39.2 MB | yes |
| Hanover (`hanover`) | DE | 13.7 MB | no |
| Helsinki (`helsinki`) | FI | 34.5 MB | yes |
| Heraklion (`heraklion`) | GR | 3.4 MB | no |
| Ibiza (`ibiza`) | ES | 3.2 MB | no |
| Innsbruck (`innsbruck`) | AT | 6.1 MB | no |
| Istanbul (`istanbul`) | TR | 24.0 MB | no |
| Kazan (`kazan`) | RU | 9.3 MB | no |
| Kharkiv (`kharkiv`) | UA | 9.1 MB | no |
| Kotor & Budva (`kotor`) | ME | 1.7 MB | no |
| Kraków (`krakow`) | PL | 27.1 MB | yes |
| Kyiv (`kyiv`) | UA | 27.5 MB | no |
| Lanzarote (`lanzarote`) | ES | 2.8 MB | no |
| Lausanne (`lausanne`) | CH | 8.6 MB | no |
| Leeds (`leeds`) | GB | 28.7 MB | no |
| Leipzig (`leipzig`) | DE | 11.4 MB | yes |
| Lille (`lille`) | FR | 24.4 MB | no |
| Limassol (`limassol`) | CY | 5.0 MB | no |
| Lisbon (`lisbon`) | PT | 17.7 MB | yes |
| Liverpool (`liverpool`) | GB | 23.8 MB | no |
| Ljubljana (`ljubljana`) | SI | 9.6 MB | no |
| London (`london`) | GB | 74.0 MB | yes |
| Luxembourg (`luxembourg`) | LU | 7.8 MB | no |
| Lviv (`lviv`) | UA | 8.3 MB | no |
| Lyon (`lyon`) | FR | 25.7 MB | no |
| Madeira (`madeira`) | PT | 5.1 MB | no |
| Madrid (`madrid`) | ES | 24.4 MB | yes |
| Malta (`malta`) | MT | 4.6 MB | no |
| Manchester (`manchester`) | GB | 40.9 MB | yes |
| Marbella (`marbella`) | ES | 2.6 MB | no |
| Marseille (`marseille`) | FR | 19.5 MB | no |
| Milan (`milan`) | IT | 18.1 MB | yes |
| Minsk (`minsk`) | BY | 22.4 MB | no |
| Montpellier (`montpellier`) | FR | 10.3 MB | no |
| Moscow (`moscow`) | RU | 67.7 MB | no |
| Munich (`munich`) | DE | 20.3 MB | yes |
| Murcia (`murcia`) | ES | 6.7 MB | no |
| Mykonos (`mykonos`) | GR | 0.5 MB | no |
| Málaga (`malaga`) | ES | 9.9 MB | no |
| Nantes (`nantes`) | FR | 13.5 MB | no |
| Naples (`naples`) | IT | 14.0 MB | no |
| Newcastle upon Tyne (`newcastle`) | GB | 16.9 MB | no |
| Nice (`nice`) | FR | 12.8 MB | no |
| Nicosia (`nicosia`) | CY | 7.1 MB | yes |
| Nottingham (`nottingham`) | GB | 13.6 MB | no |
| Nuremberg (`nuremberg`) | DE | 14.8 MB | yes |
| Odesa (`odesa`) | UA | 4.8 MB | no |
| Oslo (`oslo`) | NO | 24.5 MB | yes |
| Oviedo & Gijón (`oviedo`) | ES | 8.7 MB | yes |
| Oxford (`oxford`) | GB | 7.4 MB | yes |
| Palermo (`palermo`) | IT | 4.9 MB | no |
| Palma de Mallorca (`palma`) | ES | 7.3 MB | yes |
| Pamplona (`pamplona`) | ES | 5.4 MB | no |
| Paris (`paris`) | FR | 62.7 MB | yes |
| Porto (`porto`) | PT | 19.3 MB | no |
| Poznań (`poznan`) | PL | 13.2 MB | no |
| Prague (`prague`) | CZ | 20.5 MB | yes |
| Reykjavík (`reykjavik`) | IS | 4.7 MB | no |
| Rhodes (`rhodes`) | GR | 3.5 MB | no |
| Riga (`riga`) | LV | 14.4 MB | yes |
| Rome (`rome`) | IT | 18.7 MB | yes |
| Rotterdam & The Hague (`rotterdam`) | NL | 40.7 MB | yes |
| Saint Petersburg (`saint-petersburg`) | RU | 44.0 MB | no |
| Salamanca (`salamanca`) | ES | 4.9 MB | no |
| Salzburg (`salzburg`) | AT | 9.6 MB | no |
| San Sebastián (`san-sebastian`) | ES | 6.1 MB | no |
| Santander (`santander`) | ES | 5.1 MB | yes |
| Santiago de Compostela (`santiago-de-compostela`) | ES | 5.6 MB | no |
| Santorini (`santorini`) | GR | 0.7 MB | no |
| Sarajevo (`sarajevo`) | BA | 4.1 MB | no |
| Seville (`seville`) | ES | 10.4 MB | no |
| Sheffield (`sheffield`) | GB | 13.4 MB | no |
| Skopje (`skopje`) | MK | 3.8 MB | no |
| Sochi (`sochi`) | RU | 5.1 MB | no |
| Sofia (`sofia`) | BG | 13.2 MB | no |
| Split (`split`) | HR | 3.1 MB | no |
| Stockholm (`stockholm`) | SE | 25.8 MB | no |
| Strasbourg (`strasbourg`) | FR | 9.6 MB | no |
| Stuttgart (`stuttgart`) | DE | 34.6 MB | yes |
| Tallinn (`tallinn`) | EE | 9.1 MB | no |
| Tenerife (`tenerife`) | ES | 11.6 MB | yes |
| Thessaloniki (`thessaloniki`) | GR | 8.6 MB | no |
| Tirana (`tirana`) | AL | 5.4 MB | yes |
| Toledo (`toledo`) | ES | 2.4 MB | no |
| Toulouse (`toulouse`) | FR | 19.8 MB | no |
| Turin (`turin`) | IT | 15.2 MB | no |
| Utrecht (`utrecht`) | NL | 14.8 MB | yes |
| Valencia (`valencia`) | ES | 17.5 MB | no |
| Valladolid (`valladolid`) | ES | 3.9 MB | no |
| Venice (`venice`) | IT | 3.0 MB | yes |
| Verona (`verona`) | IT | 6.7 MB | no |
| Vienna (`vienna`) | AT | 17.5 MB | yes |
| Vigo (`vigo`) | ES | 7.8 MB | no |
| Vilnius (`vilnius`) | LT | 9.2 MB | no |
| Warsaw (`warsaw`) | PL | 44.3 MB | yes |
| Wrocław (`wroclaw`) | PL | 15.4 MB | no |
| Zagreb (`zagreb`) | HR | 14.0 MB | no |
| Zaragoza (`zaragoza`) | ES | 6.2 MB | no |
| Zurich (`zurich`) | CH | 38.0 MB | no |

### Asia (126)

| City | Country | Size | Transit |
|------|---------|------|---------|
| Abu Dhabi (`abu-dhabi`) | AE | 12.3 MB | no |
| Agra (`agra`) | IN | 5.7 MB | no |
| Ahmedabad (`ahmedabad`) | IN | 11.1 MB | no |
| Almaty (`almaty`) | KZ | 14.7 MB | no |
| Amman (`amman`) | JO | 16.4 MB | no |
| Amritsar (`amritsar`) | IN | 5.4 MB | no |
| Ankara (`ankara`) | TR | 14.8 MB | no |
| Antalya (`antalya`) | TR | 7.6 MB | yes |
| Aqaba & Eilat (`aqaba`) | JO | 1.2 MB | no |
| Astana (`astana`) | KZ | 6.3 MB | no |
| Baghdad (`baghdad`) | IQ | 16.9 MB | no |
| Baku (`baku`) | AZ | 16.0 MB | no |
| Bali (`bali`) | ID | 11.8 MB | no |
| Bandar Seri Begawan (`brunei`) | BN | 3.1 MB | no |
| Bandung (`bandung`) | ID | 20.5 MB | no |
| Bangkok (`bangkok`) | TH | 50.2 MB | yes |
| Beirut (`beirut`) | LB | 5.8 MB | no |
| Bengaluru (`bengaluru`) | IN | 40.5 MB | no |
| Bishkek (`bishkek`) | KG | 5.6 MB | no |
| Bodrum (`bodrum`) | TR | 1.4 MB | no |
| Bursa (`bursa`) | TR | 8.0 MB | no |
| Busan (`busan`) | KR | 11.3 MB | no |
| Cappadocia (`cappadocia`) | TR | 1.7 MB | no |
| Cebu (`cebu`) | PH | 6.7 MB | no |
| Chandigarh (`chandigarh`) | IN | 7.2 MB | no |
| Chennai (`chennai`) | IN | 24.2 MB | no |
| Chiang Mai (`chiang-mai`) | TH | 13.2 MB | no |
| Chiba & Narita (`chiba`) | JP | 26.3 MB | no |
| Chittagong (`chittagong`) | BD | 3.5 MB | no |
| Colombo (`colombo`) | LK | 12.8 MB | no |
| Da Nang (`da-nang`) | VN | 8.3 MB | no |
| Daegu (`daegu`) | KR | 6.8 MB | no |
| Damascus (`damascus`) | SY | 5.8 MB | no |
| Dammam & Khobar (`dammam`) | SA | 9.2 MB | no |
| Davao (`davao`) | PH | 5.2 MB | no |
| Delhi (`delhi`) | IN | 34.2 MB | yes |
| Dhaka (`dhaka`) | BD | 12.9 MB | no |
| Doha (`doha`) | QA | 15.1 MB | no |
| Dubai (`dubai`) | AE | 22.6 MB | yes |
| Erbil (`erbil`) | IQ | 7.4 MB | no |
| Fukuoka (`fukuoka`) | JP | 19.8 MB | no |
| Goa (`goa`) | IN | 6.3 MB | no |
| Ha Long (`ha-long`) | VN | 2.0 MB | no |
| Haifa (`haifa`) | IL | 4.6 MB | no |
| Hanoi (`hanoi`) | VN | 45.1 MB | no |
| Hiroshima (`hiroshima`) | JP | 14.5 MB | no |
| Ho Chi Minh City (`ho-chi-minh-city`) | VN | 20.7 MB | no |
| Hong Kong (`hong-kong`) | HK | 19.1 MB | yes |
| Hue (`hue`) | VN | 3.6 MB | no |
| Hyderabad (`hyderabad`) | IN | 36.9 MB | no |
| Incheon (`incheon`) | KR | 7.4 MB | no |
| Isfahan (`isfahan`) | IR | 15.2 MB | no |
| Islamabad (`islamabad`) | PK | 16.2 MB | no |
| Izmir (`izmir`) | TR | 13.3 MB | no |
| Jaipur (`jaipur`) | IN | 19.4 MB | no |
| Jakarta (`jakarta`) | ID | 66.6 MB | no |
| Jeddah (`jeddah`) | SA | 10.9 MB | no |
| Jeju (`jeju`) | KR | 7.1 MB | no |
| Jerusalem (`jerusalem`) | IL | 8.3 MB | no |
| Johor Bahru (`johor-bahru`) | MY | 12.7 MB | no |
| Kaohsiung (`kaohsiung`) | TW | 15.4 MB | no |
| Karachi (`karachi`) | PK | 26.0 MB | no |
| Kathmandu (`kathmandu`) | NP | 10.2 MB | no |
| Ko Samui (`koh-samui`) | TH | 2.0 MB | no |
| Kobe (`kobe`) | JP | 14.1 MB | no |
| Kochi (`kochi`) | IN | 6.4 MB | no |
| Kolkata (`kolkata`) | IN | 32.4 MB | no |
| Kota Kinabalu (`kota-kinabalu`) | MY | 4.1 MB | no |
| Krabi (`krabi`) | TH | 1.0 MB | no |
| Kuala Lumpur (`kuala-lumpur`) | MY | 46.0 MB | yes |
| Kuwait City (`kuwait-city`) | KW | 11.5 MB | no |
| Kyoto (`kyoto`) | JP | 12.3 MB | no |
| Lahore (`lahore`) | PK | 20.5 MB | no |
| Langkawi (`langkawi`) | MY | 1.1 MB | no |
| Luang Prabang (`luang-prabang`) | LA | 0.5 MB | no |
| Lucknow (`lucknow`) | IN | 9.9 MB | no |
| Macau (`macau`) | MO | 1.5 MB | no |
| Makassar (`makassar`) | ID | 7.6 MB | no |
| Malacca (`malacca`) | MY | 5.5 MB | no |
| Malé (`male`) | MV | 0.3 MB | no |
| Manama (`manama`) | BH | 11.3 MB | no |
| Manila (`manila`) | PH | 37.7 MB | no |
| Mecca (`mecca`) | SA | 3.9 MB | no |
| Medan (`medan`) | ID | 12.5 MB | no |
| Medina (`medina`) | SA | 5.1 MB | no |
| Mumbai (`mumbai`) | IN | 8.0 MB | no |
| Muscat (`muscat`) | OM | 6.7 MB | no |
| Nagasaki (`nagasaki`) | JP | 5.9 MB | no |
| Nagoya (`nagoya`) | JP | 58.9 MB | no |
| Nara (`nara`) | JP | 17.5 MB | no |
| Nha Trang (`nha-trang`) | VN | 2.5 MB | no |
| Novosibirsk (`novosibirsk`) | RU | 8.5 MB | no |
| Okinawa (`okinawa`) | JP | 14.4 MB | no |
| Osaka (`osaka`) | JP | 32.1 MB | no |
| Pattaya (`pattaya`) | TH | 3.6 MB | no |
| Penang (`penang`) | MY | 14.7 MB | no |
| Phnom Penh (`phnom-penh`) | KH | 9.8 MB | no |
| Phuket (`phuket`) | TH | 4.4 MB | no |
| Pune (`pune`) | IN | 13.9 MB | no |
| Riyadh (`riyadh`) | SA | 26.1 MB | no |
| Saitama (`saitama`) | JP | 28.2 MB | no |
| Samarkand (`samarkand`) | UZ | 3.6 MB | no |
| Sapporo (`sapporo`) | JP | 21.6 MB | no |
| Sendai (`sendai`) | JP | 14.0 MB | no |
| Seoul (`seoul`) | KR | 34.2 MB | no |
| Siem Reap (`siem-reap`) | KH | 2.8 MB | no |
| Singapore (`singapore`) | SG | 20.3 MB | yes |
| Surabaya (`surabaya`) | ID | 17.3 MB | no |
| Suwon (`suwon`) | KR | 9.7 MB | no |
| Taichung (`taichung`) | TW | 21.3 MB | no |
| Tainan (`tainan`) | TW | 9.4 MB | no |
| Taipei (`taipei`) | TW | 25.9 MB | no |
| Tashkent (`tashkent`) | UZ | 16.6 MB | no |
| Tbilisi (`tbilisi`) | GE | 14.0 MB | no |
| Tehran (`tehran`) | IR | 29.2 MB | no |
| Tel Aviv (`tel-aviv`) | IL | 18.1 MB | no |
| Tokyo (`tokyo`) | JP | 41.6 MB | yes |
| Tokyo West (Tama) (`tokyo-west`) | JP | 36.0 MB | no |
| Ulaanbaatar (`ulaanbaatar`) | MN | 7.7 MB | no |
| Varanasi (`varanasi`) | IN | 8.1 MB | no |
| Vientiane (`vientiane`) | LA | 4.6 MB | no |
| Yangon (`yangon`) | MM | 11.2 MB | no |
| Yekaterinburg (`yekaterinburg`) | RU | 10.3 MB | no |
| Yerevan (`yerevan`) | AM | 8.6 MB | no |
| Yogyakarta (`yogyakarta`) | ID | 23.3 MB | no |
| Yokohama (`yokohama`) | JP | 30.9 MB | no |

### Africa (45)

| City | Country | Size | Transit |
|------|---------|------|---------|
| Abidjan (`abidjan`) | CI | 9.1 MB | no |
| Abuja (`abuja`) | NG | 11.7 MB | no |
| Accra (`accra`) | GH | 18.4 MB | no |
| Addis Ababa (`addis-ababa`) | ET | 12.2 MB | no |
| Agadir (`agadir`) | MA | 4.7 MB | no |
| Alexandria (`alexandria`) | EG | 13.0 MB | no |
| Algiers (`algiers`) | DZ | 11.4 MB | no |
| Antananarivo (`antananarivo`) | MG | 5.2 MB | no |
| Bamako (`bamako`) | ML | 11.5 MB | no |
| Cairo (`cairo`) | EG | 27.1 MB | no |
| Cape Town (`cape-town`) | ZA | 25.7 MB | no |
| Casablanca (`casablanca`) | MA | 11.6 MB | no |
| Cotonou (`cotonou`) | BJ | 4.4 MB | no |
| Dakar (`dakar`) | SN | 11.2 MB | no |
| Dar es Salaam (`dar-es-salaam`) | TZ | 20.8 MB | no |
| Douala (`douala`) | CM | 3.4 MB | no |
| Durban (`durban`) | ZA | 13.7 MB | no |
| Fez (`fes`) | MA | 4.2 MB | no |
| Harare (`harare`) | ZW | 5.4 MB | no |
| Hurghada (`hurghada`) | EG | 1.9 MB | no |
| Johannesburg (`johannesburg`) | ZA | 29.5 MB | no |
| Kampala (`kampala`) | UG | 13.1 MB | no |
| Kigali (`kigali`) | RW | 4.2 MB | no |
| Kinshasa (`kinshasa`) | CD | 8.6 MB | no |
| Kumasi (`kumasi`) | GH | 8.1 MB | no |
| Lagos (`lagos`) | NG | 17.4 MB | no |
| Lomé (`lome`) | TG | 5.7 MB | no |
| Luanda (`luanda`) | AO | 19.5 MB | no |
| Lusaka (`lusaka`) | ZM | 6.4 MB | no |
| Luxor (`luxor`) | EG | 2.8 MB | no |
| Maputo (`maputo`) | MZ | 8.6 MB | no |
| Marrakech (`marrakech`) | MA | 5.9 MB | no |
| Mauritius (`mauritius`) | MU | 6.9 MB | no |
| Mombasa (`mombasa`) | KE | 1.6 MB | no |
| Nairobi (`nairobi`) | KE | 16.2 MB | no |
| Ouagadougou (`ouagadougou`) | BF | 13.8 MB | no |
| Pretoria (`pretoria`) | ZA | 12.7 MB | no |
| Rabat (`rabat`) | MA | 6.2 MB | no |
| Sharm El Sheikh (`sharm-el-sheikh`) | EG | 1.1 MB | no |
| Tangier (`tangier`) | MA | 4.1 MB | no |
| Tripoli (`tripoli`) | LY | 8.9 MB | no |
| Tunis (`tunis`) | TN | 11.9 MB | no |
| Windhoek (`windhoek`) | NA | 2.0 MB | no |
| Yaoundé (`yaounde`) | CM | 6.5 MB | no |
| Zanzibar (`zanzibar`) | TZ | 5.4 MB | no |

### Oceania (15)

| City | Country | Size | Transit |
|------|---------|------|---------|
| Adelaide (`adelaide`) | AU | 20.1 MB | yes |
| Auckland (`auckland`) | NZ | 20.9 MB | no |
| Brisbane (`brisbane`) | AU | 30.6 MB | no |
| Cairns (`cairns`) | AU | 2.3 MB | no |
| Canberra (`canberra`) | AU | 11.1 MB | no |
| Christchurch (`christchurch`) | NZ | 10.0 MB | yes |
| Gold Coast (`gold-coast`) | AU | 8.3 MB | no |
| Hobart (`hobart`) | AU | 3.0 MB | no |
| Melbourne (`melbourne`) | AU | 63.9 MB | no |
| Nadi (`nadi`) | FJ | 0.8 MB | no |
| Perth (`perth`) | AU | 29.4 MB | no |
| Queenstown (`queenstown`) | NZ | 1.0 MB | yes |
| Sydney (`sydney`) | AU | 27.2 MB | yes |
| Tahiti (`tahiti`) | PF | 2.8 MB | no |
| Wellington (`wellington`) | NZ | 6.3 MB | no |

## How the packs are made

The street networks and places come from the OpenStreetMap planet file: each city is a rectangle cut out of it, small enough for the app to download the city's map in one go (at most 2,800 map tiles from zoom 10 to 14), and no two cities overlap. A pack is kept within what an iPhone handles comfortably (walking network 48 MB, driving network 30 MB, places 8 MB), so the largest metropolitan areas are cut around their center. Every file is checked the way the app checks it before it is published, and every published file is downloaded again and compared with the size and SHA-256 in the catalog.

## Data licenses and credits

- Street and place data © OpenStreetMap contributors, available under the Open Database License (ODbL): https://www.openstreetmap.org/copyright. The `.bin` files are derived databases of OpenStreetMap and are distributed under the same license.
- Public transit data comes from each city's open GTFS feed and keeps the license of its source; the credit is recorded in `catalog.json` (`source`) and shown in the app. Timetables are summarized as the lines, stops and frequencies of a typical weekday, Saturday and Sunday, so they are a guide, not a live schedule. Feeds marked "unofficial" or "community" are republished by third parties from the operator's open data. Where a source below says ODbL or CC BY-SA, that city's `transit.json` is an adapted version under that same license.
  - Adelaide: Adelaide Metro – Department for Infrastructure and Transport, South Australia (CC BY 4.0).
  - Amsterdam: OVapi (CC0), line shapes © OpenStreetMap contributors (ODbL).
  - Antalya: KentKart Antalya, community GTFS by Egezenn (CC0).
  - Athens: OASA, Athens Urban Transport Organization (data.gov.gr).
  - Austin: Capital Metro (CapMetro).
  - Bangkok: สำนักงานนโยบายและแผนการขนส่งและจราจร กระทรวงคมนาคม (CC BY 4.0).
  - Barcelona: TMB, AMB, FGC, TRAM, Renfe Rodalies.
  - Belgrade: Gradska uprava grada Beograda, Sekretarijat za javni prevoz, https://data.gov.rs/sr/datasets/gtfs/, downloaded 2026-12-25 (Serbian Open Data Licence, modified).
  - Belo Horizonte: SUMOB/BHTRANS, Prefeitura de Belo Horizonte (CC BY).
  - Bergen: Contains data under the Norwegian licence for Open Government data (NLOD) distributed by Entur.
  - Berlin: DELFI e.V., www.delfi.de (CC BY).
  - Bilbao: Bizkaibus, Diputación Foral de Bizkaia, data.ctb.eus (CC BY 4.0), Renfe Data, data.renfe.com (CC BY 4.0), Bilbobus, Ayuntamiento de Bilbao, data.ctb.eus (CC BY 4.0).
  - Boston: Data provided by MassDOT / MBTA.
  - Brussels: STIB-MIVB – Open Data (CC BY 4.0, modified), TEC – Open Data (CC BY 4.0, modified), NMBS/SNCB – Open Data (CC BY 4.0, modified).
  - Budapest: BKK Budapesti Közlekedési Központ.
  - Buenos Aires: Buenos Aires Data: Subte, Colectivos, Trenes Argentinos.
  - Chicago: Data provided by CTA.
  - Christchurch: Metro, Environment Canterbury (CC BY 4.0).
  - Cleveland: Data provided by GCRTA, Greater Cleveland Regional Transit Authority.
  - Cochabamba: Trufi Association, © OpenStreetMap contributors (ODbL).
  - Cologne: DELFI e.V., www.delfi.de (CC BY).
  - Cork: National Transport Authority, Ireland (CC BY 4.0, modified).
  - Cádiz & Jerez: Renfe Data, data.renfe.com (CC BY 4.0).
  - Delhi: Delhi Metro, Delhi buses and NCRTC via Open Transit Data Delhi.
  - Detroit: Detroit Department of Transportation, DDOT (CC0).
  - Dresden: DELFI e.V., www.delfi.de (CC BY).
  - Dubai: RTA Dubai (Dubai Pulse open data).
  - Dublin: National Transport Authority, Ireland (CC BY 4.0, modified).
  - Düsseldorf: DELFI e.V., www.delfi.de (CC BY).
  - Eindhoven: OVapi (CC0), line shapes © OpenStreetMap contributors (ODbL).
  - Florence: Autolinee Toscane (via BusOne).
  - Frankfurt: DELFI e.V., www.delfi.de (CC BY).
  - Gdańsk: Zarząd Transportu Miejskiego w Gdańsku (CC0), MZK Wejherowo (CC0), Polregio, GTFS by Mikołaj Kuranowski (CC0).
  - Hamburg: DELFI e.V., www.delfi.de (CC BY).
  - Hartford: CTtransit.
  - Helsinki: © HSL 2026 (CC BY 4.0, modified).
  - Hong Kong: Transport Department, Hong Kong SAR (DATA.GOV.HK).
  - Kraków: Źródło: ZTP w Krakowie - www.ztp.krakow.pl (CC BY 4.0, modified), Polregio, GTFS by Mikołaj Kuranowski (CC0).
  - Kuala Lumpur: Prasarana and KTMB via data.gov.my (CC BY 4.0).
  - La Paz: Mi Teleférico, Datos Bolivia (CC BY 4.0).
  - Las Vegas: RTC Southern Nevada.
  - Leipzig: DELFI e.V., www.delfi.de (CC BY).
  - Lisbon: Carris, Metropolitano de Lisboa, Carris Metropolitana, CP, Transtejo, Fertagus.
  - London: Bus Open Data Service, UK Department for Transport (OGL v3.0).
  - Los Angeles: LA Metro, LADOT, Big Blue Bus, Metrolink, OCTA.
  - Madrid: CRTM: Metro de Madrid, EMT, Metro Ligero, Cercanías.
  - Manchester: Contains Transport for Greater Manchester data (ODbL), OS data © Crown copyright and database right, public sector information (OGL v3.0), © OpenStreetMap contributors, Warrington's Own Buses (OGL v3.0), Transdev Blazefield (OGL v3.0).
  - Mexico City: GTFS estático de la Ciudad de México (SEMOVI / Datos Abiertos CDMX).
  - Miami: Miami-Dade Transit, City of Miami Beach, Tri-Rail, Brightline.
  - Milan: ATM / Comune di Milano (CC BY 4.0), Trenord.
  - Munich: DELFI e.V., www.delfi.de (CC BY).
  - New York: MTA, PATH, NYC Ferry, Staten Island Ferry.
  - Nicosia: Public Works Department, Ministry of Transport, Communications and Works, Cyprus (CC BY 4.0).
  - Norfolk & Virginia Beach: Hampton Roads Transit (HRT).
  - Nuremberg: DELFI e.V., www.delfi.de (CC BY).
  - Oakland & East Bay: AC Transit (CC BY 3.0), Bay Area Rapid Transit (BART).
  - Orlando: LYNX, SunRail.
  - Oslo: Contains data under the Norwegian licence for Open Government data (NLOD) distributed by Entur.
  - Oviedo & Gijón: Renfe Data, data.renfe.com (CC BY 4.0).
  - Oxford: Oxford Bus (OGL v3.0), Carousel Buses (OGL v3.0).
  - Palma de Mallorca: Consorci de Transports de Mallorca, CTM/TIB (CC BY 4.0).
  - Paris: Île-de-France Mobilités (ODbL).
  - Porto Alegre: EPTC, Prefeitura de Porto Alegre (CC BY).
  - Prague: ROPID / Pražská integrovaná doprava (PID) (CC BY 4.0).
  - Quebec City: Réseau de transport de la Capitale, RTC, Données Québec (CC BY 4.0), Société de transport de Lévis (CC BY 4.0).
  - Queenstown: Otago Regional Council (CC BY 4.0).
  - Riga: Rīgas satiksme, data.gov.lv (CC0), Pasažieru vilciens (Vivi), data.gov.lv (CC0).
  - Rio de Janeiro: Secretaria Municipal de Transportes do Rio de Janeiro (dados.mobilidade.rio).
  - Rome: Roma Servizi per la Mobilità (CC BY 3.0).
  - Rotterdam & The Hague: OVapi (CC0), line shapes © OpenStreetMap contributors (ODbL).
  - Sacramento: Sacramento Regional Transit (SacRT).
  - San Diego: San Diego Metropolitan Transit System (MTS).
  - San Francisco: SFMTA Muni, BART, Caltrain, Golden Gate Transit, SF Bay Ferry.
  - Santander: Renfe Data, data.renfe.com (CC BY 4.0).
  - Seattle: Transit scheduling, geographic, and real-time data provided by permission of King County.
  - Singapore: Unofficial Singapore GTFS by Vorld, weekends by thecrapone/singapore-gtfs-2026; contains information from LTA DataMall accessed in December 2026 under the Singapore Open Data Licence v1.0.
  - St. Louis: Metro Transit St. Louis (Bi-State Development).
  - Stuttgart: DELFI e.V., www.delfi.de (CC BY).
  - Sydney: Transport for NSW (CC BY 4.0).
  - Tenerife: TITSA, Transportes Interurbanos de Tenerife (CC BY).
  - Tirana: Municipality of Tirana, Directorate of Transportation and Road Traffic (CC BY-SA 4.0, modified).
  - Tokyo: Tokyo Metropolitan Bureau of Transportation, Toei (CC BY 4.0).
  - Toronto: Toronto Transit Commission (TTC) (OGL v3.0), York Region Transit, Metrolinx.
  - Utrecht: OVapi (CC0), line shapes © OpenStreetMap contributors (ODbL).
  - Venice: ACTV / AVM Venezia, Alilaguna.
  - Victoria: Data source: BC Transit.
  - Vienna: Wiener Linien (CC BY 4.0).
  - Warsaw: ZTM Warszawa, GTFS by Mikołaj Kuranowski (CC0), WKD, GTFS by Mikołaj Kuranowski (CC0).
- Every `transit.json` is a changed version of its source: cut to the city, merged when a city has several feeds, and summarized. Lines one has to book by phone and long-distance coaches are left out, and where a feed has no usable times between stops they are estimated from the distance (Porto Alegre). In Buenos Aires the subway's frequencies are those the city published in 2021; the trains of Singapore and the Delhi Metro use the weekday's times at the weekend, because their feeds have none for it; in Cochabamba the feed gives every line the same frequency. Every file is given as is, without any warranty of accuracy. The transit agencies do not provide, sponsor or endorse these files or the Dayout app.
- Cities without transit have no open GTFS feed whose license allows redistribution (or none at all).
- In cities that do not use the Latin alphabet, places and streets carry the Latin-letter name next to the local one when OpenStreetMap has both, as `Latin (Local)`, so search works in either.
