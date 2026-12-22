import math
import random
import pygame
import asyncio
import os
import colorsys
import importlib
import io
import json
import re
import threading
import bisect
import datetime
import time
import unicodedata
import urllib.parse
import urllib.request

# =====================================================================
#  MODE LIVE : le disque suit ce que joue ton PC (Spotify, Deezer, YouTube, Apple Music, Tidal, Amazon Music...)
#  Installation (une seule fois) :
#    python -m pip install winrt-runtime winrt-Windows.Media.Control winrt-Windows.Foundation winrt-Windows.Foundation.Collections
#  Pour les couleurs tirées de la pochette (albums que je n'ai pas faits à la main) :
#    python -m pip install winrt-Windows.Storage.Streams
# =====================================================================

# Mes albums faits à la main : couleurs, genre, BPM de chaque titre (générés à partir des fichiers platine_v9 à v24).
ALBUMS_CONNUS = [{'accent_clair': [255, 215, 150],
  'album': 'Late Registration',
  'annee': '2005',
  'artiste': 'Kanye West',
  'couleurs': [['haut', [34, 9, 15]], ['milieu_haut', [64, 13, 1]], ['milieu_bas', [89, 42, 14]], ['bas', [128, 104, 33]], ['lueur', [210, 160, 50]]],
  'genre': 'Hip-Hop',
  'halo_div': 1,
  'positions': None,
  'rotation': None,
  'saturation': None,
  'titres': [['Wake Up Mr. West', 73], ["Heard 'Em Say", 95], ['Touch the Sky', 99], ['Gold Digger', 93], ['Skit #1', 54], ['Drive Slow', 81],
             ['My Way Home', 87], ['Crack Music', 168], ['Roses', 98], ['Bring Me Down', 111], ['Addiction', 115], ['Skit #2', 67],
             ['Diamonds from Sierra Leone (Remix)', 97], ['We Major', 86], ['Skit #3', None], ['Hey Mama', 96], ['Celebration', 80], ['Skit #4', 119],
             ['Gone', 93], ['Diamonds from Sierra Leone', 101], ['Late', 75]]},
 {'accent_clair': [255, 215, 150],
  'album': 'The College Dropout',
  'annee': '2004',
  'artiste': 'Kanye West',
  'couleurs': [['haut', [137, 10, 0]], ['milieu', [217, 127, 48]], ['bas', [242, 165, 22]], ['lueur', [242, 165, 22]]],
  'genre': 'Hip-Hop',
  'halo_div': 1,
  'positions': None,
  'rotation': -12,
  'saturation': None,
  'titres': [['Intro', 80], ["We Don't Care", 83], ['Graduation Day', 85], ['All Falls Down', 90], ["I'll Fly Away", 86], ['Spaceship', 89],
             ['Jesus Walks', 85], ['Never Let Me Down', 81], ['Get Em High', 93], ['Workout Plan', 117], ['The New Workout Plan', 117],
             ['Slow Jamz', 72], ['Breathe In Breathe Out', 82], ['School Spirit Skit 1', 91], ['School Spirit', 86], ['School Spirit Skit 2', 93],
             ['Lil Jimmy Skit', 126], ['Two Words', 85], ['Through the Wire', 82], ['Family Business', 93], ['Last Call', 83]]},
 {'accent_clair': [255, 215, 150],
  'album': 'Graduation',
  'annee': '2007',
  'artiste': 'Kanye West',
  'couleurs': [['haut', [112, 52, 126]], ['milieu', [150, 75, 95]], ['bas', [200, 100, 35]], ['lueur', [240, 150, 40]]],
  'genre': 'Hip-Hop',
  'halo_div': 1,
  'positions': None,
  'rotation': -42,
  'saturation': None,
  'titres': [['Good Morning', 86], ['Champion', 98], ['Stronger', 103], ['I Wonder', 96], ['Good Life', 83], ["Can't Tell Me Nothing", 81],
             ['Barry Bonds', 83], ['Drunk and Hot Girls', 82], ['Flashing Lights', 90], ['Everything I Am', 80], ['The Glory', 83],
             ['Homecoming', 86], ['Big Brother', 77], ['Good Night', 89]]},
 {'accent_clair': [235, 235, 242],
  'album': 'Blonde',
  'annee': '2016',
  'artiste': 'Frank Ocean',
  'couleurs': [['haut', [202, 200, 207]], ['milieu', [217, 217, 217]], ['bas', [225, 225, 225]], ['lueur', [116, 158, 95]]],
  'genre': 'R&B · Art Pop',
  'halo_div': 1,
  'positions': None,
  'rotation': 70,
  'saturation': None,
  'titres': [['Nikes', 68], ['Ivy', 58], ['Pink + White', 79], ['Be Yourself', 83], ['Solo', 61], ['Skyline To', 64], ['Self Control', 80],
             ['Good Guy', 105], ['Nights', 176], ['Solo (Reprise)', 83], ['Pretty Sweet', 154], ['Facebook Story', 85], ['Close to You', 78],
             ['White Ferrari', 108], ['Seigfried', 122], ['Godspeed', 109], ['Futura Free', 83]]},
 {'accent_clair': [235, 235, 242],
  'album': 'Awaken, My Love!',
  'annee': '2016',
  'artiste': 'Childish Gambino',
  'couleurs': [['haut', [3, 19, 54]], ['milieu', [19, 51, 105]], ['bas', [75, 195, 242]], ['lueur', [76, 121, 184]]],
  'genre': 'Funk · Soul',
  'halo_div': 1,
  'positions': None,
  'rotation': 181,
  'saturation': None,
  'titres': [['Me and Your Mama', 59], ['Have Some Love', 74], ['Boogieman', 87], ['Zombies', 80], ['Riot', 91], ['Redbone', 81], ['California', 74],
             ['Terrified', 70], ['Baby Boy', 100], ['The Night Me and Your Mama Met', 68], ['Stand Tall', 88]]},
 {'accent_clair': [200, 245, 215],
  'album': 'ye',
  'annee': '2018',
  'artiste': 'Ye',
  'couleurs': [['haut', [34, 58, 89]], ['milieu_haut', [123, 141, 166]], ['milieu_bas', [65, 191, 109]], ['bas', [242, 227, 208]],
               ['lueur', [65, 191, 109]]],
  'genre': 'Hip-Hop',
  'halo_div': 2,
  'positions': [0.0, 0.5, 0.88, 1.0],
  'rotation': 105,
  'saturation': None,
  'titres': [['I Thought About Killing You', 116], ['Yikes', 173], ['All Mine', 121], ["Wouldn't Leave", 164], ['No Mistakes', 80],
             ['Ghost Town', 83], ['Violent Crimes', 109]]},
 {'accent_clair': [255, 205, 210],
  'album': '808s & Heartbreak',
  'annee': '2008',
  'artiste': 'Kanye West',
  'couleurs': [['haut', [167, 174, 178]], ['milieu_haut', [195, 205, 207]], ['milieu_bas', [196, 205, 208]], ['bas', [212, 194, 193]],
               ['lueur', [212, 194, 193]]],
  'genre': 'Électro · R&B',
  'halo_div': 1,
  'positions': [0.0, 0.4, 0.88, 1.0],
  'rotation': -30,
  'saturation': None,
  'titres': [['Say You Will', 86], ['Welcome to Heartbreak', 95], ['Heartless', 87], ['Amazing', 146], ['Love Lockdown', 119], ['Paranoid', 115],
             ['RoboCop', 133], ['Street Lights', 125], ['Bad News', 106], ['See You in My Nightmares', 124], ['Coldest Winter', 133],
             ['Pinocchio Story', 81]]},
 {'accent_clair': [252, 222, 140],
  'album': 'My Beautiful Dark Twisted Fantasy',
  'annee': '2010',
  'artiste': 'Kanye West',
  'couleurs': [['haut', [191, 42, 42]], ['bas', [191, 42, 42]], ['lueur', [191, 42, 42]]],
  'genre': 'Rap Opera',
  'halo_div': 1,
  'positions': [0.0, 1.0],
  'rotation': 7,
  'saturation': 1.8,
  'titres': [['Dark Fantasy', 88], ['Gorgeous', 91], ['Power', 152], ['All of the Lights (interlude)', 111], ['All of the Lights', 142],
             ['Monster', 124], ['So Appalled', 87], ['Devil in a New Dress', 158], ['Runaway', 86], ['Hell of a Life', 177], ['Blame Game', 83],
             ['Lost in the World', 117], ['Who Will Survive in America', 116], ['See Me Now', 79]]},
 {'accent_clair': [190, 235, 245],
  'album': 'A Funk Odyssey',
  'annee': '2001',
  'artiste': 'Jamiroquai',
  'couleurs': [['haut', [33, 115, 166]], ['milieu_haut', [3, 136, 166]], ['milieu_bas', [4, 173, 191]], ['bas', [2, 161, 189]],
               ['lueur', [4, 173, 191]]],
  'genre': 'Funk · Disco',
  'halo_div': 1,
  'positions': [0.0, 0.33, 0.67, 1.0],
  'rotation': 150,
  'saturation': 1.2,
  'titres': [['Feel So Good', 122], ['Little L', 123], ['You Give Me Something', 119], ['Corner of the Earth', 79], ['Love Foolosophy', 129],
             ["Stop Don't Panic", 112], ['Black Crow', 147], ['Main Vein', 129], ['Twenty Zero One', 118],
             ['Picture of My Life / So Good to Feel Real', None]]},
 {'accent_clair': [240, 225, 150],
  'album': "What's Going On",
  'annee': '1971',
  'artiste': 'Marvin Gaye',
  'couleurs': [['haut', [72, 94, 81]], ['milieu', [13, 38, 34]], ['bas', [140, 119, 7]], ['lueur', [140, 119, 7]]],
  'genre': 'Soul',
  'halo_div': 1,
  'positions': [0.0, 0.5, 1.0],
  'rotation': 13,
  'saturation': 1.4,
  'titres': [["What's Going On", 101], ["What's Happening Brother", 98], ["Flyin' High (In the Friendly Sky)", 109], ['Save the Children', 106],
             ['God Is Love', 99], ['Mercy Mercy Me (The Ecology)', 93], ['Right On', 113], ['Wholy Holy', 88],
             ['Inner City Blues (Make Me Wanna Holler)', None]]},
 {'accent_clair': [225, 225, 228],
  'album': 'Donda',
  'annee': '2021',
  'artiste': 'Kanye West',
  'couleurs': [['haut', [0, 0, 0]], ['milieu', [0, 0, 0]], ['bas', [0, 0, 0]], ['lueur', [110, 110, 112]]],
  'genre': 'Gospel · Hip-Hop',
  'halo_div': 1,
  'positions': [0.0, 0.5, 1.0],
  'rotation': 0,
  'saturation': 0.25,
  'titres': [['Donda Chant', 103], ['Jail', 110], ['God Breathed', 93], ['Off the Grid', 138], ['Hurricane', 80], ['Praise God', 118], ['Jonah', 177],
             ['Ok Ok', 108], ['Junya', 148], ['Believe What I Say', 100], ['24', 110], ['Remote Control', 110], ['Moon', 162],
             ['Heaven and Hell', 83], ['Donda', 106], ['Keep My Spirit Alive', 166], ['Jesus Lord', 106], ['New Again', 91], ['Tell the Vision', 144],
             ['Lord I Need You', 83], ['Pure Souls', 97], ['Come to Life', 127], ['No Child Left Behind', 135], ['Jail pt 2', 110],
             ['Ok Ok pt 2', 82], ['Junya pt 2', 148], ['Jesus Lord pt 2', 107]]},
 {'accent_clair': [245, 245, 247],
  'album': 'To Pimp a Butterfly',
  'annee': '2015',
  'artiste': 'Kendrick Lamar',
  'couleurs': [['haut', [89, 89, 89]], ['milieu', [166, 166, 166]], ['bas', [234, 234, 234]], ['lueur', [234, 234, 234]]],
  'genre': 'Jazz Rap',
  'halo_div': 1,
  'positions': [0.0, 0.5, 1.0],
  'rotation': 0,
  'saturation': 0.25,
  'titres': [["Wesley's Theory", 114], ['For Free? (Interlude)', 129], ['King Kunta', 108], ['Institutionalized', 81], ['These Walls', 108],
             ['u', 71], ['Alright', 112], ['For Sale? (Interlude)', 79], ['Momma', 110], ['Hood Politics', 87], ['How Much a Dollar Cost', 87],
             ['Complexion (A Zulu Love)', 89], ['The Blacker the Berry', 176], ["You Ain't Gotta Lie (Momma Said)", 93], ['i', 121],
             ['Mortal Man', 86]]},
 {'accent_clair': [226, 236, 150],
  'album': 'untitled unmastered.',
  'annee': '2016',
  'artiste': 'Kendrick Lamar',
  'couleurs': [['haut', [86, 96, 17]], ['milieu', [107, 119, 16]], ['bas', [129, 142, 15]], ['lueur', [161, 176, 45]]],
  'genre': 'Jazz Rap',
  'halo_div': 1,
  'positions': [0.0, 0.5, 1.0],
  'rotation': 18,
  'saturation': 0.9,
  'titres': [['untitled 01 | 08.19.2014.', 102], ['untitled 02 | 06.23.2014.', 89], ['untitled 03 | 05.28.2013.', 104],
             ['untitled 04 | 08.14.2014.', 103], ['untitled 05 | 09.21.2014.', 77], ['untitled 06 | 06.30.2014.', 89],
             ['untitled 07 | 2014 - 2016', 127], ['untitled 08 | 09.06.2014.', 120]]},
 {'accent_clair': [232, 236, 140],
  'album': 'The Doors',
  'annee': '1967',
  'artiste': 'The Doors',
  'couleurs': [['haut', [4, 15, 17]], ['milieu', [95, 103, 29]], ['bas', [186, 191, 42]], ['lueur', [186, 191, 42]]],
  'genre': 'Rock Psychédélique',
  'halo_div': 1,
  'positions': [0.0, 0.5, 1.0],
  'rotation': 18,
  'saturation': 0.9,
  'titres': [['Break On Through (to the Other Side)', 89], ['Soul Kitchen', 115], ['The Crystal Ship', 178], ['Twentieth Century Fox', 114],
             ['Alabama Song (Whisky Bar)', 170], ['Light My Fire', 129], ['Back Door Man', 172], ['I Looked at You', 148], ['End of the Night', 72],
             ['Take It As It Comes', 149], ['The End', 105]]},
 {'accent_clair': [250, 226, 110],
  'album': 'L.A. Woman',
  'annee': '1971',
  'artiste': 'The Doors',
  'couleurs': [['haut', [140, 58, 50]], ['milieu', [191, 130, 28]], ['bas', [242, 203, 5]], ['lueur', [242, 203, 5]]],
  'genre': 'Blues Rock',
  'halo_div': 1,
  'positions': [0.0, 0.5, 1.0],
  'rotation': 3,
  'saturation': 1.0,
  'titres': [['The Changeling', 118], ['Love Her Madly', 147], ['Been Down So Long', 122], ['Cars Hiss by My Window', 71], ['L.A. Woman', 170],
             ["L'America", 132], ['Hyacinth House', 172], ['Crawling King Snake', 80], ['The WASP (Texas Radio and the Big Beat)', 119],
             ['Riders on the Storm', 198]]},
 {'accent_clair': [252, 200, 160],
  'album': 'The Life of Pablo',
  'annee': '2016',
  'artiste': 'Kanye West',
  'couleurs': [['haut', [244, 137, 82]], ['milieu', [244, 137, 82]], ['bas', [244, 137, 82]], ['lueur', [244, 137, 82]]],
  'genre': 'Gospel · Hip-Hop',
  'halo_div': 1,
  'positions': [0.0, 0.5, 1.0],
  'rotation': -20,
  'saturation': 1.0,
  'titres': [['Ultralight Beam', 107], ['Father Stretch My Hands Pt. 1', 113], ['Pt. 2', 145], ['Famous', 174], ['Feedback', 99], ['Low Lights', 96],
             ['Highlights', 99], ['Freestyle 4', 125], ['I Love Kanye', 159], ['Waves', 96], ['FML', 63], ['Real Friends', 85], ['Wolves', 78],
             ['Siiiiiiiiilver Surffffeeeeer Intermission', 72], ['30 Hours', 95], ['No More Parties in LA', 93],
             ['Facts (Charlie Heat Version)', 142], ['Fade', 105]]}]


MOTS_INUTILES = {"the", "deluxe", "remastered", "remaster", "edition", "expanded", "anniversary", "version",
                 "explicit", "clean", "bonus", "track", "special", "standard"}
NAVIGATEURS = ("edge", "chrome", "firefox", "opera", "brave", "vivaldi")


def norm(t):
    """Texte simplifié pour comparer deux titres / albums / artistes."""
    t = unicodedata.normalize("NFKD", t or "").encode("ascii", "ignore").decode().lower()
    t = re.sub(r"[\(\[].*?[\)\]]", " ", t)
    t = t.split(" - ")[0]
    t = re.sub(r"[^a-z0-9]+", " ", t)
    return " ".join(m for m in t.split() if m not in MOTS_INUTILES and not re.fullmatch(r"\d+(st|nd|rd|th)", m))


def meme_artiste(a, b):
    na, nb = norm(a), norm(b)
    return bool(na and nb and (na in nb or nb in na))


def nettoyer(titre, artiste, album, appli):
    """Les sites web (YouTube, etc.) mettent souvent 'Artiste - Titre' dans le titre : on le sépare."""
    titre, artiste, album = (titre or "").strip(), (artiste or "").strip(), (album or "").strip()
    web = any(n in (appli or "").lower() for n in NAVIGATEURS)
    if " - " in titre and (web or not artiste):
        gauche, droite = titre.split(" - ", 1)
        artiste, titre = gauche.strip(), droite.strip()
    titre = re.sub(r"\s*[\(\[](official|lyrics?|audio|video|visuali[sz]er|hd|hq)[^\)\]]*[\)\]]", "", titre, flags=re.I)
    return titre.strip(), artiste, album


def chercher_connu(titre, artiste, album):
    """Retourne (album connu, BPM du titre) si c'est un de mes albums, sinon (None, None)."""
    nt, nal = norm(titre), norm(album)
    for e in ALBUMS_CONNUS:
        if artiste and not meme_artiste(e["artiste"], artiste):
            continue
        if not artiste and not nal:
            continue
        if nal and nal != norm(e["album"]):
            continue
        for t, b in e["titres"]:
            if norm(t) == nt:
                return e, b
        if nal:                                   # bon album, titre non listé : on garde quand même ses couleurs
            return e, None
    return None, None


# ---------- Genre musical des albums inconnus (recherché sur internet, MusicBrainz) ----------
GENRES_WEB = {}          # (artiste, album) -> "HIP HOP · RAP" ; "" si rien trouvé ; None pendant la recherche


def _requete_json(url):
    req = urllib.request.Request(url, headers={"User-Agent": "PlatineVinyle/1.0 (prototype personnel)"})
    with urllib.request.urlopen(req, timeout=6) as r:
        return json.loads(r.read().decode("utf-8"))


TAGS_IGNORES = {"podcast", "seen live", "favorites", "favourite", "albums i own", "under 2000 listeners", "spotify", "music", "audiobook", "spoken word"}


def _tags(liste):
    tg = sorted(liste or [], key=lambda t: -t.get("count", 0))
    tg = [t for t in tg if t["name"].lower() not in TAGS_IGNORES and not re.search(r"\d{4}|^\d", t["name"])]
    return " · ".join(t["name"].upper() for t in tg[:2])


GENRES_DEEZER = {}      # id -> nom, chargé une fois au démarrage (permet d'afficher le genre dès la première requête)


def _charger_genres_deezer():
    try:
        for g in _requete_json("https://api.deezer.com/genre").get("data", []):
            if g.get("id", 0) > 0 and g.get("name"):
                GENRES_DEEZER[g["id"]] = g["name"].upper()
    except Exception as e:
        print("Deezer : liste des genres indisponible :", repr(e))


threading.Thread(target=_charger_genres_deezer, daemon=True).start()


def _genre_rapide(artiste, album):
    """Un seul appel Deezer : le résultat de la recherche d'album contient déjà l'identifiant du genre."""
    q = 'artist:"%s" album:"%s"' % (artiste.replace('"', " "), album.replace('"', " "))
    d = _requete_json("https://api.deezer.com/search/album?limit=5&q=" + urllib.parse.quote(q))
    for r in d.get("data", []):
        if meme_artiste(artiste, r.get("artist", {}).get("name", "")) and GENRES_DEEZER.get(r.get("genre_id")):
            return GENRES_DEEZER[r["genre_id"]]
    return ""


def _genre_deezer(artiste, album, titre):
    """Deezer : API publique, sans clé. Cherche l'album (ou, à défaut, le titre) puis lit son genre."""
    q = 'artist:"%s" album:"%s"' % (artiste.replace('"', " "), album.replace('"', " "))
    d = _requete_json("https://api.deezer.com/search/album?limit=5&q=" + urllib.parse.quote(q))
    for r in d.get("data", []):
        if meme_artiste(artiste, r.get("artist", {}).get("name", "")):
            det = _requete_json("https://api.deezer.com/album/%d" % r["id"])
            noms = [x["name"] for x in det.get("genres", {}).get("data", []) if x.get("name")]
            if noms:
                return " · ".join(n.upper() for n in noms[:2])
    return ""


def _chercher_genre(artiste, album, titre=""):
    cle = (norm(artiste), norm(album))
    resultat = ""
    propre = artiste.replace('"', " ").strip()
    premier = re.split(r"[,&;]", propre)[0].strip()
    candidats = [propre] + ([premier] if premier and premier != propre else [])     # "Tyler, The Creator" est un seul nom
    rapide = ""
    try:
        rapide = _genre_rapide(propre, album) if album else ""
        if rapide:
            GENRES_WEB[cle] = rapide                          # affiché tout de suite ; le détail (2 genres) vient juste après
    except Exception as e:
        print("Deezer : genre rapide non trouvé :", repr(e))
    try:
        resultat = _genre_deezer(propre, album, titre) if album else ""
    except Exception as e:
        print("Deezer : genre non trouvé :", repr(e))
    try:
        for nom in candidats:
            if album and not resultat:
                q = 'releasegroup:"%s" AND artist:"%s"' % (album.replace('"', " "), nom)
                d = _requete_json("https://musicbrainz.org/ws/2/release-group/?fmt=json&limit=3&query=" + urllib.parse.quote(q))
                for rg in d.get("release-groups", []):
                    if rg.get("score", 100) >= 90:
                        resultat = _tags(rg.get("tags"))
                    if resultat:
                        break
                time.sleep(1.1)                               # MusicBrainz demande au plus 1 requête par seconde
        for nom in candidats:
            if nom and not resultat:
                d = _requete_json("https://musicbrainz.org/ws/2/artist/?fmt=json&limit=3&query=" + urllib.parse.quote('artist:"%s"' % nom))
                for a in d.get("artists", []):
                    if a.get("score", 0) >= 95 and meme_artiste(nom, a.get("name", "")):   # seulement le bon artiste
                        resultat = _tags(a.get("tags"))
                    if resultat:
                        break
                time.sleep(1.1)
    except Exception as e:
        print("MusicBrainz : genre non trouvé :", repr(e))
    resultat = resultat or rapide
    print("Genre pour", artiste, "/", album, "->", resultat or "(rien)")
    GENRES_WEB[cle] = resultat


COVERS = {}              # (artiste, album) -> octets de la pochette HD (sans logo) ; None = en cours / introuvable


