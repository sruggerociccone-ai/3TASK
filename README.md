# 3TASK
3 MISSIONE
BRANI=[
{"titolo": "Notte", "artista": "Rossi",   "genere": "pop",  "popolarita": 72, "durata": 210},
{"titolo": "Vento", "artista": "Bianchi", "genere": "rock", "popolarita": 45, "durata": 185},
{"titolo": "Fuoco", "artista": "Rossi",   "genere": "pop",  "popolarita": 88, "durata": 240},
{"titolo": "Acqua", "artista": "Verdi",   "genere": "jazz", "popolarita": 30, "durata": 195},
{"titolo": "Terra", "artista": "Bianchi", "genere": "rock", "popolarita": 45, "durata": 220},
{"titolo": "Aria",  "artista": "Rossi",   "genere": "pop",  "popolarita": 60, "durata": 175},
]
# AGGIUNGO ELEMENTI 
BRANI.append({"titolo": "Onda", "artista": "Verdi", "genere": "jazz", "popolarita": "", "durata": 200})

# PIU POPOLARE
BRANI_VALIDI = []
for b in BRANI:
    if b["popolarita"] != "":
        BRANI_VALIDI.append(b)

BRONOPOPOLARE = max(BRANI_VALIDI, key=lambda x: x["popolarita"])
print("Il brano più popolare è:", BRONOPOPOLARE["titolo"])

# CONTO I GENERI
GENERI = {}
for BRANO in BRANI:
    GENERE = BRANO["genere"]
    if GENERE in GENERI:
        GENERI[GENERE] += 1
    else:
        GENERI[GENERE] = 1
print("Ecco le quantità di ogni genere presente", GENERI)

# MEDIA PER OGNI GENERE
SOMPOP = {}
CONTEGGIO_VALIDI = {}  
for BRA in BRANI:
    GENERE = BRA["genere"]          
    POPOLARITA = BRA["popolarita"]  
    if POPOLARITA == "":
        continue    
    if GENERE in SOMPOP:
        SOMPOP[GENERE] += POPOLARITA
        CONTEGGIO_VALIDI[GENERE] += 1
    else:
        SOMPOP[GENERE] = POPOLARITA
        CONTEGGIO_VALIDI[GENERE] = 1
MEDIAPOP = {}
for GENERE in SOMPOP:
    MEDIAPOP[GENERE] = SOMPOP[GENERE] / CONTEGGIO_VALIDI[GENERE]
print("Ecco la media di popolarità per ogni genere:", MEDIAPOP)

# BRANI E GENERI PIU POPOLARI
GENERECONPIUBRANI = max(GENERI, key=GENERI.get)
GENEREPIUPOPOLARE = max(MEDIAPOP, key=MEDIAPOP.get)
if GENERECONPIUBRANI == GENEREPIUPOPOLARE:
    print(f"VINCE LO STESSO GENERE: il genere {GENEREPIUPOPOLARE} vince in entrambe le categorie.")
else:
    print(f"VINCONO DUE GENERI DIVERSI: '{GENERECONPIUBRANI}' ha più brani, ma '{GENEREPIUPOPOLARE}' ha la popolarità media più alta.")

#ARITISTI E MUSICA
ARTMUSICA = {}
for ART in BRANI:
    ARTISTA = ART["artista"]
    GEN = ART["genere"]
    if ARTISTA not in ARTMUSICA:
        ARTMUSICA[ARTISTA] = {}
    if GEN in ARTMUSICA[ARTISTA]:
        ARTMUSICA[ARTISTA][GEN] += 1
    else:
        ARTMUSICA[ARTISTA][GEN] = 1
print("Ecco le quantità di ogni genere presente per artista:", ARTMUSICA)

# GENERE PER OGNI ARTISTA
print("\nGenere prevalente per ciascun artista:")
for ARTISTA, DIZ_GENERI in ARTMUSICA.items():
    GENERE_PREVALENTE = max(DIZ_GENERI, key=DIZ_GENERI.get)
    print(f" {ARTISTA}: il suo genere prevalente è '{GENERE_PREVALENTE}'")
