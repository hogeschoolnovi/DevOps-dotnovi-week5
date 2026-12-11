# Technische hulp A – Een private ACR-image gebruiken in Azure Container Apps

> **Bij Praktijk A, opdracht A.4** in [LES5.md](./LES5.md). Gebruik dit document als je hulp nodig hebt bij de private image, de managed identity of de image pull. De opdracht gebruikt een ACR met **RBAC Registry Permissions (zonder ABAC)**.

## Wat ga je hier doen?

Je image `dotnovi:v1` staat in je eigen private Azure Container Registry (ACR). Azure Container Apps moet deze image kunnen ophalen, maar de ACR-adminaccount blijft uitgeschakeld. Je configureert daarom een **system-assigned managed identity** en laat die identity de image lezen met `AcrPull`-rechten.

Dit is **niet** de identiteit `id-github-dotnovi`: die gebruikt GitHub Actions om images te publiceren (`AcrPush`). Een aparte user-assigned pull-identity aanmaken is voor deze oefening niet nodig.

## 1. Maak eerst de Container App aan

1. Gebruik het [ARM-template](./azure-container-app-template.json) en de Portal-stappen in [A.4](./LES5.md#a4--deploy-naar-azure-container-apps). Kies Education - Azure Labs, jouw toegewezen Resource Group en North Europe.
2. De template maakt `cae-dotnovi-lab` en `ca-dotnovi-lab` aan met Consumption, één container, Single Revision Mode en min. 0 / max. 1 replica. Er wordt geen Log Analytics Workspace aangemaakt.
3. De publieke quickstart-image gebruikt poort 80. Controleer of de Application URL bereikbaar is.
4. Open bij de Container App **Identity → System assigned**, zet Status op On en klik op Save.
5. Open jouw ACR → **Access control (IAM) → Add role assignment**. Kies AcrPull en wijs de rol toe aan de system-assigned managed identity van `ca-dotnovi-lab` (niet aan `id-github-dotnovi`).

## 2. Vervang de quickstart-image door dotNOVI

1. Open bij de Container App **Networking → Ingress** en wijzig de target port naar 3000. Sla op. De quickstart kan tijdelijk onbereikbaar worden.
2. Open **Revisions and replicas → Create new revision → Containers**. Bewerk de bestaande container; voeg geen extra container toe.
3. Kies **Image source: Azure Container Registry**, selecteer je eigen registry, repository `dotnovi` en tag `v1`.
4. Kies **Authentication type: Managed identity → System assigned**.
5. Controleer CPU en geheugen (0.25 vCPU / 0.5 GiB of 0.5 vCPU / 1 GiB).
6. Open **Health probes** binnen het containerformulier. Wijzig bij Startup, Liveness en Readiness de TCP-poort van 80 naar 3000. Als probes ontbreken, controleer dat de automatisch aangemaakte probes de juiste target port gebruiken. Gebruik geen databaseafhankelijke HTTP-readinessprobe.
7. Sla het containerformulier op. Controleer dat de image correct is en de schaalinstellingen 0–1 zijn. Maak de nieuwe revisie aan (optioneel suffix `dotnovi-v1`).

De precieze Portal-benamingen kunnen per versie iets verschillen. Nieuwe roltoewijzingen kunnen enige tijd nodig hebben om door te werken.

## 3. Controleer de rechten als de image niet wordt opgehaald

1. Open je Azure Container Registry en ga naar **Access control (IAM) → Role assignments**.
2. Controleer of de **system-assigned managed identity van `ca-dotnovi-lab`** de rol `AcrPull` op **de registry** heeft.
3. Ontbreekt de rol? Kies **Add → Add role assignment**, selecteer `AcrPull` en wijs de rol toe aan de managed identity van `ca-dotnovi-lab`. Hiervoor moet jouw Azure-account bevoegd zijn om rollen toe te kennen.
4. Controleer ook bij de Container App onder **Identity → System assigned** of de identity actief is. Nieuwe roltoewijzingen kunnen enige tijd nodig hebben om door te werken.

Gebruik niet `id-github-dotnovi` voor deze pullrechten: daarmee zou je de twee verantwoordelijkheden onnodig combineren.

## 4. Controleer de revisie

Open bij je Container App **Revisions and replicas** (of **Revision management**) en controleer of de revisie met `dotnovi:v1` start. Bekijk bij problemen de **system logs**.

| Symptoom | Wat controleer je? |
| --- | --- |
| Image kan niet worden opgehaald | Exacte **Login server**, repository `dotnovi` en tag `v1`; `AcrPull` voor de juiste identity |
| Registry wordt geweigerd ondanks `AcrPull` | Of ACR **ARM audience tokens** toestaat voor managed-identity-authenticatie; zie de Microsoft-documentatie hieronder |
| Nieuwe revisie start niet | Containerlogs, containerpoort, ingress/target port én alle drie de TCP-health-probes |
| Startup probe failed / Activation failed | Controleer of dotNOVI luistert op 3000 en de probes niet nog op 80 staan; maak zo nodig een gecorrigeerde revisie |
| Je ziet nog de voorbeeldapp | Of de nieuwe revisie actief is en verkeer ontvangt |

> **Let op:** je hoeft voor deze opdracht geen Azure CLI of Docker op je eigen computer te installeren.

Gebruik **Observe → Log stream** voor Console- en System-logs. Een melding dat de database niet is geconfigureerd is in deze ronde verwacht; controleer `/health/live` en niet `/health/ready` voor de beschikbaarheid. In Single Revision Mode kan de oude revisie zichtbaar blijven totdat de nieuwe gereed is.

**Resultaat:** je Container App kan de private dotNOVI-image met tag `v1` ophalen zonder registrywachtwoorden op te slaan.

Raadpleeg voor Portal-stappen en aanvullende problemen de [Microsoft-documentatie over private ACR-images en managed identities](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity-image-pull).