def _telecharger_cover(cle, url):
    """Pochette propre en haute définition (Spotify ~640 px, Deezer ~1000 px), téléchargée dans un fil."""
    if not url or COVERS.get(cle):
        return
    try:
        req = urllib.request.Request(url, headers={"User-Agent": "PlatineVinyle/1.0 (prototype personnel)"})
        with urllib.request.urlopen(req, timeout=8) as r:
            COVERS[cle] = r.read()
        print("Pochette HD reçue :", cle[1], len(COVERS[cle]) // 1024, "ko")
    except Exception as e:
        print("Pochette HD : échec :", repr(e))


PISTES_WEB = {}          # (artiste, album) -> [ {titre, artiste, album, duree}, ... ] ; [] si rien ; None pendant la recherche


def _pistes_de(id_album, artiste, album):
    det = _requete_json("https://api.deezer.com/album/%d/tracks?limit=100" % id_album)
    return [dict(titre=t.get("title", "?"), artiste=t.get("artist", {}).get("name", artiste), album=album, duree=t.get("duration", 0))
            for t in det.get("data", [])]


def _chercher_pistes(artiste, album, titre=""):
    cle = (norm(artiste), norm(album))
    liste = []
    propre = artiste.replace('"', " ").strip()
    premier = re.split(r"[,&;]", propre)[0].strip()
    court = re.sub(r"\s*[\(\[].*?[\)\]]", "", album)                      # sans "(Remastered)", "[Deluxe]"
    court = re.split(r"\s+[-–]\s+", court)[0].replace('"', " ").strip() or album
    try:
        essais = []
        for art in dict.fromkeys([propre, premier]):
            essais.append(("album", 'artist:"%s" album:"%s"' % (art, court)))
        essais.append(("album", "%s %s" % (premier, court)))
        if titre:
            essais.append(("track", 'artist:"%s" track:"%s"' % (premier, titre.replace('"', " "))))
            essais.append(("track", "%s %s" % (premier, titre)))
        for genre, q in essais:
            d = _requete_json("https://api.deezer.com/search/%s?limit=8&q=%s" % (genre, urllib.parse.quote(q)))
            for r in d.get("data", []):
                if not meme_artiste(premier, r.get("artist", {}).get("name", "")):
                    continue
                ident = r["id"] if genre == "album" else r.get("album", {}).get("id")
                _telecharger_cover(cle, r.get("cover_xl") or r.get("album", {}).get("cover_xl") or r.get("cover_big"))
                if ident:
                    liste = _pistes_de(ident, artiste, album)
                if liste:
                    break
            if liste:
                break
    except Exception as e:
        print("Liste de l'album non trouvée (internet ?) :", repr(e))
    print("Liste album", artiste, "/", album, "->", len(liste), "titres")
    PISTES_WEB[cle] = liste


def lancer_pistes(artiste, album, titre=""):
    cle = (norm(artiste), norm(album))
    if artiste and album and cle not in PISTES_WEB:
        PISTES_WEB[cle] = None
        threading.Thread(target=_chercher_pistes, args=(artiste, album, titre), daemon=True).start()


COVER_ESSAIS = {}        # (artiste, album) -> nombre de tentatives de recherche de pochette


def _chercher_cover(artiste, album, titre=""):
    """Cherche la pochette HD : Deezer (album puis titre), puis iTunes en secours. Réessaie plus tard si internet a flanché."""
    cle = (norm(artiste), norm(album))
    premier = re.split(r"[,&;]", artiste.replace('"', " ").strip())[0].strip()
    court = re.sub(r"\s*[\(\[].*?[\)\]]", "", album)
    court = re.split(r"\s+[-–]\s+", court)[0].replace('"', " ").strip() or album
    sources = []                                               # liste d'URL candidates, dans l'ordre

    def deezer(genre, q):
        d = _requete_json("https://api.deezer.com/search/%s?limit=8&q=%s" % (genre, urllib.parse.quote(q)))
        for r in d.get("data", []):
            if meme_artiste(premier, r.get("artist", {}).get("name", "")):
                u = r.get("cover_xl") or r.get("album", {}).get("cover_xl") or r.get("cover_big") or r.get("album", {}).get("cover_big")
                if u:
                    return u
        return None

    def itunes(entite, q):
        d = _requete_json("https://itunes.apple.com/search?entity=%s&limit=10&term=%s" % (entite, urllib.parse.quote(q)))
        for r in d.get("results", []):
            if meme_artiste(premier, r.get("artistName", "")):
                u = r.get("artworkUrl100")
                if u:
                    return re.sub(r"/\d+x\d+(bb)?\.", "/1000x1000bb.", u)
        return None

    essais = [lambda: deezer("album", 'artist:"%s" album:"%s"' % (premier, court)),
              lambda: deezer("album", "%s %s" % (premier, court)),
              lambda: itunes("album", "%s %s" % (premier, court))]
    if titre:
        essais.append(lambda: deezer("track", "%s %s" % (premier, titre)))
        essais.append(lambda: itunes("song", "%s %s" % (premier, titre)))
    for f in essais:
        try:
            url = f()
        except Exception as e:
            print("Pochette HD : recherche impossible :", repr(e))
            continue
        if url:
            _telecharger_cover(cle, url)
            if COVERS.get(cle):
                return
    print("Pochette HD introuvable pour", artiste, "/", album)


def lancer_cover(artiste, album, titre=""):
    cle = (norm(artiste), norm(album))
    if not (artiste and album) or COVERS.get(cle):
        return
    n = COVER_ESSAIS.get(cle, 0)
    if n >= 3 or n < 0:                                        # 3 essais maximum (n < 0 : recherche en cours)
        return
    COVER_ESSAIS[cle] = -1

    def tache():
        _chercher_cover(artiste, album, titre)
        COVER_ESSAIS[cle] = 99 if COVERS.get(cle) else n + 1
    threading.Thread(target=tache, daemon=True).start()


# ---------- Liste des titres depuis SPOTIFY (album ou playlist en cours de lecture) ----------
# Mode d'emploi (une seule fois) :
#   1. https://developer.spotify.com/dashboard -> Create app (compte Premium requis par Spotify pour les apps perso)
#   2. Redirect URI : http://127.0.0.1:8888/callback      API utilisée : Web API
#   3. Copier le "Client ID" ci-dessous. Au prochain lancement, le navigateur s'ouvre : cliquer sur "Accepter".
SPOTIFY_CLIENT_ID = "4a4b70bc29514431a389cf7b22debcea"
if not SPOTIFY_CLIENT_ID:                  # ou bien : mettez le Client ID dans un fichier spotify_client_id.txt à côté de ce programme
    try:
        with open(os.path.join(os.path.dirname(os.path.abspath(__file__)), "spotify_client_id.txt"), encoding="utf-8") as _f:
            SPOTIFY_CLIENT_ID = _f.read().strip()
    except OSError:
        pass
SPOTIFY_REDIRECT = "http://127.0.0.1:8888/callback"
SPOTIFY_SCOPES = "user-read-playback-state user-modify-playback-state user-read-currently-playing playlist-read-private playlist-read-collaborative"
SPOT_FICHIER = os.path.join(os.path.dirname(os.path.abspath(__file__)), "spotify_token.json")
SPOTIFY_ETAT = {"token": "", "expire": 0.0, "refresh": "", "etat": "inactif"}
SPOT_LISTE = {"pour": None, "genre": "", "nom": "", "liste": []}       # liste du contexte en cours (album / playlist)
SPOT_CACHE = {}                                                       # uri du contexte -> (nom, liste)


def _spot_post(donnees):
    donnees = dict(donnees, client_id=SPOTIFY_CLIENT_ID)
    req = urllib.request.Request("https://accounts.spotify.com/api/token", data=urllib.parse.urlencode(donnees).encode(),
                                 headers={"Content-Type": "application/x-www-form-urlencoded"})
    with urllib.request.urlopen(req, timeout=8) as r:
        return json.loads(r.read().decode("utf-8"))


def _spot_enregistrer(rep):
    SPOTIFY_ETAT["token"] = rep["access_token"]
    SPOTIFY_ETAT["expire"] = time.time() + int(rep.get("expires_in", 3600)) - 60
    SPOTIFY_ETAT["refresh"] = rep.get("refresh_token", SPOTIFY_ETAT["refresh"])
    try:
        with open(SPOT_FICHIER, "w", encoding="utf-8") as f:
            json.dump({"refresh": SPOTIFY_ETAT["refresh"], "scopes": SPOTIFY_SCOPES}, f)
    except OSError:
        pass
    SPOTIFY_ETAT["etat"] = "connecté"


def _spot_connexion():
    """Connexion PKCE (sans mot de passe ni secret) : s'exécute dans un fil, une seule fois."""
    import base64, hashlib, secrets, webbrowser, http.server
    try:
        if os.path.exists(SPOT_FICHIER):
            with open(SPOT_FICHIER, encoding="utf-8") as f:
                _sv = json.load(f)
                if _sv.get("scopes") == SPOTIFY_SCOPES:                      # anciennes autorisations insuffisantes -> on redemande une fois
                    SPOTIFY_ETAT["refresh"] = _sv.get("refresh", "")
        if SPOTIFY_ETAT["refresh"]:
            _spot_enregistrer(_spot_post({"grant_type": "refresh_token", "refresh_token": SPOTIFY_ETAT["refresh"]}))
            print("Spotify : connecté.")
            return
    except Exception as e:
        print("Spotify : reconnexion nécessaire :", repr(e))
    verifier = secrets.token_urlsafe(64)
    defi = base64.urlsafe_b64encode(hashlib.sha256(verifier.encode()).digest()).decode().rstrip("=")
    recu = {}

    class Rappel(http.server.BaseHTTPRequestHandler):
        def do_GET(self):
            recu.update(urllib.parse.parse_qs(urllib.parse.urlparse(self.path).query))
            self.send_response(200)
            self.send_header("Content-Type", "text/html; charset=utf-8")
            self.end_headers()
            self.wfile.write("<h2>Platine connectée à Spotify. Vous pouvez fermer cet onglet.</h2>".encode("utf-8"))

        def log_message(self, *a):
            pass

    try:
        serveur = http.server.HTTPServer(("127.0.0.1", 8888), Rappel)
        serveur.timeout = 180
        SPOTIFY_ETAT["etat"] = "autorisation dans le navigateur"
        lien = "https://accounts.spotify.com/authorize?" + urllib.parse.urlencode({
            "client_id": SPOTIFY_CLIENT_ID, "response_type": "code", "redirect_uri": SPOTIFY_REDIRECT,
            "scope": SPOTIFY_SCOPES, "code_challenge_method": "S256", "code_challenge": defi})
        print("Spotify : autorisation nécessaire. Ouverture du navigateur...")
        print("Si rien ne s'ouvre, copiez ce lien dans votre navigateur (vous avez 3 minutes) :")
        print(lien)
        webbrowser.open(lien)
        serveur.handle_request()
        serveur.server_close()
        if "code" not in recu:
            SPOTIFY_ETAT["etat"] = "refusé"
            print("Spotify : pas d'autorisation reçue.", recu)
            return
        _spot_enregistrer(_spot_post({"grant_type": "authorization_code", "code": recu["code"][0],
                                      "redirect_uri": SPOTIFY_REDIRECT, "code_verifier": verifier}))
        print("Spotify : connecté.")
    except Exception as e:
        SPOTIFY_ETAT["etat"] = "erreur"
        print("Spotify : connexion impossible :", repr(e))


def _spot_api(chemin):
    if time.time() > SPOTIFY_ETAT["expire"] and SPOTIFY_ETAT["refresh"]:
        _spot_enregistrer(_spot_post({"grant_type": "refresh_token", "refresh_token": SPOTIFY_ETAT["refresh"]}))
    req = urllib.request.Request("https://api.spotify.com/v1" + chemin, headers={"Authorization": "Bearer " + SPOTIFY_ETAT["token"]})
    with urllib.request.urlopen(req, timeout=8) as r:
        corps = r.read().decode("utf-8")
        return json.loads(corps) if corps else {}


def _spot_pistes(items):
    sortie = []
    for x in items:
        t = x.get("item") or x.get("track") or x            # Spotify a renommé "track" en "item" pour les playlists
        if t and t.get("name"):
            sortie.append(dict(titre=t["name"], artiste=", ".join(a.get("name", "") for a in t.get("artists", [])),
                               album=(t.get("album") or {}).get("name", ""), duree=(t.get("duration_ms") or 0) // 1000, uri=t.get("uri", "")))
    return sortie


def _spot_charger(titre, artiste, album=""):
    """Demande à Spotify ce qui est en cours de lecture, puis la liste de l'album / de la playlist."""
    cible = norm(titre)
    etat = None
    for essai in range(4):                                  # Spotify met 1 à 2 s à refléter le changement de titre
        d = _spot_api("/me/player?additional_types=track")
        if d and d.get("item") and (cible in norm(d["item"].get("name", "")) or norm(d["item"].get("name", "")) in cible):
            etat = d
            break
        time.sleep(1.5)
    if not etat:
        print("Spotify : lecture en cours introuvable pour", titre)
        return
    item = etat["item"]
    imgs = (item.get("album") or {}).get("images") or []
    if imgs:
        _telecharger_cover((norm(artiste), norm(album)), imgs[0].get("url"))      # la plus grande image
    ctx = etat.get("context") or {}
    uri, genre = ctx.get("uri", ""), ctx.get("type", "")
    if genre not in ("album", "playlist"):                  # titres likés, radio, artiste... -> on prend l'album du titre
        genre, uri = "album", item.get("album", {}).get("uri", "")
    ident = uri.split(":")[-1]
    if uri not in SPOT_CACHE:
        nom, liste = "", []
        try:
            if genre == "playlist":
                nom = _spot_api("/playlists/%s?fields=name" % ident).get("name", "Playlist")
                d, chemin = {"next": "/playlists/%s/items?limit=100" % ident}, None
            else:
                nom = item.get("album", {}).get("name", "Album")
                d = {"next": "/albums/%s/tracks?limit=50" % ident}
            pages = 0
            while d.get("next") and pages < 6:
                d = _spot_api(d["next"].replace("https://api.spotify.com/v1", ""))
                liste += _spot_pistes(d.get("items", []))
                pages += 1
        except Exception as e:
            print("Spotify : liste inaccessible (%s) :" % genre, repr(e))
            if genre == "playlist" and item.get("album", {}).get("id"):      # playlist Spotify privée/éditoriale -> album
                genre, ident, uri = "album", item["album"]["id"], item["album"]["uri"]
                nom = item["album"].get("name", "Album")
                d = _spot_api("/albums/%s/tracks?limit=50" % ident)
                liste = _spot_pistes(d.get("items", []))
        SPOT_CACHE[uri] = (genre, nom, liste)
    genre, nom, liste = SPOT_CACHE[uri]
    SPOT_LISTE.update(pour=(norm(titre), norm(artiste)), genre=genre, nom=nom, liste=liste, contexte=uri)
    print("Spotify : %s « %s » -> %d titres" % (genre, nom, len(liste)))


MSG_BIB = {"texte": "", "t": 0.0}          # petit message dans le pied du panneau TAB


def spot_jouer(piste):
    """Demande à Spotify de jouer ce titre, dans son album / sa playlist (nécessite Premium et un appareil Spotify actif)."""
    ctx = SPOT_LISTE.get("contexte", "")
    corps = {"context_uri": ctx, "offset": {"uri": piste["uri"]}} if ctx else {"uris": [piste["uri"]]}

    def tache():
        try:
            if time.time() > SPOTIFY_ETAT["expire"] and SPOTIFY_ETAT["refresh"]:
                _spot_enregistrer(_spot_post({"grant_type": "refresh_token", "refresh_token": SPOTIFY_ETAT["refresh"]}))
            req = urllib.request.Request("https://api.spotify.com/v1/me/player/play", data=json.dumps(corps).encode("utf-8"), method="PUT",
                                         headers={"Authorization": "Bearer " + SPOTIFY_ETAT["token"], "Content-Type": "application/json"})
            urllib.request.urlopen(req, timeout=8).close()
            print("Spotify : lecture de « %s »" % piste["titre"])
        except urllib.error.HTTPError as e:
            detail = e.read().decode("utf-8", "ignore")[:200]
            print("Spotify : lecture refusée (%s) %s" % (e.code, detail))
            MSG_BIB.update(texte={403: "Spotify refuse : Premium requis ou autorisation à renouveler",
                                  404: "Aucun appareil Spotify actif : lancez la lecture dans Spotify"}.get(e.code, "Spotify : erreur %d" % e.code),
                           t=time.time())
        except Exception as e:
            print("Spotify : lecture impossible :", repr(e))
            MSG_BIB.update(texte="Spotify : lecture impossible", t=time.time())
    threading.Thread(target=tache, daemon=True).start()


MSG_ALEA = {"texte": "", "t": -99.0}


def spot_aleatoire(actif):
    """Active / coupe l'aléatoire de Spotify avec son API (même autorisation que le reste ; Premium requis)."""
    def tache():
        try:
            if not SPOTIFY_ETAT["token"]:
                print("Aléatoire : Spotify n'est pas relié (voir le lien d'autorisation dans le terminal).")
                MSG_ALEA.update(texte="Spotify non relié : autorise l'accès (lien dans le terminal)", t=time.time())
                return
            if time.time() > SPOTIFY_ETAT["expire"] and SPOTIFY_ETAT["refresh"]:
                _spot_enregistrer(_spot_post({"grant_type": "refresh_token", "refresh_token": SPOTIFY_ETAT["refresh"]}))
            req = urllib.request.Request("https://api.spotify.com/v1/me/player/shuffle?state=" + ("true" if actif else "false"), data=b"", method="PUT",
                                         headers={"Authorization": "Bearer " + SPOTIFY_ETAT["token"], "Content-Length": "0"})
            urllib.request.urlopen(req, timeout=8).close()
            print("Spotify : aléatoire", "activé" if actif else "coupé")
            MSG_ALEA.update(texte="Aléatoire " + ("activé" if actif else "coupé"), t=time.time())
        except urllib.error.HTTPError as e:
            print("Spotify : aléatoire refusé (%s) %s" % (e.code, e.read().decode("utf-8", "ignore")[:200]))
            MSG_ALEA.update(texte={403: "Spotify refuse : Premium requis ou autorisation à renouveler",
                                   404: "Aucun appareil Spotify actif"}.get(e.code, "Spotify : erreur %d" % e.code), t=time.time())
        except Exception as e:
            print("Spotify : aléatoire impossible :", repr(e))
            MSG_ALEA.update(texte="Spotify : aléatoire impossible", t=time.time())
    threading.Thread(target=tache, daemon=True).start()


def lancer_spotify(titre, artiste, album=""):
    if SPOTIFY_CLIENT_ID and SPOTIFY_ETAT["token"] and titre:
        def tache():
            try:
                _spot_charger(titre, artiste, album)
            except Exception as e:
                print("Spotify : erreur :", repr(e))
        threading.Thread(target=tache, daemon=True).start()


if SPOTIFY_CLIENT_ID:
    threading.Thread(target=_spot_connexion, daemon=True).start()


def liste_panneau():
    """Ce qu'affiche TAB : les titres de l'album en cours si on les a, sinon l'historique de la session."""
    p = PISTES[0]
    if SPOT_LISTE["liste"] and SPOT_LISTE["pour"] == (norm(p["titre"]), norm(p["artiste"])):
        return SPOT_LISTE["liste"], True
    l = PISTES_WEB.get((norm(p["artiste"]), norm(p["album"])))
    return (l, True) if l else (HISTO, False)


def libelle_panneau():
    """(petit libellé, grand titre) de l'en-tête du panneau TAB."""
    p = PISTES[0]
    if SPOT_LISTE["liste"] and SPOT_LISTE["pour"] == (norm(p["titre"]), norm(p["artiste"])):
        return ("PLAYLIST" if SPOT_LISTE["genre"] == "playlist" else "ALBUM"), SPOT_LISTE["nom"]
    if PISTES_WEB.get((norm(p["artiste"]), norm(p["album"]))):
        return "ALBUM", p["album"]
    return "HISTORIQUE", "Titres joués"


def indice_courant(liste, album):
    t = norm(PISTES[0]["titre"])
    for i, x in enumerate(liste):
        if norm(x["titre"]) == t:
            return i
    return 0 if not album else -1


def lancer_genre(artiste, album):
    cle = (norm(artiste), norm(album))
    if artiste and cle not in GENRES_WEB:
        GENRES_WEB[cle] = None
        threading.Thread(target=_chercher_genre, args=(artiste, album), daemon=True).start()


def nom_source(appli):
    a = (appli or "").lower()
    for cle, nom in (("spotify", "SPOTIFY"), ("deezer", "DEEZER"), ("apple", "APPLE MUSIC"), ("itunes", "APPLE MUSIC"),
                     ("tidal", "TIDAL"), ("amazon", "AMAZON MUSIC"), ("edge", "EDGE"), ("chrome", "CHROME"),
                     ("firefox", "FIREFOX"), ("opera", "OPERA"), ("brave", "BRAVE"), ("vlc", "VLC")):
        if cle in a:
            return nom
    return a.replace(".exe", "").upper()[:16]


# ---------- Couleurs tirées d'une pochette (même méthode que extract_couleurs.py) ----------
N_POCHETTE = 48
SEUIL_VIVES = 0.08


def dominante(pixels):
    vives = [p for p in pixels
             if colorsys.rgb_to_hsv(p[0] / 255, p[1] / 255, p[2] / 255)[1] > 0.35
             and colorsys.rgb_to_hsv(p[0] / 255, p[1] / 255, p[2] / 255)[2] > 0.25]
    if len(vives) >= SEUIL_VIVES * len(pixels):
        pixels = vives
    seaux = {}
    for r, g, b in pixels:
        t = seaux.setdefault((r >> 5, g >> 5, b >> 5), [0, 0, 0, 0])
        t[0] += 1
        t[1] += r
        t[2] += g
        t[3] += b
    n, sr, sg, sb = max(seaux.values(), key=lambda t: t[0])
    return (round(sr / n), round(sg / n), round(sb / n))


def couleurs_depuis_grille(grille):
    n = len(grille)
    a, b = int(n * 0.06), int(n * 0.94)
    tiers = (b - a) / 3
    bandes = []
    for i in range(3):
        y0, y1 = int(a + i * tiers), int(a + (i + 1) * tiers)
        bandes.append([grille[y][x] for y in range(y0, y1) for x in range(a, b)])
    haut, milieu, bas = (dominante(p) for p in bandes)
    lueur = dominante([p for bande in bandes for p in bande])
    h, s, v = colorsys.rgb_to_hsv(*(c / 255 for c in lueur))       # le halo ne doit pas être invisible
    v = max(v, 0.5 if s > 0.15 else 0.45)
    lueur = tuple(round(c * 255) for c in colorsys.hsv_to_rgb(h, s, v))
    return [["haut", haut], ["milieu", milieu], ["bas", bas], ["lueur", lueur]]


def couleurs_depuis_octets(data):
    try:
        img = pygame.image.load(io.BytesIO(data))
        plat = pygame.Surface(img.get_size(), 0, 24)
        plat.blit(img, (0, 0))
        petit = pygame.transform.smoothscale(plat, (N_POCHETTE, N_POCHETTE))
        grille = [[tuple(petit.get_at((x, y)))[:3] for x in range(N_POCHETTE)] for y in range(N_POCHETTE)]
        return couleurs_depuis_grille(grille)
    except Exception as e:
        print("Pochette illisible :", repr(e))
        return None


def theme_auto(lueur):
    """Teinte de l'interface déduite de la couleur du halo (même logique que mes réglages à la main)."""
    h, s, v = colorsys.rgb_to_hsv(*(c / 255 for c in lueur))
    rotation = round(h * 360 - 44)
    saturation = min(1.2, max(0.25, s * 1.6))
    clair = tuple(int(c + (255 - c) * 0.55) for c in lueur)
    return rotation, saturation, clair


# ---------- Lecture de ce que joue Windows ----------
ETATS = {0: "fermé", 1: "ouvert", 2: "changement", 3: "arrêté", 4: "lecture", 5: "pause"}


def _gestionnaire():
    for prefixe in ("winrt", "winsdk"):
        try:
            mod = importlib.import_module(prefixe + ".windows.media.control")
            return mod.GlobalSystemMediaTransportControlsSessionManager, prefixe
        except ImportError:
            continue
    return None, None


class LecteurPC:
    """Surveille en arrière-plan le média en cours sur le PC. Lis .etat à tout moment (jamais bloquant)."""

    def __init__(self, intervalle=0.2):
        self.intervalle = intervalle
        self.etat = {"titre": "", "artiste": "", "album": "", "etat": "arrêté", "position": 0.0, "duree": 0.0,
                     "appli": "", "actif": False, "miniature": None}
        self.erreur = None
        self._boucle = None
        self._manager = None
        self._cle_min = None
        self._min = None

    def demarrer(self):
        self._M, self._prefixe = _gestionnaire()
        if self._M is None:
            self.erreur = ("Bibliothèque Windows introuvable : python -m pip install winrt-runtime winrt-Windows.Media.Control "
                           "winrt-Windows.Foundation winrt-Windows.Foundation.Collections")
            return False
        threading.Thread(target=self._tourner, daemon=True).start()
        return True

    def _tourner(self):
        self._boucle = asyncio.new_event_loop()
        asyncio.set_event_loop(self._boucle)
        self._boucle.run_until_complete(self._surveiller())

    async def _lire_miniature(self, props):
        ref = props.thumbnail
        if ref is None:
            return None
        flux_mod = importlib.import_module(self._prefixe + ".windows.storage.streams")
        flux = await ref.open_read_async()
        taille = int(flux.size)
        if taille <= 0 or taille > 8000000:
            return None
        tampon = flux_mod.Buffer(taille)
        await flux.read_async(tampon, taille, flux_mod.InputStreamOptions.READ_AHEAD)
        lecteur = flux_mod.DataReader.from_buffer(tampon)
        octets = bytearray(int(tampon.length))
        lecteur.read_bytes(octets)
        return bytes(octets)

    async def _surveiller(self):
        try:
            self._manager = await self._M.request_async()
        except Exception as e:
            self.erreur = "Impossible de joindre Windows : %r" % (e,)
            return
        while True:
            try:
                s = self._manager.get_current_session()
                if s is None:
                    self.etat = dict(self.etat, actif=False, etat="arrêté", miniature=None)
                else:
                    p = await s.try_get_media_properties_async()
                    info = s.get_playback_info()
                    tl = s.get_timeline_properties()
                    try:
                        code = int(info.playback_status)
                    except Exception:
                        code = 3
                    try:
                        alea = info.is_shuffle_active                  # None si l'application ne gère pas le mode aléatoire
                        alea = None if alea is None else bool(alea)
                    except Exception:
                        alea = None
                    cle = (p.title, p.artist, p.album_title, s.source_app_user_model_id)
                    if cle != self._cle_min:                       # nouveau titre : on va chercher la pochette une fois
                        self._cle_min = cle
                        try:
                            self._min = await self._lire_miniature(p)
                        except Exception as e:
                            self._min = None
                            self.erreur = "Pochette non lue (%r). Pour les couleurs de pochette : python -m pip install winrt-Windows.Storage.Streams" % (e,)
                    self.etat = {
                        "titre": p.title or "", "artiste": p.artist or "", "album": p.album_title or "",
                        "etat": ETATS.get(code, str(code)),
                        "position": self._position_reelle(tl, code), "duree": tl.end_time.total_seconds(),
                        "appli": s.source_app_user_model_id or "", "actif": True, "miniature": self._min,
                        "aleatoire": alea,
                    }
            except Exception as e:
                self.erreur = repr(e)
            await asyncio.sleep(self.intervalle)

    @staticmethod
    def _position_reelle(tl, code):
        """Windows donne la position au moment de sa dernière mise à jour : en lecture, on y ajoute le temps écoulé depuis
        (sinon le temps affiché, et donc les paroles, ont du retard)."""
        pos = tl.position.total_seconds()
        if code != 4:
            return pos
        try:
            maj = tl.last_updated_time
            if maj.tzinfo is None:
                delta = (datetime.datetime.utcnow() - maj).total_seconds()
            else:
                delta = (datetime.datetime.now(datetime.timezone.utc) - maj).total_seconds()
            if 0 <= delta < 600:
                pos += delta
        except Exception:
            pass
        return pos

    def _lancer(self, nom):
        if not self._boucle or not self._manager:
            return

        async def cmd():
            s = self._manager.get_current_session()
            if s is not None:
                await getattr(s, nom)()
        asyncio.run_coroutine_threadsafe(cmd(), self._boucle)

    def lecture_pause(self):
        self._lancer("try_toggle_play_pause_async")

    def suivant(self):
        self._lancer("try_skip_next_async")

    def precedent(self):
        self._lancer("try_skip_previous_async")

    def melanger(self, actif):
        """Active / coupe la lecture aléatoire dans l'application (si elle sait le faire)."""
        if not self._boucle or not self._manager:
            return

        async def cmd():
            s = self._manager.get_current_session()
            if s is None:
                return
            try:
                ok = await s.try_change_shuffle_active_async(bool(actif))
            except Exception as e:
                ok = False
                print("Aléatoire via Windows impossible :", repr(e))
            if not ok:
                if "spotify" in (s.source_app_user_model_id or "").lower():
                    spot_aleatoire(actif)                         # Spotify ne le propose pas à Windows : on passe par son API
                else:
                    MSG_ALEA.update(texte="Cette application ne gère pas l'aléatoire", t=time.time())
        asyncio.run_coroutine_threadsafe(cmd(), self._boucle)

    def arreter(self):
        """Stop : arrêt demandé à l'application ; si elle ne le gère pas (Spotify), pause + retour au début du titre."""
        if not self._boucle or not self._manager:
            return

        async def cmd():
            s = self._manager.get_current_session()
            if s is None:
                return
            ok = False
            try:
                ok = await s.try_stop_async()
            except Exception:
                ok = False
            if not ok:
                try:
                    await s.try_pause_async()
                except Exception:
                    pass
                try:
                    await s.try_change_playback_position_async(0)
                except Exception:
                    pass
        asyncio.run_coroutine_threadsafe(cmd(), self._boucle)

    def aller_a(self, secondes):
        """Saute à une position du titre (si l'application le permet)."""
        if not self._boucle or not self._manager:
            return

        async def cmd():
            s = self._manager.get_current_session()
            if s is not None:
                await s.try_change_playback_position_async(int(secondes * 10000000))
        asyncio.run_coroutine_threadsafe(cmd(), self._boucle)


# ---------- Réglages généraux ----------
RPM = 33.333 / 3                # vitesse du plateau : 33 tours/min divisés par 3 (mets 33.333 pour la vitesse d'un vrai 33 tours)
WIN = 900                       # taille de la fenêtre (diminue si ça ramme ou si c'est trop grand)
DISC = 600                      # diamètre du disque
POSITION_TEXTE = "centre"       # "dessous" ou "centre" (touche T pour changer en direct)
INTENSITE_BOOM = 0              # battement du disque à chaque temps : 0 = aucun, 0.05 = il grossit de 5 %
# ---------- Nouveaux éléments (touches V, O, P pour les activer / couper en direct) ----------
VISUALISEUR = True              # petit visualiseur audio discret sous l'axe (V)
ONDES = True                    # ondes sonores très fines sur le disque (O)
ANNEAU_PROGRESSION = True       # anneau de progression autour de l'axe + temps écoulé (J)
GALAXIE = False                 # effet galaxie : étoiles en spirale qui tournent et scintillent (G)
PLUIE = False                   # pluie sur une vitre : gouttes qui glissent puis tombent au sol (R)
NEIGE = False                   # chute de flocons de neige sur le disque (N)
FEUILLES = False                # feuilles d'automne qui tombent en tournoyant (L)
BROUILLARD = False               # brouillard humide qui flotte sur le disque (B)
VENT = 0                        # vent vers la droite (W) : 0 = coupé, 1 = vent + fine pluie, 2 = vent seul (sans pluie fine)
ORAGE = False                   # orage : ciel sombre, éclairs qui zèbrent le disque (E, allume aussi la pluie)
REVERB = 0                      # réverbération, 0 à 100 %
VOLUME = 70                     # volume, 0 à 100
PITCH = 0                       # pitch : 1 cran = 5 BPM de plus ou de moins (négatif = plus lent, positif = plus rapide)
PITCH_PAS_BPM = 5               # BPM par cran de pitch
PITCH_MAX = 6                   # de -6 à +6 crans (soit -30 à +30 BPM)
PITCH_F = 1.0                   # facteur de vitesse correspondant (recalculé pour chaque titre)
BLUETOOTH = True                # Bluetooth activé ? (maquette : simple interrupteur)


def facteur_pitch(piste):
    """Vitesse relative du titre : (BPM + 5 x pitch) / BPM. Sans BPM connu, 1 cran = 3 % de vitesse."""
    b = piste["bpm"]
    return max(30, b + PITCH_PAS_BPM * PITCH) / b if b else 1 + 0.03 * PITCH


DUREE_DEFAUT = 210              # durée d'un titre en secondes si elle n'est pas indiquée (210 = 3 min 30)
AUTO_SUIVANT = False            # True : passe au titre suivant quand la durée est écoulée

# ---------- L'album ----------
GENRE = ""                              # genre affiché sous le temps (rempli pour mes albums)
ALBUM = ""
HISTO = []                              # titres joués pendant la session (le plus récent en premier)
SOURCE = ""                             # application qui joue (SPOTIFY, EDGE...), affichée à la place du compteur de titres

COULEURS = {                             # palette d'attente (graphite) : remplacée dès qu'une musique joue
    "haut": (28, 29, 34),
    "milieu": (52, 54, 62),
    "bas": (88, 90, 100),
    "lueur": (120, 124, 140),
}

PISTES = [{"titre": "En attente de musique", "artiste": "Lance Spotify, Deezer, YouTube, Apple Music...", "album": "",
           "annee": "", "bpm": None, "duree": DUREE_DEFAUT}]

pygame.init()
screen = pygame.display.set_mode((WIN, WIN))
pygame.display.set_caption("Platine - live")

R = DISC // 2
CX, CY = WIN // 2, WIN // 2   # centre du disque (abaissé pour dégager le titre d'album en haut)

ACCENT = COULEURS["lueur"]
ACCENT_CLAIR = (252, 200, 160)            # orange clair : texte BPM, icônes survolées
BLANC = (245, 245, 248)
GRIS = (150, 152, 160)


# =====================================================================
#  Fabrication des éléments fixes (calculés une seule fois au démarrage)
# =====================================================================
# Position (0 = haut du disque, 1 = bas) de chaque couleur du dégradé, dans l'ordre de COULEURS (sans la lueur).
# Plus une couleur est étalée, plus elle a de présence : ici le bleu nuit et le bleu-gris dominent, le vert reste discret.
POSITIONS_COULEURS = [0.0, 0.5, 1.0]   # disque d'une seule couleur : sans effet


def couleur_a(k):
    """Couleur du dégradé à la hauteur k (0 = haut, 1 = bas), selon POSITIONS_COULEURS."""
    stops = [v for nom, v in COULEURS.items() if nom != "lueur"]
    k = min(max(k, 0.0), 1.0)
    i = 0
    while i < len(stops) - 2 and k > POSITIONS_COULEURS[i + 1]:
        i += 1
    p0, p1 = POSITIONS_COULEURS[i], POSITIONS_COULEURS[i + 1]
    u = min(max((k - p0) / (p1 - p0), 0.0), 1.0)
    a, b = stops[i], stops[i + 1]
    return tuple(int(a[j] + (b[j] - a[j]) * u) for j in range(3))


def fabriquer_disque():
    surf = pygame.Surface((DISC, DISC))
    for y in range(DISC):
        pygame.draw.line(surf, couleur_a(y / (DISC - 1)), (0, y), (DISC, y))
    # Lueur en bas à gauche : elle casse la symétrie pour qu'on voie la rotation
    lueur = pygame.Surface((DISC, DISC), pygame.SRCALPHA)
    etapes = 14
    for i in range(etapes):
        rayon = int(DISC * 0.5 * (1 - i / etapes))
        pygame.draw.circle(lueur, (*ACCENT, int(8 + i * 7)),
                           (int(DISC * 0.28), int(DISC * 0.85)), rayon)
    surf.blit(lueur, (0, 0))
    return surf.convert()


def fabriquer_fond():
    """Fond sombre avec un léger éclat au centre et une grille de points."""
    w = WIN + 40
    fond = pygame.Surface((w, w))
    fond.fill((0, 0, 0))                          # fond noir OLED pur
    n = 60
    for i in range(n):
        k = i / (n - 1)
        rayon = int(WIN * 0.85 * (1 - k))
        c = (0, 0, 0)
        pygame.draw.circle(fond, c, (w // 2, CY + 20), rayon)
    for x in range(0, w, 40):
        for y in range(0, w, 40):
            c = fond.get_at((x, y))
            fond.set_at((x, y), (min(255, c[0] + 26), min(255, c[1] + 26), min(255, c[2] + 30)))
    return fond.convert()


def fabriquer_halo(couleur=None):
    couleur = couleur or ACCENT
    halo = pygame.Surface((WIN, WIN), pygame.SRCALPHA)
    etapes = 32
    for i in range(etapes):
        rayon = R + 170 - i * (170 // etapes)
        alpha = int(4 + (i / etapes) ** 2.2 * 120)
        pygame.draw.circle(halo, (*couleur, alpha), (CX, CY), rayon)
    return halo.convert_alpha()


def fabriquer_ombre():
    """Ombre portée sous le disque : il paraît flotter au-dessus du fond."""
    ombre = pygame.Surface((WIN, WIN), pygame.SRCALPHA)
    for i in range(18):
        rayon = R + 46 - i * 3
        pygame.draw.circle(ombre, (0, 0, 0, int(6 + i * 4)), (CX + 8, CY + 30), rayon)
    return ombre.convert_alpha()


def fabriquer_cadre():
    """Bord métallique biseauté et anneau lumineux autour du disque."""
    cadre = pygame.Surface((WIN, WIN), pygame.SRCALPHA)
    for largeur, alpha in ((16, 14), (10, 26), (5, 50)):
        pygame.draw.circle(cadre, (*ACCENT, alpha), (CX, CY), R + 14, largeur)
    pygame.draw.circle(cadre, (*ACCENT, 150), (CX, CY), R + 14, 1)
    for dr, col in ((9, (26, 26, 30)), (7, (78, 82, 92)), (5, (40, 42, 48)),
                    (3, (150, 155, 166)), (1, (18, 18, 22))):
        pygame.draw.circle(cadre, (*col, 255), (CX, CY), R + dr, 3)
    rect = pygame.Rect(CX - R - 6, CY - R - 6, 2 * (R + 6), 2 * (R + 6))
    pygame.draw.arc(cadre, (235, 240, 250, 210), rect, math.radians(105), math.radians(165), 2)
    pygame.draw.arc(cadre, (235, 240, 250, 90), rect, math.radians(285), math.radians(335), 2)
    return cadre.convert_alpha()


def fabriquer_couche():
    """Couche multipliée sur le disque : bords plus sombres (volume), sillons fins, masque rond."""
    couche = pygame.Surface((DISC, DISC), pygame.SRCALPHA)
    for r in range(R, 0, -2):
        b = int(255 - 85 * (r / R) ** 2.2)
        pygame.draw.circle(couche, (b, b, b, 255), (R, R), r)
    for r in range(70, R, 5):
        b = int(255 - 85 * (r / R) ** 2.2) - 22
        pygame.draw.circle(couche, (b, b, b, 255), (R, R), r, 1)
    return couche.convert_alpha()


def fabriquer_spot():
    """Tache de lumière douce qui suit la souris."""
    taille = 420
    spot = pygame.Surface((taille, taille))
    for i in range(40):
        rayon = int(taille / 2 * (1 - i / 40))
        c = int(2 + (i / 40) ** 2 * 70)
        pygame.draw.circle(spot, (c, c, c), (taille // 2, taille // 2), rayon)
    return spot.convert()


disque_base = fabriquer_disque()
DISQUE_AFF = disque_base                 # le disque réellement dessiné : couleurs + pochette (touche C)
POCHETTE_MODE = 1                        # touche C : 0 = sans pochette, 1 = pochette en fondu, 2 = pochette bien visible
POCHETTE_CARRE = None                    # pochette recadrée en carré, à la taille du disque
POCHETTE_ALPHA = {1: 255, 2: 255}      # pochette opaque : pas de voile


POCHETTE_FIXE = False                    # touche I : la pochette reste immobile pendant que le disque tourne
POCHETTE_FIXE_SURF = None                # pochette prête à être posée sur le disque tournant (mode immobile)


def maj_disque_aff():
    """Mélange la pochette (si on en a une) avec les couleurs du disque."""
    global DISQUE_AFF, POCHETTE_FIXE_SURF
    POCHETTE_FIXE_SURF = None
    if POCHETTE_MODE == 0 or POCHETTE_CARRE is None:
        DISQUE_AFF = disque_base
        return
    cov = POCHETTE_CARRE.copy()
    if POCHETTE_MODE == 2:                       # on assombrit un peu pour que le titre reste lisible
        pass
    cov.set_alpha(POCHETTE_ALPHA[POCHETTE_MODE])
    if POCHETTE_FIXE:
        DISQUE_AFF = disque_base                 # le disque tourne, la pochette est posée par-dessus à chaque image
        POCHETTE_FIXE_SURF = cov
        return
    aff = disque_base.copy()
    aff.blit(cov, (0, 0))
    DISQUE_AFF = aff.convert()


def charger_pochette(octets):
    """Décode l'image de la pochette, la recadre en carré et la met à la taille du disque."""
    global POCHETTE_CARRE
    try:
        img = pygame.image.load(io.BytesIO(octets))
        w, h = img.get_size()
        c = min(w, h)
        carre = img.subsurface(((w - c) // 2, (h - c) // 2, c, c))
        plat = pygame.Surface((c, c), 0, 24)
        plat.blit(carre, (0, 0))
        POCHETTE_CARRE = pygame.transform.smoothscale(plat, (DISC, DISC)).convert()
    except Exception as e:
        print("Pochette illisible pour le disque :", repr(e))
        POCHETTE_CARRE = None
    maj_disque_aff()


def effacer_pochette():
    global POCHETTE_CARRE
    if POCHETTE_CARRE is not None:
        POCHETTE_CARRE = None
        maj_disque_aff()
fond = fabriquer_fond()
halo = fabriquer_halo()
# Halos de saison : la couleur du halo annonce la météo en cours (priorité : orage > neige > feuilles)
HALO_FEUILLES = fabriquer_halo((230, 120, 30))      # automne : orange feuille morte
HALO_NEIGE = fabriquer_halo((185, 225, 255))        # neige : bleu glace
HALO_ORAGE = fabriquer_halo((140, 120, 255))        # orage : violet électrique
HALO_STATIQUE = False                               # touche H : le halo ne pulse plus, il reste fixe
HALO_DIVISEUR = 1                                    # le halo bat à BPM / HALO_DIVISEUR (2 = moitié moins vite) ; n'affecte pas le BPM affiché

ombre = fabriquer_ombre()
cadre = fabriquer_cadre()
couche = fabriquer_couche()
spot = fabriquer_spot()
SPOT = spot.get_width()

disque = pygame.Surface((DISC, DISC), pygame.SRCALPHA).convert_alpha()
sheen = pygame.Surface((DISC, DISC)).convert()


def dessiner_sheen(angle_deg):
    """Deux reflets en éventail, comme sur un vrai vinyle, orientés vers la lumière."""
    sheen.fill((0, 0, 0))
    for demi, c in ((24, 7), (15, 13), (7, 22)):
        for sens in (0, 180):
            pts = [(R, R)]
            for k in range(13):
                a = math.radians(angle_deg + sens - demi + 2 * demi * k / 12)
                pts.append((R + R * 1.15 * math.cos(a), R + R * 1.15 * math.sin(a)))
            pygame.draw.polygon(sheen, (c, c, c), pts)


# ---------- Anneau de graduations (HUD) ----------
N_TICKS = 120
TICKS = [(math.sin(math.radians(i * 3)), -math.cos(math.radians(i * 3))) for i in range(N_TICKS)]
TICK_BASE = (52, 54, 62)
# Graduations aux couleurs du disque : chacune prend la couleur du dégradé à sa hauteur (bleu-vert du ciel en haut, vert des montagnes en bas).
TICK_SOMBRE = [tuple(int(c * 0.45) for c in couleur_a((sy + 1) / 2)) for sx, sy in TICKS]
TICK_CLAIR = [tuple(int(c + (255 - c) * 0.45) for c in couleur_a((sy + 1) / 2)) for sx, sy in TICKS]


def dessiner_ticks(tete, pulse, flash_piste, progression=0.0):
    """120 graduations fixes autour du disque : elles s'allument au fil du titre (progression)."""
    r1 = R + 26
    for i, (sx, sy) in enumerate(TICKS):
        inten = 0.0                                   # plus de tête qui tourne : seules la progression et l'éclair de changement allument
        inten = min(1.0, inten + flash_piste)
        if i < progression * N_TICKS:                  # graduations déjà parcourues = progression du titre
            inten = max(inten, 0.8)
        longueur = 5 + 11 * inten + 5 * pulse * inten
        col = tuple(int(TICK_SOMBRE[i][j] + (TICK_CLAIR[i][j] - TICK_SOMBRE[i][j]) * inten) for j in range(3))
        pygame.draw.line(screen, col, (CX + sx * r1, CY + sy * r1),
                         (CX + sx * (r1 + longueur), CY + sy * (r1 + longueur)), 2)


# =====================================================================
#  Textes (typographie fine, lettres espacées)
# =====================================================================
_polices = {}


# ---------- Police : Gill Sans Light (fichier fourni), sinon Futura ----------
# 1) Le premier fichier de la liste POLICE_FICHIERS présent à côté du script est utilisé (Gill Sans Light d'abord, sinon Futura Light ou Medium).
# 2) Sinon une police installée sur le PC : Futura, puis Gill Sans.
# 3) Sinon Georgia en dernier recours. Pour une autre police : change POLICE_FICHIERS ou POLICES_NOMS (noms en minuscules, sans espaces).
POLICE_FICHIERS = ["Gill_Sans_Light.otf", "FUTURALIGHT.TTF", "FUTURAMEDIUM.TTF"]   # le premier fichier trouvé à côté du script est utilisé
POLICES_NOMS = "futura,futuramedium,gillsansmt,gillsans"


def creer_police(taille, gras=False):
    import os
    for nom_fichier in POLICE_FICHIERS:
        chemin = os.path.join(os.path.dirname(os.path.abspath(__file__)), nom_fichier)
        if os.path.exists(chemin):
            f = pygame.font.Font(chemin, taille)
            f.set_bold(gras)
            return f
    if pygame.font.match_font(POLICES_NOMS):
        return pygame.font.SysFont(POLICES_NOMS, taille, bold=gras)
    return pygame.font.SysFont("georgia,palatinolinotype,timesnewroman,serif", taille, bold=gras)


def police(taille, gras=False):
    cle = (taille, gras)
    if cle not in _polices:
        _polices[cle] = creer_police(taille, gras)
    return _polices[cle]


def spaced(texte, pol, couleur, espace):
    """Texte en lettres espacées. Chaque lettre est dessinée directement à l'écran : rendu net."""
    glyphes, x = [], 0
    for c in texte:
        g = pol.render(c, True, couleur)
        glyphes.append((g, x))
        x += g.get_width() + espace
    return {"glyphes": glyphes, "w": max(1, x - espace), "h": pol.get_height(), "ombre": None}


LARGEUR_ALBUM = 640          # largeur max du titre d'album en haut à gauche : au-delà, retour à la ligne (évite l'anneau de graduations)


def lignes_album(titre):
    mots, lignes, cour = titre.split(), [], ""
    pol = police(14)
    def larg(t):
        return sum(pol.size(c)[0] + 3 for c in t)
    for m in mots:
        essai = (cour + " " + m).strip()
        if larg(essai) <= LARGEUR_ALBUM or not cour:
            cour = essai
        else:
            lignes.append(cour)
            cour = m
    if cour:
        lignes.append(cour)
    if len(lignes) > 3:
        lignes = lignes[:3]
        lignes[2] = lignes[2][:max(1, len(lignes[2]) - 1)] + "…"
    return [spaced(l, pol, (170, 172, 180), 3) for l in lignes]


def ajuster(texte, tailles, gras, couleur, espace, largeur_max):
    """Essaie les tailles de la plus grande à la plus petite ; si même la plus petite dépasse, coupe le texte avec « … »."""
    for taille in tailles:
        s = spaced(texte, police(taille, gras), couleur, espace)
        if s["w"] <= largeur_max:
            return s
    lo, hi = 0, len(texte)
    while lo < hi:
        mil = (lo + hi + 1) // 2
        if spaced(texte[:mil].rstrip() + "…", police(tailles[-1], gras), couleur, espace)["w"] <= largeur_max:
            lo = mil
        else:
            hi = mil - 1
    return spaced(texte[:lo].rstrip() + "…", police(tailles[-1], gras), couleur, espace)


LARGEUR_TITRE_DISQUE = 420          # largeur max d'une ligne du titre sur le disque (reste dans le disque)


def lignes_titre_disque(titre):
    """Titre sur le disque : une ligne si possible, sinon le reste passe à la ligne (2 puis 3 lignes), sans sortir du disque."""
    def decouper(taille, nb_max):
        pol = police(taille, True)
        mots, lignes, cour = titre.split(), [], ""
        for m in mots:
            essai = (cour + " " + m).strip()
            if spaced(essai, pol, BLANC, 2)["w"] <= LARGEUR_TITRE_DISQUE or not cour:
                cour = essai
            else:
                lignes.append(cour)
                cour = m
        lignes.append(cour)
        ok = len(lignes) <= nb_max and all(spaced(l, pol, BLANC, 2)["w"] <= LARGEUR_TITRE_DISQUE for l in lignes)
        return lignes, ok
    for taille, nb in ((24, 1), (24, 2), (21, 2), (18, 2), (16, 3), (14, 3)):
        lignes, ok = decouper(taille, nb)
        if ok:
            return [avec_ombre(spaced(l, police(taille, True), BLANC, 2)) for l in lignes]
    lignes, _ = decouper(14, 3)                       # vraiment trop long : 3 lignes, la dernière coupée avec « … »
    lignes = lignes[:3]
    dernier = ajuster(lignes[-1] if len(lignes) == 3 else lignes[-1], (14,), True, BLANC, 2, LARGEUR_TITRE_DISQUE)
    haut = [avec_ombre(spaced(l, police(14, True), BLANC, 2)) for l in lignes[:-1]]
    return haut + [avec_ombre(dernier)]


def avec_ombre(t):
    ombre = []
    for g, x in t["glyphes"]:
        noir = g.copy()
        noir.fill((0, 0, 0, 255), special_flags=pygame.BLEND_RGBA_MULT)
        ombre.append((noir, x))
    t["ombre"] = ombre
    return t


# ---------- Paroles synchronisées (LRCLIB : gratuit, sans clé, fourni par une communauté) — touche K ----------
PAROLES_ON = False                   # P : active les paroles (la pochette et les ondes s'effacent, puis reviennent)
PAROLES = {}                         # (artiste, titre) -> None (recherche en cours) | {"t": [secondes], "txt": [lignes]} (vide si introuvable)
PAR_ETAT = {"cle": None, "idx": -2, "t": 0.0}
LARGEUR_PAROLES = 460                # largeur max d'une ligne de paroles sur le disque (au-delà : retour à la ligne, 2 lignes max)
_par_lignes_cache = {}


def _lrc(texte):
    sortie = []
    for ligne in texte.splitlines():
        stamps = re.findall(r"\[(\d+):(\d+(?:[.,]\d+)?)\]", ligne)
        if not stamps:
            continue
        mots = re.sub(r"\[[^\]]*\]", "", ligne).strip()
        for m, sec in stamps:
            sortie.append((int(m) * 60 + float(sec.replace(",", ".")), mots))
    sortie.sort(key=lambda x: x[0])
    return {"t": [x[0] for x in sortie], "txt": [x[1] for x in sortie]}


def _chercher_paroles(artiste, titre, album, duree):
    cle = (norm(artiste), norm(titre))
    res = {"t": [], "txt": []}
    try:
        q = {"artist_name": artiste, "track_name": titre}
        if album:
            q["album_name"] = album
        if duree and duree > 1:
            q["duration"] = int(round(duree))
        try:
            d = _requete_json("https://lrclib.net/api/get?" + urllib.parse.urlencode(q))
        except urllib.error.HTTPError:
            d = None                                              # 404 : pas de correspondance exacte, on cherche plus large
        if not d or not d.get("syncedLyrics"):
            court = re.split(r"\s[-–(\[]", titre)[0].strip() or titre          # sans « - Remastered », « (feat. ...) »
            r = _requete_json("https://lrclib.net/api/search?" + urllib.parse.urlencode({"track_name": court, "artist_name": artiste}))
            cand = [x for x in r if x.get("syncedLyrics") and meme_artiste(artiste, x.get("artistName", ""))]
            if duree and duree > 1:
                cand.sort(key=lambda x: abs((x.get("duration") or 0) - duree))
            d = cand[0] if cand else None
        if d and d.get("syncedLyrics"):
            res = _lrc(d["syncedLyrics"])
    except Exception as e:
        print("Paroles : recherche impossible :", repr(e))
    print("Paroles pour", artiste, "/", titre, "->", ("%d lignes" % len(res["t"])) if res["t"] else "(rien de synchronisé)")
    PAROLES[cle] = res


def lancer_paroles(artiste, titre, album, duree):
    cle = (norm(artiste), norm(titre))
    if artiste and titre and cle not in PAROLES:
        PAROLES[cle] = None
        threading.Thread(target=_chercher_paroles, args=(artiste, titre, album, duree), daemon=True).start()


PAR_SAUVE = {"pochette": 1, "ondes": True}          # état de la pochette et des ondes avant l'activation des paroles
PAR_ALPHA_AVANT = [0.55, 0.36, 0.22, 0.12]           # transparence des lignes déjà chantées (de la plus proche à la plus lointaine)
PAR_ALPHA_APRES = [0.55, 0.36, 0.22]                 # idem pour les lignes à venir
PAR_X, PAR_HAUT, PAR_BAS_HAUT = 270, -238, -46         # zone des paroles : largeur, haut et bas (par rapport au centre du disque), tout au-dessus de l'axe
PAROLES_DECALAGE = {}                                 # réglage par titre (en secondes) : PageUp = paroles plus tôt, PageDown = plus tard (pas de 0,2 s)
FICHIER_DECALAGES = os.path.join(os.path.dirname(os.path.abspath(__file__)), "paroles_decalages.json")     # mémorisé d'une session à l'autre
try:
    with open(FICHIER_DECALAGES, encoding="utf-8") as _f:
        PAROLES_DECALAGE.update(json.load(_f))
except Exception:
    pass


def _cle_decalage():
    p = PISTES[0]
    return norm(p["artiste"]) + "|" + norm(p["titre"])


def decalage_titre():
    return PAROLES_DECALAGE.get(_cle_decalage(), 0.0)


def regler_decalage(pas):
    k = _cle_decalage()
    v = round(PAROLES_DECALAGE.get(k, 0.0) + pas, 1)
    if v:
        PAROLES_DECALAGE[k] = v
    else:
        PAROLES_DECALAGE.pop(k, None)
    try:
        with open(FICHIER_DECALAGES, "w", encoding="utf-8") as f:
            json.dump(PAROLES_DECALAGE, f, ensure_ascii=False, indent=1)
    except Exception as e:
        print("Décalage des paroles non enregistré :", repr(e))
    return v
PAR_Y_COURANTE = -56                                 # le bas de la ligne en cours, juste au-dessus de l'axe
PAR_Y_SUIVANTES = 56                                 # début des lignes à venir, juste en dessous de l'axe
_par_msg = {}


def basculer_paroles():
    """P : les paroles prennent la place de la pochette et des ondes, qui reviennent quand on réappuie."""
    global PAROLES_ON, POCHETTE_MODE, ONDES
    PAROLES_ON = not PAROLES_ON
    if PAROLES_ON:
        PAR_SAUVE.update(pochette=POCHETTE_MODE, ondes=ONDES)
        POCHETTE_MODE = 0
        ONDES = False
    else:
        POCHETTE_MODE = PAR_SAUVE["pochette"]
        ONDES = PAR_SAUVE["ondes"]
    maj_disque_aff()


def paroles_du_titre():
    p = PISTES[0]
    return PAROLES.get((norm(p["artiste"]), norm(p["titre"])))


def paroles_visibles():
    l = paroles_du_titre()
    return bool(PAROLES_ON and l and l["t"])


def _lignes_paroles(texte):
    if texte not in _par_lignes_cache:
        pol = police(17)
        lignes, cour = [], ""
        for m in texte.split():
            essai = (cour + " " + m).strip()
            if pol.size(essai)[0] <= PAR_X or not cour:
                cour = essai
            else:
                lignes.append(cour)
                cour = m
        if cour:
            lignes.append(cour)
        if len(lignes) > 3:
            lignes = lignes[:2] + [lignes[2] + "…"]
        if len(_par_lignes_cache) > 300:
            _par_lignes_cache.clear()
        _par_lignes_cache[texte] = [avec_ombre(spaced(l, pol, (246, 240, 228), 1)) for l in lignes]
    return _par_lignes_cache[texte]


def _hauteur(lignes):
    return sum(l["h"] + 1 for l in lignes)


def _poser_bloc(lignes, y_haut, alpha, decalage=0):
    y = y_haut
    for l in lignes:
        poser(l, CX, y + l["h"] // 2 + decalage, alpha, 0)
        y += l["h"] + 1


def dessiner_paroles(now, temps):
    """Zone des paroles, au-dessus de l'axe : 4 lignes — celle d'avant, la ligne en cours (2e), puis les deux suivantes."""
    if not PAROLES_ON:
        return
    l = paroles_du_titre()
    if not l or not l["t"]:
        cle = "rech" if l is None else "non"
        if cle not in _par_msg:
            _par_msg[cle] = avec_ombre(spaced("RECHERCHE DES PAROLES…" if cle == "rech" else "PAROLES INTROUVABLES", police(13), (205, 200, 190), 2))
        poser(_par_msg[cle], CX, CY - 150, 1.0, 0)
        return
    p = PISTES[0]
    cle_t = (norm(p["artiste"]), norm(p["titre"]))
    idx = bisect.bisect_right(l["t"], temps + decalage_titre() + 0.1) - 1
    if PAR_ETAT["cle"] != cle_t or PAR_ETAT["idx"] != idx:
        PAR_ETAT.update(cle=cle_t, idx=idx, t=now)
    e = ease(min(1.0, (now - PAR_ETAT["t"]) / 0.35))
    glisse = int((1 - e) * 22)                              # tout remonte doucement quand la ligne change
    # les 4 lignes (en sautant les passages instrumentaux) : (indice, rôle)
    lignes = []
    k = idx - 1
    while k >= 0 and not l["txt"][k]:
        k -= 1
    lignes.append((k, "avant"))
    lignes.append((idx, "cours"))
    k = idx + 1
    for _ in range(2):
        while k < len(l["txt"]) and not l["txt"][k]:
            k += 1
        lignes.append((k, "apres"))
        k += 1
    y = CY + PAR_HAUT + glisse
    bas = CY + PAR_BAS_HAUT
    n_apres = 0
    for k, role in lignes:
        if k < 0 or k >= len(l["txt"]) or not l["txt"][k]:
            if role == "cours":
                y += 24                                       # pas de ligne en cours (intro / pause instrumentale) : on garde la place
            continue
        bloc = _lignes_paroles(l["txt"][k])
        if y + _hauteur(bloc) > bas + glisse and role != "cours":
            break                                              # plus de place au-dessus de l'axe : on n'affiche pas la suite
        if role == "avant":
            a = 1 - 0.5 * e if k == idx - 1 else 0.5
            a = 0.5 if e >= 1 else a
        elif role == "cours":
            a = 0.62 + 0.38 * e
        else:
            n_apres += 1
            a = 0.62 if n_apres == 1 else 0.38
            if n_apres == 2:
                a = 0.38 * (0.6 + 0.4 * e)
        _poser_bloc(bloc, y, a)
        y += _hauteur(bloc) + 7


def construire_textes(piste, numero):
    bpm = round(piste["bpm"] * facteur_pitch(piste)) if piste["bpm"] else None   # le pitch change le BPM affiché
    titre = piste["titre"].upper()
    artiste = piste["artiste"].upper()
    album_annee = " · ".join(x for x in (piste['album'], piste['annee']) if x).upper()
    meta = album_annee + (f" · {bpm} BPM" if bpm else "")
    return {
        "titre": ajuster(titre, (36, 32, 28, 24), True, BLANC, 4, WIN - 100),
        "artiste": ajuster(artiste, (22, 20, 18), False, (190, 192, 200), 2, WIN - 100),
        "meta": spaced(meta, police(17), ACCENT_CLAIR, 2),
        "titre_c": lignes_titre_disque(titre),
        "artiste_c": avec_ombre(ajuster(artiste, (16, 14, 13), False, (235, 235, 240), 1, 480)),
        "meta_c": avec_ombre(spaced(album_annee, police(14), (240, 230, 205), 2)),
        "bpm_c": avec_ombre(spaced(f"{bpm} BPM", police(14), ACCENT_CLAIR, 2)) if bpm else None,
        "compteur": spaced(SOURCE, police(22), BLANC, 3),
        "album_label": spaced(piste["album"].upper(), police(14), (170, 172, 180), 3),
        "album_lignes": lignes_album(piste["album"].upper()),
    }


AIDE = spaced("GAUCHE DROITE  PISTE    ESPACE  PAUSE    TAB  LISTE DES TITRES    Q  SON    T  TEXTE    ÉCHAP  QUITTER",
              police(12), (120, 122, 132), 1)
AIDE2 = spaced("V  O  P  PAROLES  J  ANNEAU  G  R  N  F  L  S  D  DÉCORS  K  AUTRE PHOTO  E  W  EFFETS    H  HALO FIXE    7  GRAIN FILM    X  RESET MÉTÉO    HAUT BAS  VOLUME", police(12), (120, 122, 132), 1)


def ease(p):
    return 1 - (1 - p) ** 3


def poser(t, cx, cy, e, decalage=16):
    y = int(cy + (1 - e) * decalage) - t["h"] // 2
    x0 = int(cx) - t["w"] // 2
    alpha = int(255 * e)
    if t["ombre"]:
        for g, x in t["ombre"]:
            g.set_alpha(alpha)
            screen.blit(g, (x0 + x + 2, y + 2))
    for g, x in t["glyphes"]:
        g.set_alpha(alpha)
        screen.blit(g, (x0 + x, y))


# ---------- Effet galaxie : étoiles en spirale qui scintillent ----------
N_ETOILES = 208                     # nombre d'étoiles (208 = 40 % de 520)
ZONE_CENTRE = 135                   # rayon (en pixels) de la zone centrale où l'on retire des étoiles
CENTRE_GARDE = 0.5                  # part des étoiles gardées dans cette zone (0.5 = on en retire la moitié)
GAL_VITESSE = -6.0                  # degrés par seconde (négatif = sens inverse du disque)
galaxie_surf = pygame.Surface((DISC, DISC), pygame.SRCALPHA).convert_alpha()


def fabriquer_etoiles(n):
    rnd = random.Random(5)
    etoiles = []
    for i in range(n):
        bras = i % 3
        r = (rnd.random() ** 1.5) * R * 0.94                          # plus denses vers le centre
        theta = bras * 2 * math.pi / 3 + 2.6 * math.pi * (r / R) + rnd.gauss(0, 0.18 + 0.35 * r / R)
        taille = rnd.choices((1, 2, 3), weights=(70, 25, 5))[0]
        lum = 0.35 + 0.65 * rnd.random()
        vit = 1.0 + 2.5 * rnd.random()                                # vitesse de scintillement
        phase = rnd.random() * 6.28
        m = rnd.random() * 0.6                                        # du blanc vers la couleur d'accent
        col = tuple(int(255 * (1 - m) + ACCENT_CLAIR[j] * m) for j in range(3))
        etoiles.append((r * math.cos(theta), r * math.sin(theta), taille, lum, vit, phase, col))
    # Moins d'étoiles au centre, pour qu'elles ne gênent pas le texte (mode « centre », touche T)
    gardees, cumul = [], 0.0
    for e in etoiles:
        if math.hypot(e[0], e[1]) < ZONE_CENTRE:
            cumul += CENTRE_GARDE
            if cumul < 1:
                continue                      # cette étoile centrale est supprimée
            cumul -= 1
        gardees.append(e)
    return gardees


ETOILES = fabriquer_etoiles(N_ETOILES)
angle_galaxie = 0.0


def dessiner_galaxie(now, dt, ratio, pulse):
    global angle_galaxie
    angle_galaxie += GAL_VITESSE * ratio * dt                         # tourne avec l'inertie du disque
    rot = math.radians(angle_galaxie)
    c, s = math.cos(rot), math.sin(rot)
    boost = 1 + 0.5 * pulse                                           # les étoiles brillent sur le temps
    galaxie_surf.fill((0, 0, 0, 0))
    for x0, y0, taille, lum, vit, phase, col in ETOILES:
        x = x0 * c - y0 * s
        y = x0 * s + y0 * c
        scint = 0.6 + 0.4 * math.sin(now * vit + phase)
        a = int(min(255, 210 * lum * scint * boost))
        galaxie_surf.fill((*col, a), (int(R + x), int(R + y), taille, taille))
    screen.blit(galaxie_surf, (CX - R, CY - R))


# ---------- Feux d'artifice (touche F) : les fusées partent du bas, explosent n'importe où, même hors du disque ----------
FEUX = False                         # touche F : feux d'artifice
FEUX_COULEURS = [(255, 70, 60), (255, 170, 40), (255, 235, 120), (90, 230, 120), (70, 170, 255), (190, 110, 255), (255, 110, 200), (240, 240, 255)]
FEUX_NIV = 10                        # niveaux de luminosité précalculés (pour le fondu des étincelles)
_feux_sprites = {}


def _feu_sprite(ic, niv, gros):
    cle = (ic, niv, gros)
    if cle not in _feux_sprites:
        r = 9 if gros else 5
        sp = pygame.Surface((2 * r + 1, 2 * r + 1))
        f = (niv + 1) / FEUX_NIV
        base = FEUX_COULEURS[ic]
        for k in range(r, 0, -1):
            t = (1 - k / r) ** 1.6
            c = tuple(int(min(255, (v * t + (255 * t * t if k < r * 0.4 else 0)) * f)) for v in base)
            pygame.draw.circle(sp, c, (r, r), k)
        _feux_sprites[cle] = sp.convert()
    return _feux_sprites[cle]


FUSEES = []                          # [x, y, vx, vy, y_explosion, couleur]
ETINCELLES = []                      # [x, y, vx, vy, vie, vie_max, couleur, gros]
feux_prochain = [0.0]
feux_dernier = [0.0]
_rf = random.Random()


FEUX_CYCLE = [None]                  # instant où le cycle démarre (None = pas démarré : il démarre quand la musique joue)
FEUX_IDX = [0]                       # prochain événement du programme
FEUX_FIN_CYCLE = 36.0                # le programme dure 36 s puis revient à la normale et recommence
FINALE_DEBUT = 20.0                  # le bouquet final dure de 20 s à 36 s (fusées doublées)
FEUX_PROG = [(8.0, "duo"), (16.0, "duo"), (20.0, "quad"), (24.0, "quad_ensemble"), (28.0, "quad"), (32.0, "quad_ensemble")]   # (seconde, type d'étoiles filantes)
ETOILES_FIL = []                     # [départ_x, départ_y, cible_x, cible_y, t_départ, durée, historique, groupe, finale]
FLASH_IMPACT = [-99.0]
_groupe = [0]
_flash_base = None


def feux_etoiles_filantes(now, genre):
    _groupe[0] += 1
    if genre == "duo":                                            # une à gauche, une à droite, en même temps, depuis le haut
        for dx in (-40, WIN + 40):
            ETOILES_FIL.append([dx, WIN * 0.10, CX, CY, now, 1.5, [], _groupe[0], False])
    else:                                                         # bouquet final : 2 à gauche (bas et haut), puis 2 à droite (« quad_ensemble » : les 4 en même temps)
        ensemble = genre == "quad_ensemble"
        for k, dx in enumerate((-40, WIN + 40)):
            g = _groupe[0] + (0 if ensemble else k)
            for dy in (WIN * 0.92, WIN * 0.08):
                ETOILES_FIL.append([dx, dy, CX, CY, now + (0 if ensemble else 0.9 * k), 1.5, [], g, True])
        _groupe[0] += 1


def feux_flash(now):
    global _flash_base
    t = now - FLASH_IMPACT[0]
    if t > 0.6:
        return
    if _flash_base is None:
        rayon = 330
        _flash_base = pygame.Surface((rayon * 2, rayon * 2))
        for k in range(rayon, 0, -3):
            v = int(255 * (1 - k / rayon) ** 2.2)
            pygame.draw.circle(_flash_base, (v, v, int(v * 0.9)), (rayon, rayon), k)
        _flash_base = _flash_base.convert()
    v = int(255 * (1 - t / 0.6) ** 1.5)
    g = _flash_base.copy()
    g.fill((v, v, v), special_flags=pygame.BLEND_RGB_MULT)
    screen.blit(g, (CX - 330, CY - 330), special_flags=pygame.BLEND_RGB_ADD)


def feux_etoiles(now):
    for e in ETOILES_FIL[:]:
        p = (now - e[4]) / e[5]
        if p < 0:
            continue                                              # pas encore parti (paire de droite)
        if p >= 1.0:
            ETOILES_FIL.remove(e)
            if not any(x[7] == e[7] for x in ETOILES_FIL):         # la dernière étoile du groupe arrive : une seule explosion
                FLASH_IMPACT[0] = now
                for ic in ((7, 2, 1, 7, 3, 4) if e[8] else (7, 2, 1, 7)):
                    feux_exploser(CX, CY, ic)
            continue
        q = p * p                                                 # elle accélère jusqu'à l'impact
        x = e[0] + (e[2] - e[0]) * q
        y = e[1] + (e[3] - e[1]) * q
        e[6].append((x, y))
        del e[6][:-18]
        n = len(e[6])
        for i, (hx, hy) in enumerate(e[6]):
            niv = max(0, int((FEUX_NIV - 1) * (i + 1) / n * 0.85))
            spr = _feu_sprite(7 if i > n - 4 else 2, niv, i > n - 6)
            screen.blit(spr, (int(hx) - spr.get_width() // 2, int(hy) - spr.get_height() // 2), special_flags=pygame.BLEND_RGB_ADD)


def feux_exploser(x, y, ic):
    forme = _rf.choice(("sphere", "anneau", "double"))
    n = _rf.randint(55, 85)
    vmax = _rf.uniform(185, 300)
    for k in range(n):
        a = 2 * math.pi * k / n + _rf.uniform(-0.05, 0.05)
        if forme == "anneau":
            v = vmax
        elif forme == "double":
            v = vmax * (1.0 if k % 2 else 0.55)
        else:
            v = vmax * math.sqrt(_rf.random())
        col = ic if _rf.random() < 0.85 else _rf.randrange(len(FEUX_COULEURS))
        vie = _rf.uniform(1.2, 2.0)
        ETINCELLES.append([x, y, math.cos(a) * v, math.sin(a) * v, vie, vie, col, _rf.random() < 0.35])
    del ETINCELLES[:-700]


def dessiner_feux(now, dt, ratio, pulse, mode="lecture"):
    """mode : 'lecture' (le programme avance), 'pause' (il se fige), 'fin' (musique terminée : tout s'arrête et se remet à zéro)."""
    if mode == "fin":
        FUSEES.clear()
        ETINCELLES.clear()
        ETOILES_FIL.clear()
        FEUX_CYCLE[0] = None
        FEUX_IDX[0] = 0
        return
    if FEUX_CYCLE[0] is None:
        if mode != "lecture":
            return
        FEUX_CYCLE[0] = now
        FEUX_IDX[0] = 0
    if mode == "pause":
        FEUX_CYCLE[0] += dt
    el = now - FEUX_CYCLE[0]
    while FEUX_IDX[0] < len(FEUX_PROG) and el >= FEUX_PROG[FEUX_IDX[0]][0]:
        feux_etoiles_filantes(now, FEUX_PROG[FEUX_IDX[0]][1])
        FEUX_IDX[0] += 1
    if el >= FEUX_FIN_CYCLE:                                      # retour à la normale, le programme recommence
        FEUX_CYCLE[0] += FEUX_FIN_CYCLE
        FEUX_IDX[0] = 0
    finale = FINALE_DEBUT <= el < FEUX_FIN_CYCLE
    feux_etoiles(now)
    feux_flash(now)
    # lancement : au hasard, plus souvent quand la musique joue, et sur les grosses caisses
    mult = 2.0 if finale else 1.0                              # bouquet final : deux fois plus de fusées
    if ratio > 0.05 and now >= feux_prochain[0]:
        feux_prochain[0] = now + _rf.uniform(0.25, 0.7) / max(0.4, ratio) / mult
        lancer = True
    elif ratio > 0.05 and pulse > 0.95 and now - feux_dernier[0] > 0.45 / mult:
        lancer = True
    else:
        lancer = False
    if lancer:
        feux_dernier[0] = now
        x = _rf.uniform(WIN * 0.08, WIN * 0.92)
        FUSEES.append([x, WIN + 5, _rf.uniform(-25, 25), -_rf.uniform(520, 700), _rf.uniform(WIN * 0.08, WIN * 0.5), _rf.randrange(len(FEUX_COULEURS))])
    for f in FUSEES[:]:
        f[0] += f[2] * dt
        f[1] += f[3] * dt
        f[3] *= max(0.0, 1 - 0.6 * dt)
        if f[1] <= f[4] or f[3] > -120:
            feux_exploser(f[0], f[1], f[5])
            FUSEES.remove(f)
            continue
        screen.blit(_feu_sprite(f[5], FEUX_NIV - 1, False), (int(f[0]) - 5, int(f[1]) - 5), special_flags=pygame.BLEND_RGB_ADD)
        screen.blit(_feu_sprite(f[5], 3, False), (int(f[0] - f[2] * 0.03) - 5, int(f[1] + 14) - 5), special_flags=pygame.BLEND_RGB_ADD)
    freins = max(0.0, 1 - 1.3 * dt)
    for s in ETINCELLES[:]:
        s[4] -= dt
        if s[4] <= 0:
            ETINCELLES.remove(s)
            continue
        s[2] *= freins
        s[3] = s[3] * freins + 130 * dt                 # gravité
        s[0] += s[2] * dt
        s[1] += s[3] * dt
        niv = max(0, min(FEUX_NIV - 1, int(FEUX_NIV * (s[4] / s[5]) ** 0.8)))
        if s[4] < 0.35 and int(now * 30 + s[0]) % 2:    # scintillement à la fin
            continue
        spr = _feu_sprite(s[6], niv, s[7])
        screen.blit(spr, (int(s[0]) - spr.get_width() // 2, int(s[1]) - spr.get_height() // 2), special_flags=pygame.BLEND_RGB_ADD)


# ---------- Coucher de soleil (touche S) : ciel, soleil et mer à l'intérieur du disque + halo orange autour ----------
SUNSET = False
SUNSET_DESCENTE = 240.0              # le soleil met 4 minutes à se cacher dans l'eau
SUNSET_REMONTEE = 60.0               # puis il remonte doucement et le cycle recommence
SUNSET_T0 = [0.0]                    # instant où S a été activé (le coucher repart du haut)
SUNSET_FORCE = 1.0                   # intensité générale : 0 = invisible, 1 = franc
HORIZON_D = int(R * 1.42)            # ligne d'horizon, en pixels depuis le haut du disque
SOLEIL_DX = 0                        # le soleil et son reflet sont pile au milieu du disque
HALO_SUNSET = fabriquer_halo((255, 120, 50))      # halo orange autour du disque


def _lueur_sunset(rayon, coef):
    sp = pygame.Surface((rayon * 2, rayon * 2))
    for k in range(rayon, 0, -2):
        t = (1 - k / rayon) ** 2.0
        pygame.draw.circle(sp, (int(255 * t * coef), int(150 * t * coef), int(60 * t * coef)), (rayon, rayon), k)
    return sp.convert()


SUNSET_LUEUR = _lueur_sunset(150, 0.55 * SUNSET_FORCE)
SUNSET_NOYAU = _lueur_sunset(26, 1.0 * SUNSET_FORCE)
SUNSET_CIEL = pygame.Surface((DISC, DISC))                       # ajouté à la lumière du disque : violet en haut, orange à l'horizon
for _y in range(DISC):
    _t = min(1.0, _y / HORIZON_D)
    _a = (_t ** 1.8)
    _c = (int((16 + 70 * _a) * SUNSET_FORCE), int((6 + 34 * _a) * SUNSET_FORCE), int((34 - 22 * _a) * SUNSET_FORCE))
    pygame.draw.line(SUNSET_CIEL, _c if _y < HORIZON_D else (0, 0, 0), (0, _y), (DISC, _y))
SUNSET_CIEL = SUNSET_CIEL.convert()
SUNSET_MER = pygame.Surface((DISC, DISC))                        # multiplié : la mer est plus sombre que le ciel
SUNSET_MER.fill((255, 255, 255))
SUNSET_MER_TEINTE = pygame.Surface((DISC, DISC))                 # ajouté : mer bleu-gris, un peu orangée près de l'horizon
for _y in range(HORIZON_D, DISC):
    _t = (_y - HORIZON_D) / max(1, DISC - HORIZON_D)
    _v = 150 - 75 * _t
    pygame.draw.line(SUNSET_MER, (int(_v * 0.85), int(_v * 0.92), int(_v * 1.0)), (0, _y), (DISC, _y))
    _o = (1 - _t) ** 2
    pygame.draw.line(SUNSET_MER_TEINTE, (int((8 + 42 * _o) * SUNSET_FORCE), int((16 + 18 * _o) * SUNSET_FORCE), int((32 - 8 * _o) * SUNSET_FORCE)), (0, _y), (DISC, _y))
SUNSET_MER = SUNSET_MER.convert()
SUNSET_MER_TEINTE = SUNSET_MER_TEINTE.convert()
_rg = random.Random(11)
GLITTER_RANGEES = 30
GLITTER = [[(_rg.uniform(-1, 1), _rg.uniform(5, 16), _rg.uniform(0, 6.28)) for _ in range(5)] for _ in range(GLITTER_RANGEES)]   # traînée de reflets : traits courts et scintillants


def dessiner_sunset_disque(now):
    """Ciel + soleil + mer posés sur le disque (avant le masque rond : rien ne dépasse du vinyle)."""
    disque.blit(SUNSET_CIEL, (0, 0), special_flags=pygame.BLEND_RGB_ADD)
    x = R + SOLEIL_DX
    y_haut, y_bas = HORIZON_D - R * 0.65, HORIZON_D + 80
    ph = (now - SUNSET_T0[0]) % (SUNSET_DESCENTE + SUNSET_REMONTEE)
    if ph < SUNSET_DESCENTE:
        y = y_haut + (y_bas - y_haut) * (ph / SUNSET_DESCENTE)    # descente régulière sur 4 minutes
    else:
        v = (ph - SUNSET_DESCENTE) / SUNSET_REMONTEE
        y = y_bas + (y_haut - y_bas) * (0.5 - 0.5 * math.cos(math.pi * v))
    disque.blit(SUNSET_LUEUR, (int(x) - 150, int(y) - 150), special_flags=pygame.BLEND_RGB_ADD)
    disque.blit(SUNSET_NOYAU, (int(x) - 26, int(y) - 26), special_flags=pygame.BLEND_RGB_ADD)
    disque.blit(SUNSET_MER, (0, 0), special_flags=pygame.BLEND_RGB_MULT)
    disque.blit(SUNSET_MER_TEINTE, (0, 0), special_flags=pygame.BLEND_RGB_ADD)
    force = max(0.0, min(1.0, (HORIZON_D - y + 12) / (R * 0.2)))      # le reflet s'efface quand le soleil se couche
    if force > 0.01:
        mer_tmp.fill((0, 0, 0))
        haut = DISC - HORIZON_D
        for k in range(GLITTER_RANGEES):                       # colonne de reflets sous le soleil : étroite à l'horizon, large en bas
            t = k / GLITTER_RANGEES
            ly = 3 + (t ** 1.2) * (haut - 10)
            larg = 5 + t * 34
            fade = (1 - t) ** 0.8
            for dx, ln, ph in GLITTER[k]:
                f = 0.3 + 0.7 * max(0.0, math.sin(now * 2.6 + ph)) ** 1.5
                c = min(255, int(300 * force * fade * f * SUNSET_FORCE))
                if c < 8:
                    continue
                x0 = x + dx * larg - ln * (0.5 + t)
                pygame.draw.line(mer_tmp, (c, int(c * 0.72), int(c * 0.42)), (x0, ly), (x0 + ln * (1 + 2 * t), ly), 2 if t < 0.6 else 1)
        disque.blit(mer_tmp, (0, HORIZON_D), special_flags=pygame.BLEND_RGB_ADD)


mer_tmp = pygame.Surface((DISC, DISC - HORIZON_D))


# ---------- Décors (touche D) : vidéos ou photos du dossier « decors », dans le disque (aucun dessin) ----------
DECOR = 0                                    # 0 = aucun, 1 = New York, 2 = Los Angeles, 3 = montagnes, 4 = Grand Canyon
DECOR_NOMS = ["", "NEW YORK", "LOS ANGELES", "MONTAGNES", "GRAND CANYON", "MIAMI", "SOUTHERN CALIFORNIA", "OREGON", "MONT BLANC", "HONG KONG",
              "CAP TOWN", "RIO", "SAN JUAN", "TOKYO", "LONDRES", "PARIS", "SYDNEY", "DÉSERT D'OMAN"]


HALOS_DECOR = {}


# Lieux ajoutés (n : dossier, recherche photo, nom, couleur du halo, haut du ciel, bas du ciel). Pas de décor dessiné : vidéos (dossier decors/<dossier>/), photo (decors/<dossier>.jpg).
DESTINATIONS = {
    5: ("miami", "Miami Beach aerial", "MIAMI", (255, 110, 170), (40, 20, 90), (255, 130, 140)),
    6: ("southerncalifornia", "Southern California coast", "SOUTHERN CALIFORNIA", (255, 170, 80), (50, 90, 170), (255, 190, 120)),
    7: ("oregon", "Oregon forest waterfall", "OREGON", (90, 200, 120), (20, 70, 60), (110, 170, 120)),
    8: ("montblanc", "Mont Blanc", "MONT BLANC", (130, 170, 255), (30, 60, 140), (190, 215, 245)),
    9: ("hongkong", "Hong Kong skyline night", "HONG KONG", (255, 80, 120), (10, 10, 50), (70, 40, 110)),
    10: ("captown", "Cape Town Table Mountain", "CAP TOWN", (255, 150, 90), (30, 70, 150), (240, 170, 120)),
    11: ("rio", "Rio de Janeiro", "RIO", (255, 200, 60), (20, 110, 170), (250, 210, 120)),
    12: ("sanjuan", "San Juan Puerto Rico", "SAN JUAN", (255, 140, 90), (20, 100, 170), (255, 170, 120)),
    13: ("tokyo", "Tokyo skyline", "TOKYO", (255, 90, 160), (20, 20, 70), (200, 80, 140)),
    14: ("londres", "London Thames", "LONDRES", (200, 180, 255), (50, 60, 90), (170, 170, 190)),
    15: ("paris", "Paris Eiffel Tower", "PARIS", (255, 190, 110), (40, 40, 110), (240, 170, 140)),
    16: ("sydney", "Sydney Opera House", "SYDNEY", (90, 190, 255), (20, 90, 170), (240, 180, 130)),
    17: ("desertoman", "Oman desert Wahiba Sands dunes", "DÉSERT D'OMAN", (255, 160, 60), (120, 50, 40), (255, 190, 100)),
}


HALO_DECOR_COULEURS = {1: (150, 90, 230), 3: (90, 150, 240), 4: (235, 110, 50)}
HALO_DECOR_COULEURS.update({k: v[3] for k, v in DESTINATIONS.items()})


def halo_decor(n):
    """Halo autour du disque pour le décor n (construit au premier usage)."""
    if n not in HALOS_DECOR:
        HALOS_DECOR[n] = HALO_SUNSET if n == 2 else fabriquer_halo(HALO_DECOR_COULEURS[n])
    return HALOS_DECOR[n]


# ----- Vraies photos (Pexels, libres de droits) : fichiers du dossier « decors » ou téléchargées avec une clé gratuite -----
# 1. Soit vous posez vos propres photos dans le dossier « decors » à côté du programme : newyork.jpg, losangeles.jpg, montagnes.jpg, grandcanyon.jpg
# 2. Soit vous créez une clé gratuite (Pixabay : https://pixabay.com/api/docs/ ; Pexels : https://www.pexels.com/api/, quand il redonne des clés) et vous la collez dans pixabay_key.txt / pexels_key.txt : la photo est
#    téléchargée une seule fois puis gardée dans le dossier. Touche K : une autre photo pour le décor en cours.
PEXELS_KEY = ""
if not PEXELS_KEY:
    try:
        with open(os.path.join(os.path.dirname(os.path.abspath(__file__)), "pexels_key.txt"), encoding="utf-8") as _f:
            PEXELS_KEY = _f.read().strip()
    except Exception:
        pass
PIXABAY_KEY = ""                              # alternative à Pexels (clé gratuite et immédiate : https://pixabay.com/api/docs/) ; ou dans pixabay_key.txt
if not PIXABAY_KEY:
    try:
        with open(os.path.join(os.path.dirname(os.path.abspath(__file__)), "pixabay_key.txt"), encoding="utf-8") as _f:
            PIXABAY_KEY = _f.read().strip()
    except Exception:
        pass


def fournisseur_photos():
    return "pixabay" if PIXABAY_KEY else "pexels" if PEXELS_KEY else None


DOSSIER_DECORS = os.path.join(os.path.dirname(os.path.abspath(__file__)), "decors")
DECOR_FICHIERS = {1: "newyork", 2: "losangeles", 3: "montagnes", 4: "grandcanyon"}
DECOR_FICHIERS.update({k: v[0] for k, v in DESTINATIONS.items()})
DECOR_REQUETES = {1: "New York skyline", 2: "Los Angeles beach palm trees sunset", 3: "snowy mountains", 4: "Grand Canyon"}
DECOR_REQUETES.update({k: v[1] for k, v in DESTINATIONS.items()})
DECOR_ASSOMBRI = 175                          # 255 = photo telle quelle ; plus bas = plus sombre (pour que les paroles restent lisibles)
PHOTOS = {}                                   # n -> surface prête (carrée, à la taille du disque)
PHOTO_ETAT = {}                               # n -> "chargement" | "ok" | "erreur"
PHOTO_INDEX = {k: 0 for k in range(1, 18)}        # quelle photo des résultats Pexels (K : la suivante)
PHOTO_CREDIT = {}                             # n -> « photo : Nom (Pexels) »


def _chemin_photo(n):
    return os.path.join(DOSSIER_DECORS, DECOR_FICHIERS[n] + ".jpg")


def _trouver_photo(n, index):
    """Renvoie (url de l'image, photographe, page de la photo, identifiant, source) chez le fournisseur configuré."""
    ent = {"User-Agent": "PlatineVinyle/1.0 (prototype personnel)"}
    if fournisseur_photos() == "pixabay":
        url = "https://pixabay.com/api/?" + urllib.parse.urlencode(
            {"key": PIXABAY_KEY, "q": DECOR_REQUETES[n], "image_type": "photo", "orientation": "horizontal", "min_width": 1000,
             "safesearch": "true", "order": "popular", "per_page": 20})
        with urllib.request.urlopen(urllib.request.Request(url, headers=ent), timeout=10) as r:
            hits = json.loads(r.read().decode("utf-8")).get("hits", [])
        if not hits:
            raise RuntimeError("aucune photo trouvée")
        ph = hits[index % len(hits)]
        return ph.get("largeImageURL") or ph["webformatURL"], ph.get("user", ""), ph.get("pageURL", ""), ph.get("id"), "Pixabay"
    ent["Authorization"] = PEXELS_KEY
    url = "https://api.pexels.com/v1/search?" + urllib.parse.urlencode(
        {"query": DECOR_REQUETES[n], "orientation": "square", "size": "large", "per_page": 15})
    with urllib.request.urlopen(urllib.request.Request(url, headers=ent), timeout=10) as r:
        photos = json.loads(r.read().decode("utf-8")).get("photos", [])
    if not photos:
        raise RuntimeError("aucune photo trouvée")
    ph = photos[index % len(photos)]
    return ph["src"].get("large2x") or ph["src"]["large"], ph.get("photographer", ""), ph.get("url", ""), ph.get("id"), "Pexels"


def _telecharger_photo(n, index):
    """Cherche une photo (Pixabay ou Pexels) et l'enregistre dans le dossier decors (dans un fil : le jeu ne se fige pas)."""
    PHOTO_ETAT[n] = "chargement"
    try:
        src, auteur, page, ident, source = _trouver_photo(n, index)
        req = urllib.request.Request(src, headers={"User-Agent": "PlatineVinyle/1.0 (prototype personnel)"})
        with urllib.request.urlopen(req, timeout=20) as r:
            donnees = r.read()
        os.makedirs(DOSSIER_DECORS, exist_ok=True)
        with open(_chemin_photo(n), "wb") as f:
            f.write(donnees)
        credits = {}
        fichier_credits = os.path.join(DOSSIER_DECORS, "credits.json")       # garde la trace de la licence / de l'auteur de chaque photo
        try:
            with open(fichier_credits, encoding="utf-8") as f:
                credits = json.load(f)
        except Exception:
            pass
        credits[DECOR_FICHIERS[n]] = {"photographe": auteur, "page": page, "id": ident, "source": source}
        with open(fichier_credits, "w", encoding="utf-8") as f:
            json.dump(credits, f, ensure_ascii=False, indent=1)
        PHOTO_CREDIT[n] = "photo : %s (%s)" % (auteur, source)
        print("Décor %s : photo de %s (%s) enregistrée." % (DECOR_NOMS[n], auteur, source))
        PHOTO_ETAT[n] = "ok"
    except Exception as e:
        print("Décor %s : photo non téléchargée : %r" % (DECOR_NOMS[n], e))
        PHOTO_ETAT[n] = "erreur"


def photo_surface(n):
    """La photo du décor n, prête à poser sur le disque ; None tant qu'elle n'est pas là (sans photo, rien n'est dessiné)."""
    if n in PHOTOS:
        return PHOTOS[n]
    if PHOTO_ETAT.get(n) == "chargement" or PHOTO_ETAT.get(n) == "erreur":
        return None
    chemin = _chemin_photo(n)
    if os.path.exists(chemin):
        try:
            img = pygame.image.load(chemin)
            w, h = img.get_size()
            c = min(w, h)
            carre = img.subsurface(((w - c) // 2, (h - c) // 2, c, c))
            plat = pygame.Surface((c, c), 0, 24)
            plat.blit(carre, (0, 0))
            surf = pygame.transform.smoothscale(plat, (DISC, DISC))
            surf.fill((DECOR_ASSOMBRI,) * 3, special_flags=pygame.BLEND_RGB_MULT)
            PHOTOS[n] = surf.convert()
            if n not in PHOTO_CREDIT:
                try:
                    with open(os.path.join(DOSSIER_DECORS, "credits.json"), encoding="utf-8") as f:
                        c2 = json.load(f).get(DECOR_FICHIERS[n])
                    if c2 and c2.get("photographe"):
                        PHOTO_CREDIT[n] = "photo : %s (%s)" % (c2["photographe"], c2.get("source", ""))
                except Exception:
                    pass
            if n in PHOTO_CREDIT:
                MSG_ALEA.update(texte="Décor : %s — %s" % (DECOR_NOMS[n], PHOTO_CREDIT[n]), t=time.time())
            return PHOTOS[n]
        except Exception as e:
            print("Décor : photo illisible (%s) : %r" % (chemin, e))
            PHOTOS[n] = None
            return None
    if fournisseur_photos():
        threading.Thread(target=_telecharger_photo, args=(n, PHOTO_INDEX[n]), daemon=True).start()
        PHOTO_ETAT[n] = "chargement"
    else:
        PHOTO_ETAT[n] = "erreur"
    return None


def photo_suivante():
    """Touche K : une autre photo pour le décor en cours."""
    n = DECOR
    if not n:
        return
    if not fournisseur_photos():
        MSG_ALEA.update(texte="Pas de clé photos : ajoutez pixabay_key.txt ou posez vos photos dans le dossier decors", t=time.time())
        return
    if PHOTO_ETAT.get(n) == "chargement":
        return
    PHOTO_INDEX[n] += 1
    PHOTOS.pop(n, None)
    PHOTO_CREDIT.pop(n, None)
    PHOTO_ETAT[n] = "chargement"
    threading.Thread(target=_telecharger_photo, args=(n, PHOTO_INDEX[n]), daemon=True).start()
    MSG_ALEA.update(texte="Nouvelle photo en cours de téléchargement…", t=time.time())


# ----- Vidéos de décor : decors/newyork.mp4, losangeles.mp4, montagnes.mp4, grandcanyon.mp4 (lues en boucle, sans le son) -----
# Nécessite OpenCV :  python -m pip install opencv-python     (sans lui, seules les photos s'affichent)
try:
    import cv2
except ImportError:
    cv2 = None
VIDEO_EXTENSIONS = (".mp4", ".mov", ".webm", ".mkv", ".avi")
VIDEO_DUREE_PLAN = 0             # 0 = chaque vidéo est jouée en entier ; sinon (ex. 5.0) chaque plan est coupé après ce nombre de secondes ; le suivant arrive en fondu
VIDEO_FONDU = 1.0                # durée du fondu enchaîné entre deux plans (aussi entre la fin et le début de la boucle)


def _chemins_video(n):
    """Une vidéo seule (decors/losangeles.mp4) ou un dossier de plans (decors/losangeles/ : 1_soleil.mp4, 2_palmiers.mp4 ...), dans l'ordre des noms."""
    dossier = os.path.join(DOSSIER_DECORS, DECOR_FICHIERS[n])
    if os.path.isdir(dossier):
        plans = sorted(os.path.join(dossier, f) for f in os.listdir(dossier) if f.lower().endswith(VIDEO_EXTENSIONS))
        if plans:
            return plans
    for ext in VIDEO_EXTENSIONS:
        c = os.path.join(DOSSIER_DECORS, DECOR_FICHIERS[n] + ext)
        if os.path.exists(c):
            return [c]
    return []


class VideoDecor:
    """Lit un ou plusieurs plans en boucle dans un fil, avec fondu enchaîné : chaque image est rognée en carré, mise à la taille du disque et assombrie."""

    def __init__(self, chemins):
        self.chemins = chemins
        self.chemin = chemins[0]
        self.actif = True
        self.image = None                 # dernière image prête (octets RGB)
        self.numero = 0
        self.surf = None
        self.vu = -1
        self.erreur = None
        threading.Thread(target=self._lire, daemon=True).start()

    @staticmethod
    def _ouvrir(chemin):
        cap = cv2.VideoCapture(chemin)
        if not cap.isOpened():
            return None, 25.0, 0.0
        fps = cap.get(cv2.CAP_PROP_FPS)
        fps = fps if 5 < fps < 61 else 25.0
        n = cap.get(cv2.CAP_PROP_FRAME_COUNT)
        return cap, fps, (n / fps if n and n > 0 else 0.0)

    @staticmethod
    def _image(cap):
        ok, im = cap.read()
        if not ok:
            cap.set(cv2.CAP_PROP_POS_FRAMES, 0)                       # fin du plan : on recommence
            ok, im = cap.read()
        if not ok:
            return None
        h, w = im.shape[:2]
        c = min(h, w)
        y0, x0 = (h - c) // 2, (w - c) // 2
        return cv2.resize(im[y0:y0 + c, x0:x0 + c], (DISC, DISC), interpolation=cv2.INTER_AREA)

    def _lire(self):
        n = len(self.chemins)
        i = 0
        cap, fps, duree = self._ouvrir(self.chemins[0])
        if cap is None:
            self.erreur = "vidéo illisible"
            return
        suivante = None                   # plan suivant, ouvert pendant le fondu
        t = 0.0                           # temps écoulé dans le plan en cours
        prochain = time.perf_counter()
        while self.actif:
            pas = 1.0 / fps
            if VIDEO_DUREE_PLAN > 0:
                plan = min(VIDEO_DUREE_PLAN, duree) if duree > 0 else VIDEO_DUREE_PLAN
            else:
                plan = duree if duree > 0 else 30.0                      # vidéo jouée en entier
            plan = max(plan, 2 * VIDEO_FONDU)
            im = self._image(cap)
            if im is None:
                self.erreur = "vidéo illisible"
                break
            if t >= plan - VIDEO_FONDU:                                  # fondu vers le plan suivant (ou vers le début du même plan)
                if suivante is None:
                    suivante = self._ouvrir(self.chemins[(i + 1) % n])
                    if suivante[0] is None:
                        self.erreur = "vidéo illisible"
                        break
                im2 = self._image(suivante[0])
                if im2 is not None:
                    a = min(1.0, (t - (plan - VIDEO_FONDU)) / VIDEO_FONDU)
                    im = cv2.addWeighted(im, 1 - a, im2, a, 0)
                if t >= plan:                                            # le plan suivant devient le plan en cours
                    cap.release()
                    cap, fps, duree = suivante
                    suivante = None
                    i = (i + 1) % n
                    t = VIDEO_FONDU
            im = cv2.convertScaleAbs(im, alpha=DECOR_ASSOMBRI / 255.0)
            self.image = cv2.cvtColor(im, cv2.COLOR_BGR2RGB).tobytes()
            self.numero += 1
            t += pas
            prochain += pas
            attente = prochain - time.perf_counter()
            if attente > 0:
                time.sleep(attente)
            elif -attente > pas:                                          # le PC n'arrive pas à décoder en temps réel (vidéo 4K, par exemple) :
                saut = min(int(-attente / pas), 12)                       # on saute des images pour que le mouvement garde sa vitesse normale
                for _ in range(saut):
                    cap.grab()
                    if suivante is not None and suivante[0] is not None:
                        suivante[0].grab()
                t += saut * pas
                prochain += saut * pas
        cap.release()
        if suivante is not None and suivante[0] is not None:
            suivante[0].release()

    def surface(self):
        if self.image is not None and self.numero != self.vu:
            self.vu = self.numero
            self.surf = pygame.image.frombuffer(self.image, (DISC, DISC), "RGB").convert()
        return self.surf

    def arreter(self):
        self.actif = False


VIDEO_EN_COURS = {"n": None, "lecteur": None}


def video_surface(n):
    """Image actuelle de la vidéo du décor n (None s'il n'y en a pas : on retombe sur la photo puis sur le décor dessiné)."""
    v = VIDEO_EN_COURS
    if v["n"] != n:
        if v["lecteur"] is not None:
            v["lecteur"].arreter()
        v["n"], v["lecteur"] = n, None
        chemins = _chemins_video(n) if n else []
        if chemins and cv2 is None:
            print("Décor : vidéo trouvée (%s) mais OpenCV manque :  python -m pip install opencv-python" % os.path.basename(chemins[0]))
            MSG_ALEA.update(texte="Vidéo : installez OpenCV (python -m pip install opencv-python)", t=time.time())
        elif chemins:
            v["lecteur"] = VideoDecor(chemins)
    lecteur = v["lecteur"]
    if lecteur is None:
        return None
    if lecteur.erreur:
        print("Décor : %s (%s)" % (lecteur.erreur, os.path.basename(lecteur.chemin)))
        lecteur.arreter()
        v["lecteur"] = None
        return None
    return lecteur.surface()


def arreter_video():
    if VIDEO_EN_COURS["lecteur"] is not None:
        VIDEO_EN_COURS["lecteur"].arreter()
    VIDEO_EN_COURS.update(n=None, lecteur=None)


def dessiner_decor(now):
    film = video_surface(DECOR)
    if film is not None:
        disque.blit(film, (0, 0))                                           # vidéo en boucle
        return
    photo = photo_surface(DECOR)
    if photo is not None:
        disque.blit(photo, (0, 0))                                          # vraie photo (Pexels ou vos fichiers)
        return
    # plus de décor dessiné : sans vidéo ni photo dans le dossier decors, le disque reste comme il est


# ---------- Masque rond commun aux effets météo ----------
meteo_surf = pygame.Surface((DISC, DISC), pygame.SRCALPHA).convert_alpha()
masque_meteo = pygame.Surface((DISC, DISC), pygame.SRCALPHA)
pygame.draw.circle(masque_meteo, (255, 255, 255, 255), (R, R), R - 6)
masque_meteo = masque_meteo.convert_alpha()
_rp = random.Random(9)

# ---------- Tas au sol : la neige / les feuilles s'accumulent entre le bas du vinyle et la dernière onde ----------
# Chaque flocon / feuille qui touche le bas du disque (ou le tas déjà formé) s'ajoute au tas. Quand le tas touche
# la dernière courbe d'onde, il s'efface en fondu puis un nouveau tas recommence. Il disparaît aussi à chaque changement de titre.
TAS_DXMAX = 150                     # demi-largeur du tas (pixels) : au-delà, la neige / les feuilles tombent dans le vide
TAS_PAS = 4                         # une colonne de hauteur tous les 4 pixels
TAS_N = 2 * TAS_DXMAX // TAS_PAS + 1
TAS_ETALEMENT = 11.0                # largeur de la bosse qu'ajoute chaque flocon / feuille (pixels)
TAS_QTE_NEIGE = 1.0                 # hauteur ajoutée par flocon (x son rayon) : plus grand = le tas monte plus vite
TAS_QTE_FEUILLES = 0.8              # idem par feuille (x sa taille)
TAS_FONDU = 0.7                     # durée (secondes) de la disparition du tas quand il touche la courbe
tas_surf = pygame.Surface((DISC, DISC), pygame.SRCALPHA).convert_alpha()


def nouveau_tas():
    return {"h": [0.0] * TAS_N, "objets": [], "fondu": None}


TAS_NEIGE = nouveau_tas()
TAS_FEUILLES = nouveau_tas()


def vider_tas(t=None):
    """Efface un tas (ou les deux si t est None)."""
    for tas in ((t,) if t is not None else (TAS_NEIGE, TAS_FEUILLES)):
        tas["h"][:] = [0.0] * TAS_N
        tas["objets"].clear()
        tas["fondu"] = None


def bord_bas(dx):
    """Hauteur (repère local du disque) du bord bas du disque à l'abscisse dx depuis le centre."""
    return R + math.sqrt(max(0.0, (R - 6) ** 2 - dx * dx))


def hauteur_tas(t, dx):
    j = (dx + TAS_DXMAX) / TAS_PAS
    i = max(0, min(TAS_N - 2, int(j)))
    fr = max(0.0, min(1.0, j - i))
    return t["h"][i] * (1 - fr) + t["h"][i + 1] * fr


def ajouter_au_tas(t, dx, quantite, objet):
    if t["fondu"] is not None:
        return
    poids = 1 - (dx / TAS_DXMAX) ** 2                                  # tas en cloche : plus haut au centre
    if poids <= 0:
        return
    for j in range(TAS_N):
        d = j * TAS_PAS - TAS_DXMAX - dx
        if abs(d) < 3 * TAS_ETALEMENT:
            t["h"][j] += quantite * poids * math.exp(-0.5 * (d / TAS_ETALEMENT) ** 2)
    t["objets"].append(objet)
    if len(t["objets"]) > 400:
        del t["objets"][:50]


def tas_touche_la_courbe(t):
    for j in range(TAS_N):
        h = t["h"][j]
        dx = j * TAS_PAS - TAS_DXMAX
        if h > 2 and bord_bas(dx) - h <= y_onde_basse(dx) + 3:
            return True
    return False


def dessiner_tas(t, dt, style):
    """Met à jour puis dessine un tas dans meteo_surf (style : 'neige' ou 'feuilles')."""
    if t["fondu"] is None and tas_touche_la_courbe(t):
        t["fondu"] = 0.0                                               # le tas a touché la courbe : il s'efface
    if t["fondu"] is not None:
        t["fondu"] += dt / TAS_FONDU
        if t["fondu"] >= 1:
            vider_tas(t)
    if not t["objets"]:
        return
    tas_surf.fill((0, 0, 0, 0))
    pts = [(R - TAS_DXMAX, DISC)]
    for j in range(TAS_N):
        dx = j * TAS_PAS - TAS_DXMAX
        pts.append((R + dx, bord_bas(dx) - t["h"][j]))
    pts.append((R + TAS_DXMAX, DISC))
    if style == "neige":
        pygame.draw.polygon(tas_surf, (205, 220, 240, 255), pts)
        for dx, y, r, _a, _c in t["objets"]:
            pygame.draw.circle(tas_surf, (250, 252, 255, 255), (int(R + dx), int(y)), max(1, int(r)))
        pygame.draw.lines(tas_surf, (255, 255, 255, 255), False, pts[1:-1], 2)
    else:
        pygame.draw.polygon(tas_surf, (88, 52, 24, 255), pts)
        for dx, y, taille, ang, col in t["objets"]:
            ca, sa = math.cos(ang), math.sin(ang)
            forme = [(R + dx + (px * taille * 0.9) * ca - (py * taille * 0.9 * 0.55) * sa,
                      y + (px * taille * 0.9) * sa + (py * taille * 0.9 * 0.55) * ca) for px, py in _FORME_FEUILLE]
            pygame.draw.polygon(tas_surf, (*col, 255), forme)
    if t["fondu"] is not None:
        tas_surf.set_alpha(int(255 * (1 - min(1.0, t["fondu"]))))
    else:
        tas_surf.set_alpha(255)
    meteo_surf.blit(tas_surf, (0, 0))


# ---------- Effet neige : flocons qui tombent doucement en ondulant ----------
N_FLOCONS = 100                     # nombre de flocons
VITESSE_NEIGE = 90                  # vitesse de chute moyenne (pixels par seconde)
ALPHA_NEIGE = 150                   # transparence des flocons (0 à 255)
# chaque flocon : [x, y, rayon, vitesse relative, phase, amplitude du balancement]
FLOCONS = [[_rp.uniform(0, DISC), _rp.uniform(0, DISC), _rp.choice((1, 1, 2, 2, 3)),
            _rp.uniform(0.6, 1.4), _rp.uniform(0, 6.28), _rp.uniform(6, 18)] for _ in range(N_FLOCONS)]


def dessiner_neige(now, dt, ratio, pulse):
    meteo_surf.fill((0, 0, 0, 0))
    dessiner_tas(TAS_NEIGE, dt, "neige")
    v = VITESSE_NEIGE * (0.2 + 0.8 * ratio)                           # la neige ralentit à la pause
    for f in FLOCONS:
        f[1] += v * f[3] * dt
        if f[1] > DISC + 10:
            f[1] = _rp.uniform(-30, -5)
            f[0] = _rp.uniform(0, DISC)
        x = f[0] + f[5] * math.sin(now * 0.9 * f[3] + f[4])
        dx_tas = x - R
        if abs(dx_tas) < TAS_DXMAX and f[1] >= bord_bas(dx_tas) - hauteur_tas(TAS_NEIGE, dx_tas):
            ajouter_au_tas(TAS_NEIGE, dx_tas, f[2] * TAS_QTE_NEIGE, (dx_tas, f[1], f[2], 0.0, None))
            f[1] = _rp.uniform(-30, -5)                                   # le flocon se pose dans le tas, un autre repart du haut
            f[0] = _rp.uniform(0, DISC)
            continue
        a = int(min(255, ALPHA_NEIGE * (1 + 0.3 * pulse)))
        if f[2] >= 2:                                                 # petit halo autour des gros flocons
            pygame.draw.circle(meteo_surf, (*ACCENT_CLAIR, a // 5), (int(x), int(f[1])), f[2] + 2)
        pygame.draw.circle(meteo_surf, (255, 255, 255, a), (int(x), int(f[1])), f[2])
    meteo_surf.blit(masque_meteo, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)
    screen.blit(meteo_surf, (CX - R, CY - R))


# ---------- Effet feuilles d'automne : feuilles qui tournoient en tombant ----------
N_FEUILLES = 45                     # nombre de feuilles
VITESSE_FEUILLES = 55               # vitesse de chute moyenne (pixels par seconde)
COULEURS_FEUILLES = [(200, 70, 25), (225, 120, 30), (235, 170, 45), (165, 45, 25), (140, 85, 35), (190, 150, 50)]
# chaque feuille : [x, y, taille, vitesse relative, phase, amplitude du balancement, rotation, vitesse de rotation, couleur]
LISTE_FEUILLES = [[_rp.uniform(0, DISC), _rp.uniform(0, DISC), _rp.uniform(5, 9), _rp.uniform(0.7, 1.3), _rp.uniform(0, 6.28),
             _rp.uniform(20, 50), _rp.uniform(0, 6.28), _rp.uniform(-2.0, 2.0), _rp.choice(COULEURS_FEUILLES)]
            for _ in range(N_FEUILLES)]
_FORME_FEUILLE = [(math.cos(t * math.pi / 6) * (1 if t % 6 else 1.0), math.sin(t * math.pi / 6) * 0.55 * (1 - 0.35 * math.cos(t * math.pi / 6)))
                  for t in range(12)]          # contour en forme de feuille : pointue à un bout, arrondie à l'autre


def dessiner_feuilles(now, dt, ratio, pulse):
    meteo_surf.fill((0, 0, 0, 0))
    dessiner_tas(TAS_FEUILLES, dt, "feuilles")
    v = VITESSE_FEUILLES * (0.2 + 0.8 * ratio)                        # les feuilles ralentissent à la pause
    for f in LISTE_FEUILLES:
        f[1] += v * f[3] * dt
        f[6] += f[7] * dt * (0.3 + ratio)
        f[0] += (70 * (0.3 + ratio) * dt) if VENT else 0              # le vent (W) pousse les feuilles vers la droite
        if f[1] > DISC + 15 or f[0] > DISC + 30:
            f[1] = _rp.uniform(-30, -8)
            f[0] = _rp.uniform(-20 if VENT else 0, DISC)
        x = f[0] + f[5] * math.sin(now * 0.7 * f[3] + f[4])
        dx_tas = x - R
        if abs(dx_tas) < TAS_DXMAX and f[1] >= bord_bas(dx_tas) - hauteur_tas(TAS_FEUILLES, dx_tas):
            ajouter_au_tas(TAS_FEUILLES, dx_tas, f[2] * TAS_QTE_FEUILLES, (dx_tas, f[1], f[2], f[6], f[8]))
            f[1] = _rp.uniform(-30, -8)                                   # la feuille se pose dans le tas, une autre repart du haut
            f[0] = _rp.uniform(-20 if VENT else 0, DISC)
            continue
        retourne = abs(math.cos(now * 1.6 * f[3] + f[4]))             # la feuille se retourne en tombant : largeur variable
        ca, sa = math.cos(f[6]), math.sin(f[6])
        pts = []
        for px, py in _FORME_FEUILLE:
            lx, ly = px * f[2], py * f[2] * (0.25 + 0.75 * retourne)
            pts.append((x + lx * ca - ly * sa, f[1] + lx * sa + ly * ca))
        r, g, b = f[8]
        ombre = 0.75 + 0.25 * retourne                                # face cachée un peu plus sombre
        pygame.draw.polygon(meteo_surf, (int(r * ombre), int(g * ombre), int(b * ombre), 235), pts)
        pygame.draw.line(meteo_surf, (int(r * 0.55), int(g * 0.55), int(b * 0.55), 220),
                         (x - f[2] * ca, f[1] - f[2] * sa), (x + f[2] * ca, f[1] + f[2] * sa), 1)   # nervure centrale
    meteo_surf.blit(masque_meteo, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)
    screen.blit(meteo_surf, (CX - R, CY - R))


# ---------- Effet pluie sur une vitre ----------
# Des gouttes rondes sont posées sur la vitre (fixes, avec reflet). Quelques grosses gouttes glissent
# lentement vers le bas en laissant une traînée, puis tombent du bord du disque jusqu'au sol,
# où elles éclaboussent.
N_GOUTTES_FIXES = 0                 # petites gouttes fixes posées sur la vitre (0 = aucune)
N_GLISSANTES = 60                   # grosses gouttes qui glissent : 15 par quart de disque (moitié rondes, moitié en larme)
VITESSE_GLISSE = 30                 # vitesse moyenne de glissade (pixels par seconde)
GRAVITE = 1100                      # accélération de la chute (pixels par seconde au carré)
SOL_LOCAL = R + int(R * 0.75); EXCLU = 70; DXMAX = 165  # sol = onde sonore la plus basse ; EXCLU = zone interdite au centre ; DXMAX = là où l'onde existe encore
ONDE_ETAT = [0.0, 0.0]            # [temps, énergie] des ondes, mis à jour à chaque image


def y_onde_basse(dx):
    """Hauteur (repère local du disque) de la dernière onde (la plus basse) à l'abscisse dx."""
    k = N_ONDES - 1
    amp = 14 + 8 * math.sin(k * 1.3)
    now, en = ONDE_ETAT
    y0 = (k - (N_ONDES - 1) / 2) * (R * 1.5 / (N_ONDES - 1))
    return R + y0 + en * amp * (math.sin(dx * 0.018 + k * 0.9 + now * 1.1) + 0.5 * math.sin(dx * 0.041 - k * 1.7 + now * 1.9))
                # hauteur du sol où tombent les gouttes (entre l'anneau et le titre)
COULEUR_EAU = (200, 212, 230)


def dessiner_goutte(surf, x, y, r):
    """Une goutte sur une vitre : bord sombre, centre clair, reflet coloré en bas et point brillant en haut."""
    x, y = int(x), int(y)
    pygame.draw.circle(surf, (0, 0, 0, 70), (x, y), r + 1)
    pygame.draw.circle(surf, (*COULEUR_EAU, 30), (x, y), r)
    if r >= 3:
        pygame.draw.circle(surf, (*ACCENT, 80), (x + int(r * 0.3), y + int(r * 0.35)), max(1, int(r * 0.55)))
    pygame.draw.circle(surf, (0, 0, 0, 100), (x, y), r, 1)
    pygame.draw.circle(surf, (255, 255, 255, 215), (x - int(r * 0.35), y - int(r * 0.4)), max(1, int(r * 0.28)))


def dessiner_larme(surf, x, y, r):
    """Une goutte en forme de larme : ronde en bas, pointe vers le haut."""
    x, y = int(x), int(y)
    haut = (x, y - int(r * 2.4))
    gauche, droite = (x - int(r * 0.92), y - int(r * 0.35)), (x + int(r * 0.92), y - int(r * 0.35))
    pygame.draw.polygon(surf, (0, 0, 0, 70), [(haut[0], haut[1] - 1), (gauche[0] - 1, gauche[1]), (droite[0] + 1, droite[1])])
    pygame.draw.circle(surf, (0, 0, 0, 70), (x, y), r + 1)
    pygame.draw.polygon(surf, (*COULEUR_EAU, 30), [haut, gauche, droite])
    pygame.draw.circle(surf, (*COULEUR_EAU, 30), (x, y), r)
    if r >= 3:
        pygame.draw.circle(surf, (*ACCENT, 80), (x + int(r * 0.3), y + int(r * 0.35)), max(1, int(r * 0.55)))
    pygame.draw.line(surf, (0, 0, 0, 100), haut, gauche, 1)
    pygame.draw.line(surf, (0, 0, 0, 100), haut, droite, 1)
    pygame.draw.circle(surf, (0, 0, 0, 100), (x, y), r, 1)
    pygame.draw.circle(surf, (255, 255, 255, 215), (x - int(r * 0.35), y - int(r * 0.4)), max(1, int(r * 0.28)))


def fabriquer_gouttes_fixes():
    surf = pygame.Surface((DISC, DISC), pygame.SRCALPHA)
    n = 0
    while n < N_GOUTTES_FIXES:
        x, y = _rp.uniform(0, DISC), _rp.uniform(0, DISC)
        if math.hypot(x - R, y - R) > R - 10:
            continue
        dessiner_goutte(surf, x, y, _rp.choices((1, 2, 3, 4), weights=(35, 35, 22, 8))[0])
        n += 1
    surf.blit(masque_meteo, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)
    return surf.convert_alpha()


gouttes_fixes = fabriquer_gouttes_fixes()


ZONES = ("gauche", "droite", "nord", "sud")          # 25 gouttes par zone = 100 en tout
COTE_DX = (170, 262)             # zones latérales : au-delà des deux traits jaunes, jusqu'au bord du disque
NORD_DX, NORD_FIN = 85, R - 122  # zone nord : au-dessus du titre, la goutte disparaît à la hauteur du titre
SUD_DX, SUD_DEBUT = 115, R + 104  # zone sud : elle réapparaît sous le BPM
SUD_FIN = R + int(R * 0.60) - 44  # ... et disparaît juste au-dessus du visualiseur (sans le toucher)
FLAQUE_Y = CY + int(R * 0.60) + 15  # la flaque se forme juste sous le visualiseur
FONDU = 28                       # longueur (px) des apparitions / disparitions en fondu
_tmp_goutte = pygame.Surface((44, 64), pygame.SRCALPHA).convert_alpha()


def nouvelle_glissante(zone, forme, au_hasard=False):
    if zone == "gauche":
        dx = -_rp.uniform(*COTE_DX)
    elif zone == "droite":
        dx = _rp.uniform(*COTE_DX)
    elif zone == "nord":
        dx = _rp.uniform(-NORD_DX, NORD_DX)
    else:
        dx = _rp.uniform(-SUD_DX, SUD_DX)
    bord_haut = R - math.sqrt(max(0.0, R * R - dx * dx))
    bord_bas = R + math.sqrt(max(0.0, R * R - dx * dx))
    if zone == "sud":
        debut, fin = SUD_DEBUT, SUD_FIN - 8
    elif zone == "nord":
        debut, fin = bord_haut + 12, NORD_FIN - 15
    else:
        debut, fin = bord_haut + 12, bord_bas - 40
    y = _rp.uniform(debut, fin) if au_hasard else debut
    return {"x0": R + dx, "y": y, "zone": zone, "debut": debut, "r": _rp.randint(4, 6),
            "v": _rp.uniform(0.6, 1.5), "pause": _rp.uniform(0, 1.5), "ph": _rp.uniform(0, 6.28),
            "forme": forme, "etat": "glisse", "sx": 0.0, "sy": 0.0, "sy0": 0.0, "vy": 0.0}


GLISSANTES = []
for _zone in ZONES:
    _formes = ["ronde"] * 13 + ["larme"] * 12 if ZONES.index(_zone) % 2 == 0 else ["ronde"] * 12 + ["larme"] * 13
    _rp.shuffle(_formes)                                  # 50 % rondes, 50 % en larme
    if _zone == "sud":
        _formes = _formes[:12]                            # zone sud : moitié moins de gouttes (12 au lieu de 25)
    for _f in _formes:
        GLISSANTES.append(nouvelle_glissante(_zone, _f, True))
ECLABOUSSURES = []                  # éclaboussures en cours (zone sud uniquement)
COULEUR_CHUTE = (190, 202, 222)


def _forme_goutte(surf, g, x, y, alpha):
    """Dessine la goutte ; si alpha < 1 elle passe par une petite surface pour être en fondu."""
    dessin = dessiner_larme if g["forme"] == "larme" else dessiner_goutte
    if alpha >= 0.98:
        dessin(surf, x, y, g["r"])
    elif alpha > 0.02:
        _tmp_goutte.fill((0, 0, 0, 0))
        dessin(_tmp_goutte, 22, 40, g["r"])
        _tmp_goutte.set_alpha(int(255 * alpha))
        surf.blit(_tmp_goutte, (int(x) - 22, int(y) - 40))


def dessiner_pluie(dt, ratio):
    meteo_surf.fill((0, 0, 0, 0))
    meteo_surf.blit(gouttes_fixes, (0, 0))
    en_chute = []
    for i, g in enumerate(GLISSANTES):
        if g["etat"] != "glisse":
            en_chute.append(i)
            continue
        if g["pause"] > 0:
            g["pause"] -= dt
        else:
            g["y"] += VITESSE_GLISSE * g["v"] * ratio * dt
            if _rp.random() < dt * 0.6:                               # elle s'arrête de temps en temps
                g["pause"] = _rp.uniform(0.4, 1.8)
        x = g["x0"] + 1.6 * math.sin(g["y"] * 0.07 + g["ph"])         # trajet légèrement sinueux
        z = g["zone"]
        alpha = 1.0
        if z == "nord":
            alpha = max(0.0, min(1.0, (NORD_FIN - g["y"]) / FONDU))   # disparaît à la hauteur du titre
            if g["y"] >= NORD_FIN:
                GLISSANTES[i] = nouvelle_glissante(z, g["forme"])
                continue
        elif z == "sud":
            alpha = max(0.0, min(1.0, (g["y"] - SUD_DEBUT) / 10, (SUD_FIN - g["y"]) / 12))   # fondu court des deux côtés
            if g["y"] >= SUD_FIN:                                     # disparaît : flaque directe sous le visualiseur
                ECLABOUSSURES.append({"x": CX - R + x, "y": FLAQUE_Y, "t": 0.0, "p": []})
                GLISSANTES[i] = nouvelle_glissante(z, g["forme"])
                continue
        else:
            bord_bas = R + math.sqrt(max(0.0, R * R - (x - R) ** 2)) - 7
            alpha = max(0.0, min(1.0, (bord_bas - g["y"]) / FONDU))   # elle s'efface en fondu avant le bord du disque
            if g["y"] >= bord_bas:                                    # disparue : nouvelle goutte en haut, rien ne tombe dans le vide
                GLISSANTES[i] = nouvelle_glissante(z, g["forme"])
                continue
        _forme_goutte(meteo_surf, g, x, g["y"], alpha)
    meteo_surf.blit(masque_meteo, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)
    screen.blit(meteo_surf, (CX - R, CY - R))

    # Gouttes des côtés : chute libre hors du disque, elles s'effacent dans le vide, sans flaque
    for i in en_chute:
        g = GLISSANTES[i]
        g["vy"] += GRAVITE * dt
        g["sy"] += g["vy"] * dt
        fondu = 1 - (g["sy"] - g["sy0"]) / 150
        if fondu <= 0:
            GLISSANTES[i] = nouvelle_glissante(g["zone"], g["forme"])
            continue
        col = tuple(int(c * fondu) for c in COULEUR_CHUTE)
        sx, sy = int(g["sx"]), int(g["sy"])
        if g["forme"] == "larme":
            pygame.draw.polygon(screen, col, [(sx, sy - 8), (sx - 2, sy - 1), (sx + 2, sy - 1)])
        pygame.draw.circle(screen, col, (sx, sy), 3 if g["forme"] == "ronde" else 2)


def dessiner_eclaboussures(dt):
    # Éclaboussures au niveau du visualiseur : onde elliptique + trois gouttelettes qui rebondissent
    for e in ECLABOUSSURES[:]:
        e["t"] += dt
        t = e["t"]
        if t > 0.8:
            ECLABOUSSURES.remove(e)
            continue
        fondu = 1 - t / 0.8
        col = tuple(int(c * 0.75 * fondu) for c in COULEUR_CHUTE)
        largeur = int(8 + t * 90)
        pygame.draw.ellipse(screen, col, (int(e["x"] - largeur / 2), int(e["y"] - largeur * 0.12),
                                          largeur, max(2, int(largeur * 0.24))), 1)
        if t < 0.5:
            for vx, vy in e["p"]:
                px, py = e["x"] + vx * t, e["y"] + vy * t + 0.5 * 700 * t * t
                if py <= e["y"]:
                    pygame.draw.circle(screen, col, (int(px), int(py)), 1)


# ---------- Ondes sonores (lignes fines qui ondulent sur le disque) ----------
N_ONDES = 7
ALPHA_ONDES = 50
ondes_surf = pygame.Surface((DISC, DISC), pygame.SRCALPHA).convert_alpha()


def dessiner_ondes(now, energie):
    ondes_surf.fill((0, 0, 0, 0))
    pas = 8
    for k in range(N_ONDES):
        y0 = (k - (N_ONDES - 1) / 2) * (R * 1.5 / (N_ONDES - 1))
        amp = 14 + 8 * math.sin(k * 1.3)
        segments, courant = [], []
        for x in range(-R + 10, R - 9, pas):
            y = y0 + energie * amp * (math.sin(x * 0.018 + k * 0.9 + now * 1.1)
                                      + 0.5 * math.sin(x * 0.041 - k * 1.7 + now * 1.9))
            if math.hypot(x, y) < R - 10:            # on reste à l'intérieur du disque
                courant.append((R + x, R + y))
            else:
                if len(courant) > 1:
                    segments.append(courant)
                courant = []
        if len(courant) > 1:
            segments.append(courant)
        for seg in segments:
            pygame.draw.lines(ondes_surf, (255, 255, 255, ALPHA_ONDES), False, seg, 1)
    screen.blit(ondes_surf, (CX - R, CY - R))


# ---------- Visualiseur audio : VRAI son du PC (loopback Windows) ----------
# Le programme "écoute" ce que le PC joue (Spotify, YouTube...), calcule le spectre (graves -> aigus) et détecte les
# coups de grosse caisse. Installation, une seule fois :   python -m pip install numpy soundcard
# (si soundcard pose problème :  python -m pip install PyAudioWPatch  - essayé automatiquement en second)
N_BARRES = 28
LARGEUR_BARRE, ECART_BARRE, HAUTEUR_VIZ = 5, 4, 38
ALPHA_VIZ = 130
barres = [0.0] * N_BARRES
VIZ_LARGEUR = N_BARRES * (LARGEUR_BARRE + ECART_BARRE) - ECART_BARRE
viz_surf = pygame.Surface((VIZ_LARGEUR, HAUTEUR_VIZ), pygame.SRCALPHA).convert_alpha()
ANALYSE_ACTIF = True                       # touche A : vrai son / simulation


class AnalyseurAudio:
    TAILLE_FFT = 2048

    def __init__(self, n_bandes):
        self.n = n_bandes
        self.bandes = [0.0] * n_bandes     # 0..1, graves -> aigus
        self.niveau = 0.0
        self.dernier_kick = -99.0
        self.dernier_bloc = -99.0
        self.etat = "démarrage"
        self._np = None
        self._tampon = None
        self._env = 1e-3
        self._moy_graves = 0.0
        self._sr = 44100
        threading.Thread(target=self._boucle, daemon=True).start()

    def vivant(self):
        return time.time() - self.dernier_bloc < 0.7

    # --- traitement d'un bloc de samples (mono, float -1..1) : testable sans carte son ---
    def traiter(self, mono, sr):
        np = self._np
        if self._tampon is None or sr != self._sr:
            self._sr = sr
            self._tampon = np.zeros(self.TAILLE_FFT, dtype="float32")
            f = np.fft.rfftfreq(self.TAILLE_FFT, 1.0 / sr)
            bords = np.geomspace(40.0, min(14000.0, sr / 2.2), self.n + 1)
            self._idx = [np.where((f >= bords[i]) & (f < bords[i + 1]))[0] for i in range(self.n)]
            self._graves = np.where((f >= 35) & (f < 140))[0]
            self._fenetre = np.hanning(self.TAILLE_FFT).astype("float32")
        m = mono[-self.TAILLE_FFT:]
        self._tampon = np.concatenate((self._tampon[len(m):], m.astype("float32")))
        self.niveau = float(np.sqrt(np.mean(m * m))) if len(m) else 0.0
        mag = np.abs(np.fft.rfft(self._tampon * self._fenetre)) / self.TAILLE_FFT
        vals = []
        for ix in self._idx:
            vals.append(float(mag[ix].mean()) if len(ix) else 0.0)
        vals = np.array(vals)
        vals = vals * (1 + 1.2 * np.arange(self.n) / self.n)       # les aigus sont naturellement faibles : on les remonte un peu
        pic = float(vals.max())
        self._env = max(pic, self._env * 0.995, 1e-5)               # le niveau de référence s'adapte au volume
        if self.niveau < 1e-4:
            self.bandes = [0.0] * self.n
        else:
            self.bandes = [min(1.0, (v / self._env) ** 0.7) for v in vals]
        # coup de grosse caisse : l'énergie des graves dépasse sa moyenne récente
        e = float(mag[self._graves].sum()) if len(self._graves) else 0.0
        self._horloge = getattr(self, "_horloge", 0.0) + len(m) / sr          # temps du son (indépendant de la vitesse du PC)
        if e > 1.5 * self._moy_graves + 1e-4 and self._horloge - getattr(self, "_t_kick", -9.0) > 0.22 and self.niveau > 1e-3:
            self._t_kick = self._horloge
            self.dernier_kick = time.time()
        self._moy_graves += (e - self._moy_graves) * 0.08
        self.dernier_bloc = time.time()

    def _boucle(self):
        try:
            import numpy
            self._np = numpy
        except ImportError:
            self.etat = "numpy manquant"
            print("Visualiseur : il manque numpy.  ->  python -m pip install numpy soundcard")
            return
        erreurs = []
        for nom, lanceur in (("soundcard", self._avec_soundcard), ("PyAudioWPatch", self._avec_pyaudiowpatch)):
            try:
                lanceur()
                return
            except ImportError:
                erreurs.append("%s non installé" % nom)
            except Exception as e:
                erreurs.append("%s : %r" % (nom, e))
        self.etat = "indisponible"
        print("Visualiseur : pas d'écoute du son possible (%s). Barres simulées." % " ; ".join(erreurs))
        print("   ->  python -m pip install numpy soundcard")

    def _avec_soundcard(self):
        import warnings
        warnings.filterwarnings("ignore", message=".*data discontinuity.*")        # petits trous de lecture : sans gravité pour un visualiseur
        import soundcard as sc
        haut_parleur = sc.default_speaker()
        micro = sc.get_microphone(id=str(haut_parleur.name), include_loopback=True)
        with micro.recorder(samplerate=44100, channels=2, blocksize=8192) as rec:   # grande mémoire tampon : le dessin ne la fait plus déborder
            self.etat = "écoute (soundcard)"
            print("Visualiseur : écoute de « %s » (soundcard)." % haut_parleur.name)
            while True:
                bloc = rec.record(numframes=2048)
                self.traiter(bloc.mean(axis=1), 44100)

    def _avec_pyaudiowpatch(self):
        import pyaudiowpatch as pa
        p = pa.PyAudio()
        dev = p.get_default_wasapi_loopback()
        canaux, sr = int(dev["maxInputChannels"]), int(dev["defaultSampleRate"])
        flux = p.open(format=pa.paInt16, channels=canaux, rate=sr, input=True, input_device_index=dev["index"], frames_per_buffer=1024)
        self.etat = "écoute (PyAudioWPatch)"
        print("Visualiseur : écoute de « %s » (PyAudioWPatch)." % dev["name"])
        while True:
            brut = self._np.frombuffer(flux.read(1024, exception_on_overflow=False), dtype=self._np.int16)
            self.traiter(brut.reshape(-1, canaux).mean(axis=1) / 32768.0, sr)


ANALYSE = AnalyseurAudio(N_BARRES)


def son_reel():
    return ANALYSE_ACTIF and ANALYSE.vivant()


def dessiner_visualiseur(now, dt, pulse, en_lecture):
    viz_surf.fill((0, 0, 0, 0))
    centre = (N_BARRES - 1) / 2
    reel = son_reel()
    for i in range(N_BARRES):
        if reel:                                   # vrai spectre : graves au centre, aigus vers les bords
            k = min(N_BARRES - 1, int(abs(i - centre) * 2 + 0.5))
            cible = ANALYSE.bandes[k] if en_lecture else 0.0
        else:                                      # simulation (pas d'écoute possible)
            forme = 0.25 + 0.75 * math.exp(-((i - centre) / (N_BARRES * 0.33)) ** 2)   # plus haut au milieu
            bruit = 0.5 + 0.5 * math.sin(now * (2.3 + 0.41 * i) + i * 1.9) * math.sin(now * (1.1 + 0.17 * i) + i * 0.7)
            cible = min(1.0, forme * (0.2 + 0.8 * bruit) * (0.5 + 0.5 * pulse) * eq_mult(i) * (0.35 + 0.65 * VOLUME / 100)) if en_lecture else 0.0   # suit l'égaliseur
        v = barres[i]
        v += (cible - v) * min(1, dt * (20 if cible > v else 8 - 6.0 * REVERB / 100))   # monte vite, retombe doucement
        barres[i] = v
        h = max(2, int(v * (HAUTEUR_VIZ - 2)))
        x = i * (LARGEUR_BARRE + ECART_BARRE)
        pygame.draw.rect(viz_surf, (*ACCENT_CLAIR, ALPHA_VIZ),
                         (x, HAUTEUR_VIZ - h, LARGEUR_BARRE, h), border_radius=2)
    screen.blit(viz_surf, (CX - VIZ_LARGEUR // 2, CY + int(R * 0.60) - HAUTEUR_VIZ))


# ---------- Orage et éclairs ----------
orage_surf = pygame.Surface((DISC, DISC), pygame.SRCALPHA).convert_alpha()
ombre_orage = pygame.Surface((DISC, DISC), pygame.SRCALPHA)
ombre_orage.fill((5, 8, 22, 105))                                 # ciel d'orage : voile bleu nuit sur le disque
ombre_orage = ombre_orage.convert_alpha()
ombre_orage.blit(masque_meteo, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)
# Scénario des éclairs, en boucle : (délai en secondes AVANT l'éclair, type)
#   Au moment où tu appuies sur E, le 1er éclair part tout de suite (le premier délai ne sert qu'au retour de boucle).
#   "normal" = éclair classique, "petit" = petit éclair discret, "triple" = 3 gros éclairs rapprochés
SEQUENCE_ECLAIRS = [(4.0, "normal"),    # 1er éclair : immédiat à l'appui sur E, puis 4 s après la fin du cycle
                    (4.0, "normal"),    # 2e éclair : 4 s après le 1er
                    (2.0, "petit"),     # petit éclair discret : 2 s après
                    (3.0, "triple")]    # 3 gros éclairs : 3 s après, puis 4 s plus tard on revient au début
ECART_DOUBLE = 0.5                      # secondes entre deux gros éclairs
eclair = {"actifs": [], "i": 0, "prochain": None}


def _zigzag(x, y, haut, pente):
    pts = [(x, y)]
    while y < haut:
        y += _rp.uniform(14, 26)
        x += pente * _rp.uniform(4, 12) + _rp.uniform(-14, 14)
        pts.append((x, y))
    return pts


def nouvel_eclair(petit=False):
    """Un éclair = un tracé principal en zigzag + quelques branches plus fines (un petit : court, sans branche)."""
    x0 = R + _rp.uniform(-190, 190)
    haut = R + (_rp.uniform(0.05, 0.2) if petit else _rp.uniform(0.2, 0.62)) * R
    principal = _zigzag(x0, 8, haut, _rp.uniform(-1, 1))
    segments = [(principal, 1.0)]
    for k in range(0 if petit else _rp.randint(1, 3)):
        px, py = principal[_rp.randint(2, max(2, len(principal) - 2))]
        segments.append((_zigzag(px, py, py + _rp.uniform(50, 110), _rp.choice((-2.2, 2.2))), 0.55))
    return segments


def _intensite(age):
    if age < 0.06:                       # double scintillement puis extinction douce
        return 1.0
    if age < 0.11:
        return 0.25
    if age < 0.2:
        return 0.9
    return math.exp(-(age - 0.2) * 7)


def dessiner_orage(now):
    screen.blit(ombre_orage, (CX - R, CY - R))
    if eclair["prochain"] is None:                                # l'orage vient de démarrer : 1er éclair tout de suite
        eclair["prochain"], eclair["i"], eclair["actifs"] = now, 0, []
    if now >= eclair["prochain"]:                                 # c'est l'heure de l'événement suivant
        genre = SEQUENCE_ECLAIRS[eclair["i"]][1]
        if genre == "petit":
            eclair["actifs"].append({"seg": nouvel_eclair(True), "t0": now, "force": 0.3})
        elif genre == "triple":
            for k in range(3):
                eclair["actifs"].append({"seg": nouvel_eclair(), "t0": now + k * ECART_DOUBLE, "force": 1.0})
        else:
            eclair["actifs"].append({"seg": nouvel_eclair(), "t0": now, "force": 0.85})
        eclair["i"] = (eclair["i"] + 1) % len(SEQUENCE_ECLAIRS)
        eclair["prochain"] = now + SEQUENCE_ECLAIRS[eclair["i"]][0]
    eclair["actifs"] = [e for e in eclair["actifs"] if now - e["t0"] < 1.6]
    orage_surf.fill((0, 0, 0, 0))
    dessine = False
    for e in eclair["actifs"]:
        age = now - e["t0"]
        i = _intensite(age) * e["force"] if age >= 0 else 0.0
        if i < 0.03:
            continue
        dessine = True
        orage_surf.fill((190, 205, 255, int(75 * i)), special_flags=pygame.BLEND_RGBA_MAX)   # le disque s'illumine
        for pts, force in e["seg"]:
            if len(pts) < 2:
                continue
            pygame.draw.lines(orage_surf, (120, 160, 255, int(90 * i * force)), False, pts, 9)
            pygame.draw.lines(orage_surf, (190, 215, 255, int(190 * i * force)), False, pts, 4)
            pygame.draw.lines(orage_surf, (255, 255, 255, int(255 * i * force)), False, pts, 2 if force > 0.9 else 1)
    if dessine:
        orage_surf.blit(masque_meteo, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)
        screen.blit(orage_surf, (CX - R, CY - R))


# ---------- Brouillard humide ----------
def _nappe(largeur, hauteur, cases_x, cases_y, force):
    """Nappe de brume très douce : petit bruit aléatoire agrandi en lissant (aucune tache dure)."""
    petit = pygame.Surface((cases_x, cases_y), pygame.SRCALPHA)
    for i in range(cases_x):
        for j in range(cases_y):
            petit.set_at((i, j), (205, 218, 232, int(_rp.uniform(0.0, 1.0) ** 1.5 * force)))
    moyen = pygame.transform.smoothscale(petit, (cases_x * 6, cases_y * 6))
    return pygame.transform.smoothscale(moyen, (largeur, hauteur)).convert_alpha()


NAPPES = [(_nappe(DISC + 360, DISC, 7, 5, 70), 0.045, 0.0, 1.0),     # (image, vitesse, phase, sens)
          (_nappe(DISC + 360, DISC, 9, 6, 60), 0.031, 2.1, -1.0)]
brume_surf = pygame.Surface((DISC, DISC), pygame.SRCALPHA).convert_alpha()
buee = pygame.Surface((DISC, DISC), pygame.SRCALPHA)                 # voile d'humidité plus dense vers le bas
for _y in range(DISC):
    pygame.draw.line(buee, (190, 205, 225, int(34 * max(0.0, (_y / DISC - 0.35) / 0.65))), (0, _y), (DISC, _y))
buee = buee.convert_alpha()
buee.blit(masque_meteo, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)


def dessiner_brouillard(now, ratio):
    brume_surf.fill((0, 0, 0, 0))
    for img, vit, ph, sens in NAPPES:
        decalage = 180 * math.sin(now * vit * (1 + 2 * (VENT > 0)) + ph) * sens        # la brume dérive plus vite avec du vent
        brume_surf.blit(img, (int(-180 + decalage), 0))
    brume_surf.blit(masque_meteo, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)
    screen.blit(brume_surf, (CX - R, CY - R))
    screen.blit(buee, (CX - R, CY - R))


# ---------- Vent et fine pluie chassée vers les côtés ----------
N_FINES = 80
N_RAFALES = 24                      # 9 en mode « vent + fine pluie », toutes en mode « vent seul »
vent_surf = pygame.Surface((DISC, DISC), pygame.SRCALPHA).convert_alpha()


def _fine(au_hasard=False):
    """Fine goutte chassée par le vent : naît à gauche, traverse le disque, sort à droite."""
    return {"x": _rp.uniform(5, DISC - 5) if au_hasard else _rp.uniform(-40, 80),
            "y": _rp.uniform(10, DISC - 30) if au_hasard else _rp.uniform(-20, DISC - 200),
            "vx": _rp.uniform(160, 280), "vy": _rp.uniform(45, 95), "a": _rp.randint(70, 120)}


def _rafale(au_hasard=False):
    return {"x": _rp.uniform(-80, DISC) if au_hasard else _rp.uniform(-140, -20), "y": _rp.uniform(40, DISC - 40),
            "v": _rp.uniform(180, 320), "long": _rp.uniform(60, 120), "a": _rp.randint(25, 50)}


FINES = [_fine(True) for _ in range(N_FINES)]
RAFALES = [_rafale(True) for _ in range(N_RAFALES)]


def dessiner_vent(now, dt, ratio):
    vent_surf.fill((0, 0, 0, 0))
    souffle = 0.75 + 0.25 * math.sin(now * 0.9)                        # le vent monte et retombe
    k = dt * (0.15 + 0.85 * ratio) * souffle
    for f in (FINES if VENT == 1 else []):                              # fine pluie : seulement dans le mode 1
        f["x"] += f["vx"] * k
        f["y"] += f["vy"] * k
        if f["x"] > DISC + 10 or f["y"] > DISC:
            f.update(_fine())
            continue
        pygame.draw.line(vent_surf, (205, 218, 238, f["a"]), (f["x"], f["y"]),
                         (f["x"] - f["vx"] * 0.045, f["y"] - f["vy"] * 0.045), 1)
    n_raf = N_RAFALES if VENT == 2 else 9                              # vent seul : plus de traînées pour qu'il se voie
    for i, r in enumerate(RAFALES[:n_raf]):                            # longues traînées d'air très pâles
        r["x"] += r["v"] * k
        if r["x"] - r["long"] > DISC:
            RAFALES[i] = _rafale()
            continue
        pygame.draw.line(vent_surf, (220, 230, 245, min(255, int(r["a"] * (1.7 if VENT == 2 else 1.0)))), (r["x"], r["y"]),
                         (r["x"] - r["long"], r["y"] + 3), 1)
    vent_surf.blit(masque_meteo, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)
    screen.blit(vent_surf, (CX - R, CY - R))


# ---------- Anneau de progression autour de l'axe ----------
def dessiner_anneau_progression(p):
    r = 46
    pygame.draw.circle(screen, (70, 72, 80), (CX, CY), r, 2)           # rail de l'anneau
    if p > 0.002:
        n = max(2, int(120 * p))
        pts = [(CX + r * math.cos(-math.pi / 2 + 2 * math.pi * p * k / n),
                CY + r * math.sin(-math.pi / 2 + 2 * math.pi * p * k / n)) for k in range(n + 1)]
        pygame.draw.lines(screen, ACCENT_CLAIR, False, pts, 3)


# ---------- Thème de l'interface (bibliothèque, égaliseur, barre d'outils) ----------
# Les couleurs de ces panneaux étaient dorées / brunes. Pour ye, on fait tourner leur teinte vers le vert fluo de l'écriture sur la pochette
# et on fonce les fonds avec un soupçon de la couleur du haut du disque.
THEME_ROTATION = -20                   # degrés de rotation de teinte (0 = couleurs d'origine, dorées) : vers le jaune doré
THEME_SATURATION = 1.0                # 1 = couleurs d'origine ; plus haut = plus vif ; plus bas = plus gris
THEME_FOND = COULEURS["haut"]         # couleur du haut du disque : sert à teinter les fonds sombres
_theme_cache = {}


def th(r, g, b, a=None):
    cle = (r, g, b, a)
    if cle not in _theme_cache:
        import colorsys
        h, sat, v = colorsys.rgb_to_hsv(r / 255, g / 255, b / 255)
        h = (h + THEME_ROTATION / 360) % 1.0
        sat = min(1.0, sat * THEME_SATURATION)
        rr, gg, bb = (c * 255 for c in colorsys.hsv_to_rgb(h, sat, v))
        if v < 0.25:
            t = 0.45 * (1 - v / 0.25)
            rr, gg, bb = (c + (f * 0.28 - c) * t for c, f in zip((rr, gg, bb), THEME_FOND))
        col = (int(rr), int(gg), int(bb)) + ((a,) if a is not None else ())
        _theme_cache[cle] = col
    return _theme_cache[cle]


# =====================================================================
#  Bibliothèque : liste des titres avec recherche (touche TAB ou L)
# =====================================================================
BIBLIO = False                       # panneau ouvert ?
biblio_requete = ""                  # texte tapé dans la barre de recherche
biblio_sel = 0                       # titre surligné (index dans PISTES)
LIGNES_VISIBLES, HAUTEUR_LIGNE = 8, 44
PAN_W, PAN_H = 480, 580
PAN_X, PAN_Y = (WIN - PAN_W) // 2, (WIN - PAN_H) // 2
BIBLIO_VOILE = pygame.Surface((WIN, WIN), pygame.SRCALPHA)
BIBLIO_VOILE.fill(th(3, 2, 4, 150))                                  # le disque reste visible derrière
BIBLIO_PANNEAU = pygame.Surface((PAN_W, PAN_H), pygame.SRCALPHA)   # verre sombre translucide, coins arrondis
pygame.draw.rect(BIBLIO_PANNEAU, th(11, 7, 8, 205), (0, 0, PAN_W, PAN_H), border_radius=16)
_reflet = pygame.Surface((PAN_W, PAN_H), pygame.SRCALPHA)
for _y in range(PAN_H):                                            # léger reflet du haut vers le bas
    pygame.draw.line(_reflet, (255, 255, 255, int(34 * (1 - _y / PAN_H) + 6)), (14, _y), (PAN_W - 14, _y))
BIBLIO_PANNEAU.blit(_reflet, (0, 0))                               # blit = vrai mélange (draw.line écraserait le fond)
_m = pygame.Surface((PAN_W, PAN_H), pygame.SRCALPHA)
pygame.draw.rect(_m, th(255, 255, 255, 255), (0, 0, PAN_W, PAN_H), border_radius=16)
BIBLIO_PANNEAU.blit(_m, (0, 0), special_flags=pygame.BLEND_RGBA_MIN)
BIBLIO_SEL = pygame.Surface((PAN_W - 60, HAUTEUR_LIGNE - 6), pygame.SRCALPHA)
pygame.draw.rect(BIBLIO_SEL, th(255, 154, 60, 42), (0, 0, PAN_W - 60, HAUTEUR_LIGNE - 6), border_radius=6)
COL_OR = th(201, 144, 74)
_cache_txt = {}
_polices_serif = {}


def serif(taille, gras=False):
    """Police à empattements (Georgia sous Windows), la même que sur la maquette."""
    cle = (taille, gras)
    if cle not in _polices_serif:
        _polices_serif[cle] = creer_police(taille, gras)
    return _polices_serif[cle]


def txt_coupe(texte, taille, couleur, largeur_max, gras=False):
    """Comme txt(), mais le texte est coupé avec « … » s'il dépasse la largeur disponible."""
    if txt(texte, taille, couleur, gras).get_width() <= largeur_max:
        return txt(texte, taille, couleur, gras)
    lo, hi = 0, len(texte)
    while lo < hi:                                   # plus longue partie qui tient avec les points de suspension
        mil = (lo + hi + 1) // 2
        if txt(texte[:mil].rstrip() + "…", taille, couleur, gras).get_width() <= largeur_max:
            lo = mil
        else:
            hi = mil - 1
    return txt(texte[:lo].rstrip() + "…", taille, couleur, gras)


def txt(texte, taille, couleur, gras=False, espace=0):
    """Texte Georgia mis en cache ; espace > 0 = lettres espacées (pour le petit titre BIBLIOTHÈQUE)."""
    cle = (texte, taille, couleur, gras, espace)
    if cle not in _cache_txt:
        pol = serif(taille, gras)
        if espace:
            glyphes = [pol.render(c, True, couleur) for c in texte]
            largeur = sum(g.get_width() + espace for g in glyphes)
            surf = pygame.Surface((largeur, pol.get_height()), pygame.SRCALPHA)
            x = 0
            for g in glyphes:
                surf.blit(g, (x, 0))
                x += g.get_width() + espace
            _cache_txt[cle] = surf
        else:
            _cache_txt[cle] = pol.render(texte, True, couleur)
    return _cache_txt[cle]


def pistes_filtrees():
    q = biblio_requete.lower().strip()
    return [i for i, p in enumerate(liste_panneau()[0]) if not q or q in p["titre"].lower() or q in p["artiste"].lower()]


BIB_GEO = {"y0": 0, "debut": 0, "filtre": []}      # géométrie de la liste telle qu'elle vient d'être dessinée (pour la souris)


def choisir_titre(i):
    """Joue le titre i de la liste affichée. Retourne True si la lecture est lancée (le panneau se ferme)."""
    liste, _ = liste_panneau()
    if not (0 <= i < len(liste)):
        return False
    p = liste[i]
    if p.get("uri") and SPOTIFY_CLIENT_ID and SPOTIFY_ETAT["token"]:
        spot_jouer(p)
        return True
    MSG_BIB.update(texte="Choisir un titre demande Spotify relié (Client ID)", t=time.time())
    return False


def dessiner_biblio(now):
    screen.blit(BIBLIO_VOILE, (0, 0))
    screen.blit(BIBLIO_PANNEAU, (PAN_X, PAN_Y))
    pygame.draw.rect(screen, (*COL_OR,), (PAN_X, PAN_Y, PAN_W, PAN_H), 1, border_radius=16)
    LISTE, est_album = liste_panneau()
    cour_i = indice_courant(LISTE, est_album)
    petit, nom_t = libelle_panneau()
    screen.blit(txt(petit, 12, th(154, 138, 120), False, 4), (PAN_X + 30, PAN_Y + 28))
    screen.blit(txt(nom_t if len(nom_t) <= 34 else nom_t[:33] + "…", 24, th(243, 230, 211)), (PAN_X + 30, PAN_Y + 46))
    # barre de recherche
    bx, by, bw, bh = PAN_X + 30, PAN_Y + 90, PAN_W - 60, 40
    pygame.draw.rect(screen, th(23, 16, 15), (bx, by, bw, bh), border_radius=8)
    pygame.draw.rect(screen, ACCENT if biblio_requete else th(140, 100, 55), (bx, by, bw, bh), 1, border_radius=8)
    if biblio_requete:
        t = txt(biblio_requete, 17, th(245, 238, 228))
        screen.blit(t, (bx + 16, by + bh // 2 - t.get_height() // 2))
        if int(now * 2) % 2 == 0:                                          # curseur clignotant
            pygame.draw.line(screen, ACCENT_CLAIR, (bx + 19 + t.get_width(), by + 10), (bx + 19 + t.get_width(), by + bh - 10), 2)
    else:
        t = txt("Rechercher un titre ou un artiste…", 15, th(125, 109, 94))
        screen.blit(t, (bx + 16, by + bh // 2 - t.get_height() // 2))
    filtre = pistes_filtrees()
    n = len(filtre)
    c = txt(f"{n} titre{'s' if n > 1 else ''}", 12, th(130, 116, 102))
    screen.blit(c, (PAN_X + PAN_W - 30 - c.get_width(), PAN_Y + 30))
    # liste
    y0 = PAN_Y + 150
    if not n:
        BIB_GEO.update(y0=y0, debut=0, filtre=[])
        t = txt("Aucun résultat", 17, th(130, 116, 102))
        screen.blit(t, (PAN_X + PAN_W // 2 - t.get_width() // 2, y0 + 40))
    else:
        pos = filtre.index(biblio_sel) if biblio_sel in filtre else 0
        debut = max(0, min(pos - LIGNES_VISIBLES // 2, n - LIGNES_VISIBLES))
        BIB_GEO.update(y0=y0, debut=debut, filtre=filtre)
        for r, i in enumerate(filtre[debut:debut + LIGNES_VISIBLES]):
            p = LISTE[i]
            y = y0 + r * HAUTEUR_LIGNE
            courant, surligne = (i == cour_i), (i == biblio_sel)
            invite = p["artiste"].split(" ft. ", 1)[1] if " ft. " in p["artiste"] else ""
            if surligne:
                screen.blit(BIBLIO_SEL, (PAN_X + 30, y))
            coul = th(255, 207, 138) if courant else th(239, 227, 210)
            screen.blit(txt(str(i + 1) if est_album else p.get("heure", ""), 12, th(111, 98, 86)), (PAN_X + 44, y + 11))
            d = int(p["duree"])
            td = txt(f"{d // 60}:{d % 60:02d}", 14, th(163, 147, 133))
            place = PAN_W - 88 - 54 - td.get_width() - 14                   # largeur disponible entre le numéro et la durée
            screen.blit(txt_coupe(p["titre"], 17, coul, place), (PAN_X + 88, y + (3 if invite else 9)))
            if invite:
                screen.blit(txt_coupe("ft. " + invite, 11, th(133, 118, 106), place), (PAN_X + 88, y + 23))
            screen.blit(td, (PAN_X + PAN_W - 54 - td.get_width(), y + 10))
            if courant:                                                   # titre en cours de lecture
                pygame.draw.circle(screen, th(255, 207, 138), (PAN_X + PAN_W - 40, y + 19), 3)
        if n > LIGNES_VISIBLES:                                           # ascenseur discret
            haut = LIGNES_VISIBLES * HAUTEUR_LIGNE
            h = max(24, haut * LIGNES_VISIBLES // n)
            yy = y0 + (haut - h) * debut // max(1, n - LIGNES_VISIBLES)
            pygame.draw.rect(screen, th(95, 78, 62), (PAN_X + PAN_W - 16, yy, 3, h), border_radius=2)
    if MSG_BIB["texte"] and time.time() - MSG_BIB["t"] < 4:
        pied = txt(MSG_BIB["texte"], 12, ACCENT_CLAIR)
    else:
        pied = txt("Haut Bas  parcourir      Entrée / clic  jouer      Échap  fermer", 12, th(125, 109, 94))
    screen.blit(pied, (PAN_X + PAN_W // 2 - pied.get_width() // 2, PAN_Y + PAN_H - 34))


# =====================================================================
#  Égaliseur 7 bandes + presets sonores (touche Q) - MAQUETTE : le vrai traitement se fera dans le DSP du produit
# =====================================================================
EQ_OUVERT = False
EQ_BANDES = ["60 Hz", "150 Hz", "400 Hz", "1 kHz", "2,5 kHz", "6 kHz", "12 kHz"]
EQ_MAX = 9.0                                        # réglage maximal en dB (de -9 à +9)
#            nom,            [60,  150, 400,  1k, 2.5k,  6k, 12k]   en dB (valeurs de départ, à affiner à l'écoute)
EQ_PRESETS = [("CLASSIC",     [1.0, 1.0, 0.0, 0.0, 0.5, 1.0, 1.0]),
              ("STUDIO",      [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]),
              ("FUNK 70s",    [1.5, 2.0, 0.5, 0.0, 1.0, 0.5, -0.5]),
              ("VINYL WARM",  [1.0, 2.0, 1.0, 0.0, -1.0, -1.5, -2.0]),
              ("JAZZ CLUB",   [1.0, 1.5, 1.0, 0.0, 0.5, 0.0, -1.0]),
              ("HIP-HOP 90s", [4.0, 3.0, 0.0, -1.0, 0.0, 1.0, 1.0]),
              ("DISCO FEVER", [2.0, 1.5, 0.0, 0.0, 1.0, 2.5, 2.5]),
              ("DANCE",       [4.0, 3.0, 0.0, -1.0, 1.0, 2.0, 2.0]),
              ("STADIUM",     [3.0, 2.0, -1.0, -1.0, 1.0, 3.0, 3.0]),
              ("VOCAL",       [-2.0, -1.0, 1.0, 3.0, 3.0, 1.0, 0.0]),
              ("NIGHT",       [-2.0, -1.0, 0.0, 0.0, -1.0, -2.0, -3.0]),
              ("DEEP BASS",   [6.0, 4.0, 1.0, 0.0, 0.0, 0.0, 0.0])]
eq_preset = 0                                       # index du preset actif (None = réglage personnalisé)
eq_gains = list(EQ_PRESETS[0][1])
eq_bande = 0                                        # bande sélectionnée au clavier
eq_drag = None                                      # bande en cours de glissement à la souris
CH_W = (PAN_W - 50 - 16) // 3
SL_TOP, SL_H = PAN_Y + 305, 190
CHIP_SEL = pygame.Surface((CH_W, 30), pygame.SRCALPHA)
pygame.draw.rect(CHIP_SEL, th(255, 154, 60, 60), (0, 0, CH_W, 30), border_radius=8)


def eq_nom():
    return EQ_PRESETS[eq_preset][0] if eq_preset is not None else "PERSONNALISÉ"


def eq_choisir(i):
    global eq_preset
    eq_preset = i % len(EQ_PRESETS)
    eq_gains[:] = EQ_PRESETS[eq_preset][1]


def eq_regler(i, g):
    global eq_preset
    eq_gains[i] = max(-EQ_MAX, min(EQ_MAX, round(g * 2) / 2))
    eq_preset = None                                # on a touché aux curseurs : réglage personnalisé


def eq_mult(i):
    """Effet visuel : les barres du visualiseur suivent l'égaliseur (graves à gauche, aigus à droite)."""
    pos = i / (N_BARRES - 1) * (len(eq_gains) - 1)
    k = min(len(eq_gains) - 2, int(pos))
    g = eq_gains[k] + (eq_gains[k + 1] - eq_gains[k]) * (pos - k)
    return 10 ** (g / 20 * 0.9)


def _chip_rect(i):
    return pygame.Rect(PAN_X + 25 + (i % 3) * (CH_W + 8), PAN_Y + 108 + (i // 3) * 38, CH_W, 30)


def _sl_x(i):
    return PAN_X + 25 + int((i + 0.5) * (PAN_W - 50) / len(EQ_BANDES))


def _sl_y(g):
    return SL_TOP + SL_H / 2 - g / EQ_MAX * (SL_H / 2)


def courbe_lisse(pts, n=16):
    """Courbe arrondie qui passe par tous les points (spline de Catmull-Rom) au lieu de segments droits."""
    if len(pts) < 3:
        return pts
    p = [pts[0]] + list(pts) + [pts[-1]]
    out = []
    for i in range(1, len(p) - 2):
        p0, p1, p2, p3 = p[i - 1], p[i], p[i + 1], p[i + 2]
        for k in range(n):
            t = k / n
            t2, t3 = t * t, t * t * t
            out.append(tuple(0.5 * ((2 * p1[j]) + (-p0[j] + p2[j]) * t + (2 * p0[j] - 5 * p1[j] + 4 * p2[j] - p3[j]) * t2
                                    + (-p0[j] + 3 * p1[j] - 3 * p2[j] + p3[j]) * t3) for j in (0, 1)))
    out.append(pts[-1])
    return out


def eq_souris(e):
    global eq_drag, eq_bande
    if e.type == pygame.MOUSEBUTTONDOWN and e.button == 1:
        for i in range(len(EQ_PRESETS)):
            if _chip_rect(i).collidepoint(e.pos):
                eq_choisir(i)
                return
        for i in range(len(EQ_BANDES)):
            if abs(e.pos[0] - _sl_x(i)) < 26 and SL_TOP - 12 <= e.pos[1] <= SL_TOP + SL_H + 12:
                eq_drag, eq_bande = i, i
                eq_regler(i, (SL_TOP + SL_H / 2 - e.pos[1]) / (SL_H / 2) * EQ_MAX)
                return
    elif e.type == pygame.MOUSEMOTION and eq_drag is not None:
        eq_regler(eq_drag, (SL_TOP + SL_H / 2 - e.pos[1]) / (SL_H / 2) * EQ_MAX)
    elif e.type == pygame.MOUSEBUTTONUP:
        eq_drag = None


def dessiner_eq(now):
    screen.blit(BIBLIO_VOILE, (0, 0))
    screen.blit(BIBLIO_PANNEAU, (PAN_X, PAN_Y))
    pygame.draw.rect(screen, COL_OR, (PAN_X, PAN_Y, PAN_W, PAN_H), 1, border_radius=16)
    screen.blit(txt("SON", 12, th(154, 138, 120), False, 4), (PAN_X + 30, PAN_Y + 28))
    screen.blit(txt("Égaliseur", 24, th(243, 230, 211)), (PAN_X + 30, PAN_Y + 46))
    n = txt(eq_nom(), 13, th(255, 207, 138))
    screen.blit(n, (PAN_X + PAN_W - 30 - n.get_width(), PAN_Y + 30))
    # presets
    for i, (nom, _) in enumerate(EQ_PRESETS):
        r = _chip_rect(i)
        actif = (i == eq_preset)
        if actif:
            screen.blit(CHIP_SEL, r.topleft)
        pygame.draw.rect(screen, ACCENT if actif else th(96, 72, 46), r, 1, border_radius=8)
        t = txt(nom, 12, th(255, 207, 138) if actif else th(200, 186, 168), False, 1)
        screen.blit(t, (r.centerx - t.get_width() // 2, r.centery - t.get_height() // 2))
    # curseurs
    mid = SL_TOP + SL_H // 2
    for x in range(PAN_X + 25, PAN_X + PAN_W - 25, 8):                     # ligne du 0 dB en pointillés
        pygame.draw.line(screen, th(96, 72, 46), (x, mid), (x + 3, mid), 1)
    pts = []
    for i, g in enumerate(eq_gains):
        x, y = _sl_x(i), int(_sl_y(g))
        pts.append((x, y))
        pygame.draw.line(screen, th(58, 48, 42), (x, SL_TOP), (x, SL_TOP + SL_H), 2)
        pygame.draw.line(screen, th(255, 154, 60), (x, mid), (x, y), 4)
        v = txt(f"{g:+.1f}".replace("+0.0", "0.0").replace("-0.0", "0.0"), 13, th(239, 227, 210) if i == eq_bande else th(163, 147, 133))
        screen.blit(v, (x - v.get_width() // 2, SL_TOP - 28))
        f = txt(EQ_BANDES[i], 12, th(255, 207, 138) if i == eq_bande else th(133, 118, 106))
        screen.blit(f, (x - f.get_width() // 2, SL_TOP + SL_H + 12))
    pygame.draw.lines(screen, th(255, 207, 138), False, courbe_lisse(pts), 3)   # courbe de réponse arrondie
    for i, (x, y) in enumerate(pts):
        pygame.draw.circle(screen, th(239, 227, 210), (x, y), 8)
        pygame.draw.circle(screen, ACCENT if i == eq_bande else th(96, 72, 46), (x, y), 8, 2)
    note = txt("Maquette : le vrai son sera traité par le DSP du produit", 11, th(125, 109, 94))
    screen.blit(note, (PAN_X + PAN_W // 2 - note.get_width() // 2, PAN_Y + PAN_H - 56))
    pied = txt("Gauche Droite  bande      Haut Bas  gain      Tab  preset      Échap  fermer", 12, th(125, 109, 94))
    screen.blit(pied, (PAN_X + PAN_W // 2 - pied.get_width() // 2, PAN_Y + PAN_H - 34))


_son_cache = {}


def texte_son():
    """Genre de l'album (constante GENRE), affiché sous le temps."""
    if "genre" not in _son_cache:
        _son_cache["genre"] = spaced(GENRE.upper(), police(12), th(170, 150, 125), 2)
    return _son_cache["genre"]


# =====================================================================
#  Œil de HAL 9000 (2001, l'Odyssée de l'espace) au centre du disque
# =====================================================================
HAL_R = 40                              # rayon de l'œil (pixels)
HAL_COULEUR = (240, 242, 250)            # point blanc ; mets (225, 45, 30) pour le rouge de HAL, ou ACCENT pour la couleur de l'album
HAL_DECALAGE_Y = -2                     # léger décalage vertical, pour centrer l'œil entre les lignes de texte


def fabriquer_oeil():
    taille = 2 * (HAL_R + 6)
    c = taille // 2
    surf = pygame.Surface((taille, taille), pygame.SRCALPHA)
    for i in range(6):                                                    # ombre portée douce
        pygame.draw.circle(surf, (0, 0, 0, 18), (c + 2, c + 3), HAL_R + 5 - i)
    for y in range(taille):
        for x in range(taille):
            dx, dy = x - c, y - c
            d = math.hypot(dx, dy)
            if d > HAL_R + 0.5:
                continue
            if d >= HAL_R - 8:                                            # anneau métallique : lumière en haut à gauche
                t = (0.5 + 0.5 * math.cos(math.atan2(dy, dx) - math.radians(225))) ** 1.4
                col = tuple(int(a + (b - a) * t) for a, b in zip((58, 60, 66), (236, 237, 242)))
                a_bord = min(1.0, HAL_R + 0.5 - d) * min(1.0, d - (HAL_R - 8) + 0.5)
                alpha = int(255 * max(0.0, min(1.0, a_bord)))
            else:                                                         # verre noir, un peu plus clair vers le bord
                v = 3 + int(15 * (d / (HAL_R - 8)) ** 3)
                col, alpha = (v, v, v + 3), 255
            surf.set_at((x, y), (*col, alpha))
    pygame.draw.circle(surf, (28, 28, 32), (c, c), HAL_R - 8, 1)          # biseau entre le métal et le verre
    for r, v in ((HAL_R - 14, 20), (HAL_R - 21, 15)):                     # anneaux concentriques de l'objectif
        pygame.draw.circle(surf, (v, v, v + 4), (c, c), r, 1)
    reflet = pygame.Surface((taille, taille), pygame.SRCALPHA)
    pygame.draw.ellipse(reflet, (255, 255, 255, 26), (c - 24, c - 26, 22, 12))      # reflet sur le verre
    pygame.draw.circle(reflet, (255, 255, 255, 70), (c - 15, c - 15), 2)
    surf.blit(reflet, (0, 0))
    return surf.convert_alpha()


oeil_base = fabriquer_oeil()
oeil_lueur = pygame.Surface((48, 48), pygame.SRCALPHA)


def dessiner_oeil(now, pulse, ratio):
    """Œil de HAL : le point rouge bat avec le tempo, et respire doucement à la pause."""
    cx, cy = CX, CY + HAL_DECALAGE_Y
    screen.blit(oeil_base, (cx - oeil_base.get_width() // 2, cy - oeil_base.get_height() // 2))
    veille = 0.30 + 0.10 * math.sin(now * 1.5)
    force = veille * (1 - ratio) + (0.55 + 0.45 * pulse) * ratio
    force = max(0.0, min(1.0, force))
    couleur = HAL_COULEUR
    coeur = (255, 255, 255)
    centre = (255, 255, 255)
    oeil_lueur.fill((0, 0, 0, 0))
    for i in range(9):
        pygame.draw.circle(oeil_lueur, (*couleur, int(force * (10 + i * 7))), (24, 24), 20 - i * 2)
    pygame.draw.circle(oeil_lueur, (*couleur, int(255 * min(1.0, force + 0.2))), (24, 24), 5)
    pygame.draw.circle(oeil_lueur, coeur, (24, 24), 3)
    pygame.draw.circle(oeil_lueur, centre, (24, 24), 1)
    screen.blit(oeil_lueur, (cx - 24, cy - 24))


# =====================================================================
#  Grain de pellicule des années 70 (touche 7)
# =====================================================================
GRAIN = False                        # touche 7 pour activer / désactiver
GRAIN_FORCE = 30                     # opacité du grain (0-255) : plus haut = grain plus marqué
GRAIN_FPS = 10                       # images de grain par seconde (scintillement)
GRAIN_TAILLE = 2                     # taille d'un grain en pixels (1 = fin, 3 = gros)
grain_images = None                  # fabriquées au premier appui sur 7


def fabriquer_grain(n=6):
    """n images de bruit légèrement chaud (un peu moins de bleu), jouées en boucle."""
    import os
    w = WIN // GRAIN_TAILLE
    table_vert = bytes(int(i * 0.93) for i in range(256))
    table_bleu = bytes(int(i * 0.80) for i in range(256))
    masque = pygame.Surface((WIN, WIN), pygame.SRCALPHA)        # grain seulement sur le disque vinyle
    pygame.draw.circle(masque, (255, 255, 255, 255), (CX, CY), R)
    images = []
    for _ in range(n):
        gris = os.urandom(w * w)
        buf = bytearray(w * w * 4)
        buf[0::4] = gris
        buf[1::4] = gris.translate(table_vert)
        buf[2::4] = gris.translate(table_bleu)
        buf[3::4] = bytes([GRAIN_FORCE]) * (w * w)
        petit = pygame.image.frombuffer(bytes(buf), (w, w), "RGBA")
        img = pygame.transform.smoothscale(petit, (WIN, WIN)).convert_alpha()
        img.blit(masque, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)
        images.append(img)
    return images


# =====================================================================
#  Barre d'outils sous le disque : REVERB, EQ, VOLUME, PITCH
# =====================================================================
BY, BR = 826, 28                                     # hauteur du centre des boutons et rayon
OUTILS_FERME = [("effets", CX - 90), ("volume", CX), ("bluetooth", CX + 90)]
OUTILS_OUVERT = [("effets", CX - 135), ("reverb", CX - 45), ("eq", CX + 45), ("pitch", CX + 135)]   # barre dépliée : volume et Bluetooth disparaissent
EFFETS_OUVERT = False                # clic sur le logo « effets » : déplie réverb, égaliseur et pitch


def outils_actuels():
    return OUTILS_OUVERT if EFFETS_OUVERT else OUTILS_FERME
CARTE = pygame.Rect(CX - 250, 742, 500, 46)          # carte large avec le curseur de l'outil actif
PISTE_X0, PISTE_X1 = CARTE.x + 112, CARTE.x + 362
outil_actif, outil_epingle, t_outil, outil_drag = None, False, 0.0, False
TEINTE = th(190, 170, 140)


def regler_outil(nom, v):
    """Applique une valeur à un outil (avec arrondi) ; le pitch met aussi à jour le BPM affiché."""
    global REVERB, VOLUME, PITCH, PITCH_F, textes
    if nom == "reverb":
        REVERB = int(max(0, min(100, round(v / 5) * 5)))
    elif nom == "volume":
        VOLUME = int(max(0, min(100, round(v / 5) * 5)))
    elif nom == "pitch":
        PITCH = int(max(-PITCH_MAX, min(PITCH_MAX, round(v))))
        PITCH_F = facteur_pitch(PISTES[index])
        textes = construire_textes(PISTES[index], index + 1)       # le BPM affiché change tout de suite


def valeur_outil(nom):
    return {"reverb": REVERB, "volume": VOLUME, "pitch": PITCH}[nom]


def fraction_outil(nom):
    return {"reverb": REVERB / 100, "volume": VOLUME / 100, "pitch": (PITCH + PITCH_MAX) / (2 * PITCH_MAX)}[nom]


def regler_par_x(nom, x):
    f = max(0.0, min(1.0, (x - PISTE_X0) / (PISTE_X1 - PISTE_X0)))
    regler_outil(nom, {"reverb": f * 100, "volume": f * 100, "pitch": f * 2 * PITCH_MAX - PITCH_MAX}[nom])


def outil_sous(pos):
    if POSITION_TEXTE != "centre":
        return None
    for nom, x in outils_actuels():
        if math.hypot(pos[0] - x, pos[1] - BY) <= BR + 6:
            return nom
    return None


def barre_souris(e):
    global outil_actif, outil_epingle, t_outil, outil_drag, EQ_OUVERT, BLUETOOTH, EFFETS_OUVERT
    carte_visible = outil_actif and (outil_epingle or pygame.time.get_ticks() / 1000 - t_outil < 3)
    if e.type == pygame.MOUSEBUTTONDOWN and e.button in (1, 3):
        nom = outil_sous(e.pos)
        if nom and e.button == 3:                                   # clic droit : remise à zéro de l'outil
            if nom == "effets":                                     # clic droit sur le logo : réverb et pitch à zéro
                regler_outil("reverb", 0)
                regler_outil("pitch", 0)
            elif nom not in ("eq", "bluetooth"):
                regler_outil(nom, {"reverb": 0, "volume": 70, "pitch": 0}[nom])
        elif nom and e.button == 1:
            if nom == "effets":                                     # le logo déplie / replie la famille d'effets
                EFFETS_OUVERT = not EFFETS_OUVERT
                if not EFFETS_OUVERT and outil_actif in ("reverb", "pitch"):
                    outil_actif = None
            elif nom == "eq":
                EQ_OUVERT, outil_actif = True, None
            elif nom == "bluetooth":
                BLUETOOTH, outil_actif = not BLUETOOTH, None            # interrupteur Bluetooth
            else:
                outil_epingle = True
                outil_actif = None if outil_actif == nom and carte_visible else nom
                t_outil = pygame.time.get_ticks() / 1000
        elif carte_visible and CARTE.collidepoint(e.pos) and e.button == 1:
            outil_drag = True
            regler_par_x(outil_actif, e.pos[0])
        elif e.button == 1:
            outil_actif = None
    elif e.type == pygame.MOUSEMOTION and outil_drag and outil_actif:
        regler_par_x(outil_actif, e.pos[0])
    elif e.type == pygame.MOUSEBUTTONUP:
        outil_drag = False
    elif e.type == pygame.MOUSEWHEEL:                               # molette : sur un bouton ou sur la carte ouverte
        cible = outil_sous(pygame.mouse.get_pos()) or (outil_actif if carte_visible else None)
        if cible and cible not in ("effets", "eq", "bluetooth"):
            pas = {"reverb": 5, "volume": 5, "pitch": 1}[cible]
            regler_outil(cible, valeur_outil(cible) + e.y * pas)
            if not outil_epingle or outil_actif != cible:
                outil_actif, outil_epingle = cible, False
            t_outil = pygame.time.get_ticks() / 1000


def icone(nom, cx, cy, vif):
    c = ACCENT_CLAIR if vif else TEINTE
    dim = th(96, 80, 62)
    if nom == "reverb":                                              # un point et des ondes qui s'éloignent
        pygame.draw.circle(screen, c, (cx - 11, cy), 3)
        for k, r in enumerate((8, 14, 20)):
            allume = REVERB > (0, 33, 66)[k]
            pygame.draw.arc(screen, c if allume else dim, pygame.Rect(cx - 11 - r, cy - r, 2 * r, 2 * r),
                            math.radians(-52), math.radians(52), 2)
    elif nom == "eq":                                                # trois curseurs qui suivent l'égaliseur
        for k, b in enumerate((1, 3, 5)):
            x = cx - 10 + 10 * k
            pygame.draw.line(screen, dim, (x, cy - 12), (x, cy + 12), 2)
            pygame.draw.circle(screen, c, (x, int(cy - eq_gains[b] / EQ_MAX * 9)), 3)
    elif nom == "volume":                                            # haut-parleur + ondes (barré à 0)
        pygame.draw.polygon(screen, c, [(cx - 13, cy - 4), (cx - 7, cy - 4), (cx + 1, cy - 11), (cx + 1, cy + 11),
                                        (cx - 7, cy + 4), (cx - 13, cy + 4)])
        for k, r in enumerate((6, 11, 16)):
            if VOLUME > (0, 33, 66)[k]:
                pygame.draw.arc(screen, c, pygame.Rect(cx + 1 - r, cy - r, 2 * r, 2 * r), math.radians(-45), math.radians(45), 2)
        if VOLUME == 0:
            pygame.draw.line(screen, c, (cx + 6, cy - 6), (cx + 15, cy + 6), 2)
            pygame.draw.line(screen, c, (cx + 15, cy - 6), (cx + 6, cy + 6), 2)
    elif nom == "bluetooth":                                         # rune Bluetooth (bleue quand c'est activé)
        cb = (110, 165, 255) if BLUETOOTH else dim
        pygame.draw.lines(screen, cb, False, [(cx - 6, cy - 6), (cx + 6, cy + 6), (cx, cy + 12), (cx, cy - 12),
                                              (cx + 6, cy - 6), (cx - 6, cy + 6)], 2)
    elif nom == "effets":                                            # logo des effets : paquet d'ondes avec un point à chaque bout
        pts = []
        for k in range(-14, 15):
            env = math.exp(-(k / 8.0) ** 2)
            pts.append((cx + k * 1.7, cy - 13 * env * math.cos(k * 0.45)))
        pygame.draw.lines(screen, c, False, pts, 2)
        pygame.draw.circle(screen, c, (cx - 25, int(pts[0][1])), 3)
        pygame.draw.circle(screen, c, (cx + 25, int(pts[-1][1])), 3)
    else:                                                            # curseur de pitch : + en haut, - en bas
        pygame.draw.line(screen, dim, (cx - 3, cy - 13), (cx - 3, cy + 13), 2)
        y = int(cy - PITCH / PITCH_MAX * 10)
        pygame.draw.rect(screen, c, (cx - 9, y - 3, 12, 6), border_radius=2)
        pygame.draw.line(screen, c, (cx + 8, cy - 11), (cx + 14, cy - 11), 2)
        pygame.draw.line(screen, c, (cx + 11, cy - 14), (cx + 11, cy - 8), 2)
        pygame.draw.line(screen, c, (cx + 8, cy + 11), (cx + 14, cy + 11), 2)


# ---------- Boutons de transport (en bas à gauche) : lecture/pause bleu, stop rouge, précédent / suivant orange ----------
TRANSPORT_R = 19
ALEATOIRE = False                    # lecture aléatoire (bouton à droite de « suivant »)
T_ALEA = [0.0]                       # dernier clic sur le bouton (on laisse 2 s à l'application pour suivre)
TRANSPORT = [("lecture", 44, (70, 130, 255)), ("prec", 94, (255, 140, 30)), ("suiv", 144, (255, 140, 30)), ("alea", 194, (255, 140, 30)), ("paroles", WIN - 60, (255, 140, 30))]


def transport_sous(pos):
    for nom, x, c in TRANSPORT:
        if math.hypot(pos[0] - x, pos[1] - BY) <= TRANSPORT_R + 4:
            return nom
    return None


def dessiner_transport(now):
    pos = pygame.mouse.get_pos()
    if time.time() - MSG_ALEA["t"] < 3.5 and MSG_ALEA["texte"]:
        m = txt(MSG_ALEA["texte"], 12, th(214, 190, 150))
        screen.blit(m, (30, BY - TRANSPORT_R - 10 - m.get_height()))
    survol = transport_sous(pos)
    for nom, x, c in TRANSPORT:
        vif = nom == survol
        actif_alea = (nom == "alea" and ALEATOIRE) or (nom == "paroles" and PAROLES_ON)
        pygame.draw.circle(screen, th(16, 11, 11), (x, BY), TRANSPORT_R)
        if actif_alea:
            pygame.draw.circle(screen, ACCENT, (x, BY), TRANSPORT_R, 2)                       # mode aléatoire actif : anneau coloré
        else:
            pygame.draw.circle(screen, th(150, 112, 62) if vif else th(82, 62, 42), (x, BY), TRANSPORT_R, 1)
        ic = ACCENT_CLAIR if (vif or actif_alea) else TEINTE                  # mêmes couleurs que EFFETS / VOL / BLUETOOTH (celles de la musique)
        if nom == "lecture":
            if en_lecture:                                           # en lecture : on propose « pause »
                pygame.draw.rect(screen, ic, (x - 7, BY - 8, 5, 16), border_radius=1)
                pygame.draw.rect(screen, ic, (x + 2, BY - 8, 5, 16), border_radius=1)
            else:
                pygame.draw.polygon(screen, ic, [(x - 5, BY - 9), (x - 5, BY + 9), (x + 8, BY)])
        elif nom == "paroles":                                       # crayon-micro et onde sonore (logo des paroles)
            def _r(px, py, a=math.radians(32)):
                return (x + 2 + (px * math.cos(a) - py * math.sin(a)) * 0.8, BY - 1 + (px * math.sin(a) + py * math.cos(a)) * 0.8)
            pygame.draw.polygon(screen, ic, [_r(-4.6, -3), _r(4.6, -3), _r(4.6, 6), _r(0, 13), _r(-4.6, 6)])      # corps du crayon
            pygame.draw.circle(screen, ic, _r(0, -8.5), int(5.2 * 0.8 + 0.5))                                    # tête du micro
            pygame.draw.polygon(screen, ic, [_r(-4.6, -8.5), _r(4.6, -8.5), _r(4.6, -3), _r(-4.6, -3)])
            fond_b = th(16, 11, 11)
            for gy in (-8.5, -5.8):                                                                              # grille du micro
                pygame.draw.line(screen, fond_b, _r(-4.6, gy), _r(4.6, gy), 1)
            pygame.draw.polygon(screen, fond_b, [_r(0, 13), _r(-1.5, 10.8), _r(1.5, 10.8)])                          # mine
            pygame.draw.lines(screen, ic, False, [(x - 17, BY + 3), (x - 12, BY + 3), (x - 10, BY - 3), (x - 8, BY + 7), (x - 6, BY + 1)], 1)   # onde sonore
        elif nom == "alea":                                          # deux flèches qui se croisent
            pygame.draw.lines(screen, ic, False, [(x - 9, BY - 5), (x - 4, BY - 5), (x + 3, BY + 5), (x + 6, BY + 5)], 2)
            pygame.draw.lines(screen, ic, False, [(x - 9, BY + 5), (x - 4, BY + 5), (x + 3, BY - 5), (x + 6, BY - 5)], 2)
            pygame.draw.polygon(screen, ic, [(x + 5, BY + 1), (x + 5, BY + 9), (x + 11, BY + 5)])
            pygame.draw.polygon(screen, ic, [(x + 5, BY - 9), (x + 5, BY - 1), (x + 11, BY - 5)])
        elif nom == "prec":
            pygame.draw.rect(screen, ic, (x - 9, BY - 8, 3, 16))
            pygame.draw.polygon(screen, ic, [(x + 8, BY - 8), (x + 8, BY + 8), (x - 4, BY)])
        else:
            pygame.draw.rect(screen, ic, (x + 6, BY - 8, 3, 16))
            pygame.draw.polygon(screen, ic, [(x - 8, BY - 8), (x - 8, BY + 8), (x + 4, BY)])


def action_transport(nom):
    if nom == "lecture":
        lecteur.lecture_pause()
    elif nom == "prec":
        lecteur.precedent()
    elif nom == "suiv":
        lecteur.suivant()
    elif nom == "paroles":
        basculer_paroles()
    elif nom == "alea":
        global ALEATOIRE
        ALEATOIRE = not ALEATOIRE
        T_ALEA[0] = time.time()
        lecteur.melanger(ALEATOIRE)


def etiquette_outil(nom):
    if nom == "reverb":
        return f"REVERB {REVERB} %" if REVERB else "REVERB"
    if nom == "eq":
        return "EQ · " + eq_nom()
    if nom == "effets":
        return "EFFETS"
    if nom == "volume":
        return f"VOL {VOLUME}"
    if nom == "bluetooth":
        return "BLUETOOTH · ON" if BLUETOOTH else "BLUETOOTH"
    return f"PITCH {PITCH:+d}" if PITCH else "PITCH"


def dessiner_barre(now):
    pos = pygame.mouse.get_pos()
    survol = outil_sous(pos)
    for nom, x in outils_actuels():
        actif = (nom == outil_actif) or (nom == "eq" and EQ_OUVERT) or (nom == "effets" and EFFETS_OUVERT)
        vif = actif or nom == survol
        pygame.draw.circle(screen, th(16, 11, 11), (x, BY), BR)
        if nom == "bluetooth" and BLUETOOTH:                                  # anneau bleu qui respire
            lueur = int(150 + 80 * math.sin(now * 3))
            pygame.draw.circle(screen, (60, 100, lueur), (x, BY), BR, 2)
        else:
            pygame.draw.circle(screen, ACCENT if actif else (th(150, 112, 62) if vif else th(82, 62, 42)), (x, BY), BR, 2 if actif else 1)
        icone(nom, x, BY, vif)
        t = txt(etiquette_outil(nom), 11, th(214, 190, 150) if vif else th(140, 124, 108))
        screen.blit(t, (x - t.get_width() // 2, BY + BR + 8))
    if outil_actif and (outil_epingle or now - t_outil < 3):          # carte avec le curseur de l'outil
        pygame.draw.rect(screen, th(13, 9, 10), CARTE, border_radius=12)
        pygame.draw.rect(screen, COL_OR, CARTE, 1, border_radius=12)
        nom = outil_actif
        screen.blit(txt({"reverb": "REVERB", "volume": "VOLUME", "pitch": "PITCH"}[nom], 12, th(214, 190, 150), False, 3),
                    (CARTE.x + 20, CARTE.centery - 8))
        pygame.draw.line(screen, th(70, 56, 46), (PISTE_X0, CARTE.centery), (PISTE_X1, CARTE.centery), 3)
        if nom == "pitch":                                             # repère du 0 au milieu
            pygame.draw.line(screen, th(150, 112, 62), ((PISTE_X0 + PISTE_X1) // 2, CARTE.centery - 7),
                             ((PISTE_X0 + PISTE_X1) // 2, CARTE.centery + 7), 1)
        kx = int(PISTE_X0 + fraction_outil(nom) * (PISTE_X1 - PISTE_X0))
        pygame.draw.line(screen, ACCENT, (PISTE_X0 if nom != "pitch" else (PISTE_X0 + PISTE_X1) // 2, CARTE.centery),
                         (kx, CARTE.centery), 3)
        pygame.draw.circle(screen, th(239, 227, 210), (kx, CARTE.centery), 7)
        pygame.draw.circle(screen, ACCENT, (kx, CARTE.centery), 7, 2)
        if nom == "pitch":
            b = PISTES[index]["bpm"]
            valeur = f"{PITCH:+d}" + (f"  ·  {round(b * PITCH_F)} BPM" if b else "")
        else:
            valeur = f"{valeur_outil(nom)} %" if nom == "reverb" else f"{valeur_outil(nom)}"
        v = txt(valeur, 13, th(255, 207, 138))
        screen.blit(v, (CARTE.right - 18 - v.get_width(), CARTE.centery - v.get_height() // 2))



# =====================================================================
#  Mode live : appliquer un média, des couleurs
# =====================================================================
def appliquer_couleurs(couleurs, positions=None, accent_clair=None, rotation=0, saturation=1.0, halo_div=1, genre=""):
    """Reconstruit le disque, le halo, le cadre, les graduations et le thème à partir d'une nouvelle palette."""
    global ACCENT, ACCENT_CLAIR, POSITIONS_COULEURS, THEME_ROTATION, THEME_SATURATION, THEME_FOND
    global disque_base, halo, cadre, TICK_SOMBRE, TICK_CLAIR, GENRE, HALO_DIVISEUR, TEINTE, COL_OR
    COULEURS.clear()
    for k, v in couleurs:
        COULEURS[k] = tuple(v)
    nb = len([k for k in COULEURS if k != "lueur"])
    POSITIONS_COULEURS = list(positions) if positions and len(positions) == nb else [i / (nb - 1) for i in range(nb)]
    ACCENT = COULEURS["lueur"]
    ACCENT_CLAIR = tuple(accent_clair) if accent_clair else theme_auto(ACCENT)[2]
    THEME_ROTATION = rotation if rotation is not None else 0
    THEME_SATURATION = saturation if saturation is not None else 1.0
    THEME_FOND = COULEURS["haut"]
    _theme_cache.clear()
    _son_cache.clear()
    disque_base = fabriquer_disque()
    maj_disque_aff()
    halo = fabriquer_halo()
    cadre = fabriquer_cadre()
    TICK_SOMBRE = [tuple(int(c * 0.45) for c in couleur_a((sy + 1) / 2)) for sx, sy in TICKS]
    TICK_CLAIR = [tuple(int(c + (255 - c) * 0.45) for c in couleur_a((sy + 1) / 2)) for sx, sy in TICKS]
    GENRE = genre
    HALO_DIVISEUR = halo_div
    TEINTE = tuple(int(c + (255 - c) * 0.3) for c in ACCENT)        # icônes de la barre d'outils : couleur de la musique
    COL_OR = ACCENT
    BIBLIO_SEL.fill((0, 0, 0, 0))
    pygame.draw.rect(BIBLIO_SEL, (*ACCENT, 42), (0, 0, PAN_W - 60, HAUTEUR_LIGNE - 6), border_radius=6)
    CHIP_SEL.fill((0, 0, 0, 0))
    pygame.draw.rect(CHIP_SEL, (*ACCENT, 60), (0, 0, CH_W, 30), border_radius=8)


def appliquer_connu(e):
    appliquer_couleurs(e["couleurs"], e["positions"], e["accent_clair"], e["rotation"], e["saturation"],
                       e["halo_div"], e["genre"])


def appliquer_pochette(couleurs):
    rotation, saturation, clair = theme_auto(couleurs[-1][1])
    appliquer_couleurs(couleurs, None, clair, rotation, saturation, 1, "")


def appliquer_attente():
    appliquer_couleurs([["haut", (28, 29, 34)], ["milieu", (52, 54, 62)], ["bas", (88, 90, 100)], ["lueur", (120, 124, 140)]],
                       None, (210, 214, 225), 184, 0.25, 1, "")


CONNU = False                    # le titre en cours fait-il partie de mes albums ?


# ---------- BPM depuis GetSongBPM (pour les titres dont on n'a pas le BPM) ----------
# 1. Créer une clé gratuite sur https://getsongbpm.com/api   2. La coller ci-dessous (ou dans un fichier getsongbpm_key.txt à côté du programme)
# Condition de GetSongBPM : un lien vers https://getsongbpm.com doit figurer sur votre site / fiche produit quand vous diffusez le projet.
GETSONGBPM_KEY = ""
if not GETSONGBPM_KEY:
    try:
        with open(os.path.join(os.path.dirname(os.path.abspath(__file__)), "getsongbpm_key.txt"), encoding="utf-8") as _f:
            GETSONGBPM_KEY = _f.read().strip()
    except OSError:
        pass
BPM_WEB = {}                 # (artiste, titre) -> BPM ; 0 = introuvable ; None = recherche en cours


def _chercher_bpm(artiste, titre):
    cle = (norm(artiste), norm(titre))
    valeur = 0
    try:
        premier = re.split(r"[,&;]", artiste)[0].strip()
        propre = re.sub(r"\s*[\(\[].*?[\)\]]", "", titre)                   # sans "(feat. ...)", "(Remastered)"
        propre = re.split(r"\s+[-–]\s+", propre)[0].strip() or titre            # sans " - 2014 Remaster"
        url = "https://api.getsongbpm.com/search/?" + urllib.parse.urlencode(
            {"api_key": GETSONGBPM_KEY, "type": "both", "lookup": "song:%s artist:%s" % (propre, premier)}, safe=":")
        req = urllib.request.Request(url, headers={"User-Agent": "PlatineVinyle/1.0 (prototype personnel)", "X-API-KEY": GETSONGBPM_KEY})
        with urllib.request.urlopen(req, timeout=8) as r:
            d = json.loads(r.read().decode("utf-8"))
        res = d.get("search")
        for it in (res if isinstance(res, list) else []):
            art = it.get("artist")
            nom = art.get("name", "") if isinstance(art, dict) else (art[0].get("name", "") if isinstance(art, list) and art else "")
            if meme_artiste(premier, nom) and it.get("tempo"):
                valeur = int(round(float(it["tempo"])))
                break
    except urllib.error.HTTPError as e:
        print("GetSongBPM : erreur %d (%s)" % (e.code, {401: "clé refusée", 403: "clé refusée", 429: "trop de requêtes"}.get(e.code, "voir le site")))
    except Exception as e:
        print("GetSongBPM : échec :", repr(e))
    BPM_WEB[cle] = valeur if 40 <= valeur <= 240 else 0
    print("BPM pour", artiste, "-", titre, "->", BPM_WEB[cle] or "(introuvable)")


def lancer_bpm(artiste, titre):
    cle = (norm(artiste), norm(titre))
    if GETSONGBPM_KEY and cle not in BPM_WEB:
        BPM_WEB[cle] = None
        threading.Thread(target=_chercher_bpm, args=(artiste, titre), daemon=True).start()


def maj_bpm():
    """Titre sans BPM : on le demande à GetSongBPM, puis on l'applique (affichage, vitesse du pitch)."""
    if not GETSONGBPM_KEY:
        return
    p = PISTES[0]
    if p["bpm"] or not p["artiste"] or p["titre"] == "En attente de musique":
        return
    cle = (norm(p["artiste"]), norm(p["titre"]))
    if cle not in BPM_WEB:
        lancer_bpm(p["artiste"], p["titre"])
    elif BPM_WEB[cle]:
        p["bpm"] = BPM_WEB[cle]
        p["bpm_web"] = True                       # BPM venu d'internet : le halo reste calé sur les vrais coups de grosse caisse
        reconstruire_textes()


def maj_genre():
    """Affiche le genre trouvé sur internet pour un album inconnu."""
    global GENRE
    p = PISTES[0]
    g = GENRES_WEB.get((norm(p["artiste"]), norm(p["album"])))
    if g and g != GENRE:
        GENRE = g
        _son_cache.clear()


def reconstruire_textes():
    global textes
    textes = construire_textes(PISTES[0], 1)


def angle_souris(pos):
    return math.degrees(math.atan2(pos[0] - CX, -(pos[1] - CY))) % 360


def dans_anneau(pos):
    return R + 16 <= math.hypot(pos[0] - CX, pos[1] - CY) <= R + 64


def gerer_scrub(e):
    """Glisser sur les graduations : le disque suit la main comme un vrai vinyle, on relâche pour aller au point choisi."""
    global scrub, scrub_a, scrub_frac, angle, temps_piste, cle_temps, t_seek, curseur_main
    if e.type == pygame.MOUSEBUTTONDOWN and e.button == 1 and dans_anneau(e.pos) and lecteur.etat["actif"]:
        scrub = True
        scrub_a = angle_souris(e.pos)
        scrub_frac = scrub_a / 360.0
        temps_piste = scrub_frac * PISTES[0]["duree"]
        cle_temps = None
        return True
    if e.type == pygame.MOUSEMOTION:
        if scrub:
            a = angle_souris(e.pos)
            d = (a - scrub_a + 180) % 360 - 180                 # écart signé, sans saut quand on passe par le haut
            scrub_a = a
            angle = (angle + d) % 360                           # le disque tourne avec la main
            scrub_frac = min(1.0, max(0.0, scrub_frac + d / 360.0))
            temps_piste = scrub_frac * PISTES[0]["duree"]
            cle_temps = None
            return True
        main = dans_anneau(e.pos) and lecteur.etat["actif"]
        if main != curseur_main:
            curseur_main = main
            try:
                pygame.mouse.set_cursor(pygame.SYSTEM_CURSOR_HAND if main else pygame.SYSTEM_CURSOR_ARROW)
            except Exception:
                pass
    if e.type == pygame.MOUSEBUTTONUP and e.button == 1 and scrub:
        scrub = False
        lecteur.aller_a(temps_piste)
        t_seek = pygame.time.get_ticks() / 1000
        return True
    return False


def appliquer_media(etat):
    """Nouveau titre détecté sur le PC : on met à jour le texte, les couleurs, le BPM."""
    global CONNU, SOURCE, beats, t_change, temps_piste, cle_temps, pos_prec
    p = PISTES[0]
    if not etat["actif"]:
        CONNU = False
        SOURCE = ""
        p.update(titre="En attente de musique", artiste="Lance Spotify, Deezer, YouTube, Apple Music...", album="", annee="",
                 bpm=None, duree=DUREE_DEFAUT)
        appliquer_attente()
    else:
        titre, artiste, album = nettoyer(etat["titre"], etat["artiste"], etat["album"], etat["appli"])
        connu, bpm = chercher_connu(titre, artiste, album)
        CONNU = connu is not None
        SOURCE = nom_source(etat["appli"])
        p.update(titre=titre or "Titre inconnu", artiste=artiste, album=album, annee=connu["annee"] if connu else "",
                 bpm=bpm, duree=etat["duree"] if etat["duree"] > 1 else DUREE_DEFAUT)
        entree = dict(titre=p["titre"], artiste=artiste, album=album, annee=p["annee"], bpm=bpm, duree=p["duree"],
                      heure=time.strftime("%H:%M"))
        if not HISTO or (HISTO[0]["titre"], HISTO[0]["artiste"]) != (entree["titre"], entree["artiste"]):
            HISTO.insert(0, entree)
            del HISTO[300:]
        lancer_genre(artiste, album) if not connu else None     # le genre part tout de suite (réseau, dans un fil)
        if connu:
            appliquer_connu(connu)
        else:
            coul = couleurs_depuis_octets(etat["miniature"]) if etat["miniature"] else None
            if coul:
                global cle_pochette
                appliquer_pochette(coul)         # les couleurs de la pochette tout de suite, sans passer par le gris
                cle_pochette = (cle_live, hash(etat["miniature"]))
            else:
                appliquer_attente()              # pas encore de pochette : couleurs neutres, elles suivront
        lancer_spotify(p["titre"], artiste, album)         # liste exacte de l'album / la playlist (si Spotify est relié)
        lancer_pistes(artiste, album, p["titre"])   # la liste des titres de l'album aussi (TAB)
        lancer_cover(artiste, album, p["titre"])   # la pochette HD (Deezer puis iTunes)
        lancer_paroles(artiste, p["titre"], album, p["duree"])   # les paroles synchronisées (LRCLIB)
    reconstruire_textes()
    beats = 0.0
    temps_piste = 0.0
    cle_temps = None
    pos_prec = None
    vider_tas()
    t_change = pygame.time.get_ticks() / 1000

# =====================================================================
#  Boucle principale
# =====================================================================
VITESSE_NOMINALE = RPM * 6       # degrés par seconde (1 tour/min = 6 °/s)
index = 0
en_lecture = True
vitesse = VITESSE_NOMINALE       # monte et descend progressivement (inertie)
angle = 0.0
beats = 0.0                      # nombre de temps écoulés depuis le début de la piste
pulse_halo_aff = 0.0              # battement propre au halo
pulse_aff = 0.0                  # intensité affichée du battement (retombe à zéro à la pause)
tete_libre = 0.0                 # tête lumineuse des pistes sans BPM
lum_x, lum_y = 0.0, 0.0          # position lissée de la lumière
par_x, par_y = 0.0, 0.0          # décalage lissé du fond (parallaxe)
temps_piste = 0.0                # secondes écoulées dans le titre en cours
cle_temps = None                 # seconde affichée (pour ne refaire le texte qu'une fois par seconde)
texte_temps = None

textes = construire_textes(PISTES[index], index + 1)
t_change = pygame.time.get_ticks() / 1000
t_aide = t_change
AIDE_VISIBLE = False                # l'aide des touches est cachée ; la touche M l'affiche / la cache


def changer_piste(delta):
    global index, beats, t_change, textes, temps_piste, cle_temps
    index = (index + delta) % len(PISTES)
    beats = 0.0
    temps_piste = 0.0
    cle_temps = None
    vider_tas()                                   # nouveau titre : les tas de neige / feuilles disparaissent
    t_change = pygame.time.get_ticks() / 1000
    textes = construire_textes(PISTES[index], index + 1)

lecteur = LecteurPC()
if not lecteur.demarrer():
    print(lecteur.erreur)
    PISTES[0].update(titre="Bibliothèque Windows manquante", artiste="Voir le terminal : pip install winrt-...")
    textes = construire_textes(PISTES[0], 1)
scrub = False                     # vrai pendant qu'on glisse sur les graduations
t_derniere_lecture = -99.0         # dernier instant où Windows a annoncé « lecture »
scrub_a = 0.0
scrub_frac = 0.0
t_seek = -10.0
curseur_main = False
cle_live = "?"                    # clé du titre en cours (change = nouveau titre)
cle_cover_vue = None               # pochette déjà posée sur le disque
cle_pochette = None               # titre pour lequel les couleurs de pochette ont déjà été appliquées
pos_prec = None
erreur_vue = None
appliquer_attente()
clock = pygame.time.Clock()
running = True
while running:
    dt = clock.tick(60) / 1000
    now = pygame.time.get_ticks() / 1000

    for e in pygame.event.get():
        if e.type == pygame.QUIT:
            running = False
        if BIBLIO and e.type in (pygame.MOUSEBUTTONDOWN, pygame.MOUSEMOTION, pygame.MOUSEWHEEL):      # souris dans la liste
            _f = BIB_GEO["filtre"]
            if e.type == pygame.MOUSEWHEEL and _f:
                _p = _f.index(biblio_sel) if biblio_sel in _f else 0
                biblio_sel = _f[max(0, min(len(_f) - 1, _p - e.y))]
            elif e.type in (pygame.MOUSEBUTTONDOWN, pygame.MOUSEMOTION):
                _mx, _my = e.pos
                _r = (_my - BIB_GEO["y0"]) // HAUTEUR_LIGNE
                _sur = (PAN_X + 30 <= _mx <= PAN_X + PAN_W - 30 and BIB_GEO["y0"] <= _my and 0 <= _r < LIGNES_VISIBLES
                        and BIB_GEO["debut"] + _r < len(_f))
                if _sur:
                    _i = _f[BIB_GEO["debut"] + _r]
                    biblio_sel = _i                                  # la ligne survolée est sélectionnée
                    if e.type == pygame.MOUSEBUTTONDOWN and e.button == 1 and choisir_titre(_i):
                        BIBLIO = False
                elif (e.type == pygame.MOUSEBUTTONDOWN and e.button == 1
                      and not (PAN_X <= _mx <= PAN_X + PAN_W and PAN_Y <= _my <= PAN_Y + PAN_H)):
                    BIBLIO = False                                   # clic en dehors du panneau : on ferme
            continue
        if (not EQ_OUVERT and not BIBLIO and POSITION_TEXTE == "centre" and e.type == pygame.MOUSEBUTTONDOWN
                and e.button == 1 and transport_sous(e.pos)):
            action_transport(transport_sous(e.pos))                  # boutons lecture/pause, stop, précédent, suivant
            continue
        if not EQ_OUVERT and not BIBLIO and gerer_scrub(e):
            continue
        if EQ_OUVERT and e.type in (pygame.MOUSEBUTTONDOWN, pygame.MOUSEMOTION, pygame.MOUSEBUTTONUP):
            eq_souris(e)
            continue
        if not BIBLIO and not EQ_OUVERT and e.type in (pygame.MOUSEBUTTONDOWN, pygame.MOUSEMOTION,
                                                          pygame.MOUSEBUTTONUP, pygame.MOUSEWHEEL):
            barre_souris(e)
        if e.type == pygame.KEYDOWN:
            t_aide = now
            if BIBLIO:                                    # le panneau capte le clavier (recherche)
                filtre = pistes_filtrees()
                if e.key == pygame.K_ESCAPE:
                    if biblio_requete:
                        biblio_requete = ""
                    else:
                        BIBLIO = False
                elif e.key == pygame.K_TAB:
                    BIBLIO = False
                elif e.key in (pygame.K_UP, pygame.K_DOWN) and filtre:
                    pos = filtre.index(biblio_sel) if biblio_sel in filtre else 0
                    biblio_sel = filtre[(pos + (1 if e.key == pygame.K_DOWN else -1)) % len(filtre)]
                elif e.key in (pygame.K_RETURN, pygame.K_KP_ENTER) and biblio_sel in filtre:
                    if choisir_titre(biblio_sel):
                        BIBLIO = False
                elif e.key == pygame.K_BACKSPACE:
                    biblio_requete = biblio_requete[:-1]
                elif e.unicode and e.unicode.isprintable() and len(biblio_requete) < 24:
                    biblio_requete += e.unicode
                filtre = pistes_filtrees()
                if filtre and biblio_sel not in filtre:
                    biblio_sel = filtre[0]
                continue
            if EQ_OUVERT:                                 # l'égaliseur capte le clavier
                if e.key in (pygame.K_ESCAPE, pygame.K_q):
                    EQ_OUVERT = False
                elif e.key == pygame.K_LEFT:
                    eq_bande = (eq_bande - 1) % len(EQ_BANDES)
                elif e.key == pygame.K_RIGHT:
                    eq_bande = (eq_bande + 1) % len(EQ_BANDES)
                elif e.key in (pygame.K_UP, pygame.K_DOWN):
                    eq_regler(eq_bande, eq_gains[eq_bande] + (0.5 if e.key == pygame.K_UP else -0.5))
                elif e.key == pygame.K_TAB:
                    pas = -1 if e.mod & pygame.KMOD_SHIFT else 1
                    eq_choisir(((eq_preset if eq_preset is not None else 0) + pas) % len(EQ_PRESETS))
                continue
            if e.key == pygame.K_TAB:                     # ouvrir la bibliothèque
                BIBLIO, biblio_requete = True, ""
                _l, _a = liste_panneau()
                biblio_sel = max(0, indice_courant(_l, _a))
            elif e.key == pygame.K_q:                     # ouvrir l'égaliseur
                EQ_OUVERT = True
            elif e.key == pygame.K_ESCAPE:
                if outil_actif:
                    outil_actif = None                # Échap ferme d'abord la carte de réglage
                elif EFFETS_OUVERT:
                    EFFETS_OUVERT = False             # puis le menu des effets
                else:
                    running = False
            elif e.key in (pygame.K_UP, pygame.K_DOWN):   # ↑ ↓ : volume
                regler_outil("volume", VOLUME + (5 if e.key == pygame.K_UP else -5))
                outil_actif, outil_epingle, t_outil = "volume", False, now
            elif e.key == pygame.K_SPACE:
                lecteur.lecture_pause()                   # pause / lecture du service en cours (Spotify, navigateur...)
            elif e.key == pygame.K_RIGHT:
                lecteur.suivant()
            elif e.key == pygame.K_LEFT:
                lecteur.precedent()
            elif e.key == pygame.K_v:
                VISUALISEUR = not VISUALISEUR
            elif e.key == pygame.K_o:
                ONDES = not ONDES
            elif e.key == pygame.K_p:                 # P : paroles (remplacent la pochette et les ondes)
                basculer_paroles()
            elif e.key in (pygame.K_PAGEUP, pygame.K_PAGEDOWN):                 # réglage fin du décalage des paroles
                _v = regler_decalage(0.2 if e.key == pygame.K_PAGEUP else -0.2)
                MSG_ALEA.update(texte="Paroles de ce titre : %+.1f s (PageUp : plus tôt, PageDown : plus tard)" % _v, t=time.time())
            elif e.key == pygame.K_j:                 # J : anneau de progression + temps écoulé
                ANNEAU_PROGRESSION = not ANNEAU_PROGRESSION
            elif e.key == pygame.K_g:
                GALAXIE = not GALAXIE
            elif e.key == pygame.K_r:
                PLUIE = not PLUIE
            elif e.key == pygame.K_n:
                NEIGE = not NEIGE
            elif e.key == pygame.K_a:                     # A : vrai son du PC / barres simulées
                ANALYSE_ACTIF = not ANALYSE_ACTIF
            elif e.key == pygame.K_i:                     # I : pochette immobile / qui tourne avec le disque
                POCHETTE_FIXE = not POCHETTE_FIXE
                maj_disque_aff()
            elif e.key == pygame.K_c:                     # C : pochette sur le disque (sans / en fondu / bien visible)
                POCHETTE_MODE = (POCHETTE_MODE + 1) % 3
                maj_disque_aff()
                _k = (norm(PISTES[0]["artiste"]), norm(PISTES[0]["album"]))
                print("Touche C : mode", POCHETTE_MODE, "| pochette HD reçue :", bool(COVERS.get(_k)), "| sur le disque :", POCHETTE_CARRE is not None,
                      "| essais :", COVER_ESSAIS.get(_k, 0), "| clé :", _k)
            elif e.key in (pygame.K_7, pygame.K_KP7) or e.unicode == "7" or getattr(e, "scancode", None) == 36:   # 7 : grain de film (la touche physique 7, même sans Maj sur un clavier AZERTY)
                GRAIN = not GRAIN
            elif e.key == pygame.K_d:                 # D : décors (New York, Los Angeles, montagnes, Grand Canyon, aucun)
                DECOR = (DECOR + (-1 if e.mod & pygame.KMOD_SHIFT else 1)) % len(DECOR_NOMS)      # Maj + D : le décor précédent
                MSG_ALEA.update(texte=("Décor : " + DECOR_NOMS[DECOR]) if DECOR else "Décor : aucun", t=time.time())
                if DECOR and not (cv2 is not None and _chemins_video(DECOR)) and photo_surface(DECOR) is None and PHOTO_ETAT.get(DECOR) == "erreur" and not fournisseur_photos():
                    MSG_ALEA.update(texte="%s : posez vos vidéos dans decors/%s/" % (DECOR_NOMS[DECOR], DECOR_FICHIERS[DECOR]), t=time.time())
            elif e.key == pygame.K_k:                 # K : une autre photo pour le décor en cours
                photo_suivante()
            elif e.key == pygame.K_s:                 # S : coucher de soleil
                SUNSET = not SUNSET
                SUNSET_T0[0] = pygame.time.get_ticks() / 1000
            elif e.key == pygame.K_l:                 # L : feuilles d'automne
                FEUILLES = not FEUILLES
            elif e.key == pygame.K_f:                 # F : feux d'artifice
                FEUX = not FEUX
                FEUX_CYCLE[0] = None
                FEUX_IDX[0] = 0
                ETOILES_FIL.clear()
                if not FEUX:
                    FUSEES.clear()
                    ETINCELLES.clear()
            elif e.key == pygame.K_e:
                ORAGE = not ORAGE
                if ORAGE:
                    PLUIE = True                      # pas d'orage sans pluie
                    eclair["prochain"] = None          # le scénario repart du début
            elif e.key == pygame.K_w:
                VENT = (VENT + 1) % 3             # coupé -> vent + fine pluie -> vent seul -> coupé
            elif e.key == pygame.K_x:                 # reset : coupe toutes les précipitations et la météo
                PLUIE = NEIGE = ORAGE = BROUILLARD = FEUILLES = FEUX = SUNSET = False
                DECOR = 0
                FEUX_CYCLE[0] = None
                FEUX_IDX[0] = 0
                ETOILES_FIL.clear()
                FUSEES.clear()
                ETINCELLES.clear()
                VENT = 0
                ECLABOUSSURES.clear()
                eclair["actifs"].clear()
                eclair["prochain"] = None
            elif e.key == pygame.K_h:                 # H : halo statique (fixe) ou qui pulse
                HALO_STATIQUE = not HALO_STATIQUE
            elif e.key == pygame.K_m:                 # M : afficher / cacher le menu d'aide des touches
                AIDE_VISIBLE = not AIDE_VISIBLE
            elif e.key == pygame.K_t:
                POSITION_TEXTE = "centre" if POSITION_TEXTE == "dessous" else "dessous"

    # ----- Mode live : le disque suit ce que joue le PC -----
    etat = lecteur.etat
    if etat.get("aleatoire") is not None and time.time() - T_ALEA[0] > 2.0:
        ALEATOIRE = etat["aleatoire"]                 # l'état réel du mode aléatoire dans l'application
    cle = (etat["titre"], etat["artiste"], etat["album"], etat["appli"]) if etat["actif"] else None
    if cle != cle_live:
        cle_live = cle
        appliquer_media(etat)
    src_cover = None
    if etat["actif"]:
        hd = COVERS.get((norm(PISTES[0]["artiste"]), norm(PISTES[0]["album"])))
        if hd:
            src_cover = hd                                # pochette nette, sans logo
        elif SOURCE != "SPOTIFY" and etat["miniature"]:
            src_cover = etat["miniature"]                 # autres sources : la miniature de Windows
    if src_cover:
        cle_cover = (cle_live, hash(src_cover))
        if cle_cover != cle_cover_vue:
            cle_cover_vue = cle_cover
            charger_pochette(src_cover)
    elif cle_cover_vue is not None:
        cle_cover_vue = None
        effacer_pochette()
    if etat["actif"]:
        if not CONNU and etat["miniature"] and cle_pochette != (cle_live, hash(etat["miniature"])):   # couleurs tirées de la pochette
            cle_pochette = (cle_live, hash(etat["miniature"]))
            coul = couleurs_depuis_octets(etat["miniature"])
            if coul:
                appliquer_pochette(coul)
                reconstruire_textes()
        if not CONNU:
            maj_genre()
        maj_bpm()
        en_lecture = etat["etat"] == "lecture"
        if en_lecture:
            t_derniere_lecture = now
        elif etat["etat"] in ("changement", "ouvert", "arrêté") and now - t_derniere_lecture < 2.0:
            en_lecture = True                                   # état transitoire de Windows (changement de titre...) : le disque ne s'arrête pas
        if not scrub and now - t_seek > 1.5 and etat["position"] != pos_prec:                                 # Windows donne la position de temps en temps
            pos_prec = etat["position"]
            ecart = etat["position"] - temps_piste
            if abs(ecart) > 2.5:
                temps_piste = etat["position"]                  # gros écart (saut dans le titre) : on se cale tout de suite
            elif abs(ecart) > 0.25:
                temps_piste += ecart * 0.3                      # petit écart : on se recale en douceur, sans saccade
        if etat["duree"] > 1:
            PISTES[0]["duree"] = etat["duree"]
    else:
        en_lecture = now - t_derniere_lecture < 2.0 and etat["etat"] != "pause"   # session Windows absente un instant (entre deux titres)
    if scrub and not pygame.mouse.get_pressed()[0]:
        scrub = False                                           # bouton relâché hors de la fenêtre : on libère le disque
    if lecteur.erreur and lecteur.erreur != erreur_vue:
        erreur_vue = lecteur.erreur
        print(erreur_vue)
    index = 0

    piste = PISTES[index]
    PITCH_F = facteur_pitch(piste)
    bpm = piste["bpm"] * PITCH_F if piste["bpm"] else None

    # Progression du titre (avance seulement en lecture)
    duree = piste["duree"]
    if en_lecture and not scrub:
        temps_piste = min(duree, temps_piste + dt * PITCH_F)   # le pitch accélère / ralentit aussi le temps
        if AUTO_SUIVANT and temps_piste >= duree:
            changer_piste(1)
            piste = PISTES[index]
            PITCH_F = facteur_pitch(piste)
            bpm = piste["bpm"] * PITCH_F if piste["bpm"] else None
            duree = piste["duree"]
    progression = temps_piste / duree

    # Le disque accélère et ralentit progressivement, comme un vrai plateau
    cible = VITESSE_NOMINALE * PITCH_F if en_lecture and not scrub else 0   # le plateau suit le pitch
    vitesse += (cible - vitesse) * min(1, dt * 2.5)
    angle = (angle + vitesse * dt) % 360
    ratio = vitesse / VITESSE_NOMINALE

    # Temps musical : il s'arrête net à la pause (sans inertie), contrairement au disque
    metro = bool(bpm) and not (piste.get("bpm_web") and son_reel())       # métronome sur le BPM, sauf BPM venu d'internet + son réel
    if metro:
        if en_lecture:
            beats += dt * bpm / 60
        battement = beats % 1
        pulse = math.exp(-5 * battement)
        tete = (beats % 4) / 4 * 360                  # la tête fait le tour en 4 temps
    else:
        pulse = math.exp(-7 * (time.time() - ANALYSE.dernier_kick)) if (son_reel() and en_lecture) else 0.0   # titre sans BPM : on suit la vraie grosse caisse
        if en_lecture:
            tete_libre = (tete_libre + VITESSE_NOMINALE * dt) % 360
        tete = tete_libre

    # À la pause, le battement du disque s'éteint vite au lieu de rester figé
    if en_lecture:
        pulse_aff = pulse
    else:
        pulse_aff *= max(0.0, 1 - dt * 12)
    pulse = pulse_aff
    # Le halo a son propre battement : BPM / HALO_DIVISEUR (le reste de l'animation garde le vrai BPM)
    pulse_halo = math.exp(-5 * ((beats / HALO_DIVISEUR) % 1)) if metro else pulse
    if en_lecture:
        pulse_halo_aff = pulse_halo
    else:
        pulse_halo_aff *= max(0.0, 1 - dt * 12)
    force_halo = 120 + 110 * pulse_halo_aff if (metro or son_reel()) else 150     # le halo flashe sur ses temps
    if HALO_STATIQUE:
        force_halo = 150                                # halo fixe : ni flash au tempo, ni variation avec la pause
    flash_piste = max(0.0, 1 - (now - t_change) / 0.6) * 0.7   # éclair à chaque changement de piste

    # Lumière : suit la souris ; sans souris, elle dérive doucement
    if pygame.mouse.get_focused():
        mx, my = pygame.mouse.get_pos()
        vx, vy = (mx - CX) / (WIN / 2), (my - CY) / (WIN / 2)
    else:
        vx, vy = 0.45 * math.cos(now * 0.4), -0.35 + 0.15 * math.sin(now * 0.3)
    n = math.hypot(vx, vy)
    if n > 1:
        vx, vy = vx / n, vy / n
    lum_x += (vx * R * 0.55 - lum_x) * min(1, dt * 6)
    lum_y += (vy * R * 0.55 - lum_y) * min(1, dt * 6)
    par_x += (-vx * 14 - par_x) * min(1, dt * 4)
    par_y += (-vy * 14 - par_y) * min(1, dt * 4)
    angle_lumiere = math.degrees(math.atan2(lum_y, lum_x)) if (lum_x or lum_y) else -45

    # ----- Disque : image tournée + lumière + volume + masque rond -----
    tournee = pygame.transform.rotate(DISQUE_AFF, -angle)
    disque.fill((0, 0, 0, 255))
    disque.blit(tournee, tournee.get_rect(center=(R, R)))
    if POCHETTE_FIXE_SURF is not None:
        disque.blit(POCHETTE_FIXE_SURF, (0, 0))          # pochette immobile (touche I)
    if POCHETTE_MODE == 0 or POCHETTE_CARRE is None:      # avec une pochette : pas de voile de lumière par-dessus
        disque.blit(spot, (R + lum_x - SPOT // 2, R + lum_y - SPOT // 2),
                    special_flags=pygame.BLEND_RGB_ADD)
        dessiner_sheen(angle_lumiere)
        disque.blit(sheen, (0, 0), special_flags=pygame.BLEND_RGB_ADD)
    if DECOR:
        dessiner_decor(now)
    elif SUNSET:
        dessiner_sunset_disque(now)
    if not DECOR and VIDEO_EN_COURS["lecteur"] is not None:
        arreter_video()                       # décor coupé : la vidéo s'arrête (plus aucun calcul)
    disque.blit(couche, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)

    # ----- Dessin de la scène, du fond vers l'avant -----
    screen.blit(fond, (-20 + par_x, -20 + par_y))
    halo_actif = HALO_ORAGE if ORAGE else HALO_NEIGE if NEIGE else HALO_FEUILLES if FEUILLES else halo_decor(DECOR) if DECOR else HALO_SUNSET if SUNSET else halo
    halo_actif.set_alpha(int(min(255, force_halo * (1.0 if HALO_STATIQUE else 0.3 + 0.7 * ratio))))
    screen.blit(halo_actif, (par_x * 0.5, par_y * 0.5))
    screen.blit(ombre, (0, 0))
    screen.blit(cadre, (0, 0))
    echelle = 1 + INTENSITE_BOOM * pulse              # pulse vaut 1 sur le temps, puis retombe vers 0
    if echelle > 1.003:
        taille = int(DISC * echelle)
        gros = pygame.transform.smoothscale(disque, (taille, taille))
        screen.blit(gros, gros.get_rect(center=(CX, CY)))
    else:
        screen.blit(disque, (CX - R, CY - R))
    if GALAXIE:
        dessiner_galaxie(now, dt, ratio, pulse)
    if FEUX:
        dessiner_feux(now, dt, ratio, pulse, "lecture" if en_lecture else ("pause" if (etat["actif"] and etat["etat"] == "pause") else "fin"))
    elif FUSEES or ETINCELLES or ETOILES_FIL:
        FUSEES.clear()
        ETINCELLES.clear()
        ETOILES_FIL.clear()
    if NEIGE:
        dessiner_neige(now, dt, ratio, pulse)
    elif TAS_NEIGE["objets"]:
        vider_tas(TAS_NEIGE)                  # neige coupée : le tas disparaît
    if FEUILLES:
        dessiner_feuilles(now, dt, ratio, pulse)
    elif TAS_FEUILLES["objets"]:
        vider_tas(TAS_FEUILLES)               # feuilles coupées : le tas disparaît
    ONDE_ETAT[0], ONDE_ETAT[1] = now, (ratio * (0.45 + 0.55 * min(1.0, pulse + 0.35)) if ONDES else 0.0)
    if PLUIE:
        dessiner_pluie(dt, ratio * (max(0.6, min(1.6, bpm / 90)) if bpm else 1.0))   # la pluie suit le tempo : 90 BPM = vitesse de référence
    if ORAGE:
        dessiner_orage(now)
    if VENT:
        dessiner_vent(now, dt, ratio)
    if ONDES:
        dessiner_ondes(now, ratio * (0.45 + 0.55 * min(1.0, pulse + 0.35)))
    dessiner_ticks(tete, pulse, flash_piste, progression if ANNEAU_PROGRESSION else 0.0)

    # Axe métallique
    for rr, col in ((36, (24, 24, 28)), (33, (120, 124, 134)), (29, (58, 60, 68)),
                    (25, (176, 181, 192)), (20, (88, 92, 102)), (14, (30, 30, 34)),
                    (5, (205, 210, 220))):
        pygame.draw.circle(screen, col, (CX, CY), rr)
    pygame.draw.arc(screen, (255, 255, 255), pygame.Rect(CX - 30, CY - 30, 60, 60),
                    math.radians(100), math.radians(150), 2)

    if VISUALISEUR:
        dessiner_visualiseur(now, dt, pulse, en_lecture)
    if PLUIE or ECLABOUSSURES:
        dessiner_eclaboussures(dt)

    dessiner_oeil(now, pulse, ratio)                 # œil de HAL au centre du disque

    # ----- Textes (apparition en fondu avec léger glissement) -----
    def e_i(i):
        return ease(min(1.0, max(0.0, (now - t_change - 0.07 * i) / 0.5)))

    if POSITION_TEXTE == "dessous":
        poser(textes["titre"], WIN // 2, CY + R + 82, e_i(0))
        poser(textes["artiste"], WIN // 2, CY + R + 126, e_i(1))
        poser(textes["meta"], WIN // 2, CY + R + 166, e_i(2))
    else:
        if not paroles_visibles():                     # les paroles prennent la place du titre, de l'artiste et de l'album
            nl = len(textes["titre_c"])                    # la dernière ligne reste à sa place, les autres montent
            for k, ligne in enumerate(textes["titre_c"]):
                poser(ligne, CX, CY - 100 - (nl - 1 - k) * (ligne["h"] + 2), e_i(0), 10)
            poser(textes["artiste_c"], CX, CY - 70, e_i(1), 10)
            poser(textes["meta_c"], CX, CY + 64, e_i(2), 10)
            if textes["bpm_c"]:
                poser(textes["bpm_c"], CX, CY + 88, e_i(3), 10)
        dessiner_paroles(now, temps_piste)

    # Compteur et album en haut à gauche
    c, a = textes["compteur"], textes["album_label"]
    poser(c, 28 + c["w"] // 2, 24 + c["h"] // 2, 1.0, 0)
    y_bas = 56
    for lg in textes["album_lignes"]:
        poser(lg, 28 + lg["w"] // 2, y_bas + lg["h"] // 2, 1.0, 0)
        y_bas += lg["h"] + 2
    dec = max(0, y_bas - 56 - a["h"])                  # décalage des lignes suivantes si le titre a pris plusieurs lignes
    if ANNEAU_PROGRESSION:
        cle = int(temps_piste)
        if cle != cle_temps:
            cle_temps = cle
            d = int(duree)
            texte_temps = spaced(f"{cle // 60:02d}:{cle % 60:02d} / {d // 60:02d}:{d % 60:02d}",
                                 police(14), (170, 172, 180), 2)
        poser(texte_temps, 28 + texte_temps["w"] // 2, 84 + dec + texte_temps["h"] // 2, 1.0, 0)
    ts = texte_son()                                  # preset sonore actif, rappelé sous le temps
    poser(ts, 28 + ts["w"] // 2, 110 + dec + ts["h"] // 2, 1.0, 0)

    # Aide : visible après une touche, puis s'estompe
    alpha_aide = 255 if AIDE_VISIBLE else 0
    if alpha_aide > 0:
        poser(AIDE, WIN - 28 - AIDE["w"] // 2, 26 + AIDE["h"] // 2, alpha_aide / 255, 0)
        poser(AIDE2, WIN - 28 - AIDE2["w"] // 2, 48 + AIDE2["h"] // 2, alpha_aide / 255, 0)

    if POSITION_TEXTE == "centre":                   # en mode « dessous », le texte occupe cette zone : barre masquée
        dessiner_barre(now)
        dessiner_transport(now)
    if BIBLIO:
        dessiner_biblio(now)
    if EQ_OUVERT:
        dessiner_eq(now)

    if GRAIN:                                        # grain de pellicule par-dessus toute l'image
        if grain_images is None:
            grain_images = fabriquer_grain()
        screen.blit(grain_images[int(now * GRAIN_FPS + _rp.random()) % len(grain_images)], (0, 0))
    pygame.display.flip()

pygame.quit()
