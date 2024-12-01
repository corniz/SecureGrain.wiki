# Sistemos paskirtis

Kuriama sistema skirta stambios prekybos ūkininkams teikti prašymus rezervacijoms ir užsiimti grūdų laikymo vietą (sektorių) bei ją valdyti pagal reikalavimus. Šioje sistemoje yra keturių skirtingų tipų naudotojai – svečias, klientas, vadybininkas ir administratorius. Funkcijos bus paaiškinamos per galima vartotojų sąsają. 
Svečias prisijungęs į „Home“ puslapį gali tik prisijungti, prisiregistruoti ir matyti bendrą įmonės informaciją. Prisiregistravęs vartotojas su administratoriaus patvirtinimu gali tapti aukštesnio lygio vartotojas, standartiniame atvėjyje – klientas.
Klientas gali pasižiūrėti egzistuojančias rezervacijas, sukurti naują, priskirti importo ir eksporto laiką pagal krovimo vietos užimtumus. Sukuriant rezervaciją, ši yra pasirenkama pagal sandelį, tada pagal sektorių, jei patvirtinta vadybininko, yra išrašoma sąskaita faktūra ir laukia, kol ji  bus prisegta. 

Rezervacijos būsenos galimos yra šios: 
•	anuliuota – užpildyta rezervacija, kurią klientas atšaukė;
•	atmesta – užpildyta rezervacija, kurią vadybininkas atmetė;
•	laukianti – užpildyta rezervacija, tačiau vadybininkas dar nepatvirtino ar neatmetė;
•	patvirtinta – vadybininkas patvirtino rezervaciją, tačiau rezervacijos pradžios laikas dar neatėjo;
•	naudojama – sektoriaus rezervacija yra apmokėta ir eina rezervacijos laikas;
•	pasibaigus – sektoriaus rezervacija buvo patvirtinta ir naudojama, tačiau pasibaigė rezervacijos laikas.
Vadybininkas gali rezervacijas patvirtinti arba paneigti, peržiūrėti krovimo laikų užimtumus, juos atfiltruoti. Šis priklauso vienam sandeliui. Gali patikrinti sandelio užimtumą ir kitus informacinius aspektus savo darbo vietoje.
Administratorius gali priskirti skirtingas roles sistemos vartotojams. Taip pat, šis administruoja vadybininkus, priskiriant juos prie sandėlio. Sandėlio bei sektoriaus pridėjimas, pašalinimas ir informacijos atnaujinimas atitenka administratoriaus pareigoms. 
Funkciniai reikalavimai
Rolių aprašymai parašyti pagal paveldimumą. Sveičas -> Klientas -> Vadybininkas -> Administratorius

•	Svečio funkciniai reikalavimai
	Prisijungimas
	Registracija
	Bendros infromacijos matymas

•	Kliento (Tariamo dažno naudotojo) funkciniai reikalavimai
	Rezervacijų CRUD
	Sandelių informacija
	Sektorių informacija
	Sandelių filtravimas
	Sektorių filtravimas
	Prisijungimas

•	Vadybininkas funkciniai reikalavimai
	Rezervacijų CRUD
	Sandelių informacija ir koregavimas
	Sandelių filtravimas
	Prisijungimas

•	Administarorius
	Klientų koregavimas
	Vadyninkų koregavimas
	Sandelių CRUD operacijos
	Sektorių CRUD operacijos


# Funkciniai reikalavimai
