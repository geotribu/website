---
title: "Utiliser un LLM local avec QGIS sans sortir ses géodonnées du poste"
authors:
    - Roman
categories:
    - article
comments: true
date: 2027-01-15
description: "Connecter un LLM local (Ollama) à QGIS pour scripts PyQGIS, expressions et structuration d'attributs tout en gardant les géodonnées hors ligne."
icon: fontawesome/solid/microchip
image:
license: default
robots: index, follow
tags:
    - IA
    - LLM
    - Ollama
    - OpenSource
    - PyQGIS
    - QGIS
    - SIG
---

# Utiliser un LLM local avec QGIS sans sortir ses géodonnées du poste

:calendar: Date de publication initiale : {{ page.meta.date | date_localized }}

> Travailler avec des couches cadastrales, des réseaux sensibles ou des relevés terrain soumis à confidentialité exclut souvent l'envoi de schémas ou d'extraits d'attributs vers une API de modèle de langage hébergée dans le cloud. Un LLM exécuté localement avec Ollama permet d'assister l'écriture de scripts PyQGIS, d'expressions QGIS ou de normalisation attributaire tout en gardant les données sur la machine.

Dans un quotidien SIG, les tâches où un modèle de langage fait vraiment gagner du temps sont rarement spectaculaires : déboguer une expression `aggregate()` récalcitrante, écrire un petit script PyQGIS pour nettoyer trente couches GeoPackage, traduire une demande métier en requête PostGIS/Spatialite ou structurer des notes terrain hétérogènes dans une table attributaire propre.

Le frein est connu : dès que les données concernent un client, une collectivité ou une infrastructure sensible, copier-coller des noms de champs, des adresses ou des extraits de table dans un service cloud pose un problème de confidentialité évident. Voici le flux de travail pragmatique que j'utilise en local avec **Ollama** et **QGIS**, du simple appel HTTP sans plugin jusqu'aux passerelles dédiées.

!!! info "Transparence sur l'usage d'outils d'IA"
    Conformément à la charte éditoriale de Geotribu : des outils d'IA ont été utilisés uniquement comme aide à la relecture et à la mise en forme en français. Le flux de travail, les commandes, les extraits de code et les vérifications présentés ci-dessous proviennent de ma pratique directe.

## Ce qu'il faut (et ne faut pas) donner à un LLM local

Un modèle de langage n'est pas un moteur géométrique : lui envoyer des milliers de sommets WKT ou un GeoJSON complet sature inutilement sa fenêtre de contexte et produit des approximations.

En pratique, je limite le contexte envoyé au modèle à trois éléments :

- la structure de la couche (noms et types de champs, SCR/EPSG, type de géométrie) ;
- 2 ou 3 lignes d'exemple anonymisées si le format des valeurs est particulier (dates, codes INSEE, libellés abrégés) ;
- le résultat attendu exact (expression QGIS, script PyQGIS ou schéma JSON).

Le calcul spatial reste intégralement exécuté par QGIS, GDAL ou PostGIS. Le LLM sert uniquement d'assistant pour générer le code ou normaliser du texte avant import.

## Option 1 : appeler Ollama directement depuis la console Python de QGIS (zéro plugin)

Avant d'installer une extension supplémentaire, le moyen le plus simple et le plus contrôlable consiste à interroger l'API locale d'Ollama (`http://127.0.0.1:11434`) avec la bibliothèque standard Python déjà présente dans QGIS (`urllib.request` et `json`). Aucun paquet externe n'est requis.

Voici un exemple minimal à exécuter dans la console Python de QGIS pour inspecter le schéma de la couche active et demander une expression QGIS ou un brouillon PyQGIS sans transmettre les données elles-mêmes :

```python
import json
import urllib.request
from qgis.utils import iface

layer = iface.activeLayer()
fields = [(f.name(), f.typeName()) for f in layer.fields()]
crs = layer.crs().authid()

prompt = (
    f"Couche QGIS en {crs}, géométrie {layer.geometryType()}. "
    f"Champs : {fields}. "
    "Écris une expression QGIS qui retourne la surface en hectares arrondie à 2 décimales "
    "uniquement si le premier champ texte n'est pas nul. Réponds uniquement avec l'expression."
)

payload = json.dumps({
    "model": "qwen2.5-coder:7b",
    "messages": [{"role": "user", "content": prompt}],
    "stream": False,
}).encode("utf-8")

req = urllib.request.Request(
    "http://127.0.0.1:11434/api/chat",
    data=payload,
    headers={"Content-Type": "application/json"},
)

with urllib.request.urlopen(req, timeout=60) as resp:
    data = json.loads(resp.read().decode("utf-8"))
    print(data["message"]["content"])
```

