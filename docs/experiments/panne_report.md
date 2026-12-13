# Rapport expérimental — Scénario de panne et tolérance aux fautes

Date : `2026-12-09T22:22:24.6002232Z`

## Synthèse des résultats

| Phase du scénario | Résultat observé | Statut |
|---|---|---|
| Coupure d'un microservice (`agri_alert_service`) | API Gateway renvoie `HTTP 502` sans bloquer | ✅ OK |
| Continuité des autres services pendant la panne | Ingestion=3/3, Analysis=3/3, Monitoring=online | ✅ OK |
| Temps de reprise de `alert-service` | 3.23 s | ✅ OK |
| Récupération des alertes manquées (session MQTT persistante) | 9 / 9 alertes créées après redémarrage | ✅ OK |
| Test d'idempotence (double livraison même `event_id`) | 10 / 10 alertes (zéro doublon) | ✅ OK |

## Journal détaillé d'exécution

```text
[22:22:05] === ETAPE 1 : Etat nominal initial ===
[22:22:06] Alert Service (via Gateway) : status=ok
[22:22:06] Equipement de test cree : CHECK_PANNE_20261209222205
[22:22:06] === ETAPE 2 : Injection de panne (arret de agri_alert_service) ===
[22:22:08] Conteneur agri_alert_service arrete.
[22:22:08] === ETAPE 3 : Verification du comportement en mode degrade ===
[22:22:09] Appel GET /api/v1/alerts pendant la panne -> HTTP 502 | 
[22:22:14] 3 mesures critiques publiees sur MQTT pendant la panne.
[22:22:16] Continuite pendant la panne : Ingestion=3/3 | Analysis=3/3 | Monitoring=online
[22:22:16] === ETAPE 4 : Reprise du service et rattrapage MQTT ===
[22:22:19] Alert Service redemarre et sain en 3.23 s (healthy=True).
[22:22:20] Alertes recuperees automatiquement apres reprise : 9 / 9
[22:22:24] Apres 2 livraisons du meme event_id : total alertes = 10 (attendu 10 = 9 + 1 sans doublon)
```