L'intérêt de cette approche est double : on maîtrise exactement ce qui part vers le modèle (ici uniquement les noms de champs et le code EPSG) et on reste maître de l'exécution, puisque le code généré est affiché avant d'être appliqué.

## Normaliser des notes terrain en JSON strict avant import

Un autre cas d'usage concret en géomatique concerne les fiches terrain ou comptes rendus en texte libre qu'il faut convertir en table attributaire propre (par exemple : identifiant de parcelle, type d'anomalie, priorité, remarque) avant une jointure dans QGIS.

Plutôt que de nettoyer des réponses en texte libre à coup d'expressions régulières, l'API d'Ollama accepte un paramètre `format` contenant un JSON Schema qui contraint la sortie du modèle à un objet JSON valide respectant les champs attendus. J'ai détaillé les points de vigilance de ce mode (types de champs, valeurs manquantes, validation) dans [ce guide sur les sorties JSON Schema avec Ollama](https://aimodelstart.com/fr/guides/ollama-json-schema/).

Une fois le JSON validé côté Python, l'écriture vers un CSV ou directement dans une couche mémoire `QgsVectorLayer` devient déterministe, sans risque de casser la table attributaire sur un champ inattendu.

## Option 2 : les passerelles QGIS + Ollama existantes

Si vous souhaitez une intégration plus poussée dans l'interface de QGIS, deux projets vérifiables permettent déjà de relier QGIS à Ollama en local :

- **[AI Copilot](https://plugins.qgis.org/plugins/qgis_ai_copilot/)** (dépôt officiel des plugins QGIS) : assistant qui traduit des demandes en langage naturel en code PyQGIS (algorithmes Processing, symbologie, mises en page, exports). Il prend en charge plusieurs fournisseurs cloud mais aussi **Ollama** installé localement, et permet de choisir explicitement quelles couches sont visibles par le modèle, avec prévisualisation et confirmation.
- **[QGIS2OllamaMCP](https://github.com/anitagraser/QGIS2OllamaMCP)** (initié par Anita Graser) : relie QGIS (testé avec QGIS 3.38) à un modèle hébergé sur Ollama via le *Model Context Protocol* (MCP). L'architecture repose sur un petit plugin QGIS ouvrant un serveur socket local et un serveur MCP Python (`fastmcp`, `ollama`) capable de piloter la création de projet, le chargement de couches ou l'exécution de code.

Dans les deux cas, je recommande de tester d'abord sur un projet de copie : un modèle local de 7B ou 8B peut produire un appel PyQGIS obsolète ou confondre un nom de paramètre Processing.

## Quatre vérifications locales avant de traiter des données sensibles

Avant de considérer qu'un poste SIG avec Ollama fonctionne réellement hors ligne et en sécurité, je vérifie systématiquement quatre points :

1. **Modèles présents sur disque** : `ollama list` doit afficher le modèle visé avant toute coupure réseau.
2. **Exécution effective et charge mémoire** : `ollama ps` indique si le modèle tourne sur GPU ou bascule en CPU (`PROCESSOR`). Sur un poste bureautique de 16 Go de RAM qui fait déjà tourner QGIS avec plusieurs couches raster, un modèle quantifié 7B reste confortable alors qu'un modèle plus gros provoque vite du swap.
3. **Écoute strictement locale** : vérifier que le port `11434` n'écoute que sur `127.0.0.1` et non sur `0.0.0.0` (sinon l'API est exposée sans authentification sur le réseau local) :

```bash
# Linux
ss -tlnp | grep 11434
# macOS
lsof -i :11434
```

1. **Test réel réseau coupé** : désactiver le Wi-Fi ou débrancher le câble Ethernet, puis lancer une requête depuis la console Python de QGIS. Si le script répond sans erreur, aucune dépendance externe n'est cachée dans la chaîne.

## En résumé

Un LLM local ne remplace ni la maîtrise de QGIS ni la rigueur d'un contrôle qualité topologique. En revanche, combiné à une discipline simple — n'envoyer que le schéma ou du texte à normaliser, contraindre les sorties en JSON quand on prépare des attributs, et vérifier l'isolation réseau —, il apporte une aide quotidienne concrète sur des projets où le cloud n'est tout simplement pas envisageable.

----

<!-- geotribu:authors-block -->

{% include "licenses/default.md" %}
